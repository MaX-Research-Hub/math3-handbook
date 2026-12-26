---
title: Dove i teoremi si fermano
source: content/A9-lie-algebras/03-nilpotent-solvable/06-nsol-limits.md
source_hash: "8b67ea29"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che nessuna delle proprietà di $\mathbb{C}$ usate nella @sec:nsol-lie può essere eliminata, e che il teorema di Engel richiede una condizione su ogni elemento, non su una base.

Sia $k$ un campo di caratteristica $p > 0$. Numeriamo la base di $V = k^p$ come $e_0, e_1, \dots, e_{p-1}$ e leggiamo gli indici modulo $p$. Sia $x$ lo scorrimento ciclico e $y$ l'applicazione diagonale

$$
x e_i = e_{i+1}, \qquad y e_i = i\, e_i \qquad (i = 0, 1, \dots, p - 1).
$$

Per $p = 3$, con le colonne che danno le immagini di $e_0, e_1, e_2$,

$$
x = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad y = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \qquad yx - xy = \begin{pmatrix} 0 & 0 & -2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}.
$$

Su $\mathbb{Q}$ l'elemento nell'angolo è $-2$. Modulo $3$ è $1$, e allora $[y, x] = x$ (@fig:nsol-char-p).

::: figure fig:nsol-char-p {fig=a9-nsol-char-p width=0.9}
Le applicazioni $x$ e $y$ per $p = 3$ sulla base $e_0, e_1, e_2$, disposte su una circonferenza. Le frecce di $x$ compiono un giro completo attorno alla circonferenza, e $y$ moltiplica $e_i$ per $i$. La parentesi $[y, x]$ manda $e_i$ in $(i + 1 - i)e_{i+1}$ per $i = 0, 1$, ed $e_2$ in $(0 - 2)e_0 = e_0$, poiché $-2 = 1$ modulo $3$. Quindi $[y, x] = x$.
:::

::: proposition prop:nsol-char-p (Un'algebra risolubile senza autovettore comune) {lean="none: an explicit example in characteristic p; Mathlib has no such example"}
Sia $k$ un campo di caratteristica $p > 0$ e siano $x$ e $y$ le applicazioni definite sopra su $V = k^p$. Allora $[y, x] = x$, quindi il sottospazio $L$ generato da $x$ e $y$ è una sottoalgebra risolubile di $\mathfrak{gl}(V)$ di dimensione $2$. Ma $x$ e $y$ non hanno un autovettore comune.
:::

::: proof
Per $i = 0, \dots, p - 2$, $[y, x] e_i = y e_{i+1} - x(i e_i) = (i + 1) e_{i+1} - i e_{i+1} = e_{i+1}$. Per $i = p - 1$, $[y, x] e_{p-1} = y e_0 - (p - 1) e_0 = (1 - p) e_0 = e_0$, poiché $p = 0$ in $k$. Quindi $[y, x] e_i = x e_i$ per ogni $i$, e $[y, x] = x$. Allora $[L, L] = kx$ e $[kx, kx] = 0$, quindi $L$ è risolubile. Le applicazioni $x$ e $y$ sono indipendenti, poiché $y$ è diagonale e $x$ no.

Gli autovalori $0, 1, \dots, p - 1$ di $y$ sono elementi distinti di $k$. Quindi ogni autovettore di $y$ è un multiplo non nullo di un $e_i$. Ma $x e_i = e_{i+1}$ non è un multiplo di $e_i$, poiché $p \ge 2$. Quindi nessun autovettore di $y$ è un autovettore di $x$.
:::

La dimostrazione del @thm:nsol-lie si interrompe nel lemma. Qui $K = [L, L] = kx$. Poiché $x^p = 1$, $x$ ha polinomio caratteristico $t^p - 1 = (t - 1)^p$, e i suoi autovettori sono i multipli di $u = e_0 + e_1 + \dots + e_{p-1}$. Quindi $W = ku$. Ma $yu = e_1 + 2e_2 + \dots + (p - 1)e_{p-1}$ non sta in $W$. Nella dimostrazione del @lem:nsol-invariance, con $w = u$ e $y$ nel ruolo di $x$, i vettori $u, yu, \dots, y^{p-1}u$ generano $V$. Quindi $m = p$, e $m\lambda([x, y]) = p \cdot (-1) = 0$ in $k$ non dà informazioni.

La funzione Go `CommonEigenvectorsMod` prova tutte le rette per l'origine di $\mathbb{F}_p^p$ per $p = 2, 3, 5, 7$. Trova $p$ rette di autovettori di $y$, una di $x$, e nessuna comune.

Su $\mathbb{R}$ gli autovalori possono non esistere. I multipli reali della rotazione $J$ di un quarto di giro

$$
L = \mathbb{R} J, \qquad J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix},
$$

formano una sottoalgebra abeliana, quindi risolubile, di $\mathfrak{gl}_2(\mathbb{R})$. Il polinomio caratteristico di $J$ è $t^2 + 1$, senza radici reali, quindi $L$ non ha un autovettore comune in $\mathbb{R}^2$. Su $\mathbb{C}$, $J$ ha gli autovettori $(1, -i)$ e $(1, i)$.

::: example ex:nsol-sl2-nilpotent-basis (Una base di matrici nilpotenti)
Sia $k$ di caratteristica diversa da $2$. In $\mathfrak{sl}_2$ prendiamo

$$
e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}, \qquad h + e - f = \begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

Ciascuna ha quadrato $0$: per la terza, il prodotto ha elementi $1 - 1$, $1 - 1$, $-1 + 1$ e $-1 + 1$. Le tre sono indipendenti, poiché $h = (h + e - f) - e + f$, quindi formano una base di $\mathfrak{sl}_2$. Ciascuna è un elemento ad-nilpotente per il @lem:nsol-ad-of-nilpotent. Eppure $\mathfrak{sl}_2$ non è nilpotente, e nemmeno risolubile, per l'@ex:nsol-solvable-examples. L'elemento $h$ non è ad-nilpotente: $\operatorname{ad} h$ ha autovalori $2$, $0$ e $-2$, con autovettori $e$, $h$ e $f$.
:::

::: check chk:nsol-limits
1. Per $p = 2$, scrivi $x$ e $y$ e verifica che $[y, x] = x$ su $\mathbb{F}_2$.
2. L'algebra $\mathbb{R}J$ ha un autovettore comune in $\mathbb{R}^2$ se le aggiungi la matrice identità?
3. $e + f$ è una matrice nilpotente? È un elemento ad-nilpotente di $\mathfrak{sl}_2(\mathbb{C})$?
:::
