# S6 — Parte A: Avaliação Heurística do Painel de Clientes

Avaliador: William Pereira de Almeida

## Achados

| # | Onde | O que observei | Heurística | Gravidade |
|---|---|---|---|---|
| 1 | Formulário / CPF | Campo destacado em vermelho sem mensagem explicando o motivo do erro. | 1 - Visibilidade do status | 3 |
| 2 | Cabeçalho | Exibição de informações técnicas de desenvolvimento sem utilidade para o usuário final. | 2 - Mundo real | 2 |
| 3 | Formulário | Botão identificado como POST, utilizando um termo técnico. | 2 - Mundo real | 3 |
| 4 | Tabela | Colunas identificadas por abreviações como id, nm e doc. | 2 - Mundo real | 2 |
| 5 | Formulário | Ausência de botão para cancelar ou limpar os dados preenchidos. | 3 - Controle e liberdade | 2 |
| 6 | Tabela | Ação de exclusão representada por X verde, sem correspondência visual clara com a ação. | 4 - Consistência | 2 |
| 7 | Formulário | Campos sem labels permanentes, dificultando identificar sua finalidade. | 5 - Prevenção de erros | 3 |
| 8 | Formulário | Ausência de instruções visíveis sobre o formato esperado dos dados. | 10 - Ajuda e documentação | 2 |
| 9 | Formulário / CPF | Ausência de orientação textual para identificar e corrigir erros de validação. | 9 - Recuperação de erros | 3 |
| 10 | Cabeçalho e tabela | Baixo contraste entre textos e fundo, prejudicando a legibilidade. | 8 - Design estético | 3 |

## Lighthouse

- Antes dos consertos: 47/100
- Depois do conserto 1: 96/100
- Depois do conserto 2: 100/100
- Depois do conserto 3:

## Teste de teclado

- Antes dos consertos: não foi possível acessar e executar as ações do painel utilizando somente o teclado. A tecla Enter não acionou os elementos de interação, dificultando o cadastro e a remoção de clientes.
- Depois dos consertos:

## Correções realizadas

- Conserto 1:
- Conserto 2:
- Conserto 3: