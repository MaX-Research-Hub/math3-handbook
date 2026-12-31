---
title: Fibrati in rette olomorfi
source: content/G6-riemann-surfaces/05-divisors-line-bundles/04-divl-bundles.md
source_hash: "28f6c399"
translator: agent
reviewed_by: ""
---

Su una superficie compatta una funzione non può avere zeri senza poli. Una sezione di un fibrato in rette può. Questa sezione trasforma un divisore in un fibrato in rette, così che le funzioni in $L(D)$ diventino sezioni senza poli.

## Fibrati in rette e sezioni

G4 ha definito fibrati vettoriali reali con funzioni di transizione lisce. Qui le fibre sono rette complesse e le funzioni di transizione sono olomorfe.

::: definition def:divl-line-bundle (Fibrato in rette olomorfo)
Un **fibrato in rette olomorfo** su una superficie di Riemann $X$ è un insieme $L$ con un'applicazione $\pi \colon L \to X$ tale che ogni fibra $L_p = \pi^{-1}(p)$ è uno spazio vettoriale complesso di dimensione $1$, con un ricoprimento aperto $(U_i)$ di $X$ e biiezioni $\Phi_i \colon \pi^{-1}(U_i) \to U_i \times \mathbb{C}$. Ogni $\Phi_i$ manda $L_p$ linearmente su $\{ p \} \times \mathbb{C}$, e
$$ \Phi_i \circ \Phi_j^{-1}(p, v) = (p, g_{ij}(p) \, v) , \qquad p \in U_i \cap U_j , $$ {#eq:divl-transition}
con funzioni olomorfe $g_{ij} \colon U_i \cap U_j \to \mathbb{C} \setminus \{ 0 \}$, le funzioni di transizione.
:::

::: lean def:divl-line-bundle
:::

Questa è la convenzione della @def:vbd-transition: $g_{ij}$ passa dalla coordinata su $U_j$ alla coordinata su $U_i$ (@fig:divl-transition). Le funzioni di transizione soddisfano
$$ g_{ii} = 1 , \qquad g_{ij} \, g_{jk} = g_{ik} \quad \text{su } U_i \cap U_j \cap U_k . $$ {#eq:divl-cocycle}
Viceversa, le funzioni olomorfe $g_{ij}$ senza zeri che soddisfano l'@eq:divl-cocycle definiscono un fibrato in rette, incollando gli insiemi $U_i \times \mathbb{C}$ come nella dimostrazione del @thm:vbd-cocycle. Con $\mathbb{C} = \mathbb{R}^2$ un fibrato in rette olomorfo è anche un fibrato vettoriale reale liscio di rango $2$.

::: figure fig:divl-transition {fig=g6-divl-transition width=0.85}
Due insiemi $U_i$ e $U_j$ del ricoprimento con i loro prodotti $U_i \times \mathbb{C}$ e $U_j \times \mathbb{C}$, disegnati come strisce. Sopra un punto $p$ dell'intersezione, lo stesso elemento di $L_p$ ha coordinata $s_j$ nella striscia destra e coordinata $s_i = g_{ij}(p) \, s_j$ in quella sinistra.
:::

Una sezione $s$ di $L$ su $X$ assegna un elemento $s(p) \in L_p$ per ogni $p$. Nelle coordinate è una famiglia di funzioni $s_i$ su $U_i$ con
$$ s_i = g_{ij} \, s_j \quad \text{su } U_i \cap U_j . $$ {#eq:divl-section}
La sezione è olomorfa se tutte le $s_i$ sono olomorfe. Una sezione meromorfa è una famiglia di funzioni meromorfe $s_i$ con l'@eq:divl-section. Poiché $g_{ij}$ non ha zeri né poli, $\operatorname{ord}_p s = \operatorname{ord}_p s_i$ non dipende da $i$. Se $X$ è compatta e $s$ non è $0$, allora la @prop:rsurf-identity mostra, come per le funzioni, che $s$ ha un numero finito di zeri e poli. Ha quindi un divisore $\operatorname{div} s = \sum_p (\operatorname{ord}_p s) \, p$, e $s$ è olomorfa esattamente quando $\operatorname{div} s \geq 0$.

Due fibrati in rette sono isomorfi se esiste una biiezione tra essi che è lineare su ogni fibra e data da funzioni olomorfe senza zeri nelle coordinate. Dopo il passaggio a un ricoprimento comune più fine, questo significa che esistono funzioni olomorfe $\lambda_i \colon U_i \to \mathbb{C} \setminus \{ 0 \}$ con
$$ g_{ij}' = \lambda_i \, g_{ij} \, \lambda_j^{-1} . $$ {#eq:divl-isomorphic}
Allora $s_i' = \lambda_i s_i$ trasforma sezioni in sezioni con gli stessi ordini. Il prodotto tensoriale $L \otimes M$ ha funzioni di transizione $g_{ij} h_{ij}$, cioè il prodotto delle funzioni di transizione dei due fibrati, e il fibrato duale $L^{-1}$ ha $1/g_{ij}$. Il fibrato banale $X \times \mathbb{C}$ ha $g_{ij} = 1$, e le sue sezioni sono funzioni. Con $\otimes$ le classi di isomorfismo formano un gruppo abeliano.

## Il fibrato di un divisore

Sia $D$ un divisore sulla superficie compatta $X$. Un'equazione locale di $D$ su un aperto $U$ è una funzione meromorfa $f_U \neq 0$ su $U$ con $\operatorname{ord}_p f_U = D(p)$ per ogni $p \in U$. Su un disco di carta centrato in $p$ che non contiene altri punti con $D \neq 0$, $z^{D(p)}$ è un'equazione locale. Quindi $X$ ha un ricoprimento di aperti $U_i$ con equazioni locali $f_i$.

::: definition def:divl-bundle-of-divisor (Il fibrato in rette O(D)) {lean="none: Mathlib has no line bundle of a divisor on a Riemann surface"}
Il **fibrato in rette di un divisore** $D$ è il fibrato in rette $O(D)$ con funzioni di transizione
$$ g_{ij} = \frac{f_i}{f_j} $$ {#eq:divl-bundle-of-divisor}
per equazioni locali $f_i$ di $D$ sugli insiemi $U_i$ di un ricoprimento.
:::

Il quoziente $f_i/f_j$ ha ordine $0$ ovunque su $U_i \cap U_j$, quindi è olomorfo senza zeri, e l'@eq:divl-cocycle è soddisfatta. Altre equazioni locali sullo stesso ricoprimento sono $f_i' = \lambda_i f_i$ con $\lambda_i$ olomorfe senza zeri, e l'@eq:divl-isomorphic mostra che il fibrato è lo stesso a meno di isomorfismo. Due ricoprimenti ammettono un ricoprimento comune più fine. Quindi la classe di $O(D)$ dipende solo da $D$. Le equazioni locali si moltiplicano quando si sommano divisori, quindi $O(D) \otimes O(E) \cong O(D + E)$, e $O(D)^{-1} \cong O(-D)$.

::: theorem thm:divl-bundle-divisor (I divisori e i loro fibrati) {lean="none: the statement uses the line bundle of a divisor, which Mathlib does not have"}
Siano $D$ ed $E$ divisori sulla superficie di Riemann compatta $X$.

1. L'applicazione che manda una funzione meromorfa $f$ nella sezione $s_i = f f_i$ è un isomorfismo lineare dalle funzioni meromorfe su $X$ alle sezioni meromorfe di $O(D)$. Per $f \neq 0$ la sezione ha divisore $\operatorname{div} f + D$. Quindi le sezioni olomorfe di $O(D)$ corrispondono a $L(D)$.
2. Se un fibrato in rette olomorfo $L$ su $X$ ha una sezione meromorfa non nulla $s$, allora $L \cong O(\operatorname{div} s)$.
3. $O(D) \cong O(E)$ se e solo se $D \sim E$.
:::

::: proof
1. Si ha $f f_i = (f_i/f_j) \, f f_j$, quindi le $s_i$ formano una sezione. Viceversa, sia $(s_i)$ una sezione meromorfa. Allora $s_i/f_i = s_j/f_j$ su $U_i \cap U_j$, quindi questi quozienti definiscono un'unica funzione meromorfa $f$ su $X$. In $p \in U_i$ l'ordine di $s_i$ è $\operatorname{ord}_p f + D(p)$. Quindi $s$ è olomorfa esattamente quando $\operatorname{div} f + D \geq 0$ oppure $f = 0$.
2. Sia $s$ con coordinate $s_i$. Per definizione $s_i$ è un'equazione locale di $\operatorname{div} s$ su $U_i$, e $g_{ij} = s_i/s_j$ per l'@eq:divl-section. Queste sono le funzioni di transizione di $O(\operatorname{div} s)$.
3. Fibrati isomorfi hanno gli stessi divisori delle sezioni meromorfe. Per la parte 1 questi sono i $\operatorname{div} f + D$ per $O(D)$, cioè i divisori equivalenti a $D$. Quindi $O(D) \cong O(E)$ implica $D \sim E$. Viceversa, sia $D \sim E$. Allora $E$ è il divisore di una sezione di $O(D)$, e $O(D) \cong O(E)$ per la parte 2.
:::

La funzione $f = 1$ dà la sezione con coordinate $f_i$ e divisore $D$. Quindi ogni divisore è il divisore di una sezione, e ogni divisore principale è il divisore di una sezione del fibrato banale. Ogni fibrato in rette olomorfo su $X$ si ottiene così:

::: theorem thm:divl-meromorphic-section (Esistenza di sezioni meromorfe) {lean="none: Mathlib has no theorem that each holomorphic line bundle on a compact surface has a meromorphic section"}
Ogni fibrato in rette olomorfo su una superficie di Riemann compatta ammette una sezione meromorfa non identicamente $0$.
:::

Non dimostriamo questo teorema. La dimostrazione richiede più analisi di quella sviluppata in questo punto del libro, e Forster la dà nella Sezione 29 [@forster1981]. Con la parte 2 del @thm:divl-bundle-divisor mostra che $D \mapsto O(D)$ è un isomorfismo da $\operatorname{Cl}(X)$ al gruppo dei fibrati in rette su $X$ a meno di isomorfismo, con $\otimes$. Quel gruppo è il gruppo di Picard. Segnaliamo i pochi punti in cui serve il teorema. I Capitoli 6-8 usano solo divisori e i fibrati $O(D)$, quindi non ne dipendono.

## Il fibrato canonico

Sia $(U_i, z_i)$ un atlante di $X$. Un differenziale $\omega$ di tipo $(1, 0)$ è $s_i \, dz_i$ su $U_i$, e $s_i = (dz_j/dz_i) \, s_j$ sulle intersezioni. Il **fibrato canonico** $K_X$ è il fibrato in rette con funzioni di transizione
$$ g_{ij} = \frac{dz_j}{dz_i} . $$ {#eq:divl-canonical-bundle}
Queste sono olomorfe senza zeri, e la regola di derivazione della funzione composta è la regola @eq:divl-cocycle. La fibra di $K_X$ in $p$ è lo spazio dei covettori in $p$ di tipo $(1, 0)$.

::: proposition prop:divl-canonical-bundle (Sezioni del fibrato canonico) {lean="none: the statement uses the line bundle of a divisor, which Mathlib does not have"}
Le sezioni olomorfe di $K_X$ sono i differenziali olomorfi su $X$, e le sezioni meromorfe sono i differenziali meromorfi. Se $X$ è compatta e $K = \operatorname{div} \omega$ per un differenziale meromorfo non nullo $\omega$, allora $K_X \cong O(K)$ e $\dim \Omega(X) = l(K)$.
:::

::: proof
La prima frase è la definizione di differenziale olomorfo o meromorfo, scritta con l'@eq:divl-section. Il divisore della sezione $\omega$ è $\operatorname{div} \omega = K$, quindi $K_X \cong O(K)$ per la parte 2 del @thm:divl-bundle-divisor. Per la parte 1 le sezioni olomorfe hanno dimensione $l(K)$. Direttamente, $f \mapsto f \omega$ è un isomorfismo $L(K) \to \Omega(X)$.
:::

Su $y^2 = x^5 - 1$ possiamo prendere $K = 2 \infty$, e $L(2 \infty)$ ha base $1, x$. Con $\omega = dx/y$ questo dà di nuovo la base $dx/y$, $x \, dx/y$ di $\Omega(X)$.

## I fibrati sulla sfera

Su $\mathbb{P}^1$ sia $U_0 = \mathbb{C}$ con carta $z$, e $U_1 = \mathbb{P}^1 \setminus \{ 0 \}$ con carta $w = 1/z$. Scrivi $O(n)$ per $O(n \infty)$. Per la @prop:divl-sphere-classes ogni $O(D)$ su $\mathbb{P}^1$ è isomorfo a $O(n)$ con $n = \deg D$. Le equazioni locali $f_0 = 1$ e $f_1 = w^n$ di $n \infty$ danno la funzione di transizione
$$ g_{10} = \frac{f_1}{f_0} = z^{-n} , \qquad s_1 = z^{-n} s_0 . $$ {#eq:divl-on}
Per $n \geq 0$ le sezioni olomorfe sono i polinomi $s_0(z)$ di grado al più $n$, poiché $s_1 = w^n s_0(1/w)$ deve essere olomorfa in $w = 0$. Per $n < 0$ esiste solo la sezione $0$.

::: example ex:divl-tautological (Il fibrato tautologico è O(-1))
I punti di $\mathbb{P}^1$ sono le rette per $0$ in $\mathbb{C}^2$, dove $(t : 1)$ è il numero $t$. Il fibrato tautologico ha come fibra sul punto $p$ la retta stessa $\ell_p \subset \mathbb{C}^2$. È la forma complessa della @def:vbd-tautological. Su $U_0$ il vettore $e_0(z) = (z, 1)$ genera la fibra, e su $U_1$ il vettore $e_1 = (1, w)$ la genera. Poiché $e_0 = z \, e_1$, un elemento $s_0 e_0 = s_1 e_1$ ha coordinate $s_1 = z \, s_0$. Per l'@eq:divl-on con $n = -1$ il fibrato è $O(-1)$. La sezione $s_0 = 1$, cioè $z \mapsto (z, 1)$, non ha zeri su $\mathbb{C}$. Nell'altro riferimento è $s_1 = z = 1/w$, un polo semplice in $\infty$ (@fig:divl-tautological). Una sezione olomorfa sarebbe un'applicazione olomorfa $\mathbb{P}^1 \to \mathbb{C}^2$, quindi costante, e solo il vettore $0$ appartiene a tutte le rette.

Le coordinate $X$ e $Y$ di $\mathbb{C}^2$ sono lineari su ogni retta $\ell_p$, quindi sono sezioni del fibrato duale $O(1)$. Su $e_0$ prendono i valori $z$ e $1$, e queste sono i polinomi di grado al più $1$ in $L(\infty)$.
:::

::: figure fig:divl-tautological {fig=g6-divl-tautological width=0.62}
Un disegno reale del fibrato tautologico: rette per $0$ nel piano, ognuna è la fibra sopra il rapporto $X/Y$ dei suoi punti $(X, Y)$. La sezione $z \mapsto (z, 1)$ segna il punto in cui una retta incontra la retta tratteggiata $Y = 1$. Non ha zeri. Quando la retta ruota verso la retta orizzontale, la fibra sopra $\infty$, il punto va all'infinito, e questo è il polo.
:::

::: example ex:divl-canonical-sphere (Il fibrato canonico della sfera è O(-2))
Per l'@eq:sdf-sphere-dz il differenziale $dz = - dw/w^2$ ha un polo doppio in $\infty$ e nessun altro zero o polo. Quindi $K_{\mathbb{P}^1} \cong O(-2 \infty) = O(-2)$. In coordinate, $g_{10} = dz/dw = - z^2$, che è l'@eq:divl-on con $n = -2$ a meno del segno. Le costanti $\lambda_0 = 1$, $\lambda_1 = -1$ nell'@eq:divl-isomorphic eliminano il segno.
:::

::: check chk:divl-bundles
1. Scrivi le equazioni locali e la funzione di transizione di $O([1])$ su $\mathbb{P}^1$, per il ricoprimento $U_0 = \mathbb{C}$, $U_1 = \mathbb{P}^1 \setminus \{ 1 \}$. Quale funzione in $L([1])$ dà una sezione che si annulla solo in $\infty$?
2. Dimostra che il fibrato canonico di $\mathbb{C}/\Lambda$ è banale.
3. Sia $L$ un fibrato in rette su una superficie compatta con due sezioni olomorfe non nulle $s$ e $t$. Dimostra che $\operatorname{div} s \sim \operatorname{div} t$.
:::
