# 🚀 Privex 4.0 Build Plan - Java Backend from Scratch

> **Build Type:** New Java/Spring Boot Backend (Separate Project)  
> **Source:** Privex 3.0.1 (JavaScript/React)  
> **Target:** Privex 4.0 (Java Backend + React Frontend)  
> **Strategy:** Build backend first, then integrate frontend  
> **Created:** February 7, 2026

---

## 📊 Feature Analysis from Privex 3.0.1

### Current Smart Contract Features (Upload.sol)
Based on the analysis of your existing contract, here's what we need to replicate:

#### ✅ Core Features to Implement:
1. **File Management**
   - Upload files with filename and IPFS URL
   - Store file metadata (ID, filename, URL)
   - Retrieve user's files
   - Delete files

2. **Access Control**
   - Grant access to specific files (by file IDs)
   - Revoke access from users
   - Check if user has access to file
   - Track ownership

3. **Group Management**
   - Create groups
   - Add members to groups
   - Share files with entire groups
   - List user's groups

4. **Advanced Features**
   - Unique file IDs
   - File-level granular permissions
   - Access history tracking
   - Event logging (FileAdded, GroupCreated, etc.)

---

## 🎯 Privex 4.0 Architecture

### High-Level Design
```
┌─────────────────────────────────────────────────────────┐
│                    PRIVEX 4.0 SYSTEM                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  React Frontend (Port 3000)                              │
│  ├── Uses existing Privex 3.0.1 UI                      │
│  ├── Modified to call Java backend APIs                 │
│  └── NO direct Web3 calls (all via backend)             │
│                        ↓                                 │
│              REST API Layer                              │
│                        ↓                                 │
│  Spring Boot Backend (Port 8080)                         │
│  ├── JWT Authentication                                  │
│  ├── REST Controllers                                    │
│  ├── Service Layer (Business Logic)                     │
│  ├── Web3j Integration (Blockchain)                     │
│  ├── IPFS Client (Pinata)                               │
│  └── PostgreSQL (Metadata Cache)                        │
│                        ↓                                 │
│  ┌──────────────────┬──────────────────────┐            │
│  │                  │                      │            │
│  │  Smart Contract  │   IPFS (Pinata)      │            │
│  │  (Sepolia)       │   File Storage       │            │
│  └──────────────────┴──────────────────────┘            │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

#### Backend (PRIMARY FOCUS)
```
Language:     Java 17
Framework:    Spring Boot 3.2.x
Security:     Spring Security + JWT
Database:     PostgreSQL
ORM:          Spring Data JPA
Build:        Maven
Blockchain:   Web3j 4.10.x
IPFS:         Pinata API / IPFS Java Client
API Docs:     Swagger/OpenAPI 3.0
Testing:      JUnit 5 + Mockito + TestContainers
```

#### Smart Contracts (REUSE from 3.0.1)
```
Language:     Solidity ^0.8.19
Framework:    Hardhat
Contract:     Upload.sol (enhanced if needed)
Network:      Sepolia Testnet
```

#### Frontend (MINIMAL MODIFICATION)
```
Framework:    React 18 (from Privex 3.0.1)
HTTP Client:  Axios
Strategy:     Replace Web3 calls with REST API calls
```

---

## 📁 Project Structure: Privex_4.0

### Folder Organization
```
d:\hackthon\Privex_4.0\
│
├── backend/                          # Java Spring Boot Backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/privex/
│   │   │   │   ├── PrivexApplication.java
│   │   │   │   │
│   │   │   │   ├── config/
│   │   │   │   │   ├── SecurityConfig.java
│   │   │   │   │   ├── Web3Config.java
│   │   │   │   │   ├── IpfsConfig.java
│   │   │   │   │   ├── CorsConfig.java
│   │   │   │   │   └── SwaggerConfig.java
│   │   │   │   │
│   │   │   │   ├── controller/
│   │   │   │   │   ├── AuthController.java
│   │   │   │   │   ├── FileController.java
│   │   │   │   │   ├── AccessController.java
│   │   │   │   │   └── GroupController.java
│   │   │   │   │
│   │   │   │   ├── service/
│   │   │   │   │   ├── AuthService.java
│   │   │   │   │   ├── UserService.java
│   │   │   │   │   ├── FileService.java
│   │   │   │   │   ├── AccessControlService.java
│   │   │   │   │   ├── GroupService.java
│   │   │   │   │   ├── BlockchainService.java
│   │   │   │   │   └── IpfsService.java
│   │   │   │   │
│   │   │   │   ├── repository/
│   │   │   │   │   ├── UserRepository.java
│   │   │   │   │   ├── FileMetadataRepository.java
│   │   │   │   │   ├── AccessLogRepository.java
│   │   │   │   │   └── GroupRepository.java
│   │   │   │   │
│   │   │   │   ├── model/
│   │   │   │   │   ├── entity/
│   │   │   │   │   │   ├── User.java
│   │   │   │   │   │   ├── FileMetadata.java
│   │   │   │   │   │   ├── AccessRecord.java
│   │   │   │   │   │   └── Group.java
│   │   │   │   │   └── enums/
│   │   │   │   │       ├── UserRole.java
│   │   │   │   │       └── FileStatus.java
│   │   │   │   │
│   │   │   │   ├── dto/
│   │   │   │   │   ├── request/
│   │   │   │   │   │   ├── RegisterRequest.java
│   │   │   │   │   │   ├── LoginRequest.java
│   │   │   │   │   │   ├── FileUploadRequest.java
│   │   │   │   │   │   ├── GrantAccessRequest.java
│   │   │   │   │   │   └── CreateGroupRequest.java
│   │   │   │   │   └── response/
│   │   │   │   │       ├── AuthResponse.java
│   │   │   │   │       ├── FileResponse.java
│   │   │   │   │       ├── AccessResponse.java
│   │   │   │   │       └── ApiResponse.java
│   │   │   │   │
│   │   │   │   ├── security/
│   │   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   │   ├── JwtAuthenticationFilter.java
│   │   │   │   │   └── UserDetailsServiceImpl.java
│   │   │   │   │
│   │   │   │   ├── blockchain/
│   │   │   │   │   ├── Web3jClient.java
│   │   │   │   │   ├── ContractLoader.java
│   │   │   │   │   ├── TransactionManager.java
│   │   │   │   │   └── contracts/
│   │   │   │   │       └── Upload.java (Web3j generated)
│   │   │   │   │
│   │   │   │   ├── ipfs/
│   │   │   │   │   ├── IpfsClient.java
│   │   │   │   │   └── PinataClient.java
│   │   │   │   │
│   │   │   │   ├── exception/
│   │   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   │   ├── UnauthorizedException.java
│   │   │   │   │   ├── BlockchainException.java
│   │   │   │   │   └── IpfsException.java
│   │   │   │   │
│   │   │   │   └── util/
│   │   │   │       ├── MapperUtil.java
│   │   │   │       └── ValidationUtil.java
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       ├── application-dev.properties
│   │   │       ├── application-prod.properties
│   │   │       ├── contracts/
│   │   │       │   ├── Upload.json (ABI)
│   │   │       │   └── Upload.bin
│   │   │       └── db/
│   │   │           └── migration/
│   │   │               ├── V1__Create_Users_Table.sql
│   │   │               ├── V2__Create_Files_Table.sql
│   │   │               ├── V3__Create_Access_Table.sql
│   │   │               └── V4__Create_Groups_Table.sql
│   │   │
│   │   └── test/
│   │       └── java/com/privex/
│   │           ├── controller/
│   │           ├── service/
│   │           └── integration/
│   │
│   ├── pom.xml
│   ├── Dockerfile
│   └── README.md
│
├── frontend/                         # React Frontend (from 3.0.1)
│   ├── src/
│   │   ├── api/
│   │   │   └── backend.js           # NEW: Backend API calls
│   │   ├── components/              # From Privex 3.0.1
│   │   ├── App.js
│   │   └── ...
│   ├── .env.development
│   ├── .env.production
│   └── package.json
│
├── contracts/                        # Solidity Contracts (from 3.0.1)
│   └── Upload.sol
│
├── scripts/
│   ├── deploy-contract.js
│   ├── generate-web3j.sh
│   └── setup-env.sh
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── API_DOCUMENTATION.md
│   ├── DEPLOYMENT.md
│   └── INTERVIEW_GUIDE.md
│
├── .gitignore
└── README.md
```

---

## 🔧 Step-by-Step Build Plan

### PHASE 0: Environment Setup (We'll do this together)
**Goal:** Set up development environment and create project structure

#### Step 0.1: Prerequisites Check ✅
- [ ] Java 17 JDK installed
- [ ] Maven installed
- [ ] Node.js & npm installed
- [ ] PostgreSQL installed (or Docker)
- [ ] Git configured
- [ ] IDE ready (IntelliJ IDEA / VS Code)

#### Step 0.2: Free Accounts Setup ✅
- [ ] **Alchemy Account**
  - Sign up at https://alchemy.com
  - Create app for Sepolia testnet
  - Copy API URL
  
- [ ] **Pinata Account**
  - Sign up at https://pinata.cloud
  - Generate JWT token
  - Note: 1GB free storage

- [ ] **Get Sepolia Test ETH**
  - Use faucet: https://sepoliafaucet.com
  - Get 0.5 ETH minimum
  
- [ ] **Render.com Account** (for deployment later)
- [ ] **Vercel Account** (for frontend)

#### Step 0.3: Create Project Structure ✅
```bash
# We'll run this together
cd d:\hackthon
mkdir Privex_4.0
cd Privex_4.0
mkdir backend frontend contracts scripts docs
```

---

### PHASE 1: Smart Contract Enhancement (Week 1, Day 1)
**Goal:** Enhance and deploy smart contract to Sepolia

#### Step 1.1: Copy and Review Contract ✅
```bash
# Copy Upload.sol from Privex 3.0.1
cp ../Privex_3.0.1/contracts/Upload.sol ./contracts/
```

**What we'll do:**
- Review existing Upload.sol
- Add any missing security features
- Optimize gas usage
- Add comprehensive comments

#### Step 1.2: Setup Hardhat ✅
```bash
cd contracts
npm init -y
npm install --save-dev hardhat @nomiclabs/hardhat-ethers ethers
npx hardhat init
```

**Configure hardhat.config.js:**
```javascript
require("@nomiclabs/hardhat-ethers");

