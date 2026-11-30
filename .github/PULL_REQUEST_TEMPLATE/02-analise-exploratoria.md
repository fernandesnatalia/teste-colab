## Objetivo

Realizar a análise exploratória dos dados (EDA), identificar o padrão de fraude e criar novas features relevantes para o treinamento dos modelos de Machine Learning.

## Alterações realizadas

- Cálculo da taxa geral de fraude.
- Análise das taxas de fraude por agrupamentos.
- Identificação de características associadas às transações fraudulentas.
- Implementação de Feature Engineering.
- Criação da feature referente à proporção do saldo comprometido pela transação.
- Validação da relevância da feature por meio de agrupamentos.
- Identificação e documentação do padrão principal de fraude.

## Checklist de validação

### Análise exploratória

- [ ] Taxa geral de fraude calculada com `df["suspeita"].mean()`.
- [ ] Diferentes colunas investigadas utilizando `groupby()`.
- [ ] Taxas de fraude calculadas por agrupamento.
- [ ] Taxas dos agrupamentos comparadas com a taxa geral de fraude.
- [ ] Grupos com taxas de fraude significativamente superiores à média identificados.

### Engenharia de atributos

- [ ] Feature `prop_saldo` criada.
- [ ] Feature calculada pela proporção `valor / saldo_antes`.
- [ ] Nova feature analisada utilizando `groupby()`.
- [ ] Capacidade da feature de diferenciar fraudes de transações normais demonstrada.

### Identificação do padrão de fraude

- [ ] Características associadas às transações fraudulentas identificadas.
- [ ] Padrão principal de fraude fundamentado nos resultados da análise.
- [ ] Padrão principal de fraude descrito em uma frase clara.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos da etapa atendidos.
- [ ] Nome e caminho do notebook preservados.