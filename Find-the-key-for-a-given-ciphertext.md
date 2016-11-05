If the cipher method is a known keyed cipher, the `KeyFinder` service can help find the key. There are two modes:
 - Find the best and report only the better intermediate results incrementally
 - Find all results above a given threshold

```C#
public class KeyFinder
{
    public static KeyFinderResult<TKey> FindBest<TKey>(
        string ciphertext,
        IKeyedCipher<TKey> cipher,
        IKeySpaceSource<TKey> keySpace,
        ISpeculativePlaintextRanker speculativePlaintextRanker,
        Action<KeyFinderResult<TKey>> onBetterResultFound = null,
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
private static void OnBetterResultFound(KeyFinderResult<TKey> immediateResult)
{
    Console.WriteLine($"Key: {immediateResult.Key} ({immediateResult.Rank}): {immediateResult.SpeculativePlaintext}");
}
```

# An example
The following ciphertext is known to be encrypted using Affine Cipher and written in English:
```C#
string ciphertext = "Omf dfjsfo xd TfrQxaufs.";
```
Setup required parameters for `KeyFinder` and start analysis:
```C#
KeyFinderResult<AffineKey> result = KeyFinder.FindBest(
    ciphertext,
    new AffineCipher(Charsets.English),
    new AffineKeySpace(Charsets.English),
    new SubstringSpeculativePlaintextRanker("secret is"),
    r => Console.WriteLine(r.SpeculativePlaintext) // "The secret is KeyFinder."
);
```