## Objetivo

Investigar modelos adicionais de Machine Learning e avaliar se apresentam desempenho superior ao modelo selecionado para a detecção de fraudes do Banco Elas.

## Alterações realizadas

- Implementação da Regressão Logística.
- Padronização das features com StandardScaler.
- Implementação de um pipeline de Machine Learning.
- Implementação do Random Forest com balanceamento de classes.
- Avaliação dos modelos adicionais por validação cruzada estratificada.
- Comparação das métricas de precisão e recall.
- Análise do desempenho dos modelos adicionais em relação ao modelo escolhido.

## Checklist de validação

### Regressão Logística

- [ ] `LogisticRegression` implementado.
- [ ] `StandardScaler` utilizado.
- [ ] Pipeline criado com `make_pipeline(StandardScaler(), LogisticRegression())`.
- [ ] Modelo avaliado por validação cruzada estratificada.
- [ ] Precisão média calculada.
- [ ] Recall médio calculado.

### Random Forest com balanceamento de classes

- [ ] `RandomForestClassifier` implementado.
- [ ] Parâmetro `class_weight="balanced"` utilizado.
- [ ] Parâmetro `random_state=42` utilizado.
- [ ] Modelo avaliado por validação cruzada estratificada.
- [ ] Precisão média calculada.
- [ ] Recall médio calculado.

### Validação cruzada

- [ ] Mesma configuração de validação cruzada da etapa 4 utilizada.
- [ ] `StratifiedKFold` utilizado.
- [ ] Parâmetro `n_splits=5` utilizado.
- [ ] Parâmetro `shuffle=True` utilizado.
- [ ] Parâmetro `random_state=42` utilizado.
- [ ] Validação cruzada realizada com `cross_validate()`.
- [ ] Parâmetro `scoring=["precision", "recall"]` utilizado.

### Comparação dos modelos

- [ ] Resultados da Regressão Logística apresentados.
- [ ] Resultados do Random Forest com balanceamento apresentados.
- [ ] Resultados dos modelos adicionais comparados com o modelo escolhido.
- [ ] Métrica prioritária definida na etapa 4 considerada.
- [ ] Verificado se algum modelo adicional supera o modelo escolhido.
- [ ] Resultados e conclusões documentados.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos do desafio bônus atendidos.
- [ ] Funcionalidades obrigatórias preservadas.
- [ ] Nome e caminho do notebook preservados.