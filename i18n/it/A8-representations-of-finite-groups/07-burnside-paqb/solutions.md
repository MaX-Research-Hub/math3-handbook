---
title: Soluzioni
source: content/A8-representations-of-finite-groups/07-burnside-paqb/solutions.md
source_hash: "d1fa38e5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bpq-opening
1. Gli ordini sono $30 = 2 \cdot 3 \cdot 5$ e $42 = 2 \cdot 3 \cdot 7$. Il successivo è $60$.
2. Sulla classe di $g = (1\ 2)(3\ 4)$ i caratteri $1, \operatorname{sgn}, \chi_2, \chi_3, \chi_3'$ assumono i valori $1, 1, 2, -1, -1$. Quindi $\sum_\chi \chi(1)\chi(g) = 1 + 1 + 4 - 3 - 3 = 0$. I caratteri con $3 \nmid \chi(1)$ sono $1$, $\operatorname{sgn}$ e $\chi_2$, e tutti e tre hanno $|\chi(g)| = \chi(1)$.
3. Per la @prop:act-p-group-center, $Z(G) \ne 1$. Se $Z(G) \ne G$, è un sottogruppo normale diverso da $1$ e da $G$. Se $Z(G) = G$, allora $G$ è abeliano, e un sottogruppo di ordine $p$ è normale e non è né $1$ né $G$, poiché $a \ge 2$.
:::

::: answer chk:bpq-integers
1. Sia $x = \sqrt 2 + i$. Allora $(x - \sqrt 2)^2 = -1$, quindi $x^2 + 3 = 2\sqrt 2\,x$. Elevando al quadrato si ottiene $x^4 + 6x^2 + 9 = 8x^2$, quindi $x^4 - 2x^2 + 9 = 0$.
2. Sì: $\frac{3 + \sqrt 5}{2}$ è radice di $x^2 - 3x + 1$. No: $\frac{1 + \sqrt 3}{2}$ ha polinomio minimo $x^2 - x - \frac12$, che non ha coefficienti interi, quindi non è un intero algebrico per la @prop:bpq-rational, punto 1.
3. Allora $\chi(g) = \frac32$ è un intero algebrico razionale per la @prop:bpq-character-values, quindi è un intero per la @prop:bpq-rational. Ma $\frac32$ non è un intero.
:::

::: answer chk:bpq-degrees
1. $\omega_{\chi_4} = 1, 0, 5, -3, -3$, poiché $15 \cdot 0/4 = 0$, $20 \cdot 1/4 = 5$ e $12 \cdot (-1)/4 = -3$.
2. Il grado $3$ è possibile: $3 \mid 12$ e $9 < 12$, e $A_4$ lo possiede. Il grado $4$ non lo è, poiché $4^2 > 12$ in contraddizione con il @cor:chor-sum-squares.
3. Ogni grado divide $4$ per il @cor:bpq-center-degree. Ogni $z \in Z(G)$ agisce come uno scalare di valore assoluto $1$ (@cor:rgal-center-scalar), quindi $|\chi(z)| = \chi(1)$ e $1 = \langle \chi, \chi \rangle \ge |Z(G)|\chi(1)^2/|G|$. Quindi $\chi(1)^2 \le 4$, e i gradi sono $1$ oppure $2$.
:::

::: answer chk:bpq-class-lemma
1. Le compagne sono $(1 + i)/2$ e $(1 - i)/2$, e il loro polinomio è $x^2 - x + \frac12$. Se $\alpha$ fosse un intero algebrico, lo sarebbe anche $\alpha^8 = (i/2)^4 = \frac1{16}$, per il @thm:bpq-ring. Questo contraddice la @prop:bpq-rational. Quindi $\alpha$ non è un intero algebrico.
2. Il grado $2$ sulla classe di $(1\ 2)(3\ 4)$, di dimensione $3$, contiene $2$. I due caratteri di grado $3$ sulla classe di $(1\ 2\ 3)$, di dimensione $8$, contengono $0$.
3. No. Poiché $\gcd(12, 5) = 1$, il @thm:bpq-class-lemma dà $\chi(g) = 0$ oppure $|\chi(g)| = 5$.
:::

