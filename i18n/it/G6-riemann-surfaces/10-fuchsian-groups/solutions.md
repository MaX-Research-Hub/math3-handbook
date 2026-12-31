---
title: Soluzioni
source: content/G6-riemann-surfaces/10-fuchsian-groups/solutions.md
source_hash: "924c6faf"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fuch-tilings
1. Tutti e tre i vertici sono all'infinito, quindi l'area è $\pi$.
2. I $4g$ angoli uguali hanno somma $2 \pi$, quindi ognuno è $\frac{\pi}{2g}$. L'area è $(4g - 2) \pi - 2 \pi = 2 \pi (2g - 2)$.
3. La sua area sarebbe $2 \pi - 4 \cdot \frac{\pi}{2} = 0$.
:::

::: answer chk:fuch-groups
1. Il determinante è $1$ e la traccia è $3$, quindi è iperbolica. I punti fissi soddisfano $z^2 - z - 1 = 0$, quindi sono $\frac{1 \pm \sqrt{5}}{2}$.
2. Solo per $\lambda = 1$. Sia $T(z) = z + 1$ e $g(z) = \lambda z$. Allora $g^n T g^{-n}$ è $z \mapsto z + \lambda^n$. Per $\lambda \neq 1$ queste applicazioni tendono all'identità per $n \to \infty$ oppure per $n \to - \infty$, e non sono l'identità.
3. Le applicazioni $z \mapsto z + \frac{1}{n}$ tendono all'identità.
:::

::: answer chk:fuch-dirichlet
1. Le immagini di $i$ sono $4^n i$. Per simmetria rispetto alla circonferenza $|z| = 2$, l'asse di $i$ e $4i$ è questa circonferenza. Quindi il dominio è $\frac{1}{2} \leq |z| \leq 2$.
2. La riflessione rispetto alla circonferenza è $z \mapsto 1 + \frac{1}{\bar{z} - 1} = \frac{\bar{z}}{\bar{z} - 1}$. Porta $2i$ in $\frac{4 + 2i}{5}$, e questo è l'immagine di $2i$ con $z \mapsto \frac{z}{z + 1}$. Per $F$ non serve, poiché $|z - 1| \geq 1$ per ogni $z \in F$.
3. $S$ dà $- \frac{5}{2 + i} = -2 + i$, e $T^2$ dà $i$.
:::

::: answer chk:fuch-polygon
1. La somma degli angoli sarebbe $2 \pi$, quindi l'area è $0$. Per $m = 2$ gli angoli hanno somma $\pi$, quindi ognuno è $\frac{\pi}{4}$ e l'area è $\pi$.
2. Per ogni $n \geq 3$. La condizione è che l'area sia positiva, cioè $\frac{2 \pi}{n} < \frac{5 \pi}{7}$ (@exr:fuch-regular-polygon).
3. $2 \pi (1 - \frac{1}{2} - \frac{1}{4} - \frac{1}{5}) = \frac{\pi}{10}$.
:::

::: answer chk:fuch-area
1. $2 \pi (0 + 1 - \frac{1}{2}) = \pi$. Per $(0; m_1, m_2)$ la formula dà $- 2 \pi (\frac{1}{m_1} + \frac{1}{m_2}) < 0$.
2. Tutte le potenze $\neq 1$ dell'automorfismo generano lo stesso gruppo, quindi questo gruppo agisce senza punti fissi. Il quoziente $X \to Y$ è un rivestimento di grado $p$, e il @thm:brc-riemann-hurwitz dà $2 = p (2h - 2)$, dove $h$ è il genere di $Y$. Quindi $p (h - 1) = 1$, il che è impossibile.
3. L'indice è $168$, quindi l'area è $168 \cdot \frac{\pi}{3} = 56 \pi$.
:::

