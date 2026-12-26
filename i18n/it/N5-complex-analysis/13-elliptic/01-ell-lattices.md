---
title: Reticoli e periodi
source: content/N5-complex-analysis/13-elliptic/01-ell-lattices.md
source_hash: "66ff90d2"
translator: agent
reviewed_by: ""
---

Una funzione $f$ su $\mathbb{C}$ ha il periodo $\omega$ se $f(z + \omega) = f(z)$ per ogni $z$. La funzione esponenziale ha periodo $2\pi i$, e tutti i suoi periodi sono i multipli $2\pi i n$.

## Reticoli

::: definition def:ell-lattice (Reticolo)
Siano $\omega_1, \omega_2 \in \mathbb{C}$ linearmente indipendenti su $\mathbb{R}$, cioè $\omega_1 \ne 0$ e $\omega_2 / \omega_1 \notin \mathbb{R}$. Il **reticolo** generato da $\omega_1$ e $\omega_2$ è l'insieme
$$ \Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2 = \{ m \omega_1 + n \omega_2 : m, n \in \mathbb{Z} \} . $$ {#eq:ell-lattice}
La coppia $(\omega_1, \omega_2)$ è una base di $\Lambda$.
:::

::: lean def:ell-lattice
:::

Un reticolo è un sottogruppo del gruppo additivo $\mathbb{C}$. La condizione su $\omega_2 / \omega_1$ esclude insiemi come $\mathbb{Z} + \mathbb{Z} \sqrt2$, i cui punti stanno sulla retta reale e si avvicinano arbitrariamente a $0$. Scriviamo
$$ A = |\operatorname{Im}(\bar\omega_1 \omega_2)| , \qquad h = \frac{A}{\max(|\omega_1|, |\omega_2|)} . $$ {#eq:ell-height}
Il numero $A$ è l'area del parallelogramma di lati $\omega_1$ e $\omega_2$, e $A > 0$ per l'indipendenza.

::: lemma lem:ell-lattice-bound (I punti di un reticolo restano distanti)
Per tutti gli interi $m, n$,
$$ |m \omega_1 + n \omega_2| \ge h \max(|m|, |n|) . $$ {#eq:ell-lattice-bound}
In particolare, un insieme limitato contiene solo un numero finito di punti di $\Lambda$, e $|\omega| \ge h$ per $\omega \in \Lambda \setminus \{ 0 \}$.
:::

::: proof
La distanza di $m \omega_1 + n \omega_2$ dalla retta $\mathbb{R} \omega_1$ è l'altezza di un parallelogramma di base $|\omega_1|$ e area $|n| A$, quindi vale $|n| A / |\omega_1|$. Allo stesso modo la distanza dalla retta $\mathbb{R} \omega_2$ è $|m| A / |\omega_2|$. Il modulo di un punto è almeno la sua distanza da qualsiasi retta per $0$, dunque $|m \omega_1 + n \omega_2| \ge \max(|n| A / |\omega_1|, |m| A / |\omega_2|) \ge h \max(|m|, |n|)$. Un disco di raggio $R$ può contenere $m \omega_1 + n \omega_2$ solo se $\max(|m|, |n|) \le R / h$, e questo ammette solo un numero finito di coppie.
:::

::: lean lem:ell-lattice-bound
:::

Basi diverse possono generare lo stesso reticolo. La coppia $(\omega_1 + \omega_2, \omega_2)$ genera lo stesso reticolo di $(\omega_1, \omega_2)$, mentre $(2\omega_1, \omega_2)$ ne genera uno più piccolo. La @sec:ell-modular descrive tutte le basi di un reticolo.

I reticoli sono gli unici insiemi di periodi in due direzioni. Sia $f$ una funzione meromorfa non costante su $\mathbb{C}$. I suoi periodi formano un sottogruppo di $\mathbb{C}$, e questo sottogruppo è discreto. Se dei periodi $\omega_k \ne 0$ tendessero a $0$, allora $f(z_0 + \omega_k) = f(z_0)$ in un punto $z_0$ dove $f$ è olomorfa, e $f$ sarebbe costante per il teorema d'identità (@thm:cif-identity). Un sottogruppo discreto di $\mathbb{C}$ è $\{ 0 \}$, un gruppo $\mathbb{Z} \omega$ oppure un reticolo. L'@exr:ell-period-group chiede la dimostrazione.

## Funzioni ellittiche

::: definition def:ell-elliptic-function (Funzione ellittica)
Sia $\Lambda$ un reticolo. Una **funzione ellittica** per $\Lambda$ è una funzione meromorfa $f$ su $\mathbb{C}$ tale che $f(z + \omega) = f(z)$ per ogni $z \in \mathbb{C}$ e ogni $\omega \in \Lambda$.
:::

::: lean def:ell-elliptic-function
:::

Basta verificare i due periodi $\omega_1$ e $\omega_2$ di una base, poiché ogni punto del reticolo è una somma di questi e dei loro opposti. Somme, prodotti e quozienti di funzioni ellittiche per $\Lambda$ sono ellittiche per $\Lambda$, purché il denominatore non sia la funzione nulla. Le funzioni ellittiche per $\Lambda$ formano quindi un campo, che contiene le costanti. La derivata di una funzione ellittica è ellittica: deriva l'identità $f(z + \omega) = f(z)$. Il nome funzione ellittica si usa anche per una [funzione doppiamente periodica]{.idx} nello stesso senso.

Un cambio di scala trasporta le funzioni ellittiche da un reticolo a un altro. Se $f$ è ellittica per $\Lambda$ e $c \ne 0$, allora $g(z) = f(z / c)$ è ellittica per il reticolo $c \Lambda$, poiché $g(z + c \omega) = f(z/c + \omega) = g(z)$.

Finora non conosciamo nessuna funzione ellittica non costante. La @sec:ell-liouville mostra che una funzione di questo tipo deve avere poli, e la @sec:ell-weierstrass-p ne costruisce una con un polo doppio in ogni punto del reticolo.

## Parallelogrammi fondamentali

::: definition def:ell-fundamental-parallelogram (Parallelogramma fondamentale)
Sia $(\omega_1, \omega_2)$ una base di $\Lambda$ e sia $a \in \mathbb{C}$. Il **parallelogramma fondamentale** con vertice $a$ è
$$ P_a = \{ a + s \omega_1 + t \omega_2 : 0 \le s < 1 , \ 0 \le t < 1 \} . $$ {#eq:ell-parallelogram}
:::

::: lean def:ell-fundamental-parallelogram
:::

La @fig:ell-opening mostra $P_0$ per un reticolo con una base obliqua. Ogni punto $z$ del piano si può scrivere come $z = a + s \omega_1 + t \omega_2$ con $s, t$ reali, poiché $\omega_1$ e $\omega_2$ formano una base di $\mathbb{C}$ su $\mathbb{R}$. Con $m = \lfloor s \rfloor$ e $n = \lfloor t \rfloor$, il punto $z - m \omega_1 - n \omega_2$ appartiene a $P_a$. È l'unico punto di $P_a$ che differisce da $z$ di un punto del reticolo, poiché due punti di $P_a$ differiscono di $s \omega_1 + t \omega_2$ con $|s|, |t| < 1$. Le traslazioni $P_a + \omega$, $\omega \in \Lambda$, ricoprono quindi il piano senza sovrapposizioni.

Una funzione ellittica è dunque determinata dai suoi valori su un parallelogramma fondamentale. I suoi valori sulla chiusura $\bar P_a$ sono i valori su $P_a$, poiché un punto del bordo di $\bar P_a$ che non sta in $P_a$ differisce da un punto di $P_a$ di un periodo.

## Il toro

Due punti $z, w \in \mathbb{C}$ sono congrui modulo $\Lambda$, e si scrive $z \equiv w$, se $z - w \in \Lambda$. Questa è una relazione di equivalenza, poiché $\Lambda$ è un gruppo.

::: definition def:ell-torus (Toro complesso)
Il **toro complesso** del reticolo $\Lambda$ è l'insieme $\mathbb{C} / \Lambda$ delle classi di congruenza $[z] = z + \Lambda$. Vi mettiamo la metrica $d([z], [w]) = \min_{\omega \in \Lambda} |z - w - \omega|$.
:::

::: lean def:ell-torus
:::

Il minimo esiste, perché per il @lem:ell-lattice-bound solo un numero finito di $\omega$ sta vicino a $z - w$. Ogni classe incontra $P_a$ in esattamente un punto, quindi il toro è il parallelogramma chiuso $\bar P_a$ con i lati opposti identificati. Il lato inferiore viene incollato al lato superiore mediante la traslazione di $\omega_2$, e il lato sinistro a quello destro mediante la traslazione di $\omega_1$. La @fig:ell-torus mostra l'incollaggio e la superficie che se ne ottiene.

::: figure fig:ell-torus {fig=n5-ell-torus width=1}
A sinistra: un parallelogramma fondamentale con i lati contrassegnati da frecce uguali identificati. A destra: la superficie che si ottiene incollandoli. Il lato inferiore diventa la circonferenza esterna, il lato sinistro diventa una circonferenza piccola attorno al tubo e i quattro vertici diventano un solo punto.
:::

La proiezione $z \mapsto [z]$ è continua e manda l'insieme compatto $\bar P_a$ sul toro, quindi il toro è compatto. Una funzione ellittica $f$ per $\Lambda$ definisce una funzione $[z] \mapsto f(z)$ sul toro, a valori in $\mathbb{C} \cup \{ \infty \}$. Intorno a ogni punto la proiezione è una biiezione da un piccolo disco a un intorno nel toro. Per mezzo di questi dischi il toro diventa una superficie di Riemann, e le funzioni ellittiche per $\Lambda$ sono le funzioni meromorfe su questa superficie.

L'aritmetica del toro viene da $\mathbb{C}$. La somma $[z] + [w] = [z + w]$ non dipende dalla scelta dei punti nelle classi, quindi $\mathbb{C} / \Lambda$ è un gruppo abeliano. La @sec:ell-curves ritrova questa legge di gruppo su una cubica.

::: check chk:ell-lattices
(a) Il reticolo $\mathbb{Z} (1 + i) + \mathbb{Z} (1 - i)$ è uguale al reticolo $\mathbb{Z} + \mathbb{Z} i$? (b) Calcola l'area $A$ e il numero $h$ dell'@eq:ell-height per la base $\omega_1 = 2$, $\omega_2 = 1 + 3i$. (c) Quale punto di $P_0$ per la base $1, i$ è congruente a $\frac52 - \frac{7}{3} i$?
:::
