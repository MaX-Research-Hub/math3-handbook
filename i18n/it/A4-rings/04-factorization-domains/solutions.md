---
title: Soluzioni
source: content/A4-rings/04-factorization-domains/solutions.md
source_hash: "3bd6ec77"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ufd-divisibility
1. Gli associati sono $2 - i$, $i(2 - i) = 1 + 2i$, $-2 + i$ e $-1 - 2i$. Quello nel quadrante è $1 + 2i$.
2. Sì: $(3 + 5i)/(1 + i) = (3 + 5i)(1 - i)/2 = 4 + i$. No: $N(2 + i) = 5$ non divide $N(3 + 5i) = 34$.
3. Gli associati sono $c(2x^2 - 4)$ per $c \in \mathbb{Q}$, $c \neq 0$. Quello monico è $x^2 - 2$.
4. $1 - i = -i(1 + i)$, e $-i$ è un elemento invertibile, quindi i due elementi sono associati e generano lo stesso ideale (@prop:ufd-associates-ideal).
:::

::: answer chk:ufd-irreducible
1. $5 = (2 + i)(2 - i)$ con due non invertibili, quindi $5$ non è irriducibile. $N(1 + 2i) = 5$ è primo, quindi $1 + 2i$ è irriducibile: una scomposizione richiederebbe un fattore di norma 1, che è un elemento invertibile.
2. L'applicazione $a + b\sqrt{-5} \mapsto a \bmod 5$ è un omomorfismo di anelli su $\mathbb{Z}/5$, poiché $(\sqrt{-5})^2 = -5 \equiv 0$. Il suo nucleo è $(\sqrt{-5})$: se $a = 5c$, allora $a + b\sqrt{-5} = \sqrt{-5}\,(b - c\sqrt{-5})$. Quindi il quoziente è il campo $\mathbb{Z}/5$, l'ideale è primo, e $\sqrt{-5}$ è primo, dunque irriducibile (per la @prop:ufd-prime-irreducible).
3. Se $x = fg$, i gradi danno un fattore costante $c$, e $c$ divide il coefficiente $1$, quindi $c = \pm 1$ è un elemento invertibile. Quindi $x$ è irriducibile. Ma $2x = 2 \cdot x$ con due non invertibili, poiché $2$ non è un elemento invertibile di $\mathbb{Z}[x]$.
4. $a^2 + 5b^2 = 9$ dà $\pm 3$ e $\pm 2 \pm \sqrt{-5}$. Solo $\pm 3$ sono associati a $3$, poiché gli elementi invertibili sono $\pm 1$. Quindi $9 = (2 + \sqrt{-5})(2 - \sqrt{-5})$.
:::

::: answer chk:ufd-euclidean
1. $(7 + 5i)(2 - 3i)/13 = (29 - 11i)/13$, che arrotondato dà $q = 2 - i$. Allora $r = 7 + 5i - (2 - i)(2 + 3i) = 7 + 5i - (7 + 4i) = i$, con $N(r) = 1 \leq 13/2$.
2. $5 = 2(3 + i) + (-1 - 2i)$, e $3 + i = (-1 + i)(-1 - 2i)$. Quindi il MCD è $-1 - 2i$, oppure $1 + 2i$ nel primo quadrante.
3. No. $1 = 0 \cdot 2 + 1 = 1 \cdot 2 + (-1)$, ed entrambi i resti hanno norma $1 \leq 4/2$.
4. Dividi $1$ per $b$: $1 = qb + r$ con $r = 0$ oppure $\delta(r) < \delta(b)$. Il secondo caso è impossibile, poiché $\delta(b)$ è minimo. Quindi $qb = 1$.
:::

::: answer chk:ufd-pid
1. $(4, 6) = (2)$, poiché $2 = 6 - 4$. Poiché $x^2 - 1 = (x - 1)(x + 1)$ e $x^2 - 3x + 2 = (x - 1)(x - 2)$, il massimo comune divisore è $x - 1$ e l'ideale è $(x - 1)$.
2. Dalla risposta al @chk:ufd-euclidean, il massimo comune divisore di $5$ e $3 + i$ è $1 + 2i$, quindi l'ideale è $(1 + 2i)$.
3. $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$ è un campo con 9 elementi (@ex:rquo-two-steps). $\mathbb{Z}[i]/(5)$ non è un campo, poiché lì $(2 + i)(2 - i) = 0$ con due fattori non nulli.
4. Un campo $F$ ha come ideali solo $0 = (0)$ e $F = (1)$, ed entrambi sono principali. Ogni elemento non nullo è un elemento invertibile, quindi nessun elemento è irriducibile.
:::

