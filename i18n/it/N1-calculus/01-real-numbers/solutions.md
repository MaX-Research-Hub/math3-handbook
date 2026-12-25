---
title: Soluzioni
source: content/N1-calculus/01-real-numbers/solutions.md
source_hash: "3855cc7b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rationals-not-enough
1. $p = (82/29 + 2)/(41/29 + 2) = 140/99 \approx 1.41414$. Poiché $140^2 = 19600 < 19602 = 2 \cdot 99^2$, il quadrato di $140/99$ è minore di 2, quindi $140/99 \in A$.
2. Sì: $1.415^2 = 2.002225 > 2$, quindi ogni $q \in A$ soddisfa $q^2 < 2 < 1.415^2$ e quindi $q < 1.415$. La mappa dà $966/683 \approx 1.41435$, un maggiorante più piccolo. Un maggiorante più semplice è $1.4143$, poiché $1.4143^2 = 2.00024449$.
3. Sì. L'insieme è $\{ q \in \mathbb{Q} : -2 < q < 2 \}$ e il suo estremo superiore è il numero razionale 2.
:::

::: answer chk:ordered-field
1. O3: somma $x$ a entrambi i membri di $0 < 1$.
2. $-1 \le x + 2 \le 1$, cioè $-3 \le x \le -1$.
3. Per esempio $x = 5$ e $y = -4$.
:::

::: answer chk:completeness-axiom
1. L'insieme è $\{-1, \tfrac12, -\tfrac13, \tfrac14, \dots\}$. Il suo estremo superiore è $\tfrac12$ e il suo estremo inferiore è $-1$; entrambi appartengono all'insieme.
2. È limitato inferiormente, da 0. Non è limitato superiormente, per il @thm:reals-archimedean.
3. $\sup A = 1$, quindi qualsiasi $a$ con $0.99 < a < 1$ va bene, per esempio $a = 0.995$.
:::

::: answer chk:archimedean
1. Serve $n > 1/0.0007 \approx 1428.6$, quindi $n = 1429$.
2. $\lfloor -0.5 \rfloor = -1$, $\lfloor 7 \rfloor = 7$, $\lfloor 10/3 \rfloor = 3$.
3. L'intervallo è $0.05$, quindi il più piccolo $n$ con $1/n < 0.05$ è $n = 21$. Allora $nx = 4.2$, $m = 5$ e $q = 5/21 \approx 0.238$.
:::

::: answer chk:real-roots
1. Il numero $t = x/(1+x)$ soddisfa $0 < t < 1$, quindi $t^n \le t$, e $t < x$ perché $1 + x > 1$. Quindi $t^n < x$.
2. $m = 1.5$ e $2.25 < 3$, quindi l'intervallo diventa $[1.5, 2]$. Poi $m = 1.75$ e $3.0625 \ge 3$, quindi diventa $[1.5, 1.75]$.
3. Serve $2^{-k} < 10^{-6}$. Poiché $2^{20} = 1048576$, bastano $k = 20$ passi.
:::

::: answer chk:nested-intervals
1. $[2.5, 3.5]$ e $(-2, 2)$.
2. L'insieme $\{0\}$: 0 appartiene a ogni intervallo e le lunghezze $2/n$ diventano più piccole di qualsiasi $\varepsilon > 0$.
3. $[0.6, 0.7]$, $[0.66, 0.67]$ e $[0.666, 0.667]$.
:::

::: answer chk:reals-uncountable
1. I terzi di $I_4 = [\tfrac{90}{243}, \tfrac{93}{243}]$ hanno lunghezza $\tfrac{1}{243}$ e $0.38$ appartiene all'ultimo, $[\tfrac{92}{243}, \tfrac{93}{243}] \approx [0.3786, 0.3827]$. Quindi $I_5$ è il primo terzo, $[\tfrac{90}{243}, \tfrac{91}{243}]$.
2. I terzi sono chiusi e due terzi contigui condividono un estremo, quindi $x_n$ potrebbe essere proprio quell'estremo. Il primo e l'ultimo terzo non si intersecano, quindi $x_n$ non appartiene a tutti e tre.
3. Sì. Elenca i razionali $q \ge 0$ come $q_1, q_2, \dots$; allora $\sqrt{q_1}, -\sqrt{q_1}, \sqrt{q_2}, -\sqrt{q_2}, \dots$ elenca tutte le radici.
:::

