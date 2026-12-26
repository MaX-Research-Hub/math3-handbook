---
title: Soluzioni
source: content/A5-galois-theory/05-finite-fields/solutions.md
source_hash: "013f6915"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ffld-order
1. Nessun campo ha 15 elementi, poiché 15 non è una potenza di un primo. Esistono campi con $25 = 5^2$ e $27 = 3^3$ elementi, come mostra la @sec:ffld-exist.
2. Con la tabella dell'@ex:ffld-f8, $(\alpha^2 + \alpha)(\alpha^2 + \alpha + 1) = \alpha^4\alpha^5 = \alpha^9 = \alpha^2$. Inoltre $\alpha^2 + 1 = \alpha^6$, quindi il suo inverso è $\alpha^{-6} = \alpha$. Infatti $\alpha(\alpha^2 + 1) = \alpha^3 + \alpha = 1$.
3. Su $\mathbb{F}_5$, $2^2 = 4 = -1$, quindi $x^2 + 1 = (x - 2)(x - 3)$. Il quoziente ha divisori dello zero: le classi di $x - 2$ e $x - 3$ sono non nulle e il loro prodotto è 0.
:::

::: answer chk:ffld-exist
1. Poiché $\alpha^2 = \alpha + 1$, $(x + \alpha)(x + \alpha + 1) = x^2 + x + \alpha^2 + \alpha = x^2 + x + 1$. Allora $x(x + 1)(x^2 + x + 1) = x(x^3 + 1) = x^4 + x$, e $x^4 + x = x^4 - x$ in caratteristica 2.
2. La derivata di $x^q - x$ è $qx^{q-1} - 1 = -1$, che non ha radici, quindi non ci sono radici multiple. Ma $x^q - 1 = (x - 1)^q$ per l'applicazione di Frobenius, quindi 1 è una radice di molteplicità $q$.
3. Gli elementi di un sottocampo con 4 elementi soddisfano $a^4 = a$, e gli elementi del campo grande soddisfano $a^8 = a$. Allora $a^8 = (a^4)^2 = a^2$, quindi $a^2 = a$ e $a \in \{0, 1\}$. Restano 2 elementi, non 4. (La legge della torre dà lo stesso risultato: $[\mathbb{F}_8 : \mathbb{F}_2] = 3$ non è un multiplo di 2.)
:::

::: answer chk:ffld-cyclic
1. Ci sono $\varphi(8) = 4$ generatori. Con $g = 1 + i$ sono $g, g^3, g^5, g^7$, cioè $1 + i$, $1 + 2i$, $2 + 2i$, $2 + i$.
2. La tabella dà $\alpha^3 + \alpha^2 + 1 = \alpha^{13}$, quindi l'indice è 13. Inoltre $\alpha^3 + 1 = \alpha^{14}$, quindi il suo inverso è $\alpha^{-14} = \alpha$. Verifica: $\alpha(\alpha^3 + 1) = \alpha^4 + \alpha = 1$.
3. No. $\alpha^6$ ha ordine $15/\gcd(6, 15) = 5$.
:::

::: answer chk:ffld-subfields
1. I divisori di 6 sono 1, 2, 3, 6, quindi i sottocampi sono $\mathbb{F}_3$, $\mathbb{F}_9$, $\mathbb{F}_{27}$ e $\mathbb{F}_{729}$. Il reticolo è un rombo: $\mathbb{F}_9$ e $\mathbb{F}_{27}$ si trovano tra il minimo e il massimo, e nessuno contiene l'altro.
2. $\mathbb{F}_8 \subset \mathbb{F}_{64}$, poiché 3 divide 6, quindi l'intersezione è $\mathbb{F}_8$. Il composto di $\mathbb{F}_4$ e $\mathbb{F}_8$ ha $2^c$ elementi con $2 \mid c$ e $3 \mid c$, e $\mathbb{F}_{64}$ contiene entrambi, quindi è $\mathbb{F}_{64}$.
3. Dalla tabella, $\alpha^{10} = \alpha^2 + \alpha + 1$ e $\alpha^5 = \alpha^2 + \alpha$. Quindi $\alpha^5 + \alpha^{10} = 1$ e $\alpha^5\alpha^{10} = \alpha^{15} = 1$. Sono la somma e il prodotto delle radici di $x^2 + x + 1$, e $\alpha^5$ è una radice.
:::

