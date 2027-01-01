# Dicionário de dados: banco sintético de bioinformática

Cada linha é um gene analisado em um experimento sintético de RNA-seq (grupo controle contra grupo tratado). Os dados são artificiais, mas seguem padrões biológicos reais. Como em bancos reais, há problemas de qualidade a descobrir.

Arquivo: `banco_bioinformatica_sintetico.csv` (10.000 linhas e 36 colunas).

| Coluna | Tipo de variável | Descrição | Exemplo |
|---|---|---|---|
| `id_gene` | Nominal | Identificador único do gene (sintético) | SYNG000020427 |
| `simbolo_gene` | Nominal | Símbolo do gene | RXX6 |
| `cromossomo` | Nominal | Cromossomo onde o gene está (1 a 22, X, Y, MT) | 11 |
| `fita` | Nominal | Fita do DNA em que o gene é transcrito (+ ou -) | - |
| `tipo_gene` | Nominal | Biotipo do gene (protein_coding, lncRNA, pseudogenes, miRNA, snRNA, snoRNA, rRNA, Mt_tRNA) | protein_coding |
| `categoria_funcional` | Nominal | Categoria funcional principal do gene | Desconhecida |
| `localizacao_subcelular` | Nominal | Compartimento celular onde o produto atua | Retículo endoplasmático |
| `tecido_maior_expressao` | Nominal | Tecido com maior expressão do gene | Pulmão |
| `fonte_anotacao` | Nominal | Banco de origem da anotação (Ensembl, RefSeq, GENCODE, UniProt) | RefSeq |
| `sequencia_cds_inicio` | Nominal | Primeiros 30 nucleotídeos da região codificante (somente genes codificantes) | ATGTTTCTCTTCTGTATAAAAAAAAATTTT |
| `nivel_evidencia` | Ordinal | Evidência da anotação: Baixo < Moderado < Alto < Validado experimentalmente | Validado experimentalmente |
| `classe_conservacao` | Ordinal | Conservação evolutiva: Não conservado < Conservado em mamíferos < Conservado em vertebrados < Ultraconservado | Conservado em vertebrados |
| `significancia_clinica` | Ordinal | Classificação de variantes do gene: Benigna < Provavelmente benigna < Incerta < Provavelmente patogênica < Patogênica (muitos genes não têm classificação) | Benigna |
| `qualidade_mapeamento` | Ordinal | Qualidade do mapeamento das leituras: Ruim < Regular < Boa < Excelente | Boa |
| `comprimento_pb` | Discreta | Comprimento do gene em pares de bases | 28690 |
| `n_exons` | Discreta | Número de éxons | 5 |
| `n_isoformas` | Discreta | Número de isoformas de transcrito | 2 |
| `n_variantes` | Discreta | Número de variantes genéticas conhecidas no gene | 24 |
| `n_interacoes_proteicas` | Discreta | Número de interações proteína-proteína conhecidas | 4 |
| `comprimento_proteina_aa` | Discreta | Comprimento da proteína em aminoácidos (genes codificantes) | 175 |
| `n_cisteina` | Discreta | Quantidade de cisteínas na proteína | 4 |
| `n_serina` | Discreta | Quantidade de serinas na proteína | 19 |
| `n_valina` | Discreta | Quantidade de valinas na proteína | 19 |
| `n_glicina` | Discreta | Quantidade de glicinas na proteína | 11 |
| `contagem_controle` | Discreta | Leituras de RNA-seq mapeadas ao gene no grupo controle | 7 |
| `contagem_tratado` | Discreta | Leituras de RNA-seq mapeadas ao gene no grupo tratado | 10 |
| `conteudo_gc_pct` | Contínua | Porcentagem de G+C do gene | 35.32 |
| `massa_molecular_kda` | Contínua | Massa molecular da proteína em kDa | 19.03 |
| `ponto_isoeletrico` | Contínua | Ponto isoelétrico (pI) da proteína | 5.77 |
| `hidrofobicidade_gravy` | Contínua | Índice GRAVY de hidrofobicidade (positivo = hidrofóbica) | 0.036 |
| `expressao_controle_tpm` | Contínua | Expressão no grupo controle, em TPM | 0.498 |
| `expressao_tratado_tpm` | Contínua | Expressão no grupo tratado, em TPM | 0.672 |
| `log2_fold_change` | Contínua | log2 da razão tratado/controle | 0.401 |
| `valor_p` | Contínua | Valor-p do teste de expressão diferencial | 0.6274341254178262 |
| `valor_p_ajustado` | Contínua | Valor-p ajustado por múltiplos testes (Benjamini-Hochberg) | 0.941528353895777 |
| `data_anotacao` | Data | Data em que a anotação foi registrada | 2023-10-23 |

## Contagem por tipo

- Nominal: 10 colunas
- Ordinal: 4 colunas
- Discreta: 12 colunas
- Contínua: 9 colunas
- Data: 1 colunas