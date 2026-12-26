---
title: Soluzioni
source: content/A3-groups/03-homomorphisms-quotients/solutions.md
source_hash: "b4806c19"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hom-homomorphisms
1. Sì, poiché $2(a + b) = 2a + 2b$. Il nucleo è $\{0\}$ e l'immagine è $2\mathbb{Z}$.
2. No. $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$, e questo in generale differisce da $A^{\mathsf T}B^{\mathsf T}$. Con $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $B = A^{\mathsf T}$, $(AB)^{\mathsf T} = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ ma $A^{\mathsf T}B^{\mathsf T} = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$.
3. Il nucleo è $\{0, 6, 12\}$, e l'immagine è tutto $\mathbb{Z}/6$. Inoltre $18 = 3 \cdot 6$.
4. Per l'@eq:hom-count l'immagine ha ordine che divide 6. Un'applicazione suriettiva avrebbe un'immagine di ordine 4, che non divide 6.
:::

::: answer chk:hom-automorphisms
1. $U(6) = \{1, 5\}$, quindi $\operatorname{Aut}(\mathbb{Z}/6) = \{\mu_1, \mu_5\}$: l'identità e $a \mapsto -a$.
2. Sostituisci ogni $i$ in $(1\ 3)$ con $\sigma(i)$ per $\sigma = (1\ 2\ 3\ 4)$: il risultato è $(2\ 4)$.
3. Per il punto 3 della @prop:hom-basic, l'ordine di $\varphi(g)$ divide l'ordine di $g$, e applicando a $\varphi^{-1}$ l'ordine di $g$ divide l'ordine di $\varphi(g)$.
4. $gxg^{-1} = x$ per ogni $g$ e $x$, quindi ogni $c_g$ è l'identità, e $\operatorname{Inn}(G) = \{\mathrm{id}\}$.
:::

::: answer chk:hom-normal
1. $\langle r^2 \rangle$ è il centro, quindi è normale. $\langle s \rangle$ non lo è: $rsr^{-1} = r^2 s$.
2. Ha indice 2 in $Q_8$, quindi è normale per la @prop:hom-index-two.
3. $gNg^{-1}$ è l'immagine di $N$ mediante l'automorfismo $c_g$, quindi è un sottogruppo con $|N|$ elementi. Deve essere $N$.
:::

::: answer chk:hom-quotients
1. Scrivi $N = \{0, 4, 8\}$. Le classi laterali $N$, $1 + N$, $2 + N$ e $3 + N$ si sommano come $0, 1, 2, 3$ in $\mathbb{Z}/4$: per esempio $(3 + N) + (2 + N) = 5 + N = 1 + N$.
2. $k \cdot 0.75$ è un intero per la prima volta quando $k = 4$, quindi l'ordine è 4. Per un $x$ irrazionale, $kx$ non è mai un intero quando $k \neq 0$, quindi $x + \mathbb{Z}$ ha ordine infinito.
3. Con $N = \{1, -1\}$, $(iN)(jN) = ijN = kN$, e il quadrato di ogni classe laterale è $N$, poiché $i^2 = j^2 = k^2 = -1$. Quindi $Q_8/N$ è il gruppo di Klein a quattro elementi.
:::

::: answer chk:hom-first-isomorphism
1. L'applicazione $z \mapsto \lvert z \rvert$ è un omomorfismo da $\mathbb{C}^{\times}$ sui reali positivi, poiché $\lvert zw \rvert = \lvert z \rvert \lvert w \rvert$ e $\lvert r \rvert = r$ per $r > 0$. Il suo nucleo è la circonferenza $\{z : \lvert z \rvert = 1\}$.
2. No. L'immagine di un gruppo abeliano è abeliano, poiché $\varphi(a)\varphi(b) = \varphi(ab) = \varphi(ba) = \varphi(b)\varphi(a)$, e $S_3$ non è abeliano.
3. Il nucleo è $\{(a, -a)\} = \langle (1, -1) \rangle$, e l'applicazione è suriettiva. Quindi $(\mathbb{Z} \times \mathbb{Z})/\langle (1, -1) \rangle \cong \mathbb{Z}$.
:::

