The IpAddress class represents an IP Address. The class can be converted to system `sockaddr` structures using `system::from_ipv4` and `system::from_ipv6`.

## Constructors

| Prototype | Description |
| --- | --- |
|`IpAddress()` | Creates an empty instance of `IpAddress`. |
|`IpAddress(ipv4_addr)` | Creates an instance of `IpAddress` holding an ipv4 address. |
|`IpAddress(ipv6_addr)` | Creates an instance of `IpAddress` holding an ipv6 address. |
|`IpAddress(ip_family, const std::string&, uint16_t)` | Creates an `IpAddress` from the provided string and port. The port is expected to be in host byte order. |

## Methods

### get_addr()

Returns a reference to the underlying `addr_t` struct. This method also has a `const` version.

### get_as_ipv4()

Returns a reference to the underlying `ipv4_addr` struct. Throws an exception if the internal address is not an ipv4 address. This method also has a `const` version.

### get_as_ipv6()

Returns a reference to the underlying `ipv6_addr` struct. Throws an exception if the internal address is not an ipv4 address. This method also has a `const` version.

### is_ipv4()

Returns `true` if the instance represents an ipv4 address. False if otherwise.

## is_ipv6()

Returns `true` if the instance represents an ipv6 address. False if otherwise.

### get_family()

Returns the ip address family the instance represents.

### is_loopback()

Returns true if the instance holds a loopback address, false otherwise.

### name()

Returns an `std::string` holding a textual representation of the ip address.

### port()

Returns the port.