CampusDesk AI - An English and Nigerian Pidgin AI-Powered Campus Helpdesk

Project Overview
CampusDesk AI is an AI-powered student helpdesk developed as a capstone project. It is designed to answer students' questions about a fictional campus bursary using English and Nigerian Pidgin.
The system retrieves relevant information from bursary notices and provides answers supported by document references.

Project Objectives
- Develop a bilingual student helpdesk.
- Classify student questions according to their intents.
- Retrieve relevant information from campus notices.
- Generate answers based on retrieved evidence.
- Explore voice input and speech recognition.

Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- Hugging Face Transformers
- DistilBERT
- FLAN-T5
- Whisper
- TF-IDF and Cosine Similarity

Dataset
The project uses a prepared dataset containing 120 student questions in English and Nigerian Pidgin, covering four intents:
- Deadlines
- Eligibility
- Required Documents
- Fees

Model Evaluation
Two classification approaches were evaluated:
| Model | Accuracy | Macro F1 |
| TF-IDF + Logistic Regression | 67% | 0.6762 |
| DistilBERT | 79% | 0.7931 |

Information Retrieval and Answer Generation
Eight fictional bursary notices were processed and divided into 22 passages. TF-IDF and cosine similarity were used to retrieve relevant evidence. FLAN-T5 was used for answer generation, alongside rule-based responses for selected questions.

Voice Input
Whisper was explored for speech recognition. Voice input was experimentally tested, but transcription was not consistently reliable, particularly for Nigerian Pidgin.

Important Notice
This project uses fictional bursary information for academic demonstration purposes only. It does not represent an official Obafemi Awolowo University bursary programme or policy.

https://huggingface.co/Olagold200/campusdesk-huggingface-model
