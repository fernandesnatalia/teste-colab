## Objetivo

Avaliar diferentes limiares de classificação de fraude, analisar seus impactos nos falsos positivos e falsos negativos e identificar o limiar mais adequado às necessidades do Banco Elas.

## Alterações realizadas

- Obtenção das probabilidades de fraude.
- Avaliação do limiar de classificação de 0.5.
- Avaliação do limiar de classificação de 0.3.
- Avaliação do limiar de classificação de 0.1.
- Análise dos falsos positivos e falsos negativos.
- Elaboração de uma tabela comparativa dos limiares.
- Seleção e justificativa do limiar recomendado.

## Checklist de validação

### Preparação da avaliação

- [ ] Modelo selecionado utilizado.
- [ ] Dados de teste utilizados na avaliação.
- [ ] Probabilidades de fraude obtidas com `predict_proba()`.
- [ ] Probabilidades da classe positiva (`1`) utilizadas.
- [ ] Mesmo conjunto de dados utilizado para comparar os três limiares.

### Avaliação dos limiares

- [ ] Limiar de `0.5` avaliado.
- [ ] Limiar de `0.3` avaliado.
- [ ] Limiar de `0.1` avaliado.
- [ ] Quantidade de falsos negativos calculada para cada limiar.
- [ ] Quantidade de falsos positivos calculada para cada limiar.
- [ ] Tabela comparativa dos três limiares apresentada.

### Seleção do limiar

- [ ] Impacto dos diferentes limiares analisado.
- [ ] Custos dos erros de classificação considerados.
- [ ] Limiar recomendado para o Banco Elas identificado.
- [ ] Escolha do limiar recomendado justificada e documentada.
- [ ] Implementação obrigatória com limiar de `0.5` preservada.

### Validação geral

- [ ] Branch atualizada com a `develop`.
- [ ] Código executado sem erros.
- [ ] Resultados validados.
- [ ] Decisões documentadas no notebook.
- [ ] Requisitos do desafio bônus atendidos.
- [ ] Funcionalidades obrigatórias preservadas.
- [ ] Nome e caminho do notebook preservados.