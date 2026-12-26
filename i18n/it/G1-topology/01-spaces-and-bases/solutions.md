---
title: Soluzioni
source: content/G1-topology/01-spaces-and-bases/solutions.md
source_hash: "b0bc05ce"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tsp-axioms
1. No. L'unione $\{a\} \cup \{b\} = \{a, b\}$ non appartiene alla famiglia.
2. No. Il suo complementare, l'insieme dei numeri dispari, è infinito.
3. Sia $d$ una metrica su $\{0, 1\}$ e $r = d(0, 1)$. Allora $B(0, r) = \{0\}$ è aperto rispetto a $d$. Nello spazio di Sierpiński l'unico insieme aperto che contiene $0$ è $\{0, 1\}$.
:::

::: answer chk:tsp-closed
1. Gli insiemi chiusi sono $\varnothing$, $\{0\}$ e $\{0, 1\}$. Per $\{1\}$ la chiusura è $\{0, 1\}$, l'interno è $\{1\}$ e il bordo è $\{0\}$. Per $\{0\}$ la chiusura è $\{0\}$, l'interno è $\varnothing$ e il bordo è $\{0\}$.
2. Per la regola del complementare, $X \setminus \operatorname{int} A = \overline{X \setminus A}$. Quindi $\partial A = \overline{A} \cap (X \setminus \operatorname{int} A) = \overline{A} \cap \overline{X \setminus A}$, un'intersezione di due insiemi chiusi.
3. Prendi $A = \mathbb{Q}$. Allora $\operatorname{int} A = \varnothing$, quindi $\overline{\operatorname{int} A} = \varnothing$, e $\overline{A} = \mathbb{R}$.
:::

::: answer chk:tsp-neighbourhoods
1. L'insieme $[0, 1]$ è un intorno di $1/2$, poiché $(0, 1) \subseteq [0, 1]$. Non è un intorno di $1$, poiché ogni intervallo aperto attorno a $1$ contiene punti maggiori di $1$. L'insieme $\mathbb{Q}$ non è un intorno di $0$, poiché ogni intervallo aperto attorno a $0$ contiene punti irrazionali.
2. L'unico intorno di $0$ è $\{0, 1\}$, quindi la successione converge a $0$. L'insieme $\{1\}$ è un intorno di $1$ che non contiene nessun termine $0$, quindi $1$ non è un limite.
3. Poiché $\{x\}$ è un intorno di $x$, una successione converge a $x$ esattamente quando $x_n = x$ per ogni $n$ abbastanza grande.
:::

::: answer chk:tsp-bases
1. Sì. Se $U$ è aperto e $x \in U$, allora qualche intervallo $(x - r, x + r)$ è contenuto in $U$, e possiamo scegliere $r < 1/2$. Usa la parte 2 del @thm:tsp-basis-criterion.
2. No: $[0, 1] \cap [1, 2] = \{1\}$ non contiene nessun intervallo $[a, b]$ con $a < b$, quindi la proprietà 2 non vale. Con $a \le b$ la famiglia contiene gli insiemi $[a, a] = \{a\}$. È una base e genera la topologia discreta.
3. Il complementare $(-\infty, a) \cup [b, \infty)$ è l'unione degli insiemi $[a - n, a)$ e $[b, b + n)$ per $n \ge 1$.
:::

::: answer chk:tsp-subbases
1. Un'intersezione finita di semirette $(a, \infty)$ è di nuovo una semiretta di questo tipo, oppure $\mathbb{R}$. Un'unione di semirette $(a_i, \infty)$ è la semiretta $(a, \infty)$ con $a = \inf a_i$, oppure $\mathbb{R}$. Quindi gli insiemi aperti sono $\varnothing$, $\mathbb{R}$ e le semirette $(a, \infty)$. Per le semirette chiuse, $[a, \infty) \cap (-\infty, a] = \{a\}$, quindi ogni punto è aperto e la topologia è discreta.
2. Sì. Il suo complementare è l'insieme formato da $0$ e dagli ordinali successori. Ognuno di questi è isolato, quindi il complementare è un'unione di insiemi aperti.
3. Converge a $(1/2, 1)$. Nessun punto $(1/2, t)$ sta sopra $(1/2, 1)$, quindi ogni intorno aperto di $(1/2, 1)$ contiene i punti da $(1/2, 1)$ fino a qualche $q$ con $q_1 > 1/2$. Quando $1/2 + 1/n < q_1$, il punto $(1/2 + 1/n, 0)$ sta fra questi.
:::

