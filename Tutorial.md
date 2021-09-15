# CryptoQuail Tutorial
CryptoQuail has tons of confusing features, but here is a crash course guide to the Python CryptoQuail package.

## Encryption and decryption
CryptoQuail has 3 types of encrypters in its module.

```py
from cryptoquail import encryption as stream, block_cipher as block, rsa

# Stream Cipher #
a = stream.encrypt_string("message you want to encrypt", "secret key") # Key must be shared
b = stream.decrypt_string(a, "secret key")

# Block Cipher #
c = block.encrypt("message", "key") # Key must be shared
d = block.decrypt(c, "key")

# RSA #
e = rsa.generate_d(p, q, e) # Use a calculator to generate e.
f = rsa.encrypt(m, n, e)
g = rsa.decrypt(c, d, n)
```
## Hashing

```py
from cryptoquail import hash

hash.crc32("password") #CRC32
hash.sha256("password") #SHA-256
hash.ψ_hash("password") #ψ-hash (not really secure)
hash.shake("password") #shake
```
## Random numbers


```py
from cryptoquail import securerandom as random

# Switch from CSPRNG to PRNG
random.toggle_security(0)

# Random integer
print(random.randint(10, 20))

# Random password
print(random.password(10))

# Shuffle a list
print(random.shuffle("abcdefghijklmnop"))

# Alphanumeric string
random.token_alphanumeric(10)

# XKCD password
random.xkcd(words=7, add_numbers=2)

# Note: You can only access random.xkcd if you have requests installed. If you don't go to your command prompt and type in "pip install requests".
```

## Other Python tools
```py
from cryptoquail import primegen
from cryptoquail import passwordcheck as pwd_check

# Generate large prime numbers
primes = primegen.generate(range_ = 100, start = 11111)
# Check a password
score = pwd_check.check_password("a $tr0n9 pa55w0rd eXamp1e")

```
***

## Cryptoquail.js
```js
import encrypt from "encrypt";
import decrypt from "encrypt";
import alphanumeric from "random";

// Encrypt a string
var a = encrypt("string", "key");
var b = decrypt(a, "key");

// Random alphanumeric password
var token = alphanumeric(10);
```

***

## Private links
When someone clicks a link in a website, it turns into a followed link. A followed link usually has a different color.

This seems like a good feature, but it allows anyone who has access to your computer to view what websites you clicked.

This simple style sheet will make sure links don't change color on a HTML file.

```html
<link rel="stylesheet" href="https://raw.githubusercontent.com/cardinal9999/CryptoQuail/main/private-links.css">
```
***

## CryptoQuail.sb3
CryptoQuail.sb3 is a TurboWarp extension that will have most CryptoQuail features. It's unfinished and doesn't work now, but you can help by posting issues and sending feedback.

***
## CryptoQuail API
You can view the number of downloads CryptoQuail has with the command prompt.

```
curl https://raw.githubusercontent.com/cardinal9999/CryptoQuail/main/wiki_data/api.json
```

## Dogescript
CryptoQuail is also available in Dogescript. Here is how to add it in your HTML files.

1. Go to https://dogescript.io/live/
2. Enter the .djs file's code in the text box.
3. Add the JavaScript to your website.
## Useful links

> Generate large prime numbers: https://asecuritysite.com/encryption/random3?val=1280

> CryptoQuail.js RSA tool: https://gist.github.com/cardinal9999/db065d4ba3031400e7d7b61251810adb

> CryptoQuail.sb3 on GitHub: https://github.com/cardinal9999/CryptoQuail.sb3

[Back](https://github.com/cardinal9999/CryptoQuail/wiki)