::: answer chk:ufd-ufd
1. $-360 = (-1) \cdot 2^3 \cdot 3^2 \cdot 5$.
2. Su $\mathbb{Q}$ e su $\mathbb{R}$, $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, poiché $x^2 + 1$ non ha radici reali. Su $\mathbb{C}$, $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$.
3. $72 = 2^3 \cdot 3^2$ ha cinque fattori primi, quindi una catena ha al più cinque passi: $(72) \subset (36) \subset (18) \subset (9) \subset (3) \subset (1)$.
4. $x^3 - x = x(x - 1)(x + 1)$ e $x^3 + x^2 = x^2(x + 1)$. Gli esponenti minori danno $\gcd = x(x + 1) = x^2 + x$.
:::

::: answer chk:ufd-gaussian
1. $5 = (2 + i)(2 - i)$, $7$ è un primo gaussiano poiché $7 \equiv 3 \pmod 4$, e $13 = (3 + 2i)(3 - 2i)$.
2. $N(4 + i) = 17$ è primo, quindi $4 + i$ è un primo gaussiano. $6 = -i (1 + i)^2 \cdot 3$ non lo è.
3. $N(3 + 4i) = 25$, e $(2 + i)^2 = 3 + 4i$.
4. $29 = 5^2 + 2^2$, e i primi sopra $29$ sono $5 + 2i$ e $5 - 2i$.
:::

::: answer chk:ufd-failure
1. Manda $a + b\sqrt{-5}$ a $a - b \bmod 3$. Questo è un omomorfismo di anelli su $\mathbb{F}_3$, poiché $(-1)^2 = 1 \equiv -5 \pmod 3$. Manda $3$ e $1 + \sqrt{-5}$ a $0$, quindi il suo nucleo contiene $Q$. Non manda $1$ a $0$, quindi $1 \notin Q$.
2. $-2\omega = -2 \cdot \tfrac{-1 + \sqrt{-3}}{2} = 1 - \sqrt{-3}$.
3. $a^2 + 3b^2 = 1$ impone $b = 0$ e $a = \pm 1$. Quindi gli elementi invertibili sono $\pm 1$.
4. $x^8 = x^2 \cdot x^2 \cdot x^2 \cdot x^2 = x^2 \cdot x^3 \cdot x^3$. Il primo prodotto ha quattro fattori e il secondo ne ha tre.
:::

## Esercizi

::: solution exr:ufd-associates-zi
1. Gli associati di $3 + 2i$ sono $3 + 2i$, $-2 + 3i$, $-3 - 2i$, $2 - 3i$. Gli associati di $4 - i$ sono $4 - i$, $1 + 4i$, $-4 + i$, $-1 - 4i$.
2. Nessuno di essi. Gli associati di $3 + i$ sono $3 + i$, $-1 + 3i$, $-3 - i$, $1 - 3i$. I quattro numeri dati sono gli associati del coniugato $3 - i$.
3. $-(-5 - 2i) = 5 + 2i$.
:::

::: solution exr:ufd-3-prime-zi
Per l'@ex:rquo-two-steps, $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$, e questo è un campo, poiché $x^2 + 1$ non ha radici in $\mathbb{F}_3$. Quindi $(3)$ è un ideale primo e $3$ è primo. Il numero $5$ non è primo: divide $(2 + i)(2 - i) = 5$, ma non divide nessuno dei due fattori, poiché $(2 \pm i)/5 \notin \mathbb{Z}[i]$.
:::