::: answer chk:tsp-link-n2
1. Sì. Per $(a, b)$ con $a > 0$, ogni punto $(x, y)$ della palla $B((a, b), a)$ soddisfa $|x - a| < a$, quindi $x > 0$. Attorno a $(1, 5)$ prendi la palla di raggio $1$.
2. Sì. Una palla $B(x, r)$ contenuta in un insieme aperto $U$ contiene la palla $B(x, \min(r, 1/2))$, quindi puoi usare la parte 2 del @thm:tsp-basis-criterion.
:::

## Esercizi

::: solution exr:tsp-five-families
1. Sì. Un'unione di semirette $(a_i, \infty)$ è $(\inf a_i, \infty)$ oppure $\mathbb{R}$, e l'intersezione di due semirette è quella più piccola.
2. No. L'unione delle semirette $[1/n, \infty)$ è $(0, \infty)$, che non appartiene alla famiglia.
3. Sì. Le unioni di elementi non vuoti e le intersezioni di due elementi contengono $0$.
4. No. L'unione degli insiemi $\{n\}$ per $n \ge 1$ è $\mathbb{N} \setminus \{0\}$, che non è né finito né $\mathbb{N}$.
5. Sì. Se ogni insieme di una famiglia è chiuso rispetto a $n \mapsto -n$, lo sono anche le loro unioni e intersezioni.
:::

::: solution exr:tsp-two-points
Sono quattro: $\{\varnothing, X\}$, $\{\varnothing, \{a\}, X\}$, $\{\varnothing, \{b\}, X\}$ e la topologia discreta. Per una metrica $d$ con $r = d(a, b)$, le palle $B(a, r) = \{a\}$ e $B(b, r) = \{b\}$ sono aperte. Quindi ogni metrica dà la topologia discreta, e solo la topologia discreta è metrizzabile.
:::

::: solution exr:tsp-cofinite-closure
Gli insiemi chiusi sono $\mathbb{Z}$ e gli insiemi finiti, e ogni insieme aperto non vuoto è infinito con complementare finito. I numeri pari sono infiniti, quindi la loro chiusura è $\mathbb{Z}$. Il loro interno è $\varnothing$, poiché i numeri dispari sono infiniti, e il bordo è $\mathbb{Z}$. L'insieme $\{0, 1, 2\}$ è chiuso, il suo interno è $\varnothing$ e il suo bordo è $\{0, 1, 2\}$. L'insieme $\mathbb{Z} \setminus \{0\}$ è aperto e infinito, quindi la sua chiusura è $\mathbb{Z}$ e il suo bordo è $\{0\}$.
:::

::: solution exr:tsp-order-nat
1. $\{0\} = (\leftarrow, 1)$ e $\{n\} = (n - 1, n + 1)$ per $n \ge 1$.
2. Gli stessi insiemi mostrano che ogni $\{n\}$ è aperto. Nessun punto sta sopra $\omega$, quindi gli insiemi della base che contengono $\omega$ sono $[0, \omega]$ e le semirette $(a, \to) = (a, \omega]$. Ognuno contiene tutti gli $n > a$. Quindi $\{\omega\}$ non è aperto, e $n \to \omega$.
:::

::: solution exr:tsp-closure-union
1. Per la @prop:tsp-closure-limit-points, $x \notin \overline{A} \cup \overline{B}$ esattamente quando esistono un aperto $U \ni x$ che non incontra $A$ e un aperto $V \ni x$ che non incontra $B$. Allora $U \cap V$ è un intorno aperto di $x$ che non incontra $A \cup B$. Viceversa, un intorno aperto di $x$ che non incontra $A \cup B$ non incontra né $A$ né $B$.
2. Ogni $A_i$ è contenuto nell'unione, quindi $\overline{A_i}$ è contenuto nella sua chiusura. In $\mathbb{R}$ gli insiemi $\{1/n\}$ sono chiusi, e la chiusura della loro unione contiene $0$.
3. $A \cap B$ è contenuto in $\overline{A}$ e in $\overline{B}$, che sono chiusi. Per $A = \mathbb{Q}$ e $B = \mathbb{R} \setminus \mathbb{Q}$, il primo membro è $\varnothing$ e il secondo è $\mathbb{R}$.
:::

