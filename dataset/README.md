# Prevenção e Vistoria

Este conjunto de dados traz a quantidade de registros de ocorrências de prevenção e vistoria atendidas pelo CBMMG desde janeiro de 2018, atualizada mensalmente. Os registros estão agregados por ano, mês, natureza, município e Unidade do CBMMG e abrangem as naturezas **P03001** (Perigo de derrapagem) e **P03002** (Perigo de eletrocussão) da [Diretriz Integrada de Ações e Operações (DIAO)](https://diao.sids.mg.gov.br/ii-tipicas-bm).

## Fonte

Os dados foram extraídos da Base Integrada de Segurança Pública (BISP), módulo Registro de Eventos de Defesa Social (REDS), um sistema integrado de registro de ocorrências de Minas Gerais.

## Escopo

Este conjunto reúne as ocorrências classificadas como de **pronta resposta**[^1], ocorrências de urgência e emergência típicas de bombeiro, em que a população ou outro órgão aciona o CBMMG e uma guarnição é enviada para o atendimento. O critério de pronta resposta, definido em 2022, foi aplicado a todo o período da base, inclusive aos anos de 2018 a 2021.

## Formato do arquivo

- **Formato:** CSV
- **Codificação:** UTF-8 (com BOM)
- **Separador:** ponto e vírgula (`;`)
- **Cabeçalho:** uma linha

Os dados são agregados: cada linha corresponde a uma combinação de ano, mês, natureza, município e unidade, e a coluna `quantidade_ocorrencias` traz o total dessa combinação. Combinações sem nenhuma ocorrência não aparecem no arquivo. Se um município não tem linha em determinado mês, nenhuma ocorrência foi registrada ali naquele mês.

## Dicionário de dados

| Coluna | Descrição |
|--------|-----------|
| `ano` | Ano do fato |
| `mes` | Mês do fato, de 1 a 12, sem zero à esquerda |
| `natureza_codigo` | Código da natureza da ocorrência conforme a DIAO (ex.: P03001) |
| `natureza_descricao` | Descrição da natureza, em maiúsculas e sem acentos, conforme vigente na data do registro |
| `cdmunicipioibge6` | Código IBGE do município com 6 dígitos (sem o dígito verificador) |
| `dsmunicipiouf` | Nome do município seguido da sigla da UF (ex.: Abaeté-MG) |
| `rmbh` | Indica se o município pertence à Região Metropolitana de Belo Horizonte: S (sim) ou N (não) |
| `nome_unidade` | Unidade do CBMMG responsável pelo registro, com a nomenclatura da estrutura organizacional da época |
| `quantidade_ocorrencias` | Quantidade de registros REDS na combinação da linha |

## Atualização e cobertura temporal

Os dados começam em janeiro de 2018 e são atualizados mensalmente, com defasagem de um a três meses em relação ao mês corrente.

O REDS permite registrar hoje um fato ocorrido em data anterior, e alguns registros só são fechados dias depois do atendimento. Por isso, o último mês disponível pode estar incompleto, e os números dos meses mais recentes podem mudar entre uma atualização e outra. Esses meses ficam completos nas atualizações seguintes.

---

[^1]: **Ocorrências de pronta resposta:** conforme a Resolução CBMMG nº 1.086, de 8 de novembro de 2022, são as naturezas de ocorrências típicas de bombeiro previstas na DIAO, excluídas as terminadas em `.999`. Elas abrangem incêndio e explosão (O01, O02, O03 e O04), P03001 e P03002, busca e salvamento (S01 a S07) e atendimento pré-hospitalar (V01 a V04). Este conjunto de dados contempla as naturezas P03001 e P03002.
