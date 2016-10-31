Automated analysis of ciphertext requires heuristics for ranking speculative plaintext candidates. The ranking is defined as follows:
```C#
public interface ISpeculativePlaintextRanker
{
    double Classify(string speculativePlaintext);
}
```

Valid scores are between 0 and 1, the higher score means more meaningful plaintext.

The following rankers are built-in:

| Ranker | Description |
| ------ | ----------- |
| Charset | Checks whether the decrypted characters are in a specified charset. |
| Entropy | Computes entropy. Intelligent text has a higher entropy than random character sequences. |
| Regular expression | Matches the plaintext against a regular expression. If it matches, returns 1.0, if not 0. |
| Relative frequencies of first letters of words | Compares relative letter frequencies to language reference data. |
| Relative frequencies of letters | Compares relative letter frequencies to language reference data. |
| NGram | Compares relative frequencies of N-grams to language reference data. |
| Substring | Some part of the plaintext is known. Tries to find a substring. |
| Wordlist | How much part of the decrypted text can be covered by words from a list. |