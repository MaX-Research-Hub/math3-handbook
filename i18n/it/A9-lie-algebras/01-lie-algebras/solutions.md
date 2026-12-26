---
title: Soluzioni
source: content/A9-lie-algebras/01-lie-algebras/solutions.md
source_hash: "2c83bcf4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lalg-opening
1. $\mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1$ e $\mathbf{e}_2 \times \mathbf{e}_1 = -\mathbf{e}_3$, quindi il primo prodotto è $-\mathbf{e}_3$. Il secondo è $\mathbf{0} \times \mathbf{e}_3 = \mathbf{0}$. Dunque il prodotto vettoriale non è associativo.
2. $hf = -f$ e $fh = f$, quindi $[h, f] = -2f$.
3. No. Il prodotto $XY + YX$ è commutativo, non anticommutativo. Con $X = Y = I$ si ottiene $2I$, mentre l'anticommutatività richiederebbe $XX + XX = 0$. Solo in caratteristica $2$ le due condizioni coincidono.
:::

::: answer chk:lalg-definition
1. L'anticommutatività con $y = x$ dà $[x, x] = -[x, x]$, quindi $2[x, x] = 0$. Poiché $2 \ne 0$ in $k$, si ha $[x, x] = 0$.
2. Per la @prop:lalg-jacobi-basis, le terne $i < j < k$ provengono da $\{1, 2, 3, 4\}$, quindi ci sono $\binom{4}{3} = 4$ terne.
3. $[2x + y, x - y] = -2[x, y] + [y, x] = -2y - y = -3y$.
:::

::: answer chk:lalg-classical
1. Le sei matrici $M_{ab} = E_{ba} - E_{ab}$ con $1 \le a < b \le 4$. Una matrice antisimmetrica è determinata dagli elementi sopra la diagonale, quindi formano una base, e $6 = 4 \cdot 3/2$.
2. $[E_{13}, E_{32}] = E_{12} - \delta_{21} E_{33} = E_{12}$, e $[E_{13}, E_{31}] = E_{11} - E_{33}$.
3. $\hat{\mathbf{v}}$ ha righe $(0, -3, 2)$, $(3, 0, -1)$ e $(-2, 1, 0)$. Allora $\hat{\mathbf{v}} \mathbf{v} = (-6 + 6, 3 - 3, -2 + 2) = \mathbf{0}$, come deve essere, poiché $\mathbf{v} \times \mathbf{v} = \mathbf{0}$.
:::

::: answer chk:lalg-ideals
1. No. $[E_{11}, E_{12} - E_{21}] = E_{12} + E_{21}$, che è simmetrica e non nulla, quindi non appartiene a $\mathfrak{so}_2$.
2. Se $z = ax + by$ e $[x, z] = 0$, allora $by = 0$, quindi $b = 0$ e $z = ax$. Allora $[z, y] = ay$, quindi $z$ è centrale solo per $a = 0$. Dunque $Z(L) = 0$.
3. Sì. Contiene $n$, e ogni sottospazio che contiene $n$ è un ideale, poiché ogni parentesi di $\mathfrak{b}_2$ appartiene a $kn$.
:::

::: answer chk:lalg-homomorphisms
1. No. Il determinante non è lineare, poiché $\det(2I) = 4 \ne 2 \det I$.
2. L'applicazione è lineare e conserva i commutatori, poiché i commutatori in $\mathfrak{b}_2$ hanno diagonale nulla e $k \times k$ è abeliano. Il suo nucleo è la retta $kn = \mathfrak{n}_2$.
3. $[L_3, L_2] = -[L_2, L_3] = -L_1$.
:::

::: answer chk:lalg-derivations
1. Sia $z \in Z(L)$ e $x \in L$. Allora $[x, Dz] = D[x, z] - [Dx, z] = 0 - 0 = 0$, quindi $Dz \in Z(L)$.
2. $D[x, y] = [Dx, y] + [x, Dy]$ è una somma di parentesi di Lie, quindi appartiene a $[L, L]$. Poiché $[L, L]$ è generato dalle parentesi di Lie e $D$ è lineare, $D[L, L] \subseteq [L, L]$.
3. Ogni parentesi di Lie è $0$, quindi ogni applicazione lineare è una derivazione, e $\operatorname{Der} L = \mathfrak{gl}(L)$ ha dimensione $n^2$. Ogni $\operatorname{ad} x$ è $0$, quindi l'unica derivazione interna è $0$.
:::

