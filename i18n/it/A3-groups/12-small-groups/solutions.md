---
title: Soluzioni
source: content/A3-groups/12-small-groups/solutions.md
source_hash: "ba5e6501"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cls-tools
1. In $\mathbb{Z}/6$, $0$ ha ordine 1, $3$ ha ordine 2, $2$ e $4$ hanno ordine 3, e $1$ e $5$ hanno ordine 6. Il profilo è $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$. In $S_3$ le tre trasposizioni hanno ordine 2 e i due 3-cicli hanno ordine 3, quindi il profilo è $1{:}1 \ 2{:}3 \ 3{:}2$.
2. Ogni elemento diverso da $0$ ha ordine 2, quindi il profilo è $1{:}1 \ 2{:}7$.
3. Per $8 = 2^3$ ci sono $p(3) = 3$ gruppi: $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ e $(\mathbb{Z}/2)^3$. Per $12 = 2^2 \cdot 3$ ci sono $p(2) \cdot p(1) = 2$ gruppi: $\mathbb{Z}/4 \times \mathbb{Z}/3 \cong \mathbb{Z}/12$ e $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/2 \times \mathbb{Z}/6$.
:::

::: answer chk:cls-prime-squares
1. In $\mathbb{Z}/25$ i quattro multipli $5, 10, 15, 20$ hanno ordine 5, e gli altri 20 elementi diversi da $0$ hanno ordine 25. Il profilo è $1{:}1 \ 5{:}4 \ 25{:}20$. In $\mathbb{Z}/5 \times \mathbb{Z}/5$ ogni elemento diverso da $0$ ha ordine 5, quindi il profilo è $1{:}1 \ 5{:}24$.
2. $U(10) = \{1, 3, 7, 9\}$ e $3^2 = 9$, $3^4 = 81 = 1$, quindi $3$ ha ordine 4 e $U(10) \cong \mathbb{Z}/4$. In $U(12) = \{1, 5, 7, 11\}$ i quadrati $25$, $49$ e $121$ sono tutti uguali a $1$, quindi $U(12) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$.
3. Ci sono $p^2 - 1$ elementi di ordine $p$, e ogni sottogruppo di ordine $p$ ne contiene $p - 1$. Due sottogruppi distinti di ordine $p$ si intersecano solo in $0$. Quindi ci sono $(p^2 - 1)/(p - 1) = p + 1$ sottogruppi.
:::

::: answer chk:cls-pq
1. $21 = 3 \cdot 7$ con $3 \mid 6$, $39 = 3 \cdot 13$ con $3 \mid 12$ e $55 = 5 \cdot 11$ con $5 \mid 10$ hanno un gruppo che non è abeliano. Per $15$, $33$ e $35$ si ha $3 \nmid 4$, $3 \nmid 10$ e $5 \nmid 6$, quindi ogni gruppo di questi ordini è ciclico.
2. $s r s^{-1} = r^{-1} = r^4$, quindi $k = -1$, oppure $k = 4$.
3. $U(11)$ è ciclico di ordine 10. L'elemento di ordine 2 è $10 = -1$. Gli elementi di ordine 5 sono $3, 4, 5, 9$: per esempio $3^5 = 243 = 22 \cdot 11 + 1$.
:::

::: answer chk:cls-order-eight
1. L'identità ha ordine 1, il mezzo giro e le quattro riflessioni hanno ordine 2, e le rotazioni di $90^\circ$ e $270^\circ$ hanno ordine 4. Il profilo è $1{:}1 \ 2{:}5 \ 4{:}2$.
2. $(i j)^2 = k^2 = -1$. $i j i^{-1} = k (-i) = -k i = -j$. $k j = -i$.
3. $U(24) = \{1, 5, 7, 11, 13, 17, 19, 23\}$. Ogni quadrato è $1$ modulo 24: $25 = 24 + 1$, $49 = 2 \cdot 24 + 1$, $121 = 5 \cdot 24 + 1$, $169 = 7 \cdot 24 + 1$, $289 = 12 \cdot 24 + 1$, $361 = 15 \cdot 24 + 1$ e $529 = 22 \cdot 24 + 1$. Quindi il profilo è $1{:}1 \ 2{:}7$, e $U(24) \cong (\mathbb{Z}/2)^3$.
:::

