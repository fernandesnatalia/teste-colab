## Objetivo

Implementar a etapa de limpeza dos dados, preparando o dataset para a análise exploratória e o treinamento dos modelos de Machine Learning.

## Alterações realizadas

- Inspeção dos dados.
- Identificação dos cinco problemas de qualidade dos dados.
- Tratamento de valores ausentes.
- Padronização de dados categóricos.
- Tratamento de duplicidades.
- Tratamento de valores inválidos.
- Implementação da função `limpar(df)`.
- Documentação das inconsistências identificadas, dos tratamentos aplicados e das respectivas justificativas.
- Comparação das dimensões do dataset antes e depois da limpeza.

## Checklist de validação

### Inspeção dos dados

- [ ] Estrutura do dataset analisada com `info()`.
- [ ] Estatísticas descritivas analisadas com `describe()`.
- [ ] Valores ausentes identificados com `isna().sum()`.
- [ ] Duplicidades identificadas com `duplicated().sum()`.
- [ ] Valores categóricos analisados com `value_counts()`.
- [ ] Cinco problemas de qualidade dos dados identificados.

### Tratamento dos dados

- [ ] Valores ausentes indevidos tratados.
- [ ] Dados categóricos padronizados.
- [ ] Duplicidades tratadas.
- [ ] Valores impossíveis identificados e tratados.
- [ ] Campos ausentes legítimos diferenciados de inconsistências.
- [ ] Transações válidas sem conta de destino preservadas.
- [ ] Valores ausentes legítimos de `idade_conta_destino_dias` preenchidos com `-1`.

### Documentação

- [ ] Cada problema possui uma célula de texto anterior ao código de tratamento.
- [ ] Coluna afetada identificada.
- [ ] Problema encontrado descrito.
- [ ] Quantidade de linhas afetadas informada.
- [ ] Decisão de tratamento documentada.
- [ ] Justificativa do tratamento apresentada.

### Consolidação

- [ ] Tratamentos consolidados na função `limpar(df)`.
- [ ] Dimensões do dataset apresentadas antes da limpeza.
- [ ] Dimensões do dataset apresentadas depois da limpeza.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos da etapa atendidos.
- [ ] Nome e caminho do notebook preservados.