::: answer chk:hom-correspondence
1. I sottogruppi $d\mathbb{Z}$ con $d \mid 12$: $\mathbb{Z}$, $2\mathbb{Z}$, $3\mathbb{Z}$, $4\mathbb{Z}$, $6\mathbb{Z}$ e $12\mathbb{Z}$. Essi corrispondono ai sottogruppi $\langle d \rangle$ di $\mathbb{Z}/12$.
2. $H + N = 6\mathbb{Z} + 4\mathbb{Z} = 2\mathbb{Z}$ e $H \cap N = 12\mathbb{Z}$. Il teorema dà $2\mathbb{Z}/4\mathbb{Z} \cong 6\mathbb{Z}/12\mathbb{Z}$, due gruppi di ordine 2.
3. $G/N$ ha ordine primo 5, quindi i suoi unici sottogruppi sono quello banale e tutto il gruppo (@thm:cos-lagrange). Quindi due sottogruppi contengono $N$: $N$ e $G$.
:::

::: answer chk:hom-abelianization
1. $[a, b] = aba^{-1}b^{-1} = aa^{-1}bb^{-1} = e$.
2. $(1\ 2\ 3)$ è il commutatore $[(1\ 2), (1\ 3)]$, e un omomorfismo in un gruppo abeliano manda ogni commutatore nell'elemento neutro.
3. $Q_8/Q_8'$ è il gruppo di Klein a quattro elementi $\{N, iN, jN, kN\}$. Per il punto 3 della @prop:hom-abelianization gli omomorfismi $Q_8 \to \mathbb{Z}/2$ corrispondono a quelli da $V_4$. Un omomorfismo da $V_4$ a $\mathbb{Z}/2$ è determinato dalle immagini di $iN$ e $jN$, che possono essere elementi qualsiasi, quindi ce ne sono 4. Quelli non banali hanno per nucleo $\langle i \rangle$, $\langle j \rangle$ e $\langle k \rangle$.
:::

::: answer chk:hom-linear
1. Il nucleo è il piano $x + y + z = 0$, e le sue classi laterali sono i piani paralleli $x + y + z = c$. Per il primo teorema di isomorfismo, $\mathbb{R}^3/\ker T \cong \mathbb{R}$, con il piano $x + y + z = c$ mandato in $c$.
2. $8/2 = 4$ elementi. È uno spazio vettoriale su $\mathbb{Z}/2$, di dimensione 2.
:::

## Esercizi

::: solution exr:hom-test-maps
1. Sì: $3(a + b) = 3a + 3b$.
2. Sì: $\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$.
3. No: $(1 + 1)^2 = 4$, ma $1^2 + 1^2 = 2$.
4. No: $(AB)^{-1} = B^{-1}A^{-1}$, che differisce da $A^{-1}B^{-1}$ quando $A$ e $B$ non commutano, per esempio con le matrici del @chk:hom-homomorphisms.
5. Sì: 3 divide 6, quindi $a \bmod 3$ dipende solo da $a \bmod 6$, e la riduzione rispetta le somme.
6. No: manda $e$ in $(1\ 2)$, il che viola la @prop:hom-basic.
:::

::: solution exr:hom-kernels-images
1. $4x \equiv 0 \pmod 6$ esattamente quando $3 \mid x$, quindi il nucleo è $3\mathbb{Z}$. L'immagine è $\{0, 2, 4\}$.
2. Il nucleo è la circonferenza $\lvert z \rvert = 1$, e l'immagine è formata dai reali positivi.
3. L'applicazione è l'applicazione quoziente $D_4 \to D_4/\langle r \rangle$ con le due classi laterali chiamate $1$ e $-1$, quindi è un omomorfismo. Il nucleo è $\langle r \rangle$ e l'immagine è $\{1, -1\}$.
4. $3x \equiv 0 \pmod{12}$ esattamente quando $4 \mid x$, quindi il nucleo è $\{0, 4, 8\}$. L'immagine è $\{0, 3, 6, 9\}$, e $12 = 3 \cdot 4$.
:::

::: solution exr:hom-normal-d4
Normali: $\{e\}$ e $D_4$; il centro $\{e, r^2\}$; e i tre sottogruppi di ordine 4, $\langle r \rangle$, $\{e, r^2, s, r^2 s\}$ e $\{e, r^2, rs, r^3 s\}$, che hanno indice 2. In tutto sono sei. I quattro sottogruppi $\langle r^k s \rangle$ di ordine 2 non sono normali, poiché $r(r^k s)r^{-1} = r^{k+2}s$ è un'altra riflessione.
:::

