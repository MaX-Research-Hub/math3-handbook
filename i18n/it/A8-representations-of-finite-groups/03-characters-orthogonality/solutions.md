---
title: Soluzioni
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/solutions.md
source_hash: "cf9a2c30"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:chor-opening
1. Sulle classi di $1$, $r^2$, $\{r, r^3\}$, $\{s, sr^2\}$ e $\{sr, sr^3\}$ vale $2, -2, 0, 0, 0$. Una rotazione di un angolo retto e ogni riflessione hanno traccia $0$.
2. Per il punto 4 della @prop:chor-basic, $\rho(g) = cI$ con $3c = -3$. Quindi $\rho(g) = -I$.
3. No. Ogni $g \in S_3$ è coniugato a $g^{-1}$, quindi $\chi(g)$ è reale. I suoi autovalori sono radici cubiche di $1$ oppure radici quadrate di $1$. Una somma reale $a + b\omega + c\bar\omega$ di radici cubiche ha $b = c$, quindi è uguale ad $a - b$. In entrambi i casi $\chi(g)$ è un numero intero.
:::

::: answer chk:chor-constructions
1. Per la @prop:chor-constructions vale $\chi\overline{\chi} = |\chi|^2$, cioè $4, 0, 1$.
2. $\operatorname{sgn}^2 = 1$, il carattere banale.
3. $\dim \Lambda^2 V = n(n-1)/2$, che è $0$ esattamente quando $n \le 1$.
:::

::: answer chk:chor-orthogonality
1. Le classi di $Q_8$ sono $\{1\}$, $\{-1\}$, $\{\pm i\}$, $\{\pm j\}$ e $\{\pm k\}$, e $\chi = 2, -2, 0, 0, 0$. Quindi $\langle \chi, \chi \rangle = \frac{1}{8}(4 + 4) = 1$.
2. $3 = \sum a_i^2$ impone tre degli $a_i$ uguali a $1$. Quindi $V$ è somma di tre rappresentazioni irriducibili a due a due non equivalenti.
3. I suoi prodotti scalari con $1$, $\operatorname{sgn}$ e il piano sono $0$, $0$ e $\frac{1}{6}(8 + 0 + 2 \cdot 2) = 2$. Quindi è la somma di due copie del piano.
:::

::: answer chk:chor-decompose
1. Il carattere è $3, 1, 3, 0, 1$. I suoi prodotti scalari con la tabella sono $1, 0, 1, 0, 0$, quindi è $1 + \chi_2$.
2. Per il @thm:chor-irreducibility e la sua dimostrazione, $\langle \chi, \chi \rangle = \sum a_i^2$ con $a_i$ interi.
3. Per il @cor:chor-regular, $|G| = 1 + 1 + 1 + 9 = 12$. Il gruppo $A_4$ è un esempio.
:::

::: answer chk:chor-basis
1. $D_4$ ha $5$ classi, quindi $5$ caratteri irriducibili. Cinque quadrati positivi hanno somma $8$ solo come $1 + 1 + 1 + 1 + 4$, quindi i gradi sono $1, 1, 1, 1, 2$.
2. $\varphi = 0$, poiché $\operatorname{Irr}(G)$ è una base e i coefficienti di $\varphi$ sono i prodotti scalari.
3. $\hat{f}(\rho) = \rho(1) = I$. In $g = 1$ la formula dà $1 = \frac{1}{|G|}\sum_\rho d_\rho^2$, che è di nuovo il @cor:chor-regular.
:::

::: answer chk:chor-centre
1. Sia $\chi(g^j) = \zeta^{kj}$ e $\psi(g^j) = \zeta^{lj}$ con $\zeta = e^{2\pi i/n}$. Allora $e_\chi = \frac{1}{n}\sum_j \zeta^{-kj}g^j$, e agisce su $\psi$ come $\frac{1}{n}\sum_j \zeta^{(l-k)j}$, che è $1$ per $l = k$ e $0$ altrimenti.
2. $\chi_3(1)^2 = 9$.
3. $\omega_{\chi_2}(z_C) = 6 \cdot 0/2 = 0$.
:::

