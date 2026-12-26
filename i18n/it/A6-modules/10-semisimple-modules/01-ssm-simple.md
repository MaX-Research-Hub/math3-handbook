---
title: Moduli semplici
source: content/A6-modules/10-semisimple-modules/01-ssm-simple.md
source_hash: "af8c8b8e"
translator: agent
reviewed_by: ""
---

## La definizione

Il Capitolo 9 ha usato i moduli semplici come fattori di una serie di composizione (@def:flen-composition-series). Qui sono l'argomento principale. Sono i moduli che non hanno parti più piccole, come i numeri primi sono gli interi che non hanno fattori più piccoli.

::: definition def:ssm-simple-module (Modulo semplice)
Un $R$-modulo sinistro $S$ è un **modulo semplice** quando $S \neq 0$ e i suoi unici sottomoduli sono $0$ e $S$.
:::

::: lean def:ssm-simple-module
:::

Un modulo semplice è generato da ciascuno dei suoi elementi non nulli. Se $s \in S$ e $s \neq 0$, allora $Rs$ è un sottomodulo che contiene $s = 1s$, quindi $Rs = S$. In particolare un modulo semplice è ciclico. Il risultato successivo determina tutti i moduli ciclici che sono semplici.

::: proposition prop:ssm-simple-cyclic (I moduli semplici sono quozienti dell'anello)
Un $R$-modulo sinistro $S$ è semplice esattamente quando $S \cong R/\mathfrak{m}$ per un ideale sinistro massimale $\mathfrak{m}$ di $R$. Se $S$ è semplice e $s \neq 0$ in $S$, allora $\operatorname{Ann}(s) = \{ r \in R : rs = 0 \}$ è un ideale di questo tipo, e $r \mapsto rs$ dà $R/\operatorname{Ann}(s) \cong S$.
:::

::: proof
Per un ideale sinistro $I$, i sottomoduli di $R/I$ sono gli $L/I$ con $L$ ideale sinistro e $I \subseteq L \subseteq R$, per la corrispondenza del @thm:modh-isomorphism-theorems. Quindi $R/I$ è semplice esattamente quando $I \neq R$ e nessun ideale sinistro sta strettamente tra $I$ e $R$, cioè quando $I$ è un ideale sinistro massimale.

Sia $S$ semplice e $s \neq 0$. L'applicazione $R \to S$, $r \mapsto rs$, è $R$-lineare e la sua immagine $Rs$ è $S$. Il suo nucleo è $\operatorname{Ann}(s)$. Quindi $R/\operatorname{Ann}(s) \cong S$, e $\operatorname{Ann}(s)$ è un ideale sinistro massimale per il primo capoverso.
:::

::: lean prop:ssm-simple-cyclic
:::

## Interi, polinomi e matrici

Su $\mathbb{Z}$ gli ideali massimali sono i $(p)$ con $p$ primo. Quindi i moduli semplici su $\mathbb{Z}$ sono i gruppi $\mathbb{Z}/p$, i gruppi di ordine primo. Su un campo $k$, gli ideali massimali di $k[x]$ sono i $(p)$ con $p$ irriducibile (@prop:ufd-pid-irreducible-maximal). Quindi i moduli semplici su $k[x]$ sono i $k[x]/(p)$ con $p$ monico e irriducibile, di dimensione $\deg p$ su $k$. Per $k = \mathbb{C}$ sono le rette $\mathbb{C}[x]/(x - \lambda)$, su cui $x$ agisce come $\lambda$. Per $k = \mathbb{R}$ esistono anche i piani $\mathbb{R}[x]/(x^2 + bx + c)$ con $b^2 < 4c$. Su $\mathbb{R}[x]/(x^2 + 1)$, con la base $1, x$, la variabile agisce come la rotazione di un angolo retto, e nessuna retta è invariante.

Un modulo su un anello non commutativo può essere semplice e avere dimensione maggiore di $1$ su un anello a divisione. Sia $D$ un anello a divisione e $R = M_n(D)$. Il modulo delle colonne $D^n$ è un $R$-modulo sinistro con il prodotto di una matrice per una colonna.

::: proposition prop:ssm-matrix-simple (Le colonne di un anello di matrici) {lean="none: this library has not stated that the column module is simple"}
Sia $D$ un anello a divisione e $n \geq 1$.

1. Il modulo delle colonne $D^n$ è un $M_n(D)$-modulo sinistro semplice.
2. Ogni $M_n(D)$-modulo sinistro semplice è isomorfo a $D^n$.
:::

::: proof
1. Sia $v \neq 0$ e $w$ una colonna. Almeno una componente $v_j$ non è $0$. Sia $A$ la matrice con $j$-esima colonna $w v_j^{-1}$ e tutte le altre colonne nulle. Allora $Av = w v_j^{-1} v_j = w$. Quindi $M_n(D) v = D^n$ per ogni $v \neq 0$. Un sottomodulo non nullo contiene qualche $v \neq 0$, quindi è $D^n$.

2. Sia $C_j$ l'insieme delle matrici in cui può essere non nulla solo la $j$-esima colonna. Ciascun $C_j$ è un ideale sinistro, l'applicazione $A \mapsto A e_j$ è un isomorfismo $C_j \cong D^n$, e $M_n(D) = C_1 \oplus \dots \oplus C_n$. Sia $S$ semplice e $s \neq 0$. L'applicazione $r \mapsto rs$ è suriettiva su $S$, quindi è non nulla su qualche $C_j$. Il suo nucleo su $C_j$ è un sottomodulo del modulo semplice $C_j$ diverso da $C_j$, quindi è $0$. La sua immagine è un sottomodulo non nullo di $S$, quindi è $S$. Dunque $S \cong C_j \cong D^n$.
:::

Per la @prop:ssm-simple-cyclic, $D^n \cong M_n(D)/\mathfrak{m}$ per un ideale sinistro massimale. Con $s = e_1$, l'ideale $\mathfrak{m} = \operatorname{Ann}(e_1)$ è formato dalle matrici la cui prima colonna è $0$. Per $n \geq 2$ questo ideale sinistro massimale non è un ideale bilatero, poiché $E_{1n}$ gli appartiene ma $E_{1n} E_{n1} = E_{11}$ no. Il Capitolo 11 mostra che $M_n(D)$ non ha ideali bilateri diversi da $0$ e da se stesso.

Per un'algebra $R$ di dimensione finita su un campo $k$, ogni modulo semplice è un quoziente $R/\mathfrak{m}$, quindi la sua dimensione è al più $\dim_k R$. Prendiamo $R = T_2(k)$, le matrici $2 \times 2$ triangolari superiori, e sia $N = kE_{12}$, un ideale bilatero con $N^2 = 0$. Sia $S$ semplice. Allora $NS$ è un sottomodulo di $S$. Se $NS = S$, allora $S = N(NS) = N^2 S = 0$, il che è impossibile. Quindi $NS = 0$, e la matrice $\begin{bmatrix} a & b \\ 0 & d \end{bmatrix}$ agisce su $S$ come $\operatorname{diag}(a, d)$. Le matrici diagonali formano l'anello $k \times k$, quindi $S$ è una delle due rette su cui la matrice agisce come $a$ oppure come $d$. Entrambe si realizzano, come sottomodulo $ke_1$ di $k^2$ e come quoziente $k^2/ke_1$.

## Quozienti semplici

La @fig:ssm-simple confronta il reticolo dei sottomoduli di un modulo semplice con quello di $\mathbb{Z}/4$. Il gruppo $\mathbb{Z}/4$ non è semplice, ma ha un sottomodulo semplice, $2\mathbb{Z}/4$, e un quoziente semplice, $(\mathbb{Z}/4)/(2\mathbb{Z}/4) \cong \mathbb{Z}/2$.

::: figure fig:ssm-simple {fig=a6-ssm-simple width=0.8}
A sinistra: i sottomoduli di un modulo semplice $S$, i due estremi $0$ e $S$. A destra: i sottomoduli di $\mathbb{Z}/4$, una catena di tre. Il sottomodulo centrale $2\mathbb{Z}/4$ è semplice, e lo è anche il suo quoziente. Il colore in evidenza segna i passi semplici.
:::

::: corollary cor:ssm-simple-quotient (I moduli ciclici hanno quozienti semplici)
Sia $M \neq 0$ un $R$-modulo sinistro ciclico. Allora $M$ ha un sottomodulo $K$ con $M/K$ semplice.
:::

::: proof
Scriviamo $M \cong R/I$ con $I = \operatorname{Ann}(m)$ per un generatore $m$ (@prop:modh-cyclic). Allora $I \neq R$, poiché $M \neq 0$. Sia $P$ l'insieme degli ideali sinistri $L$ con $I \subseteq L$ e $1 \notin L$, ordinato per inclusione. Contiene $I$. L'unione di una catena in $P$ è un ideale sinistro che contiene $I$ e non contiene $1$, quindi è una limitazione superiore in $P$. Per il lemma di Zorn (@thm:fld-zorn), $P$ ha un elemento massimale $\mathfrak{m}$. Un ideale sinistro che contiene $1$ è $R$, quindi $\mathfrak{m}$ è un ideale sinistro massimale. Allora $K = \mathfrak{m}/I$ ha $M/K \cong R/\mathfrak{m}$, che è semplice per la @prop:ssm-simple-cyclic.
:::

::: lean cor:ssm-simple-quotient
:::

::: pitfall pit:ssm-no-simple-quotient (Un modulo senza quozienti semplici)
Il corollario richiede che il modulo sia ciclico, o almeno finitamente generato. Il gruppo $\mathbb{Q}$ non ha quozienti semplici. Un quoziente di $\mathbb{Q}$ è divisibile: ogni elemento è $n$ volte un altro elemento, per ogni $n \geq 1$. I gruppi semplici $\mathbb{Z}/p$ non sono divisibili, poiché $p \cdot \mathbb{Z}/p = 0$. Il gruppo $\mathbb{Z}$ ha l'altro difetto: ha quozienti semplici, ma nessun sottomodulo semplice, poiché ogni sottogruppo $n\mathbb{Z} \neq 0$ è isomorfo a $\mathbb{Z}$.
:::

::: check chk:ssm-simple
1. Quali di questi sono semplici: $\mathbb{Z}/6$ su $\mathbb{Z}$, $\mathbb{Q}[x]/(x^2 - 2)$ su $\mathbb{Q}[x]$, $\mathbb{C}[x]/(x^2 + 1)$ su $\mathbb{C}[x]$?
2. Sia $T_2(k)$ l'anello delle matrici $2 \times 2$ triangolari superiori su un campo $k$. Il modulo delle colonne $k^2$ è semplice su $T_2(k)$?
3. Trova l'ideale sinistro massimale $\operatorname{Ann}(e_2)$ di $M_2(k)$.
:::
