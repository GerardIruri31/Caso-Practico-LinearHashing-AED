# C++ Linear Hashing – Session Server Case Study

Implementation of Linear Hashing data structure from scratch in C++ and its application in a session management HTTP server.

## Project Structure

### 1. Linear Hashing (Core Data Structure)

**File:** `linearhash.h`

Generic template implementation: `LinearHash<TK, TV>`

**Features:**
- `insert`, `remove`, `contains`, `try_get`, `clear`
- Dynamic **split/merge** based on load factor
- Bucket iterators
- `debug_print()` for internal state inspection

Implemented from zero before integration with application logic.

### 2. Session Server (Case Study)

**File:** `main.cpp`

**Libraries:** `httplib.h`, `json.hpp`, `linearhash.h`

**Data Model:**
```cpp
struct Sesion {
    std::string correo;
    std::string password;
    std::chrono::system_clock::time_point creada_en;
};
```

**Global Storage:**
```cpp
LinearHash tablaSesiones(4);
```

## API Endpoints

### POST `/login`
**Body:**
```json
{"correo": "user@example.com", "password": "secret"}
```
Creates session in LinearHash and returns token.

### GET `/servicio?token=...`
Validates token existence and expiration (>60 minutes).
- **200**: Access granted
- **401**: Invalid/expired token

### POST `/logout`
**Body:**
```json
{"token": "..."}
```
Removes session from table.

### POST `/admin/clear`
Clears all sessions.

`debug_print()` is called after key operations to visualize Linear Hashing behavior under real traffic.

## Build & Run

Ensure `httplib.h`, `json.hpp` and `linearhash.h` are available.

**Compile (Linux/macOS):**
```bash
g++ -std=c++17 main.cpp -o server
./server
```

**Server runs on:**
```
http://localhost:8080
```

## Tech Stack

- C++17
- cpp-httplib (`httplib.h`)
- nlohmann::json (`json.hpp`)
- Custom Linear Hashing implementation
