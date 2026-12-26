---
title: Soluzioni
source: content/A4-rings/02-quotient-rings/solutions.md
source_hash: "e3166513"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rquo-quotients
1. $100 = 14 \cdot 7 + 2$ e $45 = 6 \cdot 7 + 3$, quindi il prodotto è $\bar 2 \cdot \bar 3 = \bar 6$.
2. Con $\alpha^2 = -1$ e $\alpha^3 = -\alpha$, la classe è $-\alpha - 2 + 3 = 1 - \alpha$.
3. $(2 + i)^2 = 3 + 4i$, e il suo rappresentante è $0 + 1 \cdot i = i$.
4. Le classi $0 + 2\mathbb{Z}$ e $2 + 2\mathbb{Z}$ sono uguali. Con $b = \tfrac12$, la regola dà $0 + 2\mathbb{Z}$ per la prima e $1 + 2\mathbb{Z}$ per la seconda, e $1 \notin 2\mathbb{Z}$.
:::

::: answer chk:rquo-first
1. La valutazione in $0$ manda $\mathbb{Q}[x]$ su $\mathbb{Q}$, e il suo nucleo è $(x)$. Quindi $\mathbb{Q}[x]/(x) \cong \mathbb{Q}$.
2. Sì, poiché $2^2 = 4 \equiv -1 \pmod 5$, quindi la dimostrazione dell'@ex:rquo-gaussian-z5 funziona con $2$ al posto di $3$. Il nucleo è $(2 - i)$, poiché $a + bi = -b(2 - i) + (a + 2b)$ e $5 = (2 - i)(2 + i)$.
3. $x^2 - x = x(x - 1)$ si annulla in $0$ e in $1$.
:::

::: answer chk:rquo-correspondence
1. Un ideale $(\bar d)$ per ogni $d$ che divide 18: $d = 1, 2, 3, 6, 9, 18$, con $18, 9, 6, 3, 2, 1$ elementi.
2. $(\bar 6) = (\bar 2)$ in $\mathbb{Z}/20$, poiché $\gcd(6, 20) = 2$. Corrisponde a $2\mathbb{Z}$.
3. $(\mathbb{Z}/30)/(\bar 6) \cong \mathbb{Z}/6$.
4. Un intero $n = 3(c + di)$ richiede $d = 0$, quindi $S \cap I = 3\mathbb{Z}$. Inoltre $S + I = \{a + 3di\}$ è l'insieme dei $a + bi$ con $3 \mid b$.
:::

::: answer chk:rquo-prime-maximal
1. $(4)$ non è né primo né massimale, poiché $2 \cdot 2 \in (4)$. $(7)$ è primo e massimale. $(0)$ è primo ma non massimale.
2. $\mathbb{Q}[x]/(x) \cong \mathbb{Q}$ è un campo, quindi $(x)$ è massimale in $\mathbb{Q}[x]$. In $\mathbb{Z}[x]$ il quoziente è $\mathbb{Z}$, quindi $(x)$ non è massimale lì.
3. Per l'@exr:rquo-primes-zn, sono $(\bar 2)$ e $(\bar 3)$.
4. Sì. L'applicazione $f \mapsto \overline{f(0)}$ su $\mathbb{F}_3$ ha nucleo $(3, x)$, come nell'@ex:rquo-zx-chain.
:::

::: answer chk:rquo-zorn
1. $(2)$, $(3)$ e $(5)$, uno per ogni fattore primo di $60$. Sono tre.
2. Nella dimostrazione che $a - b \in U$: due elementi di $U$ devono appartenere a un ideale di $\mathcal{C}$.
3. No. Appartiene a $M_0$, e la funzione $f(t) = t$ è in $M_0$ ma non nell'ideale, poiché $f(1) = 1$. Quindi $M_0$ è un ideale massimale che lo contiene, e lo è anche $M_1$.
:::

::: answer chk:rquo-adjoin
1. I quadrati in $\mathbb{F}_7$ sono $0, 1, 2, 4$, quindi $x^2 + 1$ non ha radici ed è irriducibile. Come nell'@ex:rquo-two-steps, $\mathbb{Z}[i]/(7) \cong \mathbb{F}_7[x]/(x^2 + 1)$ è un campo.
2. $\alpha + 1 = \alpha^3$ e $\alpha^2 + \alpha = \alpha^4$, quindi il prodotto è $\alpha^7 = 1$.
3. $(3 + \sqrt 2)(3 - \sqrt 2) = 7$, quindi l'inverso è $(3 - \sqrt 2)/7$.
4. Il polinomio assume il valore 1 in $0$, $1$ e $2$, quindi è irriducibile, e il campo ha $3^3 = 27$ elementi.
:::

