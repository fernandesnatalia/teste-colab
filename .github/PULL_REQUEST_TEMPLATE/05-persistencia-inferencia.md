## Objetivo

Persistir o modelo de Machine Learning selecionado e implementar a função de inferência responsável pela classificação de novas transações bancárias.

## Alterações realizadas

- Treinamento definitivo do modelo selecionado.
- Serialização do modelo utilizando Joblib.
- Serialização das colunas utilizadas no treinamento.
- Implementação da função `prever()`.
- Aplicação das transformações utilizadas no treinamento.
- Alinhamento das features de entrada com as features do modelo.
- Cálculo da probabilidade de fraude.
- Classificação da transação como normal ou suspeita.
- Testes de previsão com transações simuladas.

## Checklist de validação

### Treinamento definitivo

- [ ] Modelo selecionado na etapa anterior utilizado.
- [ ] Modelo treinado com 100% dos dados limpos.
- [ ] Configuração do modelo escolhido preservada.

### Persistência

- [ ] Biblioteca `joblib` utilizada.
- [ ] Modelo serializado com `joblib.dump()`.
- [ ] Arquivo `modelo_fraude.joblib` gerado.
- [ ] Lista das colunas de treinamento serializada.
- [ ] Arquivo `colunas.joblib` gerado.
- [ ] Modelo carregado com `joblib.load()`.
- [ ] Colunas carregadas com `joblib.load()`.

### Inferência

- [ ] Função implementada com a assinatura `prever(transacao: dict) -> dict`.
- [ ] Transação recebida como dicionário.
- [ ] Transação convertida em DataFrame.
- [ ] Transformações do treinamento reproduzidas na inferência.
- [ ] Feature `prop_saldo` calculada.
- [ ] Valores ausentes de `idade_conta_destino_dias` preenchidos com `-1`.
- [ ] Variáveis categóricas transformadas com `pd.get_dummies(..., dtype=int)`.
- [ ] Features alinhadas com `reindex(columns=colunas, fill_value=0)`.
- [ ] Ordem das features de treinamento preservada.
- [ ] Probabilidade de fraude calculada com `predict_proba()`.
- [ ] Probabilidade da classe positiva (`1`) utilizada.
- [ ] Limiar de classificação de `0.5` aplicado.
- [ ] Campo `suspeita` retornado como booleano.
- [ ] Campo `probabilidade` retornado com arredondamento de três casas decimais.

### Testes de previsão

- [ ] Transação normal simulada.
- [ ] Transação suspeita simulada conforme o padrão de fraude identificado.
- [ ] Função `prever()` executada para as duas transações.
- [ ] Resultados das previsões apresentados.
- [ ] Coerência das previsões analisada.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos da etapa atendidos.
- [ ] Nome e caminho do notebook preservados.