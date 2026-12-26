---
title: Soluzioni
source: content/A3-groups/02-subgroups-cosets/solutions.md
source_hash: "3b453f5b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cos-subgroups
1. No. Vale per $s$ e $rs$, ma non per il loro prodotto $s \cdot rs = srs = r^{-1} = r^3$.
2. $\{0, 3, 6, 9\}$ è un sottogruppo: è finito e chiuso rispetto all'addizione modulo 12, quindi si applica la @prop:cos-finite-subgroup. $\{0, 3, 6\}$ non lo è, poiché manca $3 + 6 = 9$.
3. Sì. Il prodotto delle matrici con elemento in alto a destra $a$ e $b$ è la matrice con elemento in alto a destra $a + b$, l'identità ha $a = 0$ e l'inversa della matrice con elemento $a$ ha elemento $-a$.
:::

::: answer chk:cos-cyclic
1. $\langle 6 \rangle = \{0, 6, 12, 3, 9\}$ e $\langle 9 \rangle = \{0, 9, 3, 12, 6\}$. Sono lo stesso sottogruppo di ordine 5, poiché $\gcd(6, 15) = \gcd(9, 15) = 3$.
2. $1$, $3$, $5$ e $7$, i residui primi con 8 (@cor:cos-generators).
3. Sì. Le potenze di $2$ modulo 9 sono $2, 4, 8, 7, 5, 1$, quindi $2$ ha ordine 6 e genera $U(9)$.
:::

::: answer chk:cos-cayley-graphs
1. Le frecce per $2$ formano i due triangoli $0 \to 2 \to 4 \to 0$ e $1 \to 3 \to 5 \to 1$. Le linee per $3$ collegano $0$ con $3$, $2$ con $5$ e $4$ con $1$. Il grafo è un prisma ed è connesso, poiché $\{2, 3\}$ genera $\mathbb{Z}/6$: $3 - 2 = 1$.
2. Il cammino passa per $r$, $r^2$, $r^2 s$ e termina in $r^2 s r = r^2 r^{-1} s = rs$.
3. $ij = k$, $ji = -k$ e $(ij)^2 = k^2 = -1$.
:::

::: answer chk:cos-cosets
1. Le classi laterali sono $\{a, a + 6\}$ per $a = 0, 1, \dots, 5$. Sono 6, quindi l'indice è 6.
2. $r\langle s \rangle = \{r, rs\}$ e $\langle s \rangle r = \{r, sr\} = \{r, r^3 s\}$. Sono diverse.
3. No. Una classe laterale che contiene $1$ è $1 + \langle 3 \rangle = \{1, 4\}$.
:::

::: answer chk:cos-lagrange
1. Nessun elemento di ordine 8, poiché 8 non divide 20. Un sottogruppo di ordine 10 è consentito dal teorema di Lagrange, e $\mathbb{Z}/20$ ne ha uno, $\langle 2 \rangle$.
2. $\varphi(15) = 8$, quindi $7^8 \equiv 1$ e $7^{100} = (7^8)^{12} \cdot 7^4 \equiv 7^4$. Poiché $7^2 = 49 \equiv 4$ e $4^2 = 16 \equiv 1$, la risposta è $1$.
3. L'ordine divide 35, quindi è 1, 5, 7 oppure 35. Le condizioni escludono 1, 5 e 7, quindi $g$ ha ordine 35 e il gruppo è ciclico.
:::

::: answer chk:cos-converse
1. L'identità e le rotazioni di 120 e 240 gradi attorno all'asse per il vertice 4 e il centro della faccia opposta. Danno $e$, $(1\ 2\ 3)$ e $(1\ 3\ 2)$, a seconda del verso della rotazione.
2. Sì: $\{e\}$, $\langle s \rangle$, $\langle r \rangle$ e $D_4$ hanno ordini 1, 2, 4 e 8.
3. $6$, $5$ e $30$, e $30 = 6 \cdot 5$ come dice la legge della torre.
:::

