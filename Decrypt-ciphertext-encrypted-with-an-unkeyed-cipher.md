For solving the easiest cryptograms the `UnkeyedCryptogramSolver` service can be a helpful tool. First it tries to recognize the cipher method from the provided ciphertext (see [[Determine the cipher method for a given ciphertext]]). If the recognition is good enough, it decrypts the ciphertext with the found cipher method.

```C#
string ciphertext = "... . -.-. .-. . -";
string plaintext = UnkeyedCryptogramSolver.Solve(ciphertext); // "secret"
```

If it can't determine the cipher method, it returns `null`.