---
title: Induzione e ricorsione
source: content/F1-proofs/07-induction/index.md
source_hash: "5b5d2598"
translator: agent
reviewed_by: ""
---

Metti in fila nove tessere del domino, abbastanza vicine perché ognuna, cadendo, faccia cadere la successiva. Spingi il primo. Non serve guardare tutta la fila per sapere che cosa succede: la prima tessera cade perché la spingi, e ogni tessera che cade porta giù quella dopo. Quindi cadono tutte. La @fig:dominoes mostra la fila nel momento in cui la terza tessera comincia a cadere.

::: figure fig:dominoes {fig=f1-dominoes width=0.8}
Una fila di domino. La spinta fa cadere la tessera 0, e ogni tessera che cade porta giù la successiva. La tessera $n$ rappresenta un enunciato $P(n)$: la spinta è la dimostrazione di $P(0)$, e la regola «se la tessera $k$ cade, allora la tessera $k + 1$ cade» è la dimostrazione che $P(k)$ implica $P(k + 1)$.
:::

In questo capitolo trasformiamo le tessere del domino in un metodo di dimostrazione. Un enunciato su ogni numero naturale $n$, come «$1 + 2 + \dots + n = n(n + 1)/2$», è una lista infinita di enunciati, uno per ogni $n$. Non puoi verificarli uno per uno. L'induzione li dimostra tutti con due passi finiti: una dimostrazione del primo enunciato, e una dimostrazione che da ogni enunciato segue il successivo. La stessa idea serve anche a definire oggetti. Una definizione ricorsiva dà un primo valore e una regola che calcola ogni valore a partire da quelli precedenti, come $0! = 1$ e $(n + 1)! = (n + 1) \cdot n!$. Induzione e ricorsione vanno insieme: definiamo per ricorsione e dimostriamo per induzione le proprietà di ciò che abbiamo definito. L'ultima sezione mostra come Lean fa entrambe le cose, e perché le sue dimostrazioni per induzione hanno esattamente due obiettivi.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere una dimostrazione per induzione con un caso base, un'ipotesi induttiva e un passo induttivo chiari, e individuare l'errore in una sbagliata;
- dimostrare per induzione formule per somme, disuguaglianze ed enunciati di divisibilità;
- stabilire quando una dimostrazione richiede l'induzione forte o il minimo elemento di un insieme, e scrivere queste dimostrazioni;
- definire successioni per ricorsione e calcolare con la notazione di somma e prodotto, i fattoriali e i numeri di Fibonacci;
- calcolare coefficienti binomiali con la regola di Pascal ed espandere $(a + b)^n$ con il teorema del binomio;
- leggere una breve dimostrazione Lean per induzione e nominarne i due obiettivi.

## Prerequisiti

Ti serve la logica dei Capitoli 1-3: implicazioni (@def:implication), «per ogni» e «esiste», dimostrazioni dirette e dimostrazioni per assurdo. Dal Capitolo 4 ti servono insiemi e sottoinsiemi (@def:subset), e dal Capitolo 5 funzioni (@def:function) e successioni (@def:sequence). Dalla scuola ti serve l'algebra di potenze e frazioni, e il significato di «$a$ divide $b$»: $b = ak$ per un intero $k$. Il Capitolo 8 rende precisa la nozione di divisibilità.
