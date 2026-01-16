**`Applicable Versions: v1.0`**

## Double Encryption (re-encrypting Serverside)
* Sometimes, users are dumb and won't send over an encrypted file
* In that case, encrypt them with server's public key. Store the private key somewhere safe and have a seperate process do the encrypting/decrypting stuff.
* --> if an attacker can get access to the private key stored in some privileged 
* Zero out the memory if possible bc memory forensics is scary (tbf if they get this far we're already cooked but still confidentiality >>> here)
* `FtYeet` does not give a damn about latency (ok that's not true - getting DDOS'd is bad), but this very much prioritizes security
    * You're gonna see a lot of redundant things like "HMACs everywhere" "Double Encryption" "Hash those passwords twice" because I do not trust the end user to properly use `FtYeet`
* End to End Encryption (if the client chooses to do so) --> worst case, this gets downgraded to the regular ol' encryption that **most** systems should already be doing

## Supported Ciphers 
Huge shoutout to `https://soatok.blog/2020/05/13/why-aes-gcm-sucks/` and `https://soatok.blog/2020/07/12/comparison-of-symmetric-encryption-methods/#aes-gcm-vs-chacha20poly1305`
* `chacha20-poly1305` - This server is probably not running with Hardware Acceleration, so a built-in MAC + constant time processing is good
    * Also won't leak all your information, just sayin'
* `aes-256-gcm` - Authenticated AES-256. If you fundamentally distrust `HMAC + AES256-CBC` because a user can theoretically reuse keys, GCM is an option
    * Use longer nonces since ours is randomly generated: https://crypto.stackexchange.com/questions/41601/aes-gcm-recommended-iv-size-why-12-bytes
* `aes-256-cbc` -  Doesn't completely flop if we accidentally reuse IVs unlike <a href="https://medium.com/asecuritysite-when-bob-met-alice/why-is-aes-gcm-good-and-not-so-good-for-cybersecurity-28b583bbbbd3">whatever's going on in GCM with GHashes</a> + Industry standard. We already use a CBC MAC for this so 🤷‍♂️
<br>

For hashes, we'll use `sha3-512`. `sha2` is probably secure enough, but I had to stick with one thing and `sha3` isn't vulnerable to side channel analysis and maybe some length extension attacks.

## KDFs 
* The biggest vulnerability I can see happening with the KDFs is someone just brute forcing all the possible master keys with our given (and quite public) SALT to try and recover them
* `Node.js` doesn't have `argon2` but it does have `scrypt` which is more resistant against brute force attacks w/ support from hardware and those AI/ML GPUs 🤔
* TLDR - We're using `scrypt` from Node.js. Don't build your own Cryptographic primitive.

## File System/Container Security
* Decided against `setfacl` - this breaks `npm`, and because we use Alpine Linux (which runs on BusyBox), trying to access control via `setfacl` on things like `chmod` will break the entire OS 
    * In Alpine, all /bin/ commands like `/bin/chmod` are links to `busybox`
    * `setfacl` doesn't stop the attacker from calling an interpreter like `python` or `node` on a user-uploaded file w/o `x` perms
    * Also `acl` doesn't come in Alpine Linux
* We can't modify `$chmod` since the attacker could just compile a C program and make the syscall, or just do it in Node.js (since V8 uses C) ✅
* Instead, we're going to: 
    * Implement `umask 022` - this is default on Alpine but we're putting it Dockerfile
        * This means unless someone explicitly `$chmod`s, new files do NOT have `x` perms
    * Prevent `chmod` syscalls via `seccomp` 
        * Put it in docker `compose.yaml`
        * Also do it for `chmod` related syscalls like `fchmod`

## Containerization 
* Docker - not because it's trendy but because I really don't want someone to upload and then execute a script that modifies `/etc/shadow` or smth  
* Follow <a href="https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html#:~:text=Docker%20is%20the%20most%20popular,directly%20on%20the%20host%20system.">this</a> 
* We're going to use two containers to isolate the encryption/private key signing process from the ftYeet server 
    * Kinda mad I didn't think of this earlier lol 
    * Can't access the private key files directly if they're basically on two different file systems (well... different volumes) 
    * Tunneled under HTTPS for double encryption just in case something happens 
    * Encrypted/Decrypted text can be in HTTPS body 
* Use a bridged network (driver) 🙂 This acts as a firewall! Only the two containers can talk to each other 
* Docker compose up? 
    * Add SQL server in here too 
    * Add Crypto Server  