# Learning Track

We read articles together, write notes in `articles/`, and use Mermaid diagrams when a visual helps. This file is the map of the track and the workflow we use.

## How we work

1. Pick a source and create `articles/<short-title>.md` from `articles/TEMPLATE.md`.
2. Fill in the source link, date, readers, summary, and discussion.
3. Ask the agent to draft notes, clean up wording, or turn discussion into a diagram; edit the same plain Markdown by hand afterwards.
4. Push to `main` — GitHub renders Mermaid fenced blocks natively, so the branch is the finished shared track.

Mermaid source lives only in Markdown files. Rendered SVG/PNG exports are optional; the `.md` is always the single source of truth.

## Stages

1. **Foundations** — what a language model does end to end: text → tokens → IDs → embeddings → model → logits → text. A single overview diagram belongs here.
2. **Representation / Tokenization** — BPE, WordPiece, SentencePiece, byte-level tokenization, vocabulary size, tokenizer vs encoder boundary.
3. **Architecture** — transformer block, attention, positional encoding, norms and residual connections.
4. **Training** — objectives, datasets, scaling, fine-tuning and PEFT.
5. **Inference** — decoding strategies, KV cache, quantization, serving cost and latency.
6. **Alignment and Evaluation** — SFT, RLHF/DPO, benchmarks and failure modes.
7. **Retrieval and Agents** — embeddings, RAG, tool use and orchestration.

Each stage will collect articles. When a theme gathers more than one article, give it a hub file under `topics/<theme>.md` linking to those articles and diagrams.

## Current focus: tokenization

- Article: [From text to token IDs](articles/tokenization-pipeline.md) — notes and full-pipeline diagram written.
- Follow-ups: WordPiece, SentencePiece, byte-level tokenizers, tokenizer comparison.
- Open questions to resolve: how the encoder relates to the tokenizer, and what numeric token IDs mean for the model.

## Viewing Mermaid in Neovim

Our Neovim setup already has `render-markdown.nvim` with `<leader>um` to toggle rendered Markdown, but it does not render Mermaid blocks. Add a live browser preview for full Mermaid rendering.

In `~/repos/home_directory/dotfiles/base/.config/nvim/lua/plugins/markdown.lua`, add to the returned plugin spec:

```lua
{
	"brianhuster/live-preview.nvim",
	cmd = { "LivePreview" },
	ft = { "markdown" },
	opts = {},
},
```

Then open an article and run `:LivePreview start`; the browser updates as you edit. Alternatives:

- `selimacerbas/markdown-preview.nvim` (`:MarkdownPreview`) for interactive SVGs with zoom, pan, and export.
- `cavanaug/render-markdown-mermaid.nvim` plus `brew install okooo5km/tap/bm` for inline ASCII diagrams in the terminal.
- [Mermaid Live](https://mermaid.live) for a one-off zoomable diagram whose URL can be shared.
- GitHub for the final rendered version of any committed `.md` file.

## Diagram conventions

- One diagram per idea; keep node labels short.
- Standalone diagrams go in `diagrams/<topic>-<what>.md` and are linked from the relevant article or topic hub.
- Diagrams embedded in an article use a fenced `mermaid` block directly in that article.
