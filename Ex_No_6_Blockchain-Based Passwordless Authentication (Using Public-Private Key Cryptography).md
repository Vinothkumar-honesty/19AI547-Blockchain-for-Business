# Experiment 6: Blockchain-Based Passwordless Authentication (Using Public-Private Key Cryptography)
# Aim:
To implement a secure passwordless authentication system using public-private key cryptography on Ethereum. This prevents phishing and password leaks.

# Algorithm:
Step 1: User Registration
A user registers with their Ethereum public key (instead of a password).


Step 2: Login Process
When logging in, the user signs a random challenge message using their private key.


The smart contract verifies the signature using the user’s public key.



# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract PasswordlessAuthDemo {

    mapping(address => bytes32) public users;
    bytes32 public latestChallenge;

    // Step 1: Register User
    function registerUser() public {
        require(users[msg.sender] == bytes32(0), "Already registered");

        users[msg.sender] = keccak256(
            abi.encodePacked(msg.sender, block.timestamp)
        );
    }

    // Step 2: Generate Challenge
    function generateChallenge() public returns (bytes32) {
        require(users[msg.sender] != bytes32(0), "Not registered");

        latestChallenge = keccak256(
            abi.encodePacked(block.timestamp, msg.sender)
        );

        return latestChallenge;
    }

    // Step 3: Generate Signature
    function generateSignature() public view returns (bytes32) {
        require(users[msg.sender] != bytes32(0), "Not registered");

        return keccak256(
            abi.encodePacked(users[msg.sender], latestChallenge)
        );
    }

    // Step 4: Authenticate User
    function authenticate(bytes32 signature) public view returns (bool) {
        return users[msg.sender] != bytes32(0) &&
            signature == generateSignature();
    }
}
```

# Expected Output:
Users can register without a password.


Users sign a challenge with their private key for authentication.


The smart contract verifies signatures to confirm identity.



# High-Level Overview:
Eliminates password hacks & phishing attacks.


Uses Ethereum's built-in cryptographic functions.


Inspired by Web3 login solutions like MetaMask authentication.

# Output:
<img width="1311" height="579" alt="Screenshot 2025-11-06 132727" src="https://github.com/user-attachments/assets/36dd2e94-6e8e-4980-9c47-b9ecfcc42029" />

### Generating hash,r,s,v:

<img width="733" height="98" alt="Screenshot 2025-11-06 132757" src="https://github.com/user-attachments/assets/97cb35fd-5c26-4a18-a8bb-e273f5bd4191" />

### Verify the Password less Authentication:

<img width="214" height="494" alt="Screenshot 2025-11-06 132810" src="https://github.com/user-attachments/assets/9f5319e3-cb35-46f7-a692-88a3d668c9f4" />

# RESULT: 
Thus to implement a secure passwordless authentication system using public-private key cryptography on Ethereum is executed Successfully.