::: answer chk:constructions-of-r
1. No. La condizione 3 non vale: 1 è il massimo dell'insieme.
2. Il taglio $(r + s)^*$.
3. Nel passo in cui $x$ è l'estremo superiore dei razionali inferiori ad esso: qualche razionale sta tra $x - \varepsilon$ e $x$ per ogni $\varepsilon > 0$.
:::

## Esercizi

::: solution exr:reals-abs-inequalities
1. $-3 < x + 1 < 3$, quindi $x \in (-4, 2)$.
2. $3x - 2 \ge 4$ oppure $3x - 2 \le -4$, quindi $x \ge 2$ oppure $x \le -\tfrac23$: l'insieme $(-\infty, -\tfrac23] \cup [2, \infty)$.
3. Entrambi i membri sono almeno 0, quindi eleva al quadrato: $x^2 < x^2 - 8x + 16$, cioè $x < 2$. L'insieme è $(-\infty, 2)$: i punti più vicini a 0 che a 4.
4. Per $x \ge 1$ la somma è $2x + 1 \le 5$, quindi $x \le 2$. Per $-2 \le x < 1$ si ha $(1 - x) + (x + 2) = 3 \le 5$, sempre vero. Per $x < -2$ si ha $-2x - 1 \le 5$, quindi $x \ge -3$. L'insieme è $[-3, 2]$.
:::

::: solution exr:reals-sup-inf-sets
1. $\sup = 1 = \max$. $\inf = 0$ per il @cor:reals-one-over-n, e 0 non appartiene all'insieme, quindi non esiste un minimo.
2. I termini sono $1 - 2/(n + 1)$. $\inf = 0 = \min$, per $n = 1$. $\sup = 1$: ogni termine è minore di 1 e per ogni $b < 1$ esiste un $n$ tale che $2/(n+1) < 1 - b$. Non esiste un massimo.
3. $x^2 < 3x$ significa $x(x - 3) < 0$, cioè $0 < x < 3$. Quindi $\sup = 3$ e $\inf = 0$, e nessuno dei due appartiene all'insieme.
4. I termini con $n$ pari sono $1 - 1/n$, con estremo superiore 1, e quelli con $n$ dispari sono $-(1 - 1/n)$, con estremo inferiore $-1$. Quindi $\sup = 1$ e $\inf = -1$, e nessuno dei due è raggiunto.
5. $x^3 < 8$ significa $x < 2$, poiché $t \mapsto t^3$ è crescente. Quindi $\sup = 2$, non raggiunto, e l'insieme non è limitato inferiormente: non ha estremo inferiore.
:::

::: solution exr:reals-order-axioms
1. O4 con $z = x > 0$ applicato a $x < 1$ dà $x \cdot x < 1 \cdot x$, quindi $x^2 < x$. Il punto 3 della @prop:reals-order-rules dà $x^2 > 0$, poiché $x \neq 0$.
2. O3 applicato a $x < y$ dà $x + x < x + y$ (sommando $x$) e $x + y < y + y$ (sommando $y$). Qui $2 = 1 + 1 > 0$, quindi $\tfrac12 > 0$ per il punto 5. O4 con $z = \tfrac12$ dà $x < (x + y)/2 < y$.
3. Supponi $x \ge y$. Se $y = 0$, allora $y^2 = 0 \le x^2$. Se $y > 0$, allora $x > 0$, e O4 dà $x \cdot x \ge y \cdot x$ e $x \cdot y \ge y \cdot y$, quindi $x^2 \ge y^2$ per O2. Entrambi i casi contraddicono $x^2 < y^2$, quindi $x < y$ per O1.
:::

::: solution exr:reals-floor
1. $3$, $-4$, $14$ (poiché $100/7 \approx 14.29$) e $-15$.
2. Sia $k = \lfloor x \rfloor$. Allora $k \le x < k + 1$, quindi $k + n \le x + n < k + n + 1$. L'intero $k + n$ ha la proprietà che definisce $\lfloor x + n \rfloor$, quindi è proprio $\lfloor x + n \rfloor$.
3. $x = y = 0.5$: $\lfloor x + y \rfloor = 1$ e $\lfloor x \rfloor + \lfloor y \rfloor = 0$.
:::