::: answer chk:chor-virtual
1. È $1, -1, -2$. Il suo prodotto scalare con $1$ è $\frac{1}{6}(1 - 3 - 4) = -1 < 0$, quindi non è un carattere.
2. Con $\theta = \sum a_\chi\chi$ e $\psi = \sum b_\chi\chi$, $\langle \theta, \psi \rangle = \sum a_\chi b_\chi \in \mathbb{Z}$.
3. $\chi_3^2 = 9, 1, 1, 0, 1$ ha prodotti scalari $1, 0, 1, 1, 1$ con la tabella. Quindi $\chi_3^2 = 1 + \chi_2 + \chi_3 + \chi_3'$, e $9 = 1 + 2 + 3 + 3$.
:::

## Esercizi

::: solution exr:chor-regular-character
1. La matrice di $g$ ha $1$ nella riga $gx$ e nella colonna $x$. Un elemento diagonale è $1$ esattamente quando $gx = x$, cioè quando $g = 1$. Quindi la traccia è $|G|$ in $1$ e $0$ altrove.
2. $\langle \chi_{\mathrm{reg}}, \chi \rangle = \frac{1}{6} \cdot 6\chi(1) = \chi(1)$, che vale $1, 1, 2$. Quindi $\chi_{\mathrm{reg}} = 1 + \operatorname{sgn} + 2\chi$. In $1$ si ha $1 + 1 + 4 = 6$, in una riflessione $1 - 1 + 0 = 0$, e in una rotazione $1 + 1 - 2 = 0$.
3. $\langle \chi_{\mathrm{reg}}, \chi_{\mathrm{reg}} \rangle = \frac{1}{|G|}|G|^2 = |G|$. Questo è coerente con $\sum_\chi \chi(1)^2 = |G|$.
:::

::: solution exr:chor-s3-permutation
$\pi = 3, 1, 0$ sulle classi di dimensione $1, 3, 2$. Quindi $\langle \pi, \pi \rangle = \frac{1}{6}(9 + 3) = 2$ e $\langle \pi, 1 \rangle = \frac{1}{6}(3 + 3) = 1$. Per il @thm:chor-irreducibility e la sua dimostrazione, $\pi$ è somma di due caratteri irriducibili distinti, e uno di essi è $1$. Quindi $\pi - 1 = 2, 0, -1$ è irriducibile, ed è il carattere del piano.
:::

::: solution exr:chor-s4-exterior
1. Gli autovalori sono $1, 1, 1$; $-1, 1, 1$; $-1, -1, 1$; $\omega, \bar\omega, 1$; e $i, -1, -i$. Le somme dei prodotti a coppie sono $3$, $-1 - 1 + 1 = -1$, $1 - 1 - 1 = -1$, $1 + \omega + \bar\omega = 0$, e $-i + 1 + i = 1$.
2. $\chi^2 = 9, 1, 1, 0, 1$ e $\chi(g^2) = 3, 3, 3, 0, -1$, quindi $\frac{1}{2}(\chi^2 - \chi(g^2)) = 3, -1, -1, 0, 1$.
3. La sua norma è $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$, quindi $\Lambda^2 V$ è irriducibile per il @thm:chor-irreducibility. I valori sono quelli di $\chi_3' = \operatorname{sgn} \cdot \chi_3$.
:::

::: solution exr:chor-c4-table
1. $\langle \chi_k, \chi_l \rangle = \frac{1}{4}\sum_{j=0}^{3}i^{(k-l)j}$. Per $k = l$ vale $1$. Altrimenti $w = i^{k-l} \ne 1$ soddisfa $w^4 = 1$, e $1 + w + w^2 + w^3 = (w^4 - 1)/(w - 1) = 0$.
2. Le matrici $I$, $J$, $-I$, $-J$, con $J$ la rotazione di angolo retto, hanno tracce $2, 0, -2, 0$. Il prodotto scalare con $\chi_k$ è $\frac{1}{4}(2 - 2(-1)^k)$, che vale $1$ per $k = 1, 3$ e $0$ per $k = 0, 2$. Quindi il carattere è $\chi_1 + \chi_3$, e $J$ ha autovalori $i$ e $-i$.
:::

