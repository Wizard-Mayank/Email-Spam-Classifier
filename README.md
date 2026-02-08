# 📧 Spam or Not? Let's Find Out! 🕵️

![Spam Detection](https://media.giphy.com/media/3o7btPCcdNniyf0ArS/giphy.gif)

## What's This? 🤔

Ever wondered if that "YOU WON A MILLION DOLLARS 💰" message is legit? (Spoiler: it's not)

This project helps you figure out if your emails/SMS are spam or ham (yes, non-spam is called ham 🍖). Built with machine learning magic ✨

## How It Works 🎯

1. Feed it a message 📝
2. AI goes brrrr 🤖
3. Get your answer: Spam or Not Spam! 

Simple as that.

## Tech Stack 🛠️

- **Python** - Because I'm not masochist
- **Streamlit** - Makes pretty web apps fast
- **Scikit-learn** - For the ML wizardry
- **NLTK** - Word processing ninja
- **Pandas** - Data wrangling beast

## Getting Started 🚀

### Install the goods:
```bash
pip install streamlit scikit-learn nltk pandas
```

### Download NLTK stuff:
```python
import nltk
nltk.download('stopwords')
nltk.download('punkt')
```

### Run the app:
```bash
streamlit run app.py
```

Boom! 💥 Your spam detector is alive at `localhost:8501`

## The Model 🧠

Trained on **5,000+ real messages** using:
- TF-IDF Vectorization (fancy word counting)
- Multinomial Naive Bayes (sounds smart, works great)
- **97%+ accuracy** (not bad, eh?)

![ML Model](https://media.giphy.com/media/l0HlIHz7I8Vlgvvws/giphy.gif)

## Features ✨

- ⚡ Lightning fast predictions
- 🎨 Clean, simple interface
- 🔒 No data stored (I'm not THAT evil)
- 🤖 Actually works (shocking, I know)

## File Structure 📁

```
├── app.py              # Streamlit app
├── model.pkl           # Trained model
├── vectorizer.pkl      # TF-IDF vectorizer
└── README.md          # You are here 👋
```

## Fun Facts 🎉

- The model learned from 653 spam messages (they exist so I don't have to suffer)
- "Free" and "call" are the most spammy words
- Ham messages are 7x more common (humanity restored ✅)

## Contributing 🤝

Found a bug? Want to make it better? PRs welcome! Just don't spam me 😄

## License 📜

Do whatever you want with it. Build something cool! 🎨

---

Made by Mayank Pandey 😎 using too much coffee ☕

![Goodbye](https://media.giphy.com/media/3oz8xIsloV7zOmt81G/giphy.gif)