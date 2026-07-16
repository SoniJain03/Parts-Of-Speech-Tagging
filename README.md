# 🏷️ Part-of-Speech (POS) Tagging using spaCy

This project demonstrates **Part-of-Speech (POS) Tagging** using the **spaCy** NLP library. The notebook explains how spaCy processes text, tokenizes sentences, assigns grammatical categories (POS tags), and visualizes dependency relationships between words.

---

## 📌 Project Overview

Part-of-Speech (POS) Tagging is one of the fundamental tasks in Natural Language Processing (NLP). It assigns a grammatical category to each word in a sentence, such as:

- Noun
- Verb
- Pronoun
- Adjective
- Adverb
- Determiner
- Preposition
- Conjunction
- Auxiliary Verb

This project demonstrates how spaCy automatically performs POS tagging and shows how the same word can receive different tags depending on the context.

---

## 🚀 Technologies Used

- Python
- spaCy
- en_core_web_sm Language Model
- Jupyter Notebook

---

## 📂 Project Workflow

- Install and import spaCy
- Load the English language model (`en_core_web_sm`)
- Process text using spaCy's NLP pipeline
- Perform tokenization
- Extract:
  - Token
  - POS Tag (`pos_`)
  - Detailed POS Tag (`tag_`)
  - POS description using `spacy.explain()`
- Compare POS tags across different sentences
- Visualize dependency parsing using **displaCy**

---

## 📖 Concepts Covered

- Natural Language Processing (NLP)
- Tokenization
- Part-of-Speech (POS) Tagging
- Universal POS Tags
- Penn Treebank Tags
- Difference between `pos_` and `tag_`
- `spacy.explain()`
- Context-based POS tagging
- Dependency Parsing
- Dependency Visualization using displaCy

---

## 📝 Example

### Input

```text
I left the room.
```

### Output

| Token | POS | TAG |
|-------|-----|-----|
| I | PRON | PRP |
| left | VERB | VBD |
| the | DET | DT |
| room | NOUN | NN |

---

## 🔍 Context-Based POS Tagging

The notebook demonstrates that the same word can have different grammatical meanings depending on the sentence.

Example:

```text
I left the room.
```

Here, **left** is identified as a **Verb**.

```text
Take the first left.
```

Here, **left** functions as a **Noun**.

Similarly,

```text
I read books every day.
```

and

```text
I have read this book.
```

show how **read** receives different detailed POS tags based on tense.

---

## 📊 Dependency Visualization

The project uses **spaCy's displaCy** to generate dependency trees, helping understand the grammatical relationships between words in a sentence.

---

## 📁 Repository Structure

```
POS-Tagging/
│
├── POS_TAGGING.ipynb
├── README.md
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/POS-Tagging.git
```

Install spaCy:

```bash
pip install spacy
```

Download the English language model:

```bash
python -m spacy download en_core_web_sm
```

Run the notebook:

```bash
jupyter notebook
```

---

## 🎯 Learning Outcomes

By completing this project, you will learn:

- How spaCy processes text
- How POS Tagging works
- Difference between `pos_` and `tag_`
- How words change their grammatical role based on context
- How to interpret POS tags using `spacy.explain()`
- Basics of dependency parsing and visualization

---

## 📚 Library Used

- **spaCy** – Industrial-strength Natural Language Processing library for Python.

---

## ⭐ If you found this project useful, consider giving the repository a star!