::: answer chk:bpq-milestone
1. Copre $72 = 2^3 \cdot 3^2$, $100 = 2^2 \cdot 5^2$ e $200 = 2^3 \cdot 5^2$. Non copre $120 = 2^3 \cdot 3 \cdot 5$ né $360 = 2^3 \cdot 3^2 \cdot 5$, e $A_6$ ha ordine $360$ ed è semplice.
2. Le dimensioni $3$ e $8 = 2^3$ sono potenze di un primo. La classe di dimensione $3$ e $1$ formano $V_4$. La classe di dimensione $8$ è costituita dai $3$-cicli, che generano $A_4$.
3. Per $g \in Z(Q)$, tutto $Q$ centralizza $g$, quindi $|C|$ divide $[G : Q] = p^a$. Per un elemento arbitrario di ordine $q$, la dimensione della classe può essere divisibile per $q$, e allora non è necessariamente una potenza di un primo.
:::

::: answer chk:bpq-frobenius
1. $D_5$ agisce sui cinque vertici di un pentagono. Una riflessione fissa un vertice, e una rotazione diversa da $1$ non fissa alcun vertice. Quindi nessun elemento diverso da $1$ fissa due punti, e $D_5$ è un gruppo di Frobenius con $H$ stabilizzatore $\langle s \rangle$ di un vertice. Il nucleo è il gruppo delle rotazioni $C_5$.
2. No. Con $H = S_3$ stabilizzatore di $4$ e $g = (3\ 4) \notin H$, il gruppo $gHg^{-1}$ è lo stabilizzatore di $3$, e $(1\ 2)$ appartiene a entrambi.
3. Sulle classi di $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 3\ 2)$, $\theta_\psi = 1, 1, \omega, \omega^2$. È un carattere lineare con nucleo $V_4$.
:::

## Esercizi

::: solution exr:bpq-golden
Il numero $\varphi = (1 + \sqrt 5)/2$ è radice di $x^2 - x - 1$. Il numero $\frac12$ è razionale e non è un intero, quindi non è un intero algebrico per la @prop:bpq-rational. Per $\beta = (1 + \sqrt 5)/4$, si ottiene $(4\beta - 1)^2 = 5$, quindi $\beta$ è radice di $x^2 - \frac12x - \frac14$. Questo polinomio è irriducibile su $\mathbb{Q}$, poiché $\beta$ è irrazionale, quindi è il polinomio minimo di $\beta$. Non ha coefficienti interi, quindi $\beta$ non è un intero algebrico per la @prop:bpq-rational, punto 1.
:::

::: solution exr:bpq-order-15
Ogni grado divide $15$ per il @thm:bpq-degree-divides, e il suo quadrato è al più $15$ per il @cor:chor-sum-squares. Quindi i gradi sono $1$ e $3$. Sia $\ell$ il numero dei caratteri lineari e $k$ quello dei caratteri di grado $3$. Allora $15 = \ell + 9k$. Per la @prop:rgal-linear-abelianization, $\ell$ è il numero dei caratteri lineari del gruppo abeliano $G/G'$, che è $[G : G']$ per il @thm:rgal-abelian-degree-one. Quindi $\ell$ divide $15$. Qui $k = 1$ darebbe $\ell = 6$, che non divide $15$. Quindi $k = 0$, $\ell = 15$, e $G' = 1$.
:::

::: solution exr:bpq-order-8
Con $p = 2$, il @cor:bpq-order-p2 dà $p^2 = 4$ caratteri lineari e $p - 1 = 1$ carattere di grado $p = 2$. Quindi i gradi sono $1, 1, 1, 1, 2$, con $4 \cdot 1 + 4 = 8$. Le tabelle di $D_4$ e $Q_8$ nel Capitolo 4 hanno questi gradi.
:::

::: solution exr:bpq-determinant
Sia $m$ il vettore colonna degli $m_i$ e $A = (a_{ij})$. Allora $(\alpha I - A)m = 0$. Poiché $1 \in M$ è una combinazione intera degli $m_i$, almeno un $m_i \ne 0$, quindi $m \ne 0$. Una matrice quadrata con un vettore non nullo nel nucleo ha determinante $0$, quindi $\det(\alpha I - A) = 0$. Sviluppiamo $f(x) = \det(xI - A)$ mediante la formula di Leibniz. Ogni termine è un prodotto di elementi $x\delta_{ij} - a_{ij}$, quindi $f \in \mathbb{Z}[x]$. Solo il prodotto degli elementi diagonali ha grado $r$, quindi $f$ è monico di grado $r$. Quindi $\alpha$ è radice del monico $f$.
:::

