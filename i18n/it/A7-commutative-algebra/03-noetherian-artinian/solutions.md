---
title: Soluzioni
source: content/A7-commutative-algebra/03-noetherian-artinian/solutions.md
source_hash: "ba9ca548"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nart-opening
1. $(360) \subsetneq (180) \subsetneq (90) \subsetneq (45) \subsetneq (15) \subsetneq (5) \subsetneq (1)$. Ogni passo divide il generatore per un intero maggiore di $1$, quindi elimina almeno uno dei sei fattori primi di $360 = 2^3 \cdot 3^2 \cdot 5$.
2. $\mathbb{Q}$ è un campo, con i due ideali $0$ e $\mathbb{Q}$, quindi è artiniano. $\mathbb{Z}_{(p)}$ non lo è, per la catena $(p) \supsetneq (p^2) \supsetneq \cdots$.
3. Se si pone $x_1 = \dots = x_n = 0$, l'ideale $(x_1, \dots, x_n)$ va in $0$ e $x_{n + 1}$ resta fisso, quindi $x_{n + 1} \notin (x_1, \dots, x_n)$. Inoltre $x_1^n \notin (x_1^{n + 1})$, poiché ogni elemento non nullo di $(x_1^{n + 1})$ ha grado almeno $n + 1$.
:::

::: answer chk:nart-noetherian
1. È l'immagine di $\mathbb{Z}[x, y]$ tramite $x \mapsto \sqrt{2}$, $y \mapsto \tfrac13$, quindi è un'algebra su $\mathbb{Z}$ finitamente generata, noetheriana per il punto 3 della @prop:nart-stability.
2. $72 = 2^3 \cdot 3^2$ e $\operatorname{rad}(72) = (6)$. Allora $(6)^N \subseteq (72)$ esattamente quando $2^3 \mid 6^N$ e $3^2 \mid 6^N$, quindi il minimo $N$ è $3$.
3. L'ideale $(x_1^2, x_2^2, \dots)$ è generato su $k$ dai monomi che sono divisibili per un certo $x_i^2$. Il monomio $x_1 x_2 \cdots x_n$ non lo è.
:::

::: answer chk:nart-cohen
1. Se $x \in P$, allora $xa \in P$, poiché $P$ è un ideale.
2. Supponiamo che $f_1, \dots, f_m$ generino $J_1$, e sia $N$ un maggiorante degli indici delle variabili che vi compaiono. L'applicazione che manda $x_1, \dots, x_N$ in $0$ e fissa le altre variabili annulla ogni $f_j$, che non ha termine noto. Lascia fisso $x_{2N}$, quindi $x_{2N} \notin (f_1, \dots, f_m)$.
3. L'ideale $(2, x)$ è primo, poiché $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$. Un generatore $f$ dividerebbe $2$ e $x$, quindi $f = \pm 1$, mentre $(2, x)$ è proprio.
:::

::: answer chk:nart-artinian
1. Gli ideali massimali sono $(2)$, $(3)$, $(5)$, e il nilradicale è la loro intersezione $(30)$. Allora $(30)^N = 0$ esattamente quando $360 \mid 30^N$, quindi il minimo $N$ è $3$.
2. L'ideale $(0)$ di $\mathbb{Z}$ è primo ma non massimale.
3. $x^4 - 1 = (x + 1)^4$ su $\mathbb{F}_2$, quindi lo spettro è il solo punto $(x + 1)$.
:::

::: answer chk:nart-akizuki
1. $\mathbb{Z}/360 \supseteq (2) \supseteq (4) \supseteq (8) \supseteq (24) \supseteq (72) \supseteq 0$, con gli ideali $(2), (2), (2), (3), (3), (5)$ nell'ordine. I fattori sono $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/3$, $\mathbb{Z}/5$.
2. Sì: $\mathbb{Z}_{(p)}/(p^n) \cong \mathbb{Z}/p^n$, di lunghezza $n$.
3. L'anello non è noetheriano, quindi la @prop:nart-radical-power non si applica, e infatti il suo nilradicale non è nilpotente.
:::

::: answer chk:nart-structure
1. $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$. Gli idempotenti sono $0$, $1$, $9$ (che è $1$ modulo $8$ e $0$ modulo $9$) e $64$ (che è $0$ modulo $8$ e $1$ modulo $9$).
2. Su $\mathbb{R}$, $x^2 + 1$ è irriducibile, quindi $\mathbb{R}[x]/(x^2 + 1)^2$ è locale. Su $\mathbb{C}$, è $\mathbb{C}[x]/(x - i)^2 \times \mathbb{C}[x]/(x + i)^2$, che non è locale.
3. Qui $m = (x^4 - 1)/(x - 1) = x^3 + x^2 + x + 1$ e $m(1) = 4$, con $4^{-1} = 4$ in $\mathbb{F}_5$. Quindi $e = 4x^3 + 4x^2 + 4x + 4$.
:::

