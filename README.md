# 🤖 Tech Helper Venice

Tech Helper Venice is an AI-powered Jupyter Notebook project that uses **Venice (Mistral-24B via OpenRouter)** to act as your personal **Tech Helper**.  
It explains technical concepts in a **fun, humorous, and beginner-friendly** way — making even complex problems easier to understand.

---

## ✨ Features
- 💡 **AI Tech Helper** – Explains any technical/code question in markdown format.
- 🎭 **Fun & Humorous** – Answers are simple, engaging, and beginner-friendly.
- ⏳ **Streaming Responses** – Get explanations in real time inside Jupyter Notebook.
- 🔑 **Secure API Usage** – Uses API key from `.env` file (never hardcoded).

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/tech-helper-venice.git
cd tech-helper-venice
```
### 2️⃣ Install Dependencies

Make sure you have Python 3.9+. Then install required packages:
```
pip install -r requirements.txt
```

### 3️⃣ Set Up API Key

Create a .env file in the root folder and add your OpenRouter API key:
```
venice=your_api_key_here
```

### 4️⃣ Run the Notebook

Launch Jupyter Notebook and open:
```
Tech Helper Venice.ipynb
```

## 🛠 Requirements

+ Python 3.9+

+ openai

+ requests

+ dotenv

+ IPython

+ notebook (for running Jupyter)

## 🎯 Example Usage

Inside the notebook:
```
problem = """Please explain what this code does and why: 
yield from {book.get("author") for book in books if book.get("author")}"""
stream_answer(problem)
```


✅ The AI will respond with a clear, funny, and markdown-formatted explanation.

### 📜 License

This project is licensed under the MIT License – feel free to use and modify.

### 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to change.
