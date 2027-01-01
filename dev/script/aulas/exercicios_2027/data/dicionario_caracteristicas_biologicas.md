# Dicionário de características biológicas: banco sintético de RNA-seq

Este documento explica o significado biológico de cada variável do banco `banco_bioinformatica_sintetico.csv` (semente 666). Os dados são sintéticos, mas foram gerados para seguir padrões biológicos reais. Os valores a seguir são faixas observadas nesta versão do banco, sem os problemas injetados.

Para cada variável: o que ela representa em biologia, o que é esperado no banco e por que importa para a análise.

## Identificação e localização genômica

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco | Por que importa |
|---|---|---|---|---|
| `id_gene` | Nominal | Identificador interno do gene, análogo a um identificador de base de anotação. | Código único por gene (SYNG + 9 dígitos). | Chave para juntar tabelas, sem significado biológico. |
| `simbolo_gene` | Nominal | Nome oficial do gene, em geral de até 6 caracteres. Genes não codificantes seguem convenções próprias (LINC, MIR, SNORD, RNU). | Símbolos de proteína (ex.: letras e número), LINCs, MIRs e pseudogenes. | Mostra que o nome já indica o tipo do gene. |
| `cromossomo` | Nominal | Cromossomo onde o gene está. MT é o genoma mitocondrial. | 1 a 22, X, Y e MT. O cromossomo 1 é o mais frequente (cerca de 10%). | Genes de um mesmo cromossomo tendem a ter composição e expressão parecidas. |
| `fita` | Nominal | Fita do DNA em que o gene é lido: + (direta) ou - (reversa). | Cerca de metade de cada um. | Define o sentido da transcrição. |
| `tipo_gene` | Nominal | Biótipo do gene: codificante de proteína, RNA longo não codificante, pseudogene, microRNA, RNA pequeno nuclear ou nucleolar, RNA ribossômico ou RNA transportador mitocondrial. | Codificantes cerca de 60%, lncRNA cerca de 21%, pseudogenes cerca de 10%. | É o principal fator que determina tamanho, expressão e função. |

## Função e localização celular

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco | Por que importa |
|---|---|---|---|---|
| `categoria_funcional` | Nominal | Processo biológico principal do gene (metabolismo, sinalização, resposta imune, ciclo celular, reparo de DNA etc.). | "Desconhecida" é a categoria mais frequente (cerca de 30%), como em anotações reais. | Base para análise de enriquecimento funcional. |
| `localizacao_subcelular` | Nominal | Compartimento onde o produto do gene atua: núcleo, citoplasma, membrana plasmática, mitocôndria, retículo endoplasmático, extracelular, Golgi, peroxissomo. | Citoplasma e núcleo somam cerca de 70%. Os genes de membrana são cerca de 10%. | Liga a sequência ao lugar onde a proteína funciona. |
| `tecido_maior_expressao` | Nominal | Tecido em que o gene é mais expresso. | Fígado, cérebro, músculo, pulmão, rim, sangue, coração, pele e intestino. Genes imunes concentram-se no sangue, e os de metabolismo de lipídeos, no fígado. | Reflete a especialização dos tecidos. |

## Anotação e conservação evolutiva

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco | Por que importa |
|---|---|---|---|---|
| `fonte_anotacao` | Nominal | Banco de dados que forneceu a anotação do gene (Ensembl, RefSeq, GENCODE, UniProt). | Ensembl é a fonte mais frequente. | Anotações de fontes diferentes podem divergir. |
| `nivel_evidencia` | Ordinal | Quanto a função ou a existência do gene está confirmada: Baixo, Moderado, Alto, Validado experimentalmente. | Genes codificantes costumam ter evidência Alta. lncRNAs e pseudogenes, Baixa ou Moderada. | Indica o grau de confiança da anotação. |
| `classe_conservacao` | Ordinal | Quanto a sequência do gene se mantém entre espécies: não conservado, conservado em mamíferos, em vertebrados ou ultraconservado. | Conservado em mamíferos: cerca de 35%. Ultraconservado: cerca de 8%. | Genes muito conservados costumam ter função essencial. |
| `significancia_clinica` | Ordinal | Classificação de variantes do gene quanto à associação com doença, de benigna a patogênica. | Muitos genes não têm classificação (cerca de 85% faltantes ou vazios). Entre os classificados, benigna é a mais comum. | Lembra que a relevância clínica é rara e incompleta na prática. |
| `qualidade_mapeamento` | Ordinal | Qualidade do alinhamento das leituras de RNA-seq ao gene: ruim, regular, boa ou excelente. | Regiões com GC muito alto ou muito baixo tendem a ter qualidade pior. | Mapeamento ruim pode gerar contagens erradas. |