::: answer chk:fuch-quotients
1. $\mu = 14$ e $\nu_\infty = 2$. In $\mathbb{F}_{13}$ si ha $5^2 = -1$, e $x^2 - x + 1 = 0$ ha come soluzioni $4$ e $10$. Quindi $\nu_2 = \nu_3 = 2$, e $g = 1 + \frac{7}{6} - \frac{1}{2} - \frac{2}{3} - 1 = 0$.
2. Ogni punto di $\mathbb{Q} \cup \{ \infty \}$ è immagine di $\infty$. La larghezza è $1$, poiché $T \in \Gamma(1)$.
3. Gli elementi $S$ e $ST$ di ordine $2$ e $3$ agiscono a destra sulle $\mu$ classi laterali $\Gamma M$. Se $S$ o $ST$ fissa $\Gamma M$, allora $\Gamma$ contiene l'elemento ellittico $M S M^{-1}$ oppure $M S T M^{-1}$. Quindi tutte le orbite di $S$ hanno $2$ elementi e tutte le orbite di $ST$ ne hanno $3$, e $2 \mid \mu$ e $3 \mid \mu$.
:::

::: answer chk:fuch-moduli
1. Sì, poiché $S$ manda $2i$ in $\frac{i}{2}$.
2. Ci sono $6 \cdot 3 - 6 = 12$ parametri reali. La superficie è tagliata lungo $3 \cdot 3 - 3 = 6$ geodetiche in $2 \cdot 3 - 2 = 4$ paia di pantaloni.
:::

## Esercizi

::: solution exr:fuch-types-examples
L'applicazione $2z$ è iperbolica con i punti fissi $0$ e $\infty$. L'applicazione $z + 1$ è parabolica con il punto fisso $\infty$. L'applicazione $- \frac{1}{z}$ ha traccia $0$, quindi è ellittica, con il punto fisso $i$. L'ultima applicazione ha determinante $1$ e traccia $2$. È parabolica, e $z = \frac{z}{3z + 1}$ dà $z^2 = 0$, quindi il suo punto fisso è $0$.
:::

::: solution exr:fuch-area-examples
Per il @cor:fuch-polygon-area le aree sono $\pi (1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{7}) = \frac{\pi}{42}$, $4 \pi - 6 \cdot \frac{\pi}{2} = \pi$ e $2 \pi - 0 = 2 \pi$.
:::

::: solution exr:fuch-gamma-zero-two
Per la @prop:fuch-x011 con $p = 2$ l'indice è $3$. Le righe $(0 : 1)$, $(1 : 0)$, $(1 : 1)$ corrispondono ai rappresentanti $1$, $S$, $ST$. L'equazione $x^2 + 1 = 0$ ha l'unica soluzione $1$ in $\mathbb{F}_2$, mentre $x^2 - x + 1 = 0$ non ne ha nessuna. Quindi $\nu_2 = 1$, $\nu_3 = 0$, $\nu_\infty = 2$ e il genere è $1 + \frac{3}{12} - \frac{1}{4} - 0 - 1 = 0$.
:::

::: solution exr:fuch-signature-examples
1. La funzione $u = x^5$ ha grado $5 \cdot 2 = 10$ ed è costante sulle orbite del gruppo. Quindi è l'applicazione quoziente verso $\mathbb{P}^1$. Sopra $u = 0$ ci sono i due punti $(0, \pm i)$ con $e = 5$, sopra $u = 1$ i cinque punti $(\zeta^k, 0)$ con $e = 2$, e sopra $u = \infty$ un punto con $e = 10$. Per $y^2 = u - 1$ non ci sono altri punti di ramificazione. Quindi la segnatura è $(0; 2, 5, 10)$, con area $2 \pi (1 - \frac{1}{2} - \frac{1}{5} - \frac{1}{10}) = \frac{2 \pi}{5}$. La superficie ha genere $2$ e area $4 \pi = 10 \cdot \frac{2 \pi}{5}$.
2. La segnatura ha area $2 \pi (1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{2d}) = 2 \pi \cdot \frac{d - 3}{6d}$. Il suo prodotto per $6 d^2$ è $2 \pi d (d - 3)$. La curva ha genere $g = \frac{(d - 1)(d - 2)}{2}$, quindi $2g - 2 = d (d - 3)$, e le aree coincidono.
:::

::: solution exr:fuch-abelian
Supponi $\Gamma \neq 1$ abeliano e $h \neq 1$ in $\Gamma$. La dimostrazione della @prop:fuch-hurwitz-area trova tutti gli elementi che commutano con $h$, nelle tre forme normali.

