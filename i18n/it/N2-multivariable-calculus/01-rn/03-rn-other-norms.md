---
title: Altre norme
source: content/N2-multivariable-calculus/01-rn/03-rn-other-norms.md
source_hash: "0fc24145"
translator: agent
reviewed_by: ""
---

In una città con una griglia di strade, un taxi dall'angolo $(0, 0)$ all'angolo $(3, 4)$ percorre $3 + 4 = 7$ isolati, qualunque sia il suo tragitto lungo le strade. Un re su una scacchiera ha bisogno di $\max(3, 4) = 4$ mosse per percorrere 3 caselle in orizzontale e 4 in verticale, poiché una mossa diagonale cambia entrambe le coordinate contemporaneamente. Entrambi i numeri misurano la distanza di $(3, 4)$ dall'origine, e nessuno dei due è la distanza euclidea 5. Tutte e tre le misure condividono le proprietà che rendono utile una nozione di grandezza di un vettore.

::: definition def:rn-norm (Norma)
Una **norma** su $\mathbb{R}^n$ è una funzione $\nu \colon \mathbb{R}^n \to \mathbb{R}$ tale che per tutti $\mathbf{x}$ e $\mathbf{y}$ in $\mathbb{R}^n$ e per ogni numero reale $c$:

1. $\nu(\mathbf{x}) \ge 0$, e $\nu(\mathbf{x}) = 0$ solo quando $\mathbf{x} = \mathbf{0}$;
2. $\nu(c\mathbf{x}) = |c| \, \nu(\mathbf{x})$;
3. $\nu(\mathbf{x} + \mathbf{y}) \le \nu(\mathbf{x}) + \nu(\mathbf{y})$.
:::

::: lean def:rn-norm
:::

La norma euclidea è una norma, per la @prop:length-rules e la disuguaglianza triangolare. Una norma definisce una distanza $\nu(\mathbf{x} - \mathbf{y})$ con le tre proprietà della @prop:rn-distance-rules, con la stessa dimostrazione. Manteniamo il simbolo $\lVert \mathbf{x} \rVert$ per la norma euclidea, e scriviamo altre norme con un indice o con una lettera come $\nu$.

::: definition def:max-norm (Norma massimo e norma 1)
La **norma del massimo** e la **norma 1** di un vettore $\mathbf{x}$ in $\mathbb{R}^n$ sono
$$ \lVert \mathbf{x} \rVert_\infty = \max\big( |x_1|, |x_2|, \dots, |x_n| \big) , \qquad \lVert \mathbf{x} \rVert_1 = |x_1| + |x_2| + \dots + |x_n| . $$
:::

::: lean def:max-norm
:::

Per $\mathbf{x} = (3, -4)$ si ottiene $\lVert \mathbf{x} \rVert_\infty = 4$, $\lVert \mathbf{x} \rVert = 5$ e $\lVert \mathbf{x} \rVert_1 = 7$. La norma 1 è la distanza del taxi, e la norma del massimo è la distanza del re. I nomi derivano da una famiglia di norme $\lVert \mathbf{x} \rVert_p = (|x_1|^p + \dots + |x_n|^p)^{1/p}$ per $p \ge 1$, che contiene la norma euclidea come caso $p = 2$ e che tende alla norma del massimo quando $p \to \infty$.

::: proposition prop:rn-max-one-norms (La norma del massimo e la norma 1 sono norme)
Le funzioni $\lVert \cdot \rVert_\infty$ e $\lVert \cdot \rVert_1$ sono norme su $\mathbb{R}^n$.
:::

::: proof
Entrambe sono somme o massimi dei numeri $|x_i| \ge 0$, ed entrambe valgono 0 solo quando ogni $x_i$ è 0. Poiché $|c x_i| = |c| \, |x_i|$, entrambe soddisfano la regola 2. Per la regola 3, la disuguaglianza triangolare di N1 dà $|x_i + y_i| \le |x_i| + |y_i|$ per ogni $i$. Sommando rispetto a $i$ si ottiene $\lVert \mathbf{x} + \mathbf{y} \rVert_1 \le \lVert \mathbf{x} \rVert_1 + \lVert \mathbf{y} \rVert_1$. Per la norma del massimo, $|x_i| + |y_i| \le \lVert \mathbf{x} \rVert_\infty + \lVert \mathbf{y} \rVert_\infty$ per ogni $i$, quindi il massimo $|x_i + y_i|$ è al più $\lVert \mathbf{x} \rVert_\infty + \lVert \mathbf{y} \rVert_\infty$.
:::

::: lean prop:rn-max-one-norms
:::

La [palla unitaria]{.idx} di una norma $\nu$ è l'insieme $\{\mathbf{x} : \nu(\mathbf{x}) \le 1\}$. La @fig:rn-unit-balls mostra le tre palle unitarie nel piano: un quadrato appoggiato su un vertice per la norma 1, un disco per la norma euclidea e un quadrato per la norma del massimo. In $\mathbb{R}^3$ sono un ottaedro, una sfera piena e un cubo. Ogni palla unitaria è simmetrica rispetto all'origine e, se contiene due punti, contiene il segmento che li unisce; l'@exr:rn-minkowski mostra che queste proprietà caratterizzano le palle unitarie delle norme.

