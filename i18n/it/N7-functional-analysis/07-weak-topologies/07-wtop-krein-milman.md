---
title: Punti estremi e teorema di Krein-Milman
source: content/N7-functional-analysis/07-weak-topologies/07-wtop-krein-milman.md
source_hash: "d531205e"
translator: agent
reviewed_by: ""
---

Un poligono convesso è l'inviluppo convesso dei suoi vertici, e un disco è l'inviluppo convesso della sua circonferenza. In entrambi i casi l'insieme è l'inviluppo convesso dei punti che non stanno all'interno di un segmento dell'insieme. Questa sezione estende questa descrizione agli insiemi convessi compatti nelle topologie debole e debole\*.

::: definition def:wtop-extreme (Punto estremo)
Sia $A$ un sottoinsieme convesso di uno spazio vettoriale. I **punti estremi di un insieme convesso** $A$ sono i punti $u \in A$ con la seguente proprietà: se $u = (1 - t) y + t z$ con $y, z \in A$ e $0 < t < 1$, allora $y = z = u$. Scriviamo $\operatorname{ext} A$ per l'insieme dei punti estremi di $A$.
:::

::: lean def:wtop-extreme
:::

Basta verificare il caso $t = \frac12$, come nella @sec:bsp-isomorphism. Se $u = (1 - t) y + t z$ con $y \ne z$ e $t \le \frac12$, allora $u$ è il punto medio di $y$ e $y + 2t (z - y)$, che stanno nel segmento da $y$ a $z$. Il caso $t > \frac12$ è identico con $y$ e $z$ scambiati.

La @fig:wtop-extreme mostra tre insiemi. I punti estremi di un poligono convesso sono i suoi vertici. Quelli di un disco chiuso sono i punti della sua circonferenza. Per il semidisco chiuso $\{ x^2 + y^2 \le 1, \ y \ge 0 \}$ sono i punti della semicirconferenza superiore, inclusi i due estremi $(\pm 1, 0)$. Gli altri punti del diametro sono punti medi di due punti del diametro.

::: figure fig:wtop-extreme {fig=n7-wtop-extreme width=0.95}
Un poligono convesso, un disco chiuso e un semidisco chiuso, con i rispettivi punti estremi disegnati in grassetto: i cinque vertici, la circonferenza intera, e la semicirconferenza superiore con i suoi due estremi.
:::

L'algoritmo seguente trova i punti estremi dell'inviluppo convesso di un insieme finito del piano. Ordina i punti, e tiene un punto solo dove il bordo gira strettamente a sinistra.

::: algorithm alg:wtop-extreme (Punti estremi di un insieme finito nel piano)
1. in ingresso i punti $p_1, \dots, p_n$ di $\mathbb{R}^2$, ordinati per la prima e poi per la seconda coordinata, con i punti ripetuti rimossi
2. per la catena inferiore, scorri i punti in ordine. Prima di aggiungere un punto $q$, togli l'ultimo punto $b$ della catena finché $a, b, q$ non girano strettamente a sinistra, cioè finché $(b - a) \times (q - b) \le 0$; qui $a$ è il punto che precede $b$
3. costruisci la catena superiore nello stesso modo, con i punti in ordine inverso
4. restituisci le due catene unite, senza ripetere gli estremi
:::

```go file=examples/N7/weak/weak.go region=hull
chain := func(pts []Point) []Point {
    c := make([]Point, 0, len(pts))
    for _, q := range pts {
        for len(c) >= 2 && cross(c[len(c)-2], c[len(c)-1], q) <= 0 {
            c = c[:len(c)-1]
        }
        c = append(c, q)
    }
    return c
}
lower := chain(pts)
slices.Reverse(pts)
upper := chain(pts)
hull := append(lower[:len(lower)-1], upper[:len(upper)-1]...)
```

Un punto che l'algoritmo toglie sta nel triangolo di altri tre punti, o su un segmento tra due di essi, quindi non è estremo. I punti che tiene sono i vertici del poligono convesso $\operatorname{conv} \{ p_1, \dots, p_n \}$.

## Il teorema di Krein-Milman

