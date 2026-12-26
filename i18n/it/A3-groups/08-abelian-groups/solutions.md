---
title: Soluzioni
source: content/A3-groups/08-abelian-groups/solutions.md
source_hash: "bc1eaa63"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fab-additive
1. L'applicazione $\mathbb{Z}^2 \to \mathbb{Z}/4 \times \mathbb{Z}/6$, $(a, b) \mapsto (a \bmod 4, b \bmod 6)$, è suriettiva, e il suo nucleo è $4\mathbb{Z} \times 6\mathbb{Z}$, generato dalle relazioni $(4, 0)$ e $(0, 6)$.
2. $T(\mathbb{Z}^2 \times \mathbb{Z}/6) = \{0\} \times \{0\} \times \mathbb{Z}/6$, e $T(\mathbb{R}^\times) = \{1, -1\}$, poiché $x^n = 1$ con $n \geq 1$ impone $|x| = 1$.
3. $n(1, 1) = (n, n \bmod 2)$, la cui prima coordinata è $n \neq 0$ per $n \neq 0$. Quindi $(1, 1)$ ha ordine infinito. L'elemento $2(1, 1) = (2, 0)$ ha ordine infinito per lo stesso motivo.
:::

::: answer chk:fab-free
1. Il determinante è $3 \cdot 7 - 5 \cdot 4 = 1$, quindi le righe formano una base per la @prop:fab-unimodular. La matrice inversa è $\begin{pmatrix} 7 & -5 \\ -4 & 3 \end{pmatrix}$, e la sua prima riga dà $(1, 0) = 7(3, 5) - 5(4, 7)$.
2. Un gruppo con una base di $n \geq 1$ elementi è isomorfo a $\mathbb{Z}^n$, che è infinito, e il gruppo con la base vuota è banale. Il gruppo $\mathbb{Z}/3$ è finito e non banale.
3. Le ultime coordinate degli elementi di $H$ formano tutto $\mathbb{Z}$, poiché $(1, 1) \in H$. Quindi $d = 1$ e $h = (1, 1)$. Gli elementi di $H$ con ultima coordinata $0$ sono gli $(x, 0)$ con $x$ pari, con base $(2, 0)$. Quindi $(2, 0), (1, 1)$ è una base di $H$.
:::

::: answer chk:fab-smith
1. La riga 2 meno 3 volte la riga 1 dà $\begin{pmatrix} 2 & 4 \\ 0 & -4 \end{pmatrix}$. La colonna 2 meno 2 volte la colonna 1 dà $\operatorname{diag}(2, -4)$, e $-1$ volte la riga 2 dà $\operatorname{diag}(2, 4)$. I minori danno $\Delta_1 = 2$ e $\Delta_2 = 8$, quindi $d_2 = 4$.
2. Gli elementi hanno $\gcd$ $1$, quindi la forma di Smith è $\begin{pmatrix} 1 & 0 & 0 \end{pmatrix}$. Con le operazioni: $(6, 10, 15) \to (6, 4, 15) \to (2, 4, 15) \to (2, 0, 15) \to (2, 0, 1) \to (1, 0, 2) \to (1, 0, 0)$.
3. Se $\det A = \pm 1$, allora $d_1 \cdots d_n = \Delta_n(A) = 1$ per la @prop:fab-smith-minors, quindi ogni $d_i = 1$.
:::

::: answer chk:fab-structure
1. $\Delta_1 = 3$ e $\Delta_2 = |9 - 36| = 27$, quindi la forma di Smith è $\operatorname{diag}(3, 9)$, e il gruppo è $\mathbb{Z}/3 \times \mathbb{Z}/9$.
2. La terza relazione dà $z = -x - y$, quindi $x$ e $y$ generano, con le relazioni $2x = 0$ e $3y = 0$. Il gruppo è $\mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/6$. La matrice delle relazioni con righe $(2, 0, 0)$, $(0, 3, 0)$ e $(1, 1, 1)$ ha forma di Smith $\operatorname{diag}(1, 1, 6)$.
3. $|\det A| = 144$ elementi, per la @prop:fab-index-det. Il gruppo è $\mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/12$.
:::

