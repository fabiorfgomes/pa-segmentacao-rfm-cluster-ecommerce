# Segmentação de Clientes por Valor (RFM e Clusterização) em E-commerce de Moda

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?logo=scikitlearn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-notebooks-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/status-projeto%20conclu%C3%ADdo-2E7D5B)

Projeto Aplicado da pós-graduação em **Ciência de Dados com IA** (XP Educação).

**Aluno:** Fábio Roberto Gomes Filho · **Orientador:** Marcos Prochnow

O projeto segmenta a base de clientes de um e-commerce de moda feminina (LLVE) por **valor e propensão à recompra**. Ele combina a análise **RFM** (Recência, Frequência e Valor) com **clusterização K-Means** para direcionar ações de marketing e a verba de remarketing a cada perfil de cliente.

---

## Sumário
- [Problema](#problema)
- [Abordagem](#abordagem)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Principais resultados](#principais-resultados)
- [Como reproduzir](#como-reproduzir)
- [Medição do impacto (H3)](#medição-do-impacto-h3)
- [Privacidade e LGPD](#privacidade-e-lgpd)
- [Versionamento](#versionamento)

---

## Problema
A LLVE capta clientes por tráfego pago contínuo e lança coleções a cada cerca de 45 dias. Mesmo assim, trata toda a base da mesma forma nas campanhas: **79% das clientes compraram uma única vez**, e não existe diferenciação entre clientes de maior ou menor potencial de recompra.

> **Pergunta do projeto:** como segmentar as clientes por valor e propensão à recompra para direcionar estratégias de marketing e retenção diferenciadas, reduzindo o desperdício de verba de mídia e aumentando a proporção de clientes recorrentes de alto valor?

## Abordagem
A solução é construída em duas camadas: o método é **desenvolvido e validado em uma base pública** (Olist, cerca de 93 mil clientes) e depois **aplicado à base real** da LLVE (1.321 clientes).

```mermaid
flowchart LR
    A[Coleta e integração] --> B[Limpeza e tratamento]
    B --> C[EDA]
    C --> D[RFM por cliente]
    D --> E[Linha de base<br/>RFM por regras]
    D --> F[Pré-processamento<br/>log M + StandardScaler]
    F --> G[K-Means<br/>escolha e validação de k]
    G --> H[Nomeação dos segmentos]
    H --> I[Playbook + verba<br/>de remarketing]
    I --> J[Públicos para<br/>Meta Ads, e-mail e WhatsApp]
```

| Sprint | Período | Requisitos | Notebook final |
|---|---|---|---|
| 1 · Preparação | 02/11 – 08/11/2026 | R01–R05: ambiente, integração, limpeza e EDA da Olist; preparação e pseudonimização da base LLVE | [`PA_Sprint1_Olist`](notebooks/sprint-1/PA_Sprint1_Olist.ipynb) · [`PA_Sprint1_LLVE`](notebooks/sprint-1/PA_Sprint1_LLVE.ipynb) |
| 2 · Construção | 09/11 – 15/11/2026 | R06–R11: RFM, linha de base por regras, pré-processamento, K-Means, validação e nomeação (Olist) | [`PA_Sprint2_Olist`](notebooks/sprint-2/PA_Sprint2_Olist.ipynb) |
| 3 · Aplicação | 16/11 – 23/11/2026 | R12–R16: aplicação à LLVE, hipóteses H1 e H4, playbook, públicos e validação com o negócio | [`PA_Sprint3_LLVE`](notebooks/sprint-3/PA_Sprint3_LLVE.ipynb) |

**Técnicas:** RFM com quintis · K-Means (cotovelo, silhueta, Davies-Bouldin) · estabilidade por Adjusted Rand Index e bootstrap · Kruskal-Wallis com ε² · Mann-Whitney · qui-quadrado com V de Cramér · regressão logística com variáveis de controle · pseudonimização por SHA-256.

## Estrutura do repositório
```
.
├── notebooks/
│   ├── sprint-1/
│   │   ├── PA_Sprint1_Olist.ipynb      # R01–R04 · versão final
│   │   ├── PA_Sprint1_LLVE.ipynb       # R05 · versão final
│   │   └── versoes/                    # versões intermediárias (v1, v2, ...)
│   ├── sprint-2/
│   │   ├── PA_Sprint2_Olist.ipynb      # R06–R11 · versão final
│   │   └── versoes/
│   └── sprint-3/
│       ├── PA_Sprint3_LLVE.ipynb       # R12–R16 · versão final (v7)
│       └── versoes/
├── docs/figuras/                       # figuras usadas neste README
├── CHANGELOG.md                        # descrição de cada versão
├── requirements.txt
└── README.md
```
Os notebooks na raiz de cada pasta de sprint são as versões finais, citadas no relatório. A pasta `versoes/` mantém a evolução do trabalho requisito a requisito, descrita no [CHANGELOG](CHANGELOG.md).

## Principais resultados

### Olist (base de validação, 93.261 clientes, k = 4)
| Segmento | % clientes | % receita |
|---|---|---|
| Recorrentes | 3,0% | 5,7% |
| Alto Valor · Compra Única | 30,2% | 57,0% |
| Compra Única Recente | 37,7% | 15,9% |
| Inativos | 29,1% | 21,5% |

Silhueta de 0,368, Davies-Bouldin de 0,785 e ARI mínimo de 0,979 entre 10 sementes.

![Perfil dos segmentos na Olist](docs/figuras/olist_perfil_segmentos.png)

### LLVE (base real, 1.321 clientes, k = 5)
| Segmento | % clientes | % receita | % da verba de remarketing |
|---|---|---|---|
| Campeões | 7,5% | 28,8% | 29% |
| Recorrentes | 12,9% | 17,0% | 17% |
| Alto Valor · Compra Única | 16,6% | 22,4% | 24% |
| Compra Única Recente | 37,9% | 19,8% | 25% |
| Inativos | 25,2% | 12,0% | 5% |

- **Fidelização:** na LLVE, quem recompra representa 20,4% das clientes e **45,9% da receita**. Na Olist, eram 3,0% e 5,7%.
- **H4 suportada:** o Ceará recompra 29,4%, contra 11% a 17% nas demais regiões (p < 0,001).
- **H1 não suportada:** o ticket da 1ª compra, sozinho, não prevê recompra. O efeito aparece mascarado pela região, por causa do frete.
- **Validação:** o playbook foi aprovado pela Gestora de Marketing para teste a partir do próximo lançamento de coleção.

### Públicos para o Meta Ads
O notebook final gera 9 públicos (e-mail e telefone em hash SHA-256, no formato do Meta Ads): um por segmento, os Recompradores (Campeões + Recorrentes, para a mídia paga) e a lista de todas as compradoras (exclusão e Lookalike).

**Ajuste de 27/11/2026 (v7):** dois públicos passaram a incluir a coluna `value`, com o valor total pago por cliente. Com ela, o Meta cria um **público semelhante por valor**, que dá mais peso às clientes que mais gastaram.

| Arquivo | Clientes | Uso |
|---|---|---|
| `LLVE_8_Todas_compradoras_com_valor_Meta.csv` | 1.321 | **Semente recomendada** para o público semelhante por valor |
| `LLVE_9_Recompradores_com_valor_Meta.csv` | 269 | Comparação com a semente principal |

Para usar no Gerenciador de Anúncios: **Públicos → Criar público → Lista de clientes → opção "inclui o valor do cliente"**. Mapeie a coluna `value` como valor do cliente e crie o público semelhante (1%, Brasil) a partir dele. A semente com todas as compradoras é a recomendada porque é cinco vezes maior e, com a coluna de valor, continua ponderada pelas clientes de maior gasto.

![Segmentos da LLVE e comparação com a Olist](docs/figuras/llve_segmentos_vs_olist.png)
![Hipóteses H1 e H4](docs/figuras/llve_hipoteses_h1_h4.png)

## Como reproduzir
1. **Dados públicos:** baixe o [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) e coloque os CSVs em `MyDrive/PROJETO APLICADO CD/PROJETO APLICADO/DATASET`.
2. **Ambiente:** abra os notebooks no Google Colab. Para execução local, use `pip install -r requirements.txt`.
3. **Ordem de execução:** as sprints dependem umas das outras. Execute nesta ordem:
   1. `PA_Sprint1_Olist`
   2. `PA_Sprint1_LLVE`
   3. `PA_Sprint2_Olist`
   4. `PA_Sprint3_LLVE`

   Cada notebook confere, na primeira célula, se os arquivos de entrada existem.
4. **Base LLVE:** é privada e não está no repositório. Os notebooks da LLVE exigem a chave `LLVE_SALT` nos *Secrets* do Colab e a pasta restrita `DADOS LLVE`.

## Medição do impacto (H3)
A hipótese de que a comunicação diferenciada por segmento aumenta a recompra (H3) depende da execução das campanhas e será medida depois do projeto:

| Item | Definição |
|---|---|
| Marco zero (D0) | Lançamento da coleção de dezembro/2026, quando o playbook entra em uso |
| Indicador | Taxa de recompra em 90 dias por segmento = clientes com ao menos 1 pedido entre D0 e D0 + 90 ÷ clientes do segmento em D0 |
| Linha de base | Mesma taxa no mesmo período do ano anterior (dez/2025 a mar/2026) |
| Leituras | Parcial em D0 + 45 dias (por volta de jan/2027); final em D0 + 90 dias (por volta de mar/2027) |
| Critério de sucesso | Taxa dos segmentos trabalhados pelo menos 20% acima da linha de base |

## Privacidade e LGPD
- A base da LLVE é **pseudonimizada** na Sprint 1: cada cliente vira um hash SHA-256 do e-mail com uma chave secreta, guardada fora do código.
- **Nenhum dado pessoal** aparece nos notebooks ou neste repositório. As saídas publicadas contêm apenas números agregados.
- Os públicos para o Meta Ads saem em hash SHA-256 no formato da plataforma. Esses arquivos e a lista operacional de e-mail e WhatsApp ficam apenas na pasta restrita da empresa.
- O `.gitignore` bloqueia arquivos de dados (`.csv`, `.parquet`, `.xlsx`, `.joblib`) para evitar envios acidentais.

## Versionamento
- As mensagens de commit seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/) (`feat`, `fix`, `refactor`, `docs`, `chore`).
- O [CHANGELOG](CHANGELOG.md) descreve o que mudou em cada versão de cada notebook.