module.exports = {
  solidity: "0.8.19",
  networks: {
    sepolia: {
      url: process.env.ALCHEMY_URL,
      accounts: [process.env.PRIVATE_KEY]
    }
  }
};
```

#### Step 1.3: Deploy to Sepolia ✅
```bash
npx hardhat run scripts/deploy.js --network sepolia
```

**Expected Output:**
```
Upload contract deployed to: 0x1234... (SAVE THIS!)
```

#### Step 1.4: Generate Contract ABI ✅
- Contract ABI will be in `artifacts/contracts/Upload.sol/Upload.json`
- Copy to `backend/src/main/resources/contracts/`

---

### PHASE 2: Spring Boot Backend Setup (Week 1, Days 2-3)
**Goal:** Create Spring Boot project with all dependencies

#### Step 2.1: Initialize Spring Boot Project ✅

**Using Spring Initializr (https://start.spring.io/):**
```
Project:        Maven
Language:       Java
Spring Boot:    3.2.2
Group:          com.privex
Artifact:       backend
Name:           privex-backend
Package name:   com.privex.backend
Packaging:      Jar
Java:           17

Dependencies:
- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL Driver
- Lombok
- Validation
- Spring Boot DevTools
- Spring Boot Actuator
```

**Download and extract to `d:\hackthon\Privex_4.0\backend`**

#### Step 2.2: Add Additional Dependencies ✅

**Edit `pom.xml` to add:**
```xml
<!-- Web3j for Blockchain -->
<dependency>
    <groupId>org.web3j</groupId>
    <artifactId>core</artifactId>
    <version>4.10.3</version>
