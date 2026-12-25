---
title: Soluzioni
source: content/G2-classical-geometry/09-projective-maps/solutions.md
source_hash: "116bdb40"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pmap-transformations
1. $[2 : 3 : 1] \mapsto [2 : 3 : 3]$, il punto $(2/3, 1)$ della carta.
2. Sì, poiché $2I$ è un multiplo di $I$. Sì di nuovo, poiché $\operatorname{diag}(-1, -1, 1) = -\operatorname{diag}(1, 1, -1)$.
3. $27 \cdot 26 \cdot 8 = 5616$.
:::

::: answer chk:pmap-frames
1. No. I primi tre punti stanno sulla retta $z = 0$.
2. $\operatorname{diag}(1, 2, 3)$. Manda $e_1$, $e_2$, $e_3$ in sé e $(1, 1, 1)$ in $(1, 2, 3)$.
3. Per definizione una collineazione manda ogni retta su una retta, quindi $f(\ell_\infty)$ è una retta.
:::

::: answer chk:pmap-cross-ratio
1. $(0, \infty; 1, 3) = (1 - 0)/(3 - 0) = 1/3$, e $(1, 2; 3, 4) = (2 \cdot 2)/(1 \cdot 3) = 4/3$.
2. $(A, C; B, D) = 1 - 3 = -2$ e $(B, A; C, D) = 1/3$.
3. $\infty$, per l'@ex:pmap-midpoint, poiché $0$ è il punto medio di $1$ e $-1$.
:::

::: answer chk:pmap-perspectivities
1. Sì, quando $\ell \ne m$. Questo è l'@exr:pmap-perspectivity-fixed.
2. $x \mapsto 1/(1 - x)$.
3. Esattamente una. Per il @thm:pmap-three-points esiste una trasformazione proiettiva con $A \mapsto A$, $B \mapsto B$, $C \mapsto D$. Manda $D$ nel punto $D'$ con $(A, B; D, D') = (A, B; C, D) = -1$. Poiché anche $(A, B; D, C) = 1/(-1) = -1$, si ha $D' = C$.
:::

::: answer chk:pmap-conics
1. $xz - y^2$ ha matrice con righe $(0, 0, \tfrac12)$, $(0, -1, 0)$, $(\tfrac12, 0, 0)$, e il suo determinante è $\tfrac14$.
2. No. La matrice $I$ è invertibile, ma $x^2 + y^2 + z^2 > 0$ per $(x, y, z) \ne 0$, quindi l'insieme è vuoto.
3. Sei punti: $[0 : 1 : 1]$, $[0 : 4 : 1]$, $[1 : 0 : 1]$, $[4 : 0 : 1]$, $[1 : 2 : 0]$ e $[1 : 3 : 0]$.
:::

::: answer chk:pmap-pascal
1. La retta $3y = 1$, cioè $y = 1/3$.
2. Per $xz - y^2$, $Sp = (p_3/2, -p_2, p_1/2)$. Questo è un multiplo di $(0, 0, 1)$ solo per $P = [1 : 0 : 0]$, il punto all'infinito della parabola $x = y^2$.
3. La conica ha $6$ punti, quindi ci sono $6! = 720$ esagoni ordinati.
:::

::: answer chk:pmap-compute
1. Qui $d = 2$ e $a = b = c = 1$, quindi la matrice ha colonne $(1, 1, 0)$, $(0, 1, 1)$, $(1, 0, 1)$. Manda $(1, 1, 1)$ in $(2, 2, 2)$, che è il punto $[1 : 1 : 1]$.
2. I punti sono $0$, $\infty$, $1$, $3$, quindi il birapporto è $(1 - 0)/(3 - 0) = 1/3$, che è $5$ in $\mathbb{F}_7$.
3. La conica su $\mathbb{F}_3$ ha solo $4$ punti. Su $\mathbb{F}_5$ ne ha $6$, e il test controllerebbe $720$ esagoni.
:::

## Esercizi