::: answer chk:rquo-linear
1. $T^2(x, y) = T(y, 2x) = (2x, 2y)$, quindi $T^2 = 2I$. Poiché $T$ non è un multiplo di $I$, $m_T = x^2 - 2$. È irriducibile su $\mathbb{Q}$, quindi $\mathbb{Q}[T] \cong \mathbb{Q}(\sqrt 2)$ è un campo.
2. No. $m_T = x(x - 1)$ non è irriducibile, e $T(T - I) = 0$ con $T \neq 0$ e $T \neq I$.
:::

## Esercizi

::: solution exr:rquo-tables-z2x
1. Riduci i coefficienti modulo 2 ed elimina i multipli di $x^2$: ogni classe contiene qualche $a + bx$ con $a, b \in \{0, 1\}$. Gli elementi di $(2, x^2)$ hanno coefficienti pari di $1$ e $x$, quindi queste quattro classi sono distinte.
2. La somma è l'addizione di $a$ e $b$ modulo 2, quindi ogni elemento è il proprio opposto. Per il prodotto, $\alpha^2 = 0$, $\alpha(1 + \alpha) = \alpha$ e $(1 + \alpha)^2 = 1 + 2\alpha + \alpha^2 = 1$. L'elemento $1$ è l'identità, e $0$ per qualsiasi cosa dà $0$.
3. Gli elementi invertibili sono $1$ e $1 + \alpha$. L'unico divisore dello zero è $\alpha$, poiché $\alpha \cdot \alpha = 0$. Gli elementi nilpotenti sono $0$ e $\alpha$.
4. A nessuno dei due. In $R$, $1 + 1 = 0$, ma non in $\mathbb{Z}/4$. Inoltre $R$ ha un elemento nilpotente non nullo, mentre un campo non ne ha.
:::

::: solution exr:rquo-x2-plus-1
- $\mathbb{R}[x]$: massimale, poiché il quoziente è $\mathbb{C}$ (@ex:rquo-complex).
- $\mathbb{C}[x]$: non massimale. $x^2 + 1 = (x - i)(x + i)$, e $(\alpha - i)(\alpha + i) = 0$.
- $\mathbb{F}_2[x]$: non massimale. $x^2 + 1 = (x + 1)^2$, e $\alpha + 1$ è un divisore dello zero (@ex:rquo-f2-not-field).
- $\mathbb{F}_3[x]$: massimale (@ex:rquo-f9).
- $\mathbb{F}_5[x]$: non massimale. $x^2 + 1 = (x - 2)(x + 2)$, e $(\alpha - 2)(\alpha + 2) = 0$.
:::

::: solution exr:rquo-order-zi-3
L'ideale $(n)$ è l'insieme dei $n(c + di) = nc + ndi$. Quindi $a + bi$ e $a' + b'i$ stanno nella stessa classe esattamente quando $n$ divide sia $a - a'$ sia $b - b'$. Sostituisci $a$ e $b$ con i loro resti della divisione per $n$: si ottiene un rappresentante con $0 \leq a, b \leq n - 1$, e due tali rappresentanti nella stessa classe sono uguali. Sono $n \cdot n$ in totale. Per $n = 3$ sono i nove punti della tessera ombreggiata.
:::

::: solution exr:rquo-zx-mod-x
1. La valutazione in $a$ manda $\mathbb{Z}[x]$ su $\mathbb{Z}$. Poiché $x - a$ è monico, la divisione funziona su $\mathbb{Z}$: $f = q \cdot (x - a) + f(a)$. Quindi $f(a) = 0$ esattamente quando $f \in (x - a)$, e il primo teorema di isomorfismo dà $\mathbb{Z}[x]/(x - a) \cong \mathbb{Z}$.
2. La classe $\alpha$ di $x$ non è zero, ma $\alpha^2 = 0$. Le classi sono $a + b\alpha$ con $a, b \in \mathbb{Z}$, e $(a + b\alpha)^k = a^k + k a^{k-1} b \alpha$. Quindi $a + b\alpha$ è nilpotente esattamente quando $a = 0$. Gli elementi nilpotenti sono i $b\alpha$.
3. No. $x^2 - x = x(x - 1)$, quindi $\alpha(\alpha - 1) = 0$, e nessuno dei due fattori è zero, poiché $x^2 - x$ non divide un polinomio non nullo di grado 1.
:::

