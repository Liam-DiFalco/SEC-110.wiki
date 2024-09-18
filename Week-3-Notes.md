Module 3: Fundamentals of Cryptography


Steganography: Hiding the Message

    Steganography hides the existence of data.
    An image, audio, or video file can contain hidden messages embedded in the file.
    This is achieved by dividing data and hiding it in unused portions of the file.
    A common scheme is to hide data in the file header fields or between sections of metadata.

Cryptography: Hiding the Meaning

    Cryptography is the practice of transforming ("scrambling") information so its meaning cannot be understood by unauthorized parties.
    Methods include:
        Transposition: Rearranging letters of the message.
        Substitution: Replacing one letter with another.

    The process of changing the original text into a scrambled message is encryption (the reverse process is decryption).
    Key terminology:
        Plaintext: Unencrypted data input for encryption or output of decryption.
        Ciphertext: Scrambled, unreadable output of encryption.
        Cleartext: Unencrypted data that is not meant to be encrypted.

    Cryptographic algorithm (cipher): A procedure based on a mathematical formula used for encryption and decryption.
    Key: A mathematical value entered into the algorithm to produce ciphertext or decrypt a message.
    Critical: One or more elements must be kept secret, especially the key.

Benefits of Cryptography

    Confidentiality: Ensures only authorized parties can view it.
    Integrity: Ensures information is correct and unaltered.
    Authentication: Verifies the sender through cryptography.
    Nonrepudiation: Proves a user performed an action.
    Obfuscation: Makes something obscure or unclear.
    Security through obscurity: Secures a system by hiding its workings from outsiders.

    Three categories of cryptographic algorithms:
        Hash algorithms
        Symmetric cryptographic algorithms
        Asymmetric cryptographic algorithms

Variations of Algorithms

    One-time pad (OTP): Combines plaintext with a random key.
    Stream cipher: Replaces one character with another.
    Block cipher: Manipulates an entire block of plaintext at one time.
    Sponge function: Takes a string of any length and returns a variable-length string.

Hash Algorithms

    A hash algorithm creates a unique "digital fingerprint" of a set of data (called a digest).
    It is one-way, meaning the digest cannot be reversed to reveal the original data.
    A secure hashing algorithm has:
        Fixed size
        Uniqueness
        Originality
        Irreversibility

    Secure hash algorithms:
        Secure Hash Algorithm (SHA)
        RipeMD
        Whirlpool
    Hashing is often used to verify that data has not been altered.

Symmetric Cryptographic Algorithms

    Symmetric cryptographic algorithms: Use the same key for encryption and decryption.
    Also known as private key cryptography.
    Some strong symmetric algorithms include:
        Advanced Encryption Standard (AES)
        Blowfish
        Twofish

Asymmetric Cryptographic Algorithms

    Asymmetric cryptographic algorithms: Use two keys (public and private) for encryption and decryption.
    Public key is freely distributed, while the private key is kept secret.
    Common examples:
        RSA
        Elliptic Curve Cryptography (ECC)

    File-level encryption: Encrypt or decrypt files one by one.
    Disk encryption: Encrypts the entire hard drive (e.g., BitLocker).
    Database encryption: Uses methods like plug-ins or Transparent Data Encryption (TDE).

Hardware Encryption

    Self-encrypting drives (SEDs): Protect all data written to the drive.
    Hardware Security Module (HSM): External cryptographic device with key storage.
    Trusted Platform Module (TPM): Provides cryptographic services and supports asymmetric encryption.

Limitations of Cryptography

    Adding cryptography to low-power devices or those with fast response times can be challenging due to resource constraints.

Attacks on Cryptography

    Algorithm attacks and collision attacks are common.
    Downgrade attacks: Force a system to use less secure modes.
    Collision attacks: Find two inputs that produce the same hash.

