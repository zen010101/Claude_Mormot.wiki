
## 1. Core Questions Answered

### 1.1 Password Hash vs SCRAM StoredKey: What's the Difference?

**Problems with Traditional Password Hashing:**

```
Server stores: PasswordHash = H(password + salt)
```

Although hashing is irreversible, if an attacker gains database access:
- They can **directly use** `PasswordHash` for authentication (since this is what's compared during authentication)
- It's equivalent to "obtaining the key"

**SCRAM's Improvement:**

```
Server stores: StoredKey = H(ClientKey)
              ServerKey = HMAC(Hash, User|"Server Key")

Where: ClientKey = HMAC(Hash, User|"Client Key")
```

Even if the database is compromised, the attacker:
- Only has `StoredKey` (i.e., `H(ClientKey)`)
- Cannot reverse-engineer `ClientKey` (since H is irreversible)
- Cannot compute `ClientProof` (requires `ClientKey`)
- **Obtained the "lock" rather than the "key"**

### 1.2 Meaning and Result of H(ClientKey)

**Meaning of H(ClientKey):**
- `H` = SHA-256 hash function
- `ClientKey` = `HMAC-SHA256(MCF_Hash, User|"Client Key")`
- `StoredKey` = `SHA256(ClientKey)` — this is `H(ClientKey)`

**Result Format:**

```
#1$W$VYaNCqPtxbEzfA1X7yd_lraYtYusuve5XeFGNm3YbMldOIcLvrV2aCpgoT8NQ...
│├┴┤├┴────────────────────────────────────────────────────────────────┤
││ │ └── base64uri(StoredKey + ServerKey) = 86 characters
││ └──── salt (inherited from original MCF)
│└────── MCF algorithm identifier (1=SHA256crypt, 2b=BCrypt, scrypt=SCrypt, ...)
└─────── '#' prefix indicates SCRAM-MCF format
```

**Actual Example:**

| Format                     | Prefix | Description               |
|----------------------------|--------|---------------------------|
| `$5$rounds=5000$salt$hash` | `$`    | Standard MCF (old)        |
| `#5$rounds=5000$salt$...`  | `#`    | SCRAM-MCF (new)           |

### 1.3 Format Distinction

| Feature         | Standard MCF                        | SCRAM-MCF                               |
|-----------------|-------------------------------------|-----------------------------------------|
| Prefix          | `$`                                 | `#`                                     |
| Stored Content  | `$algo$params$salt$checksum`        | `#algo$params$salt$storedkey+serverkey` |
| Security        | Can authenticate directly if leaked | Cannot authenticate if leaked           |
| Purpose         | Simple password verification        | Mutual authentication                   |

### 1.4 ScramPersistedKey Default Algorithm

From source code `mormot.rest.core.pas:3764`:

```pascal
procedure TAuthUser.SetPassword(const aPasswordPlain: RawUtf8;
  aModularCrypt: TModularCryptFormat; aMutualAuth: boolean);
```

**Must explicitly specify algorithm**, no default value. Recommended:

| Algorithm          | Identifier         | Recommendation | Description                  |
|--------------------|--------------------|----------------|------------------------------|
| `mcfBCrypt`        | `$2b$`             | Recommended    | CPU-intensive, 4KB memory    |
| `mcfBCryptSha256`  | `$bcrypt-sha256$`  | Recommended    | BCrypt + SHA256 combination  |
| `mcfSCrypt`        | `$scrypt$`         | Most secure    | Memory-intensive, 64MB RAM   |
| `mcfSha256Crypt`   | `$5$`              | Average        | Good compatibility           |
| `mcfSha512Crypt`   | `$6$`              | Average        | Good compatibility           |

### 1.5 Enabling BCrypt/SCrypt Algorithms

**Important:** BCrypt and SCrypt algorithms require explicitly including the `mormot.crypt.other` unit.

**Modular Design Principle:**

mORMot2 uses a modular on-demand loading design, with BCrypt/SCrypt implementations in an optional unit:

```
mormot.crypt.core.pas     → Declares callback variable BCrypt: function(...) = nil
mormot.crypt.other.pas    → initialization: BCrypt := @BCryptHash
mormot.crypt.secure.pas   → if Assigned(BCrypt) then BCrypt(...)
```

**How to Enable:**

```pascal
uses
  mormot.core.base,
  mormot.crypt.core,
  mormot.crypt.other,   // <-- Add this line to enable BCrypt/SCrypt
  mormot.crypt.secure;
```

**Algorithm Dependencies:**

| Algorithm        | Required Unit           | Notes                          |
|------------------|-------------------------|--------------------------------|
| `mcfSha256Crypt` | `mormot.crypt.secure`   | Always available               |
| `mcfSha512Crypt` | `mormot.crypt.secure`   | Always available               |
| `mcfPbkdf2Sha256`| `mormot.crypt.secure`   | Always available               |
| `mcfBCrypt`      | `mormot.crypt.other`    | Requires explicit inclusion    |
| `mcfBCryptSha256`| `mormot.crypt.other`    | Requires explicit inclusion    |
| `mcfSCrypt`      | `mormot.crypt.other`    | Requires explicit inclusion    |

**Design Benefits:**

1. **On-demand loading** - Projects not using BCrypt can reduce compiled binary size
2. **Zero configuration** - Just add one line to uses clause to activate
3. **Backward compatible** - Does not affect existing code using SHA256Crypt

**Checking if BCrypt is Available:**

```pascal
uses
  mormot.crypt.core;

if Assigned(BCrypt) then
  WriteLn('BCrypt is available')
else
  WriteLn('BCrypt not available - add mormot.crypt.other to uses');
```

---

## 2. Security Mechanisms Explained

### 2.1 Preventing Man-in-the-Middle Attacks (MITM)

**Mutual Authentication Mechanism:**

1. **Client Authenticates Server**:
   - Server must return correct `ServerProof`
   - `ServerProof = HMAC(ServerKey XOR ClientSignature, AuthMessage)`
   - Only a server with the correct `ServerKey` can compute this

2. **Server Authenticates Client**:
   - Client must provide correct `ClientProof`
   - `ClientProof = ClientKey XOR ClientSignature`
   - Only a client knowing the password can compute this

**Code Verification (Client Verifies Server)**:

```pascal
// mormot.rest.client.pas:1404-1409
if ScramClientServerAuth(mcfhash, User.LogonName,
      Sender.fSession.ScramServerProof, clientsign) then
  // Server authentication successful
  User.PasswordHashHexa := '#'
else
  result := ''; // Server authentication failed, reject connection
```

### 2.2 Preventing Replay Attacks

**Triple Nonce Protection:**

| Nonce Type         | Source         | Purpose                           |
|--------------------|----------------|-----------------------------------|
| `ServerNonce`      | Server-generated | Unique for each auth request    |
| `ClientNonce`      | Client-generated | 128-bit random number           |
| `ConnectionNonce`  | Connection binding | `rsoPerConnectionNonce` option|

**Authentication Message Binding:**

```pascal
// AuthMessage contains all nonces
ScramClientProof(mcfhash, User.LogonName, clientsign,
  [Model.Root, servernonce, clientnonce, User.LogonName]);
```

- Even if an attacker captures complete authentication packets
- The `ServerNonce` changes on the next authentication
- Old `ClientProof` cannot pass verification

### 2.3 What Can Be Captured from Network Traffic?

**Data Transmitted Over Network:**

| Stage   | Transmitted Content                | Can Password Be Obtained? |
|---------|-----------------------------------|----------------------------|
| Request 1 | `username`, `mcf=1`             | No                         |
| Response 1 | `ServerNonce`, `MCF format`     | No                        |
| Request 2 | `ClientProof`, `ClientNonce`     | No                        |
| Response 2 | `ServerProof`, `SessionID`      | No                        |

**Packet Capture Tools Can See:**

```
GET /root/auth?username=Admin&mcf=1
→ {"result":"a1b2c3d4...","mcf":"#5$rounds=5000$xyz$"}

GET /root/auth?username=Admin&password=e5f6g7h8...&clientnonce=abc123...
→ {"result":"1-abcdef","proof":"i9j0k1l2..."}
```

**Cannot Obtain:**
- Original password (never transmitted)
- `ClientKey` (only used for computation, not transmitted)
- `MCF Hash` (only used for computation, not transmitted)

**Important Prerequisite**: Must use **HTTPS**, otherwise MITM attacks can modify the authentication flow.

---

## 3. Authentication Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Database

    Note over C,S: Stage 1: Obtain Server Parameters

    C->>S: GET /auth?username=Admin&mcf=1
    S->>DB: Query user PasswordHashHexa
    DB-->>S: &#35;5$rounds=5000$salt$StoredKey+ServerKey
    S->>S: Generate ServerNonce
    S-->>C: {"result":"ServerNonce","mcf":"&#35;5$rounds=5000$salt$"}

    Note over C,S: Stage 2: Client Computes Proof

    C->>C: Generate ClientNonce (128-bit random)
    C->>C: MCFHash = ModularCryptHash(mcf_format, password)
    C->>C: ClientKey = HMAC(MCFHash, User|"Client Key")
    C->>C: StoredKey = SHA256(ClientKey)
    C->>C: AuthMessage = Root|ServerNonce|ClientNonce|User
    C->>C: ClientSignature = HMAC(StoredKey, AuthMessage)
    C->>C: ClientProof = ClientKey XOR ClientSignature

    C->>S: GET /auth?username=Admin&password=ClientProof&clientnonce=xxx

    Note over C,S: Stage 3: Server Verifies and Responds

    S->>S: Decode StoredKey, ServerKey from PasswordHashHexa
    S->>S: AuthMessage = Root|ServerNonce|ClientNonce|User
    S->>S: ClientSignature = HMAC(StoredKey, AuthMessage)
    S->>S: CandidateClientKey = ClientProof XOR ClientSignature
    S->>S: Verify: SHA256(CandidateClientKey) == StoredKey ?

    alt Verification Successful
        S->>S: ServerProof = HMAC(ServerKey XOR ClientSignature, AuthMessage)
        S->>S: Create Session, generate PrivateKey
        S-->>C: {"result":"SessionID-PrivateKey","proof":"ServerProof"}
    else Verification Failed
        S-->>C: {"result":"","errortext":"Invalid password"}
    end

    Note over C,S: Stage 4: Client Verifies Server

    C->>C: ServerKey = HMAC(MCFHash, User|"Server Key")
    C->>C: ExpectedProof = HMAC(ServerKey XOR ClientSignature, AuthMessage)
    C->>C: Verify: ServerProof == ExpectedProof ?

    alt Server Authentication Successful
        C->>C: Save SessionID, PrivateKey
        Note over C: Authentication complete, begin normal communication
    else Server Authentication Failed
        C->>C: Abort connection (possible MITM attack)
    end
```

---

## 4. Comparison with SSL/TLS Handshake

| Feature           | SSL/TLS                           | SCRAM-MCF                      |
|-------------------|-----------------------------------|--------------------------------|
| Purpose           | Transport encryption + Server auth | Application-layer user auth   |
| Server Auth       | Certificate + CA trust chain      | ServerProof + shared secret    |
| Client Auth       | Optional (client certificate)     | Mandatory (ClientProof)        |
| Key Exchange      | DH/ECDH algorithms                | Password-based derivation      |
| Session Key       | Randomly generated                | Derived from auth process      |
| Replay Prevention | Sequence number + timestamp       | Nonce                          |

**Best Practice: HTTPS + SCRAM-MCF Dual Protection**

---

## 5. Code Usage Examples

### 5.1 Server-Side: Create User

```pascal
uses
  mormot.core.base,
  mormot.orm.core,
  mormot.rest.core,
  mormot.rest.server,
  mormot.rest.sqlite3,
  mormot.crypt.core,
  mormot.crypt.other,   // <-- Enable BCrypt/SCrypt support
  mormot.crypt.secure;

procedure CreateUser(Server: TRestServerDB);
var
  User: TAuthUser;
begin
  User := TAuthUser.Create;
  try
    User.LogonName := 'admin';
    User.DisplayName := 'Administrator';
    User.GroupRights := TAuthGroup(1); // Admin group

    // Store password in SCRAM-MCF format
    // Parameters: password, MCF algorithm, enable mutual authentication
    User.SetPassword('MySecretPassword', mcfBCrypt, {aMutualAuth=}True);

    // PasswordHashHexa is now: #2b$12$salt$StoredKey+ServerKey
    Server.Orm.Add(User, True);
  finally
    User.Free;
  end;
end;
```

> **Note**: Using `mcfBCrypt` or `mcfSCrypt` requires including `mormot.crypt.other` in uses,
> otherwise `SetPassword` will silently fail. See section 1.5 for details.

### 5.2 Server-Side: Enable Connection-Bound Nonce

```pascal
uses
  mormot.rest.server;

procedure ConfigureServer(Server: TRestServer);
begin
  // Enable per-connection unique Nonce for enhanced security
  Server.Options := Server.Options + [rsoPerConnectionNonce];

  // Note: This option is incompatible with TPublicRelay
  // If using nginx proxy, configure:
  // proxy_set_header X-Conn-ID $connection;
end;
```

### 5.3 Client-Side: Connection Authentication

```pascal
uses
  mormot.rest.http.client;

function ConnectToServer: TRestHttpClient;
begin
  Result := TRestHttpClient.Create('https://server.example.com', '443', Model);

  // Use 'mcf' flag to enable SCRAM-MCF authentication
  // Framework will automatically:
  // 1. Detect MCF algorithms supported by server
  // 2. Execute complete SCRAM handshake
  // 3. Verify server identity
  if not Result.SetUser('admin', 'MySecretPassword', {passModularCrypt=}True) then
  begin
    Result.Free;
    raise Exception.Create('Authentication failed');
  end;
end;
```

### 5.4 Migrate Existing Passwords

```pascal
procedure MigrateToScramMcf(Rest: TRestServer);
var
  User: TAuthUser;
  Users: TObjectList;
  i: Integer;
  PlainPassword: RawUtf8;
begin
  Users := Rest.Orm.RetrieveList(TAuthUser, '', []);
  try
    for i := 0 to Users.Count - 1 do
    begin
      User := TAuthUser(Users[i]);

      // Skip already migrated users
      if User.PasswordHashHexa[1] = '#' then
        Continue;

      // Note: Need original password for migration
      // Usually done during next user login
      PlainPassword := GetPlainPasswordSomehow(User);

      User.SetPassword(PlainPassword, mcfBCrypt, True);
      Rest.Orm.Update(User);

      FillZero(PlainPassword); // Clear sensitive data
    end;
  finally
    Users.Free;
  end;
end;
```

---

## 6. Security Summary

| Attack Type        | Protection Mechanism                       | Effectiveness   |
|--------------------|--------------------------------------------|-----------------|
| Password Leak      | StoredKey is irreversible                  | Full protection |
| Database Leak      | Cannot reverse ClientKey from StoredKey    | Full protection |
| MITM Attack        | Mutual authentication + HTTPS              | Full protection |
| Replay Attack      | ServerNonce + ClientNonce + ConnectionID   | Full protection |
| Brute Force        | MCF algorithms (BCrypt/SCrypt) compute-intensive | Strong protection |
| Rainbow Table      | Random salt + username binding             | Full protection |
| Key Swap Attack    | ClientKey/ServerKey bound to username      | Full protection |

---

## 7. References

- RFC 5802: SCRAM (Salted Challenge Response Authentication Mechanism)
- RFC 7677: SCRAM-SHA-256
- draft-bouchez-kitten-scram-mcf-01: SCRAM-MCF Extension Proposal
- mORMot2 Source Code: `mormot.crypt.secure.pas`, `mormot.rest.client.pas`, `mormot.rest.server.pas`
- Original Blog Post: https://blog.synopse.info/?post/2025/11/08/REST-Authentication

---

## Appendix A: HMAC Explained

### A.1 What is HMAC?

**HMAC (Hash-based Message Authentication Code)** = Keyed hash function

```
HMAC(Key, Message) → Fixed-length authentication code
```

### A.2 Purpose of HMAC

| Use Case          | Description                                      |
|-------------------|--------------------------------------------------|
| Message Authentication | Verify message hasn't been tampered with    |
| Identity Verification | Only holder of key can generate correct HMAC |
| Key Derivation    | Derive multiple sub-keys from one master key     |

### A.3 HMAC Algorithm Steps

**Mathematical Formula:**

```
HMAC(K, M) = H( (K' ⊕ opad) || H( (K' ⊕ ipad) || M ) )