::: answer chk:nart-local
1. $\mathfrak{m}/\mathfrak{m}^2$ ha base $x, y$, $\mathfrak{m}^2/\mathfrak{m}^3$ ha base $xy$, e $\mathfrak{m}^3 = 0$. Quindi $\ell(A) = 1 + 2 + 1 = 4$.
2. Sei: $A$, e i sottospazi $0$, $(x)$, $(y)$, $(x + y)$, $\mathfrak{m}$ di $\mathfrak{m}$ (@exr:nart-square-zero).
3. Nell'@eq:nart-finite-algebra il termine di quell'ideale è almeno $3$, quindi è l'unico termine e la sua lunghezza è $1$. Allora $\mathfrak{m} = 0$, e l'anello è il campo $\mathbb{Q}(\sqrt[3]{2})$.
:::

## Esercizi

::: solution exr:nart-zn-length
Un anello finito è artiniano (@prop:noeth-artinian-examples). Scriviamo $n = p_1 p_2 \cdots p_s$ con primi $p_j$ anche ripetuti. Nella catena $\mathbb{Z}/n \supseteq (p_1) \supseteq (p_1 p_2) \supseteq \dots \supseteq (p_1 \cdots p_s) = 0$ il $j$-esimo fattore ha $p_j$ elementi. Un modulo di ordine primo è semplice, quindi questa è una serie di composizione e $\ell(\mathbb{Z}/n) = s$. Per $360 = 2^3 \cdot 3^2 \cdot 5$ la lunghezza è $6$.
:::

::: solution exr:nart-cubic
$x^3 - x = x(x - 1)(x + 1)$, e il teorema cinese dei resti dà $f \mapsto (f(0), f(1), f(-1))$. Gli idempotenti dei fattori sono $e_0 = 1 - x^2$, $e_1 = \tfrac12 x(x + 1)$ e $e_{-1} = \tfrac12 x(x - 1)$. Ciascuno prende valore $1$ nella propria radice e $0$ nelle altre due, e $e_0 + e_1 + e_{-1} = 1$.
:::

::: solution exr:nart-chain
Gli ideali di $k[x]/(x^n)$ corrispondono agli ideali $(g)$ di $k[x]$ che contengono $x^n$, quindi $g \mid x^n$ e si può prendere $g = x^i$ con $0 \le i \le n$. Formano la catena $0 = (x^n) \subseteq \dots \subseteq (x) \subseteq (1)$. Ciascun fattore $(x^i)/(x^{i + 1})$ è una copia di $k$, che è semplice, quindi la lunghezza è $n$.
:::

::: solution exr:nart-radical-power
L'ideale $\operatorname{rad}(I)$ è finitamente generato, diciamo da $a_1, \dots, a_m$, e $a_i^{n_i} \in I$ per opportuni $n_i$. Allora $\operatorname{rad}(I)^N$ è generato dai prodotti $a_1^{j_1} \cdots a_m^{j_m}$ con $j_1 + \dots + j_m = N$. Per $N = n_1 + \dots + n_m - m + 1$ qualche $j_i \ge n_i$, quindi ogni prodotto appartiene a $I$. Per $I = 0$, $\operatorname{rad}(0) = \operatorname{nil}(A)$, quindi $\operatorname{nil}(A)^N = 0$.
:::

::: solution exr:nart-primes-maximal
Sia $B = A/\mathfrak{p}$ e $x \neq 0$ in $B$. La catena $(x) \supseteq (x^2) \supseteq \cdots$ si arresta, quindi $(x^n) = (x^{n + 1})$ per un certo $n$, e $x^n = x^{n + 1} y$ per un certo $y$. Allora $x^n (1 - xy) = 0$. Poiché $B$ è un dominio e $x^n \neq 0$, si ha $xy = 1$. Quindi $B$ è un campo e $\mathfrak{p}$ è massimale.
:::

