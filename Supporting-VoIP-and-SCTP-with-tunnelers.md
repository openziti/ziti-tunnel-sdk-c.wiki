This page summarizes the tunneler/tSDK/zSDK features that will be needed to support VoIP and SCTP, and proposes a series of configuration types that could be used to configure the features as they are supported by the tunnelers.

# VoIP

VoIP protocols such as SIP, RTP, etc. are transported over UDP, TCP, or TLS, so our current tunnelers can already intercept them. What we're missing is a manageable way to define VoIP services without requiring a media service (e.g. RTP) for each VoIP user that can be called. Addressable terminators and identity-based dial/bind will play a role here.

## SIP - Session Initiation Protocol

The Session Initiation Protocol is used for signaling between endpoints (_user agents_: e.g. phones, call servers, etc.) of a media communication session (e.g. voice call, video call, etc.).

Each phone in a VoIP deployment registers itself with a SIP server. The registration associates the phone's "contact address" (IP address) with the owning user's SIP identity (URI)

SIP is similar to HTTP in that it is a text based protocol with request/response messaging. Every SIP user agent behaves as both a SIP client and a SIP server - this means that each phone in a Ziti-secured VoIP system will need to intercept _and_ host the SIP service.

### Intercepting SIP

Current Ziti tunnelers can intercept only a single address (IP:port) for a given service. This model requires a distinct service to be created for each user (phone) that participates in the VoIP network. This would be impractical for even modest numbers of user agents.

A more convenient way to define Ziti services for SIP is to allow CIDR blocks (and/or multiple IPs) in the service "client" configuration. This allows a single service to provide access to every participating user agent in the network. When a connection for a service that specifies multiple IPs is intercepted, the intercepted address is used to select the targeted Ziti endpoint via Ziti dial options.

Expected permissions for a SIP service:

- Phones must have dial permission to any SIP servers (registrars) that are used for establishing calls.
- SIP servers must have dial permission to every reachable phone.

These permissions allow phones to send SIP messages directly to each other. If this is not desired 

   Request method    |                   Description
---------------------|-----------------------------------------------------
 REGISTER            | associate/disassociate user agent with contact list
 INVITE, ACK, CANCEL | session setup
 BYE                 | session termination
 OPTIONS             | query server for capabilities