::: solution exr:chor-basic-proof
1. $\langle u, v \rangle_G$ è una somma di prodotti scalari hermitiani, quindi è lineare e a simmetria coniugata, e $\langle v, v \rangle_G \ge (v, v) > 0$ per $v \ne 0$ grazie al termine $g = 1$. Inoltre $\langle \rho(h)u, \rho(h)v \rangle_G = \sum_g (\rho(gh)u, \rho(gh)v) = \langle u, v \rangle_G$, poiché $gh$ percorre $G$.
2. In una base ortonormale, una matrice che conserva il prodotto scalare ha colonne ortonormali, quindi è unitaria.
3. Una matrice unitaria è normale, quindi per il @thm:spec-complex è diagonalizzabile in una base ortonormale. Un autovettore $v$ con $\rho(g)v = \lambda v$ dà $\langle v, v \rangle_G = |\lambda|^2\langle v, v \rangle_G$, quindi $|\lambda| = 1$. Allora $\rho(g^{-1}) = \rho(g)^{-1}$ è la trasposta coniugata di $\rho(g)$, quindi la sua traccia è $\overline{\chi(g)}$.
:::

::: solution exr:chor-sym-alt-proof
1. $T(e_i \otimes e_j) = e_j \otimes e_i$, quindi $(A \otimes A)T(e_i \otimes e_j) = Ae_j \otimes Ae_i = \sum_{k, l}a_{kj}a_{li}\,e_k \otimes e_l$. Il coefficiente di $e_i \otimes e_j$ è $a_{ij}a_{ji}$, e $\sum_{i,j}a_{ij}a_{ji} = \operatorname{tr}(A^2)$.
2. $T^2 = 1$, quindi $P = \frac{1}{2}(1 + T)$ soddisfa $P^2 = P$. $P$ fissa $\mathrm{Sym}$ e annulla $\mathrm{Alt}$. Inoltre $T(A \otimes A) = (A \otimes A)T$, poiché entrambe mandano $u \otimes v$ in $Av \otimes Au$.
3. $A \otimes A$ manda $\mathrm{Sym}$ e $\mathrm{Alt}$ in sé. In una base che segue la decomposizione $\mathrm{Sym} \oplus \mathrm{Alt}$, $(A \otimes A)P$ conserva il blocco di $\mathrm{Sym}$ e ha $0$ nell'altro blocco. Quindi la traccia su $\mathrm{Sym}$ è $\operatorname{tr}((A \otimes A)P) = \frac{1}{2}(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2))$, usando la @prop:chor-constructions e il punto 1. La traccia su $\mathrm{Alt}$ è il resto, $\frac{1}{2}(\operatorname{tr}(A)^2 - \operatorname{tr}(A^2))$. Con $A = \rho(g)$ e $A^2 = \rho(g^2)$ si ottiene la @prop:chor-sym-alt.
:::

::: solution exr:chor-kernel
1. Se $\rho(g) = I$ allora $\chi(g) = \chi(1)$. Viceversa, $\chi(g) = \chi(1)$ dà $|\chi(g)| = \chi(1)$, quindi $\rho(g) = cI$ per la @prop:chor-basic, e $nc = n$ dà $c = 1$.
2. $\ker\rho$ è l'insieme dei $g$ con $\rho(g) = I$, e il punto 1 lo descrive tramite $\chi$.
3. Per $1$ il nucleo è $S_4$, e per $\operatorname{sgn}$ è $A_4$. Per $\chi_2$ il valore $2$ compare in $1$ e nella classe di $(1\ 2)(3\ 4)$, quindi il nucleo è $V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$. Per $\chi_3$ e $\chi_3'$ il valore $3$ compare solo in $1$, quindi queste rappresentazioni sono fedeli.
:::