::: answer chk:cls-order-twelve
1. La rotazione $r$ di $60^\circ$ ha ordine 6. Le rotazioni hanno ordini $1, 6, 3, 2, 3, 6$ e le sei riflessioni hanno ordine 2. Quindi nessun elemento ha ordine 4.
2. $(b y)^2 = b (y b y^{-1}) y^2 = b b^{-1} y^2 = y^2$. Poiché $y^2$ ha ordine 2, $b y$ ha ordine 4.
3. In $\mathbb{Z}/12$ e $\mathbb{Z}/2 \times \mathbb{Z}/6$ ogni sottogruppo è normale. In $A_4$ il 2-sottogruppo di Sylow è normale, come mostra la @sec:cls-order-twelve. In $D_6$ ci sono tre 2-sottogruppi di Sylow $\{e, r^3, s r^i, s r^{i+3}\}$ per $i = 0, 1, 2$. In $\mathrm{Dic}_3$, $b y b^{-1} = b^2 y$ non appartiene a $\langle y \rangle$. Quindi la risposta è $\mathbb{Z}/12$, $\mathbb{Z}/2 \times \mathbb{Z}/6$ e $A_4$.
:::

::: answer chk:cls-table
1. $D_5$, con profilo $1{:}1 \ 2{:}5 \ 5{:}4$.
2. Tra i gruppi di ordine 12, solo $\mathbb{Z}/12$ e $\mathrm{Dic}_3$ hanno un elemento di ordine 2, e solo $\mathbb{Z}/12$ ha un elemento di ordine 12. Quindi il gruppo è $\mathrm{Dic}_3$.
3. $D_3$, $D_5$, $D_7$ e $A_4$.
:::

::: answer chk:cls-beyond
1. Per $32 = 2^5$ ci sono $p(5) = 7$ gruppi abeliani. Per $24 = 2^3 \cdot 3$ ce ne sono $p(3) \cdot p(1) = 3$.
2. $y x y^{-1} = x^{-1}$ e $x^{-1} \neq x$ poiché $x$ ha ordine 4. Quindi $y x \neq x y$.
3. Per il teorema binomiale, $(1 + p)^k = 1 + k p + \binom{k}{2} p^2 + \dots \equiv 1 + k p \pmod{p^2}$. Questo è $1$ modulo $p^2$ esattamente quando $p \mid k$, quindi l'ordine di $1 + p$ è $p$.
:::

## Esercizi

::: solution exr:cls-name-units
1. In $U(7)$, $6$ ha ordine 2, $2$ e $4$ hanno ordine 3, e $3$ e $5$ hanno ordine 6. In $U(9) = \{1, 2, 4, 5, 7, 8\}$, $8$ ha ordine 2, $4$ e $7$ hanno ordine 3, e $2$ e $5$ hanno ordine 6. Entrambi hanno il profilo $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$, quindi entrambi sono $\mathbb{Z}/6$.
2. In $U(15)$, gli elementi $4, 11, 14$ hanno ordine 2, e $2, 7, 8, 13$ hanno ordine 4. In $U(16)$, gli elementi $7, 9, 15$ hanno ordine 2, e $3, 5, 11, 13$ hanno ordine 4. Entrambi hanno il profilo $1{:}1 \ 2{:}3 \ 4{:}4$, quindi entrambi sono $\mathbb{Z}/4 \times \mathbb{Z}/2$.
:::

::: solution exr:cls-name-shapes
1. Le rotazioni sono l'identità e i mezzi giri attorno ai tre assi per i centri di facce opposte. I mezzi giri hanno ordine 2, quindi il gruppo è $\mathbb{Z}/2 \times \mathbb{Z}/2$.
2. Sia $r = (1\ 2\ 3\ 4)$ e $s = (1\ 3)$. Allora $s r s^{-1} = (3\ 2\ 1\ 4) = r^{-1}$ e $s \notin \langle r \rangle$. Quindi il gruppo è $\{r^i s^j\}$, di ordine 8, e non abeliano. Ha gli elementi $s$ e $r^2$ di ordine 2, quindi non è $Q_8$, ed è $D_4$ per il @thm:cls-order-eight.
3. La prima colonna di una matrice invertibile è una dei 3 vettori diversi da $0$, e la seconda colonna è una dei 2 vettori esterni al sottospazio generato dalla prima. Quindi il gruppo ha 6 elementi. Le matrici $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ non commutano, quindi il gruppo è $D_3 \cong S_3$ per la @prop:cls-2p.
:::