::: solution exr:hom-aut-z8
$U(8) = \{1, 3, 5, 7\}$, quindi gli automorfismi sono $\mu_1, \mu_3, \mu_5, \mu_7$, e $\mu_a \mu_b = \mu_{ab}$. Poiché $3^2 = 9$, $5^2 = 25$ e $7^2 = 49$ sono tutti congrui a $1$ modulo 8, ogni $\mu_k$ è la propria inversa. I prodotti di due elementi distinti di $\{\mu_3, \mu_5, \mu_7\}$ danno il terzo: $3 \cdot 5 = 15 \equiv 7$, $3 \cdot 7 = 21 \equiv 5$, $5 \cdot 7 = 35 \equiv 3$. Questa è la tabella di $V_4$. $\mathbb{Z}/4$ ha un elemento di ordine 4 e questo gruppo non ne ha nessuno, quindi non sono isomorfi.
:::

::: solution exr:hom-center-dn
Un elemento è centrale esattamente quando commuta con i generatori $r$ e $s$. Una rotazione $r^k$ commuta con $r$, e $sr^k = r^{-k}s$, quindi $r^k$ commuta con $s$ esattamente quando $r^{2k} = e$, cioè quando $n \mid 2k$. Per $n$ dispari questo significa $r^k = e$. Per $n$ pari significa $k \equiv 0$ oppure $k \equiv n/2 \pmod n$. Una riflessione $r^k s$ non commuta con $r$, poiché $r(r^k s)r^{-1} = r^{k+2}s \neq r^k s$ per $n \geq 3$.
:::

::: solution exr:hom-z2-mod-diagonal
L'applicazione $(a, b) \mapsto a - b$ è un omomorfismo da $\mathbb{Z} \times \mathbb{Z}$ su $\mathbb{Z}$, con nucleo $\{(a, a)\} = \langle (1, 1) \rangle$. Il primo teorema di isomorfismo dà l'affermazione. Per la seconda, $(a, b) \mapsto (a \bmod 2, b)$ è un omomorfismo su $\mathbb{Z}/2 \times \mathbb{Z}$ con nucleo $\langle (2, 0) \rangle$, quindi il quoziente è $\mathbb{Z}/2 \times \mathbb{Z}$.
:::

::: solution exr:hom-center-cyclic-quotient
Sia $Z = Z(G)$ e sia $gZ$ un generatore di $G/Z$. Ogni elemento di $G$ appartiene a una classe laterale $g^k Z$, quindi è della forma $g^k z$ con $z$ in $Z$. Due elementi di questo tipo commutano: $g^k z \, g^l w = g^{k+l} zw = g^l w \, g^k z$, poiché $z$ e $w$ commutano con tutto. Se $|G| = 8$ e $|Z| = 4$, allora $G/Z$ ha ordine 2 ed è ciclico, quindi $G$ è abeliano e $Z = G$ ha ordine 8, il che è una contraddizione.
:::

::: solution exr:hom-commutator-dn
Per l'@ex:hom-commutators, $D_n'$ contiene $r^2$, quindi contiene $\langle r^2 \rangle$. Viceversa, $\langle r^2 \rangle$ è normale: è un sottogruppo del gruppo ciclico $\langle r \rangle$, e $s r^{2} s^{-1} = r^{-2}$. Nel quoziente le classi laterali di $r$ e $s$ commutano, poiché $rs = sr^{-1} = sr \cdot r^{-2}$. Esse generano il quoziente, quindi il quoziente è abeliano, e $D_n' \subseteq \langle r^2 \rangle$ per la @prop:hom-abelianization. Per $n$ dispari, $r^2$ genera $\langle r \rangle$, quindi $D_n/D_n'$ ha ordine 2. Per $n$ pari, $\langle r^2 \rangle$ ha ordine $n/2$, e $D_n/D_n'$ ha ordine 4.
:::

::: solution exr:hom-homs-z6-z4
1. Un omomorfismo $\varphi$ è determinato da $x = \varphi(1)$, e $6x = \varphi(6 \cdot 1) = 0$ in $\mathbb{Z}/4$. Quindi $x$ è $0$ oppure $2$. Entrambi funzionano, per il punto 2.
2. Un omomorfismo è determinato da $x = \varphi(1)$, e $x$ deve soddisfare $mx \equiv 0 \pmod n$. Viceversa, un tale $x$ dà l'applicazione ben definita $a \mapsto ax$, poiché $a \equiv a' \pmod m$ implica $ax \equiv a'x \pmod n$. Sia $d = \gcd(m, n)$. Allora $n \mid mx$ esattamente quando $n/d$ divide $(m/d)x$, cioè quando $n/d$ divide $x$, poiché $m/d$ e $n/d$ sono primi tra loro. Ci sono $d$ multipli di $n/d$ in $\mathbb{Z}/n$.
:::

