# ⚡ mini-redis

A high-performance, multithreaded, in-memory key-value store built from scratch in **C++20**.

No frameworks. No external dependencies. Just raw POSIX primitives and the C++ Standard Library. The server speaks native **RESP**, making it fully compatible with `redis-cli` out of the box.

---

## 🏗️ Architecture

* **RESP Parser:** Stateful accumulation buffer per connection. Handles partial TCP reads correctly and parses commands as binary-safe bulk string arrays.
* **Thread Pool:** Dispatches connections to a fixed worker pool backed by `std::mutex` and `std::condition_variable` (defaults to hardware concurrency).
* **Reader-Writer Locking:** Uses `std::shared_mutex` for concurrent `GET` operations while serializing writes (`SET`, `DEL`, `EXPIRE`).
* **AOF Persistence:** Mutating commands are logged synchronously to `mini-redis.aof` via an isolated mutex to prevent database stall, replayed at boot.
* **BGSAVE Snapshotting:** Forks a child process via `fork()` to serialize memory to `dump.rdb` asynchronously. Avoids zombie leaks via non-blocking `waitpid(WNOHANG)`.
* **TTL Eviction:** Two-pronged approach using **Lazy eviction** (deleted on access) and **Active eviction** (background thread sweeps keyspace every second).
* **Master-Replica Replication:** Live command streaming via `REPLICAOF <host> <port>`. Master broadcasts mutations to all connected replicas after local commits.

---

## 📊 Performance Profiles

Measured over 100,000 requests (80% GET / 20% SET) using Docker containers.

### Linux / NixOS

| Pass | Throughput | Avg Latency | p50 | p95 | p99 |
| --- | --- | --- | --- | --- | --- |
| **Per-Request Drain** | 68,672 ops/sec | 0.530 ms | 0.184 ms | 0.200 ms | 0.255 ms |
| **Pipeline (size=32)** | 12,726 ops/sec | — | — | — | — |

### Windows / WSL2

| Pass | Throughput | Avg Latency | p50 | p95 | p99 |
| --- | --- | --- | --- | --- | --- |
| **Per-Request Drain** | 10,138 ops/sec | 2.951 ms | 1.424 ms | 1.709 ms | 2.220 ms |
| **Pipeline (size=32)** | 9,088 ops/sec | — | — | — | — |

> 💡 **Note:** Pipelining performance drop on Linux indicates potential lock contention or I/O throttling under managed/school hardware environments.

---

## 🛠️ Tech Stack & Structure

* **Backend:** C++20, POSIX Sockets, CMake (auto-enables ASan/UBSan in Debug)
* **DevOps & Testing:** Docker, Docker Compose, GitHub Actions, Python (`pytest`)

```text
mini-redis/
├── CMakeLists.txt         # Build setup
├── Dockerfile             # Multi-stage build
├── docker-compose.yml     # Container orchestration
├── src/
│   ├── main.cpp           # Entry point
│   ├── server.[hpp/cpp]   # Core network, storage, & replication logic
│   └── thread_pool.hpp    # Worker pool
├── client/benchmark.py    # Async load injector
└── tests/test_server.py   # Integration tests

```

---

## ⚡ Quick Start

### Run via Docker

```bash
# Start server only
docker compose up -d --build server

# Start server and run the benchmark suite
docker compose up --build

```

### Build Locally (Linux/macOS)

Requires CMake, Make, and GCC 11+ or Clang 13+.

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release && make
./mini-redis

```

---

## 🕹️ Supported Commands

Connect seamlessly using any native client: `redis-cli -p 6379`

| Command | Description |
| --- | --- |
| `PING` | Liveness check. Returns `PONG`. |
| `SET <key> <value>` | Stores a key-value pair. |
| `GET <key>` | Retrieves a value. Returns `(nil)` if missing or expired. |
| `DEL <key>` | Deletes a key. Returns the count of deleted keys. |
| `EXPIRE <key> <secs>` | Sets a TTL expiration countdown on a key. |
| `BGSAVE` | Forks a background process to dump `dump.rdb` to disk. |
| `REPLICAOF <h> <p>` | Converts the instance into a replica of a master node. |

---

## ⚠️ Known Limitations

* **Fire-and-Forget Replication:** No retry mechanisms or replication offsets.
* **Single-tier Topology:** Chained replication is not supported.
* **No ACLs:** Contains no built-in `AUTH` or TLS primitives; designed for portfolio use.

---

## 📄 License

Educational and portfolio use. Fork freely.