::: solution exr:rquo-primes-zn
Per il @thm:rquo-correspondence, gli ideali di $\mathbb{Z}/n$ sono i $(\bar d)$ con $d \mid n$, $d \geq 1$. Per la @prop:rquo-third-isomorphism, $(\mathbb{Z}/n)/(\bar d) \cong \mathbb{Z}/d$. Per il @thm:rquo-prime-maximal, $(\bar d)$ è primo esattamente quando $\mathbb{Z}/d$ è un dominio d'integrità, e massimale esattamente quando $\mathbb{Z}/d$ è un campo. Per il @cor:rquo-zn-field, entrambe le condizioni si verificano esattamente quando $d$ è primo. Per $n = 60$ gli ideali primi sono $(\bar 2)$, $(\bar 3)$ e $(\bar 5)$.
:::

::: solution exr:rquo-zi-mod-1-plus-i
In $\mathbb{F}_2$ si ha $1^2 = 1 = -1$, quindi $\bar 1$ ha il ruolo di $i$. Le somme sono chiare. Per i prodotti, $\varphi$ di $(a + bi)(c + di)$ è $\overline{ac - bd + ad + bc}$, e $(a + b)(c + d) = ac + ad + bc + bd$. I due differiscono di $2bd$, che è pari. L'applicazione è suriettiva, poiché $\varphi(1) = \bar 1$.

Il nucleo contiene $1 + i$. Viceversa, sia $a + b$ pari. Allora $a - b$ è anch'esso pari, diciamo $2k$, e
$$ a + bi = b(1 + i) + (a - b) = b(1 + i) + (1 + i)(1 - i)k . $$
Quindi il nucleo è $(1 + i)$ e $\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$. Poiché $\mathbb{F}_2$ è un campo, $(1 + i)$ è massimale.
:::

::: solution exr:rquo-build-f8
1. Il polinomio $x^3 + x^2 + 1$ assume il valore 1 in $0$ e in $1$, e ha grado 3, quindi è irriducibile. Per il @thm:rquo-adjoin-root, $K$ è un campo con $2^3 = 8$ elementi.
2. Con $\beta^3 = \beta^2 + 1$: $\beta^0 = 1$, $\beta$, $\beta^2$, $\beta^3 = \beta^2 + 1$, $\beta^4 = \beta^2 + \beta + 1$, $\beta^5 = \beta + 1$, $\beta^6 = \beta^2 + \beta$, e $\beta^7 = \beta^3 + \beta^2 = 1$. Le sette potenze sono distinte, quindi $\beta$ ha ordine 7.
3. $\gamma = \alpha^2 + 1 = \alpha^6$. Allora $\gamma^2 = \alpha^{12} = \alpha^5$ e $\gamma^3 = \alpha^{18} = \alpha^4$. Quindi $\gamma^3 + \gamma^2 + 1 = (\alpha^2 + \alpha) + (\alpha^2 + \alpha + 1) + 1 = 0$. Quindi la valutazione in $\gamma$ annulla $x^3 + x^2 + 1$, e per la @prop:rquo-universal essa dà un omomorfismo da $K$ con $\beta \mapsto \gamma$. È iniettivo poiché $K$ è un campo, e suriettivo poiché entrambi i campi hanno otto elementi.
:::

::: solution exr:rquo-third-proof
L'applicazione quoziente $\pi : R \to R/I$ è suriettiva, quindi $J/I = \pi(J)$ è un ideale per la @prop:rquo-image-preimage. L'applicazione quoziente $R \to R/J$ annulla $I$, poiché $I \subseteq J$. Per la @prop:rquo-universal essa dà un omomorfismo $\psi : R/I \to R/J$ con $\psi(a + I) = a + J$. È suriettivo. Il suo nucleo è l'insieme dei $a + I$ con $a \in J$, che è $J/I$. Per il @thm:rquo-first-isomorphism, $(R/I)/(J/I) \cong R/J$, con $(a + I) + J/I \mapsto a + J$.
:::

