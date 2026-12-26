---
title: Soluzioni
source: content/A3-groups/01-symmetries/solutions.md
source_hash: "a0a22cf5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:grp-symmetries
1. Quattro: l'identità, il mezzo giro attorno al centro e le riflessioni rispetto ai due assi per i punti medi di lati opposti. Una rotazione di un quarto di giro e le riflessioni rispetto alle diagonali non mandano il rettangolo in sé.
2. $sr$ manda l'angolo nella posizione 1 nella posizione 4 e l'angolo nella posizione 2 nella posizione 3. È la riflessione rispetto all'asse orizzontale, che è $r^3 s$ nella figura.
3. Sì. Il mezzo giro attorno al centro della lettera Z la manda in sé. La Z non ha alcun asse di riflessione.
:::

::: answer chk:grp-axioms
1. Sì. La tabella ha le righe $1 \cdot 1 = 1$, $1 \cdot (-1) = -1$ e $(-1) \cdot 1 = -1$, $(-1)(-1) = 1$. L'elemento neutro è $1$ e ogni elemento è il proprio inverso.
2. Inversi: $0$ non ha inverso, poiché $0 \cdot x = 0 \neq 1$ per ogni $x$. Chiusura, associatività e l'elemento neutro $1$ ci sono.
3. Moltiplica a sinistra per $a^{-1}$ e a destra per $b^{-1}$: $x = a^{-1} c b^{-1}$. Poiché il gruppo non è necessariamente abeliano, l'ordine dei fattori conta.
:::

::: answer chk:grp-examples
1. $U(12) = \{1, 5, 7, 11\}$. Poiché $5^2 = 25$, $7^2 = 49$ e $11^2 = 121$ sono tutti congrui a $1$ modulo 12, ogni elemento è il proprio inverso.
2. No. Il prodotto di due matrici con determinante $2$ ha determinante $4$ (@thm:det-product), quindi l'insieme non è chiuso. Non contiene nemmeno la matrice identità.
3. Tutte e quattro, poiché $1^4 = (-1)^4 = i^4 = (-i)^4 = 1$. Formano un gruppo: il prodotto di due radici quarte dell'unità è ancora una radice quarta dell'unità, $1$ appartiene all'insieme e gli inversi sono $1, -1, -i, i$.
:::

::: answer chk:grp-dihedral
1. Per l'@eq:grp-dihedral-products, $r^3 s \cdot r^2 = r^{3-2} s = rs$.
2. L'inverso di $r^2$ è $r^4$, poiché $r^2 r^4 = r^6 = e$. L'elemento $r^2 s$ è una riflessione, quindi è il proprio inverso: $(r^2 s)(r^2 s) = r^0 = e$.
3. $e$ e $r^2$. Una rotazione $r^a$ commuta con $s$ solo quando $r^a s = s r^a = r^{-a} s$, cioè quando $2a \equiv 0 \pmod 4$. Una riflessione $r^a s$ non commuta con $r$, poiché $r \cdot r^a s = r^{a+1} s$ e $r^a s \cdot r = r^{a-1} s$.
:::

::: answer chk:grp-permutations
1. Da destra a sinistra: $1 \mapsto 1 \mapsto 2$, $2 \mapsto 2 \mapsto 3$, $3 \mapsto 4 \mapsto 4$, $4 \mapsto 3 \mapsto 1$. Quindi $(1\ 2\ 3)(3\ 4) = (1\ 2\ 3\ 4)$.
2. Inverti ogni ciclo: $(1\ 5\ 3)(2\ 4)$.
3. Il programma esegue prima $(1\ 2)$ e poi $(2\ 3)$, che nel nostro ordine è $(2\ 3)(1\ 2)$. Manda $1 \mapsto 2 \mapsto 3$, $3 \mapsto 3 \mapsto 2$ e $2 \mapsto 1 \mapsto 1$, quindi è $(1\ 3\ 2)$.
:::

::: answer chk:grp-order
1. $3$ ha ordine $10/\gcd(10, 3) = 10$ e $4$ ha ordine $10/\gcd(10, 4) = 5$.
2. $\operatorname{lcm}(4, 2) = 4$.
3. $g^4$ ha ordine $10/\gcd(10, 4) = 5$ e $g^5$ ha ordine $10/\gcd(10, 5) = 2$.
:::

