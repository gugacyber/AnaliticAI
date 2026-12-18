# AnaliticAI

Aplicação interativa em Python que transforma planilhas Excel (`.xlsx`) em relatórios visuais e inteligentes: estatísticas descritivas, gráficos, insights automáticos e uma apresentação PowerPoint pronta para download.

## O que o projeto faz

- Faz upload de uma planilha `.xlsx`.
- Exibe uma prévia dos dados e estatísticas descritivas.
- Gera gráficos (distribuição de idades e salário por departamento) quando as colunas esperadas existem.
- Calcula insights estatísticos simples (média salarial geral, maior e menor média por departamento).
- Opcionalmente, gera um insight com IA usando a API de inferência da Hugging Face (token informado na barra lateral).
- Exporta um relatório em PowerPoint (`.pptx`) com tabelas, gráficos e o insight de IA.

## Stack

- Python 3
- Streamlit
- pandas / openpyxl
- matplotlib / seaborn
- python-pptx
- requests (integração com a Hugging Face)

## Como rodar localmente

```bash
cd AnaliticAI
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Depois, abra a URL exibida no terminal (normalmente `http://localhost:8501`), envie `data/dados_exemplo.xlsx` e, se quiser o insight com IA, informe um token da Hugging Face na barra lateral.

## Estrutura

```text
AnaliticAI/
├── app.py                  # Aplicação Streamlit
├── data/dados_exemplo.xlsx # Planilha de exemplo
├── requirements.txt        # Dependências
└── output/                 # Relatórios gerados (exemplo versionado)
```

## Próximos passos

- Adicionar testes automatizados para o processamento dos dados e a geração do PowerPoint.
- Validar o schema da planilha e exibir mensagens amigáveis para arquivos inválidos.
- Tornar o modelo da Hugging Face configurável e tratar limites de taxa da API.
- Remover artefatos gerados (`output/relatorio.pptx`) do versionamento.
- Internacionalizar a interface e melhorar o tratamento de erros na geração de gráficos.
