---
title: Soluzioni
source: content/A5-galois-theory/11-algebraic-closure/solutions.md
source_hash: "aaa879f9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:aclo-closed
1. Su $\mathbb{F}_2$, $x^2 + x + 1$ assume il valore 1 in 0 e in 1. Su $\mathbb{F}_5$, $a^4 = 1$ per $a \neq 0$, quindi $x^4 + 1$ assume i valori 1 e 2 e non ha radici. È comunque riducibile: $x^4 + 1 = (x^2 + 2)(x^2 + 3)$ in $\mathbb{F}_5[x]$.
2. $\mathbb{C}$ è algebricamente chiuso, quindi la condizione (1) è soddisfatta, e la condizione (3) segue per il @thm:aclo-closed-equiv. In $\mathbb{R}[x]$ il polinomio $x^2 + 1$ è irriducibile, poiché una scomposizione darebbe una radice reale.
3. $\alpha^2 - 1 = \sqrt[3]{2}$, quindi $(\alpha^2 - 1)^3 = 2$. Sviluppando si ottiene $x^6 - 3x^4 + 3x^2 - 3$, che ha $\alpha$ come radice.
:::

::: answer chk:aclo-closure
1. $\mathbb{C}$ no, poiché $\pi \in \mathbb{C}$ non è algebrico su $\mathbb{Q}(i)$. $\overline{\mathbb{Q}}$ sì: contiene $\mathbb{Q}(i)$, è algebrico su $\mathbb{Q}$ e quindi anche su $\mathbb{Q}(i)$, ed è algebricamente chiuso per la @prop:aclo-qbar-closed.
2. I polinomi monici sono $x$ e $x + 1$ di grado 1, e $x^2$, $x^2 + 1$, $x^2 + x$, $x^2 + x + 1$ di grado 2, e ciascuno ha la sua variabile. Nel campo $E_1$ la classe di $x_x$ è 0, quella di $x_{x+1}$ è 1, quella di $x_{x^2}$ è 0 e quella di $x_{x^2+1}$ è 1, poiché $x^2 + 1 = (x + 1)^2$. La classe di $x_{x^2+x}$ è 0 oppure 1, a seconda di $\mathfrak{m}$. La classe di $x_{x^2+x+1}$ non sta in $\mathbb{F}_2$, poiché $x^2 + x + 1$ non vi ha radici.
3. Occorre che $5$, $8$ e $9$ dividano $n!$. Il numero $5! = 120$ non è divisibile per 9, mentre $6! = 720 = 16 \cdot 45$ è divisibile per tutti e tre. Quindi $n = 6$.
:::

::: answer chk:aclo-countable
1. Sette numeri: $(\sqrt 3 - 1)/2 \approx 0.366$ da $2x^2 + 2x - 1$, $\sqrt 2 - 1 \approx 0.414$ da $x^2 + 2x - 1$, $1/2$ da $2x - 1$, $(\sqrt 5 - 1)/2 \approx 0.618$ da $x^2 + x - 1$, $\sqrt 2/2 \approx 0.707$ da $2x^2 - 1$, $\sqrt 3 - 1 \approx 0.732$ da $x^2 + 2x - 2$ e $(\sqrt{17} - 1)/4 \approx 0.781$ da $2x^2 + x - 2$.
2. $f = 2x - 1$ e $f' = 2$, quindi $M = 2$ e $c = 1/2$, con $d = 1$. Per $p/q = 1/3$: $|1/2 - 1/3| = 1/6$ e $c/q = 1/6$. La disuguaglianza vale, e con il segno di uguale.
3. $L = 0.110001000000000000000001000000\dots$, con una cifra 1 nelle posizioni 1, 2, 6 e 24. Per $n = 4$ si ha $n! = 24$ e $(n+1)! = 120$. Gli esponenti sono $96 - 120 = -24$ per $d = 4$ e $120 - 120 = 0$ per $d = 5$.
:::