::: solution exr:chor-sum-squares-proof
1. Una base di $\mathcal{C}(G)$ ha $\dim \mathcal{C}(G) = r$ elementi, pari al numero delle classi. Quindi $|\operatorname{Irr}(G)| = r$. La funzione di classe $\chi_{\mathrm{reg}}$ è $\sum_\chi \langle \chi_{\mathrm{reg}}, \chi \rangle\chi = \sum_\chi \chi(1)\chi$, poiché la base è ortonormale. In $1$ ciò dà $|G| = \sum_\chi \chi(1)^2$.
2. Entrambi hanno $5$ caratteri irriducibili, uno di essi banale, con i quadrati dei gradi la cui somma è $8$. Quattro quadrati la cui somma è $7$ sono $1, 1, 1, 4$. Quindi entrambi i gruppi hanno i gradi $1, 1, 1, 1, 2$, e i gradi non permettono di distinguerli.
:::

::: solution exr:chor-dihedral-count
1. Da $sr^ks^{-1} = r^{-k}$, le rotazioni cadono nelle classi $\{1\}$, $\{r^k, r^{-k}\}$ per $0 < k < n/2$, e $\{r^{n/2}\}$ quando $n$ è pari. Inoltre $r^j(sr^k)r^{-j} = sr^{k-2j}$ e $s(sr^k)s^{-1} = sr^{-k}$. Quindi le riflessioni $sr^k$ formano una sola classe per $n$ dispari, e due classi secondo la parità di $k$ per $n$ pari. Per $n$ dispari si ottiene $1 + \frac{n-1}{2} + 1 = \frac{n+3}{2}$ classi. Per $n$ pari si ottiene $1 + \frac{n-2}{2} + 1 + 2 = \frac{n+6}{2}$.
2. $\rho_k$ ha traccia $2\cos(2\pi kj/n)$ in $r^j$ e $0$ in ogni riflessione. La sua norma è $\frac{1}{2n}\sum_j 4\cos^2(2\pi kj/n) = \frac{1}{n}\sum_j (1 + \cos(4\pi kj/n)) = 1$, poiché $n$ non divide $2k$. I valori $2\cos(2\pi k/n)$ in $r$ sono distinti per $0 < k < n/2$, quindi i caratteri sono distinti.
3. Per $n$ dispari ci sono $\frac{n-1}{2}$ caratteri $\rho_k$, quindi servono altri $2$ caratteri, e la somma dei quadrati dei loro gradi è $2n - 4 \cdot \frac{n-1}{2} = 2$. Quindi sono lineari. Per $n$ pari ci sono $\frac{n-2}{2}$ caratteri $\rho_k$, e altri $4$, con somma dei quadrati dei gradi $2n - 2(n-2) = 4$, quindi quattro caratteri lineari.
:::

::: solution exr:chor-s3-class-sums
1. $z_2^2$ è la somma dei $9$ prodotti $st$ di riflessioni. I $3$ prodotti con $s = t$ danno $1$. Gli altri $6$ sono rotazioni, e ciascuno tra $r, r^2$ compare $3$ volte. Quindi $z_2^2 = 3z_1 + 3z_3$. I $6$ prodotti $sr^k$ sono riflessioni, ciascuna compare due volte, quindi $z_2z_3 = 2z_2$. E $z_3^2 = r^2 + 2r^3 + r^4 = 2 + r + r^2$.
2. Con $(\omega(z_1), \omega(z_2), \omega(z_3))$ uguale a $(1, 3, 2)$, $(1, -3, 2)$ e $(1, 0, -1)$, i tre prodotti danno $9 = 3 + 6$, $6 = 6$ e $4 = 2 + 2$ per il primo. Danno $9 = 3 + 6$, $-6 = -6$ e $4 = 2 + 2$ per il secondo, e $0 = 3 - 3$, $0 = 0$ e $1 = 2 - 1$ per il terzo.
3. $e_1 = \frac{1}{6}(z_1 + z_2 + z_3)$, $e_{\operatorname{sgn}} = \frac{1}{6}(z_1 - z_2 + z_3)$ e $e_\chi = \frac{1}{3}(2z_1 - z_3)$. Allora $e_\chi^2 = \frac{1}{9}(4z_1 - 4z_3 + 2z_1 + z_3) = \frac{1}{3}(2z_1 - z_3)$.
:::

