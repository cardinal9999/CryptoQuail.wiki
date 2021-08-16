Welcome to the CryptoQuail wiki!
![CryptoQuail Logo](https://sway.office.com/s/84Djh6ac8en3yIiK/images/mbK-gi-Uk6DNKt?quality=750&allowAnimation=false)

Brief tutorial:
```
# Import CryptoQuail first
import cryptoquail.encryption as cryptoquail

# Encrypt a string
a = cryptoquail.encrypt_string("Hello, world!", "secret")

# Decrypt a string
b = cryptoquail.decrypt_string(a, "secret")

# You can even encrypt/decrypt Python objects!
cryptoquail.encrypt_object([1, 2, 3, "penguin"], "secret")

# Generate a list of prime numbers
import cryptoquail.primegen.generate
generate(range_=200, start=1000)
```

[Help improve CryptoQuail!](https://forms.office.com/r/BRPY82b3Tt)