::: solution exr:tsp-cofinite-sequences
1. Un intorno $N$ di $x$ contiene un insieme aperto con complementare finito $F$. Ogni valore in $F$ compare solo un numero finito di volte, quindi $x_n \notin F$ per ogni $n$ abbastanza grande, e allora $x_n \in N$.
2. L'unico limite è $0$. Sia $N$ un intorno di $0$, con un sottoinsieme aperto il cui complementare $F$ è finito e non contiene $0$. I termini $1, 2, 3, \dots$ compaiono una sola volta ognuno, quindi da un certo punto in poi ogni termine è $0$ oppure sta fuori da $F$. Per $x \ne 0$, l'insieme aperto $\mathbb{N} \setminus \{0\}$ attorno a $x$ lascia fuori infiniti termini.
:::

::: solution exr:tsp-product-order
1. Gli insiemi $X$ e $Y$ sono unioni di insiemi della base, quindi i prodotti ricoprono $X \times Y$. Se $(x, y) \in (B_1 \times C_1) \cap (B_2 \times C_2)$, scegli $B_3 \ni x$ contenuto in $B_1 \cap B_2$ e $C_3 \ni y$ contenuto in $C_1 \cap C_2$. Allora $(x, y) \in B_3 \times C_3 \subseteq (B_1 \times C_1) \cap (B_2 \times C_2)$.
2. I prodotti sono i rettangoli aperti $(a, b) \times (c, d)$. Ogni disco attorno a un punto contiene un rettangolo attorno a quel punto, e ogni rettangolo contiene un disco. Per la @prop:tsp-finer-bases le due basi danno la stessa topologia.
:::

::: solution exr:tsp-sorgenfrey
1. Il complementare di $[a, b)$ è aperto per il @chk:tsp-bases. Quindi $(-\infty, 0)$, il complementare dell'insieme aperto $[0, \infty)$, è aperto, e i due insiemi sono disgiunti e ricoprono $\mathbb{R}$.
2. Un intorno di $0$ contiene qualche $[0, \varepsilon)$, e $1/n$ ci sta per $n > 1/\varepsilon$. La topologia di $\mathbb{R}_{\ell}$ è più fine di quella standard, quindi un limite in $\mathbb{R}_{\ell}$ è un limite in $\mathbb{R}$, e solo $0$ è possibile. Ma $[0, 1)$ è un insieme aperto attorno a $0$ che non contiene nessun $-1/n$.
:::

::: solution exr:tsp-minimal-basis
Sia $\mathcal{B}$ una base. Poiché $U_x$ è aperto e contiene $x$, esiste $B \in \mathcal{B}$ con $x \in B \subseteq U_x$. L'insieme aperto $B$ contiene $x$, quindi $U_x \subseteq B$, e quindi $B = U_x$. Gli insiemi $U_x$ formano una base per il @thm:tsp-basis-criterion, poiché ogni aperto $U \ni x$ contiene $U_x$.
:::

::: solution exr:tsp-interior-axioms
Gli insiemi aperti devono essere gli insiemi $U$ con $i(U) = U$, quindi esiste al più una topologia. Questi insiemi formano una topologia. Per prima cosa, $i(X) = X$, e $i(\varnothing) \subseteq \varnothing$. La regola per $A \cap B$ dà l'intersezione di due di essi. La regola mostra anche che $A \subseteq B$ implica $i(A) = i(A \cap B) = i(A) \cap i(B) \subseteq i(B)$. Se $i(U_j) = U_j$ per ogni $j$ e $U = \bigcup_j U_j$, allora $U_j = i(U_j) \subseteq i(U)$, quindi $U \subseteq i(U) \subseteq U$.

L'interno di $A$ in questa topologia è $i(A)$. L'insieme $i(A)$ è aperto, poiché $i(i(A)) = i(A)$, ed è contenuto in $A$. Se $U = i(U)$ è contenuto in $A$, allora $U = i(U) \subseteq i(A)$. Quindi $i(A)$ è il più grande insieme aperto contenuto in $A$.
:::

