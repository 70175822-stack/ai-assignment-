# C2 data
Loaded automatically from Hugging Face (no manual download):

```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
20,000 train / 1,000 validation / 1,000 test articles are sampled with seed 42. Use a GPU runtime (Colab T4 or Kaggle).