::: solution exr:pmap-cross-ratio-example
Con $C = \infty$, si omettono i fattori con $c$: $(0, 1; \infty, 2) = (2 - 1)/(2 - 0) = 1/2$. L'equazione $(D - 1)/D = -1$ dà $D = 1/2$, il punto medio di $0$ e $1$.
:::

::: solution exr:pmap-diagonal
Un punto fisso è la classe di un autovettore. Gli autovalori $1$, $2$, $3$ sono distinti, quindi i punti fissi sono $[1 : 0 : 0]$, $[0 : 1 : 0]$ e $[0 : 0 : 1]$. Un'applicazione $[A]$ manda la retta $[l]$ in $[A^{-\mathsf T} l]$, e $A^{-\mathsf T} = \operatorname{diag}(1, \tfrac12, \tfrac13)$. Quindi le rette fisse sono $x = 0$, $y = 0$ e $z = 0$, i lati del triangolo dei punti fissi.
:::

::: solution exr:pmap-polar-example
Con $S = \operatorname{diag}(1, 1, -1)$ e $p = (2, 0, 1)$, la polare è $2x - 1 = 0$, la retta $x = 1/2$. Incontra la circonferenza in $T_{\pm} = (1/2, \pm\sqrt3/2)$. La tangente in $T_+$ è la polare di $T_+$, che è $x/2 + (\sqrt3/2)y = 1$. Il punto $(2, 0)$ la soddisfa, e lo stesso vale per $T_-$.
:::

::: solution exr:pmap-six-values-example
Se due dei sei valori coincidono, allora applicando una delle sei applicazioni si vede che $\lambda$ è uguale a uno degli altri cinque. Le equazioni sono $\lambda = 1/\lambda$, $\lambda = 1 - \lambda$, $\lambda = \lambda/(\lambda - 1)$, $\lambda = 1/(1 - \lambda)$ e $\lambda = (\lambda - 1)/\lambda$. Con $\lambda \ne 0, 1$ danno $\lambda = -1$, $\tfrac12$, $2$, e le radici di $\lambda^2 - \lambda + 1 = 0$, che sono $(1 \pm i\sqrt3)/2$. I primi tre sono i valori armonici, e ciascuno dà i tre valori $-1$, $\tfrac12$, $2$. Le due radici complesse danno solo i due valori $\lambda$ e $\bar\lambda$. I valori reali sono $-1$, $\tfrac12$ e $2$.
:::

::: solution exr:pmap-fourth-harmonic
I punti $P$ e $R$ stanno fuori da $\ell$, e anche $Q$ e $S$ stanno fuori da $\ell$, poiché $PA$ e $RB$ incontrano $\ell$ in punti diversi. $P$, $Q$, $R$, $S$ sono a tre a tre non allineati: per esempio, se $P$, $Q$, $R$ fossero allineati, allora $R$ starebbe su $PQ = PA$ e su $PC$, quindi $R = P$. Gli altri casi sono analoghi. Ora $PQ \cap RS = PA \cap RA = A$, $PS \cap QR = PB \cap RB = B$, $PR \cap \ell = C$ e $QS \cap \ell = D$. Quindi la @prop:pmap-complete-quadrilateral dà $(A, B; C, D) = -1$. Il birapporto è una coordinata su $\ell$, quindi $D$ è lo stesso per ogni scelta.
:::

::: solution exr:pmap-three-fixed
I tre punti sono classi di autovettori $u$, $v$, $w$, e $u$, $v$ sono indipendenti con autovalori $\lambda$, $\mu$. Scrivi $w = \alpha u + \beta v$ con $\alpha, \beta \ne 0$. Allora $Aw = \alpha\lambda u + \beta\mu v = \nu w$ dà $\lambda = \nu = \mu$, quindi $A = \lambda I$. Con $t = [t : 1]$ e $\infty = [1 : 0]$, un'applicazione che fissa $\infty$ ha una matrice con elemento in basso a sinistra pari a $0$, quindi è $x \mapsto ax + b$ con $a \ne 0$. Fissa $0$ quando $b = 0$: le applicazioni $x \mapsto ax$. Non fissa alcun punto finito quando $ax + b = x$ non ha soluzione, cioè quando $a = 1$ e $b \ne 0$: le traslazioni.
:::

