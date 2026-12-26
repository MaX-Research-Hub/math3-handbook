---
title: Soluzioni
source: content/A3-groups/07-products/solutions.md
source_hash: "67e7edee"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sdp-external
1. In $\mathbb{Z}/4$ l'elemento $2$ ha ordine 2, e in $\mathbb{Z}/6$ l'elemento $3$ ha ordine 2, quindi $(2, 3)$ ha ordine $\operatorname{lcm}(2, 2) = 2$. La coppia $((1\ 2\ 3), (1\ 2))$ ha ordine $\operatorname{lcm}(3, 2) = 6$.
2. $\gcd(6, 35) = 1$, quindi $\mathbb{Z}/6 \times \mathbb{Z}/35 \cong \mathbb{Z}/210$ è ciclico. $\gcd(6, 15) = 3$, quindi ogni elemento di $\mathbb{Z}/6 \times \mathbb{Z}/15$ ha ordine che divide $\operatorname{lcm}(6, 15) = 30 < 90$, e il gruppo non è ciclico.
3. Serve $k \equiv 2 \pmod 3$ e $k \equiv 3 \pmod 4$. I numeri $3, 7, 11$ sono congrui a $3$ modulo 4, e di questi solo $11$ è congruo a $2$ modulo 3. Quindi $k = 11$.
:::

::: answer chk:sdp-internal
1. $\langle 4 \rangle = \{0, 4, 8\}$ e $\langle 3 \rangle = \{0, 3, 6, 9\}$ sono normali, poiché $\mathbb{Z}/12$ è abeliano. Si intersecano solo in $0$, quindi la loro somma ha $3 \cdot 4 = 12$ elementi e coincide con tutto $\mathbb{Z}/12$. Il prodotto è $\mathbb{Z}/3 \times \mathbb{Z}/4$.
2. $U(8) = \langle 3 \rangle \times \langle 5 \rangle$, poiché $\langle 3 \rangle = \{1, 3\}$ e $\langle 5 \rangle = \{1, 5\}$ si intersecano solo in $1$ e $3 \cdot 5 = 15 \equiv 7$. Anche la coppia $\langle 3 \rangle$ e $\langle 7 \rangle$ funziona.
3. Un gruppo di ordine 4 è abeliano per il @cor:act-order-p-squared, e un gruppo di ordine 2 è ciclico. Quindi $H \times K$ è abeliano, mentre $D_4$ non lo è, poiché $s r s^{-1} = r^{-1} \neq r$.
:::

::: answer chk:sdp-semidirect
1. $(1, 1)(3, 1) = (1 + 2 \cdot 3, 2) = (0, 2)$ e $(3, 1)(1, 1) = (3 + 2 \cdot 1, 2) = (5, 2)$. I due prodotti sono diversi, quindi il gruppo non è abeliano.
2. Da $y = 2x + 1$ si ricava $x = 3(y - 1) = 3y + 2$, poiché $3 \cdot 2 = 6 \equiv 1$ modulo 5. Quindi l'inversa è $x \mapsto 3x + 2$.
3. Serve $a^3 \equiv 1$ modulo 9. Poiché $4^3 = 64 = 63 + 1$ e $7^3 = 343 = 342 + 1$, e gli altri elementi invertibili $2, 5, 8$ hanno cubi $8, 8, 8$ modulo 9, la risposta è $a \in \{1, 4, 7\}$.
:::

::: answer chk:sdp-classify
1. $3^3 = 27 \equiv 1$ e $9^3 = 729 \equiv 1$ modulo 13, quindi $a \in \{1, 3, 9\}$. Poiché $9 = 3^2$, gli elementi invertibili $3$ e $9$ danno prodotti isomorfi. L'elemento invertibile $1$ dà il gruppo ciclico $\mathbb{Z}/39$.
2. Per $15 = 3 \cdot 5$, $3$ non divide $5 - 1 = 4$, quindi c'è un solo gruppo, $\mathbb{Z}/15$. Per $57 = 3 \cdot 19$, $3$ divide $18$, quindi ci sono due gruppi.
3. $(1, 1)^2 = (1 + 7 \cdot 1, 0) = (0, 0)$. Poiché $(0, 1)^{-1} = (0, 1)$, si ottiene $(0, 1)(1, 0)(0, 1) = (7, 1)(0, 1) = (7, 0)$. Quindi il coniugio per $(0, 1)$ trasforma $(1, 0)$ nel suo inverso.
:::