::: answer chk:fab-elementary-divisors
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$ e $\mathbb{Z}/18 \cong \mathbb{Z}/2 \times \mathbb{Z}/9$, quindi i divisori elementari sono $2, 4, 3, 9$. Le colonne sono $2 \cdot 3$ e $4 \cdot 9$, quindi i fattori invarianti sono $6, 36$.
2. Ce ne sono $p(5) = 7$: $\mathbb{Z}/32$, $\mathbb{Z}/16 \times \mathbb{Z}/2$, $\mathbb{Z}/8 \times \mathbb{Z}/4$, $\mathbb{Z}/8 \times (\mathbb{Z}/2)^2$, $(\mathbb{Z}/4)^2 \times \mathbb{Z}/2$, $\mathbb{Z}/4 \times (\mathbb{Z}/2)^3$ e $(\mathbb{Z}/2)^5$.
3. Tutti e tre hanno i divisori elementari $2, 4, 3, 5$, quindi tutti e tre sono isomorfi, con fattori invarianti $2, 60$.
:::

::: answer chk:fab-applications
1. L'esponente è $\operatorname{lcm}(4, 6, 10) = 60$, e $(1, 1, 1)$ ha ordine 60.
2. L'ordine di $2$ divide $10$. Poiché $2^2 = 4$ e $2^5 = 32 \equiv 10$ non sono $1$ modulo 11, l'ordine è $10$.
3. $U(45) \cong U(9) \times U(5) \cong \mathbb{Z}/6 \times \mathbb{Z}/4 \cong \mathbb{Z}/2 \times \mathbb{Z}/12$, che non è ciclico. $U(50) \cong U(2) \times U(25) \cong \mathbb{Z}/20$ è ciclico, poiché $50 = 2 \cdot 5^2$.
:::

## Esercizi

::: solution exr:fab-order-36
Poiché $36 = 2^2 \cdot 3^2$, ci sono $p(2) \, p(2) = 4$ gruppi:

| divisori elementari | fattori invarianti |
| --- | --- |
| $4, 9$ | $36$ |
| $2, 2, 9$ | $2, 18$ |
| $4, 3, 3$ | $3, 12$ |
| $2, 2, 3, 3$ | $6, 6$ |
:::

::: solution exr:fab-which-iso
I divisori elementari sono $2, 4, 3, 3$ per $\mathbb{Z}/6 \times \mathbb{Z}/12$; $2, 4, 9$ per $\mathbb{Z}/2 \times \mathbb{Z}/36$; $4, 2, 9$ per $\mathbb{Z}/4 \times \mathbb{Z}/18$; e $3, 8, 3$ per $\mathbb{Z}/3 \times \mathbb{Z}/24$. Solo $\mathbb{Z}/2 \times \mathbb{Z}/36$ e $\mathbb{Z}/4 \times \mathbb{Z}/18$ sono isomorfi. Entrambi hanno i fattori invarianti $2, 36$.
:::

::: solution exr:fab-convert
1. $2$ resta, $6 = 2 \cdot 3$ e $60 = 4 \cdot 3 \cdot 5$. I divisori elementari sono $2, 2, 4, 3, 3, 5$.
2. Le righe sono $2, 4$ per il primo 2, $3, 9$ per 3, e $5$ per 5, spostati a destra. Le colonne danno $2 \cdot 3 = 6$ e $4 \cdot 9 \cdot 5 = 180$. I fattori invarianti sono $6, 180$, e $6 \cdot 180 = 1080 = 2 \cdot 4 \cdot 3 \cdot 9 \cdot 5$.
:::

::: solution exr:fab-smith-two
La riga 2 meno la riga 1 dà le righe $(4, 6)$ e $(2, -2)$. Scambia le righe, e sottrai 2 volte la nuova riga 1 dalla riga 2: righe $(2, -2)$ e $(0, 10)$. Aggiungi la colonna 1 alla colonna 2: righe $(2, 0)$ e $(0, 10)$. Quindi $D = \operatorname{diag}(2, 10)$. I minori danno $\Delta_1 = 2$ e $\Delta_2 = |16 - 36| = 20 = 2 \cdot 10$. Il gruppo è $\mathbb{Z}/2 \times \mathbb{Z}/10$, di ordine 20.
:::