::: solution exr:cls-profiles-ten
$D_5$ ha il profilo $1{:}1 \ 2{:}5 \ 5{:}4$, mentre $\mathbb{Z}/10$ ha $1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$. In $\mathbb{Z}/2 \times \mathbb{Z}/5$, l'ordine di $(a, b)$ è il minimo comune multiplo degli ordini di $a$ e $b$. Quindi $(1, 0)$ ha ordine 2, i quattro elementi $(0, b)$ con $b \neq 0$ hanno ordine 5 e i quattro $(1, b)$ con $b \neq 0$ hanno ordine 10. Il profilo è quello di $\mathbb{Z}/10$ e $(1, 1)$ genera, dunque $\mathbb{Z}/2 \times \mathbb{Z}/5 \cong \mathbb{Z}/10$.
:::

::: solution exr:cls-count-orders
Gli ordini 22 e 26 hanno due gruppi ciascuno, $\mathbb{Z}/2p$ e $D_p$, per la @prop:cls-2p. L'ordine 25 ne ha due, $\mathbb{Z}/25$ e $\mathbb{Z}/5 \times \mathbb{Z}/5$, per la @prop:cls-p-squared. Gli ordini 33 e 35 ne hanno uno ciascuno, per il punto 1 del @thm:cls-pq, poiché $3 \nmid 10$ e $5 \nmid 6$. L'ordine 39 ne ha due, per il punto 2, poiché $3 \mid 12$.
:::

::: solution exr:cls-order-nine
Ogni elemento diverso da $e$ ha ordine 3, quindi $H = \langle a \rangle$ ha ordine 3 e indice 3. Il numero 3 è il più piccolo primo che divide 9, quindi $H$ è normale per il @cor:act-smallest-prime-index. Per $b \in G$, l'applicazione $c_b(h) = b h b^{-1}$ è allora un automorfismo di $H$. Poiché $b^3 = e$, si ha $c_b^3 = c_{b^3} = \mathrm{id}$, quindi l'ordine di $c_b$ divide 3. Un automorfismo di $H \cong \mathbb{Z}/3$ manda un generatore in un generatore, quindi $\operatorname{Aut}(H)$ ha i due elementi $x \mapsto x$ e $x \mapsto -x$ (@prop:hom-aut-cyclic). L'ordine di $c_b$ divide sia 2 sia 3, quindi $c_b$ è l'identità e $b a = a b$. Essendo $a$ e $b$ arbitrari, $G$ è abeliano.
:::

::: solution exr:cls-order-21
In $G$ il prodotto è $(a, i)(c, j) = (a + 2^i c, \ i + j)$.

1. $2^3 = 8 = 1$ in $U(7)$ e $2 \neq 1$, quindi $2$ ha ordine 3, e $j \mapsto (x \mapsto 2^j x)$ è un omomorfismo da $\mathbb{Z}/3$ a $\operatorname{Aut}(\mathbb{Z}/7)$. $G$ non è abeliano, poiché $(0, 1)(1, 0) = (2, 1)$ e $(1, 0)(0, 1) = (1, 1)$.
2. Sia $k = 2^j$. Allora $(a, j)^3 = ((1 + k + k^2) a, \ 3j) = ((1 + k + k^2) a, 0)$. Se $j \neq 0$, allora $k \neq 1$ e $(k - 1)(1 + k + k^2) = k^3 - 1 = 0$ in $\mathbb{Z}/7$, quindi $1 + k + k^2 = 0$, e $(a, j)$ ha ordine 3. I sei elementi $(a, 0)$ con $a \neq 0$ hanno ordine 7. Il profilo è $1{:}1 \ 3{:}14 \ 7{:}6$.
3. In $G'$ il prodotto è $(a, i)(c, j) = (a + 4^i c, \ i + j)$. Sia $f(a, j) = (a, 2j)$. Allora $f(a, i) f(c, j) = (a + 2^{2i} c, \ 2i + 2j) = f(a + 4^i c, \ i + j)$, quindi $f$ è un omomorfismo. È una biiezione, poiché $2$ è invertibile modulo 3. Quindi $G' \cong G$.
:::

