# Dataset Access — Task C1: OPUS-100 English–Urdu (`en-ur`)

- **Source:** Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Shape:** ~750k training pairs, 2,000 validation pairs, 2,000 test pairs

## How to Load
No manual download is required. The notebook loads the dataset automatically via:
```python
from datasets import load_dataset
opus = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
