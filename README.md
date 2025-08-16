# 🌐 English–Spanish Translator with Transformers  

Imagine you have a friend who speaks only Spanish, and you want to share a story in English. Instead of translating word-by-word from a dictionary, this AI translator listens, understands the meaning, and retells the story in fluent Spanish—just like a skilled human interpreter.  

This project is exactly that: a Transformer-based English–Spanish translator, built from scratch with TensorFlow/Keras, trained to capture meaning rather than just match words.  

![Requirements](Requirements.png)

---

## ✨ Features  
- **Transformer Architecture** – 4 encoder layers, 4 decoder layers, 8 attention heads, embedding size of 256.  
- **Large Vocabulary** – Supports 16,000 tokens for both languages.  
- **Smart Training** – Teacher forcing to speed learning and improve fluency.  
- **Reproducible Results** – Configurable hyperparameters and easy weight loading.  
- **User-Friendly** – Minimal code to run inference on any English input.  

---

## 📖 How It Works  
1. **Understanding English** – The encoder reads the input sentence, paying attention to context, word relationships, and meaning.  
2. **Crafting Spanish** – The decoder uses that understanding to produce a Spanish sentence that feels natural, even if word order changes.  
3. **End-to-End Flow** –  
   - English text → Vectorized into numbers  
   - Transformer processes meaning  
   - Numbers → Converted back into Spanish text  

---

## 🛠 Tech Stack  
- **Framework:** TensorFlow / Keras  
- **Language:** Python 3  
- **Core Layers:** Multi-Head Attention, Positional Embedding, Feed-Forward Network  
- **Training:** 30 epochs, batch size 512, dropout rate 0.1  

---

## ⚙️ Requirements  

- **Python 3.9+**  
- **TensorFlow ≥ 2.18.0**  
- **Keras ≥ 3.0.0**  
- **NumPy ≥ 1.24.0**  
- **Matplotlib ≥ 3.7.0** (optional, for visualization)  
- **Jupyter Notebook** (optional, for running experiments interactively)  

---

## 📝 Example Outputs  

| English Input | Spanish Output |
|---------------|----------------|
| Good morning! | ¡Buenos días! |
| I love learning new languages. | Me encanta aprender nuevos idiomas. |
| The weather is beautiful today. | El clima está hermoso hoy. |
