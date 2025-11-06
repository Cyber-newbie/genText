# 🧬 TxtGenesis  
> **Generate new text datasets in the style of your own, from Bigrams to Transformers**

TxtGenesis is an **AI/ML playground for generative text modeling**.  
It takes a single text dataset (for example, `names.txt`) and **learns the patterns, structures, and style** of that text.  
Then, it generates new text-like samples for eg: realistic names, words, phrases, or even sentences that mimic your training data.

The project showcases the **evolution of text generation models**, starting from simple statistical models to deep learning architectures such as Transformers (like GPT).  
It’s both an **educational tool** and a **research sandbox** for experimenting with the fundamentals of language modeling.

---

## 🚀 Features

- 📂 **Single-File Dataset Input** – Train on any plain text file (`.txt`). Each line can represent a sample (e.g., a name, word, or sentence).  
- 🧠 **Multiple Model Architectures** – Compare and contrast models of increasing sophistication:
  - **Bigram Model** – The simplest character-based frequency model  
  - **Markov Chains / N-Gram Models**  
  - **Recurrent Neural Networks (RNN / LSTM / GRU)**  
  - **Transformer Models** (GPT-like architectures)
- 🔁 **End-to-End Pipeline** – From data preprocessing → training → sampling new data.  
- 📊 **Evaluation & Visualization Tools** – Inspect learned distributions, generated samples, and loss curves.  
- ⚙️ **Customizable Training Configurations** – Choose model size, context length, temperature, and sampling strategies.  
- 🎓 **Educational Focus** – Learn how each model type captures text structure differently.

---

## 🧩 Project Motivation

TxtGenesis is designed as a **learning-by-doing project** to demystify how AI systems generate text.  
Modern models like GPT didn’t appear overnight, they evolved from much simpler statistical foundations.  
This repository helps you **walk through that evolution** step-by-step:

| Model Type | Description | Example Output (Trained on `names.txt`) |
|-------------|--------------|----------------------------------------|
| **Bigram** | Learns probability of each character following another | `Jom`, `Mara`, `Elno` |
| **RNN/LSTM** | Captures sequential patterns and dependencies | `Marielle`, `Jonas`, `Elyra` |
| **Transformer** | Learns context-aware relationships across full text | `Marinella`, `Eliandros`, `Jonavelle` |

Each model learns and generates text differently, providing intuitive insights into how generative models evolve with complexity.

---

## 🧠 How It Works

1. **Input Dataset** – You provide a text file such as `names.txt`.  
   Each line is treated as a training sample (e.g., `"Alice"`, `"Bob"`, `"Charlie"`).  
2. **Preprocessing** – The text is tokenized at the character level (or optionally word level).  
3. **Model Training** – Depending on your choice, TxtGenesis trains a model to predict the next character or token given a context.  
4. **Sampling / Generation** – Once trained, the model can generate new samples by iteratively sampling one token at a time.  
5. **Evaluation & Comparison** – You can visualize training loss, compare models, and explore generated outputs.

---

## ⚡ Example Usage

```bash
# Clone the repository    
git clone https://github.com/yourusername/TxtGenesis.git
cd TxtGenesis

# Install dependencies
pip install -r requirements.txt

# Train a model (choose from bigram, rnn, transformer)
python train.py --data data/names.txt --model bigram
python train.py --data data/names.txt --model transformer

# Generate new samples
python generate.py --model checkpoints/transformer.pt --num_samples 20
