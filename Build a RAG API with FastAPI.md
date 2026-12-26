<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a RAG API with FastAPI

**Project Link:** [View Project](http://nextwork.ai/projects/ai-devops-api)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built an API (Application Programming Interface) that answers questions about me, using a small AI (Artificial Intelligence) model running on my own computer. It took about 2 hours, and a lot of that was fighting Windows.

It uses RAG (Retrieval-Augmented Generation): find the right text first, then give it to the model along with the question.

## Doing it by hand first

I asked the model about my career goal without giving it any information. I got a long, generic list.

![The model's generic ten-step answer about career goals](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-devops-api_v3j7x5b9)

Then I pasted facts from my profile into the prompt and asked again. Much better. That's all RAG is, and the rest of the project was automating it.

I used two models through Ollama:

- `nomic-embed-text` turns text into numbers, so text with a similar meaning can be found.
- `qwen2.5:0.5b` reads what was found and writes the answer.

## The knowledge base

I wrote a short profile about my background and goals. A Python script splits it up and stores it in ChromaDB, a database made for searching by meaning.

![Script output: Loaded 4 chunks from profile.txt](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-devops-api_g3h7m2r5)

## What broke

Windows did not like ChromaDB. I had to:

- go down to Python 3.11, so `hnswlib` could install without being compiled
- deal with locks on the SQLite database file
- switch ChromaDB to its Python-only engine, because the Rust one froze while loading documents

## The API

With FastAPI I made an `/ask` endpoint. It finds the two closest chunks, puts them in the prompt and returns the answer.

I asked for my name. It found the right text, "My name is Marc", and then said this:

> Hello! Your full name as provided by Qwen is "Marc." You are a name used in various contexts like on social media or for educational purposes.

The name is right and the rest is nonsense. The search worked. The model is just tiny.

![The /ask response with its answer and the two chunks it used](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-devops-api_j5m1r8t2)

## More than one person

I added a `POST /documents` endpoint so other people can have a profile too. I registered a test user named Jordan.

![Registering Jordan's profile, stored as 4 chunks](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-devops-api_d5g9k3n7)

Every chunk is saved with its owner's name, and the search filters by it. When I asked about Jordan's hobbies, I only got Jordan's: rock climbing, Italian cooking and chess.

![Answer about Jordan's hobbies, using only Jordan's chunks](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-devops-api_r8t2w6y1)

Next I want to put it in a Docker container and deploy it.

---

*Project from [NextWork](http://nextwork.ai/projects/ai-devops-api)*