::: answer chk:lalg-representations
1. $\operatorname{ad} x$ manda $x \mapsto 0$ e $y \mapsto y$, quindi la sua matrice ha righe $(0, 0)$ e $(0, 1)$. $\operatorname{ad} y$ manda $x \mapsto -y$ e $y \mapsto 0$, quindi la sua matrice ha righe $(0, 0)$ e $(-1, 0)$.
2. No. Ogni elemento agisce come $0$, quindi ogni retta è un sottomodulo.
3. L'applicazione non è lineare in $x$, poiché $2x$ agisce come $4$ volte l'azione di $x$. Anche la regola della parentesi non vale. Supponiamo che $\mathfrak{sl}_2$ agisca su $V = W = k^2$ in caratteristica diversa da $2$. Su $\mathbf{e}_2 \otimes \mathbf{e}_2$, applicare $f$ e poi $e$ dà $\mathbf{0}$, mentre applicare $e$ e poi $f$ dà $\mathbf{e}_2 \otimes \mathbf{e}_2$. Quindi la differenza è $-\mathbf{e}_2 \otimes \mathbf{e}_2$, mentre $h = [e, f]$ dà $(-\mathbf{e}_2) \otimes (-\mathbf{e}_2) = \mathbf{e}_2 \otimes \mathbf{e}_2$.
:::

::: answer chk:lalg-matrix-groups
1. $e^{tL_3}$ ha righe $(\cos t, -\sin t, 0)$, $(\sin t, \cos t, 0)$ e $(0, 0, 1)$, la rotazione di $t$ attorno all'asse $z$. Le sue colonne sono ortonormali e il suo determinante è $\cos^2 t + \sin^2 t = 1$.
2. $\det e^{X} = e^{\operatorname{tr} X} \ne 0$, poiché la funzione esponenziale non ha zeri.
3. $t^2 [e, f] = t^2 h$.
:::

## Esercizi

::: solution exr:lalg-cross-basis
Per $(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ i tre termini sono $\mathbf{e}_1 \times (\mathbf{e}_2 \times \mathbf{e}_3) = \mathbf{e}_1 \times \mathbf{e}_1 = \mathbf{0}$, $\mathbf{e}_2 \times (\mathbf{e}_3 \times \mathbf{e}_1) = \mathbf{e}_2 \times \mathbf{e}_2 = \mathbf{0}$ e $\mathbf{e}_3 \times (\mathbf{e}_1 \times \mathbf{e}_2) = \mathbf{e}_3 \times \mathbf{e}_3 = \mathbf{0}$. La somma è $\mathbf{0}$.

Per $(\mathbf{e}_1, \mathbf{e}_1, \mathbf{e}_2)$ i termini sono $\mathbf{e}_1 \times \mathbf{e}_3 = -\mathbf{e}_2$, $\mathbf{e}_1 \times (\mathbf{e}_2 \times \mathbf{e}_1) = \mathbf{e}_1 \times (-\mathbf{e}_3) = \mathbf{e}_2$ e $\mathbf{e}_2 \times \mathbf{0} = \mathbf{0}$. Anche questa volta la somma è $\mathbf{0}$.

Il prodotto vettoriale è bilineare con $\mathbf{u} \times \mathbf{u} = \mathbf{0}$ (@prop:cross-rules). Quindi la @prop:lalg-jacobi-basis si applica con $n = 3$. L'unica terna $i < j < k$ è $(1, 2, 3)$ e la prima verifica la copre.
:::

::: solution exr:lalg-b2-table
1. Per l'@eq:lalg-matrix-units, $[a, n] = n$, $[a, d] = 0$ e $[n, d] = E_{12} E_{22} - E_{22} E_{12} = n$. Con $[u, u] = 0$ e l'anticommutatività, la tabella è: $[a, a] = 0$, $[a, n] = n$, $[a, d] = 0$; $[n, a] = -n$, $[n, n] = 0$, $[n, d] = n$; $[d, a] = 0$, $[d, n] = -n$, $[d, d] = 0$.
2. $c_{12}^{2} = 1$, $c_{21}^{2} = -1$, $c_{23}^{2} = 1$ e $c_{32}^{2} = -1$. Tutte le altre costanti sono $0$.
3. Ogni parentesi è un multiplo di $n$, e $[a, n] = n$, quindi $[\mathfrak{b}_2, \mathfrak{b}_2] = kn = \mathfrak{n}_2$. Per $u = \alpha a + \beta n + \gamma d$, si ha $[a, u] = \beta n$ e $[n, u] = (\gamma - \alpha) n$. Dunque $u$ è centrale esattamente quando $\beta = 0$ e $\alpha = \gamma$, e $Z(\mathfrak{b}_2) = kI$.
:::

::: solution exr:lalg-dimensions
Con $n(n - 1)/2$: $\dim \mathfrak{so}_2 = 1$, $\dim \mathfrak{so}_3 = 3$ e $\dim \mathfrak{so}_4 = 6$. Con $n(2n + 1)$: $\dim \mathfrak{sp}_4 = 10$, $\dim \mathfrak{sp}_6 = 21$ e $\dim \mathfrak{sp}_8 = 36$. Inoltre $\dim \mathfrak{so}_5 = 5 \cdot 4/2 = 10 = \dim \mathfrak{sp}_4$, e $\dim \mathfrak{so}_6 = 6 \cdot 5/2 = 15 = 4^2 - 1 = \dim \mathfrak{sl}_4$. I conti per $\mathfrak{so}$ presuppongono che la caratteristica non sia $2$.
:::

::: solution exr:lalg-dual-module
1. Sia $\mathbf{e}_1, \dots, \mathbf{e}_n$ la base standard, quindi $\varphi_j(\mathbf{e}_i) = \delta_{ij}$. Allora $(x\varphi_j)(\mathbf{e}_i) = -\varphi_j(x\mathbf{e}_i) = -x_{ji}$. Dunque $x\varphi_j = \sum_i (-x_{ji}) \varphi_i$ e l'elemento $(i, j)$ della matrice è $-x_{ji}$. Questa è la matrice $-x^{\mathsf T}$.
2. L'applicazione è lineare. Inoltre $[-x^{\mathsf T}, -y^{\mathsf T}] = x^{\mathsf T} y^{\mathsf T} - y^{\mathsf T} x^{\mathsf T} = (yx - xy)^{\mathsf T} = -[x, y]^{\mathsf T}$, che è l'immagine di $[x, y]$. Lo stesso calcolo dà $[x^{\mathsf T}, y^{\mathsf T}] = -[x, y]^{\mathsf T}$. Per $x = e$ e $y = f$ si ha $[e, f]^{\mathsf T} = h$ mentre $[e^{\mathsf T}, f^{\mathsf T}] = [f, e] = -h$. Questi differiscono quando la caratteristica non è $2$, quindi $x \mapsto x^{\mathsf T}$ non è un omomorfismo.
:::

::: solution exr:lalg-dim-two
1. Siano $u, v$ una base. Ogni parentesi è un multiplo di $[u, v]$, come nella dimostrazione della @prop:lalg-dim-two, e $[u, v] \ne 0$ poiché $L$ non è abeliana. Quindi $[L, L] = k[u, v]$, una retta. Sia $y = [u, v]$.
2. Poiché $[x, y] \in [L, L] = ky$, si ha $[x, y] = cy$. Se $c = 0$, allora $[x, y] = 0$ e ogni parentesi, essendo un multiplo di $[x, y]$, è $0$. Ciò contraddice l'ipotesi, quindi $c \ne 0$.
3. Poniamo $x' = c^{-1} x$. Allora $x', y$ è una base e $[x', y] = y$.
4. Un isomorfismo $\phi$ soddisfa $\phi[x, y] = [\phi x, \phi y]$, quindi manda $[L, L]$ su $[L', L']$. L'algebra abeliana ha $[L, L] = 0$, mentre l'altra ha $[L, L]$ di dimensione $1$.
:::

::: solution exr:lalg-so3-cross
Per ogni $\mathbf{u}$,
$$ [\hat{\mathbf{v}}, \hat{\mathbf{w}}] \mathbf{u} = \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) - \mathbf{w} \times (\mathbf{v} \times \mathbf{u}) = \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) . $$
Per l'@eq:lalg-cross-jacobi con le lettere $\mathbf{v}$, $\mathbf{w}$, $\mathbf{u}$, il secondo membro è $-\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{v} \times \mathbf{w}) \times \mathbf{u}$. Questo è $\widehat{\mathbf{v} \times \mathbf{w}}\, \mathbf{u}$. Due matrici che coincidono su ogni vettore sono uguali.
:::