::: solution exr:cls-tell-twelve
$D_6$ ha 7 elementi di ordine 2 (il mezzo giro e sei riflessioni), 2 di ordine 3 e il centro $\{e, r^3\}$. $A_4$ ha 3 elementi di ordine 2, 8 di ordine 3 e il centro $\{e\}$. $\mathrm{Dic}_3$ ha 1 elemento di ordine 2, 2 di ordine 3 e il centro $\{e, y^2\}$. Il numero di elementi di ordine 2 distingue tutti e tre. Il numero di elementi di ordine 3 e il centro separano invece $A_4$ dagli altri due soltanto.
:::

::: solution exr:cls-two-p
Un elemento di ordine 2 genera un sottogruppo di ordine 2, che è un 2-sottogruppo di Sylow, e ogni sottogruppo di questo tipo contiene esattamente un elemento di ordine 2. Quindi il numero di elementi di ordine 2 è $n_2$. Per il @thm:syl-third, $n_2$ divide $p$, dunque $n_2 = 1$ oppure $n_2 = p$.

Sia $t$ l'unico elemento di ordine 2. Per ogni $g$, l'elemento $g t g^{-1}$ ha ordine 2, quindi è $t$, e $t$ appartiene al centro. Per il @thm:act-cauchy esiste un elemento $r$ di ordine $p$. Allora $(r t)^j = r^j t^j$, che è $e$ solo quando $p \mid j$ e $2 \mid j$. Quindi $r t$ ha ordine $2p$, e $G$ è ciclico.
:::

::: solution exr:cls-matrices
1. $A$ è la rotazione di $90^\circ$ e $B$ è la riflessione rispetto al primo asse. $B A B^{-1} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = A^{-1}$, quindi il gruppo è $\{A^i B^j\}$ con 8 elementi, le simmetrie di un quadrato. È $D_4$, con profilo $1{:}1 \ 2{:}5 \ 4{:}2$: $A^2$, $B$, $AB$, $A^2 B$ e $A^3 B$ hanno ordine 2, mentre $A$ e $A^3$ hanno ordine 4.
2. $I^2 = J^2 = -1$, $I J = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$ con $(I J)^2 = -1$, e $J I J^{-1} = I^{-1}$. Quindi il gruppo è $\{\pm 1, \pm I, \pm J, \pm I J\}$, con un elemento $-1$ di ordine 2 e sei di ordine 4. Il profilo è $1{:}1 \ 2{:}1 \ 4{:}6$ e il gruppo è $Q_8$.
:::

::: solution exr:cls-compute
Un ciclo su `All()` stampa le 28 righe. Per ogni profilo, centro e numero di sottogruppi coincide con la tabella, per esempio `Dic_3` dà `1:1 2:1 3:2 4:6 6:2`, centro 2 e 8 sottogruppi. Il test `TestPairwise` del pacchetto esegue `Isomorphism` sulle coppie dello stesso ordine e non trova alcun isomorfismo. Per il punto 3, elenca i 12 elementi di $U(21)$ come $0, \dots, 11$ e compila la tabella moltiplicando modulo 21. `Isomorphism` trova un'applicazione verso $\mathbb{Z}/2 \times \mathbb{Z}/6$ e nessuna verso $\mathbb{Z}/12$. Ciò coincide con $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$ e con il profilo $1{:}1 \ 2{:}3 \ 3{:}2 \ 6{:}6$.
:::

::: solution exr:cls-pq-choice
$U(q)$ è ciclico di ordine $q - 1$ per la @prop:fab-field-cyclic, quindi ha esattamente un sottogruppo di ordine $p$ (@thm:cos-cyclic-subgroups). Quel sottogruppo è $\langle b \rangle$ e contiene $c$, dunque $c = b^j$ con $1 \leq j < p$. Siano $G_b$ e $G_c$ i due gruppi. Definiamo $f : G_c \to G_b$ ponendo $f(a, s) = (a, j s)$. In $G_c$ si ha $(a, s)(a', t) = (a + c^s a', \ s + t)$. Allora
$$ f(a, s) f(a', t) = (a + b^{j s} a', \ j s + j t) = (a + c^s a', \ j (s + t)) = f((a, s)(a', t)) . $$
Quindi $f$ è un omomorfismo e, poiché $j$ è invertibile modulo $p$, è anche una biiezione.
:::