1. Se $h$ è ellittica con il punto fisso $p$, allora $\Gamma$ fissa $p$. Quindi $\Gamma = \Gamma_p$ è finito e ciclico per il @thm:fuch-discrete.
2. Se $h(z) = z \pm 1$, allora $\Gamma$ è formato da traslazioni $z \mapsto z + b$. I numeri $b$ formano un sottogruppo discreto di $\mathbb{R}$, quindi sono i multipli di un numero.
3. Se $h(z) = \lambda z$, allora $\Gamma$ è formato da applicazioni $z \mapsto \mu z$ con $\mu > 0$. I numeri $\log \mu$ formano un sottogruppo discreto di $\mathbb{R}$, e di nuovo $\Gamma$ è ciclico.

Se il toro fosse iperbolico, sarebbe $H/\Gamma$ con un gruppo fuchsiano $\Gamma \cong \pi_1 \cong \mathbb{Z}^2$ (@thm:unfm-quotients). Questo gruppo è abeliano e non ciclico.
:::

::: solution exr:fuch-reduce-hand
1. $z = \frac{3 + i}{10}$, quindi $Sz = - \frac{10}{3 + i} = - (3 - i) = - 3 + i$, e $T^3 S z = i$. Quindi
$$ M = T^3 S = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 3 & -1 \\ 1 & 0 \end{pmatrix} . $$
2. L'elemento di ordine $2$ che fissa $i$ è $S$. Quindi la risposta è
$$ M^{-1} S M = \begin{pmatrix} 0 & 1 \\ -1 & 3 \end{pmatrix} \begin{pmatrix} -1 & 0 \\ 3 & -1 \end{pmatrix} = \begin{pmatrix} 3 & -1 \\ 10 & -3 \end{pmatrix} . $$
I suoi punti fissi soddisfano $10 z^2 - 6z + 1 = 0$, quindi $z = \frac{3 \pm i}{10}$.
:::

::: solution exr:fuch-regular-polygon
1. Per il @cor:fuch-polygon-area l'area è $(n - 2) \pi - n \alpha > 0$, quindi la condizione è necessaria. Un poligono regolare con centro $0$ è delimitato da $n$ circonferenze di centri $c \, e^{2 \pi i k/n}$ e raggio $s = \sqrt{c^2 - 1}$. Come nell'@ex:fuch-octagon, $c \sin \frac{\pi}{n} = s \cos \frac{\alpha}{2}$, quindi
$$ c^2 = \frac{\cos^2 \frac{\alpha}{2}}{\cos^2 \frac{\alpha}{2} - \sin^2 \frac{\pi}{n}} . $$
Sia $0 < \alpha < \frac{(n - 2) \pi}{n}$. Allora $\frac{\alpha}{2} < \frac{\pi}{2} - \frac{\pi}{n}$, quindi $\cos \frac{\alpha}{2} > \sin \frac{\pi}{n}$, e la formula dà $c > 1$. Poiché $c \sin \frac{\pi}{n} < s$, le circonferenze vicine si incontrano, e l'angolo è $\alpha$.
2. Con $\frac{\alpha}{2} = \frac{\pi}{n}$ ottieni $c^2 = \cos^2 \frac{\pi}{4g} / \cos \frac{\pi}{2g}$. L'area è $(4g - 2) \pi - 2 \pi = 4 \pi (g - 1)$.
:::

::: solution exr:fuch-prime-level
L'equazione $x^2 + 1 = 0$ ha due soluzioni in $\mathbb{F}_p$ quando $p \equiv 1 \bmod 4$ e nessuna altrimenti, poiché $\mathbb{F}_p^*$ è ciclico di ordine $p - 1$. Le soluzioni di $x^2 - x + 1 = 0$ sono gli elementi di ordine $6$. Ce ne sono due quando $p \equiv 1 \bmod 3$ e nessuna altrimenti. Per la @prop:fuch-x011 il genere è $\frac{p + 1}{12} - \frac{\nu_2}{4} - \frac{\nu_3}{3}$. Ottieni
$$ g = k - 1 , \quad k , \quad k , \quad k + 1 \qquad \text{per } r = 1 , \; 5 , \; 7 , \; 11 . $$
Quindi $g = 0$ esattamente per $p = 13$, $5$ e $7$. Per $p = 11$ si ha $k = 0$, $r = 11$ e $g = 1$.
:::

