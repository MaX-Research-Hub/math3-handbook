---
title: Lunghezza
source: content/A9-lie-algebras/08-weyl-group/04-wgrp-length.md
source_hash: "680b0b6d"
translator: agent
reviewed_by: ""
---

Un elemento di $W$ è un prodotto di riflessioni semplici in molti modi. Quanto può essere breve un prodotto di questo tipo, e come lo vediamo senza cercare?

## Parole

Una parola è una successione finita $(i_1, \dots, i_k)$ di indici da $1$ a $\ell$. Il suo prodotto è $s_{i_1}s_{i_2}\cdots s_{i_k}$, e su un vettore agisce prima l'ultima lettera $s_{i_k}$. Per il @thm:wgrp-generated ogni $w \in W$ è il prodotto di una parola.

::: definition def:wgrp-length (Lunghezza)
La **lunghezza nel gruppo di Weyl** di $w \in W$ è il più piccolo $k$ tale che $w$ sia un prodotto di $k$ riflessioni semplici. Scriviamo $\ell(w)$. Una parola minima di $w$ è una parola con $\ell(w)$ lettere il cui prodotto è $w$.
:::

::: lean def:wgrp-length
:::

La lunghezza dipende dalla base. Abbiamo $\ell(w) = 0$ solo per $w = e$, e $\ell(w) = 1$ esattamente per le riflessioni semplici. La parola nell'ordine opposto dà $w^{-1}$, quindi $\ell(w^{-1}) = \ell(w)$.

Ogni riflessione ha determinante $-1$. Quindi $\det w = (-1)^k$ per ogni parola di $w$ con $k$ lettere, e le lunghezze di tutte le parole di $w$ hanno la stessa parità. La moltiplicazione per una riflessione semplice cambia $\ell$ al più di $1$ e cambia la parità. Quindi $\ell(ws_i)$ è $\ell(w) + 1$ oppure $\ell(w) - 1$.

La lunghezza è una distanza in un [[cayley-graph|grafo di Cayley]] (@def:cos-cayley-graph). Disegniamo un vertice per ogni elemento di $W$, e un segmento tra $w$ e $ws_i$ per ogni $i$. Allora $\ell(w)$ è il numero minimo di segmenti da $e$ a $w$ (@fig:wgrp-cayley-a2).

::: figure fig:wgrp-cayley-a2 {fig=a9-wgrp-cayley-a2 width=0.5}
Il grafo di Cayley di $W(A_2)$ è un esagono. Un segmento spesso pieno unisce $w$ e $ws_1$, e un segmento tratteggiato sottile unisce $w$ e $ws_2$. Gli elementi alle distanze $0$, $1$, $2$, $3$ da $e$ sono in numero $1$, $2$, $2$, $1$.
:::

## Radici che diventano negative

