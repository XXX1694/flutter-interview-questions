# Security interview questions

Secure storage, certificate pinning, obfuscation, OWASP mobile top 10. Senior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/security/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are the key security practices for a Flutter app, and how do they map to the OWASP Mobile Top 10?

Treat the client as hostile: keep real secrets on the server, keep long-lived tokens in the Keychain or Keystore, talk HTTPS only, and let the server make every authorization decision. The OWASP Mobile Top 10 (2024) groups these into categories M1-M10.

[Full answer →](https://irbisa.com/topic/security/what-are-the-key-security-practices-for-a-flutter-app/)

### 2. How do you securely store tokens and other sensitive data on the device?

Put tokens and keys in `flutter_secure_storage`, which hands them to the iOS Keychain or to a Keystore-backed cipher on Android, keep the access token in memory, and never store the password. `SharedPreferences`, unencrypted Hive and plain files are readable from a backup or a rooted phone.

[Full answer →](https://irbisa.com/topic/security/how-do-you-securely-store-tokens-and-other-sensitive-data-on-the-device/)

### 3. Review this sign-in code: what security problems do you see, and how would you fix each one?

```dart
Future<void> onSignedIn(String accessToken, String refreshToken) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('access_token', accessToken);
  await prefs.setString('refresh_token', refreshToken);
  debugPrint('signed in, token=$accessToken');
  final requestKey = Random().nextInt(1 << 32).toString(); // later used to sign requests
  await prefs.setString('request_key', requestKey);
}

Future<void> signOut() async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.remove('access_token');
}
```

Four problems: the tokens sit in a plain preferences file, the access token is printed to the device log, a signing key comes from a predictable generator, and sign-out leaves the refresh token behind, so the session survives logout.

[Full answer →](https://irbisa.com/topic/security/#q-62114)

### 4. A third-party service gives you an API key to put in the app. Can a secret live in the binary, and where does it belong?

First decide which kind of key it is: a publishable identifier can ship, a real secret never does. Anything the app can read at runtime, an attacker with the binary can read too.

[Full answer →](https://irbisa.com/topic/security/a-third-party-service-gives-you-an-api-key-to-put-in-the-app/)

### 5. What are App Transport Security and Network Security Config, and when do you have to touch them in a Flutter app?

They are OS-level network rules enforced by platform HTTP stacks such as URLSession, OkHttp and WebView: both block plain HTTP by default and allow narrow per-domain exceptions. Dart's own `HttpClient`, the default under `http` and Dio, is socket-based and bypasses them.

[Full answer →](https://irbisa.com/topic/security/#q-2104)

### 6. How does code obfuscation work in Flutter, and how do you symbolicate crashes after enabling it?

Obfuscation replaces class, method and field names in the release binary with short meaningless tokens, so a decompiled app is hard to read. Enable it with `--obfuscate --split-debug-info=<dir>`; the second flag writes the symbol map to a separate file.

[Full answer →](https://irbisa.com/topic/security/how-does-code-obfuscation-work-in-flutter/)

### 7. How do you avoid leaking sensitive data through logs, screenshots, and clipboard?

Do not log secrets, block screen capture on sensitive screens, and keep secrets out of the clipboard. Most real leaks are boring: a token in a crash log, PII in an analytics event, a card screen in the app switcher.

[Full answer →](https://irbisa.com/topic/security/#q-2105)

### 8. Your app decodes the JWT, reads a `role` claim of `admin` and shows the admin tab, and the server does not re-check the role. Why is that a finding in a pentest report?

Because hiding a tab is not access control: the admin endpoint is still there, and an attacker calls the endpoint, not your widget tree. The JWT payload is just base64, so anyone can edit the role claim and see what the UI does.

[Full answer →](https://irbisa.com/topic/security/#q-62106)

### 9. A search box feeds its text straight into a `sqflite` `rawQuery`, and a download saves under the filename the API returned; what do you fix first?

Both are the same bug: outside input is glued into a language (SQL in one case, a file path in the other) instead of being passed as a value. Fix the SQL with bound parameters and the download by never using the server's filename on disk.

[Full answer →](https://irbisa.com/topic/security/#q-62107)

### 10. `local_auth` returns `true` after a Face ID prompt. What has that actually proven, and how do you turn it into real protection?

It proved only that the OS said yes on this device, right now, in your process. That result never reaches your server and a patched app can flip the boolean, so on its own it is a UI gate, not a credential.

[Full answer →](https://irbisa.com/topic/security/#q-62103)

### 11. What are the security pitfalls of using WebView in a Flutter app?

A WebView runs web content with the trust of your app process, so a misconfigured one can undo secure storage, pinning and the sandbox. Load only pages you control, give the page as little access as possible, and never put sign-in inside it.

[Full answer →](https://irbisa.com/topic/security/#q-2107)

### 12. Why is a deep link untrusted input, and what stops another app from stealing yours?

A deep link comes from outside your app with parameters an attacker can set, and a plain custom scheme has no owner: any app can register `myapp://` too. Claim your links with verified https links and treat everything inside them as hostile input.

[Full answer →](https://irbisa.com/topic/security/#q-62101)

### 13. Find the bug: this interceptor should add the token only for our API, yet the token turns up in the logs of a server we do not own.

```dart
const apiBase = 'https://api.example.com';

class AuthInterceptor extends Interceptor {
  AuthInterceptor(this.tokens);
  final TokenStore tokens;

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    // only our own API gets the token
    if (options.uri.toString().startsWith(apiBase)) {
      options.headers['Authorization'] = 'Bearer ${tokens.access}';
    }
    handler.next(options);
  }
}
```

The host check compares string prefixes, so `https://api.example.com.evil.io/x.png` or `https://api.example.com@evil.io/x.png` passes it, and any attacker-chosen URL fetched through this `Dio` receives the user's bearer token.

[Full answer →](https://irbisa.com/topic/security/#q-62116)

### 14. A teammate wants to add a pub package with 30 likes to handle payments. How do you decide, and how do you keep the dependency tree safe over time?

Judge a package by how it is maintained and what it can do inside your app, not by its likes; for payments, prefer the vendor's official SDK. Every package runs with your app's permissions, and so does everything it depends on.

[Full answer →](https://irbisa.com/topic/security/#q-62102)

### 15. Users are signed out after moving to a new phone, and a few Android launches throw a decryption error reading the token. What happened?

The encrypted blob was backed up and restored, but the key that opens it was not: `flutter_secure_storage` writes ciphertext into a normal file, while the key lives in the Android Keystore and cannot leave the device.

[Full answer →](https://irbisa.com/topic/security/#q-62105)

### 16. What is SSL/certificate pinning and how do you implement it in Flutter?

Certificate pinning means the app trusts only your server's certificate or public key, not every certificate the device happens to trust. So even if an attacker installs their own CA on the phone, the connection to your API fails instead of being read.

[Full answer →](https://irbisa.com/topic/security/what-is-ssl-certificate-pinning-and-how-do-you-implement-it-in-flutter/)

### 17. This client is meant to pin the API certificate. Does it stop a proxy whose CA the device trusts, and what would you change?

```dart
HttpClient pinnedClient() {
  final client = HttpClient();
  client.badCertificateCallback = (cert, host, port) {
    final pin = base64Encode(sha256.convert(cert.der).bytes);
    return pin == kApiCertPin;
  };
  return client;
}
```

No. `badCertificateCallback` runs only after normal validation has failed, so a proxy certificate signed by a CA the device trusts passes validation and never reaches the pin check: the code pins only certificates that were already rejected.

[Full answer →](https://irbisa.com/topic/security/#q-62115)

### 18. How does OAuth 2.0 with PKCE work for mobile apps and why is it required?

PKCE lets a mobile app do the OAuth code flow safely without a client secret. The app proves it is the same app that started the login, so a stolen authorization code is useless to anyone else.

[Full answer →](https://irbisa.com/topic/security/#q-2101)

### 19. How do you design access- and refresh-token rotation, and how does reuse detection catch a stolen refresh token?

Use a short-lived access token (minutes) for requests and a longer-lived refresh token to get new ones, and issue a brand-new refresh token on every refresh. A stolen token then expires fast, and reuse of an old refresh token is detectable.

[Full answer →](https://irbisa.com/topic/security/#q-2106)

### 20. Find the bug: after an hour in the background, opening the app often signs the user out, though the refresh token is still valid.

```dart
void addAuth(Dio dio, TokenStore tokens) {
  dio.interceptors.add(InterceptorsWrapper(onError: (err, handler) async {
    final req = err.requestOptions;
    if (err.response?.statusCode != 401 || req.extra['retried'] == true) {
      return handler.next(err);
    }
    try {
      final pair = await tokens.refresh(); // POST /auth/refresh, the server rotates the pair
      req..extra['retried'] = true..headers['Authorization'] = 'Bearer ${pair.access}';
      handler.resolve(await dio.fetch(req));
    } on DioException catch (e) {
      handler.reject(e);
    }
  }));
}
```

Each request that gets a 401 starts its own refresh. When several requests fail together, they all send the same refresh token; the server rotates it on the first call, treats the second as reuse of a spent token and revokes the whole session.

[Full answer →](https://irbisa.com/topic/security/#q-62117)

### 21. How do you detect a rooted or jailbroken device, and why can a tester with Frida still defeat your check?

Local checks (`su` binaries, Magisk or Cydia paths, test-keys builds, emulator traits) are easy to write and just as easy to hook, because Frida rewrites their result inside your process. The durable control is hardware-backed attestation that your server verifies: Play Integrity or App Attest.

[Full answer →](https://irbisa.com/topic/security/#q-62109)

### 22. A teammate encrypts the offline document cache with AES, using a key derived from the user's email and a constant IV copied from a tutorial. What breaks?

A key anyone can compute is not a key, and a fixed IV makes identical documents produce identical ciphertext; together this is obfuscation, not encryption. Use a random key kept in secure storage, a fresh random nonce per message, and an authenticated mode.

[Full answer →](https://irbisa.com/topic/security/#q-62110)

### 23. The token store is encrypted, yet a forensics report pulled chat attachments and cached images off a locked test phone. How did they get out?

Platform disk encryption only protects a phone that is off: after the first unlock since boot the keys stay in memory, and everything outside `flutter_secure_storage` sits under exactly that default. The caches were readable because the phone was on.

[Full answer →](https://irbisa.com/topic/security/#q-62111)

### 24. A modified build of your app unlocks the premium tier without paying, and the in-app purchase code looks correct. Where is the trust boundary wrong?

The device is granting the premium tier, and the device runs the attacker's code. The grant has to be made on your server from a receipt the store signed, and the client only displays what the server decided.

[Full answer →](https://irbisa.com/topic/security/#q-62112)