::: solution exr:reals-sup-sum
Sia $s = \sup A$ e $t = \sup B$. Ogni $a + b$ con $a \in A$, $b \in B$ soddisfa $a + b \le s + t$, quindi $s + t$ è un maggiorante di $A + B$. Sia $\varepsilon > 0$. Per la @prop:reals-sup-approx esistono $a \in A$ con $a > s - \varepsilon/2$ e $b \in B$ con $b > t - \varepsilon/2$. Allora $a + b > s + t - \varepsilon$. Per la @prop:reals-sup-approx ancora una volta, $s + t = \sup (A + B)$.
:::

::: solution exr:reals-irrationals-dense
Poiché $\sqrt{2} > 0$, si ha $x/\sqrt{2} < y/\sqrt{2}$. Se $0$ non appartiene a $(x/\sqrt{2}, y/\sqrt{2})$, sia $q$ un razionale in questo intervallo; altrimenti sia $q$ un razionale in $(0, y/\sqrt{2})$. In entrambi i casi $q \neq 0$ e $x < q\sqrt{2} < y$. Il numero $z = q\sqrt{2}$ è irrazionale: se $z = r$ fosse razionale, allora $\sqrt{2} = r/q$ sarebbe razionale.
:::

::: solution exr:reals-reverse-triangle
Per il @thm:reals-triangle, $\lvert x \rvert = \lvert (x - y) + y \rvert \le \lvert x - y \rvert + \lvert y \rvert$, quindi $\lvert x \rvert - \lvert y \rvert \le \lvert x - y \rvert$. Scambia $x$ e $y$: $\lvert y \rvert - \lvert x \rvert \le \lvert x - y \rvert$. Il punto 4 della @prop:reals-abs-rules unisce le due disuguaglianze. Per $x = 1$, $y = -1$ il membro di sinistra è 0 e quello di destra è 2. L'uguaglianza vale esattamente quando $x$ e $y$ stanno dalla stessa parte di 0, cioè $xy \ge 0$.
:::

::: solution exr:reals-sup-scaled
Sia $c > 0$ e $s = \sup A$. Da $a \le s$ segue $ca \le cs$, quindi $cs$ è un maggiorante di $cA$. Se $b$ è un maggiorante di $cA$, allora $b/c$ è un maggiorante di $A$, quindi $s \le b/c$ e $cs \le b$. Quindi $\sup(cA) = cs$.

Sia $c < 0$ e $t = \inf A$. Da $a \ge t$ segue $ca \le ct$ per il punto 4 della @prop:reals-order-rules, quindi $ct$ è un maggiorante di $cA$. Se $b$ è un maggiorante di $cA$, allora $ca \le b$ dà $a \ge b/c$ per ogni $a$, quindi $b/c$ è un minorante di $A$ e $b/c \le t$. Moltiplica per $c < 0$: $b \ge ct$. Quindi $\sup(cA) = ct$.
:::

::: solution exr:reals-epsilon-room
1. Supponi $x > y$ e prendi $\varepsilon = (x - y)/2 > 0$. Allora $x \le y + (x - y)/2$ dà $(x - y)/2 \le 0$, una contraddizione. Quindi $x \le y$.
2. Da $x - y < \varepsilon$ per ogni $\varepsilon$, la parte 1 dà $x \le y$; da $y - x < \varepsilon$ essa dà $y \le x$. Quindi $x = y$.
3. Sì. La dimostrazione usa solo $\varepsilon = (x - y)/2$, che è razionale quando $x$ e $y$ lo sono.
:::

::: solution exr:reals-complex-not-ordered
Supponiamo che $\mathbb{C}$ ammetta un simile ordine. Poiché $i \neq 0$, il punto 3 della @prop:reals-order-rules dà $i^2 > 0$, cioè $-1 > 0$. Il punto 3 dà anche $1 > 0$, e il punto 2 lo trasforma in $-1 < 0$. O1 non consente sia $-1 > 0$ sia $-1 < 0$.
:::

::: solution exr:reals-interval-uncountable
La mappa $f(t) = a + (b - a)t$ è una bigezione da $[0, 1]$ su $[a, b]$, con inversa $x \mapsto (x - a)/(b - a)$. Se $x_1, x_2, \dots$ elencasse $[a, b]$, allora $f^{-1}(x_1), f^{-1}(x_2), \dots$ elencerebbe $[0, 1]$, cosa che il @thm:reals-uncountable vieta. Se $y_1, y_2, \dots$ elencasse $(a, b)$, allora $a, b, y_1, y_2, \dots$ elencerebbe $[a, b]$. Quindi entrambi gli intervalli sono non numerabili.
:::

