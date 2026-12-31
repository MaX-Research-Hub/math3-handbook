---
title: Getti
source: content/G9-differential-topology/02-transversality/07-trnv-jets.md
source_hash: "b752152c"
translator: agent
reviewed_by: ""
---

Un punto critico di una funzione è una condizione sulla sua derivata. Per mettere le derivate in posizione generale, le raccogliamo in una varietà e rendiamo trasversale un'applicazione in questa varietà.

## Una figura in dimensione 1

Sia $f \colon \mathbb{R} \to \mathbb{R}$ una funzione liscia. Il suo 1-getto è la curva $x \mapsto (x, f(x), f'(x))$ nello spazio $\mathbb{R}^3$ con coordinate $x$, $y$, $p$. La funzione ha un punto critico dove questa curva incontra il piano $p = 0$. La velocità è $(1, f'(x), f''(x))$. Quindi la curva è trasversale al piano in un punto critico esattamente quando $f''(x) \neq 0$. Per $f(x) = x^3$ la curva $(x, x^3, 3x^2)$ tocca il piano. Per $x^3 - \varepsilon x$ attraversa il piano due volte se $\varepsilon > 0$, e mai se $\varepsilon < 0$.

Non ogni curva $(x, y(x), p(x))$ è un 1-getto: deve soddisfare $p = y'$. Se spingiamo la curva di $x^3$ con il @thm:trnv-homotopy, la curva diventa trasversale, ma non è più per forza il 1-getto di una funzione. Dobbiamo spingere la funzione e non la curva.

## La varietà dei getti

::: definition def:trnv-jet (Getto) {lean="none: a definition of this chapter; Mathlib has no manifold of jets"}
Siano $f$ e $g$ applicazioni lisce a valori in $N$ definite in intorni di $x \in M$. Hanno lo stesso $r$-getto in $x$ se $f(x) = g(x)$ e, in carte in $x$ e $f(x)$, tutte le derivate parziali di $f$ e $g$ fino all'ordine $r$ coincidono in $x$. La classe di $f$ è il **getto di un'applicazione** $f$ di ordine $r$ in $x$, oppure il suo $r$-getto, scritto $j^r f(x)$. L'insieme di tutti gli $r$-getti in tutti i punti di $M$ è $J^r(M, N)$.
:::

