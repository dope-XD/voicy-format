# voicy-format

The formatting model behind [Voicy](https://github.com/dope-XD)'s smart formatting. It turns raw
dictation (English, Hindi and Roman Hinglish) into finished text: punctuation, grammar fixes,
paragraphs, numbered and bulleted lists, and email layout. It never rewords or adds content.

- Base: [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) (Apache-2.0), LoRA r=32 merged, GGUF Q8_0 (639 MB)
- Speed: about 0.1 s per dictation on a laptop GPU
- Voicy downloads this file and installs it into Ollama by itself. You don't need to do anything.

## Use it by hand with Ollama

Download `voicy-format-v5.q8_0.gguf` from the [latest release](../../releases/latest), then put this
next to it as `Modelfile` and run `ollama create voicy-format -f Modelfile`:

```
FROM ./voicy-format-v5.q8_0.gguf
TEMPLATE """{{- range .Messages }}<|im_start|>{{ .Role }}
{{ .Content }}<|im_end|>
{{ end }}<|im_start|>assistant
"""
PARAMETER stop "<|im_end|>"
PARAMETER stop "<|im_start|>"
PARAMETER temperature 0
PARAMETER top_k 1
PARAMETER num_ctx 2048
```

System prompt: `Format this dictation. mode: normal` (or `mode: scannable` for short paragraphs and
bullets). Optionally add a second line `names: Priya, Rahul` to spell names. Send the dictation as
the user message. Don't send `think: false`: the model was trained without a thinking block.

## Training data

- Synthetic dictation generated locally with Qwen3-8B, rendered into spoken form (fillers, self-corrections, counted lists, spoken punctuation)
- [Disfl-QA](https://github.com/google-research-datasets/disfl-qa) (Google, CC BY 4.0): spoken self-corrections
- [CoEdIT](https://huggingface.co/datasets/grammarly/coedit) (Grammarly, Apache-2.0): grammar fixes, filtered to edits that keep the words
- [CMU Hinglish DoG](https://huggingface.co/datasets/cmu_hinglish_dog): Roman Hinglish conversation

## License

Apache-2.0, like the Qwen3 base model. Disfl-QA material is used under CC BY 4.0.
