
# permurand (TypeScript)

Comprehensive cryptographic toolkit with strong randomness, HKDF key derivation, reversible 64‑bit Feistel permutation, AES‑GCM utilities, fuzz testing, CI, semantic‑release, and dual ESM/CJS builds.

## Features
- Secure random bytes & random numbers
- HKDF‑SHA256 per-input keys
- Feistel (HMAC‑SHA256) reversible permutation
- AES‑GCM encryption/decryption
- Fully typed TypeScript source
- Unit tests + property‑based fuzz tests
- Benchmark suite
- GitHub Actions CI
- Semantic‑release automated publishing

## Installation
```bash
npm install permurand
```

## Usage Example
```ts
import { keyForInput, permute64, invertPermute64 } from 'permurand';

const { keyBytes } = await keyForInput('user@example.com');
const id = 1234567890123456789n;
const scrambled = await permute64(id, keyBytes);
const restored = await invertPermute64(scrambled, keyBytes);

console.log(restored === id); // true
```

## Scripts
```bash
npm run build
npm test
npm run test:fuzz
npm run bench
npm run release
```

## Publishing
Add to GitHub secrets:
- NPM_TOKEN
- GITHUB_TOKEN

Push to `main` with conventional commits.

## License
MIT