::: solution exr:cls-abelian-p-cubed
In $\mathbb{Z}/p^3$ le soluzioni di $p x = 0$ sono i $p$ multipli di $p^2$. In $\mathbb{Z}/p^2 \times \mathbb{Z}/p$ sono le coppie $(u, v)$ con $u$ multiplo di $p$, il che dà $p \cdot p = p^2$ elementi. In $(\mathbb{Z}/p)^3$ ogni elemento è una soluzione, quindi ce ne sono $p^3$. Un isomorfismo manda le soluzioni di $p x = 0$ in soluzioni, quindi i tre gruppi non sono isomorfi a due a due. Per il @thm:fab-structure, un gruppo abeliano di ordine $p^3$ è un prodotto di gruppi ciclici di ordine potenza di un primo. I loro ordini sono potenze di $p$ con prodotto $p^3$, quindi gli esponenti formano una delle partizioni $3$, $2 + 1$ e $1 + 1 + 1$, che danno i tre gruppi.
:::

::: solution exr:cls-dic3-order
La relazione $x a x^{-1} = a^{-1}$ dà $x a^m = a^{-m} x$, quindi si può spostare ogni $x$ a destra di ogni $a$. Inoltre $x^4 = a^6 = e$, quindi $x^{-1} = x^3$, e $x^2 = a^3$ riduce ogni potenza di $x$ alla forma $a^{3m} x^n$ con $n \leq 1$. Allora $a^6 = e$ riduce la potenza di $a$. Quindi ogni elemento è $a^m x^n$ con $0 \leq m < 6$ e $n \leq 1$, e $|G| \leq 12$. Per la @sec:cls-order-twelve, il teorema di von Dyck dà un omomorfismo da $G$ a $\mathrm{Dic}_3$ con $a \mapsto b y^2$ e $x \mapsto y$. La sua immagine contiene $y$ e $b = (b y^2) y^{-2}$, quindi è suriettivo, e $|G| \geq 12$. Quindi $|G| = 12$ e l'omomorfismo è un isomorfismo.
:::

::: solution exr:cls-twelve-no-six
1. Ciascuno dei quattro 3-sottogruppi di Sylow ha due elementi di ordine 3, e due di essi si intersecano solo in $e$. Quindi ci sono 8 elementi di ordine 3 in essi, e ogni elemento di ordine 3 genera un 3-sottogruppo di Sylow.
2. Un 2-sottogruppo di Sylow ha 4 elementi, e nessuno di essi ha ordine 3. Quindi è formato dai quattro elementi il cui ordine non è 3. Ciascun 2-sottogruppo di Sylow è questo insieme, quindi $n_2 = 1$, ed è normale.
3. Supponiamo che $g$ abbia ordine 6 e sia $P = \langle g^2 \rangle$, di ordine 3. L'elemento $g$ commuta con $g^2$, quindi $\langle g \rangle \subseteq N_G(P)$, e $|N_G(P)| \geq 6$. Ma $|N_G(P)| = 12 / n_3 = 3$ per il @thm:syl-third. Questa è una contraddizione.
:::

::: solution exr:cls-abelianization
Per i gruppi abeliani $\mathbb{Z}/12$ e $\mathbb{Z}/2 \times \mathbb{Z}/6$, si ha $G' = \{e\}$ e $G/G' = G$.

Per $A_4$, il quoziente per $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ ha ordine 3, quindi è abeliano, e $A_4' \subseteq V$ per la @prop:hom-abelianization. $A_4'$ è normale e non è $\{e\}$. Il coniugio per $(1\ 2\ 3)$ permuta ciclicamente i tre elementi di ordine 2 di $V$, quindi nessun sottogruppo di ordine 2 è normale. Quindi $A_4' = V$ e $A_4 / A_4' \cong \mathbb{Z}/3$.

Per $D_6$ si ha $s r s^{-1} r^{-1} = r^{-2}$, quindi $\langle r^2 \rangle \subseteq D_6'$. In $D_6 / \langle r^2 \rangle$ le immagini di $r$ e $s$ hanno ordine 2 e commutano, poiché $s r s^{-1} = r^{-1} = r \cdot r^{-2}$. Quindi il quoziente è abeliano, $D_6' = \langle r^2 \rangle$ di ordine 3, e $D_6 / D_6' \cong \mathbb{Z}/2 \times \mathbb{Z}/2$.

