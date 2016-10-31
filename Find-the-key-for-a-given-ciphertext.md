If the cipher method is a known keyed cipher, the `KeyFinder` service can help find the key.
```C#
public class KeyFinder
{
    public static void Find<T>(
        string ciphertext,
        IKeyedCipher<T> cipher,
        IKeySpaceSource<T> keySpace,
        ISpeculativePlaintextRanker meaningfulnessClassifier,
        Action<KeyFinderResult> onBetterResultFound,
        CancellationToken cancellationToken = default(CancellationToken)
    ) { ... }
}
```

# Key space
The general key finder works by trying out all keys in a key space and ranks each output.

An example for a key space:
```C#
[Export("Shift", typeof(IKeySpaceSource<int>))]
public sealed class ShiftKeySpaceSource : IKeySpaceSource<int>
{
    public ShiftKeySpaceSource(string charset = Charsets.English)
    {
        if (charset == null)
            throw new ArgumentNullException(nameof(charset));

        this.Charset = charset;
    }

    public string Charset { get; private set; }

    public IEnumerable<int> GetKeys()
    {
        return Enumerable.Range(1, this.Charset.Length - 1);
    }
}
```

# Reporting immediate results
The `KeyFinder` reports immediate results when it find a better output. You can handle these changes like this:
```C#
private static void OnBetterResultFound(KeyFinderResult immediateResult)
{
    Console.WriteLine($"{immediateResult.Rank}: {immediateResult.SpeculativePlaintext}");
}
```

# An example
The following ciphertext is known to be encrypted using Affine Cipher and written in English:
```C#
string ciphertext = "Omf dfjsfo xd TfrQxaufs.";
```
Setup required parameters for `KeyFinder`
```C#
IKeyedCipher<AffineKey> cipher = new AffineCipher(Charsets.English);
IKeySpace<int> keySpace = new AffineKeySpace(Charsets.English);
ISpeculativePlaintextRanker ranker = new SubstringSpeculativePlaintextRanker("secret is");
```
Start the analysis:
```C#
KeyFinder.Find(ciphertext, cipher, keySpace, ranker, r => Console.WriteLine(r)); // "The secret is KeyFinder."
```