::: solution exr:chor-cube-compute
Il test `TestCube` in `examples/A8/characters/characters_test.go` fa questo. Elenca i $26$ vettori, scrive le due rotazioni come permutazioni di essi, e costruisce le $24$ rotazioni con `Closure`. Divide i vettori, secondo il numero di componenti nulle, in facce, spigoli e vertici, e dà a ogni diagonale il nome del suo vertice con prima coordinata $1$. L'azione sulle diagonali dà la classe in $S_4$ e la tabella della Sezione 3.4. `PermChar` conta i punti fissi. Sulle classi di $1$, delle rotazioni di ordine due sugli spigoli, delle rotazioni di ordine due sulle facce, delle rotazioni di ordine tre e delle rotazioni di quarto di giro:

| insieme | carattere | decomposizione |
|---|---|---|
| facce | $6, 0, 2, 0, 2$ | $1 + \chi_2 + \chi_3'$ |
| spigoli | $12, 2, 0, 0, 0$ | $1 + \chi_2 + 2\chi_3 + \chi_3'$ |
| vertici | $8, 0, 0, 2, 0$ | $1 + \operatorname{sgn} + \chi_3 + \chi_3'$ |

Ciascuno ha molteplicità $1$ per il carattere banale, poiché le rotazioni agiscono in modo transitivo su ogni insieme. I gradi tornano: $6 = 1 + 2 + 3$, $12 = 1 + 2 + 6 + 3$ e $8 = 1 + 1 + 3 + 3$.
:::

::: solution exr:chor-lean-char-one
```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) :
    ρ.character 1 = Module.finrank k V :=
  ρ.char_one
```
Il lemma `Representation.char_one` è l'enunciato. A mano, `rw [Representation.character, map_one, LinearMap.trace_one]` sviluppa il carattere come traccia di $\rho(1)$, sostituisce $\rho(1)$ con l'identità e usa il fatto che la traccia dell'identità è la dimensione.
:::

::: solution exr:chor-orthogonality-proof
1. $\rho_U(h)p = \frac{1}{|G|}\sum_g \rho_U(hg) = p$, quindi $p$ manda $U$ in $U^G$. Per $u \in U^G$, $pu = \frac{1}{|G|}\sum_g u = u$. Quindi $p^2 = p$, e $p$ è una proiezione con immagine $U^G$. La traccia di una proiezione è la dimensione della sua immagine, quindi $\dim U^G = \operatorname{tr}p = \frac{1}{|G|}\sum_g \chi_U(g)$.
2. Per il @thm:rgal-hom-invariants, $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$, e per la @prop:chor-constructions il carattere di $\operatorname{Hom}(V, W)$ è $\overline{\chi_V}\chi_W$. Il punto 1 dà $\frac{1}{|G|}\sum_g \chi_W(g)\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle$.
3. Se $V$ e $W$ sono irriducibili e non equivalenti, $\operatorname{Hom}_G(V, W) = 0$ per il @thm:ssm-schur. Se $f: V \to W$ è un'equivalenza, allora $\phi \mapsto f \circ \phi$ manda $\operatorname{End}_G(V)$ su $\operatorname{Hom}_G(V, W)$, e $\operatorname{End}_G(V) = \mathbb{C}$ per la @prop:ssm-schur-closed. Quindi la dimensione è $1$. Perciò $\langle \chi_W, \chi_V \rangle$ vale $0$ o $1$ nei due casi, che è il @thm:chor-orthogonality.
:::