Il **teorema di Krein-Milman** descrive gli insiemi convessi compatti nelle topologie debole e debole\* tramite i loro punti estremi, come fanno le figure della @fig:wtop-extreme nel piano.

::: theorem thm:wtop-krein-milman (Teorema di Krein-Milman)
Sia $X$ uno spazio normato e sia $A$ un insieme convesso non vuoto che è compatto in $X$ con la topologia debole, o in $X^*$ con la topologia debole\*. Allora $A$ ha un punto estremo, e $A$ è la chiusura di $\operatorname{conv}(\operatorname{ext} A)$ nella stessa topologia.
:::

::: proof
Sia $E$ lo spazio con la topologia del teorema, e sia $\Lambda$ lo spazio $X^*$ nel primo caso e l'insieme delle applicazioni $f \mapsto f(x)$ con $x \in X$ nel secondo caso. Usiamo tre fatti.

- Ogni $\psi \in \Lambda$ è lineare e continua su $E$, e l'addizione e la moltiplicazione per scalari sono continue su $E$. Quindi la chiusura di un insieme convesso è convessa, come nella Sezione 7.3, con le reti al posto delle successioni.
- Se $p \ne q$ in $E$, qualche $\psi \in \Lambda$ soddisfa $\psi(p) \ne \psi(q)$ (Sezioni 7.2 e 7.4).
- Se $C \subseteq E$ è convesso e chiuso in $E$, e $p \notin C$, qualche $\psi \in \Lambda$ soddisfa $\psi(p) > \sup_C \psi$. Nel secondo caso questo è l'@eq:wtop-separation. Nel primo caso $C$ è chiuso in norma, poiché la topologia debole è meno fine, e si applica il @cor:hahn-closed-convex. Quel corollario si basa sul @thm:hahn-separation-strict.

Chiamiamo un insieme chiuso non vuoto $F \subseteq A$ una faccia di $A$ se $y, z \in A$, $0 < t < 1$ e $(1 - t) y + t z \in F$ implicano $y, z \in F$. Una faccia $\{ u \}$ formata da un solo punto è la stessa cosa di un punto estremo $u$.

Passo 1. Sia $F$ una faccia e $\psi \in \Lambda$. Il sottoinsieme chiuso $F$ di $A$ è compatto, quindi $\psi$ raggiunge un valore massimo $M$ su $F$, e $F_\psi = \{ u \in F : \psi(u) = M \}$ è non vuoto e chiuso. È una faccia. Se $(1 - t) y + t z \in F_\psi$ con $y, z \in A$, allora $y, z \in F$, quindi $\psi(y), \psi(z) \le M$, e $(1 - t) \psi(y) + t \psi(z) = M$ impone $\psi(y) = \psi(z) = M$.

Passo 2. Ordina le facce per inclusione. L'intersezione di una catena di facce è non vuota, per la proprietà dell'intersezione finita degli insiemi chiusi dello spazio compatto $A$ (@thm:tcpt-fip), ed è una faccia. Per il lemma di Zorn (@thm:cho-zorn), con l'ordine invertito, esiste una faccia minimale $F$. Se $F$ avesse due punti $p \ne q$, prendi $\psi \in \Lambda$ con $\psi(p) < \psi(q)$. La faccia $F_\psi$ del passo 1 sta in $F$ e non contiene $p$, in contraddizione con la minimalità di $F$. Quindi $F = \{ u \}$, e $u$ è un punto estremo di $A$.

Passo 3. Sia $A_0$ la chiusura di $\operatorname{conv}(\operatorname{ext} A)$ in $E$. È convessa, e $A_0 \subseteq A$, poiché $A$ è convessa e chiusa nello spazio di Hausdorff $E$ (per il @thm:tcpt-compact-closed). Supponi che $p \in A \setminus A_0$, e prendi $\psi \in \Lambda$ con $\psi(p) > \sup_{A_0} \psi$. La faccia $A_\psi$ del passo 1 è compatta e convessa. Il passo 2, applicato ad $A_\psi$ al posto di $A$, dà un punto estremo $u$ di $A_\psi$. È un punto estremo di $A$: se $u = (1 - t) y + t z$ con $y, z \in A$, allora $y, z \in A_\psi$, poiché $A_\psi$ è una faccia di $A$, quindi $y = z = u$. Dunque $u \in A_0$. Ma $\psi(u) = \max_A \psi \ge \psi(p) > \sup_{A_0} \psi$, e questo è assurdo. Perciò $A_0 = A$.
:::

