# 🚀 Local LLM Chatbot with Gradio

This project provides a simple **chatbot interface** built with [Gradio](https://www.gradio.app/), powered by a locally running LLM API (e.g. [Ollama](https://ollama.ai/) or similar).  
The chatbot maintains **conversation history** and interacts with the model using REST API calls.

---

## 📂 Project Structure
```
.
├── chatbot.py   # Main application script
├── requirements.txt
└── README.md
```

---

## ⚙️ Requirements

- Python 3.8+
- A local LLM server running on `http://localhost:11434/api/generate`  
  (you can replace the URL with your own model endpoint)
- Install dependencies:

```bash
pip install -r requirements.txt
```

`requirements.txt` should contain:
```
gradio
requests
```

---

## 📝 How It Works

1. **Collects Input**  
   User enters a prompt into the Gradio textbox.

2. **Maintains History**  
   Each prompt is stored in a `history` list to preserve conversational context.

3. **Builds API Request**  
   A JSON payload is sent to the local model API:
   ```json
   {
     "model": "codeguru",
     "prompt": "conversation history...",
     "stream": false
   }
   ```

4. **Parses Response**  
   The model’s reply is extracted from the API’s JSON output and returned to the UI.

5. **Displays Output**  
   Gradio shows the assistant’s response in a **large textbox** for readability.

---

## ▶️ Running the App

```bash
python chatbot.py
```

After launch, Gradio will open a local web interface (usually at `http://127.0.0.1:7860`).

---

## 💻 Example Usage

- **Input:**
  ```
  I have 5 bananas and 7 grapes. I eat 2 bananas and give away 3 grapes. Then I buy a dozen apples and 2 packs of blueberries. Each pack of blueberries contains 25 berries. How many total pieces of fruit do I have at the end?
  ```

- **Output (example):**
  ```
  You started with 5 bananas + 7 grapes = 12 fruits.
  After eating and giving away: 3 bananas + 4 grapes = 7 fruits.
  Adding 12 apples + 50 blueberries = 62 fruits.
  Total = 69 fruits.
  ```

---

## 🛠️ Customisation

- Change the **model name** in the payload (`"model": "codeguru"`) to your preferred model.  
- Adjust the **output box size** in Gradio:
  ```python
  outputs=gr.Textbox(lines=15, label="Response")
  ```

---

## 📜 License
MIT License. Free to use and modify.