::: solution exr:chor-idempotents-proof
1. Siano $\rho$ e $\sigma$ con caratteri $\chi$ e $\psi$, e sia $\rho$ di grado $n$. Allora $\chi(h)\psi(h^{-1}g) = \sum_{i, j, k}\rho(h)_{ii}\,\sigma(h^{-1})_{jk}\,\sigma(g)_{kj}$. Se $\psi \ne \chi$, la relazione $\frac{1}{|G|}\sum_h \rho(h)_{ii}\sigma(h^{-1})_{jk} = 0$ della dimostrazione, con i ruoli di $\rho$ e $\sigma$ scambiati, rende la media uguale a $0$. Se $\psi = \chi$, prendiamo $\sigma = \rho$. Allora $\frac{1}{|G|}\sum_h \rho(h)_{ii}\rho(h^{-1})_{jk} = \delta_{ij}\delta_{ik}/n$, e la media è $\sum_i \rho(g)_{ii}/n = \chi(g)/\chi(1)$.
2. Il coefficiente di $g$ in $e_\chi e_\psi$ deriva dalle coppie $h \cdot h^{-1}g$:
$$ \frac{\chi(1)\psi(1)}{|G|^2}\sum_h \overline{\chi(h)}\,\overline{\psi(h^{-1}g)}. $$
Per il punto 1 questo è $0$ per $\psi \ne \chi$, e $\frac{\chi(1)^2}{|G|} \cdot \frac{\overline{\chi(g)}}{\chi(1)} = \frac{\chi(1)}{|G|}\overline{\chi(g)}$ per $\psi = \chi$, il coefficiente di $g$ in $e_\chi$.
3. Il coefficiente di $g$ in $\sum_\chi e_\chi$ è $\frac{1}{|G|}\sum_\chi \chi(1)\overline{\chi(g)} = \frac{1}{|G|}\overline{\chi_{\mathrm{reg}}(g)}$ per il @cor:chor-regular. Questo vale $1$ in $g = 1$ e $0$ altrove, quindi la somma è $1$.
4. I coefficienti di $e_\chi$ sono costanti sulle classi, quindi $e_\chi$ è centrale.
:::

::: solution exr:chor-fourier-proof
1. Poiché $f$ è una funzione di classe, $\rho(h)\hat{f}(\rho)\rho(h)^{-1} = \sum_g f(g)\rho(hgh^{-1}) = \hat{f}(\rho)$. Per la @prop:ssm-schur-closed, $\hat{f}(\rho) = cI$, e $\chi(1)c = \sum_g f(g)\chi(g) = |G|\langle f, \overline{\chi} \rangle$.
2. La formula di inversione dà $f(g) = \frac{1}{|G|}\sum_\rho \chi_\rho(1)c_\rho\chi_\rho(g^{-1}) = \sum_\rho \langle f, \overline{\chi_\rho} \rangle\overline{\chi_\rho}(g)$. La funzione $\overline{\chi_\rho}$ è il carattere della duale, che è irriducibile, poiché la sua norma è $1$. La duale della duale è di nuovo $\rho$, quindi $\rho \mapsto \rho^{*}$ permuta le classi, e la somma è $\sum_\chi \langle f, \chi \rangle\chi$.
3. Per $f$ funzione indicatrice delle riflessioni, $\sum_g |f(g)|^2 = 3$. Per il punto 1, $\hat{f}(1) = 3$, $\hat{f}(\operatorname{sgn}) = -3$ e $\hat{f}(\chi) = 0$, poiché $\chi$ vale $0$ sulle riflessioni. Ogni riflessione è la propria inversa e $f$ è reale, quindi $f^{*} = f$. Il secondo membro è $\frac{1}{6}(9 + 9 + 2 \cdot 0) = 3$.
:::

::: solution exr:chor-virtual-proof
1. Se $\theta \in R(G)$, i suoi coefficienti $\langle \theta, \chi \rangle$ sono interi. Viceversa, $\theta = \sum_\chi \langle \theta, \chi \rangle\chi$ per il @thm:chor-basis, quindi prodotti scalari interi implicano $\theta \in R(G)$.
2. $\sum_\chi a_\chi^2 = 2$ con $a_\chi$ interi impone esattamente due di essi uguali a $\pm 1$ e gli altri a $0$.
3. $\chi_3^2 = 9, 1, 1, 0, 1$. Sottraiamo classe per classe $1$, $\chi_2 = 2, 0, 2, -1, 0$ e $\chi_3 = 3, 1, -1, 0, -1$ per ottenere $\theta = 3, -1, -1, 0, 1$. Appartiene a $R(S_4)$, la sua norma è $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$, e $\theta(1) = 3 > 0$. Quindi è irriducibile per la @prop:chor-virtual-irreducible. È $\chi_3'$.
:::

