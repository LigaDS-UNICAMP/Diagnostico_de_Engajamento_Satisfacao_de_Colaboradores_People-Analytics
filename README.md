# Diagnóstico de Engajamento e Satisfação de Colaboradores com People Analytics

Este projeto tem como objetivo aplicar técnicas de análise exploratória de dados (EDA) e modelagem preditiva em uma base de Recursos Humanos para investigar quais fatores do ambiente de trabalho mais impactam o engajamento, a satisfação e a retenção de talentos, traduzindo os resultados em recomendações práticas para a liderança[cite: 17].

## Tecnologias Utilizadas

* **Linguagem:** Python 3.x
* **Manipulação e Análise de Dados:** Pandas, NumPy
* **Visualização de Dados:** Matplotlib, Seaborn
* **Formatação e Relatórios:** Tabulate
* **Ambiente de Desenvolvimento:** Jupyter Notebook / Google Colab[cite: 17]

## Estrutura do Projeto

```text
├── dataset.csv                # Base de dados de RH utilizada na análise
├── diagnostico_rh.ipynb       # Notebook principal com a análise exploratória e diagnóstico
├── requirements.txt           # Lista de dependências do projeto
├── .gitignore                 # Arquivos e pastas ignorados pelo Git
└── README.md                  # Documentação do projeto
```

## Como Executar

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
   cd seu-repositorio
   ```

2. Crie e ative um ambiente virtual (recomendado):
   ```bash
   python -m venv venv
   # No Windows:
   venv\Scripts\activate
   # No Linux/macOS:
   source venv/bin/activate
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Certifique-se de que o arquivo `dataset.csv` esteja na raiz do diretório e execute o notebook `diagnostico_rh.ipynb` via Jupyter Notebook, VS Code ou Google Colab[cite: 17].