::: solution exr:rquo-preimage-prime
1. Sia $P$ primo in $S$ e $Q = \varphi^{-1}(P)$. È un ideale per la @prop:rquo-image-preimage. Non è $R$, poiché $\varphi(1) = 1 \notin P$. Se $ab \in Q$, allora $\varphi(a)\varphi(b) \in P$, quindi $\varphi(a) \in P$ oppure $\varphi(b) \in P$, cioè $a \in Q$ oppure $b \in Q$.
2. L'applicazione $R \to S \to S/M$ è suriettiva, con nucleo $\varphi^{-1}(M)$. Quindi $R/\varphi^{-1}(M) \cong S/M$, che è un campo, e $\varphi^{-1}(M)$ è massimale per il @thm:rquo-prime-maximal.
3. La valutazione in $i$ è un omomorfismo $\mathbb{Z}[x] \to \mathbb{Z}[i]$. L'ideale $(2 + i)$ è primo, poiché $\mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5$ è un dominio d'integrità. L'insieme in questione è la sua controimmagine.
:::

::: solution exr:rquo-prime-maximal-proof
1. $M + (a)$ è un ideale che contiene $M$ e $a \notin M$, quindi non è $M$, ed è $R$ poiché $M$ è massimale. Quindi $1 = m + ra$, e $\bar r \bar a = \bar 1$ in $R/M$. Inoltre $\bar 1 \neq \bar 0$, poiché $M \neq R$. Quindi ogni classe non nulla ha un inverso, e $R/M$ è un campo.
2. Poiché $R/M$ è un campo, $\bar 1 \neq \bar 0$, quindi $M \neq R$. La classe $\bar a$ non è zero, quindi esiste $b$ tale che $\bar a \bar b = \bar 1$, cioè $ab - 1 \in M \subseteq J$. Poiché $ab \in J$, si ottiene $1 \in J$ e $J = R$. Quindi $M$ è massimale.
:::

::: solution exr:rquo-finite-prime-maximal
1. Se $P$ è primo in un anello commutativo finito $R$, allora $R/P$ è un dominio d'integrità finito. Per l'@exr:rng-finite-domain è un campo, quindi $P$ è massimale.
2. $P = \{0\} \times \mathbb{Z}$ è il nucleo dell'applicazione $(a, b) \mapsto a$, che manda $\mathbb{Z} \times \mathbb{Z}$ su $\mathbb{Z}$. Il quoziente $\mathbb{Z}$ è un dominio d'integrità ma non un campo, quindi $P$ è primo ma non massimale.
:::

::: solution exr:rquo-sum-quotient
1. $I + J$ è un ideale che contiene $I$. L'immagine di $J$ è l'insieme dei $b + I$ con $b \in J$. Poiché $a + b + I = b + I$ per $a \in I$, è anche l'insieme delle classi degli elementi di $I + J$, che è $(I + J)/I$. Ora applica la @prop:rquo-third-isomorphism a $I \subseteq I + J$.
2. Prendi $I = (m)$ e $J = (n)$ in $\mathbb{Z}$. Per il teorema di Bézout, $(m) + (n) = (\gcd(m, n))$, e il punto 1 dà l'enunciato.
3. Annullare $x^2 + 1$ per primo dà $\mathbb{Z}[i]/(i - 2) = \mathbb{Z}[i]/(2 - i)$. Annullare $x - 2$ per primo dà $\mathbb{Z}$ per l'@exr:rquo-zx-mod-x, e $x^2 + 1$ va in $5$, quindi il risultato è $\mathbb{Z}/5$. Quindi $\mathbb{Z}[i]/(2 - i) \cong \mathbb{Z}/5$. La coniugazione complessa manda $(2 + i)$ su $(2 - i)$, in accordo con l'@ex:rquo-gaussian-z5.
:::

::: solution exr:rquo-2x-not-principal
Supponiamo che $(2, x) = (g)$. Allora $2 = gh$ per un certo $h$. I gradi si sommano in $\mathbb{Z}[x]$, quindi $g$ è una costante, e divide 2: $g \in \{\pm 1, \pm 2\}$. Se $g = \pm 1$, allora $(2, x) = \mathbb{Z}[x]$, ma $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ non è l'anello nullo (@ex:rquo-zx-chain). Se $g = \pm 2$, allora $x = 2k$ per un certo $k \in \mathbb{Z}[x]$, ma il coefficiente di $x$ a destra è pari. Quindi $(2, x)$ non è principale.
:::

