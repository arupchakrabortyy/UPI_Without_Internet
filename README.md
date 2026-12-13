# UPI Offline Mesh – Offline Payment Simulation

<p align="center">
  <strong>A Spring Boot-based demonstration of offline payment transmission using a Bluetooth-style mesh network.</strong>
</p>

## About the Project

**UPI Offline Mesh** is a backend project that demonstrates how digital payment instructions can travel between nearby devices without requiring every device to have an active internet connection.

Imagine a situation where you are in a basement with no internet connectivity. You want to send ₹500 to someone. Your device creates an encrypted payment packet and transfers it through nearby devices using a simulated mesh network. Eventually, a device with internet connectivity (Bridge Node) uploads the packet to the central backend server, where it is verified and settled.

This project implements the backend infrastructure and a software-based mesh network simulator to demonstrate the complete workflow on a single computer.

**Note:** This is an educational prototype and software simulation, not an actual UPI integration or production-ready banking system.

## Key Features

- **Offline Payment Simulation:** Simulates payment instructions being created without an active internet connection.
- **Mesh Network Communication:** Simulates packet transmission between multiple virtual devices.
- **Hybrid Encryption:** Uses RSA-OAEP and AES-256-GCM to protect payment information.
- **Bridge Node Mechanism:** Allows an internet-connected device to forward offline payment packets to the backend.
- **Secure Payment Processing:** Verifies encrypted payment packets before processing transactions.
- **Duplicate Transaction Prevention:** Uses SHA-256 hashing and atomic operations to prevent duplicate settlements.
- **Replay Attack Protection:** Uses timestamps and unique nonces to identify replayed payment packets.
- **Transaction Ledger:** Maintains a record of successfully processed transactions.
- **Interactive Dashboard:** Provides a visual interface to demonstrate the entire payment workflow.
- **Concurrency Testing:** Tests simultaneous delivery of identical payment packets.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Backend programming |
| Spring Boot 3.3 | Backend framework |
| Spring Data JPA | Database operations |
| Maven | Dependency management |
| H2 Database | In-memory database |
| RSA-OAEP | AES key encryption |
| AES-256-GCM | Data encryption and authentication |
| SHA-256 | Ciphertext hashing |
| HTML, CSS, JavaScript | Dashboard interface |
| JUnit | Unit and concurrency testing |

## System Architecture

The project follows a mesh-routed deferred settlement architecture.

```text
       SENDER DEVICE
      (Offline Mode)
             |
             |
      Create Payment
             |
             v
       Encrypt Data
       RSA + AES-GCM
             |
             v
       Create Packet
             |
             v
    SIMULATED MESH NETWORK
             |
       Device to Device
       Packet Forwarding
             |
             v
        BRIDGE NODE
     (Internet Available)
             |
             |
        HTTPS Request
             |
             v
     SPRING BOOT BACKEND
             |
             v
       SHA-256 Hashing
             |
             v
     Idempotency Checking
             |
             v
       Decryption &
      Authentication
             |
             v
       Freshness Check
             |
             v
     Payment Settlement
             |
             v
      TRANSACTION LEDGER
```

## How It Works

The complete payment simulation consists of four major steps.

### 1. Compose and Encrypt Payment

- Select the sender and receiver.
- Enter the payment amount and PIN.
- Generate a payment instruction.
- Encrypt the payment information using hybrid encryption.
- Create a mesh packet containing the encrypted data.

### 2. Run Mesh Gossip Simulation

- Multiple virtual devices participate in the network.
- Devices exchange payment packets with nearby devices.
- Each transmission decreases the packet's Time To Live (TTL).
- Packets propagate through the simulated network.

### 3. Bridge Node Upload

- A bridge node represents a device with internet connectivity.
- It collects the encrypted payment packets.
- It forwards them to the Spring Boot backend through an HTTP POST request.
- The backend validates and processes the incoming packets.

### 4. Payment Settlement

The backend performs the following operations:

1. Calculates the SHA-256 hash of the ciphertext.
2. Checks whether the payment packet has already been processed.
3. Decrypts the payment using RSA-OAEP and AES-256-GCM.
4. Verifies the payment timestamp.
5. Processes the debit and credit operations.
6. Records the successful transaction in the ledger.

## Security Mechanisms

### 1. Hybrid Encryption

The project uses two encryption algorithms:

- **AES-256-GCM:** Encrypts the actual payment information and provides authenticated encryption.
- **RSA-OAEP:** Encrypts the randomly generated AES key using the server's public key.

This ensures that intermediate devices carrying payment packets cannot directly read or modify the encrypted payment information without detection.

### 2. Duplicate Transaction Prevention

The backend calculates the SHA-256 hash of the encrypted payment packet.