::: lean thm:wtop-krein-milman
:::

La @fig:wtop-krein-milman mostra i passi per un insieme nel piano. Con il teorema di Banach-Alaoglu, il teorema si applica a $\overline{B}_{X^*}$ per ogni spazio normato $X$. In uno spazio riflessivo si applica a $\overline{B}_X$ per il @thm:wtop-reflexive-ball.

::: figure fig:wtop-krein-milman {fig=n7-wtop-krein-milman width=0.95}
A sinistra: l'inviluppo convesso $A$ di un disco e di un punto fuori dal disco. I suoi punti estremi sono il punto e l'arco lontano della circonferenza, disegnati in grassetto, e $A$ è il loro inviluppo convesso. A destra: un funzionale $\psi$, le sue linee di livello, e la faccia $A_\psi$ dove $\psi$ è massima su $A$. Qui $A_\psi$ è un segmento del bordo, e i suoi due estremi sono punti estremi di $A$.
:::

## Punti estremi di alcune palle unitarie

::: proposition prop:wtop-extreme-ck (La palla duale di $C(K)$)
Sia $K$ uno spazio compatto di Hausdorff. I punti estremi di $\overline{B}_{C(K)^*}$ sono le misure $\delta_t$ e $-\delta_t$ per $t \in K$.
:::

::: proof
Sia $\delta_t = \frac12 (\mu + \nu)$ con $|\mu|(K), |\nu|(K) \le 1$. Allora $1 = \frac12 (\mu(\{t\}) + \nu(\{t\}))$ con $|\mu(\{t\})|, |\nu(\{t\})| \le 1$, quindi $\mu(\{t\}) = \nu(\{t\}) = 1$. Allora $|\mu|(K \setminus \{t\}) \le 1 - 1 = 0$, quindi $\mu = \delta_t$, e nello stesso modo $\nu = \delta_t$. Quindi $\delta_t$ è estremo, e lo è anche $-\delta_t$.

Viceversa, sia $\mu$ estremo. Se $|\mu|(K) < 1$, allora $\mu$ è il punto medio di $\mu \pm \varepsilon \delta_s$ per ogni $s \in K$ e $\varepsilon = 1 - |\mu|(K)$. Quindi $|\mu|(K) = 1$. Sia $U$ aperto e supponi che $a = |\mu|(U)$ con $0 < a < 1$. Sia $\mu_U(D) = \mu(D \cap U)$ per gli insiemi di Borel $D$, e definisci $\mu_{K \setminus U}$ nello stesso modo. Allora
$$ \mu = a \, \frac{\mu_U}{a} + (1 - a) \, \frac{\mu_{K \setminus U}}{1 - a} , $$
e le due misure a destra hanno norma $1$ e sono diverse. Quindi ogni insieme aperto ha $|\mu|(U) \in \{ 0, 1 \}$. Se ogni punto di $K$ avesse un intorno aperto $U$ con $|\mu|(U) = 0$, un numero finito di questi intorni ricoprirebbe $K$, e $|\mu|(K) = 0$. Quindi un certo $t$ soddisfa $|\mu|(U) = 1$ per ogni aperto $U \ni t$. La misura $|\mu|$ è esternamente regolare (@def:rmk-radon), quindi $|\mu|(\{t\}) = 1$ e $|\mu|(K \setminus \{t\}) = 0$. Dunque $\mu = \mu(\{t\}) \, \delta_t$ con $|\mu(\{t\})| = 1$.
:::

::: lean prop:wtop-extreme-ck
:::

