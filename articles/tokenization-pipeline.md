# Title

- **Date read:** Friday, December 4th
- **Read by:** Both

## Summary

What's the core claim or finding?

A systematic way of building a vocabulary of tokens, figuring out why and how tokens are mapped to full words or portions of words. 

## Discussion

Notes, questions, disagreements, things it reminded us of.

I'm still iffy on the idea of the encoder and its separation from the tokenizer. Also, numeric token IDs are something that we still need to discuss.

## Resources

- **Source:** https://quiddityml.com/blog/byte-pair-encoding-bpe-explained/

### Visualizations

- **Webapp / playground:** https://gmihovics.github.io/bpe-tokenizer/

## Diagram (optional)

```mermaid
flowchart TD
    A["Raw text: 'Tokenization is token-ization!'"] --> B["1. Normalize: Unicode NFC, optionally lowercase"]
    B --> C["2. Pre-tokenize: regex splits into word-like chunks; leading space sticks to the next word"]
    C --> D["Group identical chunks and count their frequency"]
    D --> E["3. UTF-8 bytes: each chunk becomes byte symbols 0-255, so no unknown token"]
    E --> F{"4. BPE: adjacent pair occurring at least twice?"}
    F -->|yes| G["Count adjacent pairs, weighted by chunk frequency"]
    G --> H["Pick the most frequent pair: a, b"]
    H --> I["Merge a+b into one symbol everywhere"]
    I --> J["Record the merge rule and a snapshot of every word"]
    J --> F
    F -->|no| K["5. Final tokens: expand merged words back into original text order"]
    K --> L["Assign integer IDs to distinct tokens in first-seen order"]
    L --> M["Token IDs: vocabulary indices ready for embedding lookup"]
```