Where:
  H     = Hash function (e.g., SHA-256)
  K'    = Key (padded to hash block size, e.g., 64 bytes)
  ipad  = 0x36 repeated 64 times
  opad  = 0x5C repeated 64 times
  ⊕     = XOR (exclusive or)
  ||    = Concatenation
```

**Flow Diagram:**

```
Input: Key, Message
     │              │
     ▼              │
┌─────────────┐     │
│ Step 1:     │     │
│ Key Prep    │     │
│ K' = pad(K) │     │
└──────┬──────┘     │
       │            │
  ┌────┴────┐       │
  ▼         ▼       ▼
K'⊕ipad   K'⊕opad │
  │         │       │
  │         │       │
  ▼         │       ▼
┌─────────────────────────┐
│ Step 2: Inner Hash      │
│ inner = H(K'⊕ipad || M)│
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────────┐
│ Step 3: Outer Hash          │
│ HMAC = H(K'⊕opad || inner) │
└───────────┬─────────────────┘
            │
            ▼
      HMAC Output
   (e.g., 32 bytes for SHA-256)
```

**Detailed Step Explanation:**

| Step | Operation                   | Description                                        |
|------|-----------------------------|----------------------------------------------------|
| 1    | Key preprocessing           | Hash if too long, pad with 0x00 to block size      |
| 2    | Generate inner_key          | `K' XOR ipad` (ipad = 0x363636...)                 |
| 3    | Generate outer_key          | `K' XOR opad` (opad = 0x5C5C5C...)                 |
| 4    | Inner hash                  | `H(inner_key \|\| Message)`                          |
| 5    | Outer hash                  | `H(outer_key \|\| inner result)`                     |

### A.4 Is HMAC Reversible?

**Irreversible**, because:

| Feature           | Description                                        |
|-------------------|----------------------------------------------------|
| Based on hash     | SHA-256 etc. are inherently irreversible           |
| Double hashing    | Inner and outer layers further enhance security    |
| One-way function  | Cannot reverse-engineer Key or Message from HMAC   |
| Collision-resistant | Nearly impossible to find two inputs with same output |

### A.5 Why Use HMAC Instead of Hash(Key + Message)?

**Security Issues with Direct Concatenation:**

```
// Dangerous approach
Hash(Key || Message)  // Vulnerable to length extension attack
Hash(Message || Key)  // Vulnerable to collision attacks
```

**Length Extension Attack Example:**

```
Known: H(secret || "data") = hash1
Attacker can compute: H(secret || "data" || padding || "evil") = hash2
Without knowing secret!
```

**HMAC's Protection:**

- Double-layer hash structure breaks length extension
- Inner and outer use different key transformations (ipad/opad)
- Even knowing HMAC output, cannot construct new valid HMAC

### A.6 HMAC Application in SCRAM

```pascal
// mormot.crypt.secure.pas:5137-5139
// Derive keys from MCF Hash

ClientKey = HMAC(MCF_Hash, User || "|" || "Client Key")
ServerKey = HMAC(MCF_Hash, User || "|" || "Server Key")
StoredKey = SHA256(ClientKey)
```

**Why Bind Username?**

Prevents **Key Swap Attack**:
- Attacker cannot use user A's ClientKey for user B
- Because HMAC input includes username, different users produce completely different keys

### A.7 HMAC Code Example in mORMot

```pascal
uses
  mormot.core.base,
  mormot.crypt.core,
  mormot.crypt.secure;

var
  Key, Msg: RawUtf8;
  Result256: THash256;
begin
  Key := 'my-secret-key';
  Msg := 'Hello, World!';

  // Calculate HMAC-SHA256
  HmacSha256(Key, Msg, Result256);

  WriteLn('HMAC-SHA256: ', Sha256DigestToString(Result256));
  // Output: HMAC-SHA256: cf3141611e22ea26a9cac6fe41d941274dd6653622c83cba13972d177bd69699
end;
```

### A.8 HMAC Summary

| Question                | Answer                                                          |
|-------------------------|-----------------------------------------------------------------|
| What is HMAC?           | Keyed hash for message authentication and key derivation       |
| Main steps?             | Key padding → XOR ipad → inner hash → XOR opad → outer hash    |
| Reversible?             | **Irreversible**                                                |
| Difference from hash?   | Requires key, resists length extension attacks                  |
| Role in SCRAM?          | Derive ClientKey/ServerKey, bind username to prevent Key Swap   |

> **One-line summary**: HMAC = Keyed irreversible hash that proves "I know this key" without revealing the key itself.

---

## Appendix B: SCRAM Computation Process Explained

### B.1 Meaning of `|` Separator

In SCRAM formulas, `|` represents **string concatenation**, using `|` as separator.

```pascal
// mormot.crypt.secure.pas:5137
HmacSha256U(pointer(Hash), length(Hash), [User, 'Client Key'], clientkey, '|');
//                                        ↑_______________↑                ↑
//                                           String array            Separator
```

**Example:**

```
User = "admin"

User|"Client Key" = "admin|Client Key"  // Actual concatenation result
```

### B.2 AuthMessage Composition

```
AuthMessage = Root|ServerNonce|ClientNonce|User
```

**Actual Value Example:**

```
Root        = "api"
ServerNonce = "a1b2c3d4e5f6..."
ClientNonce = "xyz789abc123..."
User        = "admin"

AuthMessage = "api|a1b2c3d4e5f6...|xyz789abc123...|admin"
```

**Purpose of Each Component:**

| Component   | Example Value        | Security Purpose                 |
|-------------|----------------------|----------------------------------|
| Root        | `"api"`              | Bind to specific API endpoint    |
| ServerNonce | `"a1b2c3d4..."`      | Prevent replay, unique per auth  |
| ClientNonce | `"xyz789..."`        | Prevent replay + server forgery  |
| User        | `"admin"`            | Bind user identity               |

### B.3 StoredKey: Consistency Between Client and Server

**Core Question**: Are the StoredKeys computed by client and server identical?

**Answer: Completely identical!**

```
┌─────────────────────────────────────────────────────────────────┐
│               Server-Side (During User Creation)                │
│                    Plain password known                         │
├─────────────────────────────────────────────────────────────────┤
│  MCF_Hash  = ModularCryptHash("MyPassword")                     │
│  ClientKey = HMAC(MCF_Hash, "admin|Client Key")                 │
│  StoredKey = SHA256(ClientKey)  ───────┐                        │
│  ServerKey = HMAC(MCF_Hash, "admin|Server Key")                 │
│                                        │                        │
│  Database stores: "#2b$...$" + Base64(StoredKey + ServerKey)    │
└────────────────────────────────────────┼────────────────────────┘
                                         │
                                  Exactly same
                                         │
┌────────────────────────────────────────┼────────────────────────┐
│              Client-Side (During Auth) │                        │
│                   Plain password known │                        │
├─────────────────────────────────────────────────────────────────┤
│  MCF_Hash  = ModularCryptHash("MyPassword")  ← Same algorithm   │
│  ClientKey = HMAC(MCF_Hash, "admin|Client Key")                 │
│  StoredKey = SHA256(ClientKey)  ───────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

### B.4 "Client Key" is Not a Secret

**Common Misconception**: Thinking `"Client Key"` is client's private data.

**Fact**: `"Client Key"` and `"Server Key"` are **fixed string constants defined by RFC 5802**, completely public!

```pascal
// Server and client use same constants
ClientKey = HMAC(MCF_Hash, User || "|" || "Client Key")  // "Client Key" is fixed string
ServerKey = HMAC(MCF_Hash, User || "|" || "Server Key")  // "Server Key" is fixed string
```

| Name            | Type          | Description                                     |
|-----------------|---------------|-------------------------------------------------|
| `"Client Key"`  | Public constant | Label for deriving client-specific key        |
| `"Server Key"`  | Public constant | Label for deriving server-specific key        |
| `MCF_Hash`      | Derived value | Computed from password, both sides can compute |
| `ClientKey`     | Secret        | HMAC output, only computable with password     |

### B.5 How Server Computes StoredKey

**Complete Flow (During User Creation):**

```
Input: Username = "admin", Password = "MyPassword", Algorithm = mcfBCrypt

Step 1: Compute MCF Hash
        MCF_Hash = ModularCryptHash(mcfBCrypt, "MyPassword")
        → "$2b$06$randomsalt$bcrypthashresult..."

Step 2: Derive ClientKey
        ClientKey = HMAC-SHA256(MCF_Hash, "admin|Client Key")
                                          ↑____↑__________↑
                                          Username  Fixed constant
        → 32 bytes binary

Step 3: Compute StoredKey
        StoredKey = SHA256(ClientKey)
        → 32 bytes

Step 4: Derive ServerKey
        ServerKey = HMAC-SHA256(MCF_Hash, "admin|Server Key")
        → 32 bytes

Step 5: Combine and Store
        PasswordHashHexa = "#2b$06$salt$" + Base64Uri(StoredKey + ServerKey)
                           ↑____________↑   ↑__________________________↑
                           MCF format prefix  86 characters (64 bytes → base64)
```

### B.6 Complete Key Derivation Diagram

```
                        Password "MyPassword"
                              │
                              ▼
                    ┌───────────────────┐
                    │  ModularCryptHash │
                    │  (BCrypt/SCrypt)  │
                    └─────────┬─────────┘
                              │
                              ▼
                          MCF_Hash
                    "$2b$06$salt$hash..."
                              │
            ┌─────────────────┴─────────────────┐
            │                                   │
            ▼                                   ▼
    HMAC(MCF_Hash,                      HMAC(MCF_Hash,
     "admin|Client Key")                 "admin|Server Key")
      ↑____↑__________↑                   ↑____↑_________↑
      Username Fixed constant              Username Fixed constant
            │                                   │
            ▼                                   ▼
        ClientKey                           ServerKey
        (32 bytes)                          (32 bytes)
            │                                   │
            ▼                                   │
       SHA256(ClientKey)                        │
            │                                   │
            ▼                                   ▼
        StoredKey ─────────────┬────────── ServerKey
        (32 bytes)             │           (32 bytes)
                               │
                               ▼
                    Base64Uri(StoredKey + ServerKey)
                          (86 characters)
                               │
                               ▼
                    PasswordHashHexa (Database)
                    "#2b$06$salt$<86-char base64>"
```

### B.7 Verification Logic During Authentication

```
┌─────────────────────────────────────────────────────────────────┐
│ Server Verification Steps After Receiving ClientProof           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Read from database: StoredKey, ServerKey                    │
│                                                                 │
│  2. Compute ClientSignature:                                    │
│     ClientSignature = HMAC(StoredKey, AuthMessage)              │
│                                                                 │
│  3. Recover ClientKey:                                          │
│     CandidateClientKey = ClientProof XOR ClientSignature        │
│                                                                 │
│  4. Verify:                                                     │
│     CandidateStoredKey = SHA256(CandidateClientKey)             │
│                                                                 │
│     if CandidateStoredKey == StoredKey then                     │
│       Authentication successful!                                │
│     else                                                        │
│       Authentication failed                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Why This Verification Works?**

```
Correct password case:
  Client's ClientKey = Server's original ClientKey
  → SHA256(client ClientKey) = SHA256(server ClientKey) = StoredKey ✓

Incorrect password case:
  Client's ClientKey ≠ Server's original ClientKey
  → SHA256(client ClientKey) ≠ StoredKey ✗
```

### B.8 Key Concept Summary

| Concept           | Secret? | Who Knows                        | Description                         |
|-------------------|---------|----------------------------------|-------------------------------------|
| Password          | Secret  | User, server during creation     | Not stored after authentication     |
| `"Client Key"`    | Public  | Everyone                         | Fixed string defined by RFC 5802    |
| `"Server Key"`    | Public  | Everyone                         | Fixed string defined by RFC 5802    |
| MCF_Hash          | Derived | Those who know password          | Computable from password            |
| ClientKey         | Secret  | Those who know password          | HMAC output, not stored             |
| StoredKey         | Stored  | Server database                  | H(ClientKey), irreversible          |
| ServerKey         | Stored  | Server database                  | Used to generate ServerProof        |
| ClientProof       | Transmitted | Visible on network           | Cannot reverse-engineer ClientKey   |
| ServerProof       | Transmitted | Visible on network           | Used by client to verify server     |