::: solution exr:rquo-kronecker
1. La riduzione dei coefficienti modulo $p$ manda $\mathbb{Z}[x]$ su $\mathbb{F}_p[x]$ con nucleo $(p)$, e manda $(p, f)$ su $(\bar f)$. Per l'@exr:rquo-sum-quotient, $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$. Questo è un campo con $p^n$ elementi, per il @thm:rquo-adjoin-root, quindi $(p, f)$ è massimale.
2. Ripeti l'@ex:rquo-two-steps con $p$ al posto di 3.
3. Per $p = 2$, $x^2 + 1 = (x + 1)^2$. Sia $p \equiv 1 \pmod 4$ e $m = (p - 1)/2$, che è pari. Accoppia $k$ con $p - k \equiv -k$ in $(p - 1)!$:
$$ -1 \equiv (p - 1)! \equiv \prod_{k = 1}^{m} k(-k) = (-1)^m (m!)^2 = (m!)^2 \pmod p . $$
Quindi $m!$ è una radice di $x^2 + 1$, che non è irriducibile. Sia $p \equiv 3 \pmod 4$ e supponiamo $a^2 = -1$ in $\mathbb{F}_p$. Allora $a^4 = 1$ e $a^2 \neq 1$, quindi $a$ ha ordine 4 in $\mathbb{F}_p^{\times}$. Per Lagrange, 4 divide $p - 1$, ma $p - 1 \equiv 2 \pmod 4$. Quindi non esiste una radice, e un polinomio di grado 2 senza radici è irriducibile.
4. $(p)$ è massimale esattamente quando $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$ è un campo, esattamente quando $x^2 + 1$ è irriducibile su $\mathbb{F}_p$, esattamente quando $p \equiv 3 \pmod 4$.
:::

::: solution exr:rquo-primes-zx
1. $P \cap \mathbb{Z}$ è la controimmagine di $P$ tramite l'inclusione $\mathbb{Z} \to \mathbb{Z}[x]$, quindi è primo per l'@exr:rquo-preimage-prime.
2. Sia $J \neq (0)$ un ideale e $g \in J$ non nullo di grado minimo. Per $f \in J$, dividi: $f = qg + r$ con $\deg r < \deg g$ oppure $r = 0$. Allora $r = f - qg \in J$, quindi $r = 0$ per la scelta di $g$. Quindi $J = (g)$.
3. $P$ contiene $(p)$, quindi per il @thm:rquo-correspondence corrisponde a un ideale primo di $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$. Per il punto 2, quell'ideale è $(\bar g)$ per un certo $\bar g$, che prendiamo monico o nullo. Se $\bar g = 0$, allora $P = (p)$. Altrimenti $\mathbb{F}_p[x]/(\bar g)$ è un dominio d'integrità, quindi $\bar g$ è irriducibile per la @prop:rquo-irreducible-maximal. Solleva $\bar g$ a un polinomio monico $f$ in $\mathbb{Z}[x]$. Allora $P$ è la controimmagine di $(\bar g)$, che è $(p, f)$. Gli ideali $(p, f)$ sono massimali per l'@exr:rquo-kronecker. L'ideale $(p)$ non lo è, poiché $\mathbb{F}_p[x]$ non è un campo.
4. Sia $a$ il coefficiente direttore di $f$, e sia $p$ un primo che non divide $a$. Allora $\bar f$ ha grado almeno 1 in $\mathbb{F}_p[x]$, quindi non è un elemento invertibile, e $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$ non è l'anello nullo. Quindi $(p, f)$ è proprio. Contiene $P = (f)$, ed è più grande, poiché $p \notin P$ perché $P \cap \mathbb{Z} = (0)$. Quindi $P$ non è massimale.
:::

::: solution exr:rquo-compute-tables
Con `fpoly`, `NewQuotient(f)` costruisce l'anello, `Tables` fornisce le due tabelle e `IsField` verifica se ogni elemento non nullo ha un inverso.

1. Il quoziente per $x^2 + 1$ è un campo per $p = 3, 7, 11$ e non lo è per $p = 2, 5, 13$. Questi sono i primi con $p \equiv 3 \pmod 4$, come dimostra l'@exr:rquo-kronecker.
2. Solo $x^3 + x + 1$ e $x^3 + x^2 + 1$ danno campi. Gli altri sei hanno $0$ o $1$ come radice.
:::