::: solution exr:ufd-gcd-algorithm
$(4 + 7i)(2 + i)/5 = (1 + 18i)/5$ si arrotonda a $4i$, e $4 + 7i = 4i(2 - i) + (-i)$. Poi $2 - i = (1 + 2i)(-i) + 0$. Quindi il massimo comune divisore è $-i$, un elemento invertibile, e in forma normale è $1$. Dal primo passo, $-i = (4 + 7i) - 4i(2 - i)$. Moltiplica per $i$: $1 = i(4 + 7i) + 4(2 - i)$. Quindi $s = i$ e $t = 4$, che è l'uscita di `ExtGCD`.
:::

::: solution exr:ufd-sqrt-minus-two
1. Scrivi $a/b = x + y\sqrt{-2}$ con $x, y \in \mathbb{Q}$. Siano $m$ e $k$ interi con $|x - m| \leq \tfrac12$ e $|y - k| \leq \tfrac12$, e sia $q = m + k\sqrt{-2}$. Allora $N(a/b - q) \leq \tfrac14 + 2 \cdot \tfrac14 = \tfrac34$, e $r = a - qb$ soddisfa $N(r) = N(b) N(a/b - q) \leq \tfrac34 N(b)$.
2. $3 = (1 + \sqrt{-2})(1 - \sqrt{-2})$ e $11 = (3 + \sqrt{-2})(3 - \sqrt{-2})$, con fattori di norma prima $3$ e $11$, che sono irriducibili (@exr:ufd-norm-prime). Inoltre $2 = -(\sqrt{-2})^2$, quindi $6 = -(\sqrt{-2})^2 (1 + \sqrt{-2})(1 - \sqrt{-2})$.
3. $a^2 + 2b^2 = 1$ impone $b = 0$ e $a = \pm 1$. Poiché $-(1 - \sqrt{-2}) \neq 1 + \sqrt{-2}$, i due fattori di $3$ non sono associati.
:::

::: solution exr:ufd-3-sqrt-minus-five
1. Una scomposizione di $3$ in non invertibili avrebbe due fattori di norma $3$, ma $a^2 + 5b^2 = 3$ non ha soluzioni. Quindi $3$ è irriducibile. Divide $9 = (2 + \sqrt{-5})(2 - \sqrt{-5})$ ma nessuno dei due fattori, poiché $\tfrac23 \notin \mathbb{Z}$. Quindi $3$ non è primo.
2. L'applicazione $a + b\sqrt{-5} \mapsto a + b \bmod 2$ è un omomorfismo di anelli su $\mathbb{F}_2$, poiché $1^2 = 1 \equiv -5 \pmod 2$. Il suo nucleo $K$ è l'insieme $a \equiv b \pmod 2$, e contiene $2$ e $1 + \sqrt{-5}$, quindi $P \subseteq K$. Viceversa, se $a \equiv b$, allora $a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$ con $a - b$ pari, quindi appartiene a $P$. Allo stesso modo $Q$ è il nucleo di $a + b\sqrt{-5} \mapsto a - b \bmod 3$, e $Q' = \{a \equiv -b \pmod 3\}$ è il nucleo di $a + b\sqrt{-5} \mapsto a + b \bmod 3$. I quozienti sono $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_3$.
3. $QQ'$ è generato da $9$, $3(1 - \sqrt{-5})$, $3(1 + \sqrt{-5})$ e $(1 + \sqrt{-5})(1 - \sqrt{-5}) = 6$. Tutti sono multipli di $3$, e $3 = 9 - 6 \in QQ'$. Quindi $QQ' = (3)$. Inoltre $PQ$ è generato da $6$, $2(1 + \sqrt{-5})$, $3(1 + \sqrt{-5})$ e $(1 + \sqrt{-5})^2$. Tutti sono multipli di $1 + \sqrt{-5}$, e $1 + \sqrt{-5} = 3(1 + \sqrt{-5}) - 2(1 + \sqrt{-5}) \in PQ$. Infine $PQ'$ è generato da $6$, $2(1 - \sqrt{-5})$, $3(1 + \sqrt{-5}) = (1 - \sqrt{-5})(-2 + \sqrt{-5})$ e $6$. Contiene anche $3(1 - \sqrt{-5})$, poiché $1 - \sqrt{-5} \in P$ e $3 \in Q'$. Quindi $1 - \sqrt{-5} = 3(1 - \sqrt{-5}) - 2(1 - \sqrt{-5}) \in PQ'$, e $PQ' = (1 - \sqrt{-5})$.
:::