::: answer chk:grp-isomorphic
1. $0 \mapsto e$ e $1 \mapsto s$. La regola $1 + 1 = 0$ diventa $s s = e$.
2. Sì. Le potenze di $3$ modulo 7 sono $3, 2, 6, 4, 5, 1$, quindi $3$ ha ordine 6. L'applicazione $k \mapsto 3^k \bmod 7$ è un isomorfismo da $\mathbb{Z}/6$ a $U(7)$.
3. No a entrambe. $\mathbb{Z}/8$ e $U(15)$ sono abeliani, mentre $D_4$ non lo è (@prop:grp-isomorphism-invariants).
:::

## Esercizi

::: solution exr:grp-fill-tables
1. La riga di $a$ è l'elenco $a, a + 1, a + 2$ modulo 3. Gli inversi sono $0 \mapsto 0$, $1 \mapsto 2$, $2 \mapsto 1$.
2. I prodotti sono $3 \cdot 3 = 9$, $3 \cdot 7 = 1$, $3 \cdot 9 = 7$, $7 \cdot 7 = 9$, $7 \cdot 9 = 3$, $9 \cdot 9 = 1$ modulo 10, e $1$ per qualsiasi elemento dà quell'elemento. Gli inversi sono $1 \mapsto 1$, $3 \mapsto 7$, $7 \mapsto 3$, $9 \mapsto 9$.
3. I prodotti sono $i^2 = (-i)^2 = -1$, $i(-i) = 1$, $(-1)^2 = 1$, $(-1)i = -i$ e $(-1)(-i) = i$. Gli inversi sono $1 \mapsto 1$, $-1 \mapsto -1$, $i \mapsto -i$, $-i \mapsto i$.
:::

::: solution exr:grp-test-axioms
1. Non è un gruppo: la sottrazione non è associativa, poiché $(1 - 2) - 3 = -4$ e $1 - (2 - 3) = 2$.
2. È un gruppo, con elemento neutro $1$ e inverso $1/x$.
3. Non è un gruppo: $1 + 1 = 2$ non è dispari, quindi l'insieme non è chiuso.
4. Non è un gruppo: $0$ e $2$ non hanno inverso, poiché $0 \cdot x$ e $2 \cdot x$ sono pari modulo 4.
5. È un gruppo. Nota che $a * b = (1 + a)(1 + b) - 1$. Se $a \neq -1$ e $b \neq -1$, allora $(1 + a)(1 + b) \neq 0$, quindi l'insieme è chiuso. L'applicazione $a \mapsto 1 + a$ trasforma $*$ nel prodotto dei reali non nulli, quindi $*$ è associativa, $0$ è l'elemento neutro e l'inverso di $a$ è $1/(1 + a) - 1 = -a/(1 + a)$.
:::

::: solution exr:grp-orders-small
1. Per la @prop:grp-order-of-power, $k$ ha ordine $8/\gcd(8, k)$: $0$ ha ordine 1, $4$ ha ordine 2, $2$ e $6$ hanno ordine 4, e $1, 3, 5, 7$ hanno ordine 8.
2. $1$ ha ordine 1 e $9$ ha ordine 2. Le potenze di $3$ sono $3, 9, 7, 1$ e le potenze di $7$ sono $7, 9, 3, 1$, quindi entrambi hanno ordine 4. Le potenze di $3$ danno tutti gli elementi di $U(10)$.
:::

::: solution exr:grp-permutation-products
$\sigma\tau = (1\ 2\ 4\ 3)$: $1 \mapsto 1 \mapsto 2$, $2 \mapsto 4 \mapsto 4$, $4 \mapsto 2 \mapsto 3$, $3 \mapsto 3 \mapsto 1$. Allo stesso modo $\tau\sigma = (1\ 4\ 2\ 3)$, quindi $\sigma\tau \neq \tau\sigma$. Inoltre $\sigma^{-1} = (1\ 3\ 2)$ e $(\sigma\tau)^{-1} = (1\ 3\ 4\ 2)$. Infine $\tau^{-1}\sigma^{-1} = (2\ 4)(1\ 3\ 2)$ manda $1 \mapsto 3 \mapsto 3$, $3 \mapsto 2 \mapsto 4$, $4 \mapsto 4 \mapsto 2$ e $2 \mapsto 1 \mapsto 1$, che è $(1\ 3\ 4\ 2)$.
:::