::: answer chk:ffld-frobenius
1. Le orbite sono $\{0\}$, $\{1\}$, $\{\alpha, \alpha^2, \alpha^4\}$ e $\{\alpha^3, \alpha^6, \alpha^5\}$, poiché $\alpha^{12} = \alpha^5$. I polinomi minimi sono $x$, $x + 1$, $x^3 + x + 1$ e $x^3 + x^2 + 1$. Il loro prodotto è $x^8 - x$.
2. $\operatorname{Fr}$ fissa esattamente le radici di $x^3 - x$, che sono $0, 1, 2$. Poiché $\operatorname{Fr}(1 + i) = 1 + i^3 = 1 - i$, il polinomio minimo è $(x - 1 - i)(x - 1 + i) = x^2 - 2x + 2 = x^2 + x + 2$.
3. $\operatorname{Fr}$ ha ordine 4 su $\mathbb{F}_{81}$. I punti fissi di $\operatorname{Fr}^2$ sono le radici di $x^9 - x$, il sottocampo $\mathbb{F}_9$.
:::

::: answer chk:ffld-irreducible
1. $N_2(6) = (2^6 - 2^3 - 2^2 + 2)/6 = 54/6 = 9$ e $N_3(4) = (3^4 - 3^2)/4 = 72/4 = 18$.
2. I fattori di grado 3 sono $x^3 + x + 1$ e $x^3 + x^2 + 1$. Di grado 1, 2, 3, 6 ci sono rispettivamente 2, 1, 2, 9 fattori, e $2 \cdot 1 + 1 \cdot 2 + 2 \cdot 3 + 9 \cdot 6 = 64$.
3. Ogni divisore proprio $m$ di $n$ divide $n/\ell$ per un qualche primo $\ell$ che divide $n$. Un fattore di grado $m$ divide allora anche $x^{p^{n/\ell}} - x$, quindi il massimo comune divisore con $x^{p^{n/\ell}} - x$ lo rileva già.
:::

::: answer chk:ffld-lfsr
1. Gli stati sono $1000, 0100, 0010, 0001, 1100, 0110$. L'ultimo è $x + x^2$, che è $x^5$ modulo $x^4 + x + 1$.
2. $x^3 + x + 1$ è irriducibile e $x$ genera $\mathbb{F}_8^\times$, quindi il periodo è 7. Inoltre $x^3 + x^2 + x + 1 = (x + 1)^3$, e $x^4 + 1 = (x + 1)^4$ è il primo $x^k + 1$ che divide, quindi il periodo è 4.
3. $\texttt{80} = x^7$, e $x \cdot x^7 = x^8 = x^4 + x^3 + x + 1$, il byte $\texttt{1B}$. Inoltre $\texttt{03} \cdot \texttt{03} = (x + 1)^2 = x^2 + 1$, il byte $\texttt{05}$.
:::

## Esercizi

::: solution exr:ffld-f8-inverse
$\alpha^2 + \alpha + 1 = \alpha^5$, quindi il suo inverso è $\alpha^2$. Poiché $100 = 14 \cdot 7 + 2$, $\alpha^{100} = \alpha^2$. Per la radice quadrata, $b = \alpha^k$ richiede $2k \equiv 1 \pmod 7$, quindi $k = 4$ e $b = \alpha^4 = \alpha^2 + \alpha$. Verifica: $(\alpha^2 + \alpha)^2 = \alpha^4 + \alpha^2 = \alpha$. C'è una sola radice quadrata, poiché l'elevamento al quadrato è l'applicazione di Frobenius ed è iniettiva.
:::

::: solution exr:ffld-f13-generator
Qui $q - 1 = 12 = 2^2 \cdot 3$. Per la @prop:ffld-generators basta verificare $2^6 = 64 = 12 \neq 1$ e $2^4 = 16 = 3 \neq 1$, quindi 2 è un generatore. Ma $3^3 = 27 = 1$, quindi 3 ha ordine 3. I generatori sono $2^k$ con $\gcd(k, 12) = 1$: $2^1 = 2$, $2^5 = 6$, $2^7 = 11$ e $2^{11} = 7$.
:::

