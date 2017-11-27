Uses base58Check...same as Bitcoin.

Why did vbcs use a hash of the hash? 
```javascript
var byteSeed = new Uint8Array(SHA256.digest(SHA256.digest(brainWalletPassphrase)));
```

Ed25519 for keypair