::: solution exr:fab-torsion-examples
1. $\{0\} \times \mathbb{Z}/4 \times \mathbb{Z}/6$.
2. $\{1, -1\}$.
3. Il sottogruppo di torsione di $\mathbb{C}^\times$ è l'insieme di tutte le radici dell'unità $e^{2\pi i k/n}$. Gli elementi di ordine che divide 4 sono $1, i, -1, -i$.
:::

::: solution exr:fab-primitive-root
Modulo 11 l'ordine di $2$ divide 10, e $2^2 = 4$ e $2^5 \equiv 10$ non sono $1$, quindi è 10. Modulo 13 l'ordine divide 12, e $2^4 = 16 \equiv 3$ e $2^6 = 64 \equiv 12$ non sono $1$, quindi è 12. Modulo 7, $2^3 = 8 \equiv 1$, quindi l'ordine è 3. Modulo 17, $3^8 \equiv 16 \equiv -1$, quindi $3$ ha ordine 16 ed è una radice primitiva. Il numero $2$ non lo è, poiché $2^8 = 256 \equiv 1$.
:::

::: solution exr:fab-count
$1000 = 2^3 \cdot 5^3$ dà $p(3)^2 = 9$. $360 = 2^3 \cdot 3^2 \cdot 5$ dà $p(3) \, p(2) \, p(1) = 3 \cdot 2 \cdot 1 = 6$. $p^2 q^3$ dà $p(2) \, p(3) = 2 \cdot 3 = 6$.
:::

::: solution exr:fab-smith-three
Scambia le righe 1 e 3, per portare il pivot $2$ in posizione $(1, 1)$: righe $(2, 6, 10)$, $(4, 8, 6)$, $(6, 4, 2)$. Sottrai 2 volte la riga 1 dalla riga 2 e 3 volte la riga 1 dalla riga 3, poi azzera la prima riga con le colonne: il resto è $\begin{pmatrix} -4 & -14 \\ -14 & -28 \end{pmatrix}$. Cambia i segni di entrambe le righe: $\begin{pmatrix} 4 & 14 \\ 14 & 28 \end{pmatrix}$. La colonna 2 meno 3 volte la colonna 1 dà $\begin{pmatrix} 4 & 2 \\ 14 & -14 \end{pmatrix}$. Scambia le colonne, poi la colonna 2 meno 2 volte la colonna 1 e la riga 2 più 7 volte la riga 1 danno $\operatorname{diag}(2, 42)$. Quindi $D = \operatorname{diag}(2, 2, 42)$ e $\mathbb{Z}^3 / R(A) \cong \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/42$. Il suo ordine è $168 = \det A$.
:::

::: solution exr:fab-z3-quotient
Sottrai la colonna 1 dalle colonne 2 e 3, poi la colonna 2 dalla colonna 3: $\operatorname{diag}(2, 4, 6)$. Questa non è in forma di Smith, poiché $4 \nmid 6$. Per il @thm:sdp-crt, $\mathbb{Z}/4 \times \mathbb{Z}/6 \cong \mathbb{Z}/4 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/2 \times \mathbb{Z}/12$. Quindi i fattori invarianti sono $2, 2, 12$ e i divisori elementari $2, 2, 4, 3$. L'ordine è $48 = 2 \cdot 4 \cdot 6$. Gli elementi di $L$ sono $(2a, 2a + 4b, 2a + 4b + 6c)$. Il multiplo $k(0, 1, 0)$ appartiene a $L$ quando $a = 0$, $k = 4b$ e $4b + 6c = 0$, cioè quando $k$ è un multiplo sia di 4 sia di 6. Quindi la classe laterale di $(0, 1, 0)$ ha ordine 12, l'esponente.
:::

::: solution exr:fab-units-small
Per il @cor:sdp-units-crt e la @prop:fab-units-structure: $U(15) \cong U(3) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$; $U(16) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$; $U(20) \cong U(4) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$; $U(24) \cong U(8) \times U(3) \cong (\mathbb{Z}/2)^3$. I primi tre sono isomorfi. L'ultimo non lo è, poiché tutti i suoi elementi hanno ordine al più 2.
:::

