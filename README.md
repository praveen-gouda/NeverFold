# NeverFold GPT

### Building our own language models. From architecture to intelligence.

NeverFold GPT is an independent language-model research and development project under NeverFold AI.

Our objective is to design, train, evaluate and deploy our own Transformer-based language models, with a progressive roadmap toward larger models.

## Vision

Build an independent language-model ecosystem with our own:

- Transformer architecture
- Tokenization system
- Training pipeline
- Curated dataset pipeline
- Model checkpoints
- Inference engine
- Evaluation framework
- API infrastructure

## Model Roadmap

| Model | Parameters | Status |
|---|---:|---|
| NeverFold GPT | 124M | Experimental model |
| NeverFold Mini | ~1B | Development target |
| NeverFold Core | ~7B | Planned |
| NeverFold Ultra | ~1T | Long-term research |

Parameter counts and statuses will be updated as models are implemented and verified.

## Technology Stack

- Python
- PyTorch
- Transformer architecture
- FastAPI
- Hugging Face ecosystem
- Tokenizers
- CUDA / GPU acceleration
- Vercel for the web frontend

## Project Structure

```text
neverfold-gpt/
├── configs/
├── data/
├── tokenizer/
├── models/
├── training/
├── finetuning/
├── inference/
├── evaluation/
├── api/
├── scripts/
├── tests/
├── docs/
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Development Roadmap

- [x] Initial GPT-style model implementation
- [ ] Validate existing model architecture and checkpoint
- [ ] Build scalable tokenizer pipeline
- [ ] Implement 1B model architecture
- [ ] Verify exact parameter count
- [ ] Build pretraining pipeline
- [ ] Implement resumable training
- [ ] Implement supervised fine-tuning
- [ ] Build inference API
- [ ] Integrate with NeverFold AI
- [ ] Deploy inference infrastructure
- [ ] Evaluate model quality and performance

## Research Principles

1. Train and evaluate models using documented datasets.
2. Track dataset provenance and licensing.
3. Publish reproducible configurations where possible.
4. Report actual training results rather than estimated achievements.
5. Keep model weights and code versions documented.
6. Never represent planned models as completed models.

## Deployment

The NeverFold website can be hosted on Vercel. PyTorch model inference requires a separate persistent model-serving environment.

## Disclaimer

NeverFold GPT is an ongoing research and engineering project. Model capabilities depend on actual training, evaluation and deployment results. Planned model sizes do not represent completed models.

## Author

**NeverFold AI**

Independent LLM research and development.

Repository: `neverfold-gpt`# NeverFold
Independently developed language model by NeverFold AI. Building decoder-only Transformer models, training pipelines, tokenizers and inference infrastructure, with a roadmap from 124M to 1B and beyond.
