# Reflect Parser Validator

**A C++ utility for dynamic, type-safe JSON parsing and validation using struct reflection.**

This project demonstrates a powerful and flexible approach to handling JSON in C++ web services. It provides a web server that can receive JSON POST requests and dynamically map the incoming data to C++ structs. By leveraging the `reflect-cpp` library, this utility can perform type-safe assignments and validations at runtime, making your backend services more robust and easier to maintain.

This project is for C++ developers who want to:
- Simplify JSON handling in their applications.
- Ensure type safety between their C++ types and incoming JSON.
- Explore the capabilities of C++ reflection for building dynamic systems.

## Features

- **Dynamic JSON Parsing:** Parse incoming JSON objects without writing boilerplate code. The server dynamically inspects the JSON and maps it to your C++ structs.
- **Type-Safe Mapping:** Ensure that the data types in the JSON payload match the field types in your C++ structs. This prevents data corruption and runtime errors.
- **Runtime Validation:** Validate fields based on their names and types at runtime.
- **Lightweight Web Server:** Built with Crow, a fast and lightweight C++ micro web framework.
- **Modern C++:** Utilizes modern C++ features for clean, efficient, and maintainable code.
- **Powered by Reflection:** Leverages the `reflect-cpp` library to inspect and manipulate C++ structs at runtime.

## Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

- C++17 compiler (or newer)
- CMake 3.10 (or newer)
- Git

### Building

1. **Clone the repository:**
   ```sh
   git clone https://github.com/your-username/reflect-parser-validator.git
   cd reflect-parser-validator
   ```

2. **Create a build directory:**
    ```sh
    mkdir build
    cd build
    ```

3. **Configure and build the project:**
    ```sh
    cmake ..
    make
    ```

### Running the Server

Once the build is complete, you can run the server from the `build` directory:

```sh
./reflect-parser-validator
```

The server will start and listen on port 18080 for incoming POST requests.

## Usage

To use the server, send a POST request with a JSON payload to the `/` endpoint. The server will attempt to map the JSON fields to the fields of the `Request` struct defined in `main.cpp`.

Here is an example using `curl`:

```sh
curl -X POST http://localhost:18080/ \
     -H "Content-Type: application/json" \
     -d '{
           "id": "1222",
           "name": "John Doe"
         }'
```

### The `Request` Struct

The server will try to map the JSON object to the following struct:

```cpp
struct Request {
    std::string id;
    std::string name;
};
```

If the JSON payload contains fields that match the names and types of the fields in the `Request` struct, the server will populate the struct with the provided values. If the types do not match, the assignment will be skipped for that field.

## How It Works

This project uses a combination of libraries to achieve its functionality:

- **`reflect-cpp`:** This library is the core of the project. It provides the ability to "reflect" on C++ structs at runtime, which means we can iterate over their fields, get their names, and access their values without knowing the struct's definition at compile time.
- **`nlohmann/json`:** This is used to parse the incoming JSON string into a format that is easy to work with in C++.
- **`Crow`:** This provides the lightweight web server that listens for HTTP requests.

The main logic in `main.cpp` does the following:
1. Receives a POST request with a JSON body.
2. Parses the JSON body using `nlohmann/json`.
3. Creates an instance of the `Request` struct.
4. Uses `reflect-cpp` to get a "view" of the struct's fields.
5. Iterates through the fields of the JSON object and, for each key-value pair, it searches for a field in the `Request` struct with the same name.
6. If a matching field is found, it checks if the type of the JSON value is compatible with the type of the struct field.
7. If the types are compatible, a an value from the JSON is assigned to the struct field.

## Dependencies

This project relies on the following third-party libraries:

- [**reflect-cpp**](https://github.com/getml/reflect-cpp): A library for compile-time reflection and code generation in C++.
- [**nlohmann/json**](https://github.com/nlohmann/json): A popular JSON library for modern C++.
- [**Crow**](https://github.com/CrowCpp/Crow): A fast and easy-to-use C++ micro web framework.
- [**Google Test**](https://github.com/google/googletest): A framework for writing C++ tests.

## Contributing

Contributions are welcome! If you have suggestions for improvements, please open an issue or submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is not licensed for public use. All rights are reserved by the author.

If you wish to use this software, please contact the author to request a license. It is recommended to add an open-source license to this project to allow others to use and contribute to it.