::: solution exr:fuch-level-two
L'indice di $\Gamma(2)$ in $\operatorname{PSL}(2, \mathbb{Z})$ è l'ordine $6$ di $\operatorname{SL}_2(\mathbb{F}_2)$, poiché $- I \equiv I \bmod 2$. Una matrice in $\Gamma(2)$ ha $a$ e $d$ dispari, quindi la sua traccia è pari. Se è ellittica, la traccia è $0$ e $d = - a$, quindi $a^2 + bc = -1$. Ma $a^2 \equiv 1$ e $bc \equiv 0 \bmod 4$: contraddizione. Quindi $\nu_2 = \nu_3 = 0$. Il gruppo è normale e contiene $T^2$ ma non $T$. Quindi tutte le cuspidi hanno larghezza $2$, e sono $\frac{6}{2} = 3$. Il genere è $1 + \frac{6}{12} - \frac{3}{2} = 0$.

Quindi $X(2) \cong \mathbb{P}^1$ (@prop:unfm-list). Dopo un'applicazione di Möbius le cuspidi sono $0$, $1$ e $\infty$, e $H/\Gamma(2) \cong \mathbb{C} \setminus \{ 0, 1 \}$. Per la parte 2 del @thm:fuch-discrete $\Gamma(2)$ agisce su $H$ come azione di rivestimento. Quindi $H \to H/\Gamma(2)$ è un'applicazione di rivestimento e $H$ è semplicemente connesso. La dimostrazione del @thm:unfm-picard usa un'applicazione di questo tipo.
:::

::: solution exr:fuch-compact-quotient
Come nella dimostrazione del @thm:fuch-dirichlet, esiste un disco chiuso $K$ in $H$ le cui immagini ricoprono $H$. Supponi che esistano $z_n \in H$ e $h_n \neq 1$ in $\Gamma$ con $d(z_n, h_n z_n) \to 0$. Scegli $g_n$ con $k_n = g_n z_n \in K$, e poni $f_n = g_n h_n g_n^{-1}$. Allora $d(k_n, f_n k_n) \to 0$. Quindi per $n$ grande il punto $f_n k_n$ appartiene a un disco chiuso più grande $K'$, e $f_n K' \cap K' \neq \varnothing$. Per il @thm:fuch-discrete si presentano solo un numero finito di $f_n$. Per una sottosuccessione $f_n = f$ è costante e $k_n \to k \in K$. Quindi $fk = k$ e $f \neq 1$, e $f$ è ellittica, come le $h_n$ della sottosuccessione.

1. Se $\Gamma$ contiene un elemento parabolico, possiamo supporre che sia $h(z) = z \pm 1$. Poni $z_n = in$ e $h_n = h$. Per l'@eq:unfm-cosh si ha $\cosh d(z_n, h z_n) = 1 + \frac{1}{2 n^2}$, quindi le distanze tendono a $0$. Allora $h$ sarebbe ellittico: contraddizione.
2. Se non esiste un $\delta$ di questo tipo, allora esistono $z_n$ e $h_n$ come sopra, e $\Gamma$ ha un elemento ellittico.
:::

::: solution exr:fuch-prove-dirichlet
L'insieme $D_p$ è l'intersezione degli insiemi $\{ d(z, p) \leq d(z, gp) \}$ con $gp \neq p$. Sono chiusi e convessi per il @lem:fuch-bisector. Per $z \in H$ sia $gp$ un punto dell'orbita più vicino a $z$. Esiste, poiché l'orbita non ha punti di accumulazione in $H$. Allora $g^{-1} z \in D_p$.