::: solution exr:reals-sqrt-digits
1. Per essere sicuri di 30 cifre decimali si vuole un intervallo più corto di $10^{-32}$. Poiché $2^{-107} \approx 6.2 \cdot 10^{-33}$, bastano 107 passi. Il risultato è $\sqrt{2} = 1.414213562373095048801688724210$, arrotondato alla 30ª cifra. Il test `TestSqrtDigits` degli esempi verifica questo valore.
2. La radice cubica di 2 è $1.25992104989487316477$, arrotondata alla 20ª cifra. L'intervallo $[1, 2]$ funziona come punto di partenza, poiché $1 < 2 \le 8$.
3. Dopo 10, 50 e 100 passi l'estremo sinistro ha un denominatore di 3, 16 e 30 cifre: $2^7$, $2^{50}$ e $2^{99}$. Il numero di cifre cresce in proporzione al numero di passi, di circa $\log_{10} 2 \approx 0.3$ per ogni passo.
:::

::: hint exr:reals-bisection-proof
I passi conservano $a_k^2 < x \le b_k^2$, e $a_k \le y \le b_k$ dà $a_k^2 \le y^2 \le b_k^2$. Quindi sia $x$ sia $y^2$ appartengono a $[a_k^2, b_k^2]$, e $\lvert y^2 - x \rvert \le b_k^2 - a_k^2 = (b_k - a_k)(b_k + a_k) \le 2(1 + x)^2 / 2^k$. Concludi con l'@exr:reals-epsilon-room.
:::

::: hint exr:reals-nested-implies-complete
Conserva la proprietà «$a_k$ non è un maggiorante di $A$, e $b_k$ lo è» mentre dimezzi l'intervallo. La proprietà archimedea rende $(b - a)/2^k$ più piccolo di qualsiasi $\varepsilon > 0$, quindi gli intervalli hanno in comune un solo punto $s$. Se qualche $a \in A$ avesse $a > s$, un intervallo corto $[a_k, b_k]$ intorno a $s$ darebbe $b_k < a$. Se un maggiorante $b$ fosse minore di $s$, allora $a_k > b$ per $k$ abbastanza grande, e $a_k$ sarebbe un maggiorante.
:::

::: hint exr:reals-rational-functions
Per la parte 1, il coefficiente direttore di $rp$ è il prodotto dei coefficienti direttori di $r$ e $p$. Per la parte 2, gli elementi positivi sono chiusi rispetto a somme e prodotti, e per ogni $f \neq 0$ esattamente uno tra $f$ e $-f$ è positivo; le regole da O1 a O4 seguono da questi due fatti. Per la parte 3, $t - n$ ha coefficiente direttore 1. Se $g$ fosse l'estremo superiore di $\mathbb{N}$, allora $g - 1$ sarebbe ancora un maggiorante.
:::

::: hint exr:reals-diagonal
Le cifre di $y$ sono 4 e 5, quindi la regola di troncamento della @sec:nested-intervals dà esattamente queste cifre per $y$. La regola di troncamento fornisce un solo sviluppo per ogni numero. Se $y = x_n$, i due sviluppi sarebbero uguali, ma differiscono alla $n$-esima cifra. Senza la condizione, $y = 0.1999\dots$ e $x_n = 0.2000\dots$ potrebbero essere lo stesso numero con due elenchi di cifre diversi.
:::

::: hint exr:reals-unique-outline
Per la parte 1, usa $\phi(0) = \phi(0 + 0)$ e $\phi(x) + \phi(-x) = \phi(0)$. Per la parte 2, prima $\phi(n) = n$ per $n \in \mathbb{N}$ per induzione, poi $n \phi(m/n) = \phi(m)$. Per la parte 3, se $x \ge 0$ allora $x = (\sqrt{x})^2$ e $\phi(x) = \phi(\sqrt{x})^2 \ge 0$. Se $\phi(x) < x$ per un certo $x$, scegli un razionale $q$ con $\phi(x) < q < x$ e applica $\phi$ a $q < x$.
:::

::: hint exr:reals-dedekind
Definisci $\alpha < \beta$ come $\alpha \subsetneq \beta$ e verifica prima O1: tra due tagli, uno contiene l'altro. L'opposto di $\alpha$ è l'insieme dei $p$ tali che esiste un razionale $r > 0$ con $-p - r \notin \alpha$. Definisci prima il prodotto tra tagli positivi, come nella @sec:constructions-of-r, ed estendilo ai segni. La dimostrazione di completezza usa l'unione dei tagli.
:::