::: answer chk:aclo-independence
1. Se $f(x^2, y^3) = 0$, allora il polinomio $f(X^2, Y^3)$ in $\mathbb{Q}[X, Y]$ è 0. Monomi distinti $X^aY^b$ di $f$ vanno in monomi distinti $X^{2a}Y^{3b}$, quindi $f = 0$. Con $u = x^2$, $v = y^3$ e $w = xy$, la relazione $w^6 = u^3v^2$ mostra che i tre sono dipendenti.
2. $\{x, y\}$ è indipendente, e $x + y \in \mathbb{Q}(x, y)$ è algebrico su $\mathbb{Q}(x, y)$. Per il @lem:aclo-adjoin, $\{x, y, x + y\}$ è dipendente. Il polinomio $x_3 - x_1 - x_2$ si annulla su di esso.
3. $S' = \{x\}$. L'elemento $t = xy$ appartiene a $\mathbb{Q}(x, y)$, quindi è algebrico su $K(S)$. Se fosse algebrico su $\mathbb{Q}(x)$, lo sarebbe anche $y = t/x$. Il polinomio $xY - t$ su $\mathbb{Q}(x, t)$ ha $y$ come radice.
:::

::: answer chk:aclo-bases
1. Il campo è $\mathbb{Q}(x, y, z)$, poiché $xy/z$ vi appartiene. Una base è $\{x, y, z\}$ e il grado di trascendenza è 3.
2. Le righe sono $(2x, -2y)$ e $(1, -1)$, con determinante $2y - 2x \neq 0$. Il rango è 2, quindi i due sono indipendenti. Infatti $x + y = (x^2 - y^2)/(x - y)$, quindi generano $\mathbb{Q}(x, y)$.
3. Una chiusura algebrica di $\mathbb{Q}(t)$ è numerabile per l'@exr:aclo-countable-closure, mentre $\mathbb{C}$ non lo è. In termini di gradi, questa chiusura ha grado di trascendenza 1 su $\mathbb{Q}$, mentre $\mathbb{C}$ ha grado di trascendenza non numerabile.
:::

::: answer chk:aclo-luroth
1. $t^3$ e $t + 1$ sono coprimi, quindi il grado è $\max(3, 1) = 3$. Per $(2t + 1)/(t - 3)$ si ha $ad - bc = -6 - 1 = -7 \neq 0$, quindi il grado è 1 e $\mathbb{Q}(u) = \mathbb{Q}(t)$.
2. Poniamo $s = t^2$. Allora $M = \mathbb{Q}(s^3, s^2 + s) \subseteq \mathbb{Q}(s)$. Il grado $[\mathbb{Q}(s) : M]$ divide $[\mathbb{Q}(s) : \mathbb{Q}(s^3)] = 3$ e $[\mathbb{Q}(s) : \mathbb{Q}(s^2 + s)] = 2$, quindi è 1. Dunque $u = t^2$.
3. $x = (1 - 1/9)/(1 + 1/9) = 4/5$ e $y = (2/3)/(10/9) = 3/5$. Con $t = q/p = 1/3$ la formula dà $(8, 6, 10)$, il doppio della terna $(4, 3, 5)$.
:::

## Esercizi

::: solution exr:aclo-real-algebraic
$x^2 + 1$ non ha radici in $A \subseteq \mathbb{R}$. Sia $\alpha \in \overline{\mathbb{Q}}$. Il suo coniugato $\bar\alpha$ è una radice dello stesso polinomio a coefficienti razionali, quindi $\bar\alpha \in \overline{\mathbb{Q}}$. Poiché $i \in \overline{\mathbb{Q}}$, i numeri reali $a = (\alpha + \bar\alpha)/2$ e $b = (\alpha - \bar\alpha)/2i$ appartengono a $\overline{\mathbb{Q}}$, quindi ad $A$. Allora $\alpha = a + bi \in A(i)$. Viceversa $A(i) \subseteq \overline{\mathbb{Q}}$. Quindi $\overline{\mathbb{Q}} = A(i)$ e $[\overline{\mathbb{Q}} : A] = 2$.
:::

