Most of the time the cipher method is unknown. The `Recognizer` service can help recognize an (un-keyed) cipher method:
```C#
string ciphertext = "BAABAAABAAAAABABAAABAABAABAABB";
string cipherId = Recognizer.Recognize(ciphertext).First().CipherId; // "Bacon"
```

The Recognizer may return multiple matches ordered by the probabilities:

| CipherId | Probability |
| -------- | ----------: |
| Bacon    |         1.0 |
| ...      |         ... |

# Identifying ciphers
Cipher implementations are exported using Managed Extensibility Framework (MEF) with a unique ID:

```C#
[Export(Id, typeof(ICipher))]
public class MyCipher : ICipher
{
    internal const string Id = "My";

    // ...

}
```

# Providing recognition support
Recognizing ciphertexts are decoupled from cipher implementation. This way the analysis services can be separated from the basic implementations and the recognition system is extensible, new recognizers can be added even multiple ones for the same cipher.

Implementing a recognizer:

```C#
[Export(MyCipher.Id, typeof(ICipherRecognizer))]
public class MyCipherRecognizer : ICipherRecognizer
{
    public RecognitionResult Recognize(string ciphertext)
    {
        // TODO: add logic here
        return new RecognitionResult(MyCipher.Id, 0.5);
    }
}
```

The recognition probability must be between 0 and 1.