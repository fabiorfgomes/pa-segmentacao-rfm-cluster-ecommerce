# Changelog

As mudanças relevantes do projeto estão registradas neste arquivo, no formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Cada sprint corresponde a uma versão do projeto. Dentro de cada sprint, as versões dos notebooks (v1, v2, ...) registram a evolução requisito a requisito. As versões intermediárias ficam em `notebooks/sprint-N/versoes/`.

## [Não lançado]
- Medição da H3 (taxa de recompra em 90 dias por segmento) a partir do lançamento de coleção de dezembro/2026, com leitura final por volta de março/2027.

## [final] — 2026-12-02 · Encerramento do projeto
### Alterado
- README atualizado para a versão final: status do projeto, públicos com valor da cliente e plano de medição do impacto (H3).

## [sprint-3 · v7] — 2026-11-27 · Públicos com valor da cliente
Notebook final: `notebooks/sprint-3/PA_Sprint3_LLVE.ipynb` (a v6 foi para `versoes/`)

### Adicionado
- **v7** · Célula 15.0: dois públicos com a coluna `value`, o valor total pago pela cliente, sem hash (T22):
  - `LLVE_8_Todas_compradoras_com_valor_Meta` (1.321 clientes): semente recomendada para o público semelhante por valor (T23);
  - `LLVE_9_Recompradores_com_valor_Meta` (269 clientes): para comparação.
- Motivo: no primeiro uso dos públicos no Meta Ads, identificou-se que a lista de clientes aceita o valor de cada cliente, o que permite um público semelhante ponderado pelas clientes de maior gasto. A primeira exportação (T18) tinha só os identificadores.

## [sprint-3] — 2026-11-19 · Aplicação na base real da LLVE (R12–R16)
Notebook final: `notebooks/sprint-3/PA_Sprint3_LLVE.ipynb`

### Adicionado
- **v1** · R12: o pipeline da Sprint 2 é reaplicado à LLVE sem mudar as regras (T1).
  - A padronização é ajustada na própria base (T2).
  - Um teste mostra que o modelo da Olist não se transfere: 58% das clientes caem em um único grupo.
  - Diagnóstico de k de 2 a 8 com silhueta na base inteira e estabilidade por ARI (T3–T5).
- **v2** · R12: diagnóstico de estabilidade em três testes:
  - inércia dos mínimos locais;
  - ARI entre sementes com `n_init=10`;
  - bootstrap com 30 reamostragens de 80%.

  Inclui também o perfil dos candidatos k = 3 a 6.
- **v3** · R12 e R13:
  - Modelo final com **k = 5** (T6) e critério de estabilidade adaptado à base pequena (T7).
  - Nomeação estendida para separar Campeões e Recorrentes (T8).
  - Comparação dos segmentos LLVE × Olist.
  - R13: testes das hipóteses H1 (ticket da 1ª compra) e H4 (região), com janela de 180 dias, Mann-Whitney, qui-quadrado e regressão logística com controles (T9–T13).
- **v5** · R14 e R15:
  - Playbook por segmento.
  - Alocação da verba de remarketing proporcional à receita, com os Inativos limitados a 5% (T14) e peso maior ao Ceará (T15).
  - Exportação de 7 públicos com e-mail e telefone em hash SHA-256, no formato do Meta Ads (T18–T19).
- **v6** · R16:
  - Ajustes da validação com a Gestora de Marketing: e-mail marketing reforçado no segmento Alto Valor · Compra Única e público único Recompradores no Meta Ads.
  - Lista operacional para e-mail e WhatsApp, gerada só na pasta restrita (T21).
  - Síntese da ata de validação.

### Corrigido
- **v4** · R13: a UF da LLVE vem com o nome do estado ("Ceará"), e não com a sigla. A conversão agora aceita os dois formatos e lista os valores não reconhecidos.

### Alterado
- O repositório foi reorganizado em pastas por sprint (`notebooks/sprint-N/`), com as versões intermediárias em `versoes/`. Foram adicionados README, CHANGELOG, `requirements.txt` e `.gitignore`.

## [sprint-2] — 2026-11-14 · RFM e clusterização na base Olist (R06–R11)
Notebook final: `notebooks/sprint-2/PA_Sprint2_Olist.ipynb`

### Adicionado
- **v1** · R06: Recência, Frequência (com versão ordinal 1, 2 e 3+) e Valor por cliente, com data de referência no dia seguinte ao último pedido. R07: escore RFM por quintis e segmentação por regras em cinco segmentos (linha de base).
- **v2** · R08: logaritmo no Valor e StandardScaler. R09: diagnóstico de k de 2 a 10 (cotovelo, silhueta por amostragem e Davies-Bouldin).
- **v3 (final)** · R09: escolha de **k = 4** e treino do modelo final. R10: validação por silhueta, Davies-Bouldin, ARI entre 10 sementes e Kruskal-Wallis com ε², além da comparação com as regras. R11: nomeação dos segmentos pelos centroides e perfil de negócio.

## [sprint-1] — 2026-11-08 · Preparação dos dados (R01–R05)
Notebooks finais: `notebooks/sprint-1/PA_Sprint1_Olist.ipynb` e `notebooks/sprint-1/PA_Sprint1_LLVE.ipynb`

### Adicionado
- **Olist v1** · R01: configuração do ambiente no Colab, parâmetros e inventário dos arquivos da Olist.
- **Olist v2** · R02: carga, validação de chaves e integração das tabelas, agregando itens e pagamentos por pedido e filtrando os pedidos entregues.
- **Olist v3** · R03: limpeza e tratamento (duplicidades, nulos, pedido sem pagamento) e corte de valores extremos pelo percentil 99,9, com remoção do cliente inteiro.
- **Olist v4 (final)** · R04: análise exploratória (distribuições, sazonalidade, geografia e recompra).
- **LLVE v1** · R05: leitura e inspeção da estrutura da base sem exibir dados pessoais, com chave de pseudonimização nos *Secrets* do Colab.
- **LLVE v2** · R05: tratamento da exportação de clientes (pseudonimização, tipos, cadastros sem compra e valores extremos).

### Alterado
- **LLVE v3 (final)** · R05: a fonte mudou para a **exportação de pedidos**. Os pedidos são consolidados, ficam só os válidos (sem pagamento recusado e sem desconto de 100%), o valor pago é calculado e o corte de extremos segue a mesma regra da Olist (decisões L1–L11).
