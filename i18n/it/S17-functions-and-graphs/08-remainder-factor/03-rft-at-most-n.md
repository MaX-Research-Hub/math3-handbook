---
title: Al massimo n radici
source: content/S17-functions-and-graphs/08-remainder-factor/03-rft-at-most-n.md
source_hash: "87cba77b"
translator: agent
reviewed_by: ""
---

In S15, Capitolo 6 abbiamo dimostrato che un'equazione di secondo grado ha al massimo due radici (@prop:zp-at-most-two). Esiste una cubica con quattro radici, o un polinomio di grado 5 con sei radici? Prova a costruirne una. Per il @cor:rft-distinct-roots, un polinomio con le quattro radici distinte 1, 2, 3 e 4 è un multiplo di $(x - 1)(x - 2)(x - 3)(x - 4)$, e questo prodotto ha già grado 4. Un multiplo non nullo ha grado 4 o superiore. Quindi nessuna cubica ha queste quattro radici. In questa sezione trasformiamo questo ragionamento in una dimostrazione valida per ogni grado.

## Il polinomio nullo

Il polinomio 0 ha valore 0 in ogni numero, quindi ogni numero è una sua radice. Dobbiamo tenerlo distinto da tutti gli altri polinomi.

::: definition def:rft-zero-polynomial (Il polinomio nullo)
Il **polinomio nullo** è il polinomio 0, i cui coefficienti sono tutti uguali a 0. Non ha grado. Ogni altro polinomio ha un grado $n \ge 0$, perché nella sua forma standard ha un coefficiente diverso da 0.
:::

Un numero non nullo come 5 è un polinomio di grado 0. Non ha alcuna radice. Il polinomio nullo ha ogni numero come radice. Quindi i polinomi di grado 0 e il polinomio nullo si comportano in modo opposto, e il teorema seguente ha bisogno della precisazione «non è il polinomio nullo».

## Il teorema

::: theorem thm:rft-at-most-n (Al massimo n radici)
Sia $p$ un polinomio di grado $n \ge 0$, quindi $p$ non è il polinomio nullo. Allora $p$ ha al più $n$ radici distinte.
:::

::: proof
Supponiamo che $p$ abbia $k$ radici distinte $a_1, \ldots, a_k$. Dimostriamo che $k \le n$. Per il @cor:rft-distinct-roots esiste un polinomio $s$ tale che
$$ p(x) = (x - a_1)(x - a_2) \cdots (x - a_k)\,s(x). $$
Poiché $p$ non è nullo, il polinomio $s$ non è nullo. Il prodotto $(x - a_1) \cdots (x - a_k)$ ha grado $k$, per la @prop:poly-degree-product. Sia $m \ge 0$ il grado di $s$. Ancora per la @prop:poly-degree-product, il grado di $p$ è $k + m$. Quindi $n = k + m \ge k$.
:::

Per $n = 2$ ritroviamo la @prop:zp-at-most-two di S15. Quella dimostrazione usava la legge di annullamento del prodotto per due fattori. La dimostrazione qui sopra usa la stessa proprietà, attraverso il @cor:rft-distinct-roots, per un numero qualsiasi di fattori.

Il teorema fornisce un limite. Non dice quante sono le radici. La @fig:rft-root-counts mostra tre cubiche: una ha tre radici, una ne ha due e una ha una sola radice. Il polinomio $x^2 + 1$ di grado 2 non ha alcuna radice.

::: figure fig:rft-root-counts {fig=s17-rft-root-counts width=1}
Tre cubiche e le loro radici. (a) $x^3 - x = x(x - 1)(x + 1)$ ha le tre radici $-1$, 0 e 1. (b) $(x - 1)^2(x + 1)$ ha le due radici $-1$ e 1, e il grafico tocca l'asse in 1. (c) $x^3 + x = x\left(x^2 + 1\right)$ ha solo la radice 0.
:::

::: example ex:rft-count-roots
(a) Il polinomio $x^5 - x$ ha grado 5, quindi ha al massimo cinque radici. Ne troviamo tre: $x^5 - x = x\left(x^4 - 1\right) = x\left(x^2 - 1\right)\left(x^2 + 1\right)$, con le radici 0, 1 e $-1$. Il fattore $x^2 + 1$ non ha radici, quindi le radici sono esattamente tre.

(b) L'equazione $x^4 - 5x^2 + 4 = 0$ ha al massimo quattro radici. Ponendo $x^2 = t$ si ottiene $t^2 - 5t + 4 = (t - 1)(t - 4)$, quindi $x^2 = 1$ oppure $x^2 = 4$. Le quattro radici sono $\pm 1$ e $\pm 2$, e il limite è raggiunto.
:::

## Rette orizzontali

Le radici di $p(x) - c$ sono i numeri $x$ tali che $p(x) = c$. Sono le prime coordinate dei punti in cui la retta $y = c$ incontra il grafico di $p$.

::: corollary cor:rft-horizontal (Una retta orizzontale incontra il grafico al massimo n volte)
Sia $p$ un polinomio di grado $n \ge 1$ e sia $c$ un numero. Allora la retta $y = c$ incontra il grafico di $y = p(x)$ al massimo $n$ volte.
:::

