Problem Statement: The goal of this project is to automatically match a candidate's resume against a job description and determine how well the candidate's skills and experience align with the role. Rather than a traditional classification task, this is a semantic similarity and retrieval system — the output is a match score, a skill gap analysis, and AI-generated career advice.
Tech Stack & Architecture: The system is built as an end-to-end NLP pipeline using three main components working together
Models & Techniques Used:
Sentence Transformer (all-MiniLM-L6-v2) — A Hugging Face embedding model that converts resume and job description text into 384-dimensional dense vectors. Used to compute cosine similarity between the two documents and to semantically match individual skills (not just exact keyword matching).
BERT-based NER (dslim/bert-base-NER) — A Hugging Face Named Entity Recognition model used to extract skills, technologies, and organization names from both the resume and job description. This is combined with regex patterns for tech-specific terms (Python, Docker, AWS, etc.).
Pinecone (Vector Database) — Resume embeddings are stored in a Pinecone serverless index. When a job description is provided, it is embedded and used to query Pinecone to retrieve the top-K most similar resumes from the database — enabling recruiter-style retrieval across multiple candidates.
GLM-4.7-Flash (via OpenRouter) — A large language model accessed through the OpenRouter API. It receives the match score, matched/missing skills, and snippets of the resume and job description, then generates a structured career advisory report with strengths, gaps, and actionable recommendations.
PyPDF2 — Used to extract raw text from uploaded PDF resumes.
Workflow:
Extract text from resume (PDF or TXT)
Extract skills from both resume and job description using NER + regex
Embed and store resume in Pinecone vector database
Calculate semantic similarity score between resume and job description
Semantically match resume skills to job required skills (threshold: 70% similarity)
Search Pinecone for similar resumes in the database
Generate AI insights using GLM-4.7-Flash
Output (tested on an ML Engineer job description):
Match Score: 50.5% — Status: Needs Improvement
Matched Skills (7/16): NLP, GCP, Machine Learning, Deep Learning, AI, TensorFlow, SQL
Missing Skills (9/16): Docker, Kubernetes, AWS, PyTorch, Git, REST API, NoSQL
Similar Resumes Retrieved from Pinecone: 3 candidates at ~50.6% similarity
GLM-4.7-Flash then generates a personalized improvement plan based on the gaps