::: answer chk:cos-lattice
1. I sottogruppi di $\mathbb{Z}/8$ formano una catena $\{0\} < \langle 4 \rangle < \langle 2 \rangle < \mathbb{Z}/8$. Il reticolo di $V_4$ ha $\{e\}$ in basso, i tre sottogruppi $\{e, a\}$, $\{e, b\}$, $\{e, c\}$ in mezzo e $V_4$ in cima.
2. $s \cdot r^2 s = s r^2 s = r^{-2} = r^2$, quindi l'estremo superiore di $\langle s \rangle$ e $\langle r^2 s \rangle$ è $\{e, r^2, s, r^2 s\}$. Poiché $s \cdot rs = r^3$, l'estremo superiore di $\langle s \rangle$ e $\langle rs \rangle$ contiene $r^3$ e $s$, quindi è tutto $D_4$.
3. $|H| = 3$, $|K| = 2$ e $H \cap K = \{0\}$, quindi $|H + K| = 6$. Infatti $H + K = \{0, 4, 8, 6, 10, 2\} = \langle 2 \rangle$.
:::

::: answer chk:cos-subspaces
1. Sono cinque: $\{0\}$, le tre rette generate da $(1, 0)$, $(0, 1)$ e $(1, 1)$, e l'intero gruppo. Tutte sono sottospazi, come per ogni sottogruppo su $\mathbb{Z}/p$.
2. Ha $3^2 = 9$ elementi e $27/9 = 3$ classi laterali.
3. $\mathbb{Q}$ è un sottogruppo di $(\mathbb{R}, +)$. Non è un sottospazio su $\mathbb{R}$, poiché $\sqrt 2 \cdot 1$ non è razionale.
:::

## Esercizi

::: solution exr:cos-subgroups-z8
Per il @thm:cos-cyclic-subgroups esiste un sottogruppo per ogni divisore. In $\mathbb{Z}/8$: $\{0\}$, $\langle 4 \rangle = \{0, 4\}$, $\langle 2 \rangle = \{0, 2, 4, 6\}$ e $\langle 1 \rangle$, una catena di quattro. In $\mathbb{Z}/10$: $\{0\}$, $\langle 5 \rangle = \{0, 5\}$, $\langle 2 \rangle = \{0, 2, 4, 6, 8\}$ e $\langle 1 \rangle$. Il suo reticolo è un rombo: $\langle 5 \rangle$ e $\langle 2 \rangle$ sono affiancati tra $\{0\}$ e $\mathbb{Z}/10$, come i divisori 2 e 5 tra 1 e 10.
:::

::: solution exr:cos-cosets-4z
1. $4\mathbb{Z}$, $1 + 4\mathbb{Z}$, $2 + 4\mathbb{Z}$ e $3 + 4\mathbb{Z}$, le classi di resto modulo 4. L'indice è 4.
2. $\{0, 4, 8\}$, $\{1, 5, 9\}$, $\{2, 6, 10\}$ e $\{3, 7, 11\}$. Ognuna ha 3 elementi, come $\langle 4 \rangle$.
:::

::: solution exr:cos-orders-u12
$1$ ha ordine 1. Poiché $5^2 = 25$, $7^2 = 49$ e $11^2 = 121$ sono $1$ modulo 12, gli altri tre hanno ordine 2. Nessun elemento ha ordine 4, quindi $U(12)$ non è ciclico. I prodotti sono $5 \cdot 7 = 35 \equiv 11$, $5 \cdot 11 = 55 \equiv 7$ e $7 \cdot 11 = 77 \equiv 5$. Quindi il prodotto di due qualsiasi tra $5$, $7$, $11$ è il terzo, che è la tabella di $V_4$ (@def:grp-klein-four) con $a = 5$, $b = 7$, $c = 11$.
:::

::: solution exr:cos-which-subgroups
1. Sì, è $\langle 4 \rangle$.
2. Sì. L'insieme è finito, e il prodotto di due elementi qualsiasi appartiene all'insieme: $(1\ 2)(3\ 4)$ è il prodotto di $(1\ 2)$ e $(3\ 4)$, e il prodotto di $(1\ 2)(3\ 4)$ per $(1\ 2)$ dà $(3\ 4)$. Quindi si applica la @prop:cos-finite-subgroup.
3. No. $(1\ 2)(1\ 3) = (1\ 3\ 2)$ non appartiene all'insieme.
4. Sì. Il prodotto di due matrici di questo tipo è diagonale con elementi positivi, e l'inversa di $\mathrm{diag}(a, b)$ è $\mathrm{diag}(1/a, 1/b)$.
5. No. $2 \cdot 2 = 4$ ha modulo 4, e $1$ manca.
:::

