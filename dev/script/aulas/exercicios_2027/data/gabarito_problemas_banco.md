# Gabarito do professor: problemas injetados no banco

Lista de problemas de qualidade inseridos de propósito. Não distribuir aos alunos. As contagens são aproximadas, porque alguns problemas se sobrepõem na mesma linha.

| Coluna | Problema | Linhas afetadas |
|---|---|---|
| `conteudo_gc_pct` | valores faltantes (NaN) ao acaso | 198 |
| `conteudo_gc_pct` | unidade inconsistente: valor em fração (0 a 1) em vez de porcentagem | 119 |
| `conteudo_gc_pct` | valor acima de 100% (impossível) | 6 |
| `expressao_controle_tpm` | valores faltantes (NaN) ao acaso | 149 |
| `expressao_controle_tpm` | erro de digitação: valor multiplicado por 1000 | 8 |
| `expressao_controle_tpm` | código sentinela -999 usado como 'não medido' | 6 |
| `expressao_tratado_tpm` | valores faltantes (NaN) ao acaso | 149 |
| `expressao_tratado_tpm` | erro de digitação: valor multiplicado por 1000 | 8 |
| `expressao_tratado_tpm` | código sentinela -999 usado como 'não medido' | 5 |
| `contagem_controle` | valores faltantes (NaN) ao acaso | 99 |
| `contagem_controle` | contagem negativa (-1) impossível | 4 |
| `contagem_tratado` | valores faltantes (NaN) ao acaso | 99 |
| `n_variantes` | valores faltantes (NaN) ao acaso | 298 |
| `n_variantes` | outlier por erro: contagem multiplicada por 50 | 5 |
| `tecido_maior_expressao` | valores faltantes (NaN) ao acaso | 397 |
| `tecido_maior_expressao` | 'Figado' sem acento e 'sangue' em minúsculas | 120 |
| `fonte_anotacao` | valores faltantes (NaN) ao acaso | 149 |
| `localizacao_subcelular` | valores faltantes (NaN) ao acaso | 248 |
| `qualidade_mapeamento` | valores faltantes (NaN) ao acaso | 198 |
| `n_exons` | valores faltantes (NaN) ao acaso | 99 |
| `n_exons` | gene codificante com zero éxons (inconsistente) | 5 |
| `classe_conservacao` | valores faltantes (NaN) ao acaso | 497 |
| `nivel_evidencia` | valores faltantes (NaN) ao acaso | 99 |
| `nivel_evidencia` | 'Alto' escrito em minúsculas | 165 |
| `comprimento_pb` | valores faltantes (NaN) ao acaso | 49 |
| `comprimento_pb` | comprimento igual a zero | 5 |
| `comprimento_pb` | comprimento negativo | 4 |
| `log2_fold_change` | valores faltantes (NaN) ao acaso | 49 |
| `comprimento_proteina_aa` | ausência estrutural: NaN em todo gene não codificante (e colunas de proteína) | 3948 |
| `comprimento_proteina_aa` | valor multiplicado por 10 (outlier por erro) | 8 |
| `valor_p` | NaN por filtragem independente (contagem total < 10), mais NaN estrutural | 1780 |
| `valor_p` | valor-p maior que 1 (impossível) | 5 |
| `massa_molecular_kda` | massa igual a zero (impossível) | 5 |
| `massa_molecular_kda` | vírgula como separador decimal (coluna vira texto) | 180 |
| `ponto_isoeletrico` | pI acima de 14 (impossível) | 6 |
| `valor_p_ajustado` | p ajustado menor que o p bruto (inconsistente) | 15 |
| `tipo_gene` | grafias diferentes de protein_coding (caixa, espaço, sublinhado) | 247 |
| `tipo_gene` | grafias diferentes de lncRNA | 82 |
| `cromossomo` | prefixo 'chr' em parte das linhas | 428 |
| `cromossomo` | espaço em branco ao final do valor | 132 |
| `fita` | codificação alternativa: '1' e '-1' em vez de '+' e '-' | 101 |
| `categoria_funcional` | acentos removidos em parte das linhas | 194 |
| `categoria_funcional` | 'Resposta imune' escrito em minúsculas | 7 |
| `data_anotacao` | formato DD/MM/AAAA em parte das linhas | 1367 |
| `data_anotacao` | formato AAAA/MM/DD em parte das linhas | 308 |
| `data_anotacao` | datas no futuro (2030-2038) | 6 |
| `data_anotacao` | data sentinela 1900-01-01 | 5 |
| `data_anotacao` | valores faltantes (NaN) | 298 |
| `sequencia_cds_inicio` | sequência em minúsculas (região 'soft-masked') | 178 |
| `sequencia_cds_inicio` | base ambígua N no meio da sequência | 87 |
| `sequencia_cds_inicio` | T trocado por U (notação de RNA) | 70 |
| `sequencia_cds_inicio` | espaço em branco no início | 52 |
| `sequencia_cds_inicio` | valores faltantes adicionais em genes codificantes | 52 |
| `n_interacoes_proteicas` | texto 'n/d' no lugar de número (coluna vira texto) | 228 |
| `(linhas)` | linhas duplicadas exatas (a segunda ocorrência é a cópia) | 60 |