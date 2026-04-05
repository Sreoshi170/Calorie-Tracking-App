# 🍽️ Calorie Tracker AI App

An AI-powered web application that analyzes food images and estimates nutritional values such as **calories, carbs, protein, and fats** using advanced AI models.

---

## 🚀 Features

✨ Upload food images or capture using camera
🤖 AI-based food recognition using Groq API
📊 Displays:

* Calories
* Carbohydrates
* Protein
* Fats

📷 Image preview before processing
⚡ Real-time loading & progress indicator
🛑 Error handling with fallback data

---

## 🧠 Tech Stack

* **Frontend:** HTML, Tailwind CSS, JavaScript
* **AI Model:** Groq (LLaMA-based model)
* **Image Hosting:** ImgBB API
* **Browser APIs:** MediaDevices (Camera access)

---

## 📸 How It Works

1. Upload or capture a food image
2. Image is uploaded to ImgBB
3. Image URL is sent to Groq AI
4. AI analyzes food items
5. Nutritional data is returned & displayed

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/calorie-tracker-ai.git
cd calorie-tracker-ai
```

---

### 2️⃣ Add API Keys

Replace the placeholders in your JavaScript file:

```js
const IMGBB_API_KEY = "YOUR_IMGBB_KEY";
const GROQ_API_KEY = "YOUR_GROQ_API_KEY";
```

---

### 3️⃣ Run the Project

Simply open:

```bash
index.html
```

OR use Live Server in VS Code.

---

## 🔐 Important Note (Security)

⚠️ Do NOT expose API keys in production.

For better security:

* Use `.env` files
* Create a backend (Node.js / Express)
* Store keys securely

---

## 🧪 Example Output

```json
{
  "items": [
    {
      "item_name": "Grilled Chicken",
      "total_calories": 250,
      "total_protein": 30,
      "total_carbs": 0,
      "total_fats": 5
    }
  ]
}
```

---

## ⚠️ Limitations

* Accuracy depends on AI model
* Requires internet connection
* API rate limits may apply
* Some foods may not be detected correctly

---

## 🔥 Future Improvements

* 🔐 Secure backend integration
* 📱 Mobile responsive UI improvements
* 🧠 Better food detection model
* 📊 Nutrition charts & analytics
* 🌐 Deployment (Vercel / Netlify)

---


## ⭐ Show Your Support

If you like this project:

👉 Star the repo
👉 Share with others
👉 Contribute improvements

---

## 📬 Contact

Feel free to connect for collaboration or feedback!