::: solution exr:ufd-associate-of-prime
1. Poiché $u$ è un elemento invertibile, $up$ è non nullo e non è invertibile esattamente quando lo è $p$. Se $up = ab$, allora $p = (u^{-1}a)b$, quindi $u^{-1}a$ oppure $b$ è invertibile, e allora $a$ oppure $b$ è invertibile. Se $p$ è primo e $up \mid ab$, allora $p \mid ab$, quindi $p \mid a$, diciamo $a = pc$. Allora $a = (up)(u^{-1}c)$, quindi $up \mid a$.
2. Sia $p = ac$. Allora $p \mid ac$, quindi $p \mid a$ oppure $p \mid c$. Se $p \mid a$, allora $(a) \subseteq (p)$, quindi $(a) = (p)$. Se $c = pd$, allora $p = apd$, e la cancellazione dà $1 = ad$. Allora $a$ è invertibile e $(a) = R$. Quindi $p$ è irriducibile: se $p = ac$ e $a$ non è invertibile, allora $(a) = (p)$, quindi $a = pv$, e $p = pvc$ dà $vc = 1$.
:::

::: solution exr:ufd-pid-prime-maximal
Sia $I \neq 0$ un ideale primo. Poiché $R$ è un dominio a ideali principali, $I = (p)$ con $p \neq 0$. Allora $p$ è primo (@prop:ufd-prime-ideal), quindi è irriducibile (@prop:ufd-prime-irreducible), e $(p)$ è massimale (@prop:ufd-pid-irreducible-maximal). In $\mathbb{Z}[x]$ l'ideale $(x)$ è primo ma non massimale, poiché $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$ è un dominio e non un campo.
:::

::: solution exr:ufd-lcm
1. $d \mid a$ e $d \mid b$, poiché $\min(e_j, f_j) \leq e_j, f_j$. Sia $c$ un divisore comune, e scomponiamolo. Ogni fattore irriducibile di $c$ divide $a$, quindi è primo e associato a un qualche $p_j$. Quindi $c = w \prod p_j^{g_j}$, e poiché $c$ moltiplicato per un fattore di $a/c$ dà una scomposizione di $a$, l'unicità implica $g_j \leq e_j$. Allo stesso modo $g_j \leq f_j$. Quindi $g_j \leq \min(e_j, f_j)$ e $c \mid d$.
2. Lo stesso ragionamento con la scomposizione di un comune multiplo $c$ dà $g_j \geq \max(e_j, f_j)$, quindi $m \mid c$. Inoltre $m$ è un comune multiplo.
3. $\min(e, f) + \max(e, f) = e + f$, quindi $dm = \prod p_j^{e_j + f_j} = (uv)^{-1} ab$.
:::

::: solution exr:ufd-norm-prime
1. Sia $N(\alpha) = p$. Allora $\alpha \neq 0$ e $\alpha$ non è un elemento invertibile, poiché gli elementi invertibili hanno norma 1 (@prop:idom-units-norm). Se $\alpha = \beta\gamma$, allora $N(\beta)N(\gamma) = p$, quindi uno dei fattori ha norma 1 ed è un elemento invertibile.
2. L'elemento $3$ di $\mathbb{Z}[i]$ è irriducibile (@thm:ufd-gaussian-primes) e $N(3) = 9$.
3. Una scomposizione in elementi non invertibili avrebbe un fattore di norma $2$ o $3$, ma $a^2 + 5b^2$ non assume nessuno di questi due valori.
:::

