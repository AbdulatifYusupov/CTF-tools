# CTF-tools

Cryptanalysis and steganography utilities. Each tool lives in its own directory on `main`.

### Available Tools

* **[xor-brute-decoder](xor-brute-decoder)** (`C++17`, `Qt 6`)  
  XOR brute-force and cryptanalysis: single/multi-byte XOR, smart mode, known-plaintext attacks, `ADD`/`SUB`, `ROL`/`ROR`.

* **[stego-kripto-tool](stego-kripto-tool)** (`C++20`)  
  Steganography + post-quantum cryptography: `ML-KEM-768` + `ChaCha20-Poly1305`, Adaptive LSB, Block DCT, Audio LSB.

### Usage

```bash
git clone https://github.com/AbdulatifYusupov/CTF-tools.git
cd CTF-tools

# Build the tool you need from its directory
cd xor-brute-decoder
# or
cd stego-kripto-tool
```

Build and run instructions are in each tool's README.