::: solution exr:hom-quotient-table
1. Costruisci la tabella con `cayley.Closure`, il sottogruppo con `subgroups.Generated`, e chiama `quotient.Table`. Restituisce 6 classi laterali di 4 elementi. La tabella non è simmetrica, quindi $S_4/V$ non è abeliano; i test del pacchetto lo verificano.
2. Per l'@ex:hom-s4-mod-v ogni classe laterale contiene esattamente una permutazione che fissa 4, e la classe laterale di $\sigma$ ha l'ordine di $\sigma$ in $S_3$. Quindi gli ordini sono $1, 2, 2, 2, 3, 3$. Un gruppo non abeliano di ordine 6 con questi ordini è $S_3$, e l'@ex:hom-s4-mod-v lo dimostra.
3. $\langle r \rangle$ ha indice 2, quindi il quoziente ha due classi laterali, le rotazioni e le riflessioni, con la tabella di $\mathbb{Z}/2$.
:::

::: solution exr:hom-correspondence-proof
Sia $H \supseteq N$ un sottogruppo. Allora $\pi(H)$ è un sottogruppo, come immagine di un omomorfismo ristretto a $H$ (@prop:hom-kernel-image). Sia $\bar H \le G/N$. Se $\pi(a)$ e $\pi(b)$ stanno in $\bar H$, allora anche $\pi(ab^{-1}) = \pi(a)\pi(b)^{-1}$ ci sta. Quindi $\pi^{-1}(\bar H)$ è un sottogruppo, e contiene $N = \pi^{-1}(\{N\})$.

Le applicazioni sono inverse. Poiché $\pi$ è suriettiva, $\pi(\pi^{-1}(\bar H)) = \bar H$. Nell'altro ordine, $\pi^{-1}(\pi(H))$ è l'insieme degli $a$ tali che $aN = hN$ per un certo $h$ in $H$, che è $HN = H$, poiché $N \subseteq H$. Entrambe le applicazioni conservano l'inclusione, per definizione.

Per l'indice, manda la classe laterale $aH$ nella classe laterale $\pi(a)\pi(H)$ di $H/N$ in $G/N$. Ora $aH = bH$ esattamente quando $a^{-1}b \in H$, esattamente quando $\pi(a^{-1}b) \in \pi(H)$, poiché $H = \pi^{-1}(\pi(H))$. Quindi l'applicazione è ben definita e iniettiva, ed è suriettiva poiché $\pi$ lo è.

Per la normalità: se $H$ è normale, allora $\pi(g)\pi(h)\pi(g)^{-1} = \pi(ghg^{-1}) \in \pi(H)$. Viceversa, se $\pi(H)$ è normale, allora $\pi(ghg^{-1}) \in \pi(H)$, quindi $ghg^{-1} \in \pi^{-1}(\pi(H)) = H$.
:::

::: solution exr:hom-second-proof
$HN$ è un sottogruppo: contiene $e$; un prodotto è $hn \cdot h'n' = hh' \cdot (h'^{-1}nh')n'$, che sta in $HN$ poiché $N$ è normale; e un inverso è $(hn)^{-1} = h^{-1} \cdot (hn^{-1}h^{-1})$, che sta in $HN$. $N$ è normale in $HN$ perché è normale in $G$. Sia $\psi : H \to HN/N$, $\psi(h) = hN$. È un omomorfismo, l'applicazione quoziente ristretta a $H$. È suriettiva, poiché $hnN = hN$. Il suo nucleo è $\{h \in H : h \in N\} = H \cap N$, che è quindi normale in $H$. Il primo teorema di isomorfismo dà $H/(H \cap N) \cong HN/N$.
:::

::: solution exr:hom-inner-center
L'applicazione $g \mapsto c_g$ è un omomorfismo da $G$ su $\operatorname{Inn}(G)$, e il suo nucleo è $Z(G)$ per la @sec:hom-automorphisms. Il primo teorema di isomorfismo dà $G/Z(G) \cong \operatorname{Inn}(G)$. Quindi $\operatorname{Inn}(D_4) \cong D_4/\{e, r^2\}$, il gruppo di Klein a quattro elementi, per l'@ex:hom-quotients, e $\operatorname{Inn}(S_3) \cong S_3/\{e\} \cong S_3$.
:::