::: solution exr:ffld-f64-subfields
I sottocampi di $\mathbb{F}_{64}$ sono $\mathbb{F}_2, \mathbb{F}_4, \mathbb{F}_8, \mathbb{F}_{64}$, che formano un rombo nella @fig:ffld-lattices. I sottocampi di $\mathbb{F}_{4096}$ sono $\mathbb{F}_{2^m}$ per $m = 1, 2, 3, 4, 6, 12$, con inclusioni $1 \to 2 \to 4 \to 12$, $1 \to 3 \to 6 \to 12$ e $2 \to 6$. Un elemento di ordine $d$ appartiene a $\mathbb{F}_{2^m}$ esattamente quando $d$ divide $2^m - 1$. Poiché $7 \mid 2^m - 1$ esattamente quando $3 \mid m$, gli elementi di ordine 7 appartengono a $\mathbb{F}_8$ e $\mathbb{F}_{64}$. Poiché 2 ha ordine 6 modulo 9, gli elementi di ordine 9 appartengono solo a $\mathbb{F}_{64}$.
:::

::: solution exr:ffld-frobenius-f27
I valori del polinomio in $0, 1, 2$ sono $-1, -1, 5 = 2$, quindi non c'è una radice, e un polinomio di terzo grado senza radici è irriducibile. Allora $\operatorname{Fr}(\beta) = \beta^3 = \beta + 1$ e $\operatorname{Fr}^2(\beta) = (\beta + 1)^3 = \beta^3 + 1 = \beta + 2$. La somma è $3\beta + 3 = 0$. Non è un caso: per la @prop:ffld-conjugates i tre sono le radici di $x^3 - x - 1$, e la loro somma è l'opposto del coefficiente di $x^2$.
:::

::: solution exr:ffld-f32-generators
Il gruppo $\mathbb{F}_{32}^\times$ ha ordine primo 31. L'ordine di un elemento divide 31, quindi ogni elemento diverso da 1 ha ordine 31. Ciò dà 30 generatori. Poiché 5 è primo, l'unico sottocampo proprio è $\mathbb{F}_2$. Quindi ciascuno dei 30 elementi fuori da $\mathbb{F}_2$ ha grado 5 su $\mathbb{F}_2$, e per la @prop:ffld-conjugates la sua orbita sotto $\operatorname{Fr}$ ha 5 elementi. I 30 elementi si suddividono in 6 orbite, una per ogni polinomio irriducibile di quinto grado, il che è coerente con $N_2(5) = (32 - 2)/5 = 6$. Per ciascuno di essi, la classe di $x$ in $\mathbb{F}_2[x]/(f) \cong \mathbb{F}_{32}$ non è 0 né 1, quindi è un generatore, e $f$ è primitivo. Il test `TestExercises` conta i 30 generatori.
:::

::: solution exr:ffld-discrete-log
I logaritmi sono $\operatorname{ind}_\alpha(\alpha^3 + \alpha + 1) = 7$, $\operatorname{ind}_\alpha(\alpha^3 + \alpha^2 + \alpha) = 11$ e $\operatorname{ind}_\alpha(\alpha^2 + 1) = 8$. Quindi il quoziente è $\alpha^{7 + 11 - 8} = \alpha^{10} = \alpha^2 + \alpha + 1$. Inoltre $\alpha^3 + \alpha = \alpha^9$, e $b = \alpha^k$ richiede $2k \equiv 9 \pmod{15}$, quindi $k = 12$ e $b = \alpha^3 + \alpha^2 + \alpha + 1$. Infine, $(\alpha^7)^j = \alpha^9$ richiede $7j \equiv 9 \pmod{15}$. Poiché $7 \cdot 13 = 91 \equiv 1$, $j = 9 \cdot 13 = 117 \equiv 12$. Verifica: $7 \cdot 12 = 84 \equiv 9 \pmod{15}$.
:::