::: solution exr:ufd-factor-length
1. Un elemento non nullo e non invertibile ha norma almeno 2, e $a^2 + 5b^2 \neq 2, 3$.
2. Se $a$ è irriducibile, abbiamo finito. Altrimenti $a = bc$ con non invertibili, e $N(b), N(c) < N(a)$, poiché entrambi sono almeno 4. Per induzione $b$ e $c$ sono prodotti di irriducibili, e allo stesso modo $a$. Un prodotto di $n$ irriducibili ha norma almeno $4^n$, quindi $n \leq \log_4 N(a)$.
3. $N(6) = 36 < 4^3$, quindi una scomposizione di $6$ ha due fattori, di norme $4$ e $9$ oppure $6$ e $6$. Gli elementi di norma 4 sono $\pm 2$, quelli di norma 6 sono $\pm 1 \pm \sqrt{-5}$, e quelli di norma 9 sono $\pm 3$ e $\pm 2 \pm \sqrt{-5}$. Quindi le scomposizioni sono $2 \cdot 3$ e $(1 + \sqrt{-5})(1 - \sqrt{-5})$. Per $9$, $N(9) = 81$, e l'unico modo di scrivere $81$ come prodotto di norme almeno 4 è $9 \cdot 9$. Quindi le scomposizioni sono $3 \cdot 3$ e $(2 + \sqrt{-5})(2 - \sqrt{-5})$.
:::

::: solution exr:ufd-gaussian-primes-quotient
1. Il nucleo contiene $p = \pi\bar\pi$ e non è $\mathbb{Z}$, poiché $1 \notin (\pi)$. Quindi è $p\mathbb{Z}$. Sia $\pi = a + bi$. Se $p \mid b$, allora anche $p \mid a$, poiché $p \mid a^2 + b^2$, e allora $p^2 \mid N(\pi) = p$, il che è falso. Quindi $b$ ha un inverso $b'$ modulo $p$. Nel quoziente $bi \equiv -a$, dunque $i \equiv -ab'$, e ogni classe $x + yi$ è la classe del numero intero $x - yab'$. Quindi l'applicazione è suriettiva e $\mathbb{Z}[i]/(\pi) \cong \mathbb{F}_p$.
2. Per la @prop:ufd-gaussian-mod-p il quoziente è $\mathbb{F}_q[x]/(x^2 + 1)$. Per il @lem:ufd-minus-one-square, $x^2 + 1$ non ha radici in $\mathbb{F}_q$, quindi è irriducibile e il quoziente è un campo. I suoi elementi sono le $q^2$ classi $a + b\alpha$.
3. Per il @thm:ufd-gaussian-primes, $\pi$ è associato a un elemento di norma prima o a un primo $q \equiv 3 \pmod 4$. Gli associati generano lo stesso ideale e hanno norme uguali.
:::

::: solution exr:ufd-zx-not-pid
1. I divisori di $2$ in $\mathbb{Z}[x]$ sono $\pm 1$ e $\pm 2$, e $\pm 2$ non dividono $x$. Quindi i divisori comuni sono gli elementi invertibili, e $1$ è un massimo comune divisore. Ma $2s + xt$ ha termine noto pari $2s(0)$, quindi non è mai $1$.
2. $x$ è irriducibile per la risposta al @chk:ufd-irreducible. Il quoziente $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$ è un dominio ma non un campo, quindi $(x)$ è un ideale primo ma non massimale.
3. Per gradi, i divisori di $x$ sono le costanti non nulle e i loro prodotti per $x$, e $x \nmid y$. Quindi i divisori comuni di $x$ e $y$ sono elementi invertibili, e $\gcd(x, y) = 1$. Se $(x, y) = (d)$, allora $d$ divide $x$ e $y$, quindi $d$ è un elemento invertibile e $(x, y)$ è tutto l'anello. Ma ogni elemento di $(x, y)$ ha termine noto $0$.
:::

::: solution exr:ufd-semigroup-ring
1. Un elemento invertibile di $R$ è un elemento invertibile di $\mathbb{Z}[x]$, quindi è $\pm 1$. In $\mathbb{Z}[x]$ i divisori di $x^n$ sono $\pm x^k$ con $0 \leq k \leq n$. In $R$ manca l'esponente $1$. Quindi $x^2 = fg$ in $R$ impone $f = \pm 1$ oppure $g = \pm 1$, e $x^3 = fg$ impone gli esponenti $0$ e $3$, poiché $3 = 2 + 1$ richiederebbe $x$.
2. Per il punto 1 queste sono scomposizioni in irriducibili, con tre e due fattori.
3. I divisori di $x^n$ in $R$ sono $\pm x^k$ con $k \neq 1$ e $n - k \neq 1$. Quindi i divisori comuni di $x^5$ e $x^6$ sono $\pm x^k$ con $k \in \{0, 2, 3\}$. Un massimo comune divisore sarebbe uno di questi, divisibile sia per $x^2$ sia per $x^3$. Ma $x^3 \nmid x^2$, $x^2 \nmid x^3$ in $R$, e $x^2$, $x^3$ non dividono $1$. Quindi non esiste un massimo comune divisore.
:::

