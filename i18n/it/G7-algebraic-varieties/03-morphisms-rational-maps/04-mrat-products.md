---
title: Prodotti
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/04-mrat-products.md
source_hash: "234819c9"
translator: agent
reviewed_by: ""
---

Il prodotto di due varietà affini sta in $\mathbb{A}^n \times \mathbb{A}^m = \mathbb{A}^{n + m}$. Per gli spazi proiettivi non esiste una formula analoga: $\mathbb{P}^1 \times \mathbb{P}^1$ non è $\mathbb{P}^2$ (@exr:mrat-quadric-plane). Ci serve quindi un altro modo per mettere $\mathbb{P}^n \times \mathbb{P}^m$ in uno spazio proiettivo.

## L'embedding di Segre

Un vettore colonna $a \ne 0$ di lunghezza $n + 1$ e un vettore riga $b \ne 0$ di lunghezza $m + 1$ hanno un prodotto, la matrice $(a_ib_j)$ di rango $1$. I suoi elementi usano tutti e due i punti, e non si perde niente.

::: proposition prop:mrat-segre (Embedding di Segre) {lean="none: Mathlib has no Segre map of projective spaces, and its image with the equations z_ij z_kl = z_il z_kj needs a computation that Mathlib does not give"}
Sia $N = (n + 1)(m + 1) - 1$ e siano $z_{ij}$ con $0 \le i \le n$ e $0 \le j \le m$ le coordinate di $\mathbb{P}^N$. L'applicazione
$$ \sigma : \mathbb{P}^n \times \mathbb{P}^m \to \mathbb{P}^N , \qquad \sigma([a], [b]) = [a_ib_j]_{i, j} $$ {#eq:mrat-segre}
è iniettiva. La sua immagine è la varietà proiettiva $\Sigma_{n, m}$ con equazioni $z_{ij}z_{kl} = z_{il}z_{kj}$.
:::

::: proof
L'applicazione è ben definita, poiché i fattori $\lambda$ di $a$ e $\mu$ di $b$ danno il fattore $\lambda\mu$ della matrice. Le equazioni dicono che tutti i minori $2 \times 2$ della matrice $(z_{ij})$ sono nulli, cioè che il suo rango è al più $1$. Una matrice non nulla di rango $1$ è il prodotto di una colonna $a$ e di una riga $b$. Qui $a$ genera lo spazio delle colonne e $b$ genera lo spazio delle righe. Quindi la matrice, a meno di un fattore, determina $[a]$ e $[b]$.
:::

L'applicazione $\sigma$ è l'**embedding di Segre**. Lo usiamo per fare di $\mathbb{P}^n \times \mathbb{P}^m$ una varietà proiettiva: i suoi insiemi chiusi e le sue funzioni regolari sono quelli di $\Sigma_{n, m}$. La proposizione seguente dice che cosa significa questo nelle coordinate dei due fattori. Chiamiamo un polinomio $F$ in $x_0, \dots, x_n, y_0, \dots, y_m$ *biomogeneo* di grado $(d, e)$ se ogni suo monomio ha grado $d$ nelle $x_i$ e grado $e$ nelle $y_j$. L'equazione $F = 0$ ha allora un significato nei punti di $\mathbb{P}^n \times \mathbb{P}^m$.

::: proposition prop:mrat-product (Prodotti di spazi proiettivi) {lean="none: Mathlib has no product of projective varieties with its Zariski topology and its bihomogeneous equations"}
1. I sottoinsiemi chiusi di $\mathbb{P}^n \times \mathbb{P}^m$ sono gli insiemi di zeri comuni di polinomi biomogenei.
2. L'insieme aperto $U_i \times U_j$ è isomorfo a $\mathbb{A}^n \times \mathbb{A}^m = \mathbb{A}^{n + m}$.
3. Le due proiezioni sono morfismi. Un'applicazione $\varphi$ da una varietà quasi-proiettiva $Z$ a $\mathbb{P}^n \times \mathbb{P}^m$ è un morfismo se e solo se tutte e due le sue componenti $Z \to \mathbb{P}^n$ e $Z \to \mathbb{P}^m$ sono morfismi.
4. Sia $Y \subseteq \mathbb{A}^m$ chiuso. I sottoinsiemi chiusi di $\mathbb{P}^n \times Y$ sono gli insiemi di zeri comuni di polinomi omogenei in $x_0, \dots, x_n$ con coefficienti in $k[Y]$.
:::

::: proof
1. Se poni $z_{ij} = x_iy_j$ in una forma di grado $d$, otteniamo un polinomio biomogeneo di grado $(d, d)$. Ogni polinomio di questo grado si ottiene così, perché ogni suo monomio è un prodotto di $d$ fattori $x_iy_j$. Se $F$ ha grado $(d, e)$ con $d < e$, allora $F$ ha gli stessi zeri dei polinomi $x_0^{e - d}F, \dots, x_n^{e - d}F$ presi insieme. Questi hanno grado $(e, e)$. Il caso $d > e$ è analogo.
2. Prendi $i = j = 0$. L'insieme $\sigma(U_0 \times U_0)$ è la parte di $\Sigma_{n, m}$ con $z_{00} \ne 0$. Ponendo $z_{00} = 1$, le equazioni danno $z_{ij} = z_{i0}z_{0j}$. Quindi questa parte è il grafico di un'applicazione polinomiale sullo spazio $\mathbb{A}^{n + m}$ con coordinate $z_{10}, \dots, z_{n0}, z_{01}, \dots, z_{0m}$, ed è isomorfo a questo spazio. I valori sono $z_{i0} = x_i/x_0$ e $z_{0j} = y_j/y_0$.
3. Tutti gli enunciati sono locali, quindi basta esaminare gli insiemi $U_i \times U_j$ e le loro controimmagini. Lì un'applicazione è un morfismo esattamente quando le sue coordinate sono regolari (@prop:mrat-to-affine). Le coordinate di una coppia di punti sono le coordinate dei due punti messe insieme.
4. Consideriamo $\mathbb{A}^m$ come la parte $y_0 \ne 0$ di $\mathbb{P}^m$. Un sottoinsieme chiuso di $\mathbb{P}^n \times Y$ è l'intersezione di $\mathbb{P}^n \times Y$ con un sottoinsieme chiuso di $\mathbb{P}^n \times \mathbb{P}^m$, quindi la parte 1 con $y_0 = 1$ dà questi polinomi. Viceversa, sia $F$ omogeneo di grado $d$ in $x$ con coefficienti in $k[Y]$. Solleviamo i coefficienti a polinomi in $y_1, \dots, y_m$. Questo non cambia i valori di $F$ nei punti di $\mathbb{P}^n \times Y$. Sia $e$ maggiore o uguale ai gradi dei sollevamenti. Allora $y_0^e\,F(x, y_1/y_0, \dots, y_m/y_0)$ è biomogeneo di grado $(d, e)$ e ha gli stessi zeri di $F$ dove $y_0 \ne 0$. Quindi per la parte 1 gli zeri di $F$ formano un sottoinsieme chiuso di $\mathbb{P}^n \times Y$. È chiuso anche in $\mathbb{P}^n \times \mathbb{A}^m$, poiché $Y$ è chiuso.
:::

Per le varietà quasi-proiettive $X \subseteq \mathbb{P}^n$ e $Y \subseteq \mathbb{P}^m$ l'insieme $X \times Y$ è l'intersezione di un sottoinsieme aperto e di uno chiuso di $\mathbb{P}^n \times \mathbb{P}^m$. Quindi è una varietà quasi-proiettiva e la parte 3 vale anche per lei. Se $X$ e $Y$ sono proiettive, allora $X \times Y$ è proiettiva. Per $X$ e $Y$ affini si ritrova il prodotto della @def:avar-product, per la parte 2. Come nel Capitolo 1, la topologia non è quella prodotto.

::: example ex:mrat-quadric (La quadrica xw = yz)
Per $n = m = 1$ la varietà $\Sigma_{1, 1}$ è la quadrica $xw = yz$ in $\mathbb{P}^3$, dove la matrice ha righe $(x, y)$ e $(z, w)$. Gli insiemi $\{ p \} \times \mathbb{P}^1$ e $\mathbb{P}^1 \times \{ q \}$ diventano rette, poiché $\sigma$ è lineare in ogni fattore. Quindi due famiglie di rette ricoprono la quadrica (@fig:mrat-segre). Due rette della stessa famiglia sono disgiunte, e due rette di famiglie diverse si incontrano in un punto $\sigma(p, q)$. Se $\operatorname{char} k \ne 2$, questa quadrica ha rango $4$, e tutte le quadriche di rango $4$ in $\mathbb{P}^3$ sono proiettivamente equivalenti (@thm:pvar-quadrics). Ognuna di esse ha quindi due famiglie di rette di questo tipo.

La stessa applicazione funziona su un campo finito $\mathbb{F}_q$. Mostra che la quadrica ha $(q + 1)^2$ punti su questo campo. Possiamo anche contare le matrici. Ci sono $q^4 - 1$ matrici non nulle e $(q^2 - 1)(q^2 - q)$ di esse sono invertibili. Le altre hanno rango $1$. La differenza è $(q^2 - 1)(q + 1)$, e dividendo per le $q - 1$ costanti non nulle si ottiene di nuovo $(q + 1)^2$.
:::

::: figure fig:mrat-segre {fig=g7-mrat-segre width=0.62}
Una quadrica di rango $4$, disegnata come $x^2 + y^2 = z^2 + 1$ nello spazio reale $\mathbb{A}^3$. Per ogni punto passano due rette che stanno sulla superficie, una per ogni famiglia.
:::

## Diagonale e grafico

In topologia uno spazio è di Hausdorff esattamente quando la sua diagonale è chiusa nel prodotto. La topologia di Zariski non è quasi mai di Hausdorff. Ma la topologia di $X \times X$ è più fine di quella prodotto, e la diagonale è comunque chiusa.

::: proposition prop:mrat-graph (Diagonale e grafico) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, which is not the product topology, so the diagonal and the graph have no statement there"}
Siano $X$ e $Y$ varietà quasi-proiettive e $\varphi, \psi : X \to Y$ morfismi.

1. La diagonale $\Delta_Y = \{ (q, q) : q \in Y \}$ è chiusa in $Y \times Y$.
2. Il grafico $\Gamma_\varphi = \{ (p, \varphi(p)) : p \in X \}$ è chiuso in $X \times Y$ e isomorfo a $X$.
3. L'insieme dove $\varphi = \psi$ è chiuso in $X$. Se $\varphi = \psi$ su un sottoinsieme denso di $X$, allora $\varphi = \psi$.
:::

La dimostrazione è l'@exr:mrat-graph. In $\mathbb{P}^m \times \mathbb{P}^m$ la diagonale è l'insieme degli zeri dei polinomi $x_iy_j - x_jy_i$, perché $[a] = [b]$ significa che la matrice con righe $a$ e $b$ ha rango $1$. La parte 3 sarà il motivo per cui un'applicazione razionale ha un dominio di definizione ben determinato.

::: check chk:mrat-products
1. In quale spazio proiettivo sta $\Sigma_{2, 1}$, e quante delle equazioni $z_{ij}z_{kl} = z_{il}z_{kj}$ sono distinte e non banali?
2. Trova le due rette sulla quadrica $xw = yz$ per il punto $[1 : 1 : 1 : 1]$.
3. Il sottoinsieme di $\mathbb{P}^1 \times \mathbb{P}^1$ di equazione $x_0y_0^2 = x_1y_1^2$ è chiuso? Quali suoi punti hanno $y_1 = 0$?
:::