</dependency>

<!-- JWT -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>

<!-- Swagger/OpenAPI -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>

<!-- IPFS Client -->
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp</artifactId>
    <version>4.12.0</version>
</dependency>

<!-- Flyway for DB migrations -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
```

#### Step 2.3: Configure Application Properties ✅

**application.properties:**
```properties
spring.application.name=privex-backend
server.port=8080

# Active profile
spring.profiles.active=dev

# Actuator
management.endpoints.web.exposure.include=health,info
```

**application-dev.properties:**
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/privex_dev
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Flyway
spring.flyway.enabled=true
spring.flyway.baseline-on-migrate=true

# Blockchain
blockchain.network=sepolia
blockchain.rpc.url=${ALCHEMY_URL}
blockchain.contract.address=${CONTRACT_ADDRESS}
blockchain.private.key=${PRIVATE_KEY}

# IPFS
ipfs.pinata.jwt=${PINATA_JWT}
ipfs.pinata.api.url=https://api.pinata.cloud

# JWT
jwt.secret=${JWT_SECRET:mySecretKeyForDevelopmentPurposesOnly123456789}
jwt.expiration=86400000

# CORS
cors.allowed.origins=http://localhost:3000

# File Upload
spring.servlet.multipart.max-file-size=100MB
spring.servlet.multipart.max-request-size=100MB
```