::: solution exr:lalg-derived-gl
1. Sempre $[\mathfrak{sl}_n, \mathfrak{sl}_n] \subseteq \mathfrak{sl}_n$. Sia $i \ne l$. Per $n \ge 3$ scegliamo $j$ diverso da $i$ e $l$. Allora $E_{ij}$ e $E_{jl}$ hanno traccia $0$, e $[E_{ij}, E_{jl}] = E_{il} - \delta_{li} E_{jj} = E_{il}$. Inoltre $[E_{ij}, E_{ji}] = E_{ii} - E_{jj}$. Queste matrici generano $\mathfrak{sl}_n$, per il conteggio nella dimostrazione della @prop:lalg-derived-gl.
2. Per l'@eq:lalg-sl2-table le parentesi di vettori della base sono multipli di $2e$, $-2f$ e $h$. Se $2 \ne 0$, allora $e$, $f$, $h$ appartengono a $[\mathfrak{sl}_2, \mathfrak{sl}_2]$. Se $2 = 0$, ogni parentesi è un multiplo di $h$, e $[e, f] = h \ne 0$, quindi l'algebra derivata è $kh$.
3. Sia $n \ge 2$. La dimostrazione del centro nella @prop:lalg-derived-gl usa solo le unità matriciali $E_{ij}$ con $i \ne j$, che appartengono a $\mathfrak{sl}_n$. Quindi un elemento di $\mathfrak{sl}_n$ che commuta con $\mathfrak{sl}_n$ è una matrice scalare $cI$ con $\operatorname{tr}(cI) = nc = 0$. Se la caratteristica non divide $n$, ciò impone $c = 0$. Se la divide, ogni $cI$ ha traccia $0$ ed è centrale, quindi $Z(\mathfrak{sl}_n) = kI$.
:::