::: solution exr:ffld-count-degree-six
Per la formula di Möbius, con $\mu(1) = 1$, $\mu(2) = \mu(3) = -1$, $\mu(6) = 1$ e $\mu(4) = \mu(12) = 0$,
$$ N_3(6) = \frac{3^6 - 3^3 - 3^2 + 3}{6} = \frac{696}{6} = 116 , \qquad N_2(12) = \frac{2^{12} - 2^6 - 2^4 + 2^2}{12} = \frac{4020}{12} = 335 . $$
I termini con $d = 4$ e $d = 12$ nella seconda somma si annullano, poiché $\mu(4) = \mu(12) = 0$. Avrebbero contenuto $2^3$ e $2^1$.
:::

::: solution exr:ffld-sum-two-squares
Se $q$ è pari, l'applicazione di Frobenius $a \mapsto a^2$ è suriettiva, quindi $c = b^2 + 0^2$ per un certo $b$. Se $q$ è dispari, allora $a^2 = b^2$ esattamente quando $b = \pm a$, e $a \neq -a$ per $a \neq 0$. Quindi l'insieme $S$ dei quadrati, incluso 0, ha $1 + (q - 1)/2 = (q + 1)/2$ elementi. L'insieme $c - S = \{c - b^2\}$ ha anch'esso $(q + 1)/2$ elementi. Insieme hanno $q + 1 > q$ elementi, quindi si intersecano: $a^2 = c - b^2$ per certi $a, b$. Il test `TestExercises` verifica ogni elemento di $\mathbb{F}_9$.
:::

::: solution exr:ffld-x4-plus-1
Per $p = 2$, $x^4 + 1 = (x + 1)^4$. Sia $p$ dispari. Allora $p^2 - 1 = (p - 1)(p + 1)$ è il prodotto di due numeri pari consecutivi, uno dei quali divisibile per 4, quindi $8 \mid p^2 - 1$. Il gruppo ciclico $\mathbb{F}_{p^2}^\times$ ha allora un elemento $\zeta$ di ordine 8. La sua potenza $\zeta^4$ ha ordine 2, e $-1$ è l'unico elemento di ordine 2, quindi $\zeta^4 = -1$. Quindi $\zeta$ è una radice di $x^4 + 1$ che appartiene a $\mathbb{F}_{p^2}$, e il suo polinomio minimo su $\mathbb{F}_p$ ha grado 1 o 2. È un fattore proprio di $x^4 + 1$. Il test `TestExercises` conferma ciò per $p \leq 23$.
:::

::: solution exr:ffld-lfsr-cycles
Il passo è $(s_0, s_1, s_2, s_3) \mapsto (s_3, s_0 + s_3, s_1 + s_3, s_2 + s_3)$. Da $1000$ gli stati sono $1000, 0100, 0010, 0001, 1111$, e poi di nuovo $1000$. Quindi il periodo è 5, poiché $x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$. Il polinomio è irriducibile, quindi per la @prop:ffld-lfsr-period ogni stato non nullo ha periodo 5. I quindici stati si suddividono in tre cicli. Il ciclo di $1100$ è $1100, 0110, 0011, 1110, 0111$, e il terzo ciclo è $1010, 0101, 1101, 1001, 1011$.
:::

::: solution exr:ffld-primitive-table
Il test `TestPrimitiveTable` trova 1, 1, 2, 2, 6, 6, 18, 16 polinomi primitivi per $n = 1, \dots, 8$, su un totale di 2, 1, 2, 3, 6, 9, 18, 30 polinomi irriducibili. Questi numeri sono uguali a $\varphi(2^n - 1)/n$: per esempio $\varphi(255)/8 = 128/8 = 16$ e $\varphi(63)/6 = 36/6 = 6$. Il motivo: un generatore di $\mathbb{F}_{2^n}^\times$ non appartiene a nessun sottocampo proprio, quindi il suo polinomio minimo ha grado $n$ ed è primitivo. I suoi $n$ coniugati hanno lo stesso ordine, quindi a ogni polinomio primitivo corrispondono $n$ dei $\varphi(2^n - 1)$ generatori.
:::