::: solution exr:aclo-qpi
No: $\pi$ è trascendente per la @prop:aclo-hermite-lindemann. Quindi $\{\pi\}$ è una base di trascendenza e il grado di trascendenza è 1. L'applicazione $t \mapsto \pi$ è un isomorfismo $\mathbb{Q}(t) \to \mathbb{Q}(\pi)$, quindi $[\mathbb{Q}(\pi) : \mathbb{Q}(\pi^2)] = [\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$ per il @lem:aclo-rational-degree. Sì: anche $\pi^2$ è trascendente, quindi entrambi i campi sono isomorfi a $\mathbb{Q}(t)$.
:::

::: solution exr:aclo-basis-examples
1. Il campo è algebrico su $\mathbb{Q}(x, y, z)$, poiché $\sqrt{xy}$ è una radice di $X^2 - xy$ e $(x + y)/z$ appartiene a $\mathbb{Q}(x, y, z)$. Una base è $\{x, y, z\}$ e il grado è 3.
2. Il campo è algebrico su $\mathbb{Q}(x)$, quindi il grado è 1 con base $\{x\}$. Il campo coincide con $\mathbb{Q}(x^{1/6})$, poiché $x^{1/6} = x^{1/2}/x^{1/3}$, quindi $\{x^{1/6}\}$ è un'altra base.
3. Il campo contiene $x = ((x + y) + (x - y))/2$ e $y$, quindi è $\mathbb{Q}(x, y)$, di grado 2. Sia $\{x, y\}$ sia $\{x + y, x - y\}$ sono basi.
:::

::: solution exr:aclo-sin-one
Supponiamo che $\sin 1$ sia algebrico. Allora $\cos 1$ è una radice di $X^2 - (1 - \sin^2 1)$, i cui coefficienti sono algebrici, quindi $\cos 1 \in \overline{\mathbb{Q}}$ per la @prop:aclo-qbar-closed. Allora $e^i = \cos 1 + i \sin 1$ è algebrico. Ma $i$ è algebrico e non nullo, quindi $e^i$ è trascendente per la @prop:aclo-hermite-lindemann. Lo stesso ragionamento vale per $\cos 1$. Se $\ln 3$ fosse algebrico, sarebbe non nullo e $e^{\ln 3} = 3$ sarebbe trascendente.
:::

::: solution exr:aclo-fp-count
Un elemento di grado minore di 4 su $\mathbb{F}_2$ appartiene a un sottocampo proprio di $\mathbb{F}_{16}$, che è $\mathbb{F}_4$ oppure $\mathbb{F}_2$. Quindi ci sono $16 - 4 = 12$ elementi di grado esattamente 4. Un elemento il cui grado è un divisore proprio di 12 appartiene a $\mathbb{F}_{2^6}$ oppure a $\mathbb{F}_{2^4}$, la cui intersezione è $\mathbb{F}_{2^2}$. Quindi ci sono $4096 - (64 + 16 - 4) = 4020$ elementi di grado esattamente 12. Ogni polinomio irriducibile monico di grado 12 ne ha 12 come radici, quindi questi polinomi sono $4020/12 = 335$.
:::

::: solution exr:aclo-two-factorial
Sia $b \geq 2$, $q_n = b^{n!}$ e $p_n/q_n = \sum_{k=1}^{n} b^{-k!}$. Il resto della serie è positivo e al più
$$ \sum_{j \geq (n+1)!} b^{-j} = \frac{b}{b - 1}\,b^{-(n+1)!} \leq \frac{2}{q_n^{\,n+1}} . $$
La prima disuguaglianza è stretta, poiché la serie salta molte potenze. Dato $m$, prendiamo $n \geq m$. Poiché $q_n \geq 2$, $2/q_n^{n+1} \leq 1/q_n^n \leq 1/q_n^m$. Quindi $0 < |x - p_n/q_n| < 1/q_n^m$ con $q_n \geq 2$. Per $b = 2$ questa è la prima affermazione.
:::