::: solution exr:ufd-eisenstein-integers
1. Poiché $\omega^2 = -1 - \omega$, il prodotto $(a + b\omega)(c + d\omega) = (ac - bd) + (ad + bc - bd)\omega$ appartiene a $R$. Inoltre $\bar\omega = \omega^2 \in R$, $\omega + \bar\omega = -1$ e $\omega\bar\omega = 1$, quindi $(a + b\omega)(a + b\bar\omega) = a^2 - ab + b^2$. Un elemento invertibile ha norma 1, e $4N = (2a - b)^2 + 3b^2 = 4$ dà $(a, b) = (\pm 1, 0)$, $\pm(0, 1)$ oppure $\pm(1, 1)$. Questi sono $\pm 1$, $\pm\omega$ e $\pm(1 + \omega) = \mp\omega^2$.
2. I punti di $R$ sono i vertici di una tassellazione del piano con triangoli equilateri di lato 1. Un punto di un triangolo dista al più $1/\sqrt 3 < 1$ da un vertice. Quindi per $b \neq 0$ esiste $q \in R$ con $|a/b - q| < 1$, e $r = a - qb$ soddisfa $N(r) = N(b)\,|a/b - q|^2 < N(b)$.
3. $(1 - \omega)^2 = 1 - 2\omega + \omega^2 = -3\omega$, quindi $-\omega^2 (1 - \omega)^2 = 3\omega^3 = 3$. Un fattore di $2$ avrebbe norma 2, e $(2a - b)^2 + 3b^2 = 8$ non ha soluzioni, dunque $2$ è irriducibile, e primo poiché $R$ è un dominio a ideali principali. Infine, $(3 + \omega)(3 + \omega^2) = 9 + 3(\omega + \omega^2) + 1 = 7$.
:::

::: solution exr:ufd-sum-two-squares-n
1. $a^2 + b^2 = N(a + bi)$.
2. Le norme dei primi gaussiani sono $2$, i primi $p \equiv 1 \pmod 4$ e i quadrati $q^2$ dei primi $q \equiv 3 \pmod 4$. Se $n = N(\alpha)$, scomponi $\alpha$; la norma è moltiplicativa, quindi ogni $q$ divide $n$ a una potenza pari. Viceversa, se $n = 2^a \prod p^{b} \prod q^{2c}$, scrivi $p = \pi_p \bar\pi_p$. Allora $n = N\bigl((1 + i)^a \prod \pi_p^{b} \prod q^{c}\bigr)$.
3. $65 = (2 + i)(2 - i)(3 + 2i)(3 - 2i)$. I prodotti $(2 + i)(3 + 2i) = 4 + 7i$ e $(2 + i)(3 - 2i) = 8 - i$ danno $65 = 4^2 + 7^2 = 8^2 + 1^2$. Le altre scelte danno i coniugati e gli associati di questi due.
:::