::: solution exr:bpq-rational-root
Sia $\alpha = a/b$ con $\gcd(a, b) = 1$ e $b \ge 1$ radice di $x^n + c_{n-1}x^{n-1} + \dots + c_0$ con $c_i \in \mathbb{Z}$. Moltiplicando per $b^n$:
$$ a^n = -b\bigl(c_{n-1}a^{n-1} + c_{n-2}a^{n-2}b + \dots + c_0b^{n-1}\bigr) . $$
Quindi $b \mid a^n$. Se un primo $r$ divide $b$, allora $r \mid a^n$ e $r \mid a$, in contraddizione con $\gcd(a, b) = 1$. Quindi $b = 1$, e $\alpha = a$ è un intero.
:::

::: solution exr:bpq-order-p3
Per la @prop:act-p-group-center, $Z(G) \ne 1$, e $Z(G) \ne G$. Supponiamo $|Z(G)| = p^2$. Allora $G/Z(G)$ ha ordine $p$ ed è generato da un elemento $xZ(G)$. Ogni elemento di $G$ è della forma $x^iz$ con $z \in Z(G)$, e due elementi di questo tipo commutano. Quindi $G$ è abeliano, il che è falso. Quindi $|Z(G)| = p$ e $[G : Z(G)] = p^2$.

Ogni $z \in Z(G)$ agisce come uno scalare $c$ per il @cor:rgal-center-scalar, e $|c| = 1$ poiché $z$ ha ordine finito. Quindi $|\chi(z)| = \chi(1)$, e
$$ 1 = \langle \chi, \chi \rangle \ge \frac{1}{|G|}\sum_{z \in Z(G)} |\chi(z)|^2 = \frac{|Z(G)|\,\chi(1)^2}{|G|} . $$
Quindi $\chi(1)^2 \le [G : Z(G)] = p^2$. Per il @cor:bpq-center-degree, $\chi(1)$ divide $p^2$, quindi $\chi(1) \in \{1, p\}$.
:::

::: solution exr:bpq-mobius
Sia $\gcd(a, b) = 1$, e siano $\varepsilon$ e $\eta$ radici $a$-esime e $b$-esime primitive dell'unità. Se $(\varepsilon\eta)^k = 1$, allora $\varepsilon^k = \eta^{-k}$ è sia una radice $a$-esima sia una radice $b$-esima dell'unità, quindi il suo ordine divide $\gcd(a, b) = 1$. Quindi $a \mid k$ e $b \mid k$, e $\varepsilon\eta$ è una radice primitiva $ab$-esima dell'unità. Lo stesso ragionamento mostra che $\varepsilon\eta = \varepsilon'\eta'$ implica $\varepsilon = \varepsilon'$ e $\eta = \eta'$. Sia $\omega$ una radice primitiva $ab$-esima dell'unità, e scegliamo $u, v$ con $ua + vb = 1$. Allora $\omega = \omega^{vb}\omega^{ua}$. Qui $\omega^b$ ha ordine $a$ e $v$ è primo rispetto ad $a$, quindi $\omega^{vb}$ è una radice primitiva $a$-esima. Allo stesso modo $\omega^{ua}$ è una radice primitiva $b$-esima. Quindi $(\varepsilon, \eta) \mapsto \varepsilon\eta$ è una biiezione, e $r_{ab}(1) = r_a(1)r_b(1)$.

La somma di tutte le radici $m$-esime dell'unità è $1$ per $m = 1$ e $0$ per $m > 1$. Le radici primitive $p^e$-esime sono le radici $p^e$-esime dell'unità che non sono radici $p^{e-1}$-esime. Quindi $r_p(1) = 0 - 1 = -1$, e $r_{p^e}(1) = 0 - 0 = 0$ per $e \ge 2$. Ora scriviamo $n$ come prodotto di potenze di primi e usiamo la prima parte.
:::

