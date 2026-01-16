**`Applicable Versions: v1.0`**

This page contains diagrams of how the `ftYeet` server handle authentication, URL requests, uploading/downloading files, file deletion, and more.

All of `ftYeet`'s protocols are stateless. This drastically reduces latency when handling requests from `ftYeet` clients, allows us to tunnel the service under HTTPS, and makes it easier for us to scale `ftYeet` in `v2.0`. It also allows us to bypass situations where TCP connections to non-well known ports are blocked.

## Requesting URL
The client requests an unique URL endpoint from the server to use when uploading file.
<img width="653" height="446" alt="image" src="https://github.com/user-attachments/assets/09bbdaa6-8648-4681-9f6b-9b49ec0ed173" />

## File Upload (Symmetric Encryption)
First, the client will request a URL. Then, the client will send a POST request to `/upload`. <br>
```
POST: /upload
    --> fileSyntax in Body
    --> expire-time
    --> burn-on-read
    --> pwd-hash
    --> url (proposed URL)
    <-- URL confirmed
```
We force the client to request the URL in advance since that will be the SALT used by the sender and receivers to hash the password (and send the password hash). <br>
A recurring design choice in `ftYeet` is re-encrypting everything sent by the client. The server will hash `pwd-hash` using `scrypt` before storing it in the `postgres` database. The `ftYeet` server should never know the (symmetric) password needed to decrypt an upload file (that should only be known by the sender and the receiver). In addition, even though `pwd-hash` is encrypted and protected by TLS/SSL in transit, we can't guarantee that the client will actually send over a password **hash**. 

In the best case scenario, if the sender uploads a password hash, it gets hashes again and the `ftYeet` server never learns of the password (used to encrypt/decrypt files). In the worst case scenario, if the sender upload a password, we're still able to store a password hash in the database instead of the password. The user receives the same level of protection as they would from any other online service (such as gmail).
<img width="763" height="478" alt="image" src="https://github.com/user-attachments/assets/1f14e38c-7280-4001-88a3-4a49d9d12303" />

## File Download (Symmetric Encryption)
Something to note in case you're paranoid/curious: <a href="https://stackoverflow.com/questions/187655/are-https-headers-encrypted">headers in HTTPS are encrypted</a>.

Because the server will store the hash of `pwd-hash` in the `postgres` database when a file is being uploaded, this means the receiver will hash the password using `scrypt` twice (using the unique URL as the SALT both times).
```
GET: https://api.ftyeet.something/download
    --> url
    --> pwd-hash: Hash(Hash(password, Hash(URL)), Hash(URL))
        * Server will compare it by hashing Hash(password, Hash(URL))
    <-- Encrypted file *OR* Error
```
<img width="830" height="353" alt="image" src="https://github.com/user-attachments/assets/b55d268c-8380-459e-82eb-70e755d2415d" />

## File Upload (Asymmetric Encryption)
Instead of uploading a password, the sender can just upload their public encryption key. The `ftYeet` server will authenticate the receiver by using their public key to generate (and encrypt) a random challenge code. If the receiver is able to decrypt the challenge code and send it back to the `ftYeet` server, that's enough proof that the receiver is authorized (and able to) to download and decrypt the file.
```
POST: /uploadAsymm
    --> fileSyntax in Body
    --> expire-time
    --> burn-on-read
    --> public-key of receiver (in base64)
        * Server will store public key used to encrypt the file
        * HOWEVER - the server can't tamper with the file since there's a digital signature generated clientside - and the server doesn't have the private key used to re-sign anything after tampering with the file
    <-- URL
```
<img width="746" height="461" alt="image" src="https://github.com/user-attachments/assets/e30c772f-9f4b-494b-98b0-1a000acd972b" />

It's also important to note that the server will re-encrypt with symmetric encryption (`ChaChaPoly-1305`), regardless of whether or not the file upload is for symmetric or asymmetric encryption.

## Authentication
Before an Asymmetric File Download can happen, the `ftYeet` server needs to authenticate the receiver and generate a challenge code. The authentication process is actually pretty simple (kind of what you want when designing anything cryptography).
```
GET: /getAuth
    --> URL
    <-- Challenge       // This challenge expires after 120 seconds.
```
<img width="826" height="164" alt="image" src="https://github.com/user-attachments/assets/b2416968-7098-49e0-9ce8-9c21d05f7d6e" />


## File Download (Asymmetric Encryption)
Instead of authenticating with `Hash(Hash(password, Hash(URL)), Hash(URL))` when downloading, the receiver signs the challenge code and sends that back instead within 120s.
```
GET: https://api.ftyeet.something/downloadAsymm
    --> URL
    --> Signed challenge (signed by private key, this of this as ciphertext)

    // The server should have the public key in the database
    <-- If decrypt(signed challenge) == challenge, send back the file
```
<img width="833" height="394" alt="image" src="https://github.com/user-attachments/assets/76f48d87-7a77-4c19-b616-55daa6019ccd" />

## Automatic File Deletion
To scan for (and delete) expired files, the `ftYeet` server will spawn a Deletion Service worker. there's two important variables in `Site/deletion_serv.js` to keep track of: `DELETE_INTERVAL_MIN` and `DISCOVER_INTERVAL_MIN`.

Every `DISCOVER_INTERVAL_MIN`, the deletion will scan for expired files. Every `DELETE_INTERVAL_MIN`, it will delete all the expired files. The two intervals are separate to give the system a "grace period" (and lowers the risk of accidentally deleting active files by mistake), and because immediately deleting a file is resource intensive. If you don't like this distinction, set `DISCOVER_INTERVAL_MIN` to `DELETE_INTERVAL_MIN`.

Also: the record corresponding to the URL/file in `postgres` will only be deleted AFTER the file is successfully purged/deleted.
<img width="775" height="442" alt="image" src="https://github.com/user-attachments/assets/a40fcdd1-519b-4e8e-bebe-510e501730e8" />

The exception to this is if a file is `burn-on-read`. This file is automatically deleted and purged from the database when it is downloaded.