::: solution exr:lalg-heisenberg-center
1. Per $u = \alpha x + \beta y + \gamma z$, si ha $[x, u] = \beta z$ e $[y, u] = -\alpha z$. Quindi $u$ è centrale esattamente quando $\alpha = \beta = 0$, e $Z(L) = kz$. Ogni parentesi è un multiplo di $z$, e $[x, y] = z$, quindi $[L, L] = kz$.
2. In $L$, $[L, L] \subseteq Z(L)$. In $\mathfrak{b}_2$, $[\mathfrak{b}_2, \mathfrak{b}_2] = kn$ e $Z(\mathfrak{b}_2) = kI$ per l'@exr:lalg-b2-table, e $n \notin kI$. Un isomorfismo $\phi$ manda l'algebra derivata nell'algebra derivata. Manda anche il centro nel centro, poiché $[\phi u, \phi w] = \phi[u, w]$ e $\phi$ è suriettivo. Quindi conserva la proprietà $[L, L] \subseteq Z(L)$, e $L \not\cong \mathfrak{b}_2$.
:::

::: solution exr:lalg-der-two
Sia $D$ lineare con $Dx = ax + by$ e $Dy = cx + dy$. La regola per le coppie $(x, x)$ e $(y, y)$ vale poiché entrambi i membri sono $0$, e la coppia $(y, x)$ segue da $(x, y)$ per anticommutatività. Per $(x, y)$, $D[x, y] = Dy = cx + dy$, e
$$ [Dx, y] + [x, Dy] = a[x, y] + d[x, y] = (a + d) y . $$
Quindi $c = 0$ e $a = 0$. Le derivazioni sono le applicazioni $Dx = by$, $Dy = dy$ con $b$ e $d$ liberi, uno spazio di dimensione $2$.

Ora $\operatorname{ad} x$ manda $x \mapsto 0$ e $y \mapsto y$, cioè $b = 0$, $d = 1$. E $\operatorname{ad} y$ manda $x \mapsto -y$ e $y \mapsto 0$, cioè $b = -1$, $d = 0$. Quindi la derivazione con parametri $b, d$ è $d \operatorname{ad} x - b \operatorname{ad} y$, e ogni derivazione è interna.
:::