::: answer chk:sdp-extensions
1. L'unico sottogruppo di ordine 3 in $\mathbb{Z}/9$ è $\langle 3 \rangle$. Un complemento sarebbe un sottogruppo di ordine 3 che interseca $\langle 3 \rangle$ solo in $0$, e non ce ne è nessuno.
2. Sì. $V$ è normale in $S_4$, e $H \cong S_3$ ha ordine 6. Ogni elemento di $V$ diverso da $e$ sposta 4, quindi $V \cap H = \{e\}$, e $|VH| = 4 \cdot 6 = 24$. Quindi $H$ è un complemento e $S_4 \cong V \rtimes S_3$.
3. Nessuno di essi. In ogni caso $|N| = 4$ e $[G : N] = 2$ hanno il fattore comune 2.
:::

::: answer chk:sdp-wreath
1. $|S_3 \wr S_2| = 6^2 \cdot 2 = 72$ e $|\mathbb{Z}/3 \wr S_8| = 3^8 \cdot 8! = 6561 \cdot 40320 = 264\,539\,520$.
2. Il quarto di giro manda $e_1 \mapsto e_2$ e $e_2 \mapsto -e_1$, con matrice $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. La riflessione rispetto a $y = x$ scambia $e_1$ ed $e_2$, con matrice $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$.
3. Con $\sigma = (1\ 2\ 3)$, l'@eq:sdp-shuffle dà $\varphi_\sigma(1, 1, 0) = (0, 1, 1)$, poiché il posto $\sigma(i)$ riceve l'elemento del posto $i$. Quindi il prodotto è $\big((1, 0, 0) + (0, 1, 1), \ \sigma\big) = \big((1, 1, 1), (1\ 2\ 3)\big)$.
:::

## Esercizi

::: solution exr:sdp-orders
1. Per la @prop:sdp-order-lcm, $(1, 1)$ ha ordine $\operatorname{lcm}(4, 6) = 12$, $(2, 3)$ ha ordine $\operatorname{lcm}(2, 2) = 2$ e $(3, 2)$ ha ordine $\operatorname{lcm}(4, 3) = 12$. L'ordine massimo è $12$, poiché ogni ordine divide $\operatorname{lcm}(4, 6)$.
2. No: ogni elemento di $\mathbb{Z}/2 \times \mathbb{Z}/4$ ha ordine al più 4. Sì: $\gcd(4, 9) = 1$, quindi $\mathbb{Z}/4 \times \mathbb{Z}/9 \cong \mathbb{Z}/36$ per il @thm:sdp-crt.
3. $((1\ 2\ 3), 1)$ ha ordine $\operatorname{lcm}(3, 2) = 6$.
:::

::: solution exr:sdp-recognise
1. Sì. $\langle 2 \rangle$ ha ordine 5 e $\langle 5 \rangle$ ha ordine 2, entrambi sono normali, la loro intersezione è $0$ e la loro somma ha 10 elementi. Quindi $\mathbb{Z}/10 \cong \mathbb{Z}/5 \times \mathbb{Z}/2$.
2. No. $K = \{0, 4\} \subseteq H$, quindi $H \cap K = K$ e $H + K = H \neq G$.
3. No. $H \cap K = \{e\}$ e $HK = S_3$, ma $K$ non è normale: $(1\ 3)(1\ 2)(1\ 3) = (2\ 3) \notin K$.
4. Sì. $V_4$ è abeliano, quindi entrambi i sottogruppi sono normali, la loro intersezione è solo $e$ e $HK$ ha 4 elementi.
:::

::: solution exr:sdp-small-semidirect
1. $(1, 1)(2, 1) = (1 + 2 \cdot 2, 2) = (0, 2)$ e $(2, 1)(1, 1) = (2 + 2 \cdot 1, 2) = (4, 2)$.
2. $(0, 1)^k = (0, k)$, quindi $(0, 1)$ ha ordine 4. Per $(1, 1)$: $(1, 1)^2 = (1 + 2, 2) = (3, 2)$, $(1, 1)^3 = (3 + 4, 3) = (2, 3)$ e $(1, 1)^4 = (2 + 8, 0) = (0, 0)$. Quindi $(1, 1)$ ha ordine 4.
3. $(1, 1)^{-1} = (1, 1)^3 = (2, 3)$. Come verifica, $(1, 1)(2, 3) = (1 + 2 \cdot 2, 0) = (0, 0)$.
:::

