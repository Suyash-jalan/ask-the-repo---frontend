A simple single-page interface for Ask the Repo: paste a GitHub repo link, then ask questions about the code in plain English.

Backend repo (chunking, retrieval, indexing): https://github.com/Suyash-jalan/ask-the-repo---backend

The frontend is a single HTML file ([index.html]) that talks to the backend API. The main work of this project, structure-aware code chunking, retrieval and LLM answers, is in the [backend repo]([backend repo link]).

Screenshot

<!-- Add a screenshot, or delete this line -->
Run it
Start the backend (see the [backend README]([backend repo link])).
Open [index.html] and set the backend URL near the top of the file:
js
const API_URL = "[http://localhost:port]";
Open the file in your browser.
Use it
Paste a public GitHub repo URL and click [Index / Analyze]
Wait for indexing to finish (larger repos take longer)
Ask a question, for example "How does authentication work?"