::: solution exr:ufd-kummer
1. Per la soluzione dell'@exr:ufd-3-sqrt-minus-five, i tre test descrivono i nuclei $P$, $Q$ e $Q'$ di applicazioni di anelli su campi. Ciascuno è quindi un ideale primo, e i test sono primi.
2. Un elemento $\gamma$ così darebbe $(\gamma) = P$, ma $P$ non è principale (@sec:ufd-failure).
3. $P^2 = (2)$ e $P^3 = 2P$, che non contiene $2$, poiché $1 \notin P$. Per $Q$, si ha $Q^2 = (2 - \sqrt{-5})$ dal punto 4. Gli esponenti sono: per $2$, $(2, 0, 0)$; per $3$, $(0, 1, 1)$; per $1 + \sqrt{-5}$, $(1, 1, 0)$; per $1 - \sqrt{-5}$, $(1, 0, 1)$, nell'ordine $\mathfrak p$, $\mathfrak q$, $\mathfrak q'$. Per esempio, $1 + \sqrt{-5} \notin Q^2$, poiché $(1 + \sqrt{-5})/(2 - \sqrt{-5}) = (-3 + 3\sqrt{-5})/9 \notin R$. Sia $2 \cdot 3$ sia $(1 + \sqrt{-5})(1 - \sqrt{-5})$ danno gli esponenti $(2, 1, 1)$, quindi entrambi sono $\mathfrak p^2 \mathfrak q \mathfrak q'$.
4. $P^2 = (2)$ per l'@ex:ufd-ideal-factorization. $Q^2$ è generato da $9$, $3(1 + \sqrt{-5})$ e $(1 + \sqrt{-5})^2 = -4 + 2\sqrt{-5}$. Questi sono i prodotti di $2 - \sqrt{-5}$ rispettivamente per $2 + \sqrt{-5}$, $-1 + \sqrt{-5}$ e $-2$. Viceversa $2 - \sqrt{-5} = 9 - 3(1 + \sqrt{-5}) + (1 + \sqrt{-5})^2$. Quindi $Q^2 = (2 - \sqrt{-5})$ e per coniugio $Q'^2 = (2 + \sqrt{-5})$.
:::

::: solution exr:ufd-motzkin
1. $\theta$ è una radice di $x^2 - x + 5$, quindi $\theta + \bar\theta = 1$, $\theta\bar\theta = 5$ e $N(\alpha) = \alpha\bar\alpha$ è moltiplicativa. Poiché $4N(a + b\theta) = (2a + b)^2 + 19b^2$, i valori $4$, $8$ e $12$ impongono $b = 0$, e allora $4a^2 = 4$, $8$ o $12$. Quindi gli elementi invertibili sono $\pm 1$ e nessun elemento ha norma 2 o 3.
2. Dividi $a$ per $u$: $a = qu + r$ con $r = 0$ oppure $\delta(r) < \delta(u)$. Nel secondo caso $r$ non può essere un elemento non nullo e non invertibile, per la scelta di $u$, dunque $r$ è invertibile, cioè $\pm 1$.
3. Quindi $R/(u)$ ha al più le classi $0$, $1$ e $-1$, e lì $1 \neq 0$. La classe di $2$ è una di queste tre. Non è $1$, quindi è $0$ e $u \mid 2$, oppure è $-1$ e $u \mid 3$. Per il punto 1, $2$ e $3$ sono irriducibili, poiché un fattore proprio avrebbe norma 2 o 3. Quindi $u \sim 2$ oppure $u \sim 3$.
4. $R = \mathbb{Z} \oplus \mathbb{Z}\theta$, e $(2) = 2\mathbb{Z} \oplus 2\mathbb{Z}\theta$. Quindi $R/(2)$ ha le 4 classi $a + b\theta$ con $a, b \in \{0, 1\}$. Allo stesso modo $R/(3)$ ha 9 elementi. Entrambi hanno più di 3 elementi, in contraddizione col punto 3. Quindi non esiste alcuna funzione euclidea.
:::

::: solution exr:ufd-factor-compute
1. `FactorInt` fornisce
   - $2025 + 1000i = -(1 + 2i)^2 (2 + i)^2 (81 + 40i)$, con $N(81 + 40i) = 8161$;
   - $10^6 + i = -i\,(3 + 8i)(11 + 4i)(9999 + 100i)$, da $10^{12} + 1 = 73 \cdot 137 \cdot 99990001$;
   - $12345 + 6789i = -i\,(1 + i) \cdot 3 \cdot (926 + 3189i)$, con $N(926 + 3189i) = 11027197$.

In ogni caso `Product` restituisce il numero.
2. I conteggi sono $167$, $1232$, $9601$ e $78438$. I valori di $x / \ln x$ sono circa $145$, $1086$, $8686$ e $72382$. Il rapporto scende da $1{,}15$ a $1{,}08$. Per i primi di $\mathbb{Z}$ tende a 1, ma lentamente.
3. Esistono 39175 di questi primi, e la verifica riesce per tutti loro. Su un solo core del nostro computer di prova ha impiegato circa un secondo.
:::
