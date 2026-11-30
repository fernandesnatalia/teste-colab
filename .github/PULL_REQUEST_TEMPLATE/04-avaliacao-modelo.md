## Objetivo

Comparar e validar os modelos de Machine Learning, avaliar a contribuição da feature criada e selecionar o modelo mais adequado às necessidades do Banco Elas.

## Alterações realizadas

- Implementação do RandomForestClassifier.
- Configuração da validação cruzada estratificada.
- Avaliação da precisão e do recall dos modelos.
- Comparação entre DecisionTreeClassifier e RandomForestClassifier.
- Avaliação da árvore de decisão com e sem a feature criada.
- Análise do impacto da feature no recall.
- Análise dos custos de falsos positivos e falsos negativos.
- Seleção da métrica prioritária para o negócio.
- Seleção e justificativa do modelo definitivo.

## Checklist de validação

### Random Forest

- [ ] `RandomForestClassifier` implementado.
- [ ] Parâmetro `random_state=42` utilizado.

### Validação cruzada

- [ ] `StratifiedKFold` utilizado.
- [ ] Parâmetro `n_splits=5` utilizado.
- [ ] Parâmetro `shuffle=True` utilizado.
- [ ] Parâmetro `random_state=42` utilizado.
- [ ] Validação cruzada realizada com `cross_validate()`.
- [ ] Parâmetro `scoring=["precision", "recall"]` utilizado.
- [ ] DecisionTreeClassifier avaliado.
- [ ] RandomForestClassifier avaliado.
- [ ] Precisão média dos modelos calculada.
- [ ] Recall médio dos modelos calculado.
- [ ] Resultados dos modelos comparados.

### Avaliação da feature criada

- [ ] Validação cruzada da árvore realizada com a feature criada.
- [ ] Validação cruzada da árvore realizada sem a feature criada.
- [ ] Valores de recall das duas avaliações apresentados.
- [ ] Impacto da feature no recall analisado e documentado.

### Seleção do modelo definitivo

- [ ] Custos dos falsos positivos analisados.
- [ ] Custos dos falsos negativos analisados.
- [ ] Erro mais prejudicial ao Banco Elas identificado e justificado.
- [ ] Métrica prioritária definida entre precisão e recall.
- [ ] Escolha da métrica prioritária justificada.
- [ ] Modelo definitivo selecionado.
- [ ] Valores das métricas que fundamentam a escolha apresentados.
- [ ] Escolha do modelo documentada e justificada.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos da etapa atendidos.
- [ ] Nome e caminho do notebook preservados.