1. `REGISTER` - Each user agent in a VoIP network registers itself by issuing a `REGISTER` request to a SIP server (registrar) . The registered user agent is associated with one or more "contact addresses" which other user agents will specify when attempting to call the registered agent (via an `INVITE` request).

  ```sequence
  me->you: say hello
  ```

  <details><summary>Example REGISTER request</summary>
    <p>

    Bob                        SIP Server
     |                               |
     |          REGISTER F1          |
     |------------------------------>|
     |      401 Unauthorized F2      |
     |<------------------------------|
     |          REGISTER F3          |
     |------------------------------>|
     |            200 OK F4          |
     |<------------------------------|
     |                               |


  - F1 REGISTER Bob -> SIP Server

         REGISTER sips:ss2.biloxi.example.com SIP/2.0
         Via: SIP/2.0/TLS client.biloxi.example.com:5061;branch=z9hG4bKnashds7
         Max-Forwards: 70
         From: Bob <sips:bob@biloxi.example.com>;tag=a73kszlfl
         To: Bob <sips:bob@biloxi.example.com>
         Call-ID: 1j9FpLxk3uxtm8tn@biloxi.example.com
         CSeq: 1 REGISTER
         Contact: <sips:bob@client.biloxi.example.com>
         Content-Length: 0

  - F2 401 Unauthorized SIP Server -> Bob

         SIP/2.0 401 Unauthorized
         Via: SIP/2.0/TLS client.biloxi.example.com:5061;branch=z9hG4bKnashds7;received=192.0.2.201
         From: Bob <sips:bob@biloxi.example.com>;tag=a73kszlfl
         To: Bob <sips:bob@biloxi.example.com>;tag=1410948204
         Call-ID: 1j9FpLxk3uxtm8tn@biloxi.example.com
         CSeq: 1 REGISTER
         WWW-Authenticate: Digest realm="atlanta.example.com", qop="auth",nonce="ea9c8e88df84f1cec4341ae6cbe5a359",opaque="", stale=FALSE,algorithm=MD5
         Content-Length: 0

   - F3 REGISTER Bob -> SIP Server

         REGISTER sips:ss2.biloxi.example.com SIP/2.0
         Via: SIP/2.0/TLS client.biloxi.example.com:5061;branch=z9hG4bKnashd92
         Max-Forwards: 70
         From: Bob <sips:bob@biloxi.example.com>;tag=ja743ks76zlflH
         To: Bob <sips:bob@biloxi.example.com>
         Call-ID: 1j9FpLxk3uxtm8tn@biloxi.example.com
         CSeq: 2 REGISTER
         Contact: <sips:bob@client.biloxi.example.com>
         Authorization: Digest username="bob", realm="atlanta.example.com", nonce="ea9c8e88df84f1cec4341ae6cbe5a359", opaque="", uri="sips:ss2.biloxi.example.com", response="dfe56131d1958046689d83306477ecc"
         Content-Length: 0

   - F4 200 OK SIP Server -> Bob

         SIP/2.0 200 OK
         Via: SIP/2.0/TLS client.biloxi.example.com:5061;branch=z9hG4bKnashd92;received=192.0.2.201
         From: Bob <sips:bob@biloxi.example.com>;tag=ja743ks76zlflH
         To: Bob <sips:bob@biloxi.example.com>;tag=37GkEhwl6
         Call-ID: 1j9FpLxk3uxtm8tn@biloxi.example.com
         CSeq: 2 REGISTER
         Contact: <sips:bob@client.biloxi.example.com>;expires=3600
         Content-Length: 0

     </p>
  </details>

  Notice that the user agent does not specify its IP address in the register request, yet the SIP server includes "received=\<IP\>" in its responses. This is why tunnelers will need to spoof the src IP address when hosting a SIP service (unless there is some way for the client to explicitly specify its transport address - such as specifying ["host:" in the SIP URI](https://tools.ietf.org/html/rfc3261#section-19.1.1), or adding a [Route header](https://tools.ietf.org/html/rfc3261#section-20.34)  ?).

  [RFC 3261, section 18.2.1](https://tools.ietf.org/html/rfc3261#section-18.2.1) says this:

      When the server transport receives a request over any transport, it
      MUST examine the value of the "sent-by" parameter in the top Via
      header field value.  If the host portion of the "sent-by" parameter
      contains a domain name, or if it contains an IP address that differs
      from the packet source address, the server MUST add a "received"
      parameter to that Via header field value.  This parameter MUST
      contain the source address from which the packet was received.  This
      is to assist the server transport layer in sending the response,
      since it must be sent to the source IP address from which the request
      came.

      Consider a request received by the server transport which looks like,
      in part:

         INVITE sip:bob@Biloxi.com SIP/2.0
         Via: SIP/2.0/UDP bobspc.biloxi.com:5060

      The request is received with a source IP address of 192.0.2.4.
      Before passing the request up, the transport adds a "received"
      parameter, so that the request would look like, in part:

         INVITE sip:bob@Biloxi.com SIP/2.0
         Via: SIP/2.0/UDP bobspc.biloxi.com:5060;received=192.0.2.4

2. `INVITE` - Invite another user agent to a call

  <details><summary>Example INVITE request</summary>
    <p>

    Alice                     Bob
      |                        |
      |       INVITE F1        |
      |----------------------->|
      |    180 Ringing F2      |
      |<-----------------------|
      |                        |
      |       200 OK F3        |
      |<-----------------------|
      |         ACK F4         |
      |----------------------->|
      |   Both Way RTP Media   |
      |<======================>|
      |                        |
      |         BYE F5         |
      |<-----------------------|
      |       200 OK F6        |
      |----------------------->|
      |                        |

   - F1 INVITE Alice -> Bob

         INVITE sip:bob@biloxi.example.com SIP/2.0
         Via: SIP/2.0/TCP client.atlanta.example.com:5060;branch=z9hG4bK74bf9
         Max-Forwards: 70
         From: Alice <sip:alice@atlanta.example.com>;tag=9fxced76sl
         To: Bob <sip:bob@biloxi.example.com>
         Call-ID: 3848276298220188511@atlanta.example.com
         CSeq: 1 INVITE
         Contact: <sip:alice@client.atlanta.example.com;transport=tcp>
         Content-Type: application/sdp
         Content-Length: 151
         
         v=0
         o=alice 2890844526 2890844526 IN IP4 client.atlanta.example.com
         s=-
         c=IN IP4 192.0.2.101
         /* Client for Alice includes contact address */
         t=0 0
         m=audio 49172 RTP/AVP 0
         /* Client for Alice prepares to receive data on port 49172 from the network. */
         a=rtpmap:0 PCMU/8000

   - F2 180 Ringing Bob -> Alice

         SIP/2.0 180 Ringing
         Via: SIP/2.0/TCP client.atlanta.example.com:5060;branch=z9hG4bK74bf9;received=192.0.2.101
         From: Alice <sip:alice@atlanta.example.com>;tag=9fxced76sl
         To: Bob <sip:bob@biloxi.example.com>;tag=8321234356
         Call-ID: 3848276298220188511@atlanta.example.com
         CSeq: 1 INVITE
         Contact: <sip:bob@client.biloxi.example.com;transport=tcp>
         Content-Length: 0

   - F3 200 OK Bob -> Alice

         SIP/2.0 200 OK
         Via: SIP/2.0/TCP client.atlanta.example.com:5060;branch=z9hG4bK74bf9;received=192.0.2.101
         From: Alice <sip:alice@atlanta.example.com>;tag=9fxced76sl
         To: Bob <sip:bob@biloxi.example.com>;tag=8321234356
         Call-ID: 3848276298220188511@atlanta.example.com
         CSeq: 1 INVITE
         Contact: <sip:bob@client.biloxi.example.com;transport=tcp>
         Content-Type: application/sdp
         Content-Length: 147
         
         v=0
         o=bob 2890844527 2890844527 IN IP4 client.biloxi.example.com
         s=-
         c=IN IP4 192.0.2.201
         t=0 0
         m=audio 3456 RTP/AVP 0
         a=rtpmap:0 PCMU/8000

   - F4 ACK Alice -> Bob

         ACK sip:bob@client.biloxi.example.com SIP/2.0
         Via: SIP/2.0/TCP client.atlanta.example.com:5060;branch=z9hG4bK74bd5
         Max-Forwards: 70
         From: Alice <sip:alice@atlanta.example.com>;tag=9fxced76sl
         To: Bob <sip:bob@biloxi.example.com>;tag=8321234356
         Call-ID: 3848276298220188511@atlanta.example.com
         CSeq: 1 ACK
         Content-Length: 0

         /* RTP streams are established between Alice and Bob */
      
         /* Bob Hangs Up with Alice. Note that the CSeq is NOT 2, since
            Alice and Bob maintain their own independent CSeq counts.
            (The INVITE was request 1 generated by Alice, and the BYE is
            request 1 generated by Bob) */


   - F5 BYE Bob -> Alice

         BYE sip:alice@client.atlanta.example.com SIP/2.0
         Via: SIP/2.0/TCP client.biloxi.example.com:5060;branch=z9hG4bKnashds7
         Max-Forwards: 70
         From: Bob <sip:bob@biloxi.example.com>;tag=8321234356
         To: Alice <sip:alice@atlanta.example.com>;tag=9fxced76sl
         Call-ID: 3848276298220188511@atlanta.example.com
         CSeq: 1 BYE
         Content-Length: 0


   - F6 200 OK Alice -> Bob

         SIP/2.0 200 OK
         Via: SIP/2.0/TCP client.biloxi.example.com:5060;branch=z9hG4bKnashds7;received=192.0.2.201
         From: Bob <sip:bob@biloxi.example.com>;tag=8321234356
         To: Alice <sip:alice@atlanta.example.com>;tag=9fxced76sl
         Call-ID: 3848276298220188511@atlanta.example.com
         CSeq: 1 BYE
         Content-Length: 0

     </p>
  </details>


References:
- https://tools.ietf.org/html/rfc3261
- https://tools.ietf.org/html/rfc3665
- https://tools.ietf.org/html/rfc4566


## SRTP/RTP - (Secure) Real-time Transport Protocol

 ports: varies - 6970-6999 is recommended in rfc 3550, but any range can be configured at the call server.

## Example Deployment

| Participant/Group     | Address/CIDR |
|-----------------------|--------------|
| SIP server 1          | 10.0.0.1     |
| South America users   | 10.1.0.0/16  |
| Europe users          | 10.2.0.0/16  |
| APAC users            | 10.3.0.0/16  |
| North America users   | 10.4.0.0/16  |


### Service Definitions

- SIP

      intercept addresses:
        - 10.0.0.1
        - 10.1.0.0/16
        - 10.2.0.0/16
        - 10.3.0.0/16
        - 10.4.0.0/16
      ports: 5060/udp

  All endpoints have dial and bind permission.

- RTP

      addresses:
        - 10.1.0.0/16
        - 10.2.0.0/16
        - 10.3.0.0/16
        - 10.4.0.0/16
      ports (udp):
        - 7222 - 7422
        - 7622 - 7822
        - 12002 - 12952

  Clients have dial and bind permission.


- SCTP


# Tunneler Features

- CIDR Intercept

- SCTP Intercept

- Port Range Intercept

- Use Ziti SDK options for identity Dial/Listen
  - ziti-sdk-c does not yet support identity dial/listen

- Source Address Spoofing ("Transparency")

# New Config Types

- ziti-tunnel-sctp-client.v1

  This configuration type will enable us to support Alef's initial SCTP use case. `ziti-tunnel-sctp-client.v2` can be added later to support additional features like multiple addresses and transparency if required.

  Example Config
  ```json
  { "address": "10.0.1.5", "port": 5060 }
  ```

  <details><summary>Schema</summary>
    <p>

    ```json
    {
        "$id": "http://ziti-edge.netfoundry.io/schemas/ziti-tunnel-sctp-client.v1.config.json",
        "additionalProperties": false,
        "type": "object",
        "properties": {
            "address": {
                "type": "string",
                "description": "hostname or IP address to intercept"
            },
            "port": {
                "maximum": 65535,
                "minimum": 0,
                "type": "integer"
            }
        },
        "required": [
            "address",
            "port"
        ]
    }
    ```
    </p>
  </details>

- ziti-tunnel-client.v2

  Example Configs
  ```json
  {
      "addresses": "ftp.mydomain.tld",
      "ports": [
          21,
          { "low": 40000, "high": 45000 }
      ],
      "dialOptions": {
          "identity": "hostingTerminatorId",
          "connectTimeoutMillis": 10000
      }
  }
  ```

  ```json
  {
      "address": "web.mydomain.tld",
      "ports": [ 80, 443 ]
  }
  ```
  
  <details><summary>Schema</summary>
    <p>

    ```json
    {
      "$id": "http://ziti-edge.netfoundry.io/schemas/ziti-tunnel-tcpudp-client.v1.schema.json",
      "$schema": "http://json-schema.org/draft-07/schema#",
      "$defs": {
        "address": {
          "type": "string"
        },
        "portNumber": {
          "type": "integer",
          "minimum": 0,
          "maximum": 65535
        },
        "portRange": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "low": {
              "$ref": "#/$defs/portNumber"
            },
            "high": {
              "$ref": "#/$defs/portNumber"
            }
          }
        },
        "protocolName": {
          "type": "string",
          "enum": [ "tcp", "udp", "sctp" ]
        },
        "inhabitedSet": {
          "type": "array",
          "minItems": 1,
          "uniqueItems": true
        }
      },
      "type": "object",
      "properties": {
        "protocols": {
          "oneOf": [
            { "$ref": "#/$defs/protocolName" },
            {
              "allOf": [
                { "$ref": "#/$defs/inhabitedSet" },
                { "items": { "$ref": "#/$defs/protocolName" } }
              ]
            }
          ]
        },
        "addresses": {
          "oneOf": [
            { "$ref": "#/$defs/address" },
            {
              "allOf": [
                { "$ref": "#/$defs/inhabitedSet" },
                { "items": { "$ref": "#/$defs/address" } }
              ]
            }
          ]
        },
        "ports": {
          "oneOf": [
            {
              "oneOf": [
                { "$ref": "#/$defs/portNumber" },
                { "$ref": "#/$defs/portRange" }
              ]
            },
            {
              "allOf": [
                { "$ref": "#/$defs/inhabitedSet" },
                {
                  "items": {
                    "oneOf": [
                      { "$ref": "#/$defs/portNumber" },
                      { "$ref": "#/$defs/portRange" }
                    ]
                  }
                }
              ]
            }
          ]
        },
        "dialOptions": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "identity": {
              "type": "string",
              "description": "Dial a terminator with the specified identity. '${protocol}', '${ip}', '${port} are resolved to the corresponding value of the intercepted address."
            },
            "connectTimeoutMillis": {
              "type": "integer",
              "minimum": 0,
              "maximum": 2147483647
            }
          }
        },
        "transparent-ip": {
          "type": "boolean",
          "description": "whether or not to relay a source IP address to the hosting tunneler"
        }
      },
      "additionalProperties": false,
      "required": [
        "protocols",
        "addresses",
        "ports"
      ]
    }
    ```
    </p>
  </details>