**application-prod.properties:**
```properties
spring.datasource.url=${DATABASE_URL}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false

# Same as dev but use environment variables
```

#### Step 2.4: Create `.env` File ✅
```bash
# Create .env file in backend/
ALCHEMY_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
CONTRACT_ADDRESS=0x... (from Step 1.3)
PRIVATE_KEY=your_private_key
PINATA_JWT=eyJ...
JWT_SECRET=generateRandomSecretHere123456789012345678901234567890
DATABASE_URL=jdbc:postgresql://localhost:5432/privex_dev
```

#### Step 2.5: Test Basic Startup ✅
```bash
cd backend
mvn clean install
mvn spring-boot:run
```

**Expected:** Server starts on port 8080

---

### PHASE 3: Database Design & Setup (Week 1, Day 3)
**Goal:** Create database schema and entities

#### Step 3.1: Design Database Schema ✅

**Tables:**
1. **users**
   - id (BIGSERIAL PRIMARY KEY)
   - username (VARCHAR UNIQUE)
   - email (VARCHAR UNIQUE)
   - password_hash (VARCHAR)
   - wallet_address (VARCHAR UNIQUE)
   - role (VARCHAR)
   - created_at (TIMESTAMP)
   - updated_at (TIMESTAMP)

2. **file_metadata**
   - id (BIGSERIAL PRIMARY KEY)
   - blockchain_file_id (BIGINT) - ID from smart contract
   - user_id (BIGINT FOREIGN KEY)
   - file_name (VARCHAR)
   - ipfs_hash (VARCHAR)
   - file_size (BIGINT)
   - content_type (VARCHAR)
   - status (VARCHAR)
   - uploaded_at (TIMESTAMP)

3. **access_records**
   - id (BIGSERIAL PRIMARY KEY)
   - file_id (BIGINT FOREIGN KEY)
   - owner_id (BIGINT FOREIGN KEY)
   - granted_to_user_id (BIGINT FOREIGN KEY)
   - granted_at (TIMESTAMP)
   - revoked_at (TIMESTAMP)
   - is_active (BOOLEAN)

4. **groups**
   - id (BIGSERIAL PRIMARY KEY)
   - name (VARCHAR)
   - owner_id (BIGINT FOREIGN KEY)
   - created_at (TIMESTAMP)

5. **group_members**
   - group_id (BIGINT FOREIGN KEY)
   - user_id (BIGINT FOREIGN KEY)
   - PRIMARY KEY (group_id, user_id)

#### Step 3.2: Create Flyway Migrations ✅

**V1__Create_Users_Table.sql:**
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    wallet_address VARCHAR(42) UNIQUE NOT NULL,
    role VARCHAR(20) DEFAULT 'USER',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_wallet ON users(wallet_address);
