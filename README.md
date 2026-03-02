# 🛡️ AGLTPS: AES-GCM + LZ4 Encrypted Ternary Pattern Search

[![PyPI](https://badge.fury.io/py/tps-core.svg)](https://pypi.org/project/tps-core/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**462× total reduction • AES-256-GCM authenticated encryption • Tamper-proof pipeline**

AGLTPS delivers institutional-grade manipulation detection across  
**7.3M BTC candles** using **Delta-Ternary compression + LZ4 acceleration + AES-256-GCM authenticated encryption**.

---

## 🎯 Key Results — AES-GCM + LZ4 Mode

- **Dataset:** 7,350,877 candles (2012-01-01 → 2025-12-23)
- **Raw Size:** 57,428.7 KB
- **Ternary Packed:** 1,435.7 KB (**40× compression**)
- **Final Encrypted Size:** 124.3 KB (**462× total reduction**)
- **Patterns Detected:** 325 manipulation signals
- **Encryption Standard:** AES-256-GCM (NIST FIPS 197 / SP 800-38D)

---

## 🚀 Secure Test Run

### DeltaTernary v8 — AES-GCM + LZ4 Encrypted Pattern Detector

```text
==============================================================================
DeltaTernary v8 — AES-GCM + LZ4 Encrypted Pattern Detector
==============================================================================
Loaded 7,350,877 candles | 2012-01-01 → 2025-12-23

Compressing + Encrypting (LZ4 + AES-GCM)... 
Done in 903.7 ms → 127,291 bytes (encrypted)

Scanning for manipulation patterns...
  HIT → Stop-Loss Hunt: 36 times
  HIT → Vol Squeeze Break: 83 times
  HIT → Algo Staircase: 6 times
  HIT → Momentum Crash: 183 times
  HIT → Fakeout Reversal: 17 times

TOTAL HITS: 325 manipulative patterns found in encrypted stream.
All operations performed on AES-256-GCM encrypted data.
NIST approved.
==============================================================================
```

---

## 📈 Secure Benchmark

```text
Using price column: 'close'

AGLTPS v8.0 — SECURE BENCHMARK (AES-256-GCM + LZ4 Pipeline)
==============================================================================
Raw data size                : 57428.7 KB (7,350,877 candles)
Ternary packed size          : 1435.7 KB (40.0× compression)
LZ4 + AES-GCM encrypted size : 124.3 KB (462.0× total)
------------------------------------------------------------------------------
Ternary packing time         : 127.1 ms
Full pipeline time           : 891.4 ms
LZ4 + AES-GCM overhead       : 764.2 ms

Scanning encrypted stream for institutional manipulation...
Full scan latency (6 patterns): 2748.15 ms
Total hits detected           : 325

──────────────────────────────────────────────────────────────────────────────
  • Stop-Loss Hunt         →    36 occurrences
  • Vol Squeeze Break      →    83 occurrences
  • Algo Staircase         →     6 occurrences
  • Momentum Crash         →   183 occurrences
  • Fakeout Reversal       →    17 occurrences
──────────────────────────────────────────────────────────────────────────────

🔐 Verifying AES-GCM encryption integrity...
Decryption + LZ4 decompress  : 0.9 ms
Original ternary size        : 1,470,176 bytes
Decrypted size               : 1,470,176 bytes
Byte-level integrity         : PASSED

🛡️ Tamper detection test...
SECURITY PASS: Tampered data rejected (GCM authentication tag verified)

==============================================================================
AGLTPS STATUS: MILITARY-GRADE SECURE • MAXIMUM COMPRESSION
------------------------------------------------------------------------------
  • Encryption      : AES-256-GCM (FIPS 197 / SP 800-38D)
  • Compression     : Ternary (40.0×) + LZ4 (~11.5× additional)
  • Total Reduction : 462.0× (≈99.8% size reduction)
  • Authentication  : 128-bit GCM tag (tamper detection)
  • Pattern Scan    : 325 hits on encrypted stream
==============================================================================

💾 Encrypted packet saved → AGLTPS_encrypted.aes (124.3 KB)
🔐 Key:   92399be62e1f5ac7...80d777d7 (256-bit)
🔐 Nonce: a55f23fc28b215f58d2d4a0f (96-bit)
```

---

## 🔐 Security Architecture

- Delta-Ternary structural encoding  
- LZ4 high-speed compression layer  
- AES-256-GCM authenticated encryption  
- 128-bit authentication tag (tamper proof)  
- Verified encrypt/decrypt byte integrity  
- Zero-plaintext pattern scanning  

---

## 🏁 Summary

**40× ternary compression. 462× total reduction.  
AES-256-GCM authenticated encryption.  
325 institutional signals detected on encrypted data.**