Per $g \in \Gamma_p$ si ha $g D_p = D_{gp} = D_p$. Sia $z$ un punto interno di $D_p$ che appartiene anche a $g D_p$ con $gp \neq p$. Allora $d(z, p) \leq d(z, gp)$ e $d(z, gp) \leq d(z, p)$. Quindi $z$ sta sull'asse del segmento che unisce $p$ e $gp$, ed esistono punti vicini a $z$ più vicini a $gp$. Non appartengono a $D_p$: contraddizione.

Il gruppo $\Gamma_p$ è generato da una rotazione di $\frac{2 \pi}{m}$. Sia $W$ un settore chiuso con vertice $p$ e angolo $\frac{2 \pi}{m}$. Allora $D_p \cap W$ è un dominio fondamentale. Le sue immagini con $\Gamma_p$ ricoprono $D_p$, quindi tutte le immagini ricoprono $H$. Se un punto interno di $D_p \cap W$ è un punto interno di $g(D_p \cap W)$, allora $g \in \Gamma_p$, e gli interni di $W$ e $gW$ si incontrano, quindi $g = 1$.
:::

::: solution exr:fuch-finite-index
1. Il quoziente $H/\Gamma'$ è compatto, poiché è coperto dalle immagini di un numero finito di insiemi $h_i D$, dove $D$ è un dominio fondamentale compatto di $\Gamma$. La sua segnatura è $(g')$. Per il @thm:fuch-area
$$ 2g' - 2 = n \Big( 2h - 2 + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$
2. Per la parte 1 del @thm:fuch-quotient l'applicazione $H \to H/\Gamma$ ha indice di ramificazione $m_i$ in un punto ellittico di ordine $m_i$, mentre $H \to H/\Gamma'$ ha indice $1$ ovunque. Quindi $\pi \colon H/\Gamma' \to H/\Gamma$ ha indice $m_i$ in ogni punto sopra l'$i$-esimo punto ellittico. Il suo grado è $n$, come nella dimostrazione del @thm:fuch-genus-formula. Quindi $m_i$ divide $n$, e ci sono $\frac{n}{m_i}$ punti di questo tipo. Il @thm:brc-riemann-hurwitz dà
$$ 2g' - 2 = n (2h - 2) + \sum_{i=1}^r \frac{n}{m_i} (m_i - 1) , $$
lo stesso numero. Se $\Gamma'$ è normale, il gruppo $\Gamma/\Gamma'$ di ordine $n$ agisce su $H/\Gamma'$, e questa è l'@eq:brc-quotient-rh.
:::

::: solution exr:fuch-prime-principal
Un elemento ellittico di $\operatorname{PSL}(2, \mathbb{Z})$ ha traccia $0$ oppure $\pm 1$. Una matrice $M \equiv \pm I \bmod p$ ha traccia $\pm 2 \bmod p$. Poiché $p \geq 5$ non divide nessuno tra $1, 2, 3$, questi valori non coincidono e $\nu_2 = \nu_3 = 0$. Il gruppo è normale e contiene $T^h$ esattamente quando $p \mid h$. Quindi tutte le cuspidi hanno larghezza $p$, e $\nu_\infty = \frac{\mu}{p} = \frac{p^2 - 1}{2}$ con $\mu = \frac{p (p^2 - 1)}{2}$ dall'@ex:fuch-modular-groups. Quindi
$$ g = 1 + \frac{p (p^2 - 1)}{24} - \frac{p^2 - 1}{4} = 1 + \frac{(p^2 - 1)(p - 6)}{24} . $$
Il genere è $0$ per $p = 5$, $3$ per $p = 7$ e $26$ per $p = 11$.
:::