Con scalari complessi, la stessa dimostrazione mostra che i punti estremi sono le misure $a \, \delta_t$ con $t \in K$, $a \in \mathbb{C}$ e $|a| = 1$. Nella prima parte, $1$ è un punto estremo del disco unitario chiuso di $\mathbb{C}$, quindi di nuovo $\mu(\{t\}) = \nu(\{t\}) = 1$.

Per il @thm:wtop-alaoglu e il @thm:wtop-krein-milman, $\overline{B}_{C(K)^*}$ è la chiusura debole\* delle combinazioni $\sum_i b_i \delta_{t_i}$ con $\sum_i |b_i| \le 1$. Quindi ogni misura finita con variazione totale al più $1$ è un limite debole\* di una rete di misure con un numero finito di atomi, così come la misura di Lebesgue è limite delle somme di Riemann della Sezione 7.4.

::: proposition prop:wtop-c0-not-dual (Spazi che non sono duali)
1. Per ogni spazio normato $Y$, la palla $\overline{B}_{Y^*}$ ha un punto estremo.
2. Le palle unitarie chiuse di $c_0$ e di $L^1[0, 1]$ non hanno punti estremi.
3. Né $c_0$ né $L^1[0, 1]$ è isomorfo isometricamente al duale di uno spazio normato.
:::

::: proof
La parte 1 segue dal @thm:wtop-alaoglu e dal @thm:wtop-krein-milman. Per $c_0$, la parte 2 è dimostrata nella @sec:bsp-isomorphism, e la @fig:wtop-ball-c0 richiama il ragionamento. In $L^1[0, 1]$, sia $\lVert f \rVert_1 < 1$. Allora $f$ è il punto medio delle funzioni $f + \varepsilon$ e $f - \varepsilon$, con la costante $\varepsilon = 1 - \lVert f \rVert_1$. Sia $\lVert f \rVert_1 = 1$. La funzione $I(s) = \int_0^s |f|$ è continua, con $I(0) = 0$ e $I(1) = 1$, quindi $I(s) = \frac12$ per qualche $s$. Sia $f_1 = 2 f \mathbb{1}_{[0, s]}$ e $f_2 = 2 f \mathbb{1}_{(s, 1]}$, con le funzioni indicatrici dei due intervalli. Allora $\lVert f_1 \rVert_1 = \lVert f_2 \rVert_1 = 1$, $f_1 \ne f_2$, e $f = \frac12 (f_1 + f_2)$.

Per la parte 3, un isomorfismo isometrico $V$ di $Z$ su $Y^*$ manda $\overline{B}_Z$ su $\overline{B}_{Y^*}$ e conserva le combinazioni convesse. Quindi manda punti estremi in punti estremi, e le parti 1 e 2 mostrano che $Z$ non è né $c_0$ né $L^1[0, 1]$.
:::

::: lean prop:wtop-c0-not-dual
:::

::: figure fig:wtop-ball-c0 {fig=n7-wtop-ball-c0 width=0.95}
Un punto $x$ della palla unitaria di $c_0$, disegnato con le sue prime dodici coordinate, che tendono a $0$. In una posizione $N$ con $|x_N| < \frac12$, i punti $x + \frac12 e_N$ e $x - \frac12 e_N$ differiscono da $x$ solo nella coordinata $N$, e restano nella palla. Quindi $x$ è il punto medio di un segmento nella palla.
:::

## La dimostrazione di De Branges del teorema di Stone-Weierstrass

N3 ha dimostrato il teorema di Stone-Weierstrass con approssimazioni polinomiali della radice quadrata (@thm:sw-stone-weierstrass). De Branges trovò nel 1959 una dimostrazione tramite le misure che si annullano sull'algebra [@debranges1959].

::: theorem thm:wtop-de-branges (Stone-Weierstrass tramite punti estremi)
Sia $K$ uno spazio compatto di Hausdorff, e sia $\mathcal{A}$ una sottoalgebra di $C(K)$ che contiene le costanti e separa i punti di $K$. Allora $\mathcal{A}$ è densa in $C(K)$.
:::

