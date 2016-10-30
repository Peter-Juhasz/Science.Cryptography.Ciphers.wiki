# Use an un-keyed cipher

The definition of un-keyed ciphers are quite simple:
```C#
public interface ICipher
{
    string Encrypt(string plaintext);
    string Decrypt(string ciphertext);
}
```

To encrypt text, create an instance and call `Encrypt`:
```C#
ICipher cipher = new AtbashCipher();
string plaintext = "Hello world!";
string ciphertext = cipher.Encrypt(plaintext); // "Svool dliow!"
```

To decrypt text, call `Decrypt`:
```C#
ICipher cipher = new AtbashCipher();
string ciphertext = "Svool dliow!";
string plaintext = cipher.Decrypt(ciphertext);
```

# Use a keyed cipher
The definition of a keyed cipher:
```C#
public interface IKeyedCipher<TKey>
{
    string Encrypt(string plaintext, TKey key);
    string Decrypt(string ciphertext, TKey key);
}
```

To encrypt text, you have to pass the plaintext and the key as well to the `Encrypt` method:
```C#
IKeyedCipher<string> cipher = new VigenereCipher();
string plaintext = "Hello world!";
string key = "KEY";
string ciphertext = cipher.Encrypt(plaintext, key); // "Rijvs uyvjn!"
```

To decrypt:
```C#
IKeyedCipher<string> cipher = new VigenereCipher();
string ciphertext = "Rijvs uyvjn!";
string key = "KEY";
string plaintext = cipher.Decrypt(ciphertext , key);
```