::: solution exr:ffld-lean-generator
```lean
example : (3 : ZMod 7) ^ 6 = 1 ∧ (3 : ZMod 7) ^ 2 ≠ 1 ∧ (3 : ZMod 7) ^ 3 ≠ 1 := by
  decide
```
In `ZMod 7` le potenze sono $3^2 = 2$, $3^3 = 6$ e $3^6 = 1$, e `decide` le valuta. Qui $6 = 2 \cdot 3$, quindi $6/3 = 2$ e $6/2 = 3$ sono i due esponenti richiesti dal punto 3 della @prop:ffld-generators.
:::

::: solution exr:ffld-wilson
Sia $g$ un generatore. Il prodotto degli elementi non nulli è $g^{0 + 1 + \dots + (q-2)} = g^{(q-1)(q-2)/2}$. Se $q$ è dispari, $h = g^{(q-1)/2}$ ha $h^2 = 1$ e $h \neq 1$, quindi $h = -1$, e il prodotto è $h^{q-2} = -1$, poiché $q - 2$ è dispari. Se $q$ è pari, il prodotto è $(g^{q-1})^{(q-2)/2} = 1 = -1$. Per la somma, $0^k = 0$, e gli altri termini sono le potenze $(g^k)^j$ per $0 \leq j \leq q - 2$. Poiché $g^k \neq 1$, la somma geometrica è $\bigl((g^k)^{q-1} - 1\bigr)/(g^k - 1) = 0$.
:::

::: solution exr:ffld-euler-criterion
Sia $g$ un generatore e $a = g^j$. Se $j$ è pari, $a = (g^{j/2})^2$. Se $a = (g^i)^2$, allora $j \equiv 2i \pmod{q - 1}$, e $q - 1$ è pari, quindi $j$ è pari. Quindi $a$ è un quadrato esattamente quando $j$ è pari, il che vale per $(q - 1)/2$ degli esponenti $0 \leq j < q - 1$. Inoltre, $a^{(q-1)/2} = g^{j(q-1)/2}$ è 1 esattamente quando $q - 1$ divide $j(q-1)/2$, cioè quando $j$ è pari. Infine, $-1 = g^{(q-1)/2}$, come nell'@exr:ffld-wilson, quindi $-1$ è un quadrato esattamente quando $(q - 1)/2$ è pari, cioè quando $q \equiv 1 \pmod 4$.
:::

::: solution exr:ffld-intersection
Sia $d = \gcd(m, n)$. L'intersezione $E$ è un sottocampo di $\mathbb{F}_{p^m}$ e di $\mathbb{F}_{p^n}$. Per il @thm:ffld-subfields ha $p^k$ elementi con $k \mid m$ e $k \mid n$, quindi $k \mid d$. Viceversa, se $a^{p^d} = a$, applicando questa uguaglianza $m/d$ volte si ottiene $a^{p^m} = a$, e analogamente $a^{p^n} = a$. Quindi $\mathbb{F}_{p^d} = \{a : a^{p^d} = a\}$ sta in entrambi, e $E = \mathbb{F}_{p^d}$. Per il composto $C$, sia $p^c$ il suo numero di elementi. Il composto contiene $\mathbb{F}_{p^m}$ e $\mathbb{F}_{p^n}$ come sottocampi, quindi $m \mid c$ e $n \mid c$, e allora $e = \operatorname{lcm}(m, n)$ divide $c$. Poiché $e \mid N$, il sottocampo $\mathbb{F}_{p^e}$ esiste e contiene entrambi, per il ragionamento precedente. Quindi $C = \mathbb{F}_{p^e}$.
:::

::: solution exr:ffld-trace
Ogni applicazione $a \mapsto a^{q^i}$ è una potenza di $\operatorname{Fr}$, quindi è additiva. Per $c \in \mathbb{F}_q$, $(ca)^{q^i} = c^{q^i}a^{q^i} = ca^{q^i}$. Quindi $\operatorname{Tr}$ è $\mathbb{F}_q$-lineare. Inoltre,
$$ \operatorname{Tr}(a)^q = a^q + a^{q^2} + \dots + a^{q^n} = \operatorname{Tr}(a) , $$
poiché $a^{q^n} = a$. Quindi $\operatorname{Tr}(a)$ è una radice di $x^q - x$, e appartiene a $\mathbb{F}_q$. Infine, $\operatorname{Tr}(a)$ è un polinomio in $a$ di grado $q^{n-1}$, quindi ha al più $q^{n-1} < q^n$ radici. L'immagine è quindi un $\mathbb{F}_q$-sottospazio non nullo di $\mathbb{F}_q$, cioè tutto $\mathbb{F}_q$.
:::