Per la regola della catena la definizione non dipende dalle carte. Rispetto a una coppia di carte di $M$ e $N$, un $r$-getto è determinato da $x$, da $y = f(x)$ e dai coefficienti di un polinomio di Taylor a $n$ componenti senza termine costante. Un polinomio di grado al più $r$ in $m$ variabili ha $\binom{m + r}{r}$ coefficienti. Quindi $J^r(M, N)$ ha carte con coordinate
$$ \dim J^r(M, N) = m + n \binom{m + r}{r} $$ {#eq:trnv-jet-dimension}
Rispetto a nuove carte di $M$ e $N$, il polinomio di Taylor si compone con quelli dei due cambi di coordinate e si tronca dopo il grado $r$. I nuovi coefficienti sono polinomi nei vecchi, con funzioni lisce di $x$ e $y$ come coefficienti. Quindi il cambio è liscio e $J^r(M, N)$ è una varietà. È Hausdorff: i getti con $(x, y)$ diversi sono separati in $M \times N$, e i getti con lo stesso $(x, y)$ stanno in una carta. È di secondo numerabile, poiché una quantità numerabile di coppie di carte lo copre.

Vale $J^0(M, N) = M \times N$. Un 1-getto è una terna $(x, y, L)$ con un'applicazione lineare $L \colon T_xM \to T_yN$, e $\dim J^1(M, N) = m + n + mn$. In carte $j^r f$ consiste di derivate di $f$, quindi è un'applicazione liscia $M \to J^r(M, N)$.

## Il teorema di trasversalità dei getti

Il **teorema di trasversalità dei getti** afferma che una piccola perturbazione di $f$ rende $j^r f$ trasversale a una data sottovarietà.

::: theorem thm:trnv-jet (Teorema di trasversalità dei getti) {lean="none: Mathlib has jets of formal power series, and no manifold of jets"}
Sia $M$ una varietà compatta senza bordo, sia $r \geq 0$ e siano $Z_1, Z_2, \dots$ una quantità finita o numerabile di sottovarietà di $J^r(M, N)$, chiuse oppure no. Sia $f \colon M \to N$ liscia, $q \geq 0$ e $\delta > 0$. Esiste un'applicazione liscia $g$, omotopa a $f$ con un'omotopia liscia, con $d_q(f, g) < \delta$ e $j^r g \pitchfork Z_i$ per ogni $i$.

Se $Z$ è una sottovarietà e un sottoinsieme chiuso di $J^r(M, N)$, allora le applicazioni $g$ con $j^r g \pitchfork Z$ formano un insieme aperto nella topologia $C^{r+1}$.
:::

::: proof
*Piano.* I polinomi di grado $r$ possono cambiare le prime $r$ derivate in un punto in qualsiasi modo. Quindi spingiamo $f$ con polinomi, e la famiglia di tutti gli $r$-getti è una submersione.

*La famiglia.* Sia $N \subseteq \mathbb{R}^K$ chiuso come sottoinsieme, con la retrazione $\rho \colon U \to N$. Sia $j \colon M \to \mathbb{R}^a$ un embedding. Sia $\mathcal{P}$ lo spazio vettoriale delle applicazioni polinomiali $\mathbb{R}^a \to \mathbb{R}^K$ di grado al più $r$. Poiché $M$ è compatta, esiste una palla aperta $B$ intorno a $0$ in $\mathcal{P}$ tale che $f(x) + p(j(x)) \in U$ per ogni $x \in M$ e $p \in B$. Poni
$$ f_p = \rho \circ (f + p \circ j) \colon M \to N , \qquad G(x, p) = j^r f_p(x) . $$ {#eq:trnv-jet-family}

*L'applicazione $G \colon M \times B \to J^r(M, N)$ è una submersione.* Sia $\sigma \colon J^r(M, N) \to M$ l'applicazione che manda un getto in $x$ in $x$. Allora $\sigma(G(x, p)) = x$. Quindi basta che per $x$ fissato l'applicazione $p \mapsto G(x, p)$ sia una submersione sulla fibra $\sigma^{-1}(x)$. Questa applicazione è una composizione di due passi.

- Il primo passo manda $p$ nell'$r$-getto di $f + p \circ j$ in $x$. Poiché $dj_x$ è iniettiva, alcune $m$ coordinate di $j$ formano una carta di $M$ vicino a $x$. I polinomi in queste $m$ coordinate realizzano ogni polinomio di Taylor di grado al più $r$ in $x$. Quindi l'applicazione da $p$ all'$r$-getto di $p \circ j$ è lineare e suriettiva, e aggiungere $f$ la trasla e basta.
- Il secondo passo manda l'$r$-getto di un'applicazione $u$ a valori in $U$ nell'$r$-getto di $\rho \circ u$. In carte nelle quali $\rho$ è una proiezione lineare, dimentica alcuni coefficienti. Quindi è una submersione.

*Fine.* Poiché $G$ è una submersione, è trasversale a ogni $Z_i$. Per il @thm:trnv-parametric quasi ogni $p \in B$ dà $j^r f_p \pitchfork Z_i$ per tutti gli $i$. Per $p \to 0$ si ha $d_q(f_p, f) \to 0$, quindi possiamo prendere $g = f_p$ con un $p$ piccolo. L'omotopia è $f_{h(t)p}$ con il gradino $h$.

*L'insieme aperto.* Per il @thm:msrd-whitney pensiamo $J^r(M, N)$ come sottoinsieme chiuso di uno spazio euclideo. In carte di $M$ e $N$ l'applicazione $j^r g$ in questo spazio è una funzione liscia di $x$ e delle derivate di $g$ fino all'ordine $r$. Sugli insiemi compatti questa funzione e le sue prime derivate sono uniformemente continue, come dopo la @def:trnv-c1-topology. Quindi se $d_{r+1}(g, g')$ è piccolo, allora $d_1(j^r g, j^r g')$ è piccolo. Ora applica il @thm:trnv-stability alle applicazioni $M \to J^r(M, N)$.
:::

Per una $M$ non compatta, le applicazioni con $j^r g \pitchfork Z$ sono comunque un insieme [[residual-set|residuale]] e denso nella topologia forte [@hirsch1976, Capitolo 3].

::: check chk:trnv-jets
1. Trova $\dim J^2(\mathbb{R}^2, \mathbb{R})$ e nomina le coordinate.
2. Quale sottoinsieme di $J^2(\mathbb{R}, \mathbb{R})$ descrive i punti con $f' = f'' = 0$, e qual è la sua codimensione? Che cosa afferma il @thm:trnv-jet su questi punti per le funzioni sulla circonferenza?
3. Perché le spinte costanti $p$ non bastano nella dimostrazione per $r = 1$?
:::