::: solution exr:fuch-second-area
1. La segnatura è $(g; m_1, \dots, m_r)$ con $m_1 \leq \dots \leq m_r$. Poni $a = \frac{A}{2 \pi} = 2g - 2 + \sum (1 - \frac{1}{m_i}) > 0$. Se $g \geq 1$ oppure $r \geq 5$, allora $a \geq \frac{1}{2}$. Sia $g = 0$. Se $r = 4$, gli $m_i$ non sono tutti uguali a $2$, quindi $a \geq - 2 + \frac{3}{2} + \frac{2}{3} = \frac{1}{6}$. Per $r \leq 2$ non esiste nessuna segnatura. Sia $r = 3$. Se $m_1 \geq 3$, non sono tutti uguali a $3$, quindi $a \geq 1 - \frac{2}{3} - \frac{1}{4} = \frac{1}{12}$. Se $m_1 = m_2 = 2$, il numero è $- \frac{1}{m_3} < 0$, quindi questo caso non si presenta. Se $m_1 = 2$ e $m_2 \geq 5$, allora $a \geq 1 - \frac{1}{2} - \frac{2}{5} = \frac{1}{10}$. Se $m_1 = 2$ e $m_2 = 4$, allora $m_3 \geq 5$ e $a \geq \frac{1}{4} - \frac{1}{5} = \frac{1}{20}$. Se $m_1 = 2$ e $m_2 = 3$, allora $a = \frac{1}{6} - \frac{1}{m_3}$ e $m_3 \geq 7$. Questo vale $\frac{1}{42}$ per $7$, $\frac{1}{24}$ per $8$ e almeno $\frac{1}{18}$ per $m_3 \geq 9$. Quindi i valori minimi sono $\frac{1}{42}$ e $\frac{1}{24}$, cioè le aree $\frac{\pi}{21}$ e $\frac{\pi}{12}$, solo per $(0; 2, 3, 7)$ e $(0; 2, 3, 8)$. Tutte e due sono possibili per la @prop:fuch-triangle-groups.
2. Nella dimostrazione della @prop:fuch-hurwitz-area si ha $\operatorname{Aut}(X) = N/\Gamma$, dove $H/N$ è compatto. Per il @thm:fuch-area l'area di $N$ è $\frac{4 \pi (g - 1)}{|\operatorname{Aut}(X)|} < \frac{4 \pi (g - 1)}{48 (g - 1)} = \frac{\pi}{12}$. Quindi è $\frac{\pi}{21}$ e $|\operatorname{Aut}(X)| = 84 (g - 1)$.
:::

::: solution exr:fuch-klein-modular
1. Poiché $\Gamma(7)$ è normale, ogni elemento di $\operatorname{PSL}(2, \mathbb{Z})$ permuta le orbite di $\Gamma(7)$, e questa applicazione è olomorfa nelle carte. Quindi $G$ agisce su $X = X(7)$. L'azione non è banale, poiché $X(7) \to X(1)$ ha grado $168$. Poiché $G$ è semplice, solo $1$ agisce come identità. Supponi che $X$ sia iperellittica, con una funzione $f$ di grado $2$, e sia $J \neq 1$ l'automorfismo che scambia i due punti di ogni fibra di $f$. Per $h \in \operatorname{Aut}(X)$ la funzione $f \circ h$ è un'applicazione di Möbius di $f$ per la @prop:acrv-hyperelliptic-canonical. Quindi $h$ permuta le fibre di $f$ e commuta con $J$. Se $J \in G$, allora $G$ ha un centro $\neq 1$ e non è semplice. Se $J \notin G$, allora $G$ e $J$ generano un gruppo di ordine $336$. Questo è più di $84 \cdot 2 = 168$. Tutte e due le cose sono impossibili. Quindi $X$ non è iperellittica. Il gruppo agisce sullo spazio $\Omega(X)$ di dimensione $3$, e quindi sulle coordinate dell'applicazione canonica.
2. Abbiamo
$$ B A B^{-1} = \begin{pmatrix} 3 & 0 \\ 0 & 5 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 5 & 0 \\ 0 & 3 \end{pmatrix} = \begin{pmatrix} 15 & 9 \\ 0 & 15 \end{pmatrix} = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = A^2 . $$
Lo stesso vale per le applicazioni lineari. Inoltre $A^7 = 1$, e $3^3 = 27 = -1$, quindi $B^3 = 1$ in $G$. Poiché $A \neq 1$ come applicazione lineare e $A^7 = 1$, è diagonalizzabile con un autovalore $\zeta \neq 1$, $\zeta^7 = 1$. Sia $x$ un autovettore, $y = Bx$ e $z = By$, quindi $Bz = x$. Da $A^2 B x = B A x = \zeta B x$ ottieni $A y = \zeta^4 y$, poiché $A$ è una potenza di $A^2$, $A = (A^2)^4$. Allo stesso modo $A z = \zeta^{16} z = \zeta^2 z$. I tre autovalori sono distinti, quindi $x, y, z$ formano una base.
3. Per $h \in G$ anche la forma $F \circ h$ si annulla su $X$, quindi $F \circ h = \chi(h) F$ con un omomorfismo $\chi \colon G \to \mathbb{C}^*$. Poiché $G$ è semplice e non abeliano, $\chi = 1$. Quindi $F$ è invariante per $A$ e $B$. L'applicazione $A$ moltiplica $x^a y^b z^c$ per $\zeta^{a + 4b + 2c}$. I $15$ monomi di grado $4$ formano cinque orbite rispetto a $B$. Per i rappresentanti $x^4$, $x^3 y$, $x^3 z$, $x^2 y^2$, $x^2 y z$ l'esponente è $4$, $7$, $5$, $10$, $8$, e $B$ lo moltiplica per un'unità modulo $7$. Quindi solo $x^3 y$, $y^3 z$, $z^3 x$ sono invarianti per $A$. Per l'invarianza per $B$ hanno lo stesso coefficiente. Quindi $F = c \, (x^3 y + y^3 z + z^3 x)$ e $X(7)$ è la quartica di Klein.
:::