An atomic `putIfAbsent()` operation ensures that only the first request for a particular ciphertext hash proceeds through the processing pipeline.

Duplicate requests are rejected before payment settlement.

### 3. Replay Attack Protection

The encrypted payment instruction contains:

- A unique nonce.
- A payment timestamp.

The backend checks the timestamp to reject expired payment instructions and uses ciphertext-based idempotency to prevent repeated processing of the same packet.

## Project Structure

```text
UPI_Without_Internet/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
├── README.md
│
└── src/
    ├── main/
    │   ├── java/com/demo/upimesh/
    │   │   ├── UpiMeshApplication.java
    │   │   ├── model/
    │   │   ├── crypto/
    │   │   ├── service/
    │   │   ├── controller/
    │   │   └── config/
    │   │
    │   └── resources/
    │       ├── application.properties
    │       └── templates/
    │           └── dashboard.html
    │
    └── test/
        └── java/com/demo/upimesh/
            └── IdempotencyConcurrencyTest.java
```

## Prerequisites

Before running the project, make sure you have:

- Java Development Kit (JDK) 17 or newer.
- Git.
- An IDE such as IntelliJ IDEA or Eclipse (optional).

No separate Maven installation or database setup is required because the project includes the Maven Wrapper and uses an H2 in-memory database.

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/arupchakrabortyy/UPI_Without_Internet.git
```

### Step 2: Navigate to the Project Directory

```bash
cd UPI_Without_Internet
```

### Step 3: Run the Application

**Windows (PowerShell):**

```bash
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

### Step 4: Open the Dashboard

After the Spring Boot application starts successfully, open:

http://localhost:8080

You can now interact with the dashboard and simulate the complete offline payment workflow.

## API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Opens the dashboard |
| GET | `/api/server-key` | Retrieves the server's RSA public key |
| GET | `/api/accounts` | Retrieves account balances |
| GET | `/api/transactions` | Retrieves recent transactions |
| GET | `/api/mesh/state` | Retrieves virtual device states |
| POST | `/api/demo/send` | Creates and injects a payment packet |
| POST | `/api/mesh/gossip` | Executes a mesh gossip round |
| POST | `/api/mesh/flush` | Uploads packets through bridge nodes |
| POST | `/api/mesh/reset` | Resets the mesh simulation |
| POST | `/api/bridge/ingest` | Receives encrypted packets from bridge nodes |
| GET | `/h2-console` | Opens the H2 database console |

### Database Configuration

The project uses an H2 in-memory database.

Default configuration:

- JDBC URL: `jdbc:h2:mem:upimesh`
- Username: `sa`
- Password: Empty

## Running Tests

Execute the following command to run the test suite:

**Windows:**

```bash
.\mvnw.cmd test
```

**Linux / macOS:**

```bash
./mvnw test
```

### Important Test Cases

1. **encryptDecryptRoundTrip:** Verifies that encrypted payment data can be decrypted correctly.
2. **tamperedCiphertextIsRejected:** Checks whether modified ciphertext is rejected.
3. **singlePacketDeliveredByThreeBridgesSettlesExactlyOnce:** Verifies that simultaneous delivery of the same payment packet results in exactly one successful settlement.

## Current Limitations

This project is an experimental demonstration. Some limitations include:

- The mesh network is software-simulated rather than implemented using actual Bluetooth hardware.
- Payment settlement occurs only after a bridge node obtains internet connectivity.
- Real-time bank verification is not implemented.
- The H2 database is temporary and does not provide persistent storage.
- The idempotency cache uses an in-memory ConcurrentHashMap rather than distributed Redis.
- Real UPI, NPCI and banking integrations are not included.
- Production-grade authentication and bridge-node authorization are not implemented.

## Future Enhancements

Some possible improvements include:

- Implementing actual Bluetooth Low Energy (BLE) communication.
- Developing a dedicated Android application.
- Integrating a persistent database such as MySQL or PostgreSQL.
- Using Redis for distributed idempotency management.
- Implementing stronger bridge-node authentication.
- Developing a more robust offline transaction verification mechanism.
- Exploring secure integration with authorized payment infrastructure.

## Learning Outcomes

Through this project, the following concepts can be explored:

- Java and Spring Boot backend development.
- REST API development.
- Hybrid cryptographic encryption.
- Secure communication between distributed devices.
- Mesh network simulation.
- Database transaction management.
- Concurrent programming.
- Idempotency and replay attack prevention.
- Software architecture and system design.

## Author

**Arup Kumar Chakraborty**

B.Tech – Information Technology

GitHub: [@arupchakrabortyy](https://github.com/arupchakrabortyy)

---

**If you find this project interesting, feel free to explore the repository and share your feedback!**

