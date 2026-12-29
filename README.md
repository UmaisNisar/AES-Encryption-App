# AES Encryption Demo

A teaching app for AES: encrypt and decrypt text with different key sizes and modes, then step through what happens to a block in each round.

**Live: [aes-encryption-app-silk.vercel.app](https://aes-encryption-app-silk.vercel.app)**

![React 18](https://img.shields.io/badge/React-18-149eca)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-38bdf8)
![pyca/cryptography](https://img.shields.io/badge/crypto-pyca%2Fcryptography-3776ab)

![AES Encryption Demo in dark mode: a configuration panel with 128, 192 and 256-bit keys and CBC, GCM and ECB modes, a plaintext box, Encrypt, Decrypt and Visualize AES buttons, and empty result panels](docs/screenshots/home.png)

Built as a five-person group project for an Applied Cryptography course.

## What it does

- Encrypts and decrypts text with 128, 192 or 256-bit keys.
- Supports CBC, GCM and ECB, so the modes can be compared side by side.
- Generates a random key in the browser.
- Shows how long each operation took on the server.
- Plays through the AES rounds as a 4x4 grid of bytes, one step at a time or automatically.
- Copies results or downloads them as JSON, with dark and light themes.

## How it is built

A React single-page app calls a small FastAPI service.

| Endpoint | Purpose |
| --- | --- |
| `POST /encrypt` | Returns ciphertext, IV and timing |
| `POST /decrypt` | Returns plaintext and timing |
| `POST /visualize` | Returns the state grid after every step |

### Decisions worth reading

**Real encryption uses a real library.** [`main.py`](backend/main.py) uses the `cryptography` package for all encryption and decryption, with PKCS7 padding for CBC and ECB. GCM also authenticates the data, so altered ciphertext fails to decrypt.

**Each message gets a fresh IV.** The server draws a random IV from the operating system for every CBC and GCM request. Keys come from the browser's `crypto.getRandomValues` in [`App.js`](frontend/src/App.js).

**ECB is included to show why it is avoided.** The same key and text always give the same ECB output, and repeated blocks repeat in the ciphertext. Encrypting the same text twice in ECB and then in CBC makes the difference obvious.

**The visualiser is a simplified model, not AES.** [`aes_visualizer.py`](backend/aes_visualizer.py) uses the real S-box, ShiftRows and round counts (10, 12 or 14). MixColumns and the key schedule are simplified: it does not do the Galois field arithmetic, and it derives round keys with a placeholder formula. It shows the order and shape of the steps, but its final block **will not match** real AES output.

## Run it locally

You need Python 3 and Node.js. Start the backend first:

```bash
git clone https://github.com/UmaisNisar/AES-Encryption-App.git
cd AES-Encryption-App/backend
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py               # http://localhost:8000
```

FastAPI serves interactive API docs at http://localhost:8000/docs. Then, in a second terminal from the repository root:

```bash
cd frontend
npm install
npm start                    # http://localhost:3000
```

| Variable | Where | Purpose |
| --- | --- | --- |
| `REACT_APP_API_URL` | frontend, at build time | Backend address; defaults to `http://localhost:8000` |
| `FRONTEND_URL` | backend | Origin allowed by CORS; defaults to any |
| `PORT` | backend | Defaults to `8000` |

## Project layout

```
backend/main.py                    API, encryption and decryption
backend/aes_visualizer.py          simplified round-by-round model
frontend/src/App.js                main screen
frontend/src/AESVisualization.js   step-through player
```

The repository includes config for hosting the frontend on Vercel or Netlify and the backend on Render.

## Status and limitations

- Do not use this for real secrets. Text and keys are sent to the server, which is fine for a lesson and wrong for anything private.
- There are no automated tests.
- A key of the wrong length is padded or cut to fit instead of being rejected. That is convenient for a demo and unsafe elsewhere.
- The visualiser covers only the first 16 bytes of text and the first 16 bytes of the key.
- Invalid key sizes and modes come back as a server error (500) when they should be a 400.
- Making the visualiser follow the full AES specification, checked against published test vectors, is the obvious next step.
