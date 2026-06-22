# AI Classifier

<div align="center">

**A robust Python package for detecting AI-generated vs. human-written text**

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Powered by Transformers](https://img.shields.io/badge/powered%20by-Hugging%20Face-blueviolet)](https://huggingface.co/)

</div>

## Overview

AI Classifier is a production-ready Python package that leverages state-of-the-art transformer models to accurately classify text as either **AI-generated** or **human-written**. Built on the `roberta-base-openai-detector` model, it provides reliable detection with high confidence scores.

### Key Features

- 🤖 **Advanced Detection**: Uses RoBERTa-based OpenAI detector model for accurate classification
- 📊 **Confidence Scores**: Provides confidence percentages for transparent decision-making
- 🔧 **Chunk Processing**: Automatically handles texts of any length by intelligently chunking
- 📈 **Batch Processing**: Analyzes multiple text chunks to determine overall classification
- ⚡ **Easy Integration**: Simple API for seamless integration into existing workflows

## Installation

### Prerequisites

- Python 3.7 or higher
- pip or conda package manager

### Install via pip

```bash
pip install AI-classifier
```

### Install from Source

```bash
git clone https://github.com/anwesha7151/AI_classifier.git
cd AI_classifier
pip install -e .
```

## Quick Start

### Basic Usage

```python
from AI_text_classifier.classifier import classify_and_print

# Example: Classify a text sample
example_text = """
Machine learning is a subset of artificial intelligence that focuses on enabling 
systems to learn and improve from experience without explicit programming. This 
powerful technology has revolutionized industries ranging from healthcare to finance.
"""

classify_and_print(example_text)
```

**Output:**
```
The text is 'REAL' with 95.32% confidence.
This is Human confidence.
```

## Usage Guide

### Function: `classify_and_print(text)`

Analyzes the input text and prints classification results with confidence metrics.

**Parameters:**
- `text` (str): The text to classify. Must contain at least 120 words for optimal accuracy.

**Returns:** None (prints results directly)

**Raises:**
- Prints a message if text contains fewer than 120 words

**Example:**
```python
from AI_text_classifier.classifier import classify_and_print

user_input = "Your text here..."
classify_and_print(user_input)
```

### Function: `classify_text(text_chunks)`

Low-level function for classifying individual text chunks.

**Parameters:**
- `text_chunks` (list): List of text strings to classify

**Returns:**
- `avg_score` (float): Average confidence score (0.0 - 1.0)
- `labels` (list): Classification labels for each chunk

### Function: `chunk_text(text, chunk_size=200)`

Splits text into manageable chunks for processing.

**Parameters:**
- `text` (str): The text to chunk
- `chunk_size` (int): Number of words per chunk (default: 200)

**Returns:**
- `chunks` (list): List of text chunks

## Model Information

This package uses the **RoBERTa-base OpenAI Detector** model, which is:
- Pre-trained on a diverse dataset of both AI-generated and human-written content
- Optimized for detecting GPT-2 and similar model outputs
- Highly accurate across multiple domains and text styles

**Model Source:** [OpenAI/RoBERTa Detector](https://huggingface.co/roberta-base-openai-detector)

## Requirements

- `transformers >= 4.0.0` - Hugging Face transformers library for model inference

See `setup.py` for the complete list of dependencies.

## Performance Considerations

### Text Length Requirements
- **Minimum:** 120 words recommended for reliable accuracy
- **Optimal:** 200+ words for best performance
- **Chunks:** Text is automatically split into 200-word segments for analysis

### Processing Time
- Depends on text length and available hardware
- GPU acceleration is supported via PyTorch
- CPU inference is fully functional but slower

## Examples

### Example 1: Classify a Short Article

```python
from AI_text_classifier.classifier import classify_and_print

article = """
Artificial Intelligence has transformed our world. From healthcare diagnostics 
to autonomous vehicles, AI applications are becoming increasingly sophisticated 
and prevalent in everyday life. The technology continues to evolve rapidly, 
presenting both opportunities and challenges for society.
"""

classify_and_print(article)
```

### Example 2: Advanced Classification

```python
from AI_text_classifier.classifier import chunk_text, classify_text

long_text = "Your very long text here..."

# Process manually for more control
chunks = chunk_text(long_text, chunk_size=150)
avg_score, labels = classify_text(chunks)

print(f"Confidence Score: {avg_score * 100:.2f}%")
print(f"Individual Chunk Results: {labels}")
```

## Troubleshooting

### Issue: "Need at least 120 words to process"
**Solution:** Ensure your input text contains at least 120 words. Shorter texts are too brief for accurate analysis.

### Issue: Slow performance on CPU
**Solution:** Install PyTorch with CUDA support to leverage GPU acceleration:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### Issue: Model download on first run
**Solution:** First execution will download the model (~350MB). This is normal and only happens once.

## Contributing

We welcome contributions to improve AI Classifier! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Submit a pull request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for full details.

## Citation

If you use AI Classifier in your research or projects, please cite:

```bibtex
@software{ai_classifier_2024,
  title={AI Classifier: AI-Generated vs Human Text Detection},
  author={Anwesha},
  year={2024},
  url={https://github.com/anwesha7151/AI_classifier}
}
```

## Disclaimer

While this classifier provides reliable detection, no AI detection system is 100% accurate. The results should be used as one factor among many when evaluating text authenticity. Always consider the context and use additional verification methods when accuracy is critical.

## Support

For issues, questions, or suggestions, please open an [issue on GitHub](https://github.com/anwesha7151/AI_classifier/issues).

---

**Made with ❤️ by the AI Classifier Team**
