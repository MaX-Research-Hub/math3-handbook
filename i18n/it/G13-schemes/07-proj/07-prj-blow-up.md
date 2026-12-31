---
title: Lo scoppiamento di un sottoschema chiuso
source: content/G13-schemes/07-proj/07-prj-blow-up.md
source_hash: "31f2467a"
translator: agent
reviewed_by: ""
---

## L'algebra di Rees dà uno schema

Per scoppiare il piano nell'origine, G7 prende la chiusura del grafico di $(x, y) \mapsto (x : y)$. Per un ideale $I = (f_0, \dots, f_r)$ di un anello $A$ vogliamo nello stesso modo la chiusura del grafico di $q \mapsto (f_0(q) : \dots : f_r(q))$. Le relazioni omogenee tra i $f_i$ a coefficienti in $A$ sono le relazioni tra gli elementi $f_it$ dell'[[rees-algebra|algebra di Rees]] $A[It] = \bigoplus_{n \ge 0} I^nt^n$ (@def:acmp-rees-algebra). Quindi l'algebra di Rees è l'anello delle funzioni di questa chiusura. Dipende solo da $I$, e $I$ può avere un numero infinito di generatori.

::: definition def:prj-blow-up (Scoppiamento di un sottoschema chiuso) {lean="none: Mathlib has no blow-ups"}
Sia $X = \operatorname{Spec} A$ e sia $Z = \operatorname{Spec} A/I$ un sottoschema chiuso. Lo **scoppiamento di un sottoschema chiuso** $Z$ di $X$ è il morfismo
$$ b : \operatorname{Bl}_Z X = \operatorname{Proj} A[It] \to X . $$ {#eq:prj-blow-up}
Il sottoschema chiuso $E = b^{-1}(Z) = Z \times_X \operatorname{Bl}_Z X$ è il **divisore eccezionale di uno scoppiamento**.
:::

Per $f \in I$ sia $A[I/f]$ il sottoanello di $A_f$ generato dall'immagine di $A$ e dalle frazioni $a/f$ con $a \in I$.

::: proposition prop:prj-blow-up-pieces (I pezzi di uno scoppiamento) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
1. Gli insiemi $D_+(ft)$ ricoprono $\operatorname{Bl}_Z X$ al variare di $f$ tra i generatori di $I$, e $D_+(ft) = \operatorname{Spec} A[I/f]$.
2. In $A[I/f]$ l'elemento $f$ non è un divisore dello zero, e $I \cdot A[I/f] = f \cdot A[I/f]$. Quindi $E$ è dato su $D_+(ft)$ dall'unica equazione $f = 0$.
3. Il morfismo $b$ è un isomorfismo sopra $X \setminus Z$, e $b^{-1}(X \setminus Z)$ è denso in $\operatorname{Bl}_Z X$.
4. Abbiamo $E = \operatorname{Proj} \bigoplus_n I^n/I^{n + 1}$.
5. Se $I$ è generato da $r + 1$ elementi, allora $\operatorname{Bl}_Z X$ è un sottoschema chiuso di $\mathbb{P}^r_A$ su $A$. Quindi $b$ è proiettivo e proprio.
:::

::: proof
1. Gli elementi $ft$ generano l'ideale $S_+$ di $S_\bullet = A[It]$, quindi i $D_+(ft)$ ricoprono. Un elemento di $S_{(ft)}$ è $at^n/(ft)^n$ con $a \in I^n$. Lo mandiamo in $a/f^n \in A_f$. È $0$ in $S_{(ft)}$ esattamente quando $f^ma = 0$ per qualche $m$, e ciò avviene esattamente quando $a/f^n = 0$ in $A_f$. Quindi l'applicazione è iniettiva e la sua immagine è l'insieme di tutti gli $a/f^n$ con $a \in I^n$. Questo è $A[I/f]$.
2. In $A_f$ l'elemento $f$ è un'unità, quindi non è un divisore dello zero in un sottoanello. Per $a \in I$ abbiamo $a = f \cdot (a/f)$.
3. Sopra $D(a)$ con $a \in I$ l'ideale diventa tutto l'anello, e per la @prop:prj-base-change otteniamo $\operatorname{Proj} A_a[t] = \operatorname{Spec} A_a$. Questi insiemi ricoprono $X \setminus Z$. Su $D_+(ft)$ la controimmagine di $X \setminus Z$ è $D(f)$ per la parte 2. È denso poiché $f$ non è un divisore dello zero: se $D(fh) = \emptyset$, allora $fh$ è nilpotente, quindi $h$ è nilpotente.
4. Questa è la @prop:prj-base-change per $A \to A/I$, poiché $I^n \otimes_A A/I = I^n/I^{n + 1}$.
5. Per generatori $f_0, \dots, f_r$ l'omomorfismo $A[x_0, \dots, x_r] \to A[It]$ con $x_i \mapsto f_it$ è suriettivo. Usa la @prop:prj-maps e il @thm:prj-projective-proper.
:::

Per un sottoschema chiuso $Z$ di uno schema qualsiasi $X$ i pezzi si incollano. Per un aperto affine $U = \operatorname{Spec} A$ e $g \in A$ abbiamo $A[It]_g = A_g[I_gt]$, quindi lo scoppiamento di $U$ si restringe allo scoppiamento di $D(g)$. Per due aperti affini $U$ e $U'$ l'intersezione è ricoperta da insiemi della forma $D(g)$ in $U$ e della forma $D(g')$ in $U'$. Su un tale insieme entrambi gli scoppiamenti sono lo scoppiamento dello stesso anello rispetto allo stesso ideale. Queste identificazioni coincidono su insiemi più piccoli, e ottieni $b : \operatorname{Bl}_Z X \to X$ ed $E$ (@thm:lrs-glue-spaces).

L'ideale conta meno di quanto potresti pensare. L'algebra di Rees di $I^d$ è la parte di $A[It]$ nei gradi divisibili per $d$, quindi per la @prop:prj-veronese gli ideali $I$ e $I^d$ hanno lo stesso scoppiamento. Ma $(x, y)$ e $(x^2, y)$, con lo stesso insieme degli zeri, hanno scoppiamenti diversi (@ex:prj-two-blow-ups). Se $I$ è nilpotente, tutti i $D_+(ft)$ sono vuoti, e quindi lo è anche lo scoppiamento. Lo scoppiamento ha una proprietà universale: è il modo migliore di rendere $I$ localmente generato da un elemento che non è un divisore dello zero. È enunciata e dimostrata nel Capitolo 9, insieme ai fibrati in rette.

## Trasformate strette e lo scoppiamento di G7

::: proposition prop:prj-strict (La trasformata stretta) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
Sia $Y = \operatorname{Spec} A/J$ un sottoschema chiuso di $X = \operatorname{Spec} A$. Allora $\operatorname{Bl}_{Y \cap Z} Y$ è un sottoschema chiuso di $\operatorname{Bl}_Z X$. Su $D_+(ft)$ il suo ideale è il nucleo di $A[I/f] \to (A/J)_f$. È il più piccolo sottoschema chiuso di $\operatorname{Bl}_Z X$ che contiene $b^{-1}(Y \setminus Z)$.
:::

::: proof
Sia $\bar{I} = (I + J)/J$, l'ideale di $Y \cap Z = Y \times_X Z$ in $A/J$. L'omomorfismo $A[It] \to (A/J)[\bar{I}t]$ è suriettivo, quindi la @prop:prj-maps dà un'immersione chiusa tra gli scoppiamenti. Su $D_+(ft)$ essa è data da $A[I/f] \to (A/J)[\bar{I}/f] \subseteq (A/J)_f$, e questo dà il nucleo. L'insieme $D_+(ft) \setminus E$ è $D(f) = \operatorname{Spec} A_f$, e lì $Y \setminus Z$ è $\operatorname{Spec} (A/J)_f$. Un sottoschema chiuso di $D_+(ft)$ con ideale $K$ lo contiene esattamente quando $K$ va in $0$ in $(A/J)_f$. Quindi il nucleo è il più grande $K$ possibile.
:::

Questo sottoschema chiuso è la *trasformata stretta* di $Y$. Per un sottoschema chiuso $Y$ di uno schema qualsiasi $X$ le trasformate strette sugli aperti affini di $X$ si incollano, come gli scoppiamenti. La trasformata stretta non è $b^{-1}(Y)$, che contiene l'intera fibra sopra ogni punto di $Y \cap Z$. Per una curva $C$ passante per un punto liscio $p$ di una superficie e $Z = \{p\}$ essa coincide con la trasformata stretta della @def:blw-transforms, per la proposizione seguente.

::: proposition prop:prj-blow-up-g7 (Accordo con G7) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
Sia $k$ algebricamente chiuso, sia $X \subseteq \mathbb{P}^n$ una varietà quasi-proiettiva con lo schema $W$ del @thm:schm-varieties, e sia $p \in X$. Allora $\operatorname{Bl}_{\{p\}} W$, con il punto ridotto $\{p\}$, è lo schema della varietà che la @def:blw-variety chiama lo scoppiamento di $X$ in $p$. Le proiezioni su $X$ coincidono.
:::

::: proof
Le due costruzioni sono locali su $X$, e tutte e due sono l'identità sopra $X \setminus \{p\}$. Quindi possiamo sostituire $X$ con un intorno aperto affine $U$ di $p$ in uno spazio affine $\mathbb{A}^n \subseteq \mathbb{P}^n$ con $p$ come origine. Sia $A = k[U]$. Le coordinate $x_1, \dots, x_n$ generano l'ideale $\mathfrak{m}$ di $p$ in $A$. In G7 lo scoppiamento è la chiusura $\widetilde{U}$ dell'insieme di tutti i $(q, (x_1(q) : \dots : x_n(q)))$ con $q \in U \setminus \{p\}$ in $U \times \mathbb{P}^{n - 1}$.

Per la @prop:prj-blow-up-pieces lo schema $B = \operatorname{Bl}_{\{p\}} \operatorname{Spec} A$ è un sottoschema chiuso di $\mathbb{P}^{n - 1}_A = \operatorname{Spec} A \times_k \mathbb{P}^{n - 1}_k$, e le sue coordinate sono gli $x_it$. Sul pezzo $x_j \ne 0$ le coordinate omogenee $x_i/x_j$ di un punto sopra $q \ne p$ sono i valori $x_i(q)/x_j(q)$. Quindi i punti chiusi di $B$ sopra $U \setminus \{p\}$ sono i punti del grafico. Sono densi in $B$ per la parte 3. Quindi i punti chiusi di $B$ formano $\widetilde{U}$. Gli anelli $A[\mathfrak{m}/x_j] \subseteq A_{x_j}$ sono ridotti, poiché lo è $A$. Quindi $B$ è il sottoschema chiuso ridotto su questo insieme (@prop:fpr-reduced), ed è lo schema della varietà $\widetilde{U}$. Se $X = \{p\}$, allora $\mathfrak{m} = 0$ ed entrambi gli scoppiamenti sono vuoti.
:::

## Due esempi

::: example ex:prj-two-blow-ups (Il piano rispetto all'ideale di un punto doppio)
Sia $A = k[x, y]$. Lo scoppiamento rispetto a $(x, y)$ ha i pezzi $k[x, y/x]$ e $k[y, x/y]$, due piani (@ex:mph-blow-up). Ora sia $I = (x^2, y)$. I pezzi sono
$$ A[y/x^2] = k[x, s], \ y = sx^2 , \qquad A[x^2/y] = k[x, y, u]/(uy - x^2) , $$ {#eq:prj-blow-up-pieces}
incollati con $s = 1/u$. Per il secondo anello nota che $uy - x^2$ è irriducibile, che $y$ non è un divisore dello zero modulo esso, e che entrambi gli anelli diventano $k[x, y, y^{-1}]$ se si inverte $y$. Il primo pezzo è un piano. Il secondo è il cono quadrico della @fig:prj-homogeneous. Le derivate parziali $-2x$, $u$, $y$ di $uy - x^2$ e l'equazione si annullano contemporaneamente solo nell'origine, anche in caratteristica $2$. Quindi lo scoppiamento di una superficie liscia può avere un punto singolare.

Il divisore eccezionale è $x^2 = 0$ nel primo pezzo e $y = 0$ nel secondo, dove resta $k[x, u]/(x^2)$. Quindi $E$ è la retta proiettiva su $k[x]/(x^2)$, una retta doppia. La parabola $y = cx^2$ incontra $E$ in $s = c$. La trasformata stretta di una retta $y = cx$ con $c \ne 0$ ha $u = x/c$ e passa per il punto singolare (@fig:prj-blow-up).
:::

::: figure fig:prj-blow-up {fig=g13-prj-blow-up width=0.95}
Lo scoppiamento del piano rispetto a $(x^2, y)$. A sinistra: tre parabole $y = cx^2$ e una retta per l'origine. Al centro: nel pezzo con coordinate $x$ e $s$ le parabole sono le rette $s = c$. A destra: il pezzo $uy = x^2$ è un cono, e la retta passa per il suo vertice. La linea spessa è il divisore eccezionale.
:::

::: example ex:prj-arithmetic-blow-up (Un punto chiuso della retta affine sugli interi)
Sia $A = \mathbb{Z}[x]$, sia $p$ un primo e $I = (p, x)$, l'ideale del punto $0$ nella fibra sopra $p$. I pezzi sono
$$ A[x/p] = \mathbb{Z}[s], \ x = ps , \qquad A[p/x] = \mathbb{Z}[x, u]/(ux - p) , $$ {#eq:prj-arithmetic-pieces}
incollati con $s = 1/u$. Il divisore eccezionale è $p = 0$ nel primo pezzo, con anello $\mathbb{F}_p[s]$, e $x = 0$ nel secondo, con anello $\mathbb{F}_p[u]$. Quindi $E = \mathbb{P}^1_{\mathbb{F}_p}$.

La fibra dello scoppiamento sopra il primo $p$ di $\mathbb{Z}$ è più grande. Nel primo pezzo è $E$. Nel secondo ha anello $\mathbb{F}_p[x, u]/(xu)$. Questo è $E$ insieme alla retta $u = 0$, la trasformata stretta di $\mathbb{A}^1_{\mathbb{F}_p}$, e le due rette si incontrano in un punto. Sopra tutti gli altri primi non cambia nulla.

Un intero $c$ dà il sottoschema chiuso $x = c$ di $\mathbb{A}^1_{\mathbb{Z}}$. Passa per il punto esattamente quando $p \mid c$. Nel primo pezzo diventa $s = c/p$, quindi incontra $E$ in $c/p$ modulo $p$. Due numeri $c$ e $c'$ di questo tipo sono separati dallo scoppiamento esattamente quando $c \not\equiv c'$ modulo $p^2$. Il numero $c/p$ modulo $p$ è la direzione con cui $c$ tende a $0$ nel primo $p$.
:::

::: check chk:prj-blow-up
1. Calcola entrambi i pezzi e il divisore eccezionale dello scoppiamento di $k[x, y]$ rispetto a $(x^2, y^2)$. Uno dei pezzi è singolare lungo una retta?
2. Che cosa sono $\operatorname{Bl}_X X$ e $\operatorname{Bl}_\emptyset X$?
3. Trova la trasformata stretta della cuspide $y^2 = x^3$ in entrambi i pezzi dello scoppiamento del piano nell'origine.
4. Per $p = 5$, quali tra i sottoschemi chiusi $x = 5$, $x = 10$, $x = 30$, $x = 6$ di $\mathbb{A}^1_{\mathbb{Z}}$ si incontrano sopra $5$ prima dello scoppiamento rispetto a $(5, x)$, e quali dopo?
:::