::: solution exr:pmap-affine-types
L'applicazione $[x : y : z] \mapsto [z : y : x]$ manda la circonferenza in $z^2 + y^2 = x^2$, cioè $x^2 - y^2 = z^2$. Manda la retta $x = 0$ nella retta all'infinito, e $x = 0$ incontra la circonferenza nei $2$ punti $(0, \pm 1)$. L'applicazione $[x : y : z] \mapsto [z - x : y : z + x]$ manda la circonferenza in $xz = y^2$, poiché $(z - x)(z + x) = y^2$. Manda la retta $x + z = 0$ alla retta all'infinito. Nella carta questa retta è $x = -1$, la tangente in $(-1, 0)$, e incontra la circonferenza in $1$ punto.
:::

::: solution exr:pmap-pappus
Per $A = [0 : a_2 : a_3]$ con $a_3 \ne 0$ prendi $A_\varepsilon = [\varepsilon a_2^2/a_3 : a_2 : a_3]$, e per $B = [b_1 : b_2 : 0]$ con $b_1 \ne 0$ prendi $B_\varepsilon = [b_1 : b_2 : \varepsilon b_2^2/b_1]$. Lo stesso per gli altri. Stanno su $xz = \varepsilon y^2$, la cui matrice ha determinante $\varepsilon/4 \ne 0$, e per $\varepsilon$ piccolo sono distinti. Per il @thm:pmap-pascal, $\det(X_\varepsilon, Y_\varepsilon, Z_\varepsilon) = 0$, dove $X_\varepsilon = (A_\varepsilon \times B_\varepsilon) \times (D_\varepsilon \times E_\varepsilon)$ e così via. Questi vettori sono polinomi in $\varepsilon$. Per $\varepsilon = 0$ sono i vettori di $X = AB \cap DE$, $Y$, $Z$, che non sono nulli poiché i lati opposti sono rette distinte. Quindi $\det(X, Y, Z) = 0$. Questo è il @thm:rpp-pappus con $A_1, A_2, A_3 = A, C, E$ e $B_1, B_2, B_3 = D, F, B$, poiché allora $X = C_{13}$, $Y = C_{23}$ e $Z = C_{12}$.
:::

::: solution exr:pmap-conjugation
L'applicazione $\sigma$ fissa i quattro punti del riferimento standard, poiché le loro coordinate sono reali. Se $\sigma$ fosse proiettiva, per il @thm:pmap-frame sarebbe l'identità. Ma $\sigma([i : 0 : 1]) = [-i : 0 : 1]$, e questo è un punto diverso.
:::

::: solution exr:pmap-pgl-count
Il piano ha $q^2 + q + 1$ punti. Il primo punto è uno qualsiasi di essi, il secondo un altro qualsiasi, il terzo un punto qualsiasi fuori dalla retta dei primi due, il che lascia $q^2$ scelte. Il quarto deve evitare le tre rette per le coppie dei primi tre. Queste rette coprono $3(q + 1) - 3 = 3q$ punti, quindi restano $(q - 1)^2$ punti. Il prodotto è $(q^2 + q + 1)(q^2 + q)\,q^2 (q - 1)^2 = q^3(q^3 - 1)(q^2 - 1)$. Per $\mathrm{GL}_3(\mathbb{F}_q)$, le colonne sono un vettore non nullo qualsiasi, poi un vettore fuori dal suo sottospazio generato, poi un vettore fuori dal piano dei primi due: $(q^3 - 1)(q^3 - q)(q^3 - q^2)$. Il nucleo della @prop:pmap-pgl-kernel è dato dalle $q - 1$ matrici scalari, e il quoziente è $q^3(q^3 - 1)(q^2 - 1)$.
:::