::: solution exr:fuch-pants
1. Sia la geodetica l'asse immaginario e il segmento vada da $i$ a $e^t i$. La perpendicolare in $i$ è la circonferenza unitaria. La geodetica $L$ le è ortogonale alla distanza $a > 0$ da $i$, a destra. Due perpendicolari distinte di una geodetica non si incontrano, poiché un triangolo con due angoli retti ha area $0$. Quindi $L$ non incontra l'asse. L'inversione $z \mapsto 1/\bar{z}$ lascia invariata $L$, quindi $L$ ha gli estremi $e^{-r}$ e $e^r$ con un certo $r > 0$. Allo stesso modo $M$ ha gli estremi $e^{t - r'}$ e $e^{t + r'}$. Sia $t > t_0 = r + r'$. L'applicazione $w(z) = \frac{z - e^r}{z - e^{-r}}$ manda $L$ sull'asse immaginario e $M$ su una semicirconferenza con estremi $0 < u < v$. La circonferenza $|w| = \sqrt{uv}$ è ortogonale a tutte e due. Incontra $M$ in un punto il cui raggio forma con $\mathbb{R}$ l'angolo $\varphi$, dove $\cos \varphi = \frac{2 \sqrt{uv}}{u + v}$. La lunghezza della perpendicolare comune è
$$ \delta(t) = \int_\varphi^{\pi/2} \frac{d \theta}{\sin \theta} = \operatorname{artanh} \frac{2 \sqrt{uv}}{u + v} . $$
La funzione $\delta$ è continua. Per $t \to t_0$ si ha $u \to 0$, e $v$ ha un limite positivo, quindi $\delta \to 0$. Per $t \to \infty$ sia $u$ sia $v$ tendono a $1$, quindi $\delta \to \infty$. Quindi esiste un $t$ tale che $\delta(t) = c$.

Questa perpendicolare comune $N$ non incontra le altre due perpendicolari, poiché ognuna, come $N$, è ortogonale a $L$ o a $M$, ed è diversa da $N$. Un estremo di $N$ sta tra gli estremi di $M$. Quindi $N$ sta fuori dalla circonferenza unitaria e, allo stesso modo, dentro $|z| = e^t$. Così le sei geodetiche delimitano un esagono con angoli retti.
2. Prendi l'esagono e la sua immagine speculare, e incollali lungo i tre lati che non sono $a, b, c$. In ognuno dei sei vertici due angoli retti formano un angolo piatto. Quindi il bordo è formato da tre geodetiche chiuse con lunghezze $2a, 2b, 2c$. Incolla due di queste paia di pantaloni lungo curve della stessa lunghezza. Attorno a ogni punto i pezzi formano un disco di $H$: due semidischi da un lato, oppure quattro angoli retti, oppure due angoli retti e un semidisco in un vertice. I cambi di queste carte sono isometrie di $H$ che conservano l'orientamento, quindi sono olomorfe. Quindi il risultato $X$ è una superficie di Riemann compatta con una metrica $m$, che è $m_H$ nelle carte. Incolla senza torsione, in modo che i vertici vadano sui vertici. Ci sono $6$ vertici, $12$ lati e $4$ facce. Quindi $2 - 2g = -2$ e $g = 2$.

La metrica $m$ è la metrica iperbolica $m_X = \lambda |dz|$ di $X$. Scrivi $m = e^u m_X$. Tutte e due hanno curvatura $-1$, quindi per l'@eq:unfm-curvature si ha $\Delta u = \lambda^2 (e^{2u} - 1)$. In un massimo di $u$ si ha $\Delta u \leq 0$, quindi lì $u \leq 0$, e in un minimo $u \geq 0$. Quindi $u = 0$.
3. Sia $X = H/\Gamma$. Una geodetica chiusa di lunghezza $l$ di $X$ si solleva a una geodetica di $H$, su cui qualche $g \in \Gamma$ agisce come una traslazione di lunghezza $l$. Quindi $g$ è coniugato a $z \mapsto e^l z$, e $|\operatorname{tr} g| = 2 \cosh \frac{l}{2}$. Poiché $\Gamma$ è numerabile, su $X$ compare solo una quantità numerabile di lunghezze. Per il @thm:unfm-quotients le superfici biolomorfe hanno le stesse lunghezze. Se ci fosse solo una quantità numerabile di superfici di genere $2$ a meno di applicazioni biolomorfe, allora su tutte insieme comparirebbe solo una quantità numerabile di lunghezze. Ma per la parte 2 ogni numero $2a > 0$ compare.
:::

::: solution exr:fuch-compute
1. Il genere è $0$ per $N = 1$-$10$, $12$, $13$, $16$, $18$, $25$. È $1$ per $11$, $14$, $15$, $17$, $19$, $20$, $21$, $24$, $27$, $32$, $36$, $49$. È $2$ per $22$, $23$, $26$, $28$, $29$, $31$, $37$, $50$. È $3$ per $30$, $33$, $34$, $35$, $39$, $40$, $41$, $43$, $45$, $48$. È $4$ per $38$, $44$, $47$ e $5$ per $42$, $46$.
2. Il test `TestGenusFormulas` del pacchetto fa questo confronto per $N \leq 100$ e tutti i numeri coincidono. Per esempio, $N = 50 = 2 \cdot 25$ dà $\mu = 50 \cdot \frac{3}{2} \cdot \frac{6}{5} = 90$. Le soluzioni di $x^2 = -1$ sono $7$ e $43$, quindi $\nu_2 = 2$. Modulo $2$ non esiste soluzione di $x^2 - x + 1 = 0$, quindi $\nu_3 = 0$. I divisori $1, 2, 5, 10, 25, 50$ danno $\nu_\infty = 1 + 1 + 4 + 4 + 1 + 1 = 12$. Il genere è $1 + \frac{90}{12} - \frac{2}{4} - 6 = 2$.
:::

::: solution exr:fuch-lean
Se $|x| \leq \frac{1}{2}$ e $x^2 + y^2 \geq 1$, allora $y^2 \geq 1 - x^2 \geq \frac{3}{4}$. Le due condizioni sono le due parti di `ModularGroup.fd`.

```lean
import Mathlib.NumberTheory.Modular

open scoped MatrixGroups
open UpperHalfPlane

example (z : ℍ) : ∃ g : SL(2, ℤ), g • z ∈ ModularGroup.fd := by
  exact ModularGroup.exists_smul_mem_fd z

example (z : ℍ) (hz : z ∈ ModularGroup.fd) : 3 / 4 ≤ z.im ^ 2 := by
  have h1 : 1 ≤ Complex.normSq (z : ℂ) := hz.1
  have h2 : |z.re| ≤ 1 / 2 := hz.2
  have h3 := abs_le.mp h2
  rw [Complex.normSq_apply] at h1
  simp only [UpperHalfPlane.coe_re, UpperHalfPlane.coe_im] at h1
  nlinarith [h3.1, h3.2]
```
:::
