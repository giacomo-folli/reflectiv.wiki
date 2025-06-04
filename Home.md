# 📖 FAQ – Monthly Reflection Diary

Welcome to the FAQ! Here you'll find answers to common questions about using, contributing to, and understanding the **reflectiv** app.

---

## 🛠 General Usage

### ❓ What does this app actually do?

**reflectiv** helps you save links to meaningful conversations—like ChatGPT chats and generate monthly PDF diary prompts from those. It's a tool for digital reflection and personal growth.

---

### ❓ Is my data stored securely?

Your data is stored locally in a SQLite database. In production, it's recommended to configure proper backups, HTTPS, and strong secrets. Currently, there is no remote backup or cloud storage by default.

---

## 🧪 Development & Setup

### ❓ I just cloned the repo. What do I do first?

1. Clone the repo:

   ```bash
   git clone https://github.com/<your-username>/monthly-reflection-diary
   cd monthly-reflection-diary
   ```

2. Create your environment file:

   ```bash
   cp .env.example .env
   ```

3. Start the app with:

```bash
npm install
npm run dev
```

---

### ❓ Where is the database stored?

By default:

* Locally: in the `./data` folder.
* Docker: persisted in a named Docker volume.

You can change the location via the `DATA_DIR` environment variable.

---

## 🔧 Contributing

### ❓ How can I contribute?

You can:

* Open issues for bugs or suggestions
* Improve the documentation
* Submit a pull request (PR)

If you plan to make a big change, please open an issue first to discuss it!

---

### ❓ Do I need to be an expert to contribute?

Not at all! I'm a junior developer myself, and this is my first big fullstack open-source project. I welcome all levels of contributors—especially if you're learning too!

---

### ❓ Why did you build this?

I wanted a simple way to revisit meaningful things I read or wrote each month—especially after using ChatGPT or reading something insightful. This project grew out of that need, and now it’s also become my way of learning fullstack and Docker development.

---

### ❓ How can I contact you?

You can reach me via GitHub Issues or drop a note in any open discussion. I’m always happy to connect!