::: proof
Il polinomio $p(x) - c$ differisce da $p$ solo per il termine noto. Poiché $n \ge 1$, il termine noto non è il termine di grado massimo, quindi $p(x) - c$ ha lo stesso grado $n$ e non è nullo. La retta incontra il grafico nei punti $(x, c)$ con $p(x) = c$, cioè nelle radici di $p(x) - c$. Per il @thm:rft-at-most-n ce ne sono al massimo $n$.
:::

::: example ex:rft-horizontal
Il polinomio $p(x) = x^4 - 5x^2 + 4$ ha grado 4 (@fig:rft-horizontal). La retta $y = 2$ incontra il grafico quattro volte: $x^4 - 5x^2 + 2 = 0$ dà $x^2 = \frac{5 \pm \sqrt{17}}{2}$, ed entrambi i valori sono positivi. La retta $y = 5$ lo incontra due volte: $x^4 - 5x^2 - 1 = 0$ dà $x^2 = \frac{5 + \sqrt{29}}{2}$, poiché l'altro valore è negativo. La retta $y = -3$ non incontra il grafico: $p(x) = \left(x^2 - \frac{5}{2}\right)^2 - \frac{9}{4} \ge -\frac{9}{4}$.
:::

::: figure fig:rft-horizontal {fig=s17-rft-horizontal width=0.8}
Il grafico di $y = x^4 - 5x^2 + 4$ e tre rette orizzontali. Il numero a destra di ogni retta conta i punti d'incontro: 4 per $y = 2$, 2 per $y = 5$ e 0 per $y = -3$. Nessuna retta orizzontale incontra questo grafico più di 4 volte.
:::

Il corollario permette di escludere che un grafico sia quello di un polinomio di grado basso. Un'onda che incontra l'asse delle $x$ venti volte non può essere il grafico di un polinomio di grado 10.

## Troppe radici

A volte sappiamo che un polinomio ha molte radici, ma non ne conosciamo esattamente il grado. Conosciamo solo un limite. Allora il teorema afferma che il polinomio è nullo.

::: corollary cor:rft-zero (Troppe radici danno il polinomio nullo)
Sia $p$ un polinomio che è nullo o ha grado al massimo $n$. Se $p$ ha più di $n$ radici distinte, allora $p$ è il polinomio nullo: tutti i suoi coefficienti sono nulli.
:::

::: proof
Supponiamo che $p$ non sia il polinomio nullo. Allora $p$ ha un grado $m \le n$ e, per il @thm:rft-at-most-n, ha al massimo $m \le n$ radici distinte. Questo contraddice l'ipotesi. Quindi $p$ è il polinomio nullo.
:::

::: example ex:rft-zero-test
Dimostra che $(x + 1)^2 - (x - 1)^2 - 4x$ è il polinomio nullo senza sviluppare. È 0 oppure ha grado al massimo 2. I suoi valori in 0, 1 e 2 sono $1 - 1 - 0 = 0$, $4 - 0 - 4 = 0$ e $9 - 1 - 8 = 0$. Quindi ha almeno tre radici, più di 2, e per il @cor:rft-zero è 0. Quindi $(x + 1)^2 - (x - 1)^2 = 4x$ per ogni $x$.
:::

Questa è una dimostrazione fatta con i valori, ed è corretta. In S15, Capitolo 3, avvertivamo che una verifica per valori non può dimostrare uno sviluppo. La differenza è il conteggio: qui abbiamo verificato più valori di quante radici il grado permetta.

::: example ex:rft-hundred-roots
Questo è un controesempio. Il polinomio $(x - 1)(x - 2)(x - 3) \cdots (x - 100)$ ha le 100 radici $1, 2, \ldots, 100$, e non è il polinomio nullo: il suo valore in 0 è $100 \cdot 99 \cdots 1$, che non è 0. Non c'è contraddizione, perché il suo grado è 100. Da sole, molte radici non dimostrano nulla: ne servono più del grado.
:::

::: pitfall pit:rft-exactly-n
Il teorema dice «al massimo $n$ radici», non «esattamente $n$ radici». La cubica $x^3 + x$ ha una sola radice reale, e il polinomio di secondo grado $x^2 + 1$ non ne ha nessuna. Un polinomio di grado $n$ può avere meno di $n$ radici, quindi un elenco di meno di $n$ radici potrebbe essere completo. Ma quando hai trovato $n$ radici, non ce ne sono più.
:::

::: check chk:rft-at-most-n
1. Quante radici può avere un polinomio di grado 6? Scrivi un polinomio di grado 6 senza radici.
2. Trova tutte le radici di $x^3 - 4x$. Perché non ce ne sono altre?
3. Il polinomio $p$ è 0 oppure ha grado al massimo 3, e $p(1) = p(2) = p(3) = p(4) = 0$. Che cos'è $p$?
4. La retta $y = 7$ può intersecare il grafico di una cubica quattro volte? Spiega.
:::