::: solution exr:aclo-symmetric-independent
Sia $E = \mathbb{Q}(x + y, xy)$. Gli elementi $x$ e $y$ sono radici di $T^2 - (x + y)T + xy \in E[T]$, quindi $\mathbb{Q}(x, y)$ è algebrico su $E$. Per il punto 1 del @thm:aclo-degree-invariant l'insieme $\{x + y, xy\}$ contiene una base di trascendenza $B$ di $E$, e allora $\mathbb{Q}(x, y)$ è algebrico su $\mathbb{Q}(B)$. Quindi $B$ è una base di trascendenza di $\mathbb{Q}(x, y)$ e $|B| = 2$. Dunque $B = \{x + y, xy\}$, che è indipendente. Con tre variabili, $x_1, x_2, x_3$ sono le radici di $T^3 - e_1T^2 + e_2T - e_3$, e lo stesso ragionamento dà $|B| = 3$.
:::

::: solution exr:aclo-cone
Poniamo $R = \mathbb{Q}[x, y]$. Il quoziente $R[z]/(z^2 - x^2 - y^2)$ è un $R$-modulo libero con base $1, z$, quindi $R$ vi si immerge, e $x$ e $y$ sono indipendenti in $F$. Il campo $F$ è $\mathbb{Q}(x, y)(z)$ con $z^2 = x^2 + y^2$, algebrico su $\mathbb{Q}(x, y)$. Quindi $\operatorname{trdeg}_{\mathbb{Q}} F = 2$.

In $F$ si ha $z \neq 0$. Sia $u = x/z$ e $v = y/z$, quindi $u^2 + v^2 = 1$ e $F = \mathbb{Q}(z, u, v)$. Il campo $F$ è algebrico su $\mathbb{Q}(z, u)$, poiché $v^2 = 1 - u^2$, quindi $\{z, u\}$ è una base di trascendenza, e $u$ è trascendente su $K = \mathbb{Q}(z)$. Quindi $K(u, v)$ è il campo delle funzioni della circonferenza su $K$. Per la @prop:aclo-circle, $K(u, v) = K(t)$ con
$$ t = \frac{v}{1 + u} = \frac{y/z}{1 + x/z} = \frac{y}{z + x} . $$
Quindi $F = \mathbb{Q}(z, t)$. Questo campo ha grado di trascendenza 2 e due generatori, quindi $z$ e $t$ sono indipendenti e $F$ è puramente trascendente.
:::

::: solution exr:aclo-t-squared
Per $u = t^2$, il @lem:aclo-rational-degree con $f = t^2$, $g = 1$ dà grado 2 e polinomio minimo $X^2 - t^2$. Per $u = t^3/(t + 1)$, i polinomi $t^3$ e $t + 1$ sono coprimi, poiché $-1$ non è una radice di $t^3$. Il grado è $\max(3, 1) = 3$ e il polinomio minimo è $X^3 - u(X + 1) = X^3 - uX - u$. Per $u = (at + b)/(ct + d)$ con $ad - bc \neq 0$ numeratore e denominatore sono coprimi e $u \notin \mathbb{Q}$, quindi il grado è 1 e $\mathbb{Q}(u) = \mathbb{Q}(t)$. Se $ad - bc = 0$, allora $u$ è una costante oppure non è definito.
:::

