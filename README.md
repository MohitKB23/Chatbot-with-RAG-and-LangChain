🤖 Chatbot with RAG and LangChain

Retrieval Augmented Generation (RAG) allows you to provide context to your conversations! 
Here we build a RAG chatbot with Python, LangChain, ChromaDB and OpenAI which answers questions based on the PDF files you feed it.

Prerequisites
•	Python 3.11+

🛠️ Installation & Setup

1. Clone the repository:
git clone https://github.com/MohitKB23/
cd Chatbot-with-RAG-and-LangChain

2. Create a virtual environment
python -m venv venv
3. Activate the virtual environment
venv\Scripts\Activate
(or on Mac): source venv/bin/activate
4. Install libraries
pip install -r requirements.txt
5. Add OpenAI API Key
Create the .env file in the directory folder. Add your OpenAI API Key into it.

▶️ How to Run ?

•	Open a terminal in VS Code
•	Execute the following command:
python ingest_database.py
python chatbot.py

📂 Project Structure
Chatbot-with-RAG-and-LangChain/
│── chatbot.py          # Main chatbot implementation
|── ingest_database.py  # Ingest an empty database with initial data required for application to function
│── .env                # Environment variables
│── requirements.txt    # Python dependencies
│── README.md           # Project documentation