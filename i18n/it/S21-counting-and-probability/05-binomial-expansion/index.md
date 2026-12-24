---
title: "Il teorema binomiale"
source: content/S21-counting-and-probability/05-binomial-expansion/index.md
source_hash: "a95579c7"
translator: agent
reviewed_by: ""
---

Calcola $11^2 = 121$, $11^3 = 1331$ e $11^4 = 14641$. Le cifre sono i numeri nelle righe del triangolo di Tartaglia del Capitolo 4. Se la regolarità continuasse, $11^5$ sarebbe «1 5 10 10 5 1». Ma non può essere, perché 10 non è una cifra. Infatti $11^5 = 161051$. Perché le righe del triangolo compaiono nelle potenze di 11, e perché la regolarità sembra interrompersi alla quinta potenza?

::: figure fig:bnt-opening {fig=s21-bnt-opening width=0.9}
Le righe da 0 a 5 del triangolo di Tartaglia e le potenze da $11^0$ a $11^5$. Fino a $11^4$ le cifre della potenza sono i numeri della riga. Alla riga 5 due numeri hanno due cifre e la regolarità sembra interrompersi.
:::

La risposta si trova nella @fig:bnt-opening e in una formula. Scrivi $11 = 10 + 1$. Allora $11^n = (10 + 1)^n$, e il teorema binomiale di questo capitolo dice come sviluppare $(a + b)^n$ per ogni numero intero $n$. I numeri davanti ai termini sono i coefficienti binomiali del Capitolo 3, che formano le righe del triangolo di Tartaglia. Quindi il teorema unisce il calcolo combinatorio dei Capitoli da 1 a 4 con l'algebra di S15.

::: note {for=teachers}
La @sec:bnt-expand sviluppa $(a + b)^n$ per valori piccoli di $n$ e mostra che ogni prodotto, prima di raccogliere i termini, è una stringa di lettere a e b. La @sec:bnt-theorem dimostra il teorema binomiale due volte: contando le stringhe e per induzione con la regola di Tartaglia. La @sec:bnt-terms trova un termine di uno sviluppo senza gli altri, e usa i primi termini per stimare potenze come $1.02^{10}$. La @sec:bnt-sums sostituisce valori speciali nel teorema e ottiene somme di coefficienti binomiali, con dimostrazioni per conteggio. Gli errori tipici sono $(a + b)^n = a^n + b^n$, un segno o una potenza dimenticati in un termine come $(-2x)^3$, e lo sbaglio di uno quando un esercizio chiede il quarto termine. Chiedi agli studenti di scrivere il termine generale prima di ogni calcolo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare perché il coefficiente di $a^{n-k} b^k$ in $(a + b)^n$ è $\binom{n}{k}$, con le stringhe di lettere;
2. enunciare il teorema binomiale e dimostrarlo con un conteggio e per induzione;
3. sviluppare completamente una potenza come $(2x - 3)^5$;
4. trovare un termine di uno sviluppo, come il coefficiente di $x^5$ o il termine senza $x$;
5. stimare una potenza come $1.02^{10}$ con i primi termini di uno sviluppo;
6. trovare somme di coefficienti binomiali con il teorema e con un conteggio.

## Che cosa ti serve

Da S15 devi saper sviluppare i prodotti e il [[square-of-sum|quadrato di un binomio]] $(a + b)^2 = a^2 + 2ab + b^2$, oltre alle proprietà delle potenze. Da S20 ti servono il [[sigma-notation|simbolo di sommatoria]] e la [[mathematical-induction>|dimostrazione per induzione]]. Dal @sec:multiplication-principle ti servono le [[letter-string|stringhe]] di lettere e il conteggio $2^n$ dei sottoinsiemi di un insieme con $n$ elementi. Dal @sec:choosing-subsets ti servono i [[binomial-coefficient-school|coefficienti binomiali]] $\binom{n}{k} = \frac{n!}{k!\,(n - k)!}$ e la loro simmetria $\binom{n}{k} = \binom{n}{n - k}$. Dal @sec:pascals-triangle ti serve la regola di Tartaglia (@thm:pas-rule) $\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$.