::: solution exr:aclo-countable-closure
Sia $E/K$ algebrica con $K$ numerabile. L'anello $K[x]$ è numerabile, poiché un polinomio è un elenco finito di elementi di $K$ (@prop:card-finite-sequences). Ogni $\alpha \in E$ è una radice di un polinomio non nullo in $K[x]$, e ognuno di questi polinomi ha un numero finito di radici in $E$. Quindi $E$ è un'unione numerabile di insiemi finiti, ed è numerabile per la @prop:card-countable-union. Ciò vale per $\overline{\mathbb{F}}_p$ e $\overline{\mathbb{Q}}$, e per una chiusura algebrica di $\mathbb{Q}(t)$, poiché $\mathbb{Q}(t)$ è numerabile come insieme di quozienti di coppie di polinomi. Il campo $\mathbb{C}$ è non numerabile, quindi non è isomorfo a nessuno di essi.
:::

::: solution exr:aclo-compute
1. `Digits(30)` è `110001000000000000000001000000`. Le somme parziali sono $p_1/q_1 = 1/10$, $p_2/q_2 = 11/100$, $p_3/q_3 = 110001/10^6$ e $p_4/q_4 = 110001000000000000000001/10^{24}$.
2. L'esponente $d \cdot n! - (n+1)!$ vale, per $d = 2, 3, 4$: $0, 1, 2$ per $n = 1$; $-2, 0, 2$ per $n = 2$; $-12, -6, 0$ per $n = 3$; $-72, -48, -24$ per $n = 4$. Se l'esponente è $e$, la quantità sta tra $10^e$ e $2 \cdot 10^e$. Quindi è inferiore a $10^{-20}$ esattamente per $n = 4$ e $d = 2, 3, 4$.
3. `SqrtTwoMin(1000)` è $0.3431\dots = 6 - 4\sqrt 2$, raggiunto per $q = 2$. La limitazione è $1/(2\sqrt 2 + 1) = 0.2612\dots$, quindi la disuguaglianza vale con margine.
4. Con `Elementary(3, k)` e `PowerSum(3, 2)` il rango è 3, quindi il grado è 3. Il singolo polinomio $x^2 + y^2 + z^2$ dà rango 1 e grado 1.
:::

::: solution exr:aclo-lean
Il lemma dà un numero di Liouville per $m = 10$, con la condizione accessoria $2 \leq 10$ dimostrata da `norm_num`. Poi `Liouville.transcendental` lo trasforma in trascendenza su $\mathbb{Z}$.

```lean
example : Transcendental ℤ (liouvilleNumber 10) := by
  exact (liouville_liouvilleNumber (by norm_num)).transcendental
```
:::

::: solution exr:aclo-countable-construction
Ogni $E_n$ è finito su $E_{n-1}$, quindi l'unione $E$ è algebrico su $K$ per il @thm:fext-algebraic-tower. È un campo, come unione di una catena. Sia $f \in E[x]$ di grado almeno 1 e sia $\beta$ una radice di $f$ in un'estensione di $E$ (@cor:rquo-root-exists). Allora $\beta$ è algebrico su $E$, quindi su $K$, per il @thm:fext-algebraic-tower. Il suo polinomio minimo su $K$ è monico di grado almeno 1, quindi è $f_N$ per un certo $N$. Il polinomio $f_N$ si spezza su $E_N$ come $\prod_i (x - \gamma_i)$, e $\beta$ è una sua radice, quindi $\beta = \gamma_i$ per un certo $i$. Dunque $\beta \in E_N \subseteq E$ e $E$ è algebricamente chiuso.
:::

::: solution exr:aclo-cbrt2
Se $|\alpha - p/q| \geq 1$, la disuguaglianza vale. Altrimenti $|p/q| < \alpha + 1$. L'intero $p^3 - 2q^3$ non è 0, poiché $\alpha$ è irrazionale, quindi
$$ \Big|\alpha - \frac pq\Big| = \frac{|p^3 - 2q^3|}{q^3\,|p^2/q^2 + \alpha p/q + \alpha^2|} \geq \frac{1}{q^3\big((\alpha + 1)^2 + \alpha(\alpha + 1) + \alpha^2\big)} . $$
Il denominatore è $(3\alpha^2 + 3\alpha + 1)q^3 \approx 9{,}54\,q^3$, il che dà $0.105/q^3$. La dimostrazione del @thm:aclo-liouville usa $f = x^3 - 2$ e $M = 3(\alpha + 1)^2 \approx 15{,}32$, quindi dà solo $c \approx 0.065$. Il valore minimo effettivo di $q^3|\alpha - p/q|$ per $q \leq 2000$ è $0.2599$, per $p = q = 1$.
:::

