# IDEB Insights — protótipo de análise de indicadores educacionais

Aplicação web didática para exploração de dados educacionais e demonstração de regressão supervisionada, com Django, Python e scikit-learn.

## Objetivo

Organizar dados tabulares, apoiar a exploração de indicadores escolares e investigar a previsão de valores numéricos de IDEB. O modelo implementado no código usa **KNeighborsRegressor**, não um classificador nem um modelo de linguagem.

## Estrutura

| Componente | Finalidade |
|---|---|
| `insights/` | Importação, visualização e análise de dados; funções de regressão KNN |
| `training/` | Estrutura inicial de funcionalidades de treinamento |
| `accounts/` e `people/` | Componentes de usuários e acesso |
| `core/` | Recursos compartilhados |
| `ideb_go/` | Configuração do projeto Django |
| `uploads/` | Arquivos históricos de divulgação de escolas de Goiás (2023) |
| `requirements.txt` | Dependências existentes |

## Tecnologias

Python, Django 4.2, pandas, scikit-learn, matplotlib, seaborn, Plotly e SQLite (ambiente de desenvolvimento).

## Como executar localmente

```bash
git clone https://github.com/Ujeverson/ideb_go.git
cd ideb_go
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Acesse `http://127.0.0.1:8000/`. A configuração existente é destinada ao desenvolvimento local. Antes de disponibilizar publicamente, configure a chave secreta por variável de ambiente, desative DEBUG, revise os arquivos de upload e permissões, e faça uma avaliação de segurança.

## Dados e interpretação

A fonte de referência para resultados e metodologia do IDEB é o [INEP — IDEB](https://www.gov.br/inep/pt-br/areas-de-atuacao/pesquisas-estatisticas-e-indicadores/ideb). Antes de usar os CSVs históricos, confirme o esquema, o recorte e os termos de disponibilização da fonte.

As métricas de regressão utilizadas no código incluem MSE e R². Não são apresentadas aqui como resultados validados externamente. Para uso científico, é necessário definir uma divisão adequada (por escola, ou por período, conforme a pergunta), ajustar transformações apenas no treino e documentar os resultados.

**Status:** protótipo acadêmico em desenvolvimento, sem validação externa ou implantação de produção demonstrada nesta revisão.

Documentação revisada com apoio de IA generativa; código e dados originais preservados.