::: solution exr:cos-cyclic-order
1. $\langle 8 \rangle = \{0, 8, 4\}$ ha ordine $12/\gcd(12, 8) = 3$.
2. L'ordine di $(1\ 2\ 3)(4\ 5)$ è il minimo comune multiplo di 3 e 2, cioè 6.
3. Le potenze di 3 modulo 7 sono $3, 2, 6, 4, 5, 1$, quindi $\langle 3 \rangle = U(7)$ ha ordine 6, e $U(7)$ è ciclico.
4. $r$ ha ordine 6, quindi $r^2$ ha ordine $6/\gcd(6, 2) = 3$ per la @prop:grp-order-of-power: $\langle r^2 \rangle = \{e, r^2, r^4\}$.
:::

::: solution exr:cos-subgroups-z24
I divisori di 24 sono 1, 2, 3, 4, 6, 8, 12 e 24. Il sottogruppo di ordine $d$ è $\langle 24/d \rangle$:

| Ordine | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Generatore | $0$ | $12$ | $8$ | $6$ | $4$ | $3$ | $2$ | $1$ |

Per divisori $a$ e $b$ di 24, $\langle b \rangle \subseteq \langle a \rangle$ esattamente quando $a \mid b$. Quindi $\langle 8 \rangle$ è contenuto in $\langle 1 \rangle$, $\langle 2 \rangle$, $\langle 4 \rangle$ e $\langle 8 \rangle$. I sottogruppi contenuti in $\langle 4 \rangle$ sono $\langle 4 \rangle$, $\langle 8 \rangle$, $\langle 12 \rangle$ e $\{0\}$.
:::

::: solution exr:cos-union
Se $H \subseteq K$, allora $H \cup K = K$ è un sottogruppo, e allo stesso modo quando $K \subseteq H$. Supponiamo che nessuna delle due condizioni valga, e prendi $h \in H \setminus K$ e $k \in K \setminus H$. Se $hk \in H$, allora $k = h^{-1}(hk) \in H$, il che è falso. Se $hk \in K$, allora $h = (hk)k^{-1} \in K$, il che è falso. Quindi $hk \notin H \cup K$, e $H \cup K$ non è chiuso rispetto ai prodotti.
:::

::: solution exr:cos-cayley-z2-z4
1. Le frecce per $(0, 1)$ formano due quadrati, $(0, 0) \to (0, 1) \to (0, 2) \to (0, 3) \to (0, 0)$ e lo stesso con prima coordinata 1. Le linee per $(1, 0)$ collegano $(0, b)$ con $(1, b)$. Il grafo è un prisma quadrato, disegnato come un cubo.
2. $(0, 0)$ ha ordine 1. $(1, 0)$, $(0, 2)$ e $(1, 2)$ hanno ordine 2. I quattro elementi $(a, b)$ con $b$ dispari hanno ordine 4. Nessun elemento ha ordine 8, quindi $G$ non è ciclico. $G$ è abeliano e $D_4$ non lo è, quindi $G \not\cong D_4$. Anche i conti degli elementi di ordine 2 sono diversi: 3 qui e 5 in $D_4$.
:::

::: solution exr:cos-product-formula-s3
1. $H \cap K = \{e\}$, quindi $|HK| = 2 \cdot 3/1 = 6$ e $HK = S_3$. I prodotti sono $e$, $(1\ 2\ 3)$, $(1\ 3\ 2)$, $(1\ 2)$, $(1\ 2)(1\ 2\ 3) = (2\ 3)$ e $(1\ 2)(1\ 3\ 2) = (1\ 3)$.
2. $HK = \{e, rs, s, s \cdot rs\} = \{e, s, rs, r^3\}$, poiché $srs = r^{-1}$. $KH = \{e, s, rs, rs \cdot s\} = \{e, s, rs, r\}$. Sono diverse. Nessuna delle due è un sottogruppo: $r^3 \cdot r^3 = r^2$ non è in $HK$, e $r \cdot r = r^2$ non è in $KH$. Entrambe hanno $2 \cdot 2/1 = 4$ elementi, come dice la formula del prodotto.
:::

::: solution exr:cos-cosets-d4-right
$Hg = \{g, sg\}$. Con $sr^k = r^{-k} s$ le classi laterali destre sono $H = \{e, s\}$, $Hr = \{r, r^3 s\}$, $Hr^2 = \{r^2, r^2 s\}$ e $Hr^3 = \{r^3, rs\}$. Le classi laterali sinistre sono $\{e, s\}$, $\{r, rs\}$, $\{r^2, r^2 s\}$ e $\{r^3, r^3 s\}$. Quindi $H$ e $Hr^2 = r^2 H$ sono sia classi laterali sinistre che destre, mentre le altre due classi laterali destre non sono sinistre.
:::

