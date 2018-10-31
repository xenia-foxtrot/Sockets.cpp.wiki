# StringError

Most exceptions thrown by methods in the `sockets` namespace inherit from `StringError`. `StringError` is functionally the same as `std::exception`, except that a virtual `string(std::stringstream)` method is provided, which returns the error message as an `std::string`. The `what()` method is overloaded to return the same message as `string`.

# MethodError

MethodError is a subclass of `StringError`. It is normally thrown when C library function or syscall returns an error.

## Fields

| Name | Description |
| --- | --- |
|`const std::string throwing_function_name`| A string containing the name of the function which threw the exception. |
|`const std::string erroring_function_name` | A string containing the name of the function that created the error. |
|`const int error_code` | The error code returned by the function that caused the error. |
|lookup_t lookup | A function that takes `error_code` and returns a string naming the error. |

# ClosedError

`ClosedError` is a subclass of `StringError`. It is thrown when an operation is attempted on a closed resource.

## Fields

| Name | Description |
| --- | --- |
|`const std::string resource_name` | The name of the closed resource. |
|`const std::string operation_name` | The name of the operation that was attempted. |

# InvalidStateError

`InvalidStateError` is a subclass of `StringError` It is thrown a method is called on a class in an incorrect state to perform the method.

## Fields

| Name | Description |
| --- | --- |
|`const std::string class_name` | The name of the class. |
|`const std::string function_name` | The name of the function called. |
|`const std::string message` | Any additional information. |

# InvalidSocketError 

`InvalidSocketError` is a subclass of `InvalidStateError`. It is thrown when an operation is attempted on an invalid socket.

# SocketReadError

`SocketReadError` is a subclass of `MethodError`. It is thrown on an error with a call to `recv()`

# SocketWriteError

`SocketWriteError` is a subclass of `MethodError`. It is thrown on an error with a call to `send()`