::: solution exr:aclo-tower-additive
Gli insiemi sono disgiunti, poiché ogni elemento di $B$ appartiene a $L$ ed è algebrico su $L$, mentre $C$ è indipendente su $L$.

Indipendenza. Sia $f$ un polinomio su $K$ con $f(b_1, \dots, b_r, c_1, \dots, c_s) = 0$ per $b_i \in B$ e $c_j \in C$ distinti. Scriviamo $f = \sum_\gamma g_\gamma(X)\,Y^\gamma$ come somma su monomi $Y^\gamma$ nelle variabili $c$. Poiché $C$ è indipendente su $L$ e $g_\gamma(b) \in L$, tutti i $g_\gamma(b) = 0$. Poiché $B$ è indipendente su $K$, tutti i $g_\gamma = 0$. Quindi $f = 0$.

Algebricità. Gli elementi di $M$ algebrici su $K(B \cup C)$ formano un campo, che contiene $C$ e contiene $L$, poiché $L$ è algebrico su $K(B)$. Quindi contiene $L(C)$. Il campo $M$ è algebrico su $L(C)$, quindi è algebrico su $K(B \cup C)$ per il @thm:fext-algebraic-tower. Dunque $B \cup C$ è una base di trascendenza, e $|B \cup C| = |B| + |C|$ poiché l'unione è disgiunta.
:::

