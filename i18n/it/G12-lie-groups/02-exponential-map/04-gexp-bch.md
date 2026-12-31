---
title: La formula di Baker, Campbell e Hausdorff
source: content/G12-lie-groups/02-exponential-map/04-gexp-bch.md
source_hash: "61026f32"
translator: agent
reviewed_by: ""
---

Cerchiamo $Z$ tale che $\exp Z = \exp X \exp Y$. Il piano è seguire la curva $\exp(sX) \exp(sY)$ da $s = 0$ a $s = 1$. La sezione precedente trasforma la sua velocità in un'equazione differenziale per $Z(s)$ che contiene solo parentesi di Lie.

## Una norma adatta alla parentesi

Scegli una norma su $\mathfrak{g}$ e una costante $C > 0$ tale che
$$ |[X, Y]| \le C \, |X| \, |Y| \qquad \text{for all } X, Y \in \mathfrak{g} . $$ {#eq:gexp-norm}
Ogni norma ammette una costante di questo tipo, perché il parentesi è bilineare e $\mathfrak{g}$ ha dimensione finita. La norma $C|\cdot|$ ha costante $1$. Per l'@eq:gexp-norm l'operatore $\operatorname{ad} X$ ha norma al più $C|X|$.

::: example ex:gexp-constants (Due costanti)
1. Su $\mathfrak{so}(3) \cong \mathbb{R}^3$ con la lunghezza dei vettori, $|\mathbf{a} \times \mathbf{b}| \le |\mathbf{a}| \, |\mathbf{b}|$, quindi $C = 1$. Si ha uguaglianza per vettori perpendicolari, quindi nessuna costante minore funziona.
2. Sia $\mathfrak{g}$ una algebra di Lie di matrici con una norma che soddisfa $|AB| \le |A| |B|$. Allora $|AB - BA| \le 2|A||B|$, quindi $C = 2$ funziona. Per la norma operatore su $M(2, \mathbb{R})$ nessuna costante minore funziona. Le matrici $S = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ e $D = \operatorname{diag}(1, -1)$ hanno norma $1$, e $SD - DS = 2\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ha norma $2$.
:::

## L'integrale

La serie
$$ \ell(w) = \frac{\log w}{w - 1} = \sum_{k \ge 0} \frac{(-1)^k (w - 1)^k}{k + 1} $$ {#eq:gexp-ell}
converge per $|w - 1| < 1$. Per $|z| < \ln 2$ si ha $|e^z - 1| \le e^{|z|} - 1 < 1$ e $\log e^z = z$, quindi
$$ \ell(e^z) \cdot \frac{e^z - 1}{z} = 1 . $$ {#eq:gexp-inverse-series}
Questa è un'identità tra serie di potenze convergenti in $z$, quindi vale anche per un'applicazione lineare al posto di $z$ purché la sua norma sia minore di $\ln 2$. Allo stesso modo $\log(e^A) = A$ se $|A| < \ln 2$, e $e^{\log W} = W$ se $|W - 1| < 1$.

::: theorem thm:gexp-bch-integral (Il prodotto come integrale) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
Siano $X, Y \in \mathfrak{g}$ con $C(|X| + |Y|) < \ln 2$, e sia $W(s) = e^{s \operatorname{ad} X} e^{s \operatorname{ad} Y}$. Allora $|W(s) - 1| < 1$ per $0 \le s \le 1$, e l'elemento
$$ X * Y = \int_0^1 \ell\big( W(s) \big) \big( X + e^{s \operatorname{ad} X} Y \big) \, ds $$ {#eq:gexp-bch-integral}
di $\mathfrak{g}$ soddisfa $\exp(X * Y) = \exp X \exp Y$.
:::

::: proof
Sia $r = C(|X| + |Y|)$ e $R(s) = X + e^{s \operatorname{ad} X} Y$. Se $r = 0$, allora $X = Y = 0$ e tutto è $0$. Quindi supponi $r > 0$.

*Passo 1: serie di potenze.* Se sviluppiamo $W(s) - 1$ in potenze di $s$ e prendiamo le norme termine a termine, la somma è al più $e^{r|s|} - 1$. Questa è minore di $1$ per $|s| < \rho = \frac{\ln 2}{r}$, e $\rho > 1$. Quindi $\ell(W(s))$, $\log W(s)$ e $R(s)$ sono espressi su $(-\rho, \rho)$ mediante serie di potenze convergenti in $s$, e likewise per $Z(s) = \int_0^s \ell(W) R \, d\sigma$. Dobbiamo dimostrare che $\exp Z(1) = \exp X \exp Y$.

*Passo 2: $s$ piccolo.* Sia $g(s) = \exp(sX) \exp(sY)$. Per l'@eq:gexp-ad, $\operatorname{Ad}(g(s)) = W(s)$. La velocità sinistra di $g$ è $e^{-s \operatorname{ad} Y} X + Y$ per il @lem:gexp-left-velocity, e
$$ W(s) \big( e^{-s \operatorname{ad} Y} X + Y \big) = e^{s \operatorname{ad} X} X + e^{s \operatorname{ad} X} e^{s \operatorname{ad} Y} Y = R(s) , $$ {#eq:gexp-velocity}
poiché $[X, X] = [Y, Y] = 0$. Per $s$ piccolo esiste una curva liscia $Z_1(s)$ in $\mathfrak{g}$ con $Z_1(0) = 0$ e $\exp Z_1(s) = g(s)$. Allora $e^{\operatorname{ad} Z_1} = \operatorname{Ad}(g) = W$, e quindi $\operatorname{ad} Z_1 = \log W$ per $s$ piccolo. La velocità sinistra di $\exp Z_1$ è $\beta(\operatorname{ad} Z_1) Z_1'$. Applica $W = e^{\operatorname{ad} Z_1}$ e confronta con l'@eq:gexp-velocity. Si ottiene $\frac{e^{\operatorname{ad} Z_1} - 1}{\operatorname{ad} Z_1} \, Z_1' = R$. Per l'@eq:gexp-inverse-series, $Z_1' = \ell(W) R = Z'$. Quindi $Z = Z_1$ per $s$ piccolo.

*Passo 3: ogni $s$.* Per il Passo 2, $\operatorname{ad} Z(s) = \log W(s)$ per $s$ piccolo. Tutti e due i membri sono serie di potenze in $s$ convergenti su $(-\rho, \rho)$, quindi coincidono lì, e $e^{\operatorname{ad} Z(s)} = W(s)$. Per la definizione di $Z$ e l'@eq:gexp-inverse-series,
$$ W \beta(\operatorname{ad} Z) Z' = \frac{e^{\operatorname{ad} Z} - 1}{\operatorname{ad} Z} \, \ell(W) R = R . $$
Qui si usa $\ell(w) \cdot (w - 1)/\log w = 1$ come identità tra serie di potenze in $w - 1$. Quindi $\exp Z(s)$ e $g(s)$ hanno la stessa velocità sinistra $W^{-1} R$ su $(-\rho, \rho)$, e tutti e due valgono $e$ per $s = 0$. Per il @lem:gexp-left-velocity sono uguali. Poni $s = 1$.
:::

L'integrale contiene $X$, $Y$ e $\operatorname{ad}$, e nient'altro del gruppo. La condizione è sufficiente, non necessaria. Per $\mathfrak{so}(3)$ afferma che i due angoli insieme sono minori di $\ln 2$, cioè $39.7^\circ$. Per matrici con la norma operatore è $|X| + |Y| < \frac{1}{2} \ln 2$ (@fig:gexp-domain).

::: figure fig:gexp-domain {fig=g12-gexp-domain width=0.8}
Le norme $(|X|, |Y|)$ per cui il testo dimostra la convergenza: sotto la linea esterna per una norma con $C = 1$, e sotto la linea interna per una norma con $C = 2$. La tratteggiata e quella punteggiata sono le coppie per cui la stima del @thm:gexp-dynkin sull'errore dopo il grado $10$ è $0.1$ e $0.01$, per $C = 1$. Il punto contrassegnato è la coppia dell'@ex:gexp-small-turns.
:::

## La serie di Dynkin

Per una parola nelle lettere $X$ e $Y$ si definisce la parentesi della parola annidata a destra. Così $[XYX] = [X, [Y, X]]$, una parola di una lettera è la sua stessa parentesi, e $[X^p Y^q]$ indica la parola con $p$ lettere $X$ seguite da $q$ lettere $Y$.

::: theorem thm:gexp-dynkin (La serie di Dynkin) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
Sia $r = C(|X| + |Y|) < \ln 2$. Allora
$$ X * Y = \sum_{k \ge 1} \frac{(-1)^{k - 1}}{k} \sum \frac{[X^{p_1} Y^{q_1} X^{p_2} Y^{q_2} \cdots X^{p_k} Y^{q_k}]}{(p_1 + q_1 + \dots + p_k + q_k) \; p_1! \, q_1! \cdots p_k! \, q_k!} , $$ {#eq:gexp-dynkin}
dove la somma interna è estesa agli interi $p_i, q_i \ge 0$ con $p_i + q_i \ge 1$. La serie converge assolutamente. Sia $Z_n$ la somma dei suoi termini con $n$ lettere. Allora
$$ C \, \Big| X * Y - \sum_{n \le N} Z_n \Big| \le \frac{\pi^2}{6} \Big( \frac{r}{\ln 2} \Big)^{N + 1} . $$ {#eq:gexp-remainder}
:::

::: proof
Sviluppa i due fattori dell'@eq:gexp-bch-integral. Primo,
$$ W(s) - 1 = \sum_{p + q \ge 1} \frac{s^{p + q}}{p! \, q!} (\operatorname{ad} X)^p (\operatorname{ad} Y)^q , \qquad \ell(W) = \sum_{k \ge 1} \frac{(-1)^{k - 1}}{k} (W - 1)^{k - 1} . $$
Secondo, $X + e^{s \operatorname{ad} X} Y = \sum_{p + q \ge 1} \frac{s^{p + q - 1}}{p! \, q!} [X^p Y^q]$, perché $[X^p Y^q] = 0$ per $q \ge 2$, e per $q = 0$ e $p \ge 2$. Nel prodotto, un termine con $n$ lettere ha fattore $s^{n - 1}$, e $\int_0^1 s^{n - 1} ds = \frac{1}{n}$. Questa è l'@eq:gexp-dynkin.

Resta da sommare le norme. La parentesi di una parola con $a$ lettere $X$ e $b$ lettere $Y$ ha norma al più $C^{a + b - 1} |X|^a |Y|^b$. Quindi $C$ volte la somma delle norme dei termini con un dato $k$ è al più $\frac{1}{k} \int_0^1 (e^{rs} - 1)^k \frac{ds}{s}$. Poni $u = e^{rs} - 1$. Allora $\frac{ds}{s} = \frac{du}{(1 + u) \ln(1 + u)} \le \frac{du}{u}$, poiché $(1 + u) \ln(1 + u) \ge u$. Quindi la somma è al più $(e^r - 1)^k / k^2$, e $\sum_k \frac{1}{k^2} = \frac{\pi^2}{6}$. Questo dimostra la convergenza assoluta, e quindi l'ordine tra somma e integrale è libero.

La somma delle norme dei termini di grado $n$, moltiplicata per $C$, è al più $c_n r^n$ con numeri $c_n \ge 0$ che non dipendono da $X$, $Y$. La stima precedente dà $\sum_n c_n x^n \le \frac{\pi^2}{6}$ per ogni $x < \ln 2$, e quindi per $x = \ln 2$. Per $n \ge N + 1$ si ha $r^n \le (r/\ln 2)^{N + 1} (\ln 2)^n$, e ne segue l'@eq:gexp-remainder.
:::

Tutte e due le forme sono chiamate **formula di Baker-Campbell-Hausdorff**. Le parti omogenee dei gradi più bassi sono
$$ Z_1 = X + Y , \quad Z_2 = \tfrac{1}{2} [X, Y] , \quad Z_3 = \tfrac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big) , \quad Z_4 = -\tfrac{1}{24} [Y, [X, [X, Y]]] . $$ {#eq:gexp-low}
L'@exr:gexp-degree-two e l'@exr:gexp-degree-four le trovano.

::: example ex:gexp-rotation-series (Di nuovo le due piccole rotazioni)
Nell'@ex:gexp-small-turns le parti sono $Z_1 = (0.3, 0.4, 0)$, $Z_2 = (0, 0, 0.06)$ e $Z_3 = (-0.004, -0.003, 0)$, e le somme parziali hanno errori $0.0602$, $0.00503$ e $0.0000307$. Qui $C = 1$ e $|X| + |Y| = 0.7$, e $\ln 2 = 0.6931$. Quindi il punto si trova leggermente all'esterno del dominio del teorema (@fig:gexp-domain). La serie converge comunque lì: la soluzione dell'@exr:gexp-radius lo mostra con un argomento per le rotazioni. La @fig:gexp-bch mostra gli errori fino al grado $12$.
:::

::: figure fig:gexp-bch {fig=g12-gexp-bch width=0.9}
L'errore delle somme parziali di $X * Y$ per grado, su scala logaritmica. Curva inferiore: le rotazioni di $0.3$ e $0.4$ radianti dell'@ex:gexp-small-turns. Curva superiore: due rotazioni di $90^\circ$.
:::

## Serie finite

Il limite $\ln 2$ non è necessario se le parentesi lunghe si annullano. Il Capitolo 11 usa questo caso.

::: proposition prop:gexp-nilpotent (Algebre di Lie nilpotenti) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
Sia $\mathfrak{g}$ una [[nilpotent-lie-algebra|algebra di Lie nilpotente]], e siano tutte le parentesi $[X_1, [X_2, \dots, [X_c, X_{c + 1}] \dots ]]$ di $c + 1$ elementi uguali a $0$.

1. $Z_n = 0$ per $n > c$, quindi $X * Y = Z_1 + \dots + Z_c$ è un'applicazione polinomiale, e $\exp(X * Y) = \exp X \exp Y$ per ogni $X, Y \in \mathfrak{g}$.
2. Con il prodotto $*$ lo spazio vettoriale $\mathfrak{g}$ è un gruppo di Lie, e $\exp \colon (\mathfrak{g}, *) \to G$ è un omomorfismo e un diffeomorfismo locale in ogni punto. È surgettivo se $G$ è connesso.
:::

::: proof
1. Un termine dell'@eq:gexp-dynkin con $n > c$ lettere è $0$. Fissati $X$ e $Y$, sia $Z(s) = \sum_{n \le c} s^n Z_n$. Per $s$ piccolo il teorema dà $\operatorname{ad} Z(s) = \log W(s)$ e $Z' = \ell(W) R$, come nella dimostrazione del @thm:gexp-bch-integral. Tutti i prodotti di $c$ applicazioni $\operatorname{ad} X$ e $\operatorname{ad} Y$ sono $0$. Quindi $(W - 1)^c = 0$, e $\log W$, $\ell(W)$ e $R$ sono polinomi in $s$. Due polinomi che coincidono per $s$ piccolo coincidono per ogni $s$. Quindi il Passo 3 di quella dimostrazione vale per ogni $s \in \mathbb{R}$.
2. I prodotti $(X * Y) * Z$ e $X * (Y * Z)$ sono polinomi. Per $X$, $Y$, $Z$ piccoli sono piccoli e hanno la stessa immagine con $\exp$, quindi sono uguali. Allora i polinomi sono uguali. L'elemento $0$ è neutro, e $-X$ è l'inverso di $X$. Quindi $(\mathfrak{g}, *)$ è un gruppo di Lie, e $\exp$ è un omomorfismo per la parte 1. L'applicazione $\operatorname{ad} X$ è nilpotente, e tutti i suoi autovalori sono $0$. Quindi $\exp$ è un diffeomorfismo locale per il @cor:gexp-regular. La sua immagine contiene un intorno di $e$. Per il @lem:lgp-generated essa è $G$ se $G$ è connesso.
:::

Per l'algebra di Heisenberg (@eq:gliea-heisenberg) si ha $c = 2$, e $X * Y = X + Y + \frac{1}{2} [X, Y]$ esattamente.

## L'algebra di Lie determina il gruppo vicino a e

::: definition def:gexp-locally-isomorphic (Gruppi localmente isomorfi)
Due gruppi di Lie $G$ e $H$ sono **gruppi localmente isomorfi** se esiste un diffeomorfismo $f \colon U \to V$ tra intorni di $e$ in $G$ e in $H$, tale che $f(gh) = f(g) f(h)$ per ogni $g, h \in U$ con $gh \in U$.
:::

::: lean def:gexp-locally-isomorphic
:::

::: corollary cor:gexp-local-group (Isomorfismo locale) {lean="none: the proof needs the Baker, Campbell and Hausdorff formula, which Mathlib does not have"}
Due gruppi di Lie sono localmente isomorfi esattamente quando le loro algebre di Lie sono isomorfe.
:::

::: proof
Sia $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ un isomorfismo. Scegli una norma su $\mathfrak{g}$ e trasportala su $\mathfrak{h}$ con $\varphi$, in modo che tutte e due abbiano la stessa costante $C$. Scegli una palla $B'$ intorno a $0$ in $\mathfrak{g}$ abbastanza piccola perché le applicazioni esponenziali di $G$ su $B'$ e di $H$ su $\varphi(B')$ siano diffeomorfismi su insiemi aperti. Scegli poi una palla più piccola $B$ con $C(|X| + |Y|) < \ln 2$ e $X * Y \in B'$ per $X, Y \in B$. Sia $U = \exp B$ e $f(\exp X) = \exp \varphi(X)$. Supponi che $g = \exp X$, $h = \exp Y$ e $gh = \exp Z$ con $X, Y, Z \in B$. Allora $\exp(X * Y) = \exp Z$, e sia $X * Y$ che $Z$ appartengono a $B'$, quindi $Z = X * Y$. La serie contiene solo parentesi di Lie, quindi $\varphi(X * Y) = \varphi(X) * \varphi(Y)$, e $f(gh) = f(g) f(h)$.

Viceversa, sia $f \colon U \to V$ come nella definizione. Allora $f(e) = f(e)^2$, quindi $f(e) = e$. Per $g \in U$ si ha $f \circ L_g = L_{f(g)} \circ f$ vicino a $e$. Quindi con $\varphi = df_e$ il campo $X^L$ su $U$ è $f$-correlato a $\varphi(X)^L$. Per la parte 4 del @thm:vff-bracket-jacobi, $\varphi([X, Y]) = [\varphi(X), \varphi(Y)]$, e $\varphi$ è biiettiva perché $f$ è un diffeomorfismo.
:::

Quindi $SU(2)$ e $SO(3)$ sono localmente isomorfi, e likewise $T^n$ e $\mathbb{R}^n$. Per $n \ge 1$ i gruppi di ogni coppia non sono isomorfi. Il Capitolo 4 si chiede quali gruppi appartengono a una data algebra di Lie.

::: check chk:gexp-bch
1. Calcola $X * Y$ fino al grado $2$ per $X = tE$ e $Y = tF$ in $\mathfrak{sl}(2, \mathbb{R})$.
2. Perché $Z_4 = 0$ per due rotazioni attorno ad assi perpendicolari? Usa l'@eq:gexp-low e il prodotto vettoriale.
3. Un'algebra di Lie ha una norma con $C = 3$. Per quali valori di $|X| + |Y|$ il @thm:gexp-dynkin garantisce la convergenza?
:::