## Confronto tra norme

Le tre norme assumono valori diversi, ma non sono mai lontane tra loro.

::: proposition prop:rn-norm-inequalities (Disuguaglianze tra le norme)
Per ogni $\mathbf{x}$ in $\mathbb{R}^n$,
$$ \lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \lVert \mathbf{x} \rVert_1 \le \sqrt n \, \lVert \mathbf{x} \rVert \le n \lVert \mathbf{x} \rVert_\infty . $$ {#eq:rn-norm-inequalities}
:::

::: proof
Sia $|x_j|$ il più grande dei numeri $|x_i|$. Allora $\lVert \mathbf{x} \rVert_\infty^2 = x_j^2 \le x_1^2 + \dots + x_n^2 = \lVert \mathbf{x} \rVert^2$, che è la prima disuguaglianza. Sviluppando il quadrato di una somma si ottiene $\lVert \mathbf{x} \rVert_1^2 = \sum_i x_i^2 + \sum_{i \ne k} |x_i| |x_k| \ge \lVert \mathbf{x} \rVert^2$, che è la seconda. La terza è l'@eq:rn-cauchy-schwarz con $|x_i|$ al posto di $x_i$ e con $y_i = 1$ per ogni $i$. La quarta vale perché ogni $x_i^2 \le x_j^2$, quindi $\lVert \mathbf{x} \rVert^2 \le n x_j^2$.
:::

::: lean prop:rn-norm-inequalities
:::

Nessuna costante nell'@eq:rn-norm-inequalities può essere ridotta. Per $\mathbf{x} = \mathbf{e}_1$ le prime due disuguaglianze sono uguaglianze, e per $\mathbf{x} = (1, 1, \dots, 1)$ lo sono le ultime due: $\lVert \mathbf{x} \rVert_1 = n$, $\lVert \mathbf{x} \rVert = \sqrt n$ e $\lVert \mathbf{x} \rVert_\infty = 1$. Le costanti crescono con $n$, quindi in dimensione elevata le norme possono differire di un fattore grande. Per ogni $n$ fissato, però, ogni norma è al più un multiplo fisso di un'altra.

::: definition def:equivalent-norms (Norme equivalenti)
Due norme $\nu$ e $\mu$ su $\mathbb{R}^n$ sono **norme equivalenti** se esistono numeri $c > 0$ e $C > 0$ tali che
$$ c \, \mu(\mathbf{x}) \le \nu(\mathbf{x}) \le C \, \mu(\mathbf{x}) \quad \text{per ogni } \mathbf{x} \text{ in } \mathbb{R}^n . $$
:::

::: lean def:equivalent-norms
:::

In termini di palle, la disuguaglianza $\nu(\mathbf{x}) \le C \mu(\mathbf{x})$ afferma che la palla $\mu(\mathbf{x}) \le r/C$ è contenuta nella palla $\nu(\mathbf{x}) \le r$. Dunque norme equivalenti hanno palle annidate, come nella @fig:rn-norm-equivalence: ogni palla di una norma contiene una palla dell'altra con lo stesso centro, ed è contenuta in un'altra. Per la @prop:rn-norm-inequalities, la norma del massimo, la norma euclidea e la norma 1 sono equivalenti tra loro.

::: figure fig:rn-norm-equivalence {fig=n2-norm-equivalence width=0.55}
Il disco unitario euclideo è compreso tra due palle della norma del massimo: il quadrato $\lVert \mathbf{x} \rVert_\infty \le 1$ esterno e il quadrato $\lVert \mathbf{x} \rVert_\infty \le 1/\sqrt 2$ interno. Queste sono le disuguaglianze $\lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \sqrt 2 \, \lVert \mathbf{x} \rVert_\infty$ nel piano, disegnate come palle.
:::

::: theorem thm:norms-equivalent (Tutte le norme su $\mathbb{R}^n$ sono equivalenti)
Due norme qualunque su $\mathbb{R}^n$ sono equivalenti.
:::

::: proof
La relazione è simmetrica e transitiva: da $c\mu \le \nu \le C\mu$ si ottiene $\mu \le \nu/c$ e $\nu/C \le \mu$, e due catene di disuguaglianze si possono moltiplicare tra loro. Dunque basta confrontare una norma $\nu$ con la norma euclidea. Sia $\mathbf{x} = \sum x_i \mathbf{e}_i$ come nell'@eq:rn-standard-basis. Per le regole 2 e 3 di una norma e per l'@eq:rn-cauchy-schwarz,
$$ \nu(\mathbf{x}) \le \sum_{i=1}^{n} |x_i| \, \nu(\mathbf{e}_i) \le \lVert \mathbf{x} \rVert \, \Big( \sum_{i=1}^{n} \nu(\mathbf{e}_i)^2 \Big)^{1/2} = C \lVert \mathbf{x} \rVert . $$
Questa è la disuguaglianza superiore, con $C > 0$.

Per la disuguaglianza inferiore ragioniamo per assurdo. Supponiamo che non esista alcun $c > 0$ tale che $c \lVert \mathbf{x} \rVert \le \nu(\mathbf{x})$ per ogni $\mathbf{x}$. Allora per ogni $k \ge 1$ esiste un vettore $\mathbf{y}_k$ con $\nu(\mathbf{y}_k) < \lVert \mathbf{y}_k \rVert / k$. Dunque $\mathbf{y}_k \ne \mathbf{0}$, e $\mathbf{x}_k = \mathbf{y}_k / \lVert \mathbf{y}_k \rVert$ soddisfa $\lVert \mathbf{x}_k \rVert = 1$ e $\nu(\mathbf{x}_k) < 1/k$.

Ogni coordinata di $\mathbf{x}_k$ appartiene a $[-1, 1]$ per l'@eq:rn-coordinate-bound. Per il teorema di Bolzano-Weierstrass (@thm:bolzano-weierstrass), le prime coordinate ammettono una sottosuccessione convergente. Lungo di essa, le seconde coordinate ammettono una sottosuccessione convergente, e così via. Dopo $n$ passi si ha una sottosuccessione $(\mathbf{x}_{k_j})$ le cui coordinate convergono tutte; sia $\mathbf{a}$ il punto formato dai limiti. Ogni $|x_{k_j, i} - a_i|$ tende a 0, quindi $\lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert \le \sqrt n \, \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert_\infty$ tende a 0.

Per la disuguaglianza triangolare inversa dell'@exr:rn-reverse-triangle, $\big| \lVert \mathbf{x}_{k_j} \rVert - \lVert \mathbf{a} \rVert \big| \le \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert$, quindi $\lVert \mathbf{a} \rVert = 1$. Per la regola 3 e la disuguaglianza superiore,
$$ \nu(\mathbf{a}) \le \nu(\mathbf{x}_{k_j}) + \nu(\mathbf{a} - \mathbf{x}_{k_j}) < \frac{1}{k_j} + C \lVert \mathbf{a} - \mathbf{x}_{k_j} \rVert . $$
Il secondo membro tende a 0, quindi $\nu(\mathbf{a}) = 0$ e $\mathbf{a} = \mathbf{0}$ per la regola 1. Ciò contraddice $\lVert \mathbf{a} \rVert = 1$.
:::

::: lean thm:norms-equivalent
:::

Il passaggio con le sottosuccessioni è il teorema di Bolzano-Weierstrass in $\mathbb{R}^n$, che il Capitolo 2 dimostra completamente (@thm:bolzano-weierstrass-rn). L'@exr:rn-norms-compact fornisce una seconda dimostrazione della disuguaglianza inferiore, con il teorema di Weierstrass del Capitolo 2.

Il Capitolo 2 definisce il limite di una successione di punti: $\mathbf{x}_k \to \mathbf{a}$ quando $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$. Se $\nu$ è un'altra norma, allora $c \lVert \mathbf{x}_k - \mathbf{a} \rVert \le \nu(\mathbf{x}_k - \mathbf{a}) \le C \lVert \mathbf{x}_k - \mathbf{a} \rVert$, quindi $\nu(\mathbf{x}_k - \mathbf{a}) \to 0$ esattamente quando $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$. Tutte le norme definiscono le stesse successioni convergenti con gli stessi limiti, e quindi le stesse funzioni continue. Con la norma del massimo, $\mathbf{x}_k \to \mathbf{a}$ significa che ogni coordinata converge. In ogni dimostrazione si può scegliere la norma che rende il calcolo più breve.

::: remark rem:rn-infinite-dimension (Norme su spazi di funzioni)
Il @thm:norms-equivalent richiede la dimensione finita. Sulle funzioni continue su $[0, 1]$, la norma uniforme $\lVert f \rVert_{[0, 1]} = \sup |f|$ di N1 (@def:uniform-norm) e l'integrale $\int_0^1 |f|$ sono entrambe norme. Per $f_k(x) = x^k$ la norma uniforme è 1, mentre l'integrale è $1/(k + 1)$. Dunque nessun $c > 0$ soddisfa $c \sup |f| \le \int_0^1 |f|$ per ogni $f$, e le due norme non sono equivalenti. La successione $(f_k)$ tende a 0 rispetto alla norma integrale ma non rispetto alla norma uniforme.
:::

::: check chk:rn-other-norms
1. Calcola le tre norme di $(2, -1, 0, 2)$ e verifica l'@eq:rn-norm-inequalities per questo vettore.
2. È $\nu(x, y) = |x|$ una norma su $\mathbb{R}^2$? Quale regola non è soddisfatta?
3. Trova tutti gli $\mathbf{x}$ in $\mathbb{R}^2$ con $\lVert \mathbf{x} \rVert_1 = \lVert \mathbf{x} \rVert_\infty$.
:::