::: solution exr:chor-group-determinant
1. $\rho_{\mathrm{reg}}(k)$ ha $1$ nella riga $kh$ e nella colonna $h$. Quindi l'elemento $(g, h)$ di $\sum_k x_k\rho_{\mathrm{reg}}(k)$ è $x_k$ con $kh = g$, cioè $x_{gh^{-1}}$.
2. Per il @cor:chor-regular e il @cor:chor-determines, $\rho_{\mathrm{reg}}$ è equivalente alla somma diretta di $d_\rho$ copie di ciascun $\rho$. Quindi esiste $P$ tale che $P^{-1}\rho_{\mathrm{reg}}(k)P$ è a blocchi diagonali per ogni $k$, con blocchi $\rho(k)$. Allora $P^{-1}(\sum_k x_k\rho_{\mathrm{reg}}(k))P$ è a blocchi diagonali con blocchi $\sum_k x_k\rho(k)$, e il determinante è il prodotto dei determinanti dei blocchi.
3. Per $G$ abeliano ogni $\rho$ è un carattere lineare $\lambda$ con $d_\rho = 1$ (@thm:rgal-abelian-degree-one), e $\det(\sum_g x_g\lambda(g)) = \sum_g \lambda(g)x_g$.
4. $\Theta(S_3) = (\sum_g x_g)(\sum_g \operatorname{sgn}(g)x_g)\Phi^2$ con $\Phi = \det(\sum_g x_g\rho(g))$ per il piano, una forma di grado $2$. La somma dei gradi è $1 + 1 + 4 = 6$. Con $x_g = 0$ sulle riflessioni, $\Phi = \det(x_1I + x_r\rho(r) + x_{r^2}\rho(r)^2)$. In una base di autovettori di $\rho(r)$, con autovalori $\omega$ e $\omega^2$, la matrice è diagonale, e $\Phi = (x_1 + \omega x_r + \omega^2 x_{r^2})(x_1 + \omega^2 x_r + \omega x_{r^2})$.
:::

::: solution exr:chor-basis-fourier
1. Poiché $\overline{\varphi}$ è costante sulle classi, $\rho(h)\rho_\varphi\rho(h)^{-1} = \sum_g \overline{\varphi(g)}\rho(hgh^{-1}) = \rho_\varphi$. Per la @prop:ssm-schur-closed, $\rho_\varphi = \lambda I$, e $n\lambda = \sum_g \overline{\varphi(g)}\chi(g) = |G|\langle \chi, \varphi \rangle$.
2. Per il punto 1, $\rho_\varphi = 0$ per ogni $\rho$ irriducibile. Per il teorema di Maschke (Capitolo 2), ogni rappresentazione $\sigma$ è equivalente a una somma diretta di irriducibili, e $\sigma_\varphi$ è la somma corrispondente dei $\rho_\varphi$, che è $0$.
3. Per la rappresentazione regolare, $0 = \sum_g \overline{\varphi(g)}\,g \cdot 1 = \sum_g \overline{\varphi(g)}\,g$. Gli elementi $g$ formano una base di $\mathbb{C}[G]$, quindi $\varphi = 0$. Perciò il complemento ortogonale del sottospazio generato da $\operatorname{Irr}(G)$ in $\mathcal{C}(G)$ è $0$, e $\operatorname{Irr}(G)$ genera $\mathcal{C}(G)$. Con il @thm:chor-orthogonality è una base ortonormale, e il numero delle classi è $|\operatorname{Irr}(G)|$, senza usare il Capitolo 11 di A6.
:::
