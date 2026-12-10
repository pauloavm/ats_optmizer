# ATS Optimizer

App em Streamlit que compara um currículo com a descrição de uma vaga e gera uma versão adaptada para sistemas de triagem (ATS), usando a API da OpenAI (`gpt-4o-mini`).

## O que faz

- Lê currículos em PDF ou DOCX
- Mostra um score estimado de aderência, pontos fortes e lacunas
- Dá dicas de preenchimento para Gupy, inHire, LinkedIn, Indeed, Catho e Infojobs
- Exporta o currículo adaptado em Markdown, PDF e DOCX

## Como executar

```bash
pip install -r requirements.txt
# o app também precisa do python-dotenv e do fpdf2 (que substitui o fpdf)
pip uninstall -y fpdf
pip install python-dotenv fpdf2
```

Crie um arquivo `.env` na pasta do projeto (ele já está no `.gitignore`):

```
OPENAI_API_KEY=sua_chave
```

```bash
streamlit run app.py
```

## Privacidade

O texto do currículo e da vaga é enviado à API da OpenAI para análise. O score é uma estimativa do modelo, não o cálculo de nenhum ATS.
