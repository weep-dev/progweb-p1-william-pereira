# Relatório de Avaliação Heurística — S6

## 1. Identificação

- **Avaliador:** William Pereira de Almeida
- **Projeto:** FitPlan
- **Navegador:** Google Chrome
- **Data:** 22/12/2026

## 2. Escopo

A avaliação foi realizada no sistema FitPlan, contemplando as funcionalidades de gerenciamento de usuários e treinos.

Foram avaliados os formulários de cadastro e edição, as tabelas de listagem, as mensagens de feedback, a navegação por teclado, a responsividade e o comportamento da aplicação sem recarregamento da página.

Também foram realizados testes de validação dos dados e análise de acessibilidade utilizando o Lighthouse.

## 3. Lighthouse

- **Nota antes das correções:** 100/100 em acessibilidade.
- **Nota depois das correções:** [preencher com o resultado final].

As avaliações foram realizadas antes e depois das correções para observar possíveis alterações na pontuação de acessibilidade.

## 4. Teste de teclado

Foram realizados testes de navegação utilizando a tecla Tab e acionamento dos elementos interativos pelo teclado.

- **Navegação:** [registrar o resultado observado].
- **Formulários:** [registrar o resultado observado].
- **Botões:** [registrar o resultado observado].
- **Foco visível:** [registrar o resultado observado].

## 5. Problemas encontrados

| # | Local | Problema observado | Heurística | Gravidade | Acessibilidade/SPA |
|---|---|---|---|---|---|
| 1 | Formulário de usuários | O formulário aceitava e-mails em formato inválido, como `abc`, sem informar que o formato estava incorreto. | 5 — Prevenção de erros | 2 | Não |
| 2 | Tabela de treinos | Cabeçalhos das colunas não possuem o atributo `scope="col"`, prejudicando a identificação das relações entre cabeçalhos e células por tecnologias assistivas. | Acessibilidade — estrutura semântica | 2 | Acessibilidade |
| 3 | Formulário de usuários | [Preencher somente após confirmar outro problema.] | | | |
| 4 | Formulário de treinos | [Preencher somente após confirmar outro problema.] | | | |
| 5 | Aplicação | [Preencher somente após confirmar um problema relacionado à SPA.] | | | SPA |

## 6. Evidências

As evidências da avaliação serão armazenadas em `docs/s6/`.

- `lighthouse-antes.png` — resultado inicial do Lighthouse.
- `lighthouse-depois.png` — resultado após as correções.
- `teclado-antes.png` — [se houver evidência].
- `teclado-depois.png` — [se houver evidência].
- Outras capturas de tela dos problemas identificados.

## 7. Correções realizadas

### 7.1 Validação do e-mail

Foi corrigida a validação do formulário de usuários para impedir o envio de endereços de e-mail em formato inválido.

A validação foi implementada tanto no frontend quanto no backend, garantindo que dados inválidos também sejam rejeitados quando enviados diretamente à API.

**Testes realizados:**
- `abc`: rejeitado.
- `teste@`: rejeitado.
- `teste@email.com`: aceito.

**Commit:** [inserir hash do commit].

### 7.2 Segunda correção

[Descrever o segundo problema corrigido, sua solução e o hash do commit correspondente.]

## 8. Resumo

- **Total de problemas:** [preencher].
- **Problemas de gravidade 3 ou 4:** [preencher].
- **Problemas de acessibilidade:** [preencher].
- **Problemas relacionados à SPA:** [preencher].

## 9. Três problemas que pretendo resolver no Projeto 2

1. Melhorar a validação e o feedback dos formulários, fornecendo orientações claras para correção de dados inválidos.
2. Aprimorar a acessibilidade das tabelas e dos componentes interativos, garantindo melhor compatibilidade com tecnologias assistivas.
3. Melhorar o gerenciamento de estado e a navegação da aplicação, caso sejam identificadas limitações no fluxo de navegação da SPA.