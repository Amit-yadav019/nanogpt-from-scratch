# nanoGPT from scratch

Implementation and notes from following Andrej Karpathy's *"Let's build GPT: from scratch, in code, spelled out"* tutorial.

## Files
- `nanogpt_from_scratch.ipynb` - step-by-step code and notes covering tokenization, bigram model, self-attention, multi-head attention, feedforward layers, and layer normalization
- `nanogpt.ipynb` - combined code in one place

## Setup & Usage
The small version is tested locally using PyTorch (`mps` on Apple Silicon). The full-scale config from the tutorial is included in the notes for running on a GPU (like Google Colab).

To run it, download the Tiny Shakespeare dataset as `input.txt` in the same folder:
```bash
curl -o input.txt [https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt](https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt)