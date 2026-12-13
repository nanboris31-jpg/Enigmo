# Enigmo
Simple, offline file encryption for Android. Pick a file, enter a password, done. No account, no ads, no tracking, no internet needed. 

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-green)
![No network](https://img.shields.io/badge/network-none-lightgrey)


## Features

- **Strong encryption:** AES-256-GCM (default) or ChaCha20-Poly1305
- **Password-based:** keys are derived with PBKDF2-HMAC-SHA256 (200,000 iterations)
- **Random password generator:** one tap creates a 20-character password and copies it
- **Fully offline:** the app requests no permissions and never touches the network
- **Open or share the result** right from the app
- **Dark mode:** follow the system, or force light or dark
- **6 languages:** English, Deutsch, Español, Français, Türkçe, Русский (or automatic)
- **No dependencies:** a single Kotlin file, plain Android SDK, no third-party libraries

## How it works

1. Choose **Encrypt** or **Decrypt**, enter a password and pick a file.
2. Enigmo derives a 256-bit key from your password and a random salt.
3. The file is encrypted with an authenticated cipher, so a wrong password or a modified file fails to decrypt instead of producing garbage.
4. The output is saved where you choose. 

Decrypting detects the algorithm automatically, so you can switch the default cipher in the settings at any time.

### Cryptography details

| Part | Choice |
| --- | --- |
| Cipher | AES-256-GCM (128-bit tag) or ChaCha20-Poly1305 |
| Key derivation | PBKDF2-HMAC-SHA256, 200,000 iterations, 256-bit key |
| Salt | 16 random bytes per file |
| Nonce / IV | 12 random bytes per file |
| Randomness | `java.security.SecureRandom` |

### File format

```
offset  size  content
0       4     magic "ENGM"
4       1     algorithm (1 = AES-256-GCM, 2 = ChaCha20-Poly1305)
5       16    salt
21      12    nonce
33      ...   ciphertext + authentication tag
```

Files from early versions without the header are decrypted as AES-256-GCM.

## Requirements

- Android 8.0 (API 26) or newer
- ChaCha20-Poly1305 needs Android 9 (API 28) or newer. On older devices, use AES-256-GCM.

## Build from source

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/Enigmo.git
   ```
2. Open the project in Android Studio (or CodeAssist) and let Gradle sync.
3. Build and run, or from the command line:
   ```bash
   ./gradlew assembleDebug
   ```

The whole app lives in `MainActivity.kt`. If you use your own package name, change the `package` line there and the activity name in `AndroidManifest.xml`.

## Important notes

- **There is no password recovery.** If you lose the password, the file cannot be restored. Back up your passwords.
- The original file name stays visible in the encrypted file name (`photo.jpg.enc`) and the file size is not hidden.
- Very large files (several hundred MB) may be slow or fail, because Android's authenticated ciphers process data in memory.
- Enigmo has **not** been independently audited. It uses standard algorithms from the Android platform, but please do not rely on it as your only protection for highly sensitive data.

## Roadmap

- [ ] Encrypt several files or whole folders at once
- [ ] Password strength indicator
- [ ] Argon2 as key derivation option
- [ ] App icon and screenshots
- [ ] F-Droid release
- [ ] More languages

Ideas and pull requests are welcome.

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b my-feature`
3. Commit your changes and open a pull request

Translations are especially easy to add: the texts are listed per language at the top of `MainActivity.kt`.

## License

MIT License. See [LICENSE](LICENSE) for details.