Per $\mathrm{Dic}_3$, $y b y^{-1} b^{-1} = b^{-2} = b$, quindi $\langle b \rangle \subseteq \mathrm{Dic}_3'$. Il quoziente per $\langle b \rangle$ è l'immagine di $\langle y \rangle$, che è $\mathbb{Z}/4$ e abeliano. Quindi $\mathrm{Dic}_3' = \langle b \rangle$ e $\mathrm{Dic}_3 / \mathrm{Dic}_3' \cong \mathbb{Z}/4$.

I quozienti $\mathbb{Z}/3$, $\mathbb{Z}/2 \times \mathbb{Z}/2$ e $\mathbb{Z}/4$ non sono isomorfi a due a due, quindi distinguono $A_4$, $D_6$ e $\mathrm{Dic}_3$.
:::

::: solution exr:cls-sixteen-compute
I profili sono:

| gruppo | profilo | centro | sottogruppi |
| --- | --- | --- | --- |
| $\mathbb{Z}/16$ | $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4 \ 16{:}8$ | 16 | 5 |
| $\mathbb{Z}/8 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}4 \ 8{:}8$ | 16 | 11 |
| $\mathbb{Z}/4 \times \mathbb{Z}/4$ | $1{:}1 \ 2{:}3 \ 4{:}12$ | 16 | 15 |
| $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$ | $1{:}1 \ 2{:}7 \ 4{:}8$ | 16 | 27 |
| $(\mathbb{Z}/2)^4$ | $1{:}1 \ 2{:}15$ | 16 | 67 |
| $D_4 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}11 \ 4{:}4$ | 4 | 35 |
| $Q_8 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}12$ | 4 | 19 |
| `Twist(8, 2, 3)` | $1{:}1 \ 2{:}5 \ 4{:}6 \ 8{:}4$ | 2 | 15 |
| `Twist(8, 2, 5)` | $1{:}1 \ 2{:}3 \ 4{:}4 \ 8{:}8$ | 4 | 11 |
| `Twist(8, 2, 7)` $= D_8$ | $1{:}1 \ 2{:}9 \ 4{:}2 \ 8{:}4$ | 2 | 19 |
| `Twist(4, 4, 3)` | $1{:}1 \ 2{:}3 \ 4{:}12$ | 4 | 15 |

1. Esistono otto profili distinti. $\mathbb{Z}/8 \times \mathbb{Z}/2$ e `Twist(8, 2, 5)` ne condividono uno. $\mathbb{Z}/4 \times \mathbb{Z}/4$, $Q_8 \times \mathbb{Z}/2$ e `Twist(4, 4, 3)` ne condividono un altro.
2. Nella prima coppia i centri hanno rispettivamente 16 e 4 elementi. Nel gruppo di tre, $\mathbb{Z}/4 \times \mathbb{Z}/4$ ha un centro di 16 elementi, mentre gli altri due ne hanno 4, e $Q_8 \times \mathbb{Z}/2$ ha 19 sottogruppi contro 15 di `Twist(4, 4, 3)`. Quindi gli undici gruppi sono a due a due non isomorfi. Altri tre gruppi completano i quattordici di ordine 16.
:::