::: solution exr:hom-aut-cyclic-proof
Ogni $\mu_k$ è un omomorfismo, poiché $k(a + b) = ka + kb$. Se $k$ è un elemento invertibile con inverso $l$, allora $\mu_l$ è l'inversa di $\mu_k$, quindi $\mu_k$ è un automorfismo. Inoltre $\mu_k \mu_l = \mu_{kl}$, quindi $k \mapsto \mu_k$ è un omomorfismo da $U(n)$ a $\operatorname{Aut}(\mathbb{Z}/n)$. È iniettivo, poiché $\mu_k(1) = k$. È suriettivo: sia $\varphi$ un automorfismo e $k = \varphi(1)$. Allora $\varphi(a) = \varphi(a \cdot 1) = ak$ per la @prop:hom-basic, quindi $\varphi = \mu_k$. Poiché $\varphi$ è suriettiva, $k$ genera $\mathbb{Z}/n$, quindi $\gcd(k, n) = 1$ per il @cor:cos-generators, e $k$ è un elemento invertibile.
:::

::: solution exr:hom-no-onto-q8-z4
Supponiamo che $\varphi : Q_8 \to \mathbb{Z}/4$ sia suriettiva. Per l'@eq:hom-count il nucleo ha ordine 2. L'unico elemento di ordine 2 in $Q_8$ è $-1$, quindi il nucleo è $\{1, -1\}$. Allora $\mathbb{Z}/4 \cong Q_8/\{1, -1\}$ per il primo teorema di isomorfismo. Ma il quadrato di ogni elemento di $Q_8/\{1, -1\}$ è l'elemento neutro (@chk:hom-quotients), mentre in $\mathbb{Z}/4$ si ha $1 + 1 = 2 \neq 0$. Questa è una contraddizione.
:::

::: solution exr:hom-squares
Un coniugato di un quadrato è un quadrato: $gx^2g^{-1} = (gxg^{-1})^2$. Quindi il coniugio per $g$ manda i generatori di $G^2$ in $G^2$, e $G^2$ è normale, come nella dimostrazione della @prop:hom-abelianization. In $G/G^2$, $(aG^2)^2 = a^2G^2 = G^2$, quindi ogni elemento è il proprio inverso. Un gruppo in cui ogni elemento è il proprio inverso è abeliano: $ab = (ab)^{-1} = b^{-1}a^{-1} = ba$. Quindi $G/G^2$ è abeliano, e $G' \subseteq G^2$ per la @prop:hom-abelianization.
:::

::: solution exr:hom-noether-operators
1. Se $x + N = x' + N$, allora $x - x' \in N$, quindi $\omega x - \omega x' = \omega(x - x') \in \omega N \subseteq N$.
2. Se $\varphi(x) = 0$, allora $\varphi(\omega x) = \omega\varphi(x) = \omega 0 = 0$. Se $y = \varphi(x)$, allora $\omega y = \varphi(\omega x)$ sta nell'immagine. L'isomorfismo $\bar\varphi$ soddisfa $\bar\varphi(\omega(x + K)) = \bar\varphi(\omega x + K) = \varphi(\omega x) = \omega\varphi(x)$, dove $K = \ker \varphi$.
3. Per due $\Omega$-sottogruppi $H$ e $N$, la somma $H + N$ e l'intersezione $H \cap N$ sono $\Omega$-sottogruppi, e l'applicazione $H \to (H + N)/N$ dell'@exr:hom-second-proof è un $\Omega$-omomorfismo. Per $K \subseteq N$, l'applicazione $M/K \to M/N$ del @thm:hom-third-isomorphism è un $\Omega$-omomorfismo. In ogni caso il punto 2 rende l'isomorfismo un $\Omega$-omomorfismo.
4. Per $\Omega$ vuoto, tutti i sottogruppi. Per un campo $F$ che agisce su $V$, i sottospazi, e i teoremi diventano quelli di A2, Capitolo 2. Per $\Omega = \{T\}$, i sottospazi $W$ con $T(W) \subseteq W$, i sottospazi invarianti di A2, Capitolo 4.
:::