## Estrutura do gene e da proteína

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco (mediana e intervalo) | Por que importa |
|---|---|---|---|---|
| `comprimento_pb` | Discreta | Tamanho do gene em pares de bases, do início à última base da região transcrita. | Mediana cerca de 12 kb; mínimo 59 pb; máximo de cerca de 883 kb. | Genes longos têm mais chance de ter mais variantes. |
| `conteudo_gc_pct` | Contínua | Porcentagem de bases G e C no gene. Genes ricos em GC costumam estar em regiões mais ativas do genoma. | Mediana cerca de 41,6%; faixa de 25% a 59%. Mais alto no cromossomo 19 (cerca de 47%) e mais baixo nos cromossomos 4, 13 e 18 (cerca de 39%). | Influencia a eficiência da amplificação e do mapeamento. |
| `n_exons` | Discreta | Número de éxons, as regiões do gene que permanecem no RNA maduro. | Mediana 4; máximo 42. Genes codificantes têm mais éxons que miRNAs e RNAs pequenos. | Mais éxons permitem mais combinações de isoformas. |
| `n_isoformas` | Discreta | Número de transcritos diferentes produzidos pelo mesmo gene, por splicing alternativo. | Mediana 1; máximo 30. | Explica por que um gene pode ter várias proteínas ou funções. |
| `n_variantes` | Discreta | Número de variantes genéticas conhecidas no gene (polimorfismos e mutações). | Mediana 13; máximo 1.020. Cresce com o comprimento do gene. | Genes com muitas variantes podem ser mais tolerantes a mutações. |
| `n_interacoes_proteicas` | Discreta | Número de proteínas com as quais a proteína interage, segundo bases de interação. | Mediana 1; máximo 521. Muitos genes têm zero. | Proteínas muito conectadas tendem a ser centrais na rede celular. |
| `comprimento_proteina_aa` | Discreta | Número de aminoácidos da proteína (só genes codificantes). | Mediana 295; faixa 30 a 2.400. | Liga o gene ao produto final, a proteína. |
| `n_cisteina` | Discreta | Número de resíduos de cisteína. Pontes dissulfeto entre cisteínas estabilizam proteínas, sobretudo as secretadas. | Aumenta com o comprimento da proteína (correlação de cerca de 0,8). | Padrão biológico real: proteínas longas têm mais cisteínas. |
| `n_serina` | Discreta | Número de resíduos de serina, frequentemente fosforilados em sinalização. | Proporcional ao comprimento da proteína. | Sítios de fosforilação regulam atividade. |
| `n_valina` | Discreta | Número de valinas, aminoácido hidrofóbico. | Mais frequente em proteínas de membrana. | Dá pista sobre a localização da proteína. |
| `n_glicina` | Discreta | Número de glicinas, comuns em proteínas estruturais, como as do citoesqueleto. | Mais alto em genes estruturais. | Flexibilidade da cadeia polipeptídica. |
| `massa_molecular_kda` | Contínua | Massa da proteína em quilodáltons. Aminoácidos têm massa média de cerca de 110 Da. | Mediana cerca de 32,5 kDa; faixa de 3,3 a 268 kDa. Proporcional ao número de aminoácidos. | Usada em eletroforese e em cromatografia. |
| `ponto_isoeletrico` | Contínua | pH em que a proteína tem carga líquida zero. Abaixo dele a proteína é positiva; acima, negativa. | Mediana 6,46; faixa 3,5 a 11,9. Bimodal: proteínas ácidas (cerca de 5,4) e básicas (cerca de 8,4). | Define o comportamento em gel e em troca iônica. |
| `hidrofobicidade_gravy` | Contínua | Índice GRAVY: média da hidropatia dos aminoácidos. Valores positivos indicam proteína hidrofóbica, típica de membrana. | Mediana -0,24. Membrana plasmática tem média positiva (cerca de +0,2). Extracelular e núcleo, negativos. | Previsão de segmentos transmembrana. |

