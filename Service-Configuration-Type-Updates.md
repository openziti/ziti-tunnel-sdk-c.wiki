Many of the Ziti tunnelers will need to support use cases that cannot be naturally expressed with the current ".v1" service configuration types. This page summarizes new use cases, tunneler features that will be needed to support them, and proposes new configuration types that can manage the new features.

Use Cases:

- VoIP

  VoIP protocols such as SIP, RTP, WebRTC... are transported over UDP, TCP, or TLS, so our current tunnelers can already intercept them. What we're missing is a manageable way to define VoIP services without requiring a media service (e.g. RTP) for each VoIP user that can be called. Addressable terminators and identity-based dial/bind will play a role here.

  SIP: ports: 5060,5061 TCP/UDP
  RTP: ports: varies - 6970-6999 is recommended in rfc 3550, but any range can be configured at the call server.

  Tunneler Features
  - intercept CIDR blocks (avoid service-per-user)
  - transparent IP? need to think about this...

  The relevant configuration type(s) will need to specify that the intercepted IP/port should be used to build the string that is ultimately passed to ziti_dial (e.g. "10.0.1.5@voip-rtp").

  Since intercept CIDRs are just one step away from "network services", perhaps the service's corresponding server configuration could implicitly specify the intercept address disposition? Perhaps in combination with the transparent flag? For example something like if the server config's address is a CIDR block with the same prefix length then the "intercepted address disposition" would be "relay to hosting tunneler" for a pure network service. Otherwise the intercepted IP (and port?) are used to compose the dial string... (how exactly? a formatter?)

- SCTP

- Transparent IP

- CIDR intercept (+ network service?)

- Identity-based bind/dial

The new configuration types are protocol-specific instead of declaring the protocol(s) in a schema field. The main motivation for this approach is sctp(v2), which supports multiple IP addresses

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

- ziti-tunnel-tcp-client.v1

  The next 
  Example Configs
  ```json
  {
      "address": "ftp.mydomain.tld",
      "ports": [
          21,
          { "low": 40000, "high": 45000 }
      ]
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
        "$id": "http://ziti-edge.netfoundry.io/schemas/ziti-tunnel-tcp-client.v1.config.json",
        "additionalProperties": false,
        "type": "object",
        "properties": {
            "address": {
                "type": "string",
                "description": "hostname, IP address, or CIDR to intercept"
            },
            "ports": {
                "type": "array",
                "uniqueItems": true,
                "items": {
                    "anyOf": [
                        {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 65535
                        },
                        {
                            "type": "object",
                            "properties": {
                                "low": {
                                    "type": "integer",
                                    "minimum": 0,
                                    "maximum": 65535
                                },
                                "high": {
                                    "type": "integer",
                                    "minimum": 0,
                                    "maximum": 65535
                                }
                            }
                        }
                    ]
                }
            },
            "transparent-ip": {
                "type": "boolean",
                "description": "whether or not to relay a source IP address to the hosting tunneler"
            }
        },
        "required": [
            "address",
            "ports"
        ]
    }
    ```

    </p>
  </details>
