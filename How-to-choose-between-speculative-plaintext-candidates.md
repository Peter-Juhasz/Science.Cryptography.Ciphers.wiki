Automated analysis of ciphertext requires heuristics for ranking speculative plaintext candidates. The ranking is defined as follows:
```C#
public interface ISpeculativePlaintextRanker
{
    double Classify(string speculativePlaintext);
}
```

Valid scores are between 0 and 1, the higher score means more meaningful plaintext.

## When the language of the plaintext is known
| Ranker | Description |
| ------ | ----------- |
| Entropy | Computes entropy. Intelligent text has a higher entropy than random character sequences. |
| Relative frequencies of first letters of words | Compares relative letter frequencies to language reference data. |
| Relative frequencies of letters | Compares relative letter frequencies to language reference data. |
| NGram | Compares relative frequencies of N-grams to language reference data. |
| Wordlist | How much part of the decrypted text can be covered by words from a list. |

## When part of the plaintext is known
| Ranker | Description |
| ------ | ----------- |
| Regular expression | Matches the plaintext against a regular expression. If it matches, returns 1.0, if not 0. |
| Substring | Some part of the plaintext is known. Tries to find a substring. |
| Wordlist | How much part of the decrypted text can be covered by words from a list. |

## More rankers
| Ranker | Description |
| ------ | ----------- |
| Aggregate | Aggregates the results of multiple rankers based on an accumulation function (for example: Average, Maximum, Minimum, ...). |
| Charset | Checks whether the decrypted characters are in a specified charset. |

# An example
```C#
public sealed class CharsetSpeculativePlaintextRanker : ISpeculativePlaintextRanker
{
    public CharsetSpeculativePlaintextRanker(IReadOnlyCollection<char> charset)
    {
        if (charset == null)
            throw new ArgumentNullException(nameof(charset));

        _charset = charset;
    }

    private readonly IReadOnlyCollection<char> _charset;

    public double Classify(string speculativePlaintext)
    {
        return (double)speculativePlaintext.Count(_charset.Contains) / speculativePlaintext.Length;
    }
}
```