::: solution exr:grp-roots-of-unity
1. $\zeta^0 = 1$, $\zeta = \tfrac12 + \tfrac{\sqrt3}{2} i$, $\zeta^2 = -\tfrac12 + \tfrac{\sqrt3}{2} i$, $\zeta^3 = -1$, $\zeta^4 = -\tfrac12 - \tfrac{\sqrt3}{2} i$, $\zeta^5 = \tfrac12 - \tfrac{\sqrt3}{2} i$.
2. $\zeta$ ha ordine 6, quindi $\zeta^k$ ha ordine $6/\gcd(6, k)$: $\zeta$ e $\zeta^5$ hanno ordine 6, $\zeta^2$ e $\zeta^4$ hanno ordine 3, $\zeta^3$ ha ordine 2 e $1$ ha ordine 1.
3. I prodotti sono $\zeta^2 \zeta^2 = \zeta^4$, $\zeta^2 \zeta^4 = \zeta^6 = 1$ e $\zeta^4 \zeta^4 = \zeta^8 = \zeta^2$, quindi l'insieme è chiuso. Contiene $1$, e $\zeta^2$ e $\zeta^4$ sono inversi l'uno dell'altro. L'associatività vale in $\mathbb{C}$.
:::

::: solution exr:grp-table-d4
L'elemento nella riga di $x$ e nella colonna di $y$ è $xy$.

| | $e$ | $r$ | $r^2$ | $r^3$ | $s$ | $rs$ | $r^2 s$ | $r^3 s$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $e$ | $e$ | $r$ | $r^2$ | $r^3$ | $s$ | $rs$ | $r^2 s$ | $r^3 s$ |
| $r$ | $r$ | $r^2$ | $r^3$ | $e$ | $rs$ | $r^2 s$ | $r^3 s$ | $s$ |
| $r^2$ | $r^2$ | $r^3$ | $e$ | $r$ | $r^2 s$ | $r^3 s$ | $s$ | $rs$ |
| $r^3$ | $r^3$ | $e$ | $r$ | $r^2$ | $r^3 s$ | $s$ | $rs$ | $r^2 s$ |
| $s$ | $s$ | $r^3 s$ | $r^2 s$ | $rs$ | $e$ | $r^3$ | $r^2$ | $r$ |
| $rs$ | $rs$ | $s$ | $r^3 s$ | $r^2 s$ | $r$ | $e$ | $r^3$ | $r^2$ |
| $r^2 s$ | $r^2 s$ | $rs$ | $s$ | $r^3 s$ | $r^2$ | $r$ | $e$ | $r^3$ |
| $r^3 s$ | $r^3 s$ | $r^2 s$ | $rs$ | $s$ | $r^3$ | $r^2$ | $r$ | $e$ |

L'identità ha ordine 1, $r$ e $r^3$ hanno ordine 4, e $r^2$ e le quattro riflessioni hanno ordine 2.
:::

::: solution exr:grp-order-of-power
1. Per la @prop:grp-order-of-power: $g^4$ ha ordine $18/2 = 9$, $g^6$ ha ordine $18/6 = 3$, $g^9$ ha ordine $18/9 = 2$ e $g^{10}$ ha ordine $18/2 = 9$.
2. $(g^{-1})^n = (g^n)^{-1}$ per la @prop:grp-exponent-laws, e questo è $e$ esattamente quando $g^n = e$. Quindi gli stessi esponenti $n$ funzionano per $g$ e per $g^{-1}$, e il più piccolo è lo stesso.
3. $(hgh^{-1})^n = h g^n h^{-1}$, poiché i fattori interni $h^{-1} h$ si annullano. E $h g^n h^{-1} = e$ esattamente quando $g^n = h^{-1} e h = e$.
:::

::: solution exr:grp-exponent-two
Ogni elemento è il proprio inverso, quindi $ab = (ab)^{-1} = b^{-1} a^{-1} = ba$ per la @prop:grp-inverse-of-product. Il gruppo di Klein $V_4$ è un esempio.
:::

::: solution exr:grp-square-of-product
Se $G$ è abeliano, allora $(ab)^2 = abab = aabb = a^2 b^2$. Viceversa, se $abab = aabb$, cancella $a$ a sinistra e $b$ a destra (@prop:grp-cancellation). Questo dà $ba = ab$.
:::

