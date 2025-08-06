# build-datasets

Este comando executa as tarefas para construção de datasets locais, que serão utilizados no comando `run-from-fasta` em diferentes etapas, sendo que serão necessários inicialmente 3 tipos de datasets:

- nextclade: Datasets disponíveis no repositório [nextclade data](https://github.com/nextstrain/nextclade_data), mantidos pela própria equipe do nextclade ou pela comunidade.
- custom: Datasets no padrão nextclade data, mas que ainda não fazem parte do nextclade data (por estar em processo de revisão ou ser um dataset customizado por um usuário)
- blast: Banco de dados do blast, construído com sequências de referência de cada um dos datasets citados acima (nextclade e custom). Talvez esse tipo de dataset não seja mantido no fim do projeto, a depender dos resultados que obtivermos com a ferramenta `nextclade sort`, [detalhes aqui](https://app.asana.com/1/1204612149853114/project/1209099182728391/task/1210873620299808?focus=true).

## Tasks

### 🔵  get-nextclade-datasets

Baixa localmente os datasets descritos no [arquivo de configuração](https://github.com/InstitutoTodosPelaSaude/viralQA/blob/main/viralqa/config/nextclade_datasets.yml) utilizando o comando `nextclade dataset get` ([detalhes aqui](https://github.com/InstitutoTodosPelaSaude/viralQA/blob/main/viralqa/scripts/get_public_datasets.smk)). Faz parte do planejamento a possibilidade de incluir nesta task o ajuste do arquivo `pathogens.json` de modo a modificar critérios de qualidade nos arquivos padrões, estes pontos estão sendo estudados para cada tipo de dataset, e podem ser [conferidos aqui](https://github.com/InstitutoTodosPelaSaude/viralQA/wiki/Testes).

#### Inputs

As informações de inputs para esta task estão armazenadas no arquivo de configuração [arquivo de configuração](https://github.com/InstitutoTodosPelaSaude/viralQA/blob/main/viralqa/config/nextclade_datasets.yml).

#### Outputs

Essa task gera como output os arquivos que compoem o dataset do nextclade ([detalhes aqui](https://docs.nextstrain.org/projects/nextclade/en/stable/user/datasets.html)), sendo eles:

```
.
├── CHANGELOG.md
├── genome_annotation.gff3
├── pathogen.json
├── README.md
├── reference.fasta
├── sequences.fasta
└── tree.json
```

Ressaltando que o arquivo `pathogen.json` armazena os parametros utilizados para alinhamento e controle de qualidade, dessa forma é esperado que caso façamos algum ajuste de configuração será feito em cima deste tipo de arquivo.

Estes outputs em conjunto servem de input para a task `nextclade`.

---

### 🟢 get-custom-datasets

Engloba a lógica para criar datasets locais, eventualmente estes datasets locais serão submetidos ao `nextclade data` e ficarão disponíveis para comunidade. O planejamento é desenvolver esta task de forma agnóstica a vírus, podendo cada usuário do `viralQA` utilizar o comando para gerar seus próprios datasets customizados.

#### Inputs

Esta task ainda está em planejamento, uma proposta é seguirmos o fluxo criado pelo time do [V-GEN-Lab](https://github.com/V-GEN-Lab/dengue-lineages-workflow). Um ponto importante aqui é que precisaremos definir um sistema de clados para criar um arquivo que associa um conjunto de mutações a determinado clado, como [este aqui](https://github.com/V-GEN-Lab/dengue-lineages-workflow/blob/main/resources/denv1/clades.tsv).

[Esta documentação](https://docs.nextstrain.org/projects/ncov/en/stable/reference/workflow-config-file.html) detalha diferentes arquivos que são utilizados para gerar um dataset customizado. 

#### Outputs

A lógica é gerar os mesmos outputs presentes nos datasets do nextclade:

```
.
├── CHANGELOG.md
├── genome_annotation.gff3
├── pathogen.json
├── README.md
├── reference.fasta
├── sequences.fasta
└── tree.json
```

Estes outputs em conjunto servem de input para a task `nextclade`.

---

### 🟠 get-blast-database

Engloba a lógica para criar o banco local do BLAST usando como referência os genomas de referência de cada dataset. Como citado anteriormente, existe a possibilidade desta task não estar na versão final da ferramenta, caso adotarmos o uso do `nextclade sort `.

#### Inputs

Path dos datasets locais

#### Outputs

Arquivo fasta contendo todos os genomas de referência dos dasets e arquivos de index do banco de dados do blast. 

Este output serve como input para a task `local-blast`

---

# run-from-fasta

Este comando executa as tarefas para identificar o virus a cada qual sequência pertence; qual dataset deve ser utilizado para processar cada sequência; roda o nextclade para obter informações de clado e métricas de qualidade; realiza o pós processamento em cima dos dados do nextclade e gera o report com os resultados agregados que deverão ser consumidos pelo Locus.

## Tasks 

### 🔵 local-blast

Realiza um blast local para entender quais virus representam as sequências fornecidas pelo usuário. É conflitante com a task `nextclade-sort` o usuário optará por parametrização qual rodar.

#### Inputs

- sequences: arquivo multifasta com as sequências a serem analisadas
- database: arquivo do banco de dados do blast

#### Outputs

Output tabular do BLAST.

Este output serve como input para a task `split-by-virus`

---

### 🔵 nextclade-sort

Roda o nextclade sort para checar qual dataset deve ser utilizado para cada sequência de input. É conflitante com a task `local-blast` o usuário optará por parametrização qual rodar.

#### Inputs

- sequences: arquivo multifasta com as sequências a serem analisadas.

#### Outputs

O output deste comando é uma árvore de diretórios com a seguinte estrutura:

```
.
├── nextstrain
│   ├── sars-cov-2
│   │   ├── BA.2.86
│   │   │   └── sequences.fa
│   │   └── wuhan-hu-1
│   │       ├── orfs
│   │           └── sequences.fa
└── results.tsv
```

O arquivo `results.tsv` possui a seguinte estrutura:

```
| index | seqName          | dataset                               | score              | numHits |
| ----- | ---------------- | ------------------------------------- | ------------------ | ------- |
| 0     | EPI_ISL_10275102 | nextstrain/sars-cov-2/BA.2.86         | 0.8378274854609634 | 1520    |
| 1     | EPI_ISL_1061026  | nextstrain/sars-cov-2/wuhan-hu-1/orfs | 0.8712771187491403 | 1606    |
| 2     | EPI_ISL_11107663 | nextstrain/sars-cov-2/BA.2.86         | 0.6482091580795346 | 1150    |
| 3     | EPI_ISL_11314237 | nextstrain/sars-cov-2/BA.2.86         | 0.7318822877162344 | 1339    |
| 4     | EPI_ISL_11444714 | nextstrain/sars-cov-2/BA.2.86         | 0.9858472066008711 | 1804    |
| 5     | EPI_ISL_11730668 | nextstrain/sars-cov-2/BA.2.86         | 0.9389115867875093 | 1699    |
| 6     | EPI_ISL_11821161 | nextstrain/sars-cov-2/BA.2.86         | 0.987256352385024  | 1805    |
| 7     | EPI_ISL_11862313 | nextstrain/sars-cov-2/wuhan-hu-1/orfs | 0.8279302665039147 | 1532    |
| 8     | EPI_ISL_11866150 | nextstrain/sars-cov-2/BA.2.86         | 0.9314094106616659 | 1699    |
```

Onde cada sequência é relacionada com um dataset. Já os arquivos `sequences.fasta` possuem as sequências que devem ser analisadas com cada dataset.

Este output serve como input para a task `format-nextclade-sort`

---

### 🟢 split-by-virus

Cria um arquivo fasta para cada vírus que foi identificado na análise de blast. É conflitante com a task `format-nextclade-sort` o usuário optará por parametrização qual rodar.

#### Inputs

- sequences: arquivo multifasta com as sequências a serem analisadas.
- blast_results: resultados da análise de blast.

#### Outputs

- splitted_sequences: 1 arquivo fasta para cada vírus identificado contendo todas as sequências que devem ser analisadas com o mesmo virus.
- results.tsv: Arquivo similar ao gerado pela task `format-nextclade-sort` onde conterá cada sequência, path do dataset local que a sequência deve ser analisada, e path dos arquivos `splitted_sequences` gerados.

Estes outputs servem como input para a task `nextclade`

---

### 🟢 format-nextclade-sort

Formata o arquivo `results.tsv` do `nextclade sort` para conter o path dos datasets locais bem como o path do arquivo `sequences.fa` que cada sequência está armazenada. É conflitante com a task `split-by-virus` o usuário optará por parametrização qual rodar.

#### Inputs

- results_sort: Aquivo .tsv gerado pelo comando `nextclade sort`

#### Outputs

- results_sort_formated: Aquivo .tsv formatado com o path dos datasets locais para cada vírus, bem como com o path do `sequences.fa` onde cada sequencia está armazenada.

Estes outputs servem como input para a task `nextclade`

---

### 🟠 nextclade

Roda o nextclade para cada vírus identificado em analises anteriores.

#### Inputs

- sequences: arquivo multifasta com as sequências de determinado vírus
- datasets_path: path para o dataset de determinado vírus.

#### Outputs

Produz uma série de outputs:

```
.
├── nextclade.aligned.fasta             # sequencias de input alinhada com sequências do dataset
├── nextclade.auspice.json              # arquivo para visualização da filogenia e dispersão no auspice
├── nextclade.cds_translation.*.fasta   # um conjunto de arquivos contendo as sequências de aminoácidos de cada CDS das sequências de input.
├── nextclade.csv                       # resultados do nextclade em formato .csv
├── nextclade.gff                       # arquivo .gff das sequêcias de input
├── nextclade.json                      # resultados nextclade em formato .json
├── nextclade.ndjson                    # resultados nextclade em formato .json delimitado com 1 linha cada entrada
├── nextclade.nwk                       # árvore em formato newick gerada durante a análise
├── nextclade.tbl                       # similar o .gff porém na estrutura Genbank TBL format.
└── nextclade.tsv                       # resultados nextclade em formato .tsv
```

Dentre os outputs, o que está planejado para uso até o momento é o `nextclade.tsv` que servirá como input para a task `post-process-nextclade`. O arquivo `nextclade.gff` poderá ser usado em uma task que recupera apenas os genes / regiões alvo de interesse.

[Neste drive ](https://drive.google.com/drive/folders/18InUtIC9Wk1ELTDPFm53mL9YitfS2vCG?usp=drive_link) estão armazenados arquivos `nextclade.tsv` de vírus que foram testados durante o desenvolvimento e [nesta tabela](https://docs.google.com/spreadsheets/d/1SFRaqi_e0A5KEkeP3CMaWUcZxGla1qn9/edit?usp=sharing&ouid=100463957093384670596&rtpof=true&sd=true) uma descrição detalhada de cada campo.

---

### 🟡 post-process-nextclade

Realiza um pós processamento dos resultados de cada vírus, de acordo com critérios estabelecidos no [arquivo de configuração](https://github.com/InstitutoTodosPelaSaude/viralQA/blob/main/viralqa/config/nextclade_datasets.yml) de modo a criar novas colunas de qualidade (por cobertura geral e gene alvo por exemplo).

#### Inputs

- nextclade_tsv: .tsv gerado pelo nextclade.

#### Outputs

- nextclade_processed_tsv: .tsv populado com novas colunas de informação.

Este output servirá como input para a task `format-report`.

---

### 🔴 format-report

Agrega todos os resultados processados do nextclade (pensando que caso tenha mais de 1 vírus nas sequências de input) e realiza eventuais formatações de algum campo pensando na integração com locus.

#### Inputs

- nextclade_processed_tsvs: arquivos .tsv do nextclade que passaram pela task de pos processamento.

#### Outputs

Report dos resultados, podendo ser em arquivo .tsv, .json ou um modelo de dados (dataclass) ainda em definição.

---