::: solution exr:aclo-c-subfield
Sia $B$ una base di trascendenza di $\mathbb{C}/\mathbb{Q}$. È infinita, poiché $\mathbb{C}$ non è numerabile. Prendiamo $b \in B$ e $B' = B \setminus \{b\}$, quindi $|B'| = |B|$. Sia $L'$ l'insieme dei numeri complessi algebrici su $\mathbb{Q}(B')$. $L'$ è algebricamente chiuso per la @prop:aclo-qbar-closed, e $B'$ è una base di trascendenza di $L'/\mathbb{Q}$. Quindi $\operatorname{trdeg}_{\mathbb{Q}} L' = |B'| = |B|$, e $L' \cong \mathbb{C}$ per la @prop:aclo-closed-isomorphic. Ma $b \notin L'$, poiché $b$ è trascendente su $\mathbb{Q}(B')$. Quindi $L'$ è un sottocampo proprio.
:::

::: solution exr:aclo-galois-qbar
Sia $F_n = \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$. Per ipotesi, $x^2 - p_{n+1}$ è il polinomio minimo di $\sqrt{p_{n+1}}$ su $F_n$. Costruiamo $\sigma_n \colon F_n \to F_n$ per induzione. Sia $\sigma_0$ l'identità di $\mathbb{Q}$. Dato $\sigma_n$, che fissa $p_{n+1}$, il @thm:splf-extension lo estende a $F_{n+1}$ con $\sqrt{p_{n+1}} \mapsto \varepsilon_{n+1}\sqrt{p_{n+1}}$. Ogni $\sigma_n$ è un automorfismo di $F_n$, e $\sigma_{n+1}$ estende $\sigma_n$. La loro unione è un automorfismo $\sigma$ di $F$. Successioni di segni diverse danno $\sigma$ diversi, e le successioni sono non numerabili.

Per il @thm:aclo-uniqueness con $L = C = \overline{\mathbb{Q}}$ e $K = F$, ogni $\sigma$ si estende a un omomorfismo $\tau \colon \overline{\mathbb{Q}} \to \overline{\mathbb{Q}}$. Il punto 2 si applica, poiché $\overline{\mathbb{Q}}$ è algebrico su $\sigma(F) = F$, quindi $\tau$ è un automorfismo. $\sigma$ diversi danno $\tau$ diversi.
:::

::: solution exr:aclo-luroth-subfield
Con $w = t + 1/t$ si ha $a = t^2 + t^{-2} = w^2 - 2$ e $b = t^3 + t^{-3} = w^3 - 3w = w(a - 1)$. Quindi $M \subseteq \mathbb{Q}(w)$, e $w = b/(a - 1) \in M$, poiché $a \neq 1$. Quindi $M = \mathbb{Q}(w)$ con $u = t + 1/t = (t^2 + 1)/t$, e $[\mathbb{Q}(t) : M] = 2$ per il @lem:aclo-rational-degree. In generale il @thm:aclo-luroth dà $M = \mathbb{Q}(u)$ con $u \notin \mathbb{Q}$. Allora $u$ è trascendente per il @lem:aclo-rational-degree, e $\mathbb{Q}(u) \cong \mathbb{Q}(t)$ per la @prop:fext-transcendental.
:::

::: solution exr:aclo-liouville-1844
Sia $x = \sum_k a_k 10^{-k!}$ e sia $p_n/q_n$ la somma parziale fino a $n$, con $q_n = 10^{n!}$. Il resto è positivo e al più $2\sum_{k > n} 10^{-k!} < 4 \cdot 10^{-(n+1)!} = 4/q_n^{n+1}$. Poiché $q_n \geq 10$, ciò è minore di $1/q_n^n$, e si applica il ragionamento dell'@ex:aclo-liouville-constant. Lo sviluppo decimale di $x$ ha la cifra $a_k$ nella posizione $k!$ e 0 altrove, senza 9, quindi successioni diverse danno numeri diversi. Le successioni a valori in $\{1, 2\}$ formano un insieme non numerabile, quindi i numeri di Liouville sono non numerabili.

Per la densità, sia $x$ un numero di Liouville e $r = a/b$ razionale con $b \geq 1$. Dato $m$, prendiamo $p/q$ con $0 < |x - p/q| < 1/q^n$, dove $n$ è abbastanza grande perché $2^{n - m} \geq b^m$. Allora $x + r - (pb + aq)/(qb) = x - p/q$, e $1/q^n \leq 1/(qb)^m$, poiché $q^{n-m} \geq 2^{n-m} \geq b^m$. Quindi $x + r$ è un numero di Liouville. I numeri $x + r$, con $r \in \mathbb{Q}$, sono densi in $\mathbb{R}$.
:::

::: solution exr:aclo-cantor-1874
Un polinomio di altezza $N$ ha $n \leq N$ e $|a_i| \leq N$, quindi ce n'è un numero finito. Le radici dei polinomi di altezza al più $N$ formano un insieme finito, ed elencando questi insiemi per $N = 1, 2, \dots$ si elencano tutti i numeri algebrici reali.

Altezza 1: $x$, con radice 0. Altezza 2: $x - 1$ e $x + 1$, con radici $\pm 1$; il polinomio $x^2$ è riducibile. Altezza 3: $x \pm 2$ e $2x \pm 1$, con radici $\pm 2$ e $\pm 1/2$, e $x^2 + 1$ senza radici reali. I polinomi $x^2 - 1$, $x^2 \pm x$ e $x^3$ sono riducibili, e $2x^2$ non è primitivo. L'altezza 4 dà 12 numeri reali: $\pm 3$ e $\pm 1/3$ da $x \pm 3$ e $3x \pm 1$, $\pm\sqrt 2$ da $x^2 - 2$, $\pm \sqrt 2/2$ da $2x^2 - 1$, e $(\pm 1 \pm \sqrt 5)/2$ da $x^2 \pm x - 1$.
:::