::: solution exr:pmap-perspectivity-fixed
Scegli punti distinti $A$, $B$ di $\ell$ diversi da $X_0$, e poni $A' = \varphi(A)$, $B' = \varphi(B)$. Questi non sono $X_0$, quindi stanno fuori da $\ell$. Le rette $AA'$ e $BB'$ sono distinte, poiché una retta per $A$ e $B$ è $\ell$. Sia $O = AA' \cap BB'$. Allora $O$ non sta su $\ell$: altrimenti $O = A$ e $O = B$. Allo stesso modo $O$ non sta su $m$. La prospettività $\pi$ da $\ell$ a $m$ con centro $O$ manda $A \mapsto A'$, $B \mapsto B'$ e $X_0 \mapsto X_0$, come fa $\varphi$. Per il @thm:pmap-three-points, $\varphi = \pi$.
:::

::: solution exr:pmap-five-points
Chiama i punti $P$, $Q$, $A$, $B$, $C$. Le rette $PA$, $PB$, $PC$ sono distinte e diverse da $PQ$, e lo stesso vale in $Q$. Un fascio è una retta del piano duale, quindi per il @thm:pmap-three-points esiste una trasformazione proiettiva $\varphi$ fra i fasci con $PA \mapsto QA$, $PB \mapsto QB$ e $PC \mapsto QC$. Se $\varphi(PQ) = PQ$, il duale dell'@exr:pmap-perspectivity-fixed dice che i punti $\ell \cap \varphi(\ell)$ stanno su una retta. Allora $A$, $B$, $C$ sono allineati, il che è falso. Quindi il @thm:pmap-steiner dà una conica per i cinque punti. Sia $C'$ una qualsiasi conica per essi. Per il viceversa nel @thm:pmap-steiner, $C'$ deriva da un'applicazione $\varphi'$. Per $X = A$, la retta $\varphi'(PA)$ passa per $A$ e $Q$, quindi è $QA$. Lo stesso vale per $B$ e $C$. Quindi $\varphi' = \varphi$, e $C' = C$.
:::

::: solution exr:pmap-polar-ruler
Scrivi $A = [a]$, $B = [b]$ e $P = [a + tb]$ con $t \ne 0$. Allora $a^{\mathsf T} S b \ne 0$, altrimenti $A$ starebbe sulla tangente in $B$. Un punto $[a + sb]$ sta sulla polare di $P$ quando $(a + tb)^{\mathsf T} S (a + sb) = (s + t)\, a^{\mathsf T} S b = 0$, cioè $s = -t$. Nella base $a$, $b$ i punti sono $(1, 0)$, $(0, 1)$, $(1, t)$, $(1, -t)$, e il birapporto è $(-t \cdot 1)/(1 \cdot t) = -1$. Quindi la polare incontra $AB$ nel coniugato armonico $H$ di $P$, e $C'D'$ nel coniugato armonico $K$ di $P$.

Sia $E = AC' \cap BD'$ e $F = AD' \cap BC'$, e sia $H' = EF \cap AB$ e $K' = EF \cap C'D'$. La prospettività da $E$ manda $A, B, P, H'$ su $AB$ in $C', D', P, K'$. La prospettività da $F$ manda $C', D', P, K'$ in $B, A, P, H'$. Quindi $x = (A, B; P, H')$ soddisfa $x = (B, A; P, H') = 1/x$. Il punto $P$ non sta su $EF$, perché i tre punti diagonali del quadrangolo $AC'BD'$ non sono allineati quando $1 + 1 \ne 0$, come mostra la dimostrazione della @prop:pmap-complete-quadrilateral. Quindi $x \ne 1$, e $x = -1$. Quindi $H' = H$, e allo stesso modo $K' = K$. La retta $EF$ è $HK$, la polare di $P$.
:::

