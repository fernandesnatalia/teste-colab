## Objetivo

Consolidar e entregar a versão final do detector de fraudes do Banco Elas com os desafios bônus implementados, garantindo a integração, a validação e a documentação das funcionalidades adicionais e a preservação dos requisitos obrigatórios do projeto.

## Funcionalidades entregues

- Bônus — Nível 1: Ajustando o rigor.
- Bônus — Nível 2: Mais modelos.

## Checklist de validação

### Integração

- [ ] Entrega final dos requisitos obrigatórios integrada à `main`.
- [ ] Bônus de Nível 1 integrado à `develop`.
- [ ] Bônus de Nível 2 integrado à `develop`.
- [ ] Pull Requests dos desafios bônus revisados e aprovados.
- [ ] Eventuais conflitos de merge resolvidos.
- [ ] Dependências entre as funcionalidades obrigatórias e adicionais validadas.
- [ ] Ambiente de execução reiniciado.
- [ ] Notebook executado integralmente sem erros.

### Bônus — Nível 1: Ajustando o rigor

- [ ] Modelo selecionado utilizado na avaliação.
- [ ] Dados de teste utilizados na avaliação.
- [ ] Probabilidades de fraude obtidas com `predict_proba()`.
- [ ] Limiares de `0.5`, `0.3` e `0.1` avaliados.
- [ ] Falsos positivos calculados para cada limiar.
- [ ] Falsos negativos calculados para cada limiar.
- [ ] Tabela comparativa dos três limiares apresentada.
- [ ] Impacto dos diferentes limiares analisado.
- [ ] Custos dos erros de classificação considerados.
- [ ] Limiar recomendado para o Banco Elas definido.
- [ ] Escolha do limiar recomendado justificada e documentada.

### Bônus — Nível 2: Mais modelos

- [ ] LogisticRegression implementado.
- [ ] StandardScaler utilizado.
- [ ] Pipeline criado com `make_pipeline(StandardScaler(), LogisticRegression())`.
- [ ] RandomForestClassifier implementado com `class_weight="balanced"`.
- [ ] Modelos adicionais avaliados com a mesma configuração de validação cruzada da etapa 4.
- [ ] Precisão média dos modelos adicionais calculada.
- [ ] Recall médio dos modelos adicionais calculado.
- [ ] Resultados dos modelos adicionais apresentados.
- [ ] Modelos adicionais comparados com o modelo escolhido.
- [ ] Métrica prioritária definida na etapa 4 considerada.
- [ ] Verificado se algum modelo adicional supera o modelo escolhido.
- [ ] Resultados e conclusões documentados.

### Validação das funcionalidades obrigatórias

- [ ] Etapa 1 — Limpeza dos dados preservada.
- [ ] Etapa 2 — Análise exploratória e engenharia de atributos preservada.
- [ ] Etapa 3 — Treinamento dos modelos preservado.
- [ ] Etapa 4 — Avaliação e validação dos modelos preservada.
- [ ] Etapa 5 — Persistência do modelo e inferência preservada.
- [ ] Modelo definitivo da entrega obrigatória preservado.
- [ ] Limiar obrigatório de classificação de `0.5` preservado.
- [ ] Função `prever(transacao: dict) -> dict` validada novamente.
- [ ] Testes de previsão com transações normais e suspeitas executados novamente.
- [ ] Ausência de regressões nas funcionalidades obrigatórias verificada.

### Arquivos e documentação

- [ ] Notebook `detector_fraudes.ipynb` atualizado com os desafios bônus.
- [ ] Dataset original da equipe presente na pasta `ml/`.
- [ ] Arquivo `modelo_fraude.joblib` presente na pasta `ml/`.
- [ ] Arquivo `colunas.joblib` presente na pasta `ml/`.
- [ ] Consistência entre o modelo persistido e a função de inferência validada.
- [ ] README.md atualizado com as funcionalidades adicionais.
- [ ] Resultados e conclusões dos desafios bônus documentados.
- [ ] Estrutura do repositório validada.

## Entrega

- [ ] Requisitos obrigatórios integralmente preservados.
- [ ] Requisitos do desafio bônus de Nível 1 atendidos.
- [ ] Requisitos do desafio bônus de Nível 2 atendidos.
- [ ] Revisão final realizada pela equipe.
- [ ] Todas as integrantes compreendem o funcionamento das funcionalidades adicionais.
- [ ] Pull Request aprovado.