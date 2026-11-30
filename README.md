# mini-RAG

PS1="${PS1%\\$ }\n\$ "

pip install -r requirements.txt

uvicorn main:app --reload --host 0.0.0.0 --port 5000