# AI Chatbot with NLTK

A rule-based command-line chatbot that answers basic questions about Natural Language Processing (NLP).

## Features

- Responds to greetings and "how are you" / "what is your name"
- Answers questions on what NLP is, its uses, importance, working and examples
- Gives a fallback reply for unknown questions
- Type `quit` to exit

## How it works

Each question pattern is a regular expression paired with predefined replies. NLTK's `Chat` class (`nltk.chat.util`) matches the input and returns a reply. No model is trained.

## Technologies

Python 3, NLTK

## How to run

```bash
git clone https://github.com/jukantiabhilash10/AI-CHATBOT-WITH-NLP.git
cd AI-CHATBOT-WITH-NLP
pip install -r requirements.txt
python chatbot.py
```

## Sample conversation

```text
You: hello
ChatBot: Hi there!
You: What is NLP?
ChatBot: NLP (Natural Language Processing) is a branch of AI that helps computers understand, interpret, and generate human language.
You: quit
ChatBot: Goodbye!
```

## Output

![Output 1](https://github.com/user-attachments/assets/8a31dee5-53fd-472d-ac11-cd1110fca9a5)

## Possible improvements

- Tokenise and lemmatise input so differently worded questions still match
- Add more topics
