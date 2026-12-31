---
title: Variabili aleatorie discrete
source: content/P1-probability/03-random-variables/04-rv-discrete.md
source_hash: "9b140dca"
translator: agent
reviewed_by: ""
---

Il numero di teste in tre lanci assume quattro valori, e quattro numeri descrivono la sua distribuzione. Il lancio $T$ della prima testa assume infiniti valori $1, 2, 3, \ldots$, ma si possono elencare, e l'elenco delle probabilità $(1 - p)^{n-1} p$ descrive la distribuzione di $T$. In tutti e due i casi ogni probabilità $\mathbb{P}(X \in B)$ è una somma sui valori in $B$. Questa sezione rende precisa l'idea.

## Funzioni di massa

::: definition def:rv-discrete (Variabile aleatoria discreta)
Una variabile aleatoria $X$ è una **variabile aleatoria discreta** quando esiste un insieme numerabile $S \subseteq \mathbb{R}$ con $\mathbb{P}(X \in S) = 1$.
:::

::: lean def:rv-discrete
:::

L'insieme $S$ può essere finito o infinito numerabile. Un insieme numerabile è un boreliano, poiché è un'unione numerabile di punti e ogni punto $\{x\} = [x, x]$ è un intervallo chiuso. Quindi $\mathbb{P}(X \in S)$ ha un significato.