::: solution exr:fab-index-triangular
Dato $(x, y)$, dividi $y = qc + y'$ con $0 \leq y' < c$, e sottrai $q(b, c)$: il risultato ha seconda coordinata $y'$. Poi dividi la sua prima coordinata per $a$ e sottrai un multiplo di $(a, 0)$, per ottenere $(x', y')$ con $0 \leq x' < a$. Per l'unicità, supponi che due di questi punti differiscano di $u(a, 0) + v(b, c)$. Le seconde coordinate differiscono di $vc$ con $|vc| < c$, quindi $v = 0$. Allora le prime coordinate differiscono di $ua$ con $|ua| < a$, quindi $u = 0$. Quindi gli $ac$ punti sono rappresentanti delle classi laterali, e $[\mathbb{Z}^2 : L] = ac$.
:::

::: solution exr:fab-q-not-fg
Siano $q_1, \dots, q_n$ delle frazioni, e sia $N$ un denominatore comune. Ogni combinazione a coefficienti interi dei $q_i$ è una frazione $m/N$. La frazione $1/(2N)$ non è di questa forma, quindi i $q_i$ non generano $\mathbb{Q}$.
:::

::: solution exr:fab-q-not-free
1. Scrivi $a = r/s$ e $b = t/u$ con $r, t \neq 0$. Allora $(ts) a - (ru) b = tr - rt = 0$, e $ts \neq 0$.
2. $\mathbb{Q}$ è privo di torsione, poiché $n q = 0$ con $n \neq 0$ dà $q = 0$. Per il punto 1, una base ha al più un elemento, quindi un $\mathbb{Q}$ libero sarebbe ciclico, e quindi finitamente generato, in contraddizione con l'@exr:fab-q-not-fg. Il @cor:fab-torsion-free riguarda solo i gruppi finitamente generati.
:::

::: solution exr:fab-exponent-small
$\mathbb{Z}/4 \times \mathbb{Z}/6$ ha esponente 12, e $(1, 1)$ ha ordine 12. $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$ ha esponente 6, e $2$ ha ordine 6 modulo 21. Gli ordini in $S_4$ sono $1, 2, 3$ e $4$, quindi l'esponente è 12, ma nessun elemento ha ordine 12. I primi due gruppi sono abeliani, come richiede la @prop:fab-exponent-element.
:::

