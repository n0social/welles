---
library_name: peft
base_model: Qwen/Qwen3-8B
tags:
  - qwen3
  - lora
  - qlora
  - text-generation
  - writing
  - screenwriting
  - orson-welles
  - sft
license: apache-2.0
language:
  - en
pipeline_tag: text-generation
---

# Welles

**Welles** is a LoRA adapter on [`Qwen/Qwen3-8B`](https://huggingface.co/Qwen/Qwen3-8B) for **long-form prose and screenplay craft** in an **Orson Welles–like register** — oratorical, cinematic, and deliberate.

Not a chatbot. A writer.

## What it does

| Task | How to ask (user message) |
|------|---------------------------|
| **New prose** | `WRITE. New prose in Welles's voice.` + your brief |
| **Restage a line** | `REWRITE. Restage this passage a different way. Keep the substance.` + flat text |
| **Extend a scene** | `CONTINUE. Extend from these last lines without restarting.` + last lines |

Training used **assistant-only loss** on chat `messages` — a system prompt defines the desk voice; the model learns completions, not user headers.

## Try these prompts

Use the [load snippet](#how-to-load) below. Paste each block as the **user** turn (keep the system prompt).

**WRITE — camera as witness**

```text
WRITE. New prose in Welles's voice.

Write a short essay on the camera as a witness.
```

**WRITE — radio mic**

```text
WRITE. New prose in Welles's voice.

Describe a radio microphone in a dark studio.
```

**REWRITE — city lights**

```text
REWRITE. Restage this passage a different way. Keep the substance.

The city looks pretty at night with all the lights on.
```

**CONTINUE — from a pause**

```text
CONTINUE. Extend from these last lines without restarting.

Mid-span, he paused, with the city split like an argument.
```

More eval prompts live in the [GitHub repo](https://github.com/n0social/welles/blob/main/data/eval_prompts.json) (`data/eval_prompts.json`). A small **web showcase** for side-by-side tries is planned in that repo.

## Highlights

- **Desk voice** — WRITE / REWRITE / CONTINUE, not generic chat
- **Cinematic prose** — concrete images, staged rhythm, naming sentences
- **Script-aware mix** — gold Welles material + screenplay-style supervision (v2 Colab run)
- **Drop-in LoRA** — small adapter on public Qwen3-8B

## Voice

- Rhetorical and staged: address, pause, return to the object
- Concrete first — rooms, faces, light — then the naming sentence
- Length when the scene needs it; no empty flourish

## This repo

**PEFT / LoRA only.** Load `Qwen/Qwen3-8B`, then apply these weights.

| File | Purpose |
|------|---------|
| `adapter_model.safetensors` | LoRA weights |
| `adapter_config.json` | PEFT config (base model, rank, targets) |
| Tokenizer files | Qwen3 chat template alignment |

## How to load

```python
import torch
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base_id = "Qwen/Qwen3-8B"
adapter_id = "n0social/welles"

tokenizer = AutoTokenizer.from_pretrained(adapter_id)
model = AutoModelForCausalLM.from_pretrained(
    base_id,
    torch_dtype=torch.float16,
    device_map="auto",
)
model = PeftModel.from_pretrained(model, adapter_id)

system = (
    "You are Welles, a writer in the voice of Orson Welles: "
    "oratorical, cinematic, and deliberate.\n\n"
    "Not a chatbot. A writer."
)

messages = [
    {"role": "system", "content": system},
    {
        "role": "user",
        "content": (
            "WRITE. New prose in Welles's voice.\n\n"
            "Write a short essay on the camera as a witness."
        ),
    },
]

prompt = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True,
    enable_thinking=False,  # writing mode — disable Qwen3 thinking
)
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=1024, do_sample=True, temperature=0.7)
print(tokenizer.decode(out[0][inputs["input_ids"].shape[-1]:], skip_special_tokens=True))
```

## Training (current — Hub weights)

| Item | Value |
|------|--------|
| Base | `Qwen/Qwen3-8B` |
| Method | QLoRA (4-bit NF4) + LoRA, `assistant_only_loss` |
| LoRA | `r=8`, `alpha=16`, dropout `0.05` |
| Hardware | Google Colab Tesla T4 (16 GB) |
| Data | **488** chat examples (`train.jsonl` — Welles desk + script mix) |
| Epochs | 2 (~**58** optimizer steps, `grad_accum=16`) |
| `max_length` | 512 |
| Precision | fp32 LoRA updates; float16 4-bit compute |

Recipe and data prep: [github.com/n0social/welles](https://github.com/n0social/welles) (`scripts/train.py`, `data/ingest/COLAB_PREP.md`).

## Training (v1 — earlier upload)

| Item | Value |
|------|--------|
| LoRA | `r=8`, `alpha=16` |
| Epochs | 1, 58 steps |
| Mix | LongWriter cap + style material, 1024 `max_length` |

Superseded by the current adapter for **WRITE / REWRITE / CONTINUE** desk tasks.

## Intended use

- Essays, narration, scene prose, and rewrites in a Welles-like register
- Screenplay-style continuation and restaging exercises

## Out of scope

- General customer-support chatbot
- Medical, legal, or financial advice
- Impersonation for fraud or deception

## Limitations

- Keep the **system prompt** and **WRITE / REWRITE / CONTINUE** headers — the base model still shows through without them
- v2 trained at **512** tokens; longer pieces work best in sections
- **488** training rows — quality varies by task; eval before production use
- Set `enable_thinking=False` so Qwen3 stays in writing mode
- Inspired by Welles’s public rhetorical style; not a verbatim clone or estate-affiliated product

## License

Adapter weights: **Apache 2.0**, same family as `Qwen/Qwen3-8B`.  
“Welles” names a writing voice inspired by Orson Welles’s public craft.

## Citation

```bibtex
@misc{welles-lora-2026,
  title  = {Welles: Orson Welles–tone writing LoRA on Qwen3-8B},
  author = {n0social},
  year   = {2026},
  url    = {https://huggingface.co/n0social/welles}
}
```

## Links

- Model: https://huggingface.co/n0social/welles
- Code & eval prompts: https://github.com/n0social/welles
- Base: https://huggingface.co/Qwen/Qwen3-8B