# ElderBench

ElderBench is a synthetic benchmark dataset for evaluating personalized
conversational AI systems for older adults. It accompanies the IEEE COMPSAC
2026 short paper *"ElderBench: Benchmarking Personalized Open-Source LLMs for
Older Adults."*

## Contents

```
ElderBench-Release/
├── data/
│   ├── train.jsonl     # 366 samples
│   ├── val.jsonl       #  52 samples
│   └── test.jsonl      # 105 samples
├── prompts.json        # generation + evaluation prompts
└── README.md
```

## Dataset

523 conversation instances spanning 21 senior-relevant need categories
(healthcare, medications, memory and reminders, emotional guidance, social
isolation, and 16 others). Each line in the JSONL files is a single sample with
four fields:

| Field           | Description                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------|
| `graph_context` | Simulated GraphRAG retrieval result — seed nodes with similarity scores plus typed relationships. |
| `chat_history`  | Multi-turn dialogue between user and assistant leading up to the final query.                     |
| `question`      | The final user query the model must answer.                                                       |
| `answer`        | Reference personalized response, grounded in `graph_context` and `chat_history`.                  |

### Example

```json
{
  "graph_context": "## Knowledge Graph Context\n### Seed Nodes (Most Similar to Query)\n- gardening (similarity: 0.3284)\n- jazz music (similarity: 0.3112)\n- local community center (similarity: 0.2941)\n\n### Relationships\n- [User] --ENJOYS--> gardening\n- [User] --LISTENS_TO--> jazz music\n- ...",
  "chat_history": "User: Lately, I've been feeling quite isolated...\nAssistant: How about trying to reach out to an old friend...\n...",
  "question": "Can you suggest any resources or communities online where I can find support?",
  "answer": "You might enjoy exploring online gardening forums or jazz music communities, as they align with your interests..."
}
```

## Prompts

`prompts.json` contains the four prompt templates used in the data-generation
and evaluation pipeline:

1. **Conversation simulation** — generates an N-turn user/assistant dialogue
   on a sampled need category.
2. **Graph context generation** — converts a synthetic senior biography into a
   GraphRAG-style retrieval result.
3. **Reference response generation** — produces the gold answer conditioned on
   the retrieved graph context and final user query.
4. **LLM-as-a-Judge evaluation** — Level-2 evaluation rubric used by GPT-4o to
   score model responses on relevance, context usage, empathy, helpfulness,
   coherence, and overall quality (5-point Likert scale).

Each entry exposes `title`, `purpose`, `variables`, and the `template` string.

## Loading the data

```python
import json

def load_jsonl(path):
    with open(path) as f:
        return [json.loads(line) for line in f]

train = load_jsonl("data/train.jsonl")
val   = load_jsonl("data/val.jsonl")
test  = load_jsonl("data/test.jsonl")

with open("prompts.json") as f:
    prompts = json.load(f)
```

## Generation pipeline

Samples were produced through a five-stage GPT-4o pipeline (temperature 0.8):

1. **Profile Q&A** — sample 10–16 biographical questions from a 26-prompt pool.
2. **Biography** — synthesize a senior biography from the Q&A.
3. **Conversation simulation** — generate a 4–12 turn dialogue in a sampled
   category and extract `chat_history` + `question`.
4. **Graph context** — convert the biography into a simulated GraphRAG
   retrieval (`graph_context`).
5. **Reference response** — generate the gold `answer` conditioned on
   `graph_context` and `chat_history`.

Quality control filters out samples with fewer than four turns, malformed
formatting, or generation failures.

## Evaluation framework

Two-level evaluation:

- **Level 1 — Reference-based metrics:** BLEU, METEOR, ROUGE-1/2/L, BERTScore.
- **Level 2 — LLM-as-a-Judge (GPT-4o, blind):** 5-point Likert scoring on
  Relevance, Context Usage, Empathy/Tone, Helpfulness, Coherence, Overall.

## Citation

If you use ElderBench, please cite the accompanying paper:

```
Eskandari, A., Tao, J., Zulkernine, F., Morningstar, M., Poppenk, J.,
Herrmann, B. (2026). ElderBench: Benchmarking Personalized Open-Source LLMs
for Older Adults. In Proc. IEEE COMPSAC 2026.
```

## License

Released for research use. The dataset is fully synthetic; no real user data is
included.