::: solution exr:nart-finite-algebra
L'applicazione dell'@eq:nart-structure è $k$-lineare, quindi $\dim_k A = \sum_i \dim_k A_{\mathfrak{m}_i}$. Sia $(B, \mathfrak{n})$ uno degli anelli locali, con campo residuo $K = B/\mathfrak{n}$, che è $A/\mathfrak{m}_i$ per il Capitolo 2. Un $B$-modulo semplice $S$ è $Bs$ per ogni $s \neq 0$, quindi $S \cong B/\operatorname{Ann}(s)$, e $\operatorname{Ann}(s)$ è un ideale massimale, dunque $\mathfrak{n}$. Quindi $S \cong K$. Una serie di composizione di $B$ ha $\ell(B)$ fattori, ciascuno di dimensione $[K : k]$ su $k$, e le dimensioni si sommano lungo la serie. Quindi $\dim_k B = \ell(B) [K : k]$. Ciascun termine della somma è almeno $1$, quindi $r \le \dim_k A$.
:::

::: solution exr:nart-idempotents
Per il @thm:nart-structure, $A$ è un prodotto di $r$ anelli locali. Un anello locale ha come unici idempotenti $0$ e $1$, come mostra la @sec:nart-structure. Un elemento del prodotto è idempotente esattamente quando lo è ogni componente, quindi ce ne sono $2^r$. Per $\mathbb{Z}/n$ gli ideali massimali sono gli $(p)$ per i primi distinti $p \mid n$, quindi $r$ è il numero di quei primi. Un insieme $S$ di questi primi dà l'idempotente che è $1$ nei fattori $\mathbb{Z}/p^e$ con $p \in S$ e $0$ negli altri. Ogni idempotente deriva da un unico $S$.
:::

::: solution exr:nart-embedded
$A$ è un quoziente di $k[x, y]$, quindi è noetheriano. Un primo di $k[x, y]$ che contiene $x^2$ contiene $x$, quindi i primi di $A$ corrispondono a quelli di $k[x, y]/(x) \cong k[y]$, e $\dim A = \dim k[y] = 1$. La catena $(y) \supseteq (y^2) \supseteq \cdots$ è stretta: $y^n \notin (x^2, xy, y^{n + 1})$, poiché nessuno di questi tre monomi divide $y^n$. Per il @thm:nart-akizuki, $A$ non è artiniano in ogni caso.
:::

::: solution exr:nart-square-zero
Ogni elemento di $A$ è $c + u$ con $c \in k$ e $u \in \mathfrak{m}$, e $\mathfrak{m}^2 = 0$. Un ideale diverso da $A$ non contiene nessun elemento invertibile, quindi è contenuto in $\mathfrak{m}$, ed è un sottospazio su $k$. Viceversa, se $V \subseteq \mathfrak{m}$ è un sottospazio e $v \in V$, allora $(c + u)v = cv \in V$. Per $k = \mathbb{F}_2$ lo spazio $\mathfrak{m}$ ha cinque sottospazi: $0$, $(x)$, $(y)$, $(x + y)$ e $\mathfrak{m}$ stesso. Con $A$ stesso questo dà sei ideali. Una serie di composizione è $0 \subseteq (x) \subseteq \mathfrak{m} \subseteq A$, di lunghezza $3$.
:::

::: solution exr:nart-product-primes
Sia $P(I)$ la proprietà: $I = A$, oppure $I$ contiene un prodotto di primi che contengono $I$. Allora $P(A)$ vale. Sia $I \neq A$, e supponiamo che $P$ valga per ogni ideale maggiore di $I$. Se $I$ è primo, prendiamo il prodotto $I$ stesso. Altrimenti esistono $a, b \notin I$ con $ab \in I$. Se $I + (a) = A$, allora $1 = u + ra$ con $u \in I$, e $b = ub + rab \in I$, il che è falso. Quindi $I + (a)$ è proprio, e lo è anche $I + (b)$. Entrambi sono maggiori di $I$, quindi ciascuno contiene un prodotto di primi che lo contengono. Il prodotto dei due prodotti appartiene a $(I + (a))(I + (b)) \subseteq I$, e ogni primo che lo contiene contiene $I$. Per la @prop:nart-noetherian-induction, $P$ vale per ogni ideale.

Se $\mathfrak{q}$ è un primo minimale sopra $I$ e $\mathfrak{p}_1 \cdots \mathfrak{p}_n \subseteq I \subseteq \mathfrak{q}$, allora $\mathfrak{p}_i \subseteq \mathfrak{q}$ per un certo $i$. Poiché $I \subseteq \mathfrak{p}_i$, la minimalità dà $\mathfrak{q} = \mathfrak{p}_i$. Quindi i primi minimali sopra $I$ sono tra $\mathfrak{p}_1, \dots, \mathfrak{p}_n$.
:::