Per $w \in W$ sia
$$ \operatorname{Inv}(w) = \{\beta \in \Phi^+ : w\beta \in \Phi^-\} , \qquad n(w) = \lvert\operatorname{Inv}(w)\rvert . $$ {#eq:wgrp-inversions}
Per esempio $\operatorname{Inv}(s_i) = \{\alpha_i\}$, per il @lem:wgrp-simple-permutes. La @fig:wgrp-inversions mostra un insieme con due elementi.

::: figure fig:wgrp-inversions {fig=a9-wgrp-inversions width=1}
(a) Le radici positive di $A_2$. (b) Le loro immagini tramite $w = s_1s_2$. Le due radici disegnate con tratto spesso, $\alpha_2$ e $\alpha_1 + \alpha_2$, vanno in $-\alpha_1 - \alpha_2$ e $-\alpha_1$, quindi formano $\operatorname{Inv}(w)$. La terza radice $\alpha_1$ va in $\alpha_2$. La linea tratteggiata separa le radici positive dalle negative.
:::

Che cosa succede quando moltiplichiamo $w$ a destra per $s_i$? L'applicazione $s_i$ permuta le radici positive $\beta \neq \alpha_i$. Per una radice di questo tipo $ws_i(\beta) = w(s_i\beta)$, quindi $\beta \in \operatorname{Inv}(ws_i)$ esattamente quando $s_i\beta \in \operatorname{Inv}(w)$. Inoltre $ws_i(\alpha_i) = -w\alpha_i$, quindi $\alpha_i$ sta in esattamente uno dei due insiemi. Questo dà
$$ n(ws_i) = \begin{cases} n(w) + 1 & \text{se } w\alpha_i \in \Phi^+ , \\ n(w) - 1 & \text{se } w\alpha_i \in \Phi^- . \end{cases} $$ {#eq:wgrp-step}
Nel primo caso $\operatorname{Inv}(ws_i) = s_i\operatorname{Inv}(w) \cup \{\alpha_i\}$. Poiché $n(e) = 0$, un prodotto di $k$ riflessioni semplici ha $n(w) \leq k$. Quindi $n(w) \leq \ell(w)$.

## Cancellazione di lettere

::: lemma lem:wgrp-deletion (Condizione di cancellazione) {lean="none: Mathlib has Coxeter systems, but does not make the Weyl group of a root system one"}
Sia $w = s_{i_1}s_{i_2}\cdots s_{i_k}$.

1. Se $w\alpha_j \in \Phi^-$ per una radice semplice $\alpha_j$, allora $ws_j$ è il prodotto della parola $(i_1, \dots, i_k)$ con una lettera omessa.
2. Se $n(w) < k$, allora $w$ è il prodotto della parola $(i_1, \dots, i_k)$ con due lettere omesse. In particolare questo vale se la parola non è una parola minima di $w$.
:::

::: proof
1. Seguiamo la radice $\alpha_j$ attraverso la parola da destra a sinistra: poniamo $\beta_k = \alpha_j$ e $\beta_{a-1} = s_{i_a}\beta_a$ per $a = k, \dots, 1$. Allora $\beta_k$ è positiva e $\beta_0 = w\alpha_j$ è negativa. Quindi esiste $a$ tale che $\beta_a$ è positiva e $\beta_{a-1} = s_{i_a}\beta_a$ è negativa. Per il @lem:wgrp-simple-permutes questo accade solo quando $\beta_a = \alpha_{i_a}$. Sia $u = s_{i_{a+1}}\cdots s_{i_k}$. Allora $u\alpha_j = \beta_a = \alpha_{i_a}$, e il punto 3 della @prop:wgrp-finite dà $us_ju^{-1} = s_{i_a}$, quindi $s_{i_a}u = us_j$. Così
$$ ws_j = s_{i_1}\cdots s_{i_{a-1}}\, s_{i_a}u\, s_j = s_{i_1}\cdots s_{i_{a-1}}\, us_js_j = s_{i_1}\cdots s_{i_{a-1}}\, s_{i_{a+1}}\cdots s_{i_k} , $$ {#eq:wgrp-exchange}
che è la parola senza la sua lettera $i_a$.

2. Sia $w_b = s_{i_1}\cdots s_{i_b}$ per $0 \leq b \leq k$. Per l'@eq:wgrp-step il numero $n(w_b)$ cambia di $1$ a ogni passo. Parte da $0$ e finisce in $n(w) < k$, quindi non cresce a ogni passo. Esiste quindi $b$ con $w_{b-1}\alpha_{i_b} \in \Phi^-$. Per il punto 1, $w_b = w_{b-1}s_{i_b}$ è il prodotto di $(i_1, \dots, i_{b-1})$ con una lettera omessa. Aggiungiamo $i_{b+1}, \dots, i_k$: il prodotto è $w$, e due lettere mancano. Se la parola non è una parola minima, allora $n(w) \leq \ell(w) < k$.
:::

Il punto 1 si chiama proprietà di scambio. Possiamo scriverla come $w = s_{i_1}\cdots s_{i_{a-1}}s_{i_{a+1}}\cdots s_{i_k}s_j$. La nuova lettera $j$ in fondo sostituisce la lettera $i_a$ nella parola.

::: example ex:wgrp-shorten (Accorciare una parola)
In $A_2$ prendiamo la parola $s_2s_1s_2s_1$. Seguiamo $n$ con l'@eq:wgrp-step. Abbiamo $s_2(\alpha_1) = \alpha_1 + \alpha_2$ e $s_2s_1(\alpha_2) = s_2(\alpha_1 + \alpha_2) = \alpha_1$, quindi $n$ è $1$, $2$, $3$ dopo tre lettere. Poi $s_2s_1s_2(\alpha_1) = s_2s_1(\alpha_1 + \alpha_2) = s_2(\alpha_2) = -\alpha_2$ è negativa, quindi $b = 4$. Seguiamo $\alpha_1$ da destra: $\alpha_1 \mapsto \alpha_1 + \alpha_2 \mapsto \alpha_2 \mapsto -\alpha_2$. Il segno cambia alla prima lettera della parola, quindi $a = 1$. Omettiamo la prima e la quarta lettera e otteniamo $s_2s_1s_2s_1 = s_1s_2$.
:::

## La formula della lunghezza

::: proposition prop:wgrp-length-inversions (Lunghezza e inversioni) {lean="none: needs the Weyl group as a Coxeter system with its length, which Mathlib does not give for root systems"}
Sia $w \in W$.

1. $\ell(w) = n(w)$: la lunghezza è il numero delle radici positive che $w$ manda in radici negative.
2. $\ell(ws_i) = \ell(w) + 1$ se $w\alpha_i$ è positiva, e $\ell(ws_i) = \ell(w) - 1$ se $w\alpha_i$ è negativa.
3. Se $(i_1, \dots, i_k)$ è una parola minima di $w$, allora $\operatorname{Inv}(w)$ è formato dalle $k$ radici $s_{i_k}s_{i_{k-1}}\cdots s_{i_{a+1}}(\alpha_{i_a})$ con $1 \leq a \leq k$.
:::

::: proof
1. Sappiamo che $n(w) \leq \ell(w)$. Se $n(w) < \ell(w)$, allora il @lem:wgrp-deletion omette due lettere da una parola minima di $w$ e lascia il prodotto $w$. Questa è una contraddizione.

2. Questo è il punto 1 con l'@eq:wgrp-step.

3. Sia $w_b = s_{i_1}\cdots s_{i_b}$. Poiché $n(w) = k$, il numero $n(w_b)$ cresce a ciascuno dei $k$ passi. Quindi $\operatorname{Inv}(w_b) = s_{i_b}\operatorname{Inv}(w_{b-1}) \cup \{\alpha_{i_b}\}$ per $1 \leq b \leq k$. L'induzione su $b$ dà l'elenco per $w_b$, e $b = k$ è l'enunciato.
:::

Quindi $\ell(w) \leq N$ per ogni $w$. Per trovare una lunghezza non serve alcuna ricerca.

::: algorithm alg:wgrp-length (La lunghezza di un elemento)
Ingressi: una parola con prodotto $w$, e le radici positive tramite i loro coefficienti in $\Delta$. Uscita: $\ell(w)$.

1. Per ogni radice positiva $\beta$ applica le lettere della parola a $\beta$, partendo dall'ultima lettera.
2. Restituisci il numero delle $\beta$ la cui immagine ha un coefficiente negativo.
:::

```go file=examples/A9/weyl/weyl.go region=length
for _, b := range pos {
    if Negative(Apply(a, word, b)) {
        n++
    }
}
```

In $A_n$ la formula riguarda le permutazioni. Le radici positive sono $\varepsilon_i - \varepsilon_j$ con $i < j$, e $w(\varepsilon_i - \varepsilon_j) = \varepsilon_{w(i)} - \varepsilon_{w(j)}$. Quindi $\ell(w)$ è il numero delle coppie $i < j$ con $w(i) > w(j)$, le inversioni della permutazione. Per la permutazione $3142$ le coppie di valori in ordine sbagliato sono $31$, $32$ e $42$, quindi la lunghezza è $3$.

La @fig:wgrp-length-a3 mostra i numeri $1, 3, 5, 6, 5, 3, 1$ degli elementi di ciascuna lunghezza in $W(A_3)$. Per contarli in un altro tipo, eseguiamo l'@alg:wgrp-orbit dal punto con $p_j = 1$ per ogni $j$. La sezione successiva mostra che questa orbita ha un punto per ogni elemento di $W$. Il numero di passi fino al punto $wv$ è $\ell(w)$.

::: figure fig:wgrp-length-a3 {fig=a9-wgrp-length-a3 width=1}
I $24$ elementi di $W(A_3) = S_4$ in righe per lunghezza, ciascuno scritto come l'elenco $w(1)w(2)w(3)w(4)$. La lunghezza è a sinistra, e il numero di elementi di questa lunghezza è a destra. Le $36$ linee uniscono $w$ e $ws_i$, che scambia due posizioni vicine dell'elenco.
:::

::: check chk:wgrp-length
1. Trova la lunghezza di $s_1s_2s_1s_2s_1$ in $W(B_2)$ e in $W(A_2)$.
2. La permutazione $w = 4231$ è una trasposizione in $S_4$. Qual è la sua lunghezza?
3. Sia $\ell(w) = 5$ e $w\alpha_1 \in \Phi^-$. Quanto valgono $\ell(ws_1)$ e $\ell(w^{-1})$? L'elemento $w$ ha una parola minima che termina con $s_1$?
:::