## Expressão gênica

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco | Por que importa |
|---|---|---|---|---|
| `contagem_controle` | Discreta | Número de leituras de RNA-seq que mapeiam o gene no grupo controle. Estima a quantidade de transcritos. | Mediana 41; máximo cerca de 375 mil. Muitos genes com poucas leituras. | Base das análises de expressão diferencial. |
| `contagem_tratado` | Discreta | O mesmo, no grupo tratado. | Semelhante ao controle, com leve aumento por profundidade maior. | Comparação direta com o controle. |
| `expressao_controle_tpm` | Contínua | Transcritos por milhão no controle, normalizada pelo comprimento do gene. Permite comparar genes de tamanhos diferentes. | Mediana 3,6; máximo cerca de 11.600. RNA mitocondrial (mediana cerca de 25) e ribossomal (cerca de 21) são os mais expressos. lncRNAs e pseudogenes ficam perto de 1. | Mede o nível de expressão de cada gene. |
| `expressao_tratado_tpm` | Contínua | O mesmo, no grupo tratado. | Mesma escala do controle. | Permite ver a mudança de expressão. |
| `log2_fold_change` | Contínua | Mudança de expressão em log na base 2: zero é sem mudança, +1 é o dobro e -1 é a metade. | Mediana próxima de zero; faixa -6,7 a +6,7. | É o principal indicador de efeito biológico. |
| `valor_p` | Contínua | Probabilidade de observar uma mudança tão grande se não houvesse efeito real. | Muitos valores altos; genes com poucas leituras ficam faltantes. | Mede a evidência estatística. |
| `valor_p_ajustado` | Contínua | Valor-p corrigido para muitos testes simultâneos (Benjamini-Hochberg). Controla a taxa de falsas descobertas. | Cerca de 273 genes abaixo de 0,05 (160 aumentados e 113 reduzidos). | É o critério usual para dizer que um gene é diferencialmente expresso. |

## Sequência

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco | Por que importa |
|---|---|---|---|---|
| `sequencia_cds_inicio` | Nominal | Primeiros 30 nucleotídeos da região codificante, começando pelo códon de início ATG. Genes não codificantes ficam vazios. | Sequências de 30 bases, com GC próximo ao do gene. | Permite exercícios de leitura de sequência e de contagem de bases. |

## Anotação e datas

| Coluna | Tipo | Significado biológico | Faixa e padrão no banco | Por que importa |
|---|---|---|---|---|
| `data_anotacao` | Data | Data em que o gene foi anotado ou revisado. | De 2012 a 2025, com mais anotações recentes. | Anotações mudam ao longo do tempo. |

## Como usar este dicionário nos exercícios

- Os exercícios podem perguntar, por exemplo, se genes ricos em GC estão mais expressos, ou se a proteína de membrana é mais hidrofóbica que a do núcleo.
- As relações biológicas do banco estão no gerador (notebook). Elas não devem ser apresentadas aos alunos como verdades prontas, e sim como padrões a descobrir.
- O gabarito de problemas (`gabarito_problemas_banco.md`) mostra quais valores foram alterados de propósito, para o professor conferir as respostas.