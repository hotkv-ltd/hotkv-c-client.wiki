This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-c-client#readme). The README is the full guide and is always the most current.

## Requirements

- C11 compiler (GCC 4.9+, Clang 3.5+, MSVC 2019+)
- CMake 3.16+
- Optional: OpenSSL 1.1+ (for TLS)

## Building

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

### CMake options

| Option                 | Default | Description                                         |
| ---------------------- | ------- | --------------------------------------------------- |
| `HOTKV_USE_SSL`        | `OFF`   | Enable TLS via OpenSSL                              |
| `HOTKV_BUILD_TESTS`    | `ON`    | Build unit tests                                    |
| `HOTKV_BUILD_EXAMPLES` | `ON`    | Build example programs                              |
| `BUILD_SHARED_LIBS`    | `OFF`   | Build shared (.so/.dll) instead of static (.a/.lib) |

### Install

```bash
cmake --install . --prefix /usr/local
```

This installs:

- `lib/libhotkv.a`, or `libhotkv.so.1` plus the `libhotkv.so` link (`.dylib` on macOS,
  `bin/hotkv.dll` plus an import library on Windows) with `-DBUILD_SHARED_LIBS=ON`
- `include/hotkv.h`
- `lib/cmake/hotkv/` (`find_package(hotkv)` package, version `SameMajorVersion`)
- `lib/pkgconfig/libhotkv.pc` (relocatable: it locates the install tree from its own path)
- `share/doc/libhotkv/` (`LICENSE`, `README.md`)

Use it from CMake:

```cmake
find_package(hotkv 1 REQUIRED)
target_link_libraries(myapp PRIVATE hotkv::hotkv)
```

`examples/consumer/` is a complete project that does exactly this. A TLS build
(`-DHOTKV_USE_SSL=ON`) makes `find_package(hotkv)` look for OpenSSL itself.

## Quick start

```c
#include <hotkv.h>
#include <stdio.h>

int main(void) {
    hotkv_context_t *ctx = hotkv_connect("127.0.0.1", 6379);
    if (!ctx || hotkv_context_err(ctx)) {
        fprintf(stderr, "Error: %s\n", ctx ? hotkv_context_errstr(ctx) : "OOM");
        return 1;
    }

    /* SET */
    hotkv_reply_t *reply = hotkv_set(ctx, "key", 3, "value", 5);
    hotkv_free_reply(reply);

    /* GET */
    reply = hotkv_get(ctx, "key", 3);
    if (reply && reply->type == HOTKV_REPLY_BULK)
        printf("key = %s\n", reply->str);
    hotkv_free_reply(reply);

    hotkv_disconnect(ctx);
    return 0;
}
```

Compile:

```bash
cc -o myapp myapp.c -lhotkv
```

Or with pkg-config:

```bash
cc -o myapp myapp.c $(pkg-config --cflags --libs libhotkv)
```
