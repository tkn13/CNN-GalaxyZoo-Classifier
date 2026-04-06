# Galaxy Morphological Classification

A deep learning project to classify galaxies into Spiral or Elliptical categories using the [Galaxy Zoo 2](https://data.galaxyzoo.org/) dataset.

## 📊 Model Results 

The model was evaluated using standard classification metrics. On the validation/test set, it achieved

| Metric | Value |
|:-------:|:---:|
|Accuracy|	84.72%|
|Precision|	86.97%|
|Recall|	86.33%|
|F1-Score|	0.8665|


## Quick Start

1. **Dependencies:**<br>

```bash
  pip install tensorflow pandas matplotlib kagglehub Pillow
```

2. **Execution:**<br> Run the main.ipynb notebook. It is designed to automatically download the morphological catalog from Galaxy Zoo 2 and fetch images via KaggleHub.