::: solution exr:sdp-split-or-not
1. Si spezza, con complemento $\langle 3 \rangle = \{0, 3\}$.
2. Si spezza, con complemento $\langle (0, 1) \rangle$.
3. Non si spezza. Un complemento avrebbe ordine 4. I sottogruppi ciclici di ordine 4 sono generati da $(1, 0)$, $(3, 0)$, $(1, 1)$ oppure $(3, 1)$, e ciascuno di questi si eleva al quadrato dando $(2, 0)$. L'unico altro sottogruppo di ordine 4 è $\{(0, 0), (2, 0), (0, 1), (2, 1)\}$. Tutti contengono $(2, 0)$.
4. Non si spezza. L'unico sottogruppo di ordine 4 è $\langle 2 \rangle$, che contiene $4$.
:::

::: solution exr:sdp-units-16
1. $U(16) = \{1, 3, 5, 7, 9, 11, 13, 15\}$. Le potenze di 5 sono $5, 9, 13, 1$, quindi $\langle 5 \rangle$ ha ordine 4, e $-1 = 15 \notin \langle 5 \rangle$. Il gruppo è abeliano, quindi entrambi i sottogruppi sono normali, si intersecano solo in $1$, e il loro prodotto ha $2 \cdot 4 = 8$ elementi.
2. $U(20) \cong U(4) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$, poiché $U(4) = \{1, 3\}$ e $U(5)$ è ciclico di ordine 4, generato da 2.
3. Sì. $U(15) \cong U(3) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4 \cong U(16)$.
:::

::: solution exr:sdp-dihedral-product
1. $r^2$ ha ordine $m$, e $H = \{r^{2i}, r^{2i} s : 0 \leq i < m\}$ ha $2m$ elementi. Il sottogruppo $\langle r^2 \rangle$ ha indice 2 in $H$, e $s r^2 s^{-1} = r^{-2}$. Quindi $H = \langle r^2 \rangle \rtimes \langle s \rangle$ con $s$ che agisce per inversione, e $H \cong D_m$ per la @prop:sdp-dihedral e il @thm:sdp-internal-semidirect.
2. $H$ ha indice 2, quindi è normale per la @prop:hom-index-two. L'elemento $r^m$ commuta con $r$, e $s r^m s^{-1} = r^{-m} = r^m$ poiché $r^{2m} = e$. Quindi $K$ è centrale, dunque normale. Se $r^m = r^{2i}$, allora $2m$ divide $m - 2i$, che è dispari. Quindi $r^m \notin H$ e $H \cap K = \{e\}$.
3. $|HK| = 2m \cdot 2 = |D_n|$, quindi $D_n$ è il prodotto diretto interno di $H$ e $K$, e il @thm:sdp-internal-direct dà $D_n \cong D_m \times \mathbb{Z}/2$. Quando $m$ è pari, $r^m$ è una potenza pari di $r$, quindi $K \subseteq H$.
:::

::: solution exr:sdp-compute
1. Il test `TestTwelve` trova un elemento di ordine 1, uno di ordine 2, due di ordine 3, sei di ordine 4 e due di ordine 6. Il centro è $\{(0, 0), (0, 2)\}$, di ordine 2.
2. $\mathbb{Z}/12$ ha un elemento di ordine 12. $\mathbb{Z}/6 \times \mathbb{Z}/2$ ha tre elementi di ordine 2. $D_6$ ha sette elementi di ordine 2. $A_4$ ha tre elementi di ordine 2 e otto di ordine 3. $G$ ha un elemento di ordine 2, quindi non è nessuno di questi.
3. $(0, 1)^k = (0, k)$, quindi $(0, 1)$ ha ordine 4. Per ogni $(n, h)$, $(n, h)(0, 2) = (n, h + 2)$ e $(0, 2)(n, h) = ((-1)^2 n, h + 2) = (n, h + 2)$.
:::

