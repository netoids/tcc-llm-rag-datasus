# LLM e RAG em saúde materna: dados abertos do DATASUS em Pernambuco

Código, dados e resultados do Trabalho de Conclusão de Curso de **Linaldo Neto** no Bacharelado em Sistemas de Informação da Universidade Federal Rural de Pernambuco (UFRPE), sob orientação do Prof. Gustavo Rau de Almeida Callou e coorientação do Prof. Rodrigo Gayger Amaro.

O trabalho avalia como o acesso a dados abertos do DATASUS altera acertos e alucinações de um LLM ao responder perguntas de gestores sobre saúde materna em Pernambuco. O mesmo modelo responde às mesmas perguntas em três condições e sob duas instruções de sistema, e cada resposta é comparada a um gabarito calculado diretamente sobre os dados.

## Resumo do experimento

| | |
|---|---|
| Dados | SINASC (nascidos vivos) e SIH/SUS (internações com CID-10 O10 a O16), Pernambuco, 2015 a 2024, por município de residência |
| Base de conhecimento | 186 fichas de texto, uma por município e uma para o total do estado |
| Perguntas | 102 perguntas geradas por molde com semente fixa: 84 com resposta nos dados (7 tipos) e 18 sem resposta (3 situações) |
| Condições | `sem_dados` (só a pergunta), `contexto` (todas as fichas no prompt) e `rag` (as 5 fichas recuperadas por TF-IDF de n-gramas de caracteres) |
| Instruções | Explícita, que autoriza a resposta "indisponível", e neutra, sem a regra de abstenção |
| Modelo | `claude-haiku-5-5`, 3 repetições por pergunta e condição, rótulo majoritário |
| Rótulos | correta, abstenção, alucinação (valor incorreto afirmado) e inválida |
| Chamadas | 918 por instrução, 1.836 no total |

**Principais resultados.** Com a instrução explícita, o modelo acertou as 84 perguntas respondíveis com os dados no contexto ou por RAG, absteve-se em todas sem dados e não alucinou em nenhuma condição. O RAG teve a mesma acurácia do contexto completo com cerca de 26,5 vezes menos tokens de entrada. Com a instrução neutra, o modelo continuou a se abster sem dados e não afirmou nenhum número como resposta final; com dados, o contexto manteve o acerto total e o RAG errou a leitura de duas perguntas (82 de 84, diferença não significativa pelo teste exato de McNemar, p = 0,5).

**Auditoria manual.** Uma amostra estratificada de 61 respostas da rodada explícita (duas por tipo de pergunta em cada condição, mais a única resposta correta sem dados) foi rotulada manualmente antes da consulta aos rótulos automáticos. A concordância foi de 61 em 61 (κ de Cohen = 1,00). Nas perguntas sem resposta, a planilha manual usa o rótulo "correta" onde o rotulador automático usa "abstencao_correta". A leitura das respostas completas mostrou um caso que o critério do valor final não capta: nas três repetições do RAG para Bom Jardim em 2023, o total está certo, mas a justificativa cita a decomposição por faixa etária de 2015. O detalhamento está em `saidas/auditoria_manual_61.csv`.

## Estrutura do repositório

```
TCC_RAG_DATASUS_v2.ipynb              notebook com todo o experimento, com as saídas da execução
requirements.txt                      dependências para rodar fora do Colab
tcc_datasus/experimento_v2/
├── municipios.csv                    185 municípios de PE com código IBGE de 6 dígitos (ver nota abaixo)
├── indicadores.csv / .parquet        tabela de indicadores por município, ano e faixa etária
├── perguntas.csv                     as 102 perguntas, com tipo, gabarito e fichas necessárias
├── download_corrigido.json           origem de cada arquivo do DATASUS usado
├── resultados_claude-haiku-5-5.jsonl          respostas da rodada com instrução explícita
├── resultados_claude-haiku-5-5_neutra.jsonl   respostas da rodada com instrução neutra
└── saidas/
    ├── relatorio_dados.csv           registros lidos e descartados por base
    ├── recuperacao_recall.csv        revocação da recuperação
    ├── respostas_avaliadas_*.csv     cada resposta da rodada explícita com o rótulo atribuído
    ├── erros_para_inspecao_*.csv     respostas não corretas, para conferência manual
    ├── neutra_para_conferir.csv      respostas da rodada neutra para conferência manual
    ├── auditoria_manual_61.csv       auditoria manual de 61 respostas: rótulo manual, rótulo automático e observações
    ├── t1 a t6_*.csv                 tabelas da rodada explícita
    ├── t7_*.csv, t8_*.csv            comparação entre as instruções
    └── fig1_*.png, fig2_*.png        figuras
```