::: solution exr:cos-subgroups-s4
Costruisci la tabella con `cayley.Closure` a partire dai generatori, come nel file di test del pacchetto, e chiama `subgroups.All`. I conti dei sottogruppi per ordine sono:

| Ordine | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sottogruppi | 1 | 9 | 4 | 7 | 4 | 3 | 1 | 1 |

1. Sono 30. I 9 di ordine 2 sono generati dalle 6 trasposizioni e dai 3 prodotti di due trasposizioni disgiunte. I 4 di ordine 3 sono generati dai 3-cicli, due per sottogruppo.
2. Ogni divisore di 24 compare. I 4 sottogruppi di ordine 6 fissano uno dei quattro punti. I 3 di ordine 8 sono copie di $D_4$, uno per ogni modo di mettere 1, 2, 3, 4 agli angoli di un quadrato. Quello di ordine 12 è $A_4$.
3. Tre dei sette sono ciclici, generati dai sei 4-cicli, due per sottogruppo. Gli altri quattro non sono ciclici: quello della domanda, e i tre della forma $\{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$.
:::

::: solution exr:cos-finite-order-test
1. Sia $h \in H$ di ordine $n$. Allora $e = h^n \in H$, e $h^{-1} = h^{n-1} \in H$, dove $h^0 = e$. Quindi $H$ contiene $e$ e gli inversi, ed è un sottogruppo per la @prop:cos-subgroup-test.
2. $H = \{1, 2, 3, \dots\}$ è chiuso rispetto all'addizione ma non è un sottogruppo. Ogni suo elemento ha ordine infinito.
:::

::: solution exr:cos-finitely-many-subgroups
Supponi dapprima che $g$ abbia ordine infinito. I sottogruppi $\langle g^k \rangle$ per $k = 1, 2, 3, \dots$ sono distinti. Infatti, se $0 < k < m$ e $g^k \in \langle g^m \rangle$, allora $g^k = g^{mj}$ per un qualche intero $j$, e $k - mj \neq 0$, poiché $m$ non divide $k$. Ciò darebbe a $g$ ordine finito. Quindi il gruppo ha infiniti sottogruppi. Supponi poi che ogni elemento abbia ordine finito. Allora $G$ è l'unione degli insiemi finiti $\langle g \rangle$. Se ce ne sono solo un numero finito, $G$ è finito. In entrambi i casi un gruppo con un numero finito di sottogruppi è finito.
:::

::: solution exr:cos-a4-second-proof
1. $A_4$ contiene $e$, i tre elementi $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$ di ordine 2, e gli otto 3-cicli. Nessun elemento ha ordine 6.
2. Per l'@exr:grp-cayley-1854, $H \cong \mathbb{Z}/6$ oppure $H \cong S_3$. Il primo richiede un elemento di ordine 6, quindi $H \cong S_3$, che ha tre elementi di ordine 2.
3. Gli unici elementi di ordine 2 in $A_4$ sono i tre prodotti di due trasposizioni, quindi tutti e tre appartengono a $H$. Con $e$ formano un sottogruppo $V$ di ordine 4: il prodotto di due qualsiasi di essi è il terzo. Allora $V \le H$, e il teorema di Lagrange dà $4 \mid 6$, il che è falso.
:::

::: solution exr:cos-even-order
Accoppia ogni $g$ con $g^{-1}$. Le coppie $\{g, g^{-1}\}$ con $g \ne g^{-1}$ hanno due elementi ciascuna, quindi il numero di elementi con $g = g^{-1}$ ha la stessa parità di $|G|$, che è pari. Questi elementi sono $e$ e gli elementi di ordine 2. Poiché $e$ è uno di essi, ce n'è almeno un altro, e ha ordine 2.
:::

::: solution exr:cos-wilson
1. Se $x^2 \equiv 1 \pmod p$, allora $p \mid (x - 1)(x + 1)$. Poiché $p$ è primo, divide $x - 1$ oppure $x + 1$ (@thm:euclid-lemma), quindi $x \equiv 1$ oppure $x \equiv -1 \equiv p - 1$.
2. $(p - 1)!$ è il prodotto di tutti gli elementi di $U(p)$. Ogni elemento diverso da $1$ e $p - 1$ si accoppia con il suo inverso, un elemento diverso, e ogni coppia ha prodotto $1$. Quindi $(p - 1)! \equiv 1 \cdot (p - 1) \equiv -1 \pmod p$. Per $p = 2$ entrambi i membri sono $1$.
:::

::: solution exr:cos-q8-cosets
1. I sottogruppi sono $\{1\}$, $\{1, -1\}$, $\langle i \rangle$, $\langle j \rangle$, $\langle k \rangle$ e $Q_8$ (@fig:cos-q8-lattice). Per $\{1\}$ e $Q_8$ l'enunciato è ovvio. L'elemento $-1$ commuta con ogni elemento, quindi $g\{1, -1\} = \{g, -g\} = \{1, -1\}g$. Gli altri tre sottogruppi hanno indice 2. Per un tale $H$ e $g \in H$, $gH = H = Hg$. Per $g \notin H$, le due classi laterali sinistre sono $H$ e $gH$, quindi $gH$ è il complemento di $H$, e allo stesso modo $Hg$ è il complemento di $H$.
2. Per $\langle s \rangle$ in $D_4$, $r\langle s \rangle = \{r, rs\}$ ma $\langle s \rangle r = \{r, r^3 s\}$.
:::

::: solution exr:cos-finite-field-cyclic
1. Sia $g$ di ordine $d$. I $d$ elementi di $\langle g \rangle$ soddisfano $x^d = 1$. Il polinomio $x^d - 1$ ha al più $d$ radici, quindi le sue radici sono esattamente gli elementi di $\langle g \rangle$. Ogni elemento di ordine $d$ è una radice, quindi appartiene a $\langle g \rangle$. Un gruppo ciclico di ordine $d$ ha $\varphi(d)$ elementi di ordine $d$ (@cor:cos-generators). Quindi $\psi(d)$ è $0$ oppure $\varphi(d)$.
2. Per il teorema di Lagrange ogni elemento ha un ordine $d$ che divide $n$. Quindi la somma di $\psi(d)$ sui divisori $d$ di $n$ è $n$. Per la @prop:cos-phi-sum, la somma di $\varphi(d)$ è anch'essa $n$. Poiché $\psi(d) \le \varphi(d)$ per ogni $d$, l'uguaglianza vale per ogni $d$. In particolare $\psi(n) = \varphi(n) \geq 1$, quindi $G$ ha un elemento di ordine $n$.
3. Le potenze di 2 modulo 11 sono $2, 4, 8, 5, 10, 9, 7, 3, 6, 1$, e modulo 13 sono $2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7, 1$. Quindi $2$ genera entrambi i gruppi.
:::

::: solution exr:cos-lagrange-original
Scrivi $\sigma f$ per la funzione $f(x_{\sigma(1)}, \dots, x_{\sigma(n)})$. Sostituendo $x_{\sigma(i)}$ al posto di $x_i$ e poi $x_{\tau(j)}$ al posto di $x_j$ si ottiene $x_{\tau(\sigma(i))}$ al posto di $x_i$, quindi $\tau(\sigma f) = (\tau\sigma) f$.

1. $e f = f$. Se $\sigma f = f$ e $\tau f = f$, allora $(\tau\sigma) f = \tau(\sigma f) = \tau f = f$, e $\sigma^{-1} f = \sigma^{-1}(\sigma f) = e f = f$.
2. $\sigma f = \tau f$ vale esattamente quando $(\tau^{-1}\sigma) f = f$, cioè quando $\tau^{-1}\sigma \in H$, oppure $\sigma H = \tau H$. Quindi le funzioni distinte corrispondono alle classi laterali sinistre di $H$, e sono $[S_n : H] = n!/|H|$.
3. Le funzioni sono $x_1 x_2 + x_3 x_4$, $x_1 x_3 + x_2 x_4$ e $x_1 x_4 + x_2 x_3$, una per ogni modo di dividere $\{1, 2, 3, 4\}$ in due coppie. $H$ contiene le permutazioni che mantengono la partizione $\{1, 2\}$, $\{3, 4\}$: $e$, $(1\ 2)$, $(3\ 4)$, $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$, $(1\ 3\ 2\ 4)$ e $(1\ 4\ 2\ 3)$. Quindi $24/8 = 3$.
:::