::: solution exr:tsp-seven
1. La dimostrazione del @thm:tsp-fourteen dà $cicU = cU$ per $U$ aperto. Con $U = iB$ dà $cici = ci$. Per un insieme chiuso $F$, $iF \subseteq F$ dà $ciF \subseteq F$ e $iciF \subseteq iF$. Anche $iF \subseteq ciF$ dà $iF \subseteq iciF$. Quindi $iciF = iF$, e con $F = cB$ vale $icic = ic$.
2. Poiché $ii = i$ e $cc = c$, una parola in $i$ e $c$ si riduce a una parola alternata. Per la parte 1, una parola alternata con quattro o più lettere si riduce ancora. Le parole alternate con al più tre lettere sono le sette dell'elenco.
3. Gli insiemi sono $A$, $iA = (0, 1) \cup (1, 2)$, $cA = [0, 2] \cup \{3\} \cup [4, 5]$, $icA = (0, 2) \cup (4, 5)$, $ciA = [0, 2]$, $iciA = (0, 2)$ e $cicA = [0, 2] \cup [4, 5]$. Guarda quali dei punti $0$, $1$, $3$, $9/2$ e $4 + \sqrt{2}/2$ contiene ognuno. I sette schemi sono 00110, 00000, 11111, 01011, 11000, 01000 e 11011, tutti diversi.
:::

::: solution exr:tsp-fourteen-distinct
L'orbita di $A$ rispetto a chiusura e complementazione è chiusa rispetto a $i = kck$. Quindi contiene i sette insiemi dell'@exr:tsp-seven e i loro complementari. I sette insiemi sono diversi e ognuno contiene $1/2$. I loro complementari sono diversi e non contengono $1/2$, quindi gli insiemi distinti sono 14. Per il @thm:tsp-fourteen non ce ne sono altri.
:::

::: hint exr:tsp-kuratowski-paper
Per la parte 1, se $A \subseteq B$ allora $c(B) = c(A \cup B) = c(A) \cup c(B)$. Quindi da $A \subseteq (A \setminus B) \cup B$ segue $c(A) \subseteq c(A \setminus B) \cup c(B)$.
:::

::: hint exr:tsp-hausdorff-axioms
Per la parte 1, sia $x \in U_y \cap U_z$. L'assioma (C) dà intorni di $x$ contenuti in $U_y$ e in $U_z$, e (B) ne dà un terzo contenuto in tutti e due. Per la parte 2, ogni $U_x$ è un insieme della base, quindi è aperto. Viceversa, un insieme aperto attorno a $x$ contiene un insieme $U_y \ni x$, e (C) dà un $U_x \subseteq U_y$. Per la parte 3 prova con la topologia indiscreta su due punti.
:::

::: solution exr:tsp-count-compute
1. Il programma stampa 1, 1, 4, 29, 355, 6942 e 209 527.
2. La regola $y \in U_x$ definisce un preordine: è riflessiva e transitiva per la seconda regola sugli insiemi $U_x$. È antisimmetrica esattamente quando gli insiemi $U_x$ sono distinti. I conteggi sono 1, 1, 3, 19, 219, 4231 e 130 023 per $n = 0, \dots, 6$.
3. L'orbita più grande ha $2n$ insiemi per $1 \le n \le 6$.
4. Una soluzione ha $U_0 = \{0, \dots, 6\}$, $U_1 = \{1, 2\}$, $U_2 = \{2\}$, $U_3 = \{3, 4\}$, $U_4 = \{4\}$, $U_5 = U_6 = \{5, 6\}$, e l'insieme $A = \{2, 3, 5\}$.
:::

::: solution exr:tsp-lean
Mathlib contiene tutti e due i fatti:

```lean
example {X : Type*} [TopologicalSpace X] (s : Set X) :
    IsOpen s ↔ ∀ x ∈ s, s ∈ nhds x :=
  isOpen_iff_mem_nhds

example {X : Type*} [TopologicalSpace X] (s t : Set X) :
    closure (s ∪ t) = closure s ∪ closure t :=
  closure_union
```
:::