::: solution exr:nart-cohen
Se $A$ è noetheriano, ogni ideale è finitamente generato (@thm:noeth-equivalent). Per l'unione di una catena, vedi la dimostrazione nel testo. Per l'@eq:nart-cohen, il membro di destra appartiene a $P$, poiché $p_i \in P$ e $a (P : a) \subseteq P$. Viceversa, sia $x \in P \subseteq P + (a)$, quindi $x = \sum r_i p_i + sa$. Allora $sa = x - \sum r_i p_i \in P$, quindi $s \in (P : a)$, e $x$ appartiene al membro di destra.

Ciascun generatore di $P + (a)$ ha la forma $p + ra$ con $p \in P$, quindi gli elementi $p$ che compaiono, insieme ad $a$, generano $P + (a)$. Questo dà $p_1, \dots, p_n$. L'ideale $(P : a)$ contiene un $b \notin P$, quindi è maggiore di $P$ e ha generatori $c_1, \dots, c_m$. Allora $P = (p_1, \dots, p_n, a c_1, \dots, a c_m)$ è finitamente generato.
:::

::: solution exr:nart-structure-unique
Sia $B = B_1 \times \dots \times B_s$ con anelli locali $(B_j, \mathfrak{n}_j)$. Come nel punto 4 della @prop:nart-stability, ogni ideale di $B$ è un prodotto $I_1 \times \dots \times I_s$. È primo esattamente quando un fattore $I_j$ è primo e gli altri sono tutto l'anello, poiché $B/(I_1 \times \dots \times I_s) \cong \prod_j B_j/I_j$ deve essere un dominio. Quindi gli ideali massimali sono i $M_j$ con $\mathfrak{n}_j$ nella posizione $j$, e $s = r$. Sia $e_j$ l'idempotente con $1$ nella posizione $j$. Sta fuori da $M_j$, quindi diventa un elemento invertibile in $B_{M_j}$. Poiché $e_j(1 - e_j) = 0$, l'elemento $1 - e_j$ diventa $0$, e $B_{M_j} \cong (B/(1 - e_j))_{M_j} \cong (B_j)_{\mathfrak{n}_j} = B_j$. L'ultimo passo vale poiché ogni elemento di $B_j$ fuori da $\mathfrak{n}_j$ è invertibile.
:::

::: solution exr:nart-powers
I primi di $A/\mathfrak{m}^n$ provengono dai primi di $A$ che contengono $\mathfrak{m}^n$, quindi $\mathfrak{m}$. Allora $\mathfrak{m}/\mathfrak{m}^n$ è l'unico primo, ed è massimale. L'anello è noetheriano per la @prop:nart-stability, quindi è un anello locale artiniano per il @thm:nart-akizuki. Per la @prop:nart-local-length la sua lunghezza è $\sum_{i < n} \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1}$, con $k = A/\mathfrak{m}$. Per l'anello dei polinomi, $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ ha come base i monomi di grado $i$, e ce ne sono $\binom{i + d - 1}{d - 1}$. La somma per $i < n$ è $\binom{n + d - 1}{d}$, per la regola $\binom{j}{d - 1} + \binom{j}{d} = \binom{j + 1}{d}$ e per induzione su $n$.
:::

::: solution exr:nart-finite-residue
Per il @thm:nart-structure, $A$ è un prodotto finito di anelli locali artiniani $(B, \mathfrak{n})$, e ciascuno ha lunghezza finita. Come nell'@exr:nart-finite-algebra, ogni fattore di una serie di composizione di $B$ è isomorfo a $B/\mathfrak{n}$, un campo residuo di $A$ e quindi finito. Un modulo con una filtrazione finita i cui fattori sono finiti è finito, quindi $|B| = |B/\mathfrak{n}|^{\ell(B)}$. Allora $A$ è finito.
:::