Os microdados brutos do DATASUS (cerca de 130 arquivos) não estão no repositório por causa do tamanho. O notebook os baixa com o PySUS na seção 2 (o download do experimento usou o PySUS 2.11.7), e `download_corrigido.json` registra a origem de cada um.

A lista de municípios em `municipios.csv` foi obtida do repositório público [kelvins/municipios-brasileiros](https://github.com/kelvins/municipios-brasileiros), filtrada para Pernambuco, porque a API de localidades do IBGE não respondia no Google Colab. Os códigos são os do IBGE, reduzidos aos 6 dígitos usados pelo DATASUS. O notebook só consulta a API do IBGE se o arquivo não existir.

## Como reproduzir

O notebook foi feito para o Google Colab, mas também roda localmente. As seções 1 a 6 (dados, fichas, perguntas e recuperação) não chamam o LLM e não têm custo. As chamadas ao modelo começam na seção 7.

**No Google Colab**

1. Copie a pasta `tcc_datasus` para a raiz do seu Google Drive (`MyDrive/tcc_datasus`).
2. Abra o notebook no Colab e rode a seção 1, que monta o Drive.
3. Para chamar o modelo, crie em *Secrets* (ícone de chave) o segredo `ANTHROPIC_API_KEY` com uma chave do Claude Console.

**Localmente**

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=...   # só é necessário a partir da seção 7
jupyter notebook TCC_RAG_DATASUS_v2.ipynb
```

Rode o notebook a partir da raiz do repositório. Fora do Colab, ele usa a pasta local `tcc_datasus`.

**Do zero (com os microdados)**

A seção 2 confere os microdados em `tcc_datasus/raw` e baixa com o PySUS o que faltar. A seção 3 recalcula a tabela de indicadores a partir deles e só roda com todos os arquivos presentes. Depois, siga as seções em ordem.

**Só a análise (sem baixar os microdados)**

Depois da seção 1, rode numa célula nova o código abaixo, que carrega a tabela de indicadores já calculada, e pule para a seção 4:

```python
ind = pd.read_parquet(EXP / "indicadores.parquet")
municipios = pd.read_csv(EXP / "municipios.csv", dtype=str)
ESTADO_COD, ESTADO_NOME = "26", "Pernambuco (total do estado)"
```

Siga então as seções 4 a 13 em ordem. A execução (seção 9) pula as chamadas que já estão no arquivo de resultados, então, com os `.jsonl` deste repositório, nenhuma chamada é refeita e as seções 10 a 13 regeneram em `saidas/` as mesmas tabelas e figuras. A seção 7 faz uma chamada de teste ao modelo; sem uma chave de API, apague as duas últimas linhas dessa célula (as que começam com `teste` e `print("Teste de conexão`).

**Nova execução do modelo**

Renomeie ou remova os arquivos `resultados_*.jsonl`. O modelo não aceita temperatura fixa, então as respostas de uma nova execução podem variar.

## Dados e ética

O trabalho usa apenas dados públicos e agregados do DATASUS, sem identificação pessoal. Pesquisas com bancos de dados agregados sem possibilidade de identificação individual não são registradas nem avaliadas pelo sistema CEP/Conep (Resolução CNS nº 510/2016, art. 1º, parágrafo único).

Os valores da tabela de indicadores servem para avaliar se a resposta do modelo é fiel aos dados fornecidos. A razão entre internações e nascidos vivos usada nas perguntas não é um indicador epidemiológico: o numerador conta AIH pagas pelo SUS, e o denominador inclui todos os nascidos vivos.

## Como citar

Neto, L. (2026). *LLM e RAG em saúde materna: avaliação de acurácia e alucinações em respostas sobre dados abertos do DATASUS em Pernambuco*. Trabalho de Conclusão de Curso (Bacharelado em Sistemas de Informação), Universidade Federal Rural de Pernambuco, Recife.

## Licença

O código está sob a licença MIT (arquivo `LICENSE`). Os dados de origem são do Ministério da Saúde (DATASUS) e seguem as condições de uso da fonte.