::: solution exr:cls-p-cubed
1. $Z(G) \neq \{e\}$ per la @prop:act-p-group-center, e $Z(G) \neq G$. Se $|Z(G)| = p^2$, allora $G/Z(G)$ ha ordine $p$, quindi è ciclico, e $G$ è abeliano per l'@exr:hom-center-cyclic-quotient. Quindi $|Z(G)| = p$. Allora $G/Z(G)$ ha ordine $p^2$ e non è ciclico, quindi è $\mathbb{Z}/p \times \mathbb{Z}/p$ per la @prop:cls-p-squared.
2. $G/Z(G)$ è abeliano, quindi $[x, y]$ va nell'elemento neutro e sta in $Z(G)$. Sia $c = [y, x]$, così che $y x y^{-1} = c x$ e $y^n x = c^n x y^n$. Per induzione, $(x y)^{n+1} = x^n y^n c^{n(n-1)/2} x y = x^{n+1} y^{n+1} c^{n(n+1)/2}$. Per $n = p$ si ha $c^p = e$ e $p$ divide $p(p - 1)/2$, poiché $p - 1$ è pari. Quindi $(x y)^p = x^p y^p$. Poiché $G/Z(G)$ ha esponente $p$, si ha $x^p \in Z(G)$, quindi l'applicazione $x \mapsto x^p$ è un omomorfismo in $Z(G)$.
3. Sia $z = [x, y]$. Se $z = e$, allora $x$ e $y$ commutano, e $G$, generato da $x$, $y$ e $Z(G)$, è abeliano. Quindi $z \neq e$ e $Z(G) = \langle z \rangle$. Allora $\langle x, y \rangle$ contiene $Z(G)$ e si proietta su $G/Z(G)$, quindi coincide con $G$. Le relazioni $x^p = y^p = z^p = e$, $z = x y x^{-1} y^{-1}$ e $z$ centrale permettono di scrivere ogni parola come $x^a y^b z^c$, quindi il gruppo presentato ha al più $p^3$ elementi. In $U_3(\mathbb{F}_p)$, le matrici $X$ con $a = 1$ e $Y$ con $b = 1$ hanno commutatore $Z$ con $c = 1$ e soddisfano le stesse relazioni (@exr:act-heisenberg). Per il teorema di von Dyck, il gruppo presentato si proietta su $G$ e su $U_3(\mathbb{F}_p)$, entrambi di ordine $p^3$. Quindi entrambe le applicazioni sono isomorfismi, e $G \cong U_3(\mathbb{F}_p)$.
4. Esiste $a$ tale che $a^p \neq e$, e $a$ ha ordine $p^2$, poiché $G$ non è ciclico. $N = \langle a \rangle$ ha indice $p$, quindi è normale. L'immagine di $x \mapsto x^p$ contiene $a^p \neq e$, quindi coincide con $Z(G) = \langle a^p \rangle$, e il nucleo $K$ ha ordine $p^2$. $K \cap N = \langle a^p \rangle$ ha ordine $p$, quindi esiste $b \in K$ con $b \notin N$, e $b$ ha ordine $p$. Allora $N \cap \langle b \rangle = \{e\}$ e $G = N \rtimes \langle b \rangle$ (@thm:sdp-internal-semidirect). Poiché $[b, a] \in Z(G) = \langle a^p \rangle$, si ha $b a b^{-1} = a^{1 + jp}$, con $j \not\equiv 0 \pmod p$ poiché $G$ non è abeliano. Scegliamo $m$ con $m j \equiv 1 \pmod p$. Allora $b^m a b^{-m} = a^{(1 + jp)^m} = a^{1 + p}$, come nel @chk:cls-beyond, e $b^m$ sta anch'esso in $K$ e non in $N$. Quindi $G \cong \mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$ con $\varphi_1(x) = (1 + p) x$.
5. Nel gruppo del punto 3 ogni elemento tranne $e$ ha ordine $p$. Il gruppo del punto 4 ha l'elemento $a$ di ordine $p^2$.
:::

::: solution exr:cls-abelian-counts
1. $1024 = 2^{10}$ dà $p(10) = 42$. $1728 = 2^6 \cdot 3^3$ dà $p(6) \cdot p(3) = 11 \cdot 3 = 33$. $2000 = 2^4 \cdot 5^3$ dà $p(4) \cdot p(3) = 5 \cdot 3 = 15$.
2. Fattorizza $n = p_1^{e_1} \cdots p_r^{e_r}$ e moltiplica $p(e_1) \cdots p(e_r)$. L'ordine con il maggior numero di gruppi abeliani è 1024, con 42. Seguono 1728 con 33, e 512, 1152 e 1536 con 30 ciascuno. Il conteggio è 1 esattamente quando ogni $e_i = 1$, cioè quando $n$ non è divisibile per il quadrato di un primo, e ciò accade per 1215 ordini $n \leq 2000$, contando $n = 1$.
3. La frazione è circa $42 / (4{,}9 \cdot 10^{10}) \approx 8{,}6 \cdot 10^{-10}$, meno di una su un miliardo.
:::