CREATE INDEX idx_users_email ON users(email);
```

**V2__Create_Files_Table.sql:**
```sql
CREATE TABLE file_metadata (
    id BIGSERIAL PRIMARY KEY,
    blockchain_file_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    ipfs_hash VARCHAR(100) NOT NULL,
    file_size BIGINT NOT NULL,
    content_type VARCHAR(100),
    status VARCHAR(20) DEFAULT 'ACTIVE',
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_files_user ON file_metadata(user_id);
CREATE INDEX idx_files_ipfs ON file_metadata(ipfs_hash);
```

**V3__Create_Access_Table.sql:**
```sql
CREATE TABLE access_records (
    id BIGSERIAL PRIMARY KEY,
    file_id BIGINT NOT NULL,
    owner_id BIGINT NOT NULL,
    granted_to_user_id BIGINT NOT NULL,
    granted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    revoked_at TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (file_id) REFERENCES file_metadata(id) ON DELETE CASCADE,
    FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (granted_to_user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_access_file ON access_records(file_id);
CREATE INDEX idx_access_user ON access_records(granted_to_user_id);
```

**V4__Create_Groups_Table.sql:**
```sql
CREATE TABLE groups (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    owner_id BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE group_members (
    group_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    PRIMARY KEY (group_id, user_id),
    FOREIGN KEY (group_id) REFERENCES groups(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Step 3.3: Create JPA Entities ✅

**User.java:**
```java
@Entity
@Table(name = "users")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String username;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(name = "password_hash", nullable = false)
    private String passwordHash;
    
    @Column(name = "wallet_address", unique = true, nullable = false)
    private String walletAddress;
    
    @Enumerated(EnumType.STRING)
    private UserRole role = UserRole.USER;
    
    @CreatedDate
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
}
```

(We'll create FileMetadata, AccessRecord, Group entities together)

---

### PHASE 4: Core Backend Implementation (Week 1, Days 4-7)

#### Step 4.1: Authentication System ✅
**What we'll build together:**

1. **JWT Configuration**
   - JwtTokenProvider.java
   - Generate and validate tokens
   - Extract claims

2. **Spring Security Config**
   - SecurityConfig.java
   - Password encoder
   - Authentication filter
   - Public/protected endpoints

3. **Auth Controllers**
   - POST /api/auth/register
   - POST /api/auth/login
   - GET /api/auth/me

4. **User Service**
   - User registration
   - Login validation
   - Wallet address linking

**Expected Result:**
- Can register user with wallet address
- Can login and receive JWT token
- Token required for protected endpoints

---

#### Step 4.2: Web3j Blockchain Integration ✅
**What we'll build together:**

1. **Generate Java Contract Wrapper**
```bash
# We'll use Web3j CLI
web3j generate solidity \
  -a src/main/resources/contracts/Upload.json \
  -o src/main/java \
  -p com.privex.backend.blockchain.contracts
```

2. **Web3jClient.java**
   - Connect to Alchemy
   - Load credentials
   - Initialize Web3j instance

3. **ContractService.java**
   - Load Upload contract
   - Call contract methods:
     - addFile(address, fileName, url)
     - allow(address, fileIds)
     - disallow(address)
     - display(address)
     - createGroup()
     - allowGroup()

4. **TransactionManager.java**
   - Handle transaction sending
   - Wait for confirmations
   - Error handling & retries

**Expected Result:**
- Can interact with deployed Sepolia contract
- Can read/write blockchain data
- Proper error handling

---

#### Step 4.3: IPFS Integration ✅
**What we'll build together:**

1. **PinataClient.java**
   - Upload file to Pinata
   - Get IPFS hash (CID)
   - Download file from IPFS
   - Unpin file

2. **IpfsService.java**
   - MultipartFile → IPFS
   - Stream file from IPFS
   - Manage pins

**Key Methods:**
```java
public class IpfsService {
    String uploadFile(MultipartFile file) throws IpfsException;
    byte[] downloadFile(String ipfsHash) throws IpfsException;
    boolean unpinFile(String ipfsHash);
}
```

**Expected Result:**
- Can upload files to IPFS via Pinata
- Can retrieve files
- Returns IPFS CID

---

#### Step 4.4: File Management APIs ✅
**What we'll build together:**

**FileController.java:**
```java
@RestController
@RequestMapping("/api/files")
public class FileController {
    
    @PostMapping("/upload")
    public ResponseEntity<FileResponse> uploadFile(
        @RequestParam("file") MultipartFile file,
        @RequestParam("fileName") String fileName
    );
    
    @GetMapping("/{fileId}")
    public ResponseEntity<byte[]> downloadFile(@PathVariable Long fileId);
    
    @GetMapping("/my-files")
    public ResponseEntity<List<FileResponse>> getMyFiles();
    
    @PostMapping("/{fileId}/grant")
    public ResponseEntity<ApiResponse> grantAccess(
        @PathVariable Long fileId,
        @RequestBody GrantAccessRequest request
    );
    
    @PostMapping("/{fileId}/revoke")
    public ResponseEntity<ApiResponse> revokeAccess(
        @PathVariable Long fileId,
        @RequestParam String userAddress
    );
    
    @DeleteMapping("/{fileId}")
    public ResponseEntity<ApiResponse> deleteFile(@PathVariable Long fileId);
}
```

**FileService.java - Upload Flow:**
```
1. Validate user authentication (JWT)
2. Upload file to IPFS → get IPFS hash
3. Register file on blockchain → get blockchain file ID
4. Save metadata to PostgreSQL (link blockchain ID)
5. Return file response
```

**Expected Result:**
- Full file upload/download working
- Metadata stored in DB
- Blockchain records created
- IPFS storage confirmed

---

#### Step 4.5: Access Control APIs ✅
**What we'll build together:**

**AccessController.java:**
```java
@RestController
@RequestMapping("/api/access")
public class AccessController {
    
    @PostMapping("/grant")
    public ResponseEntity<ApiResponse> grantAccess(
        @RequestBody GrantAccessRequest request
    );
    
    @PostMapping("/revoke")
    public ResponseEntity<ApiResponse> revokeAccess(
        @RequestBody RevokeAccessRequest request
    );
    
    @GetMapping("/my-shared-files")
    public ResponseEntity<List<FileResponse>> getSharedFiles();
    
    @GetMapping("/files-shared-with-me")
    public ResponseEntity<List<FileResponse>> getFilesSharedWithMe();
}
```

**AccessControlService.java - Grant Flow:**
```
1. Verify file ownership
2. Validate user to grant exists
3. Call blockchain contract.allow(userAddress, [fileIds])
4. Save access record in DB
5. Return success
```

**Expected Result:**
- Can grant access to specific files
- Can revoke access
- Blockchain enforces permissions
- DB tracks access history

---

#### Step 4.6: Group Management APIs ✅
**What we'll build together:**

**GroupController.java:**
```java
@RestController
@RequestMapping("/api/groups")
public class GroupController {
    
    @PostMapping("/create")
    public ResponseEntity<GroupResponse> createGroup(
        @RequestBody CreateGroupRequest request
    );
    
    @PostMapping("/{groupId}/add-member")
    public ResponseEntity<ApiResponse> addMember(
        @PathVariable Long groupId,
        @RequestParam String userAddress
    );
    
    @PostMapping("/{groupId}/share-files")
    public ResponseEntity<ApiResponse> shareFilesWithGroup(
        @PathVariable Long groupId,
        @RequestBody ShareFilesRequest request
    );
    
    @GetMapping("/my-groups")
    public ResponseEntity<List<GroupResponse>> getMyGroups();
}
```

**Expected Result:**
- Can create groups
- Can add members
- Can share files with group (all members get access)
- Blockchain records group sharing

---

### PHASE 5: Testing (Week 2, Days 1-2)

#### Step 5.1: Unit Tests ✅
```java
// Example: FileServiceTest.java
@ExtendWith(MockitoExtension.class)
class FileServiceTest {
    @Mock private FileMetadataRepository fileRepository;
    @Mock private BlockchainService blockchainService;
    @Mock private IpfsService ipfsService;
    
    @InjectMocks private FileService fileService;
    
    @Test
    void uploadFile_Success() {
        // Given
        MultipartFile mockFile = ...
        when(ipfsService.uploadFile(any())).thenReturn("QmHash123");
        when(blockchainService.registerFile(any(), any())).thenReturn(1L);
        
        // When
        FileResponse response = fileService.uploadFile(mockFile, "test.pdf");
        
        // Then
        assertNotNull(response);
        assertEquals("QmHash123", response.getIpfsHash());
        verify(fileRepository).save(any());
    }
}
```

**We'll write tests for:**
- All service methods
- Controller endpoints (MockMvc)
- Repository queries

**Target:** >80% coverage

#### Step 5.2: Integration Tests ✅
```java
@SpringBootTest
@TestContainers
class FileIntegrationTest {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15");
    
    @Autowired private TestRestTemplate restTemplate;
    
    @Test
    void fullFileUploadFlow() {
        // Test complete flow with real DB
    }
}
```

#### Step 5.3: API Documentation (Swagger) ✅
```java
@Configuration
@OpenAPIDefinition(
    info = @Info(
        title = "Privex 4.0 API",
        version = "1.0",
        description = "Blockchain-based secure file sharing platform"
    )
)
public class SwaggerConfig {
    // Swagger configuration
}
```

**Expected:** Access Swagger UI at `http://localhost:8080/swagger-ui.html`

---

### PHASE 6: Frontend Integration (Week 2, Days 3-4)

#### Step 6.1: Create API Service Layer ✅

**frontend/src/api/backend.js:**
```javascript
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_BACKEND_URL || 'http://localhost:8080/api';

const api = axios.create({
    baseURL: API_BASE_URL,
    headers: {
        'Content-Type': 'application/json'
    }
});

// JWT interceptor
api.interceptors.request.use(config => {
    const token = localStorage.getItem('authToken');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Error interceptor
api.interceptors.response.use(
    response => response,
    error => {
        if (error.response?.status === 401) {
            localStorage.removeItem('authToken');
            window.location.href = '/login';
        }
        return Promise.reject(error);
    }
);

export const authAPI = {
    register: (data) => api.post('/auth/register', data),
    login: (data) => api.post('/auth/login', data),
    getCurrentUser: () => api.get('/auth/me')
};

export const fileAPI = {
    upload: (formData) => api.post('/files/upload', formData, {
        headers: { 'Content-Type': 'multipart/form-data' }
    }),
    getMyFiles: () => api.get('/files/my-files'),
    download: (fileId) => api.get(`/files/${fileId}`, { responseType: 'blob' }),
    grantAccess: (fileId, data) => api.post(`/files/${fileId}/grant`, data),
    revokeAccess: (fileId, userAddress) => api.post(`/files/${fileId}/revoke`, null, {
        params: { userAddress }
    }),
    deleteFile: (fileId) => api.delete(`/files/${fileId}`)
};

export const groupAPI = {
    create: (data) => api.post('/groups/create', data),
    getMyGroups: () => api.get('/groups/my-groups'),
    addMember: (groupId, userAddress) => api.post(`/groups/${groupId}/add-member`, null, {
        params: { userAddress }
    }),
    shareFiles: (groupId, data) => api.post(`/groups/${groupId}/share-files`, data)
};
```

#### Step 6.2: Modify Existing Components ✅

**Replace ethers.js calls with backend API calls:**

**Before (Privex 3.0.1):**
```javascript
// Direct Web3 call
const contract = new ethers.Contract(contractAddress, abi, signer);
await contract.add(account, fileName, url);
```

**After (Privex 4.0):**
```javascript
// Backend API call
import { fileAPI } from '../api/backend';

const formData = new FormData();
formData.append('file', file);
formData.append('fileName', fileName);

await fileAPI.upload(formData);
```

#### Step 6.3: Update Environment Variables ✅

**.env.development:**
```
REACT_APP_BACKEND_URL=http://localhost:8080/api
```

**.env.production:**
```
REACT_APP_BACKEND_URL=https://privex-backend.onrender.com/api
```

**Expected Result:**
- Frontend uses backend APIs exclusively
- No direct Web3 calls from browser
- JWT authentication working
- File upload/download working

---

### PHASE 7: Deployment (Week 2, Days 5-6)

#### Step 7.1: Deploy Smart Contract to Sepolia ✅
```bash
# Already done in Phase 1
# Contract address: 0x...
```

#### Step 7.2: Deploy Backend to Render ✅

**Create Dockerfile:**
```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Render Setup:**
1. Create new Web Service
2. Connect GitHub repo
3. Root directory: `backend`
4. Build command: `docker build -t privex-backend .`
5. Start command: `docker run -p 8080:8080 privex-backend`
6. Environment variables:
   ```
   SPRING_PROFILES_ACTIVE=prod
   DATABASE_URL=<from Render PostgreSQL>
   ALCHEMY_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
   CONTRACT_ADDRESS=0x...
   PRIVATE_KEY=your_key
   PINATA_JWT=eyJ...
   JWT_SECRET=random_secret
   ```

#### Step 7.3: Deploy Frontend to Vercel ✅

**Vercel Setup:**
1. Connect GitHub repo
2. Root directory: `frontend`
3. Build command: `npm run build`
4. Environment variables:
   ```
   REACT_APP_BACKEND_URL=https://privex-backend.onrender.com/api
   ```
5. Deploy

**Expected URLs:**
- Backend: `https://privex-backend.onrender.com`
- Frontend: `https://privex4.vercel.app`

---

### PHASE 8: Documentation (Week 2, Day 7)

#### Step 8.1: Create Documentation ✅
- [ ] README.md (project overview)
- [ ] ARCHITECTURE.md (system design)
- [ ] API_DOCUMENTATION.md (endpoint details)
- [ ] DEPLOYMENT.md (deployment guide)
- [ ] INTERVIEW_GUIDE.md (Q&A for interviews)

#### Step 8.2: Resume Bullet Points ✅
(We'll create this together based on final implementation)

---

## 🔍 Key Features to Replicate from Privex 3.0.1

### ✅ Must-Have Features:
1. **User Authentication**
   - Wallet-based registration
   - JWT authentication
   - Role-based access

2. **File Management**
   - Upload to IPFS
   - Download from IPFS
   - File metadata storage
   - File listing

3. **Access Control**
   - Grant access to specific files
   - Revoke access
   - Verify permissions via blockchain
   - File-level granular permissions

4. **Group Features**
   - Create groups
   - Add members
   - Share files with groups
   - List groups

5. **Blockchain Integration**
   - All access control on-chain
   - Event listening
   - Transaction management

### ⭐ Enhanced Features (New in 4.0):
1. **Backend-First Architecture**
   - No Web3 calls from frontend
   - Centralized blockchain interaction
   - Better error handling

2. **Comprehensive API**
   - RESTful design
   - Swagger documentation
   - Standard HTTP responses

3. **Database Caching**
   - Fast metadata queries
   - Access history
   - User management

4. **Production-Ready**
   - Proper error handling
   - Logging
   - Health checks
   - Metrics

---

## 📆 Timeline Summary

| Week | Phase | Focus | Deliverable |
|------|-------|-------|-------------|
| 1, Day 1 | Phase 1 | Smart Contract | Deployed Sepolia contract |
| 1, Days 2-3 | Phase 2-3 | Backend Setup + DB | Running Spring Boot app |
| 1, Days 4-7 | Phase 4 | Core Implementation | All APIs working |
| 2, Days 1-2 | Phase 5 | Testing | 80%+ coverage |
| 2, Days 3-4 | Phase 6 | Frontend Integration | Working full-stack app |
| 2, Days 5-6 | Phase 7 | Deployment | Live on Render + Vercel |
| 2, Day 7 | Phase 8 | Documentation | Complete docs |

**Total Time:** ~2 weeks of focused work

---

## 🎯 Success Criteria

### Technical:
- [ ] All smart contract functions working
- [ ] Backend APIs functional (100%)
- [ ] Frontend integrated with backend
- [ ] Files uploaded to IPFS successfully
- [ ] Access control enforced by blockchain
- [ ] Group sharing working
- [ ] Deployed and accessible online
- [ ] 80%+ test coverage
- [ ] Swagger docs complete

### Interview Readiness:
- [ ] Can explain architecture end-to-end
- [ ] Can discuss design tradeoffs
- [ ] Can live-code key components
- [ ] Can debug common issues
- [ ] Understands blockchain integration deeply

---

## 💡 Key Differences: Privex 3.0.1 vs Privex 4.0

| Aspect | Privex 3.0.1 | Privex 4.0 |
|--------|--------------|------------|
| **Backend** | None / Minimal | Full Java/Spring Boot |
| **Web3 Integration** | Frontend (ethers.js) | Backend (Web3j) |
| **Database** | None | PostgreSQL with caching |
| **Authentication** | MetaMask only | JWT + MetaMask linking |
| **API** | Direct smart contract | RESTful APIs |
| **Deployment** | Frontend only | Full-stack (separated) |
| **Testing** | Frontend only | Backend + Frontend |
| **Documentation** | Basic README | Comprehensive docs |
| **Interview Value** | Medium | HIGH ⭐⭐⭐⭐⭐ |

---

## 🚀 Let's Start Building!

### Our Collaborative Approach:
1. **I'll guide you step-by-step** through each phase
2. **We'll build backend first** (Phases 1-5)
3. **Then integrate frontend** (Phase 6)
4. **Finally deploy** (Phase 7)
5. **Each step requires your approval** before proceeding

### Next Immediate Steps:
1. ✅ Review this build plan
2. ✅ Confirm you're ready to start
3. ✅ We'll begin with Phase 0: Environment Setup
4. ✅ Create project structure together
5. ✅ Move to Phase 1: Smart Contract deployment

---

## 📞 Questions to Answer Before We Start:

1. **Do you have Java 17 installed?**
2. **Do you have Maven installed?**
3. **Do you have PostgreSQL?** (or should we use Docker?)
4. **IDE preference?** (IntelliJ IDEA / VS Code)
5. **Have you created Alchemy account?**
6. **Have you created Pinata account?**
7. **Do you have Sepolia test ETH?**
8. **Ready to start TODAY?** 😊

Once you answer these, we'll proceed with creating the project structure!

---

**Status:** ✅ Build plan ready  
**Next:** Your confirmation to proceed!