::: solution exr:sdp-aut-v4
1. Un automorfismo conserva gli ordini, quindi manda i tre elementi di ordine 2 in elementi di ordine 2. È determinato da queste immagini, dunque $\operatorname{Aut}(V_4)$ si immerge in $S_3$. Viceversa, il prodotto di due elementi distinti di $\{a, b, c\}$ è il terzo. Una permutazione $\pi$ di $\{a, b, c\}$ con $\pi(e) = e$ conserva questa regola, quindi è un omomorfismo. Perciò $\operatorname{Aut}(V_4) \cong S_3$.
2. Per la @chk:sdp-extensions, $S_4 \cong V \rtimes_\varphi H$ con $H$ lo stabilizzatore di 4, che agisce per coniugio. Se $h \in H$ commuta con $(1\ 2)(3\ 4)$, allora $(h(1)\ h(2))(h(3)\ 4) = (1\ 2)(3\ 4)$, quindi $h(3) = 3$. Allo stesso modo $h$ fissa 2 e 1, dunque $h = e$. Perciò $H \to \operatorname{Aut}(V)$ è iniettiva ed è suriettiva poiché entrambi i gruppi hanno ordine 6.
:::

::: solution exr:sdp-wreath-action
1. L'elemento neutro $(e, e)$ fissa ogni punto. Per due elementi,
$$ (g, \sigma) \cdot \big((g', \tau) \cdot (i, x)\big) = (g, \sigma) \cdot (\tau(i), g'_{\tau(i)} x) = (\sigma\tau(i), \ g_{\sigma\tau(i)} \, g'_{\tau(i)} x) . $$
Il prodotto $(g \, \varphi_\sigma(g'), \sigma\tau)$ ha l'elemento $g_{\sigma\tau(i)} \, g'_{\sigma^{-1}\sigma\tau(i)} = g_{\sigma\tau(i)} \, g'_{\tau(i)}$ nella posizione $\sigma\tau(i)$, quindi dà lo stesso punto.
2. Se $(g, \sigma)$ fissa ogni punto, allora $\sigma(i) = i$ per ogni $i$, quindi $\sigma = e$, e $g_i x = x$ per ogni $x$, quindi $g_i = e$ quando $G$ agisce fedelmente.
3. $\mathbb{Z}/2 = S_2$ agisce fedelmente su due punti, quindi $\mathbb{Z}/2 \wr S_n$ agisce fedelmente su $2n$ punti. In `TestHyperoctahedral` la copia $i$ è la coppia $\{e_i, -e_i\}$.
:::

::: solution exr:sdp-normal-sylow
Sia $Q$ un $q$-sottogruppo di Sylow, di ordine $q^b$. Per il teorema di Lagrange $|P \cap Q|$ divide sia $|P|$ sia $q^b$, quindi $P \cap Q = \{e\}$. Poiché $P$ è normale, $PQ$ è un sottogruppo, di ordine $|P||Q| = |G|$ per la @prop:cos-product-formula. Quindi $Q$ è un complemento. Per $|G| = p^a q$, $G \cong P \rtimes \mathbb{Z}/q$.
:::

::: solution exr:sdp-cube-rotations
1. $-I$ commuta con ogni matrice, e $\det(-I) = (-1)^3 = -1$.
2. $R$ è il nucleo di $\det \colon B_3 \to \{\pm 1\}$, quindi è normale di indice 2. Il sottogruppo $\{I, -I\}$ è centrale, quindi è normale. Interseca $R$ solo in $I$, poiché $\det(-I) = -1$. Quindi $|R \{\pm I\}| = 24 \cdot 2 = 48 = |B_3|$, e la @def:sdp-internal-direct vale.
3. Per il @thm:sdp-internal-direct, $B_3 \cong R \times \mathbb{Z}/2 \cong S_4 \times \mathbb{Z}/2$.
:::

::: solution exr:sdp-rubik-positions
1. Sì: le torsioni hanno somma $3 \equiv 0$ e nient'altro cambia.
2. Sì: i ribaltamenti hanno somma $12 \equiv 0$ modulo 2. Questa posizione è nota come superflip.
3. No: la permutazione degli angoli è dispari e quella degli spigoli è pari.
4. Sì: entrambe le permutazioni sono dispari e le torsioni e i ribaltamenti sono 0.
:::

::: solution exr:sdp-coprime-split
1. $G$ è abeliano, quindi $(gh)^m = g^m h^m$, e $H$ è chiuso rispetto a prodotti e inversi; lo è anche $K$. Se $g \in H \cap K$, l'ordine di $g$ divide $\gcd(m, n) = 1$, quindi $g = e$.
2. $g = g^{um + vn} = g^{um} g^{vn}$. Poiché $(g^{um})^n = (g^{mn})^u = e$ e $(g^{vn})^m = e$ per la @prop:grp-order-divides, si ha $g^{um} \in K$ e $g^{vn} \in H$.
3. Se un primo $p$ divide $|H|$, il teorema di Cauchy fornisce un $h \in H$ di ordine $p$. Allora $p$ divide $m$. Quindi $|H|$ ha solo fattori primi di $m$, e $|K|$ solo fattori primi di $n$. Poiché $H \cap K = \{e\}$ e $HK = G$, si ha $|H||K| = mn$, e dunque $|H| = m$ e $|K| = n$.
:::

::: solution exr:sdp-projection
Per $n \in N$ e $h \in H$,
$$ (n, e)(e, h)(n, e)^{-1} = (n, h)(n^{-1}, e) = (n \, \varphi_h(n)^{-1}, h) . $$
Questo appartiene a $\{(e, h)\}$ esattamente quando $\varphi_h(n) = n$. Quindi 2 implica 1. Se $\varphi$ è banale, il prodotto si calcola componente per componente, e $(n, k)(e, h)(n, k)^{-1} = (e, khk^{-1})$, quindi 1 implica 2. Per la proiezione, $(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$, e la sua immagine $n_1 \varphi_{h_1}(n_2)$ coincide con $n_1 n_2$ per ogni scelta esattamente quando $\varphi$ è banale. Quindi 1 e 3 sono equivalenti. La copia di $N$ è sempre normale, le due copie si intersecano in $(e, e)$ e il loro prodotto è $G$. Per la @def:sdp-internal-direct, $G$ è il loro prodotto diretto interno esattamente quando la copia di $H$ è normale, cioè quando $\varphi$ è banale.
:::

::: solution exr:sdp-eight-by-two
1. $(n, 1)(n, 1) = (n + a n, 1 + 1) = ((1 + a)n, 0)$.
2. In $N$ l'unico elemento di ordine 2 è $(4, 0)$. Un elemento $(n, 1)$ ha ordine 2 quando $(1 + a)n \equiv 0$ modulo 8. Per $a = 1$ e $a = 5$ ciò significa $2n \equiv 0$ oppure $6n \equiv 0$, quindi $n \in \{0, 4\}$. Per $a = 3$ significa $4n \equiv 0$, quindi $n$ è pari. Per $a = 7$ vale per tutti gli 8 valori di $n$. I conteggi sono $3, 5, 3, 9$.
3. Per $a = 1$ il gruppo è abeliano e il centro ha 16 elementi. Sia $a \neq 1$. Allora $(m, 1)(1, 0) = (m + a, 1)$ e $(1, 0)(m, 1) = (1 + m, 1)$ sono diversi, quindi nessun $(m, 1)$ è centrale. L'elemento $(m, 0)$ commuta con $N$, e $(0, 1)(m, 0) = (am, 1)$, mentre $(m, 0)(0, 1) = (m, 1)$. Quindi $(m, 0)$ è centrale quando $(a - 1)m \equiv 0$ modulo 8. Questo dà 2 elementi per $a = 3$, 4 per $a = 5$ e 2 per $a = 7$.
4. Le coppie (centro, elementi di ordine 2) sono $(16, 3)$, $(2, 5)$, $(4, 3)$ e $(2, 9)$, tutte diverse.
:::

::: solution exr:sdp-many-factors
Per $i \neq j$, $H_i \cap H_j$ è contenuto in $H_i \cap \prod_{l \neq i} H_l = \{e\}$, quindi gli elementi di $H_i$ e $H_j$ commutano per il @lem:sdp-commute. Quindi l'applicazione è un omomorfismo ed è suriettiva poiché $G = H_1 \cdots H_k$. Se $h_1 \cdots h_k = e$, allora $h_i^{-1} = \prod_{l \neq i} h_l$, dopo aver portato $h_i$ al primo posto. Quindi $h_i \in H_i \cap \prod_{l \neq i} H_l$ e $h_i = e$. Il nucleo è banale. In $V_4 = \{e, a, b, c\}$ i tre sottogruppi $\langle a \rangle$, $\langle b \rangle$ e $\langle c \rangle$ si intersecano a due a due in $e$, ma $\langle a \rangle \times \langle b \rangle \times \langle c \rangle$ ha 8 elementi mentre $V_4$ ne ha 4.
:::

::: solution exr:sdp-sylow-symmetric
1. Il coniugio cambia i nomi dei punti: $d a d^{-1} = (d(1)\ d(2)\ d(3)) = (4\ 5\ 6) = b$, e allo stesso modo $d b d^{-1} = c$ e $d c d^{-1} = a$. I 3-cicli $a$, $b$, $c$ sono disgiunti, quindi $N = \langle a, b, c \rangle \cong (\mathbb{Z}/3)^3$, e $d$ normalizza $N$. Gli elementi di $N$ mantengono ogni blocco, mentre $d$ e $d^2$ spostano i blocchi, quindi $N \cap \langle d \rangle = \{e\}$. Il coniugio per $d$ sposta le coordinate lungo il 3-ciclo dei blocchi, come nell'@eq:sdp-shuffle. Per il @thm:sdp-internal-semidirect, $P \cong \mathbb{Z}/3 \wr \mathbb{Z}/3$.
2. $|P| = 3^3 \cdot 3 = 81$. In $9!$ i fattori $3$ e $6$ danno uno 3 ciascuno e $9$ ne dà due, quindi $3^4$ è la massima potenza di 3 che divide $9!$.
3. Applica prima $d$ e poi $a$: $1 \mapsto 4 \mapsto 7 \mapsto 2 \mapsto 5 \mapsto 8 \mapsto 3 \mapsto 6 \mapsto 9 \mapsto 1$. Quindi $ad = (1\ 4\ 7\ 2\ 5\ 8\ 3\ 6\ 9)$.
4. Un elemento $(t, e)$ di $N$ commuta con $d$ esattamente quando lo spostamento fissa $t$, cioè quando $t = (i, i, i)$; queste sono le potenze di $abc$. Un elemento $(t, \sigma)$ con $\sigma \neq e$ non è centrale: $(t, \sigma)(s, e) = (t + \varphi_\sigma(s), \sigma)$ e $(s, e)(t, \sigma) = (s + t, \sigma)$ differiscono quando $\varphi_\sigma(s) \neq s$, per esempio per $s = (1, 0, 0)$.
:::

::: solution exr:sdp-order-eight
1. Se ogni $x$ soddisfa $x^2 = e$, allora $xy = (xy)^{-1} = y^{-1} x^{-1} = yx$, quindi $G$ è abeliano. Allora $G$ è uno spazio vettoriale su $\mathbb{Z}/2$ di dimensione 3, quindi $G \cong (\mathbb{Z}/2)^3$.
2. $N = \langle a \rangle$ ha indice 2, quindi è normale, e $G = N \cup bN$. Il coniugio per $b$ manda $a$ in un elemento di ordine 4 in $N$, che è $a$ oppure $a^{-1}$. Poiché $G/N$ ha ordine 2, $b^2 \in N$. Se $b^2 = a^{\pm 1}$, allora $b$ ha ordine 8, il caso già trattato. Quindi $b^2 \in \{e, a^2\}$.
3. Se $bab^{-1} = a$ e $b^2 = e$, allora $G = \langle a \rangle \times \langle b \rangle \cong \mathbb{Z}/4 \times \mathbb{Z}/2$. Se $bab^{-1} = a$ e $b^2 = a^2$, allora $G$ è abeliano e $(ab)^2 = a^2 b^2 = a^4 = e$, quindi $ab$ è una nuova scelta di $b$ nel primo caso. Se $bab^{-1} = a^{-1}$ e $b^2 = e$, allora $G \cong \mathbb{Z}/4 \rtimes \mathbb{Z}/2 \cong D_4$ per la @prop:sdp-dihedral. Se $bab^{-1} = a^{-1}$ e $b^2 = a^2$, allora $a \mapsto i$, $b \mapsto j$ dà un isomorfismo con $Q_8$, poiché $j i j^{-1} = -i$ e $j^2 = -1 = i^2$.
:::

::: solution exr:sdp-schur-zassenhaus-abelian
1. $s_Q t_Q^{-1}$ appartiene a $N$, poiché $s_Q$ e $t_Q$ stanno nella stessa classe laterale. Poiché $N$ è abeliano, $\prod_Q s_Q t_Q^{-1} \cdot \prod_Q t_Q u_Q^{-1} = \prod_Q s_Q u_Q^{-1}$. L'insieme $nS$ contiene l'elemento $n s_Q$ nella classe laterale $n s_Q N = Q$, poiché $N$ è normale, quindi $d(nS, S) = \prod_Q n = n^k$.
2. La classe laterale $gQ$ contiene $g s_Q$, quindi $gS$ è un trasversale. Allora $d(gS, gT) = \prod_Q g s_Q t_Q^{-1} g^{-1} = g \, d(S, T) \, g^{-1}$, poiché il coniugio per $g$ è un automorfismo di $N$. Per il punto 1 la relazione è un'equivalenza, e $g$ manda trasversali equivalenti in trasversali equivalenti.
3. L'applicazione $n \mapsto n^k$ è un omomorfismo del gruppo abeliano $N$. Se $n^k = e$, allora l'ordine di $n$ divide $\gcd(k, m) = 1$. Quindi è una biiezione di $N$. Per i trasversali $S$ e $T$, $d(nS, T) = n^k d(S, T)$, che è $e$ per esattamente un $n$. Quindi esattamente un $n$ manda la classe di $S$ nella classe di $T$.
4. Per il punto 3 ci sono $|N| = m$ classi, e $G$ agisce transitivamente su di esse. Lo stabilizzatore $H$ di una classe ha ordine $|G|/m = k$ per il teorema orbita-stabilizzatore, e $H \cap N = \{e\}$ poiché $N$ agisce liberamente. Quindi $|HN| = km = |G|$, e $H$ è un complemento di $N$.
:::

::: solution exr:sdp-order-twelve
1. I quattro gruppi dell'@ex:sdp-order-12 sono distinti. $\mathbb{Z}/12$ è ciclico, mentre $\mathbb{Z}/6 \times \mathbb{Z}/2$ è abeliano e non ciclico. $D_6$ non è abeliano e non ha elementi di ordine 4, mentre $\mathbb{Z}/3 \rtimes \mathbb{Z}/4$ ha sei elementi di ordine 4.
2. Per il @thm:syl-third il numero di 3-sottogruppi di Sylow è 1 oppure 4. Se è 4, si intersecano a due a due in $e$ e danno 8 elementi di ordine 3. Un 2-sottogruppo di Sylow ha 4 elementi, nessuno dei quali di ordine 3, quindi è formato dai 4 elementi rimanenti. Dunque è unico e normale; chiamiamolo $V$. Un 3-sottogruppo di Sylow è un complemento, quindi $G \cong V \rtimes \mathbb{Z}/3$. Se l'azione fosse banale, $G$ sarebbe un prodotto diretto e il suo 3-sottogruppo di Sylow sarebbe normale, contro l'ipotesi. Il gruppo $\operatorname{Aut}(\mathbb{Z}/4) \cong U(4)$ ha ordine 2, quindi non ha elementi di ordine 3. Perciò $V \cong V_4$.
3. Per l'@exr:sdp-aut-v4, $\operatorname{Aut}(V_4) \cong S_3$, che ha due elementi di ordine 3, inversi l'uno dell'altro. Quindi un'azione non banale manda il generatore in uno dei due 3-cicli, e l'inversione $\alpha(h) = -h$ di $\mathbb{Z}/3$ scambia le due possibilità. Per la @prop:sdp-isomorphic-twists danno gruppi isomorfi. In $A_4$ il sottogruppo $V$ è normale con il complemento $\langle (1\ 2\ 3) \rangle$, e $A_4$ non è abeliano, quindi $A_4$ è questo gruppo.
:::

::: solution exr:sdp-sylow-iterated
1. $|P_k| = |P_{k-1}|^p \cdot p$. Se $|P_{k-1}| = p^{e}$ con $e = 1 + \dots + p^{k-2}$, allora $|P_k| = p^{pe + 1}$ e $pe + 1 = 1 + p + \dots + p^{k-1}$.
2. Tra $1, \dots, p^k$ ci sono $p^{k-i}$ multipli di $p^i$. Un numero divisibile esattamente per $p^j$ viene contato per $i = 1, \dots, j$. Quindi l'esponente di $p$ in $(p^k)!$ è $p^{k-1} + \dots + p + 1$. Per l'@exr:sdp-wreath-action, $P_k$ agisce fedelmente su $p^k$ punti, quindi è un sottogruppo di $S_{p^k}$ di questo ordine.
3. Allo stesso modo l'esponente di $p$ in $n!$ è $\sum_{i \geq 1} \lfloor n / p^i \rfloor$, e $\lfloor n / p^i \rfloor = \sum_{j \geq i} a_j p^{j - i}$. Sommando su $i$ si ottiene $\sum_j a_j (1 + p + \dots + p^{j-1})$. Il prodotto dei $P_j$ usa $\sum_j a_j p^j = n$ punti e ha esattamente questo ordine.
:::
