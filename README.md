# Desafio - Programação Lógica

Este projeto é uma **ferramenta interativa em HTML/JavaScript** para estudantes de lógica matemática e programação lógica. Ele processa fórmulas em **LaTeX** e apresenta passo-a-passo várias transformações de **lógica de primeira ordem (FOL)**.

---

## Funcionalidades

A página permite:

- Inserir uma fórmula em LaTeX.
- Renderizar a fórmula com **MathJax**.
- Transformar a fórmula em diversos passos lógicos:
  - **AST**: representação em árvore sintática.
  - **Eliminação de implicações e bicondicionais**.
  - **NNF (Negation Normal Form)**: negações empurradas para dentro.
  - **Padronização de variáveis**: evita conflitos de nomes de variáveis ligadas.
  - **Skolemização**: substituição de existenciais por funções/constantes.
  - **Forma Prenex**: todos os quantificadores à frente da fórmula.
  - **CNF (Conjunctive Normal Form)**: forma conjuntiva.
  - **DNF (Disjunctive Normal Form)**: forma disjuntiva aproximada.
  - **Forma Cláusal**: lista de cláusulas.
  - **Checagem Horn**: verifica se todas as cláusulas são Horn.

---

## Tecnologias

- **HTML5 + CSS3**: estrutura e estilo simples, fácil de modificar.
- **JavaScript puro**: parsing, transformações lógicas e pipeline de processamento.
- **MathJax**: renderização de fórmulas LaTeX.

---

## Como usar

1. Abra o arquivo `index.html` em um navegador moderno.
2. Cole sua **fórmula em LaTeX** na caixa de texto.
3. Clique em **Processar**.
4. Visualize os passos da transformação nos cards correspondentes.
5. Clique em **Carregar exemplos** para testar fórmulas de demonstração.

---

## Exemplos de fórmulas válidas

```latex
\forall x\, (P(x) \rightarrow \exists y\, Q(x,y))
\lnot\exists x\, (P(x) \land \lnot Q(x))
((P(a) \lor Q(b)) \rightarrow R(c))
\forall x\forall y\, (R(x,y) \leftrightarrow S(y,x))