::: definition def:pmf (Funzione di massa)
La **funzione di massa** (o pmf, dall'inglese) di una variabile aleatoria $X$ è la funzione $p_X : \mathbb{R} \to [0, 1]$ con $p_X(x) = \mathbb{P}(X = x)$.
:::

::: lean def:pmf
:::

Per la parte 4 del @thm:cdf-properties, $p_X(x)$ è il salto di $F_X$ in $x$. Il risultato successivo afferma che per una variabile aleatoria discreta la funzione di massa determina tutte le probabilità.

::: proposition prop:pmf-sums-to-one (La somma di una funzione di massa è uno)
Sia $X$ una variabile aleatoria discreta con $\mathbb{P}(X \in S) = 1$ per un insieme numerabile $S$. Allora $p_X(x) = 0$ per $x \notin S$,
$$ \sum_{x \in S} p_X(x) = 1, \qquad \text{e} \qquad \mathbb{P}(X \in B) = \sum_{x \in B \cap S} p_X(x) \quad \text{per ogni boreliano } B . $$
Viceversa, sia $S$ un insieme numerabile e $p : S \to [0, 1]$ una funzione con $\sum_{x \in S} p(x) = 1$. Allora esiste una variabile aleatoria discreta $X$ tale che $p_X(x) = p(x)$ per ogni $x \in S$.
:::

::: proof
Per $x \notin S$, l'evento $\{X = x\}$ è contenuto in $\{X \notin S\}$, che ha probabilità 0. Quindi $p_X(x) = 0$.

Sia $B$ un boreliano. L'insieme $B \cap S$ è numerabile, e l'evento $\{X \in B \cap S\}$ è l'unione disgiunta degli eventi $\{X = x\}$ per $x \in B \cap S$. L'additività numerabile dà $\mathbb{P}(X \in B \cap S) = \sum_{x \in B \cap S} p_X(x)$. I termini sono non negativi, quindi la somma non dipende dall'ordine dei termini (N1, Capitolo 4). Inoltre $\mathbb{P}(X \in B \setminus S) \le \mathbb{P}(X \notin S) = 0$, quindi $\mathbb{P}(X \in B) = \mathbb{P}(X \in B \cap S)$. Con $B = \mathbb{R}$ ottieni $\sum_{x \in S} p_X(x) = \mathbb{P}(X \in S) = 1$.

Per il viceversa, la @def:discrete-probability-space del Capitolo 1 dà uno spazio di probabilità $(S, \mathcal{P}(S), \mathbb{P})$ con $\mathbb{P}(\{x\}) = p(x)$. Su questo spazio, sia $X(\omega) = \omega$. Ogni funzione su uno spazio numerabile con tutti i sottoinsiemi come eventi è una variabile aleatoria, $\mathbb{P}(X \in S) = 1$, e $\mathbb{P}(X = x) = \mathbb{P}(\{x\}) = p(x)$.
:::

::: lean prop:pmf-sums-to-one
:::

La funzione di ripartizione di una variabile aleatoria discreta è una somma di salti:
$$ F_X(x) = \sum_{s \in S, \, s \le x} p_X(s) . $$
Quando i valori si possono elencare in ordine crescente, come per il dado, $F_X$ è a gradini, come nella @fig:rv-cdf-discrete.

## Esempi

La maggior parte delle distribuzioni discrete di questo corso deriva da monete e dadi. Il Capitolo 5 le studia in dettaglio. Ecco quattro distribuzioni, a cui diamo un nome ora e che incontreremo ancora spesso.

::: example ex:rv-pmf-examples (Quattro distribuzioni discrete)
1. Un solo lancio con probabilità $p$ di testa, con $X = 1$ per testa e $X = 0$ per croce: $p_X(1) = p$ e $p_X(0) = 1 - p$. Questa è la distribuzione di Bernoulli con parametro $p$.
2. Il numero $X$ di teste in $n$ lanci indipendenti, ognuno con probabilità $p$ di testa. Ogni sequenza con $k$ teste ha probabilità $p^k (1 - p)^{n-k}$, e di queste sequenze ce ne sono $\binom{n}{k}$, quindi
$$ p_X(k) = \binom{n}{k} p^k (1 - p)^{n-k}, \qquad k = 0, 1, \ldots, n . $$
La formula del binomio dà $\sum_k p_X(k) = (p + (1 - p))^n = 1$. Questa è la distribuzione binomiale. La @fig:rv-pmf-bars (a) la mostra per $n = 4$ e $p = \frac12$.
3. Il lancio $T$ della prima testa, con $p_T(n) = (1 - p)^{n-1} p$ per $n \ge 1$. La serie geometrica dà $\sum_{n \ge 1} (1 - p)^{n-1} p = \frac{p}{1 - (1 - p)} = 1$. Questa è la distribuzione geometrica. La @fig:rv-pmf-bars (b) la mostra per $p = \frac12$.
4. Per $\lambda > 0$, la funzione $p(k) = e^{-\lambda} \frac{\lambda^k}{k!}$ su $\{0, 1, 2, \ldots\}$ è una funzione di massa, perché $\sum_k \frac{\lambda^k}{k!} = e^{\lambda}$. Questa è la distribuzione di Poisson. Conta eventi rari, come errori di battitura su una pagina, e il Capitolo 5 spiega perché.
:::

::: figure fig:rv-pmf-bars {fig=p1-pmf-bars width=1.0}
Due funzioni di massa disegnate a barre. (a) Il numero di teste in quattro lanci di una moneta equilibrata, con $p(k) = \binom{4}{k} / 16$. (b) Il lancio della prima testa con una moneta equilibrata, con $p(n) = 2^{-n}$: infinite barre, ognuna alta metà della precedente, con altezza totale 1.
:::

Una variabile aleatoria discreta può avere un insieme denso di valori. Elenca i numeri razionali di $[0, 1]$ come $q_1, q_2, q_3, \ldots$ e supponi che $X$ assuma il valore $q_n$ con probabilità $2^{-n}$. Allora $X$ è discreta, e la sua funzione di ripartizione salta in ogni numero razionale di $[0, 1]$. Allora $F_X$ non è costante su nessun intervallo contenuto in $[0, 1]$, per quanto piccolo. Quindi «discreta» significa un insieme numerabile di valori, non valori distanti tra loro.

Il punto uniforme di $[0, 1]$ non è discreto. Ogni valore ha probabilità 0, quindi per ogni insieme numerabile $S$, l'additività numerabile dà $\mathbb{P}(X \in S) = \sum_{x \in S} 0 = 0$, non 1. Il tempo di attesa $W$ al semaforo della @sec:rv-distribution-functions non è discreto neanche lui: assume il valore 0 con probabilità $\frac13$, e il resto della sua probabilità è distribuito su $(0, 2]$ senza altri salti.

::: example ex:rv-two-dice-pmf (Un esempio svolto: funzioni di dadi)
Lancia due dadi. Trova la funzione di massa della differenza $D = \lvert X_1 - X_2 \rvert$, e la probabilità che $D$ sia almeno 3.

Il valore $D = 0$ deriva dalle sei coppie $(k, k)$. Per $d = 1, \ldots, 5$, le coppie con $X_1 - X_2 = d$ sono $(d + 1, 1), \ldots, (6, 6 - d)$, che formano $6 - d$ coppie, e le coppie con $X_2 - X_1 = d$ danno altre $6 - d$ coppie. Quindi
$$ p_D(0) = \frac{6}{36}, \qquad p_D(d) = \frac{2(6 - d)}{36} \quad (d = 1, \ldots, 5) . $$
La somma è $\frac{6 + 10 + 8 + 6 + 4 + 2}{36} = 1$. Per la @prop:pmf-sums-to-one, $\mathbb{P}(D \ge 3) = p_D(3) + p_D(4) + p_D(5) = \frac{6 + 4 + 2}{36} = \frac13$.
:::

::: pitfall pit:rv-pmf-cdf (Una funzione di massa non è una funzione di ripartizione)
La funzione di massa $p_X(x) = \mathbb{P}(X = x)$ e la funzione di ripartizione $F_X(x) = \mathbb{P}(X \le x)$ sono funzioni diverse. La funzione di massa di un dado è $\frac16$ in ognuno dei valori da 1 a 6, e $F_X(3) = \frac12$, non $\frac16$. Inoltre, una funzione di massa è zero in tutti i punti, tranne al più un insieme numerabile. Per una variabile aleatoria non discreta, come il punto uniforme, la funzione di massa è zero ovunque e non ti dice niente.
:::

::: check chk:rv-discrete
1. Trova la costante $c$ per cui $p(k) = c \cdot 3^{-k}$, $k = 0, 1, 2, \ldots$, è una funzione di massa, e trova $\mathbb{P}(X \ge 2)$ per una variabile aleatoria con questa funzione di massa.
2. Per il numero $X$ di teste in quattro lanci di una moneta equilibrata, trova $\mathbb{P}(X \text{ è pari})$.
3. La variabile aleatoria $\max(X, \frac12)$ è discreta quando $X$ è uniforme in $[0, 1]$? E $\lfloor 10 X \rfloor$?
:::