::: solution exr:lalg-gl-split
1. Scriviamo $\pi(x) = x - \tfrac{1}{n}(\operatorname{tr} x) I$, che ha traccia $0$. L'applicazione $\Phi(x) = (\pi(x), \operatorname{tr} x)$ è lineare e $(y, c) \mapsto y + \tfrac{c}{n} I$ è una sua inversa. Poiché $I$ è centrale, $[\pi(x), \pi(x')] = [x, x']$. Dato che $[x, x']$ ha traccia $0$, si ha $\pi[x, x'] = [x, x']$ e $\operatorname{tr}[x, x'] = 0$. Quindi $\Phi[x, x'] = ([x, x'], 0) = ([\pi x, \pi x'], [\operatorname{tr} x, \operatorname{tr} x'])$, con il commutatore in $\mathfrak{sl}_n \times k$.
2. Per la @prop:lalg-derived-gl, che vale su ogni campo, $[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$ ha dimensione $3$. In $\mathfrak{sl}_2 \times k$ il commutatore è $([y, y'], 0)$, quindi l'algebra derivata è $[\mathfrak{sl}_2, \mathfrak{sl}_2] \times 0 = kh \times 0$ per l'@exr:lalg-derived-gl. Ha dimensione $1$. Un isomorfismo conserva la dimensione dell'algebra derivata, quindi le algebre non sono isomorfe. L'applicazione del punto 1 non è definita qui, poiché $n = 2 = 0$ in $k$.
:::

::: solution exr:lalg-sl2-simple
1. Per l'@eq:lalg-sl2-table, $[h, e] = 2e$, $[h, h] = 0$ e $[h, f] = -2f$. I valori $2$, $0$, $-2$ sono distinti quando $2 \ne 0$, poiché $2 - (-2) = 4$.
2. $[h, x] = 2ae - 2cf$ e $[h, [h, x]] = 4ae + 4cf$. Entrambi appartengono a $I$. Allora $[h, [h, x]] + 2[h, x] = 8ae$ e $[h, [h, x]] - 2[h, x] = 8cf$ appartengono a $I$. Poiché $8 \ne 0$, $ae \in I$ e $cf \in I$, e quindi $bh = x - ae - cf \in I$.
3. Se $x \ne 0$, uno tra $a$, $b$, $c$ non è $0$, quindi uno tra $e$, $h$, $f$ appartiene a $I$. Se $e \in I$, allora $h = [e, f] \in I$ e $f = -\tfrac12 [h, f] \in I$. Se $f \in I$, allora $h = [e, f] \in I$ e $e = \tfrac12 [h, e] \in I$. Se $h \in I$, allora $e = \tfrac12 [h, e]$ e $f = -\tfrac12 [h, f]$ appartengono a $I$. In ogni caso $I = \mathfrak{sl}_2$. Poiché $\mathfrak{sl}_2$ non è abeliano, è semplice.
4. In caratteristica $2$, $[e, f] = h$, $[e, h] = -[h, e] = -2e = 0$ e $[f, h] = 2f = 0$. Queste sono le parentesi $[x, y] = z$, $[x, z] = 0$, $[y, z] = 0$ della @def:lalg-heisenberg.
:::

::: solution exr:lalg-so4
1. L'applicazione $(a, b, M) \mapsto aM - Mb$ è lineare in $(a, b)$ e in $M$. Per $(a, b)$ e $(a', b')$,
$$ \rho(a, b)\rho(a', b')M - \rho(a', b')\rho(a, b)M = (aa' - a'a)M - M(bb' - b'b) , $$
poiché i termini $aMb'$ e $a'Mb$ si cancellano. Questo è $\rho([a, a'], [b, b'])M$, e $([a, a'], [b, b'])$ è il commutatore in $\mathfrak{sl}_2 \times \mathfrak{sl}_2$.
2. $\beta$ è bilineare e simmetrica poiché $\operatorname{tr}(MN) = \operatorname{tr}(NM)$. Se $M$ ha autovalori $\lambda$ e $\mu$, allora $\beta(M, M) = (\lambda + \mu)^2 - \lambda^2 - \mu^2 = 2\lambda\mu = 2 \det M$. Nella base $E_{11}, E_{12}, E_{21}, E_{22}$, gli unici valori non nulli su coppie di elementi della base sono $\beta(E_{11}, E_{22}) = \beta(E_{22}, E_{11}) = 1$ e $\beta(E_{12}, E_{21}) = \beta(E_{21}, E_{12}) = -1$. Questa matrice ha determinante $1$, quindi $\beta$ è non degenere.
3. $\operatorname{tr}(M \operatorname{adj} N) = \operatorname{tr} M \operatorname{tr} N - \operatorname{tr}(MN) = \beta(M, N)$. Quindi
$$ \beta(aM - Mb, M) = \operatorname{tr}(aM \operatorname{adj} M) - \operatorname{tr}(b (\operatorname{adj} M) M) = (\det M)(\operatorname{tr} a - \operatorname{tr} b) = 0 . $$
4. Poniamo $x = \rho(a, b)$ ed espandiamo $\beta(x(M + N), M + N) = 0$ usando il punto 3. I termini contenenti solo $M$ o solo $N$ si annullano, quindi $\beta(xM, N) + \beta(xN, M) = 0$. Per simmetria questa è la condizione della @def:lalg-classical, quindi $x \in \mathfrak{so}(W, \beta)$. Se $\rho(a, b) = 0$, allora $M = I$ dà $a = b$, e quindi $aM = Ma$ per ogni $M$. Per la @prop:lalg-derived-gl, $a$ è una matrice scalare, e $\operatorname{tr} a = 0$ dà $a = 0$. Quindi $\rho$ è iniettiva. Entrambe le algebre hanno dimensione $6$, per la @prop:lalg-classical-dimensions, quindi $\rho$ è un isomorfismo. Su $\mathbb{C}$ l'algebra di una forma simmetrica non degenere su uno spazio di dimensione $4$ è una copia di $\mathfrak{so}_4$, per l'osservazione sulle matrici congruenti nella Sezione 1.3.
:::

::: solution exr:lalg-heisenberg-der
Scriviamo $Dx = a_1 x + a_2 y + a_3 z$, $Dy = b_1 x + b_2 y + b_3 z$ e $Dz = c_1 x + c_2 y + c_3 z$. Per la coppia $(x, y)$, $Dz = [Dx, y] + [x, Dy] = a_1 z + b_2 z$, poiché $z$ è centrale. Quindi $Dz = (a_1 + b_2) z$. Per le coppie $(x, z)$ e $(y, z)$ entrambi i membri sono $0$, poiché $[x, z] = [y, z] = 0$ e $Dz \in kz$. Le derivazioni sono quindi le applicazioni con $a_1, a_2, a_3, b_1, b_2, b_3$ liberi e $Dz = (a_1 + b_2) z$. Questo è uno spazio di dimensione $6$, in accordo con il risultato dell'@alg:lalg-derivations.

Per $u = \alpha x + \beta y + \gamma z$, $\operatorname{ad} u$ manda $x \mapsto -\beta z$, $y \mapsto \alpha z$ e $z \mapsto 0$. Quindi le derivazioni interne sono le applicazioni con $a_1 = a_2 = b_1 = b_2 = 0$, uno spazio di dimensione $2$.

Ogni derivazione manda $kz$ in sé stessa, quindi induce un'applicazione lineare $\bar D$ di $L/kz$, con $\bar D \bar x = a_1 \bar x + a_2 \bar y$ e $\bar D \bar y = b_1 \bar x + b_2 \bar y$. I quattro elementi $a_1, a_2, b_1, b_2$ sono liberi, quindi ogni matrice in $\mathfrak{gl}_2$ si realizza. Il nucleo è l'insieme delle derivazioni con $a_1 = a_2 = b_1 = b_2 = 0$, che è lo spazio delle derivazioni interne.
:::

::: solution exr:lalg-so3-sl2r
1. Per $y \in L$, $\operatorname{ad} \phi(x)(\phi y) = [\phi x, \phi y] = \phi[x, y]$. Quindi $\operatorname{ad} \phi(x) = \phi \circ \operatorname{ad} x \circ \phi^{-1}$. Applicazioni simili hanno lo stesso polinomio caratteristico e gli stessi autovalori.
2. $[h, e] = 2e$ con $e \ne 0$.
3. Per la @prop:lalg-so3-cross e il punto 1, basta lavorare in $\mathbb{R}^3$ con il prodotto vettoriale, dove $\operatorname{ad} \mathbf{v}$ è $\mathbf{w} \mapsto \mathbf{v} \times \mathbf{w}$. Supponiamo $\mathbf{v} \times \mathbf{w} = \lambda \mathbf{w}$ con $\lambda$ reale e $\mathbf{w} \ne \mathbf{0}$. Prendiamo il prodotto scalare con $\mathbf{w}$: $\lambda\, \mathbf{w} \cdot \mathbf{w} = (\mathbf{v} \times \mathbf{w}) \cdot \mathbf{w} = 0$. Poiché $\mathbf{w} \cdot \mathbf{w} > 0$, si ha $\lambda = 0$.

Un isomorfismo $\phi : \mathfrak{sl}_2(\mathbb{R}) \to \mathfrak{so}_3$ fornirebbe un elemento $\phi(h)$ il cui $\operatorname{ad}$ ha autovalore reale $2$, per i punti 1 e 2. Il punto 3 esclude questa possibilità.
:::

::: solution exr:lalg-dim-three
Innanzitutto l'elenco non contiene ripetizioni. Le algebre derivate hanno dimensione $0$ per il punto 1, $1$ per i punti 2 e 3, $2$ per i punti 4 e 5 e $3$ per il punto 6. Nel punto 2 l'algebra derivata $kz$ è centrale, mentre nel punto 3 è $ky$ con $[x, y] = y \ne 0$. I punti 4 e 5 sono confrontati alla fine del caso $\dim L' = 2$. Ciascun punto dà un'algebra di Lie per la @prop:lalg-jacobi-basis, con un unico test su $x, y, z$. Per il punto 4 il test è $[x, 0] + [y, -y - z] + [z, y] = 0$, e per il punto 5 è lo stesso con $az$ al posto di $y + z$.

Caso $\dim L' = 0$. Allora $L$ è abeliana.

Caso $\dim L' = 1$, con $L' = \mathbb{C} w$. Ogni parentesi è un multiplo di $w$. Supponiamo dapprima che $w$ sia centrale. Scegliamo $u, v$ con $[u, v] = w$. Se $w = \alpha u + \beta v$, allora $0 = [u, w] = \beta w$ e $0 = [v, w] = -\alpha w$, quindi $w = 0$, il che è falso. Dunque $u, v, w$ è una base con le parentesi dell'algebra di Heisenberg. Supponiamo ora che $w$ non sia centrale, e scegliamo $x$ con $[x, w] \ne 0$. Allora $[x, w] = cw$ con $c \ne 0$, e dopo aver riscalato $x$, si ha $[x, w] = w$. L'applicazione $\operatorname{ad} x$ ha immagine $\mathbb{C} w$, quindi il suo nucleo è un piano contenente $x$. Scegliamo $z_0$ in esso con $x, z_0$ linearmente indipendenti, e poniamo $[w, z_0] = \gamma w$. Allora $z = z_0 + \gamma x$ soddisfa $[x, z] = 0$ e $[w, z] = \gamma w - \gamma w = 0$. I vettori $x, w, z$ formano una base, poiché $w$ non appartiene al nucleo di $\operatorname{ad} x$. Dunque $z$ è centrale, e $x, w, z$ ha le parentesi di $L_2 \times \mathbb{C}$.

Caso $\dim L' = 2$. Anzitutto, $L'$ è abeliana. Ciascun elemento di $L'$ è una somma di parentesi di Lie, e $\operatorname{tr} \operatorname{ad}[u, v] = \operatorname{tr}[\operatorname{ad} u, \operatorname{ad} v] = 0$, quindi $\operatorname{ad} u$ ha traccia $0$ per $u \in L'$. Se $L'$ non fosse abeliana, per la @prop:lalg-dim-two ammette una base $y, z$ con $[y, z] = z$. L'applicazione $\operatorname{ad} y$ manda $L$ in $L'$, quindi la sua traccia è la traccia della sua restrizione a $L'$, che manda $y \mapsto 0$ e $z \mapsto z$. Tale traccia è $1 \ne 0$, una contraddizione.

Scegliamo ora $x \notin L'$, cosicché $L = \mathbb{C} x \oplus L'$. Poiché $L'$ è abeliana, $L' = [L, L] = [x, L']$. Quindi la restrizione $A$ di $\operatorname{ad} x$ a $L'$ manda $L'$ su $L'$ ed è invertibile. Se $A$ non è diagonalizzabile, essa possiede una base di Jordan $y, z$ con $Ay = \lambda y$ e $Az = y + \lambda z$, dove $\lambda \ne 0$. Sostituiamo $x$ con $\lambda^{-1} x$ e $y$ con $\lambda^{-1} y$. Questo dà l'algebra 4. Se $A$ è diagonalizzabile con autovalori $\lambda$ e $\mu$, entrambi non nulli, sostituiamo $x$ con $\lambda^{-1} x$. Questo dà l'algebra 5 con $a = \mu/\lambda$. Scambiando i ruoli di $\lambda$ e $\mu$ si ottiene $1/a$.

Per confrontare, sia $\phi : L \to M$ un isomorfismo tra due di queste algebre. Manda $L'$ su $M'$, e $\phi(x) = cx_M + m$ con $c \ne 0$ e $m \in M'$. Poiché $M'$ è abeliana, $\operatorname{ad} \phi(x)$ ristretta a $M'$ è $c$ volte la restrizione di $\operatorname{ad} x_M$. Quindi $A_L$ è simile a $c A_M$. Un blocco di Jordan non è simile a una matrice diagonale, quindi l'algebra 4 è diversa da ogni $L_a$. Inoltre $\operatorname{diag}(1, a)$ è simile a $c \operatorname{diag}(1, b)$ esattamente quando $\{1, a\} = \{c, cb\}$, cioè quando $b = a$ oppure $b = 1/a$.

Caso $\dim L' = 3$, quindi $L' = L$. Se $z \ne 0$ fosse centrale, $L/\mathbb{C} z$ sarebbe un'algebra di Lie di dimensione $2$ uguale alla propria algebra derivata. Questo è impossibile, poiché in dimensione $2$ ogni parentesi è un multiplo di un'unica parentesi. Quindi $Z(L) = 0$, e ogni $\operatorname{ad} x$ con $x \ne 0$ è non nulla. Ogni $\operatorname{ad} x$ ha traccia $0$, come nel caso precedente, e $\operatorname{ad} x(x) = 0$. Quindi i suoi autovalori sono $0$, $\lambda$, $-\lambda$ per un qualche $\lambda \in \mathbb{C}$.

Supponiamo che qualche $x$ abbia $\lambda \ne 0$. Dopo un riscalamento, $\lambda = 2$. Siano $y$ e $z$ autovettori per $2$ e $-2$. Allora $x, y, z$ è una base e il nucleo di $\operatorname{ad} x$ è $\mathbb{C} x$. Per l'@eq:lalg-jacobi-leibniz, $[x, [y, z]] = [2y, z] + [y, -2z] = 0$, quindi $[y, z] = cx$. Se $c = 0$, allora $L' = \mathbb{C} y + \mathbb{C} z$, il che è falso. Poniamo $e = c^{-1} y$, $h = x$ e $f = z$. Allora $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$, quindi $L \cong \mathfrak{sl}_2$.

Supponiamo invece che $\lambda = 0$ per ogni $x$. Allora ogni $\operatorname{ad} x$ è nilpotente. Prendiamo $x \ne 0$. Se $\operatorname{ad} x$ ha rango $2$, il suo nucleo è $\mathbb{C} x$ ed è un unico blocco di Jordan di dimensione $3$. Allora l'immagine di $(\operatorname{ad} x)^2$ è il suo nucleo $\mathbb{C} x$. Quindi qualche $v$ soddisfa $[x, [x, v]] = x$. Poniamo $w = [x, v]$: allora $[w, x] = -x$ e $\operatorname{ad} w$ ha autovalore $-1$, una contraddizione. Se $\operatorname{ad} x$ ha rango $1$, la sua immagine è una retta $\mathbb{C} u$ con $u = [x, v]$. Se $u = dx$, allora $\operatorname{ad} v$ ha autovalore $-d \ne 0$ su $x$, una contraddizione. Altrimenti $[x, u] = 0$, poiché un'applicazione nilpotente di rango $1$ annulla la sua immagine. Allora $x, u, v$ è una base. Scriviamo $[u, v] = \alpha x + \beta u + \gamma v$. L'applicazione $\operatorname{ad} u$ annulla $x$ e $u$ e manda $v$ in $[u, v]$, quindi la sua traccia è $\gamma$ e $\gamma = 0$. Ora ogni parentesi di Lie appartiene al sottospazio generato da $u$ e $x$, quindi $\dim L' \le 2$, una contraddizione.
:::

::: solution exr:lalg-su2
1. Dalla serie della @def:matrix-exponential, $(e^{tx})^{*} = e^{tx^{*}} = e^{-tx} = (e^{tx})^{-1}$. Per la @prop:lalg-det-exp, $\det e^{tx} = e^{t \operatorname{tr} x} = 1$. Quindi $e^{tx} \in SU(2)$. Le condizioni sono lineari reali, dunque $\mathfrak{su}_2$ è uno spazio reale. È chiuso rispetto alla parentesi: $[x, y]^{*} = [y^{*}, x^{*}] = [-y, -x] = -[x, y]$, e $\operatorname{tr}[x, y] = 0$. Una matrice in $\mathfrak{su}_2$ ha righe $(ia, b + ic)$ e $(-b + ic, -ia)$ con $a, b, c$ reali, quindi la dimensione è $3$.
2. $\sigma_1 \sigma_2 = i\sigma_3$ e $\sigma_2 \sigma_1 = -i\sigma_3$, quindi $[\sigma_1, \sigma_2] = 2i\sigma_3$. Allo stesso modo $[\sigma_2, \sigma_3] = 2i\sigma_1$ e $[\sigma_3, \sigma_1] = 2i\sigma_2$. Allora $[u_1, u_2] = (-\tfrac{i}{2})^2 \cdot 2i\sigma_3 = -\tfrac{i}{2}\sigma_3 = u_3$, e le altre due regole seguono nello stesso modo.
3. $u_1$ ha righe $(0, -\tfrac{i}{2})$ e $(-\tfrac{i}{2}, 0)$. $u_2$ ha righe $(0, -\tfrac12)$ e $(\tfrac12, 0)$. $u_3 = \operatorname{diag}(-\tfrac{i}{2}, \tfrac{i}{2})$. Questi sono i casi $c = -\tfrac12$, $b = -\tfrac12$ e $a = -\tfrac12$ del punto 1, quindi formano una base. L'applicazione lineare che manda $u_k \mapsto L_k$ conserva le parentesi $[L_1, L_2] = L_3$, $[L_2, L_3] = L_1$ e $[L_3, L_1] = L_2$, quindi è un isomorfismo su $\mathfrak{so}_3$.
4. $-I$ è unitaria con $\det(-I) = 1$ e commuta con tutto. Sia $g \in SO(3)$ centrale. Commuta con $R_1 = \operatorname{diag}(1, -1, -1)$, quindi manda in sé l'autospazio $\mathbb{R} \mathbf{e}_1$ di $R_1$. Con $\operatorname{diag}(-1, 1, -1)$ e $\operatorname{diag}(-1, -1, 1)$ vale lo stesso per $\mathbf{e}_2$ e $\mathbf{e}_3$. Quindi $g = \operatorname{diag}(d_1, d_2, d_3)$ con $d_i = \pm 1$. La matrice $P$ con $P\mathbf{e}_1 = \mathbf{e}_2$, $P\mathbf{e}_2 = \mathbf{e}_3$, $P\mathbf{e}_3 = \mathbf{e}_1$ appartiene a $SO(3)$. Allora $gP\mathbf{e}_1 = d_2 \mathbf{e}_2$ e $Pg\mathbf{e}_1 = d_1 \mathbf{e}_2$, quindi $d_1 = d_2$, e nello stesso modo $d_2 = d_3$. Poiché $\det(-I) = -1$ per matrici $3 \times 3$, $g = I$. Un isomorfismo di gruppi manda il centro sul centro, ma il centro di $SU(2)$ ha almeno i due elementi $\pm I$, mentre quello di $SO(3)$ ne ha solo uno.
:::

::: solution exr:lalg-sl3-compute
Delle $64$ coppie ordinate, $42$ hanno parentesi non nulla. Le altre sono le $8$ coppie $(u, u)$, le coppie $(h_1, h_2)$ e $(h_2, h_1)$, e $12$ coppie ordinate di unità matriciali, come $[E_{12}, E_{13}] = 0$. Ci sono $44$ costanti non nulle. Ogni parentesi non nulla ha una costante non nulla, tranne $[E_{13}, E_{31}] = h_1 + h_2$ e $[E_{31}, E_{13}] = -h_1 - h_2$, che ne hanno due. I valori non nulli sono $1$, $-1$, $2$ e $-2$. Per esempio $[h_1, E_{12}] = 2E_{12}$, $[h_1, E_{13}] = E_{13}$ e $[E_{12}, E_{21}] = h_1$. Allora l'@alg:lalg-jacobi verifica tutte le $512$ terne ordinate e non trova alcun fallimento. Il test `TestSL3Jacobi` in `examples/A9/brackets` controlla questi conteggi.
:::

::: solution exr:lalg-cross-lean (Soluzione)
```lean
import Mathlib

open Matrix

example (u v w : Fin 3 → ℝ) :
    u ⨯₃ (v ⨯₃ w) + v ⨯₃ (w ⨯₃ u) + w ⨯₃ (u ⨯₃ v) = 0 := by
  exact jacobi_cross u v w
```

Il termine `jacobi_cross u v w` è l'@eq:lalg-cross-jacobi in Mathlib.
:::
