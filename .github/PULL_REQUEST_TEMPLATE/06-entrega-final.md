## Objetivo

Consolidar e entregar a versão final do detector de fraudes do Banco Elas, garantindo a integração, a validação e a documentação de todas as etapas obrigatórias do projeto.

## Funcionalidades entregues

- Etapa 1 — Limpeza dos dados.
- Etapa 2 — Análise exploratória e engenharia de atributos.
- Etapa 3 — Treinamento dos modelos.
- Etapa 4 — Avaliação e validação dos modelos.
- Etapa 5 — Persistência do modelo e inferência.

## Checklist de validação

### Integração

- [ ] Etapa 1 integrada à `develop`.
- [ ] Etapa 2 integrada à `develop`.
- [ ] Etapa 3 integrada à `develop`.
- [ ] Etapa 4 integrada à `develop`.
- [ ] Etapa 5 integrada à `develop`.
- [ ] Pull Requests das etapas revisados e aprovados.
- [ ] Eventuais conflitos de merge resolvidos.
- [ ] Dependências entre as etapas validadas.
- [ ] Ambiente de execução reiniciado.
- [ ] Notebook executado integralmente sem erros.

### Etapa 1 — Limpeza dos dados (15 pontos)

- [ ] Cinco problemas de qualidade dos dados identificados.
- [ ] Métodos obrigatórios de inspeção utilizados.
- [ ] Inconsistências tratadas.
- [ ] Campos ausentes legítimos tratados adequadamente.
- [ ] Cada problema possui uma célula de texto explicando o que era, o que foi feito e por quê.
- [ ] Colunas e quantidades de linhas afetadas documentadas.
- [ ] Função `limpar(df)` implementada.
- [ ] Dimensões do dataset apresentadas antes e depois da limpeza.

### Etapa 2 — Análise exploratória (25 pontos)

- [ ] Taxa geral de fraude calculada.
- [ ] Diferentes colunas investigadas com `groupby()`.
- [ ] Pelo menos uma nova feature criada.
- [ ] Feature indicada para a equipe implementada.
- [ ] Relevância da feature demonstrada com `groupby()`.
- [ ] Padrão principal de fraude descrito em uma frase clara e comprovado com `groupby()`.

### Etapa 3 — Treinamento dos modelos (20 pontos)

- [ ] Features e target preparados corretamente.
- [ ] Colunas identificadoras excluídas.
- [ ] Variáveis categóricas transformadas.
- [ ] Divisão estratificada entre treino e teste realizada.
- [ ] Parâmetros obrigatórios da divisão utilizados.
- [ ] DummyClassifier treinado e avaliado.
- [ ] DecisionTreeClassifier treinado e avaliado.
- [ ] Parâmetros obrigatórios dos modelos utilizados.
- [ ] Regras da árvore apresentadas e analisadas.
- [ ] Utilização da feature criada pela árvore verificada.
- [ ] Acurácia dos modelos comparada.
- [ ] Matriz de confusão apresentada.
- [ ] Precisão e recall do teste apresentados.
- [ ] Falsos positivos e falsos negativos analisados e documentados.

### Etapa 4 — Avaliação dos modelos (25 pontos)

- [ ] RandomForestClassifier implementado.
- [ ] Validação cruzada estratificada realizada com cinco divisões.
- [ ] Parâmetros obrigatórios da validação cruzada utilizados.
- [ ] DecisionTreeClassifier e RandomForestClassifier comparados.
- [ ] Precisão e recall médios apresentados.
- [ ] Árvore avaliada com e sem a feature criada.
- [ ] Impacto da feature no recall analisado.
- [ ] Custos dos erros de classificação analisados.
- [ ] Métrica prioritária definida e justificada.
- [ ] Modelo definitivo selecionado.
- [ ] Escolha do modelo justificada pelo custo de cada tipo de erro para o banco e pelas métricas obtidas.

### Etapa 5 — Persistência e inferência (15 pontos)

- [ ] Modelo definitivo treinado com 100% dos dados limpos.
- [ ] Arquivo `modelo_fraude.joblib` gerado.
- [ ] Arquivo `colunas.joblib` gerado.
- [ ] Função `prever(transacao: dict) -> dict` implementada.
- [ ] Transformações do treinamento reproduzidas na inferência.
- [ ] Features de entrada alinhadas com as features do treinamento.
- [ ] Probabilidade de fraude calculada corretamente.
- [ ] Limiar obrigatório de classificação implementado.
- [ ] Estrutura de retorno da função validada.
- [ ] Função `prever()` testada com uma transação normal.
- [ ] Função `prever()` testada com uma transação suspeita.
- [ ] Coerência das previsões validada.

### Arquivos e documentação

- [ ] Notebook `detector_fraudes.ipynb` presente na pasta `ml/`.
- [ ] Dataset original da equipe presente na pasta `ml/`.
- [ ] Arquivo `modelo_fraude.joblib` presente na pasta `ml/`.
- [ ] Arquivo `colunas.joblib` presente na pasta `ml/`.
- [ ] README.md finalizado.
- [ ] Estrutura do repositório validada.

## Entrega

- [ ] Requisitos obrigatórios integralmente atendidos.
- [ ] Revisão final realizada pela equipe.
- [ ] Todas as integrantes compreendem o funcionamento do modelo.
- [ ] Pull Request aprovado.