::: solution exr:nart-akizuki
1. Per $a \neq 0$ in $K$, l'ideale $(a)$ è non nullo e contenuto in $K$, quindi $(a) = K$. L'applicazione $A \to K$, $x \mapsto xa$, è suriettiva con nucleo $\operatorname{Ann}(a)$, quindi $K \cong A/\operatorname{Ann}(a)$. Gli ideali di $A/\operatorname{Ann}(a)$ corrispondono ai sottomoduli di $K$, che sono $0$ e $K$. Quindi $\operatorname{Ann}(a)$ è un ideale massimale.
2. La catena $J \supseteq J^2 \supseteq \cdots$ si arresta, quindi $I = J^N$ soddisfa $I^2 = I$. Supponiamo $I \neq 0$. L'insieme degli ideali $K$ con $IK \neq 0$ contiene $A$, quindi ha un elemento minimale $K$. Scegliamo $a \in K$ con $Ia \neq 0$. Allora $(a) \subseteq K$ e $I(a) \neq 0$, quindi $K = (a)$. Inoltre, $I(Ia) = I^2 a = Ia \neq 0$, e $Ia \subseteq (a)$, quindi $Ia = (a)$ per minimalità. Dunque $a = ya$ per un certo $y \in I \subseteq J$. Poiché $1 - y$ è invertibile (@thm:jrad-characterizations), $a = 0$, il che contraddice $Ia \neq 0$. Quindi $J^N = 0$, e la prima metà della dimostrazione del @thm:nart-akizuki funziona.
3. L'$1$ si usa due volte: $a \in (a)$ richiede $a = 1 \cdot a$, e $1 - y$ deve essere invertibile. Senza un $1$, l'ideale generato da $a$ è $\mathbb{Z}a + Aa$, e il ragionamento non funziona.
:::

::: solution exr:nart-hopkins
1. Sia $L_1$ la prima colonna, cioè le matrici in cui solo l'elemento $(1, 1)$ può essere non nullo, e $L_2$ le matrici in cui può esserlo solo l'elemento $(1, 2)$. La moltiplicazione a sinistra per una matrice triangolare superiore manda in sé $L_1$, $L_2$ e $L_1 + L_2$. Quindi $0 \subseteq L_1 \subseteq L_1 + L_2 \subseteq T$ è una catena di ideali sinistri i cui fattori hanno dimensione $1$ su $k$, quindi sono semplici. La lunghezza è $3$.
2. L'insieme $N$ delle matrici strettamente triangolari superiori è un ideale bilatero con $N^2 = 0$, quindi è contenuto nel radicale di Jacobson. Il quoziente $T/N \cong k \times k$ ha nilradicale, quindi $N$ è il radicale.
3. I fattori $J^i/J^{i + 1}$ della catena $R \supseteq J \supseteq \dots \supseteq J^n = 0$ sono moduli sull'anello semisemplice $R/J$, quindi sono somme di moduli semplici. Sono artiniani, come sottoquozienti di $R$, quindi ciascuno è una somma finita. La lunghezza si somma lungo la catena, come nel @lem:nart-chain-length.
:::

::: solution exr:nart-compute
`SplitZn(360)` restituisce i fattori $8$, $9$, $5$ con gli idempotenti $225$, $280$, $216$, e `Idempotents(360)` restituisce le otto somme dell'@ex:nart-z360. Per $\mathbb{Q}[x]/(x^4 - 1)$, calcoliamo i valori nelle radici: $e_1$ è $1$ in $x = 1$ e $0$ in $-1$ e $\pm i$. Allo stesso modo $e_{-1}$ è $1$ solo in $-1$, e $e_i$ è $1$ solo in $\pm i$. La somma dei tre è $1$, poiché $e_1 + e_{-1} = \tfrac12 (x^2 + 1)$. Inoltre $e_1 + e_i = 1 - e_{-1}$ e $e_{-1} + e_i = 1 - e_1$. Con $0$ questi sono gli otto idempotenti.

Modulo $5$, $\tfrac14 = 4$ e $\tfrac12 = 3$. Quindi $e_1 \equiv 4x^3 + 4x^2 + 4x + 4$, che è l'uscita per il fattore $x + 4 = x - 1$, e $e_{-1} \equiv x^3 + 4x^2 + x + 4$. Su $\mathbb{F}_5$, $x^2 + 1 = (x - 2)(x - 3)$, quindi $e_i \equiv 2x^2 + 3$ si spezza nei due idempotenti $3x^3 + x^2 + 2x + 4$ e $2x^3 + x^2 + 3x + 4$ dei fattori $x - 2$ e $x - 3$. Modulo $2$ le frazioni non hanno senso. Il programma trova l'unico fattore $(x + 1)^4$ con idempotente $1$, e l'anello è locale.
:::

::: solution exr:nart-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] :
    IsArtinianRing R ↔ IsNoetherianRing R ∧ Ring.KrullDimLE 0 R := by
  exact isArtinianRing_iff_isNoetherianRing_krullDimLE_zero
```

Qui `Ring.KrullDimLE 0 R` afferma che ogni primo di `R` è massimale, la seconda condizione del @thm:nart-akizuki.
:::
