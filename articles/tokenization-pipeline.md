# From Text to Token IDs: Byte-Pair Encoding Explained

- **Date read:** Friday, December 4th
- **Read by:** Both

# Summary

What's the core claim or finding?

A systematic way of building a vocabulary of tokens, figuring out why and how tokens are mapped to full words or portions of words.

# Discussion

Notes, questions, disagreements, things it reminded us of.

I'm still iffy on the idea of the encoder and its separation from the tokenizer. Also, numeric token IDs are something that we still need to discuss.

# Resources

- **Source:** https://quiddityml.com/blog/byte-pair-encoding-bpe-explained/

## Visualizations

- **Webapp / playground:** https://gmihovics.github.io/bpe-tokenizer/
- **Notebook:** [tokenization-pipeline.ipynb](tokenization-pipeline.ipynb) — [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tikeysus/brothers_karamazov/blob/main/articles/tokenization-pipeline.ipynb)
- **Training simulation notebook:** [train-bpe-tokenizer.ipynb](train-bpe-tokenizer.ipynb) — [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tikeysus/brothers_karamazov/blob/main/articles/train-bpe-tokenizer.ipynb)

# Diagram (optional)

```mermaid
flowchart LR
    A["Raw text:<br/>'Tokenization is token-ization!'"] --> B["1. Normalize:<br/>Unicode NFC,<br/>optional lowercase"]
    B --> C["2. Pre-tokenize:<br/>regex splits into<br/>word-like chunks"]
    C --> D["Group duplicate chunks<br/>with frequencies"]
    D --> E["3. UTF-8 bytes:<br/>byte symbols 0-255,<br/>no unknown token"]
    E --> F{"4. BPE: pair<br/>occurring at least<br/>twice?"}
    F -->|yes| G["Count adjacent pairs,<br/>weighted by frequency"]
    G --> H["Pick most<br/>frequent pair: a, b"]
    H --> I["Merge a+b<br/>everywhere"]
    I --> J["Record merge rule<br/>+ word snapshot"]
    J --> F
    F -->|no| K["5. Final tokens:<br/>original text order"]
    K --> L["Assign integer IDs<br/>in first-seen order"]
    L --> M["Token IDs →<br/>embedding lookup"]
```