::: solution exr:pmap-rectify
Per il foglio, il passo 1 dà $(a, b, c, d) = (2, -2, 2, 2)$, e per la fotografia $(4, -4, 8, 8)$. Il passo 4 dà un multiplo di
$$H = \begin{pmatrix} 2 & 2 & 0 \\ 0 & 4 & 0 \\ 0 & 1 & 1 \end{pmatrix}, \qquad (x, y) \mapsto \Big(\frac{2x + 2y}{y + 1}, \frac{4y}{y + 1}\Big).$$
L'inversa è un multiplo dell'aggiunta, $(u, v) \mapsto \big((2u - v)/(4 - v), v/(4 - v)\big)$. Il centro $(1, \tfrac12)$ va in $(2, \tfrac43)$. La diagonale da $(0, 0)$ a $(3, 2)$ e la diagonale da $(4, 0)$ a $(1, 2)$ passano entrambe per $(2, \tfrac43)$, a $\tfrac23$ della loro lunghezza. Il punto $[x : y : 0]$ va in $[2x + 2y : 4y : y]$, quindi l'orizzonte è la retta $v = 4$. Passa per $(2, 4)$, dove si incontrano le immagini dei lati $x = 0$ e $x = 2$.
:::

::: solution exr:pmap-pascal-hexagram
I $720$ ordini si suddividono in classi di $12$, le $6$ rotazioni e le loro inversioni, quindi ci sono $60$ esagoni. Il nostro programma, con sei punti in posizione generale, ha trovato $45$ punti su quattro rette e $80$ punti su esattamente tre. I $45$ punti sono gli incontri $AB \cap DE$ di due corde senza estremi in comune: ciascuno di questi punti è l'incontro di lati opposti in quattro esagoni. Gli $80$ punti si dividono in due famiglie, di $20$ e di $60$ punti, che furono trovate nel XIX secolo. Tutti gli altri incontri di due rette di Pascal stanno su due rette soltanto.
:::

::: solution exr:pmap-von-staudt
Poiché $f(\infty) = \infty$ e $(x, y; m, \infty) = -1$ per il punto medio $m$, il punto $f(m)$ è il punto medio di $f(x)$ e $f(y)$. Con $y = 0$ questo dà $f(x/2) = f(x)/2$, e poi $f(x + y) = 2f((x + y)/2) = f(x) + f(y)$. Quindi $f(-x) = -f(x)$. Per $x > 0$, $x \ne 1$, la quaterna $(x, -x; 1, x^2)$ è armonica, e lo è anche $(f(x), -f(x); 1, f(x^2))$. Poiché anche $(f(x), -f(x); 1, f(x)^2) = -1$, si ha $f(x^2) = f(x)^2$. Quindi $f$ manda quadrati in quadrati, e $f(y) - f(x) = f(y - x) \ge 0$ per $y > x$. Un'applicazione additiva che conserva l'ordine e fissa $1$ fissa ogni razionale, e quindi ogni numero reale.
:::

::: solution exr:pmap-poncelet-reciprocal
Sia $S = \operatorname{diag}(1, 1, -1)$, e sia $T$ la matrice di $K$, con righe $(1, 0, -c)$, $(0, 1, 0)$, $(-c, 0, c^2 - r^2)$. La polare di $[p]$ è $[l]$ con $l = Sp$, quindi $p = Sl$, e $[p] \in K$ significa $l^{\mathsf T} STS\, l = 0$. Quindi le polari formano la conica $C_M$ del piano duale, con $M = STS$. Le sue righe sono $(1, 0, c)$, $(0, 1, 0)$, $(c, 0, c^2 - r^2)$, e $\det M = -r^2$. Per il testo che precede il @thm:pmap-brianchon, queste rette sono le tangenti della conica $C_N$ con $N = M^{-1} = \operatorname{adj}(M)/\det M$. Il blocco in alto a sinistra di $\operatorname{adj}(M)$ è $\operatorname{diag}(c^2 - r^2, -r^2)$. Quindi $C_N$ incontra $z = 0$ dove $(r^2 - c^2)x^2 + r^2 y^2 = 0$. Questo ha $0$, $1$ o $2$ soluzioni $[x : y]$ quando $|c| < r$, $|c| = r$ o $|c| > r$. Quindi $C_N$ è un'ellisse, una parabola o un'iperbole.
:::
