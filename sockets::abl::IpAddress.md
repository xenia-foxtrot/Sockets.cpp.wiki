The IpAddress class represents an IP Address. The class can be converted to system `sockaddr` structures using `system::from_ipv4` and `system::from_ipv6`.

# Constructors

| Prototype | Description |
| --- | --- |
|`IpAddress()` | Creates an empty instance of `IpAddress`. |
|`IpAddress(ipv4_addr)` | Creates an instance of `IpAddress` holding an ipv4 address. |
|`IpAddress(ipv6_addr)` | Creates an instance of `IpAddress` holding an ipv6 address. |
|`IpAddress(ip_family, const std::string&, uint16_t) | Creates an `IpAddress` from the provided string and port. The port is expected to be in host byte order. |