::: proof
Sia $W$ l'insieme delle $\mu \in \overline{B}_{C(K)^*}$ tali che $\int g \, d\mu = 0$ per ogni $g \in \mathcal{A}$. È convesso e chiuso nella topologia debole\*, quindi è compatto nella topologia debole\* per il @thm:wtop-alaoglu. Supponiamo che $\mathcal{A}$ non sia densa, e sia $u \notin \overline{\mathcal{A}}$. Per il @cor:hahn-closed-convex esiste $f \in C(K)^*$ tale che $\sup_{\overline{\mathcal{A}}} f < f(u)$. Poiché $\overline{\mathcal{A}}$ è un sottospazio, $f = 0$ su di esso, quindi $f / \lVert f \rVert$ è un punto di $W$ diverso da $0$. Per il @thm:wtop-krein-milman, $W$ non è la chiusura di $\operatorname{conv} \{ 0 \}$, dunque $W$ ha un punto estremo $\mu \ne 0$. Allora $|\mu|(K) = 1$, altrimenti $\mu$ starebbe nel segmento da $0$ a $\mu / |\mu|(K)$ contenuto in $W$.

Sia $h \in \mathcal{A}$ con $\lVert h \rVert_\infty \le 1$, e sia $g = \frac14 (h + 2)$, quindi $g \in \mathcal{A}$ e $\frac14 \le g \le \frac34$. Sia $a = \int g \, d|\mu|$, quindi $\frac14 \le a \le \frac34$. Le misure $\mu_1 = g \mu / a$ e $\mu_2 = (1 - g) \mu / (1 - a)$ hanno norma $1$, per la @prop:radn-density-parts. Stanno in $W$, poiché $\int v g \, d\mu = 0$ per $v \in \mathcal{A}$, dato che $v g \in \mathcal{A}$. E $\mu = a \mu_1 + (1 - a) \mu_2$. Poiché $\mu$ è estremo, $\mu_1 = \mu$, quindi $(g - a) \mu = 0$ e $\int |g - a| \, d|\mu| = 0$. Dunque $|\mu|$ è $0$ sull'insieme aperto $\{ g \ne a \}$, dove $h$ differisce dalla costante $4 a - 2$.

Per ogni $h$ di questo tipo, sia $r_h = 4 a - 2$, e sia $P$ l'insieme dei punti $t$ con $h(t) = r_h$ per ogni $h$ di questo tipo. Il complementare di $P$ è un'unione di insiemi aperti di misura $|\mu|$ nulla. Ogni sottoinsieme compatto del complementare sta nell'unione di un numero finito di essi, quindi ha misura $0$, e $|\mu|(K \setminus P) = 0$ per la regolarità interna (@def:rmk-radon). Quindi $P$ non è vuoto. Ogni $h$ è costante su $P$, e $\mathcal{A}$ separa i punti, quindi $P = \{ t \}$ per un punto $t$. Allora $|\mu| = \delta_t$, e $\mu = \pm \delta_t$. Ma $1 \in \mathcal{A}$ e $\int 1 \, d\mu = \pm 1 \ne 0$. Questa contraddizione mostra che $\mathcal{A}$ è densa.
:::

::: lean thm:wtop-de-branges
:::

La dimostrazione non dà un'approssimazione esplicita. Dimostra che un funzionale che si annulla su $\mathcal{A}$ si annulla su $C(K)$, e i punti estremi rendono la misura così semplice che lo si vede subito. In N3 serviva uno spazio metrico compatto, mentre questa dimostrazione funziona su ogni spazio compatto di Hausdorff.

::: check chk:wtop-krein-milman
1. Trova i punti estremi del triangolo con vertici $(0, 0)$, $(1, 0)$, $(0, 1)$, e del quadrato $[0, 1]^2$.
2. Il disco aperto in $\mathbb{R}^2$ è l'inviluppo convesso dei suoi punti estremi? Quale ipotesi del @thm:wtop-krein-milman non è soddisfatta?
3. Sia $K = \{ 1, 2 \}$. Allora $C(K)^* = \mathbb{R}^2$ con la norma $|\nu_1| + |\nu_2|$. Disegna la sua palla unitaria e verifica la @prop:wtop-extreme-ck.
:::
