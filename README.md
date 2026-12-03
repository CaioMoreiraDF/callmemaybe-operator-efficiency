# CallMeMaybe: Identificação de Operadores Ineficientes

> **EN:** Analysis of a virtual telephony service to flag inefficient call-center operators using weighted KPIs (missed calls, waiting time, outbound activity), statistical hypothesis tests (Python) and an interactive Tableau dashboard.

**Dashboard interativo:** [Tableau Public](https://public.tableau.com/app/profile/caio.moreira/viz/CallMeMaybeoperadoresineficientes/VisoGeral) · **Relatório final (CAR):** [`reports/Relatorio_Final_CallMeMaybe.pdf`](reports/Relatorio_Final_CallMeMaybe.pdf)

## Desafio

A CallMeMaybe é um serviço de telefonia virtual para organizações com grandes volumes de chamadas. A empresa quer lançar uma funcionalidade para que supervisores identifiquem **operadores menos eficientes**, definidos por três sinais: muitas chamadas recebidas perdidas, tempo de espera prolongado e, para quem faz chamadas de saída, poucas chamadas ativas.

**Hipóteses testadas**
- H1: operadores com mais chamadas recebidas perdem proporcionalmente mais.
- H2: mais volume implica maior tempo de espera.
- H3: chamadas mais longas implicam menos chamadas ativas.
- H4 e H5: a taxa de perdidas dos clientes e a proporção de operadores ineficientes diferem entre planos tarifários.

## Dados

| Arquivo | Conteúdo |
|:---|:---|
| `telecom_dataset_new.csv` | 53.902 registros × 9 colunas, com ligações agregadas por dia (02/08 a 28/11/2019) |
| `telecom_clients.csv` | 732 clientes × 3 colunas (plano tarifário e data de início) |

307 clientes têm ligações, com 1.092 operadores. Dataset do bootcamp de Análise de Dados da TripleTen (ver [`data/README.md`](data/README.md)).

## Ações

- **Preparação dos dados:** remoção de 4.900 duplicados (~9%, padrão de erro de registro); 7.456 registros sem operador separados em vez de descartados; verificação de consistência entre as tabelas.
- **KPIs ponderados por número de chamadas:** taxa de perdidas, espera média por chamada atendida e chamadas efetuadas por dia ativo. Avaliação só de operadores com ≥ 50 chamadas e ≥ 5 dias ativos (546 de 1.092).
- **Classificação:** cortes relativos (P75 em perdidas e espera, P25 em chamadas efetuadas por dia) e núcleo prioritário com cortes P90/P10.
- **Testes estatísticos:** correlação de Spearman, Kruskal-Wallis com Mann-Whitney e correção de Bonferroni, e qui-quadrado (distribuições muito assimétricas).
- **Dashboard no Tableau Public** com filtros por plano, cliente e classificação.

![Dashboard](Images/Visao_geral_dashboard.png)

![Dashboard](Images/Operadores_dashboard.png)


## Resultados

- **52,7%** das chamadas recebidas são perdidas, e **99,1%** delas nunca chegaram a um operador.
- **21 clientes** concentram **47,9%** das perdidas. Dois deles somam 39,7%, e um perdeu 100% das 17.981 chamadas recebidas (padrão compatível com falha de configuração ou roteamento).
- **106 de 546** operadores avaliados (19%) são ineficientes; **38** permanecem no núcleo com cortes mais rígidos.
- **Volume não explica a ineficiência** (H1 e H2 não confirmadas). H3 confirmada (ρ = −0,24). H4 e H5 com efeito pequeno.

**Recomendações:** alertas em dois níveis (operador e cliente); registrar operador ou motivo de abandono nas chamadas perdidas; revisar roteamento dos clientes críticos; aplicar volume mínimo e exibir "dados insuficientes"; corrigir a origem dos duplicados.

## Ferramentas

Python (Pandas, NumPy, SciPy, Matplotlib), Jupyter Notebook, Tableau Public.

## Como reproduzir

```bash
git clone https://github.com/CaioMoreiraDF/callmemaybe-operator-efficiency.git
cd callmemaybe-operator-efficiency
pip install -r requirements.txt
# colocar os arquivos brutos em data/raw/ (ver data/README.md)
jupyter notebook notebooks/02_implementacao.ipynb
```

## Estrutura

- `notebooks/01_decomposicao_de_tarefas.ipynb`: problema de negócio, qualidade dos dados, hipóteses, KPIs e plano de ação.
- `notebooks/02_implementacao.ipynb`: tratamento, análise, testes e conclusões.
- `data/processed/`: tabelas que alimentam o dashboard.
- `reports/`: relatório final no formato CAR.

## Limitações

Cortes relativos (sempre haverá operadores nos extremos); operadores do mesmo cliente não são independentes; 546 operadores sem volume suficiente; período de crescimento acelerado.

**Autor:** Caio Moreira · [LinkedIn](https://linkedin.com/in/caio-moreira-freitas)