::: solution exr:bpq-pq
Ogni grado divide $pq$ per il @thm:bpq-degree-divides, e il suo quadrato è al più $pq < q^2$. Quindi i gradi sono $1$ e $p$. Sia $\ell$ il numero dei caratteri lineari e $k$ quello dei caratteri di grado $p$. Allora $pq = \ell + kp^2$, e $\ell = [G : G']$ divide $pq$, come nell'@exr:bpq-order-15. Poiché $\ell = p(q - kp)$, $p \mid \ell$, quindi $\ell = p$ oppure $\ell = pq$. Se $\ell = p$, allora $q - kp = 1$ e $p \mid q - 1$, il che è escluso. Quindi $\ell = pq$ e $G' = 1$. Per il teorema di Cauchy in A3, $G$ ha elementi $x$ di ordine $p$ e $y$ di ordine $q$. Commutano, quindi $xy$ ha ordine $pq$, e $G$ è ciclico.
:::

::: solution exr:bpq-half-sums
Se $\eta = \varepsilon$, la media è $\varepsilon$. Se $\eta = -\varepsilon$, è $0$. Entrambi sono interi algebrici.

Viceversa, sia $\xi = \varepsilon\eta^{-1}$ e $\beta = (1 + \xi)/2$, così che $(\varepsilon + \eta)/2 = \eta\beta$. Se $\eta\beta$ è un intero algebrico, lo è anche $\beta = \eta^{-1}(\eta\beta)$, per il @thm:bpq-ring. Il numero $\beta$ è la media delle radici $n$-esime dell'unità $1$ e $\xi$, con le compagne $\beta_j = (1 + \xi^j)/2$. Poiché $\xi = 2\beta - 1$,
$$ \beta_j = \frac{1 + (2\beta - 1)^j}{2} = \frac{1 + (-1)^j}{2} + \sum_{i=1}^j \binom{j}{i}2^{i-1}(-1)^{j-i}\beta^i . $$
Il primo termine è $0$ oppure $1$, quindi $\beta_j \in \mathbb{Z}[\beta]$. Ogni elemento di $\mathbb{Z}[\beta]$ è un intero algebrico per il @thm:bpq-ring. Per il @lem:bpq-average, $\beta = 0$ oppure $|\beta| = 1$. Se $\beta = 0$, allora $\xi = -1$. Se $|1 + \xi| = 2$, allora $\xi = 1$. Quindi $\eta = \pm\varepsilon$.
:::

::: solution exr:bpq-frobenius-count
Sia $h \in H$ e $x \in N$, entrambi diversi da $1$, con $hx = xh$. Allora $h = xhx^{-1} \in H \cap xHx^{-1}$. Poiché $N \cap H = 1$ e $x \notin H$, si ha $H \cap xHx^{-1} = 1$, il che è falso. Per il @thm:bpq-frobenius-kernel, $N$ è normale, quindi $H$ agisce su $N \setminus \{1\}$ per coniugio. Lo stabilizzatore di ogni punto è $1$, quindi ogni orbita ha $|H|$ elementi, e $|H|$ divide $|N| - 1$. Per $S_3$, $A_4$ e $F_{20}$, le coppie $(|H|, |N| - 1)$ sono $(2, 2)$, $(3, 3)$ e $(4, 4)$.
:::

::: solution exr:bpq-compute
I test `TestS5` e `TestGL2F3` in `examples/A8/algint/algint_test.go` fanno questo con `Central` e `ClassLemma`. Per $S_5$, sulle classi dei tipi $1^5$, $2\,1^3$, $3\,1^2$, $2^2\,1$, $4\,1$, $3\,2$ e $5$, di dimensioni $1, 10, 20, 15, 30, 20, 24$, le righe di $\omega$ per i gradi $1, 1, 4, 4, 5, 5, 6$ sono
$$ \begin{gathered} 1, 10, 20, 15, 30, 20, 24; \quad 1, -10, 20, 15, -30, -20, 24; \\ 1, 5, 5, 0, 0, -5, -6; \quad 1, -5, 5, 0, 0, 5, -6; \quad 1, 2, -4, 3, -6, 4, 0; \\ 1, -2, -4, 3, 6, -4, 0; \quad 1, 0, 0, -5, 0, 0, 4 . \end{gathered} $$
Tutti sono interi. Le caselle sono il grado $4$ sulla classe $2^2\,1$ di dimensione $15$, due volte, e il grado $5$ sulla classe $5$ di dimensione $24$, due volte, e ciascuna contiene $0$. L'ultima riga dà $\omega = 24 \cdot 1/6 = 4$ sui $5$-cicli.

Per $\mathrm{GL}_2(\mathbb{F}_3)$, con le classi di dimensioni $1, 1, 6, 8, 8, 12, 6, 6$ degli elementi di ordini $1, 2, 4, 3, 6, 2, 8, 8$, i caratteri fedeli di grado $2$ danno $\omega = 1, -1, 0, -4, 4, 0, \pm 3i\sqrt 2, \mp 3i\sqrt 2$, e gli altri valori sono interi. Le quattro caselle sono i due caratteri di grado $3$ sulle due classi di dimensione $8$, e ciascuna contiene $0$.
:::

::: solution exr:bpq-lean
```lean
import Mathlib.RepresentationTheory.Character

example {k G V : Type*} [Field k] [Group G] [Finite G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) (g h : G) :
    IsIntegral ℤ (ρ.character g * ρ.character h + ρ.character (g * h)) :=
  ((ρ.isIntegral_character g).mul (ρ.isIntegral_character h)).add
    (ρ.isIntegral_character (g * h))
```
Il lemma `Representation.isIntegral_character` dice che ogni valore è intero su $\mathbb{Z}$, per ogni campo $k$ e ogni gruppo finito. Quindi `IsIntegral.mul` e `IsIntegral.add` concludono con il prodotto e con la somma.
:::

::: solution exr:bpq-kronecker
Sia $s$ il numero dei $j$ primi rispetto ad $n$, e sia $\alpha_j = c(\zeta^j)$. Per $m \ge 1$, il numero $\alpha^m = c(\zeta)^m$ ha le compagne $\alpha_j^m$ rispetto al polinomio $c(x)^m$. Come nella dimostrazione del @lem:bpq-average, il polinomio $P_m(x) = \prod_j (x - \alpha_j^m)$ ha coefficienti razionali per il @lem:bpq-galois-average. Sono interi algebrici per il @thm:bpq-ring, quindi sono interi. Il coefficiente di $x^{s-k}$ è una somma di $\binom{s}{k}$ prodotti di numeri di valore assoluto al più $1$, quindi il suo valore assoluto è al più $\binom{s}{k}$. Quindi solo un numero finito di polinomi $P_m$ compare, e le loro radici formano un insieme finito $R$. Ogni $\alpha^m$ appartiene a $R$, quindi $\alpha^m = \alpha^{m'}$ per un certo $m < m'$. Poiché $\alpha \ne 0$, $\alpha^{m' - m} = 1$.
:::

::: solution exr:bpq-class-center
Sia $\rho$ una rappresentazione di carattere $\chi$. Per il @thm:bpq-class-lemma, $|\chi(g)| = \chi(1)$, quindi $\rho(g) = cI$ per la @prop:chor-basic, punto 4. Per ogni $h \in G$, $\rho(ghg^{-1}h^{-1}) = cI\rho(h)c^{-1}I\rho(h)^{-1} = I$. Quindi $ghg^{-1}h^{-1} \in K$, e $gK$ commuta con ogni $hK$.

Sia $G$ semplice e non abeliano, con $\chi \ne 1$. Allora $K$ è un sottogruppo normale diverso da $G$, quindi $K = 1$. Se $\chi(g) \ne 0$, allora $g$ appartiene a $Z(G)$, un sottogruppo normale diverso da $G$, quindi $g = 1$. In $A_5$ le cinque caselle della @fig:bpq-a5-check contengono $0$, come previsto.
:::

::: solution exr:bpq-minimal-normal
Per il @thm:bpq-burnside, $G$ è risolubile, e anche $N$ lo è per il @thm:solv-closure. Il coniugio per $x \in G$ manda $N$ su $N$ e i commutatori nei commutatori, quindi manda $N'$ su $N'$, e $N'$ è normale in $G$. Poiché $N \ne 1$ è risolubile, $N' \ne N$. Per la minimalità, $N' = 1$, quindi $N$ è abeliano.

Sia $r \in \{p, q\}$ un divisore di $|N|$. Gli elementi di $N$ il cui ordine è una potenza di $r$ formano un sottogruppo, poiché $N$ è abeliano. Il coniugio per ogni elemento di $G$ lo manda in sé stesso, e non è $1$ per il teorema di Cauchy. Quindi è $N$, e $N$ è un $r$-gruppo. Allo stesso modo gli elementi $x \in N$ con $x^r = 1$ formano un sottogruppo normale di $G$ diverso da $1$, quindi riempiono $N$, e ogni elemento diverso da $1$ ha ordine $r$.
:::

::: solution exr:bpq-frobenius-abelian
Poiché $H$ è abeliano, ogni $\psi \in \operatorname{Irr}(H)$ è lineare (@thm:rgal-abelian-degree-one), quindi $\theta_\psi(1) = 1$. Per $\psi, \psi'$, sia $\theta_\psi\theta_{\psi'}$ sia $\theta_{\psi\psi'}$ valgono $1$ su $N$ e assumono il valore $\psi(h)\psi'(h)$ su ogni coniugato di $h \in H$, $h \ne 1$. Ogni elemento appartiene a $N$ o a un coniugato di $H$, quindi le due funzioni coincidono. La restrizione di $\theta_\psi$ a $H$ è $\psi$, quindi $\psi \mapsto \theta_\psi$ è iniettiva. Poiché $G = NH$ e $N \cap H = 1$, l'applicazione $h \mapsto hN$ da $H$ a $G/N$ è suriettiva con nucleo $1$, quindi $G/N \cong H$. Per $F_{20}$ e $\psi_k(x \mapsto 2x) = i^k$, sulle classi di $1$, $x + 1$, $4x$, $2x$ e $3x$,
$$ \theta_{\psi_k} = 1, 1, (-1)^k, i^k, (-i)^k \qquad (k = 0, 1, 2, 3), $$
i quattro caratteri lineari del Capitolo 5.
:::

::: solution exr:bpq-tate
Sia $\rho_m(g_1, \dots, g_m) = \rho(g_1) \otimes \dots \otimes \rho(g_m)$. Il suo carattere è $\chi(g_1)\cdots\chi(g_m)$, che è irriducibile per la @prop:ctab-direct-product e per induzione su $m$. Per il @cor:rgal-center-scalar, ogni $z \in Z$ agisce come $\lambda(z)I$, con $\lambda(zz') = \lambda(z)\lambda(z')$. Per $(z_1, \dots, z_m)$ nel sottogruppo $D$ con $z_1 \cdots z_m = 1$,
$$ \rho_m(z_1, \dots, z_m) = \lambda(z_1)\cdots\lambda(z_m)I = \lambda(z_1 \cdots z_m)I = I . $$
Il sottogruppo $D$ è centrale, quindi è normale, e $\rho_m$ definisce una rappresentazione di $G^m/D$ con la stessa immagine. È irriducibile, poiché ha gli stessi sottospazi invarianti. Il suo grado è $d^m$, e $|G^m/D| = |G|^m/|Z|^{m-1} = [G : Z]^m|Z|$. Per il @thm:bpq-degree-divides, $d^m$ divide $[G : Z]^m|Z|$.

Sia $t = [G : Z]$ e scriviamo $t/d = u/v$ ridotta ai minimi termini. Allora $[G : Z]^m|Z|/d^m = (u/v)^m|Z|$ è un intero per ogni $m$, quindi $v^m$ divide $|Z|$ per ogni $m$. Quindi $v = 1$, e $d$ divide $t$.
:::

::: solution exr:bpq-matsuyama
1. Un sottogruppo proprio ha ordine $p^{a'}q^{b'} < |G|$, quindi è risolubile. Se $1 \ne N \ne G$ fosse normale, $N$ e $G/N$ sarebbero risolubili per lo stesso motivo, e anche $G$ lo sarebbe per il @thm:solv-closure. Quindi $G$ è semplice, e $G \ne 1$. Un gruppo abeliano è risolubile, quindi $G$ non è abeliano. Se $a = 0$, allora $Z(G) \ne 1$ per la @prop:act-p-group-center, quindi $Z(G) = G$ e $G$ è abeliano, il che è falso. Quindi $a \ge 1$, e allo stesso modo $b \ge 1$.
2. Per il teorema di Lagrange $P \cap Q = 1$. Se $xy = x'y'$ con $x, x' \in P$ e $y, y' \in Q$, allora $x'^{-1}x = y'y^{-1} \in P \cap Q$, quindi $x = x'$ e $y = y'$. Quindi $PQ$ ha $|P||Q| = |G|$ elementi.
3. Poiché $Q \le C_G(g)$, $|C| = [G : C_G(g)]$ divide $p^a$. Se $|C| = 1$, allora $Z(G) \ne 1$, quindi $Z(G) = G$, il che è falso. Quindi $|C| = p^k$ con $k \ge 1$. Ogni $y \in G$ è della forma $xq$ con $x \in P$ e $q \in Q$ per il punto 2, e $ygy^{-1} = xqgq^{-1}x^{-1} = xgx^{-1}$. Quindi $C = \{xgx^{-1} : x \in P\}$.
4. Il sottogruppo generato da $C$ è normale e non è $1$, quindi è $G$. Per il punto 3, i suoi generatori sono gli $xgx^{-1}$ con $x \in P$. Poiché $|C| > 1$, $C_G(g) \ne G$, quindi è risolubile per il punto 1, e contiene $Q$.
:::