::: solution exr:grp-units-isomorphic
1. $3$ ha ordine 4 in $U(10)$ (@exr:grp-orders-small). Quindi $k \mapsto 3^k \bmod 10$ è una biiezione da $\mathbb{Z}/4$ a $U(10)$, e $3^{a+b} = 3^a 3^b$.
2. In entrambi i gruppi ogni elemento diverso da $1$ ha ordine 2, e il prodotto di due elementi diversi da $1$ è il terzo. Quindi qualsiasi biiezione che manda $1$ in $1$ è un isomorfismo, per esempio $1 \mapsto 1$, $3 \mapsto 5$, $5 \mapsto 7$, $7 \mapsto 11$. Verifica un prodotto: $3 \cdot 5 = 15 = 7$ modulo 8, e $5 \cdot 7 = 35 = 11$ modulo 12.
3. $\mathbb{Z}/8$ ha un elemento di ordine 8. In $U(16)$ gli elementi $7, 9, 15$ hanno ordine 2, e $3, 5, 11, 13$ hanno ordine 4: per esempio $3^2 = 9$ e $3^4 = 81 = 1$. Quindi $U(16)$ non ha elementi di ordine 8 (@prop:grp-isomorphism-invariants).
:::

::: solution exr:grp-dihedral-reflections
1. Per l'@eq:grp-dihedral-products, $(r^k s)(r^k s) = r^{k-k} = e$, e $r^k s \neq e$.
2. Questa è l'ultima regola dell'@eq:grp-dihedral-products. Segue da $s r^b s = r^{-b}$, che è $srs = r^{-1}$ applicato $b$ volte.
3. $(rs)s = r$, quindi $r$ è un prodotto delle due riflessioni. Allora anche ogni $r^k$ e ogni $r^k s$ lo è.
:::

::: solution exr:grp-closure-compute
1. Il programma trova 24 elementi, quindi tutto $S_4$. Ci sono 1 di ordine 1, 9 di ordine 2, 8 di ordine 3 e 6 di ordine 4.
2. Trova 8 elementi: 1 di ordine 1, 5 di ordine 2 e 2 di ordine 4. La permutazione $(1\ 3)$ è la riflessione del quadrato rispetto alla diagonale per le posizioni 2 e 4, quindi il gruppo è $D_4$.
3. Trova 12 elementi: 1 di ordine 1, 3 di ordine 2 e 8 di ordine 3. Il Capitolo 2 incontra di nuovo questo gruppo come gruppo delle rotazioni di un tetraedro.

Un breve programma in Go:

```text
r := perm.MustParse("(1 2 3 4)", 4)
t := perm.MustParse("(1 2)", 4)
g := cayley.Closure(perm.Identity(4), []perm.Perm{r, t}, perm.Mul, perm.Perm.Key)
fmt.Println(g.Order(), g.OrderProfile())
```
:::

::: solution exr:grp-cancellation-group
1. Fissa $a$ in $G$. L'applicazione $x \mapsto xa$ è iniettiva per la legge di cancellazione a destra, quindi è suriettiva, poiché $G$ è finito. Allo stesso modo $x \mapsto ax$ è suriettiva. Scegli $e$ tale che $ae = a$. Per ogni $b$, scrivi $b = ya$; allora $be = yae = ya = b$, quindi $e$ è un elemento neutro a destra. Allora $ee = e$, e $b(eb) = (be)b = bb$, quindi $eb = b$ per la cancellazione a sinistra. Per gli inversi, scegli $c$ tale che $bc = e$. Allora $(cb)c = c(bc) = c = ec$, e la cancellazione a destra dà $cb = e$.
2. Gli interi positivi con l'addizione soddisfano l'associatività ed entrambe le leggi di cancellazione, ma non hanno un elemento neutro. Gli interi $n \geq 0$ hanno l'elemento neutro $0$, ma $1$ non ha inverso.
:::

::: solution exr:grp-cube-rotations
1. Una rotazione può portare una data faccia in una delle sei facce e poi ruotarla attorno all'asse di quella faccia in quattro modi. Queste $6 \cdot 4 = 24$ posizioni sono tutte distinte, e ciascuna deriva da una rotazione.
2. Facce: 3 assi, ciascuno con rotazioni di $90$ e $270$ gradi (6 rotazioni di ordine 4) e di $180$ gradi (3 di ordine 2). Vertici: 4 assi, ciascuno con rotazioni di $120$ e $240$ gradi (8 di ordine 3). Spigoli: 6 assi, ciascuno con una rotazione di $180$ gradi (6 di ordine 2). Con l'identità, $1 + 6 + 3 + 8 + 6 = 24$.
3. Il cubo ha 1, 9, 8 e 6 elementi di ordine 1, 2, 3 e 4, gli stessi numeri di $S_4$. Gli invarianti della @prop:grp-isomorphism-invariants coincidono. Questo non dimostra che i gruppi siano isomorfi. In realtà lo sono: ogni rotazione permuta le quattro diagonali principali del cubo, e questa applicazione è un isomorfismo, che non dimostriamo qui.
:::

