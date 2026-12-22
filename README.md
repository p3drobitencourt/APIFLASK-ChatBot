# Assistente RAG

API que responde perguntas usando uma base de conhecimento própria. Ela procura os trechos mais próximos da pergunta e pede a um modelo pronto, o Gemini, que escreva a resposta com base neles.

Nenhum modelo foi treinado aqui: a técnica é **RAG** (geração aumentada por recuperação).

## Como funciona

```mermaid
flowchart LR
    P[Pergunta] --> E[Embedding<br/>da pergunta]
    E --> B[(PostgreSQL<br/>com pgvector)]
    B -->|3 trechos mais próximos| G[Gemini]
    P --> G
    G --> R[Resposta]
```

1. [`gerarEmbeddings.py`](gerarEmbeddings.py) lê os textos, transforma cada um em vetor e grava no banco.
2. [`app.py`](app.py) recebe a pergunta e busca os 3 trechos mais próximos pela distância de cosseno.
3. [`geminiFunctions.py`](geminiFunctions.py) envia a pergunta e os trechos ao modelo, com a instrução de não inventar informação.

## Tecnologias

Python, Flask, PostgreSQL com pgvector e API do Gemini.

## Endpoint

`POST /api`

```json
{ "consulta": "O que é barter?" }
```

Resposta:

```json
{ "mensagem": "..." }
```

## Como rodar

Precisa de Python 3, um PostgreSQL com a extensão `vector` e uma chave da API do Gemini.

```bash
pip install -r requirements.txt
psql -d seu_banco -f schema.sql
python gerarEmbeddings.py
flask --app app run
```

Crie um arquivo `.env` com `GEMINI_API_KEY`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` e `DB_PASSWORD`.

O número de dimensões da coluna `embedding`, em `schema.sql`, precisa ser igual ao do vetor devolvido pelo modelo de embedding.

## Autores

[Pedro Bitencourt](https://www.linkedin.com/in/-pedrobitencourt/) e [Luis Gustavo Teodoro da Silva](https://github.com/LuisGustavo52), Sistemas de Informação, IFSULDEMINAS.
