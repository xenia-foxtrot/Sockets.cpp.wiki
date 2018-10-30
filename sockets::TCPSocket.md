A `struct` that contains the resources needed to create and use a TCP connection on the system, and provides methods to interface with the system.

An instance of TCPSocket is invalid if no operations can be performed on it. (e.g, `handle` is a `nullptr`)

## TCPSocket::TCPSocket()

Creates an invalid `TCPSocket` instance.

## TCPSocket::TCPSocket(abl::UniqueHandle&& socket)

Creates a `TCPSocket` instance from a `UniqueHandle`.

## TCPSocket::TCPSocket(abl::ip_family fam);

Constructs a `TCPSocket` instance by creating a new handle using the specified address family.

## TCPSocket::invalid() const

Returns `true` if the instance is invalid, false otherwise.

## TCPSocket::accept() const

Accepts the first incoming connection and returns a new `TCPSocket` connected to the incoming peer.

This method will only work if the socket has been bound and marked as passive previously with `listen()`.

## TCPSocket::acceptfrom() const

Performs the same function as `accept()`, but also returns the address of the connected peer.

Returns an `std::tuple<TCPSocket, IpAddress>` containing the new socket and the address of the peer.

## TCPSocket::connect(const abl::IpAddress& addr)

Connects the socket to the address.

## TCPSocket::listen(int backlog)

Marks the socket as passive, indicating it will be used for incoming connections.

## TCPSocket::getpeername() const

Returns an `IpAddress` instance containing the address of the connected peer.

## TCPSocket::getsockname() const

Returns an `IpAddress` instance containing the address of the local machine.

## TCPSocket::recv(ByteBuffer& buffer, size_t amount, size_t offset = 0, int flags = 0) const

Reads up to `amount` bytes from the network into `buffer`, beginning at `offset`, and returns the number of bytes read. If needed, this method will resize the buffer to fit the data. If no data is available, this method blocks until ready. In the case of an error, a `SocketReadError` is thrown.

## send(const ByteBuffer& buffer, size_t offset = 0, int flags = 0) const

Writes `buffer`, beginning at `offset`, to the peer, and returns the number of bytes written. In the case of an error, a `SocketWriteError` is thrown.