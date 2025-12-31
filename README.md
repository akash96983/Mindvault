# MindVault 🧠

**Semantic Personal Notes for your Second Brain**

Traditional note-taking apps fail when you forget the exact keywords you used. **MindVault** is a intelligent application that understands the *intent* and *context* of your thoughts. It uses mathematical representations (embeddings) to connect related ideas, even if they share zero overlapping keywords.

---

## 🚀 Key Features

- **Semantic Vector Search**: Search for "peaceful evening memories" and find notes about "calming sunsets" or "quiet beach walks."
- **Natural Language Interface**: Forget tags and strict keywords—just describe what you're looking for.
- **Contextual Connections**: (Optional) Real-time sidebar that surfacing related past notes as you type.
- **AI-Powered Organization**: (Optional) Automatic tag suggestions (e.g., #Travel, #Health) based on content.

## 🛠 Tech Stack

- **Frontend**: React.js (Modern & Responsive UI)
- **Backend**: Node.js & Express
- **Database**: MongoDB Atlas (with Vector Search Integration)
- **AI/ML**: OpenAI `text-embedding-3-small` for high-dimensional vector embeddings

## 🏗 How it Works

1. **Capture**: Save a note (e.g., *"The sunset at the beach yesterday was calming"*) via the React editor.
2. **Vectorization**: The backend converts the text into a vector (a numerical representation of meaning) using OpenAI.
3. **Storage**: The note and its vector are stored in a MongoDB Atlas collection with a Vector Index.
4. **The "Vibe" Search**: When searching for *"peaceful evening memories"*, the system retrieves the sunset note because "peaceful" and "calming" are mathematically close in vector space.

---

## 🚦 Getting Started (Conceptual)

1. Clone the repository.
2. Set up a **MongoDB Atlas** cluster and create a **Vector Index**.
3. Obtain an **OpenAI API Key**.
4. Configure environment variables (`MONGO_URI`, `OPENAI_API_KEY`).
5. Run `npm install` and `npm start`.

---
Developed as a tool for deeper thought and effortless recall.