::: solution exr:ffld-closure
Se $K$ è finito, $g = 1 + \prod_{a \in K}(x - a)$ ha grado $\lvert K\rvert \geq 2$ e $g(a) = 1$ per ogni $a \in K$. Quindi $K$ non è algebricamente chiuso.

Sia $f$ un polinomio non costante su $\Omega$. I suoi coefficienti appartengono a un qualche $\mathbb{F}_{Q}$ con $Q = p^{n!}$. Sia $g$ un fattore irriducibile di $f$ su $\mathbb{F}_Q$, di grado $d$. Nel campo $\mathbb{F}_Q[x]/(g)$, con $Q^d$ elementi, la classe di $x$ è una radice di $x^{Q^d} - x$ per la @prop:ffld-roots-xq. Quindi $g$ divide $x^{Q^d} - x$. Sia $m = n + d$. Il prodotto $(n + 1)(n + 2)\cdots(n + d)$ contiene un multiplo di $d$, quindi $n!\,d$ divide $m!$. Per il @thm:ffld-subfields, $\mathbb{F}_{p^{m!}}$ contiene $Q^d = p^{n!d}$ radici di $x^{Q^d} - x$, quindi questo polinomio si spezza lì. Il suo fattore $g$ ha allora una radice in $\mathbb{F}_{p^{m!}} \subset \Omega$, e lo stesso vale per $f$.
:::

::: solution exr:ffld-galois-imaginaries
Poiché $F$ è irriducibile, $\mathbb{F}_p[x]/(F)$ è un campo, e le espressioni sono i suoi elementi, ciascuno scritto una volta. Il suo gruppo degli elementi invertibili ha $N = p^\nu - 1$ elementi, quindi $a^N = 1$ per $a \neq 0$ per il teorema di Lagrange. Per ogni $d \mid N$, sia $\psi(d)$ il numero di elementi di ordine $d$. Se $\psi(d) > 0$, scegliamo $a$ di ordine $d$. Le sue potenze sono $d$ radici distinte di $x^d - 1$, che ha al più $d$ radici. Quindi ogni elemento di ordine $d$ è una potenza di $a$, e $\psi(d) = \varphi(d)$. Dunque $\psi(d) \leq \varphi(d)$ per ogni $d$. Il gruppo ciclico di ordine $N$ mostra che $\sum_{d \mid N}\varphi(d) = N$, e anche $\sum_{d \mid N}\psi(d) = N$. Quindi $\psi(d) = \varphi(d)$ per ogni $d$, e $\psi(N) = \varphi(N) \geq 1$.
:::

::: solution exr:ffld-moore
Il campo $K$ contiene $\mathbb{F}_p$, e ogni elemento non nullo è una potenza di $g$, quindi $K = \mathbb{F}_p(g)$. La valutazione in $g$ dà $\mathbb{F}_p[x]/(m) \cong \mathbb{F}_p(g) = K$, e $\deg m = n$. Poiché $g^{p^n} = g$, il polinomio $m$ divide $x^{p^n} - x$. In $K'$, la @prop:ffld-roots-xq dà $x^{p^n} - x = \prod_{b \in K'}(x - b)$. Per la fattorizzazione unica in $K'[x]$, il fattore monico $m$ è un prodotto di alcuni degli $x - b$, quindi ha una radice $b \in K'$. Allora $x \mapsto b$ definisce un omomorfismo di anelli $\mathbb{F}_p[x]/(m) \to K'$. È iniettivo, poiché il dominio è un campo, ed entrambi i campi hanno $p^n$ elementi. Quindi $K \cong \mathbb{F}_p[x]/(m) \cong K'$.
:::
