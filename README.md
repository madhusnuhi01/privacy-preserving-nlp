# Privacy-Preserving NLP (DistilBERT)

This project demonstrates how **encrypted messages** (e.g., WhatsApp chats) can still be processed for NLP tasks in a privacy-aware way. It uses **DistilBERT** for text classification after simulating encryption and decryption steps.

## Highlights
- Focus on **NLP × Encryption** for secure communication.  
- Simulates encrypted inputs and applies preprocessing pipeline.  
- Uses **DistilBERT** for lightweight transformer-based classification.  
- Evaluation with standard classification metrics.  

## Getting Started
```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m ipykernel install --user --name privacy-preserving-nlp
```

Run the notebook:
```bash
jupyter notebook PrivacyPreservingNLP.ipynb
```

## Repository Structure
```
.
├── PrivacyPreservingNLP.ipynb
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Citation
If you use or extend this work, please cite:
> Panda, M. (2025). Privacy-Preserving NLP (DistilBERT).

## License
MIT