::: solution exr:grp-bracketings
1. Quando metti le parentesi in $a_1 a_2 \cdots a_n$ l'ultimo prodotto suddivide i fattori in $a_1 \cdots a_k$ e $a_{k+1} \cdots a_n$ per un $k$ con $1 \leq k \leq n - 1$. Le due parti possono avere le parentesi in $b_k$ e $b_{n-k}$ modi, indipendentemente.
2. $b_3 = 2$ e $b_4 = 5$, quindi $b_5 = 5 + 2 + 2 + 5 = 14$ e $b_6 = 14 + 5 + 4 + 5 + 14 = 42$. Questi sono i numeri di Catalan.
:::

::: solution exr:grp-gl2-f2
1. La prima colonna può essere uno qualsiasi dei tre vettori non nulli. La seconda colonna non deve essere un multiplo della prima, quindi è uno dei $4 - 2 = 2$ vettori esterni a $\{0, \text{prima colonna}\}$. Questo dà $3 \cdot 2 = 6$ matrici invertibili. Sono
$$ \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} . $$
2. Una matrice invertibile $A$ manda vettori non nulli in vettori non nulli, in modo iniettivo, quindi permuta i tre vettori non nulli. Chiama questa permutazione $\varphi(A)$. Poiché $(AB)v = A(Bv)$, $\varphi(AB) = \varphi(A)\varphi(B)$. Se $\varphi(A)$ è l'identità, allora $A$ fissa $(1, 0)$ e $(0, 1)$, quindi $A = I$. Perciò $\varphi$ è iniettiva. Entrambi i gruppi hanno sei elementi, quindi $\varphi$ è una biiezione e un isomorfismo.
:::

::: solution exr:grp-cayley-1854
1. Supponiamo che $g$ abbia ordine 3 e sia $h$ il quarto elemento. Allora $gh$ non è $e$, $g$, $g^2$ né $h$: queste darebbero $h = g^2$, $h = e$, $h = g$ oppure $g = e$. Ciò è impossibile. Quindi ogni elemento diverso da $e$ ha ordine 2 o 4. Se uno ha ordine 4, le sue potenze riempiono $G$ e $G \cong \mathbb{Z}/4$. Altrimenti $g^2 = e$ per ogni $g$. Allora per due elementi $a \neq b$ diversi da $e$, $ab$ non è $e$, $a$ né $b$, quindi è il terzo. Questa è la tabella di $V_4$.
2. Se $g$ ha ordine 5 e $h$ è il sesto elemento, allora $gh$ è $h$ o una potenza di $g$, ed entrambi i casi sono impossibili. Se $g$ ha ordine 4, con gli altri due elementi $h$ e $k$, allora $gh = k$ e $g^2 h$ non è una potenza di $g$, non è $h$ e non è $k = gh$. Quindi gli ordini sono 1, 2, 3 o 6. Se tutti gli elementi diversi da $e$ avessero ordine 2, allora $G$ sarebbe abeliano per l'@exr:grp-exponent-two. Per $a \neq b$ diversi da $e$, l'insieme $\{e, a, b, ab\}$ sarebbe chiuso, e per $c$ fuori da questo insieme, $\{c, ca, cb, cab\}$ darebbe altri quattro elementi. In tutto sarebbero 8, troppi.
3. Se $G$ ha un elemento di ordine 6, allora $G \cong \mathbb{Z}/6$. Altrimenti prendi $a$ di ordine 3 e $b \notin \{e, a, a^2\}$. Per la cancellazione, $b$, $ab$ e $a^2 b$ sono distinti e non sono potenze di $a$, quindi sono gli altri tre elementi. Ora $b^2$ non è $b$, $ab$ o $a^2 b$, altrimenti $b$ sarebbe una potenza di $a$. Se $b^2 = a$ o $b^2 = a^2$, allora $b$ ha ordine 6. Quindi $b^2 = e$. Allo stesso modo $ba$ è $ab$ o $a^2 b$. Se $ba = ab$, allora $ab$ ha ordine 6. Se $ba = a^2 b$, la tabella è quella di $S_3$ con $a = (1\ 2\ 3)$ e $b = (1\ 2)$, poiché $(1\ 2)(1\ 2\ 3) = (1\ 3\ 2)(1\ 2)$. Cayley elenca le due tabelle di ordine 6 in [@cayley1854].
:::