::: solution exr:fab-smith-compute
La forma di Smith è $D = \begin{pmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$, e `Structure` restituisce il rango 2 e i fattori invarianti $2, 2$. Quindi $\mathbb{Z}^4 / R(A) \cong \mathbb{Z}^2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$. Le matrici $P$ e $Q$ dipendono dalle scelte dell'algoritmo; il programma verifica $PAQ = D$ e $\det P, \det Q = \pm 1$. La terza riga di $A$ è la somma delle prime due, quindi le righe generano un sottogruppo di rango 2, e $\Delta_3(A) = 0$. Questo impone $d_3 = 0$.
:::

::: solution exr:fab-rank-matrices
1. Prendi i vettori $\varphi(e_1), \dots, \varphi(e_m)$ come righe di $B$, e i vettori $\varphi^{-1}(e_1), \dots, \varphi^{-1}(e_n)$ come righe di $C$. Un omomorfismo da $\mathbb{Z}^m$ è determinato dalle immagini degli $e_i$, quindi $\varphi(x) = xB$ e $\varphi^{-1}(y) = yC$.
2. $x = \varphi^{-1}(\varphi(x)) = xBC$ per ogni $x$, quindi $BC = I_m$, e nello stesso modo $CB = I_n$.
3. Su $\mathbb{Q}$, il rango di un prodotto è al più il rango di ciascun fattore, e il rango di una matrice $m \times n$ è al più $\min(m, n)$. Da $BC = I_m$ si ha $m \leq \min(m, n)$, quindi $m \leq n$. Da $CB = I_n$ si ha $n \leq m$.
:::

::: solution exr:fab-full-rank
1. Per il @thm:fab-subgroup-free, $H$ ha una base di $k \leq n$ vettori. Sia $A$ la matrice $k \times n$ con queste righe, e sia $PAQ = D$ la sua forma di Smith. Per la dimostrazione del @lem:fab-change-presentation, $H = R(A) = R(D) Q^{-1}$. Le righe di $D$ sono $d_1 e_1, \dots, d_k e_k$, quindi i vettori $d_i e_i Q^{-1}$ generano $H$. Poni $f_i = e_i Q^{-1}$, le righe di $Q^{-1}$, che formano una base di $\mathbb{Z}^n$ per la @prop:fab-unimodular. I $d_i$ non sono $0$, poiché i $k$ vettori $d_i f_i$ generano un gruppo di rango $k$.
2. Nella base $f_1, \dots, f_n$, il quoziente è $\mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_k \times \mathbb{Z}^{n-k}$, che è finito esattamente quando $k = n$.
:::

::: solution exr:fab-subgroups-all-orders
Scrivi $G$ come prodotto di gruppi $\mathbb{Z}/p_i^{a_i}$. Allora $m = \prod_i p_i^{b_i}$, dove gli esponenti $b_i$ possono essere scelti con $0 \leq b_i \leq a_i$, poiché la potenza di ogni primo in $m$ è al più la sua potenza in $|G|$. Il gruppo ciclico $\mathbb{Z}/p_i^{a_i}$ ha il sottogruppo $\langle p_i^{a_i - b_i} \rangle$ di ordine $p_i^{b_i}$, e il prodotto di questi sottogruppi ha ordine $m$. Il gruppo $A_4$ di ordine 12 non ha un sottogruppo di ordine 6 (@exr:alt-a4-no-six).
:::

::: solution exr:fab-exponent-element
1. $mn(g + h) = n(mg) + m(nh) = 0$, quindi l'ordine $r$ di $g + h$ divide $mn$. Da $r(g + h) = 0$ si ha $rg = -rh \in \langle g \rangle \cap \langle h \rangle$, un sottogruppo il cui ordine divide $m$ e $n$, quindi è $\{0\}$. Quindi $rg = 0$ e $rh = 0$, e $m \mid r$ e $n \mid r$. Poiché $\gcd(m, n) = 1$, $mn \mid r$.
2. L'esponente è il minimo comune multiplo degli ordini, quindi qualche elemento $g$ ha un ordine $p_i^{a_i} s$ divisibile per $p_i^{a_i}$. Allora $s g$ ha ordine esattamente $p_i^{a_i}$ per la @prop:grp-order-of-power.
3. Gli elementi del punto 2 hanno ordini a due a due primi tra loro. Per il punto 1, applicata $k - 1$ volte, la loro somma ha ordine $p_1^{a_1} \cdots p_k^{a_k} = e$.
:::

::: solution exr:fab-units-two
1. Per $j = 0$, $5 = 1 + 4$. Se $5^{2^j} = 1 + 2^{j+2} u$ con $u$ dispari, allora
$$ 5^{2^{j+1}} = 1 + 2^{j+3} u + 2^{2j+4} u^2 \equiv 1 + 2^{j+3} u \pmod{2^{j+4}} , $$
poiché $2j + 4 \geq j + 4$. Poiché $u$ è dispari, $2^{j+3} u \equiv 2^{j+3} \pmod{2^{j+4}}$.
2. Con $j = k - 2$, il punto 1 dà $5^{2^{k-2}} \equiv 1 \pmod{2^k}$. Con $j = k - 3$ dà $5^{2^{k-3}} \equiv 1 + 2^{k-1} \not\equiv 1 \pmod{2^k}$. Quindi l'ordine è $2^{k-2}$.
3. In $\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$ gli elementi di ordine 2 sono $(1, 0)$, $(0, 2^{k-3})$ e $(1, 2^{k-3})$. Sono $-1$, $5^{2^{k-3}} \equiv 2^{k-1} + 1$ e $-(2^{k-1} + 1) \equiv 2^{k-1} - 1$ modulo $2^k$.
:::

::: solution exr:fab-uniqueness-direct
Per il @thm:fab-uniqueness con $j = 1$, $|G[p]| = p^{c_1}$, dove $c_1$ è il numero degli $a_i$ con $a_i \geq 1$, cioè il numero dei divisori elementari che sono potenze di $p$. Il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/8$ ha $|G[2]| = 4$, e $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/4$ ha $|G[2]| = 8$, quindi non sono isomorfi. Sia $\mathbb{Z}/2 \times \mathbb{Z}/8$ sia $\mathbb{Z}/4 \times \mathbb{Z}/4$ hanno $|G[2]| = 4$. Ma $|G[4]| = 2 \cdot 4 = 8$ per il primo e $4 \cdot 4 = 16$ per il secondo.
:::

::: solution exr:fab-smith-1861
1. Poni $y = Q^{-1} x$, che è un vettore intero esattamente quando lo è $x$. Allora $Ax = b$ diventa $D y = Pb$, cioè $d_i y_i = (Pb)_i$ per ogni $i$. Tutti i $d_i \neq 0$, poiché $\det A \neq 0$. Quindi esiste una soluzione intera esattamente quando $d_i \mid (Pb)_i$ per ogni $i$.
2. Sia $N = |\det A|$. Il sistema ha una soluzione intera esattamente quando $b$ appartiene al sottogruppo $A\mathbb{Z}^n$ generato dalle colonne. Per la @prop:adjugate, $A \operatorname{adj} A = (\det A) I$, quindi $N \mathbb{Z}^n \subseteq A \mathbb{Z}^n$. I $b$ con $0 \leq b_i < N$ rappresentano le $N^n$ classi laterali di $N\mathbb{Z}^n$, e quelli in $A\mathbb{Z}^n$ rappresentano le classi laterali dentro $A\mathbb{Z}^n$. Il loro numero è $[A\mathbb{Z}^n : N\mathbb{Z}^n] = N^n / N = N^{n-1}$, per la @prop:fab-index-det applicata alla trasposta di $A$.
3. La prima equazione dà $x = 3 - 2y$, e la seconda diventa $18 - 4y = 10$, quindi $y = 2$ e $x = -1$. Nel secondo sistema, $2x + 4y$ è pari e non può essere $1$.
:::

::: solution exr:fab-basis-theorem
1. Se $G = \langle g \rangle + K$ con $\langle g \rangle \cap K = \{0\}$, allora $G \cong \langle g \rangle \times K$ per il @thm:sdp-internal-direct. Il gruppo $K$ è più piccolo, quindi per induzione è un prodotto di gruppi ciclici, e così pure $G$.
2. Prendi $x \notin \langle g \rangle$, e sia $k \geq 1$ il più piccolo con $p^k x \in \langle g \rangle$; questo esiste poiché l'ordine di $x$ è una potenza di $p$. Poni $h = p^{k-1} x$. Se $p \nmid c$, allora $cg$ ha ordine $p^a$, quindi $ph = cg$ ha ordine $p^a$ e $h$ ha ordine $p^{a+1}$, in contraddizione con la scelta di $g$.
3. $p h' = ph - cg = 0$, e $h' \notin \langle g \rangle$ poiché $h \notin \langle g \rangle$. Quindi $\langle h' \rangle$ ha ordine $p$ e interseca $\langle g \rangle$ solo in $0$. Se $p^{a-1} g \in \langle h' \rangle$, allora appartenerebbe a $\langle g \rangle \cap \langle h' \rangle = \{0\}$, il che è falso. Quindi $g + \langle h' \rangle$ ha ordine $p^a$ in $\bar G = G / \langle h' \rangle$, il più grande possibile. Per induzione, $\bar G = \langle \bar g \rangle + \bar K$ con $\langle \bar g \rangle \cap \bar K = \{0\}$. Sia $K$ l'immagine inversa di $\bar K$ in $G$. Allora $\langle g \rangle + K = G$. Se $mg \in K$, allora $m \bar g \in \bar K \cap \langle \bar g \rangle$, quindi $m \bar g = 0$, quindi $p^a \mid m$, e $mg = 0$. Quindi $\langle g \rangle \cap K = \{0\}$.
:::
