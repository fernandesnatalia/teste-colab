## Objetivo

Preparar os dados para o treinamento dos modelos de Machine Learning, estabelecer um baseline e treinar o primeiro modelo de classificação de fraudes.

## Alterações realizadas

- Separação das features e do target.
- Remoção das colunas identificadoras e da data original.
- Transformação das variáveis categóricas com One-Hot Encoding.
- Divisão estratificada dos dados entre treino e teste.
- Implementação do DummyClassifier como baseline.
- Treinamento do DecisionTreeClassifier.
- Extração e análise das regras da árvore de decisão.
- Avaliação inicial dos modelos.
- Análise da matriz de confusão e das métricas de classificação.
- Identificação dos falsos positivos e falsos negativos.

## Checklist de validação

### Preparação dos dados

- [ ] Features (`X`) e target (`y`) separados.
- [ ] Coluna `suspeita` definida como target.
- [ ] Coluna `suspeita` excluída das features.
- [ ] Coluna `id_transacao` excluída das features.
- [ ] Coluna `conta_origem` excluída das features.
- [ ] Coluna `conta_destino` excluída das features.
- [ ] Coluna `data_hora` original excluída das features.
- [ ] Variáveis categóricas transformadas com `pd.get_dummies(..., dtype=int)`.

### Divisão dos dados

- [ ] Divisão realizada com `train_test_split()`.
- [ ] Parâmetro `test_size=0.3` utilizado.
- [ ] Parâmetro `stratify=y` utilizado.
- [ ] Parâmetro `random_state=42` utilizado.

### Baseline

- [ ] `DummyClassifier` implementado.
- [ ] Parâmetro `strategy="most_frequent"` utilizado.
- [ ] Baseline treinado com os dados de treino.
- [ ] Baseline avaliado com os dados de teste.

### Árvore de decisão

- [ ] `DecisionTreeClassifier` implementado.
- [ ] Parâmetro `max_depth=4` utilizado.
- [ ] Parâmetro `random_state=42` utilizado.
- [ ] Modelo treinado com os dados de treino.
- [ ] Modelo avaliado com os dados de teste.
- [ ] Regras da árvore apresentadas com `export_text()`.
- [ ] Utilização da feature criada pela árvore verificada e comentada.

### Avaliação inicial

- [ ] Acurácia do DummyClassifier apresentada.
- [ ] Acurácia do DecisionTreeClassifier apresentada.
- [ ] Acurácia dos modelos comparada.
- [ ] Matriz de confusão apresentada com `confusion_matrix()`.
- [ ] Relatório de classificação apresentado com `classification_report()`.
- [ ] Precisão e recall apresentados.
- [ ] Quantidade de fraudes não identificadas (falsos negativos) documentada.
- [ ] Quantidade de clientes honestas que seriam bloqueadas (falsos positivos) documentada.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos da etapa atendidos.
- [ ] Nome e caminho do notebook preservados.