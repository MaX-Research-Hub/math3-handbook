---
title: Limiti piatti
source: content/G13-schemes/11-flat-morphisms/06-flm-limits.md
source_hash: "d7a2fe95"
translator: agent
reviewed_by: ""
---

## Il problema

Sia $k$ un campo e, per $a \in k$, $a \neq 0$, sia $C_a$ la curva nello spazio formata dai punti
$$ x = s^2 - 1, \qquad y = s^3 - s, \qquad z = as . $$ {#eq:flm-cubic}
Si ha $z/a = s$, quindi $C_a$ è una retta piegata nello spazio, data da $x = (z/a)^2 - 1$ e $y = x \cdot z/a$. Per $a$ piccolo essa viene schiacciata nel piano $z = 0$ (@fig:flm-cubic). Qual è il suo limite per $a \to 0$?

Non basta porre $a = 0$ nelle equazioni. Scritte senza denominatori, sono $z^2 = a^2(x + 1)$ e $xz = ay$. Per $a = 0$ ottieni $z^2 = xz = 0$, e questo è un piano intero. Anche i punti non danno una risposta completa. I punti con $a = 0$ nell'@eq:flm-cubic formano la cubica nodale $y^2 = x^2(x + 1)$ nel piano, ma vedremo che il limite ne contiene altro.

La piattezza ci dice cosa fare. Per la @prop:flm-curve dobbiamo dividere le equazioni per $a$ ogni volta che possiamo.

## Esistenza e unicità

::: theorem thm:flm-limit (I limiti piatti esistono e sono unici) {lean="none: the proof is long and is left to a later pass"}
Sia $C$ uno schema noetheriano integro regolare di dimensione $1$, $o \in C$ un punto chiuso e $C^\ast = C \setminus \{o\}$. Sia $X$ uno schema su $C$ e $Z^\ast$ un sottoschema chiuso di $X^\ast = X \times_C C^\ast$ piatto su $C^\ast$. Esiste allora un unico sottoschema chiuso $Z$ di $X$ piatto su $C$ tale che $Z \cap X^\ast = Z^\ast$.
:::

::: proof
*L'enunciato locale.* L'ideale massimale di $\mathcal{O}_{C,o}$ è generato da un elemento. Quindi $o$ ammette un intorno aperto affine $V = \operatorname{Spec} A$ con un elemento $\pi \in A$ che genera l'ideale primo di $o$. Sia $U = \operatorname{Spec} R$ un aperto affine di $X$ che si manda in $V$. Allora $U \cap X^\ast = \operatorname{Spec} R_\pi$, e $Z^\ast$ è ivi dato da un ideale $J^\ast$ di $R_\pi$. Un sottoschema chiuso $Z$ di $U$ estende $Z^\ast \cap U$ esattamente quando il suo ideale $J$ soddisfa $J_\pi = J^\ast$. Poni
$$ J^{\mathrm{c}} = \{ g \in R : g/1 \in J^\ast \} . $$ {#eq:flm-closure-ideal}
Allora $(J^{\mathrm{c}})_\pi = J^\ast$, e $R/J^{\mathrm{c}}$ è un sottoanello di $R_\pi/J^\ast$. Mostriamo che $J$ con $J_\pi = J^\ast$ dà un $Z$ piatto se e solo se $J = J^{\mathrm{c}}$.

L'anello $A$ è un dominio di Dedekind, quindi piatto significa senza torsione (@prop:flt-dedekind). L'anello $R_\pi/J^\ast$ è piatto su $A_\pi$, quindi è senza torsione su $A_\pi$ e su $A$. Quindi il suo sottoanello $R/J^{\mathrm{c}}$ è senza torsione su $A$. Viceversa, sia $R/J$ piatto su $A$. Allora $\pi$ non è un divisore dello zero su $R/J$, quindi $R/J \to (R/J)_\pi = R_\pi/J^\ast$ è iniettivo. Questo significa $J = J^{\mathrm{c}}$.

*Incollamento.* Copriamo $X$ con $X^\ast$ e con insiemi $U$ come sopra. Su $X^\ast$ prendiamo $Z^\ast$, e su $U$ l'ideale $J^{\mathrm{c}}$. Due questi sottoschemi coincidono su ogni aperto affine dell'intersezione, perché ivi entrambi sono piatti su $C$ ed estendono $Z^\ast$, e l'enunciato locale dà l'unicità. Quindi si incollano in un sottoschema chiuso $Z$ di $X$. L'unicità di $Z$ segue anch'essa dall'enunciato locale.
:::

Per l'@eq:flm-closure-ideal una funzione appartiene all'ideale di $Z$ quando è $0$ su $Z^\ast$. Il morfismo $Z^\ast \to X$ è quasicompatto, perché lo è $C^\ast \to C$. Quindi $Z$ è la sua immagine schematica (@prop:fpr-image), e l'insieme dei punti di $Z$ è la chiusura di $Z^\ast$ in $X$.

::: definition def:flm-limit (Limite piatto) {lean="none: the definition is left to a later pass, with the results that use it"}
Nella situazione del teorema, la fibra $Z_o \subseteq X_o$ di $Z$ su $o$ è il **limite piatto** di $Z^\ast$ in $o$.
:::

L'ideale del limite piatto è l'immagine di $J^{\mathrm{c}}$ in $R/\pi R$. Nello spazio proiettivo possiamo lavorare con ideali omogenei.

::: corollary cor:flm-limit-ideal (L'ideale di un limite nello spazio proiettivo) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $C = \operatorname{Spec} A$, sia $o$ dato dall'ideale $(\pi)$ e sia $Z^\ast \subseteq \mathbb{P}^n_{A_\pi}$ piatto su $A_\pi$ e definito da un ideale omogeneo $I$ di $A[x_0, \dots, x_n]$. Poni
$$ J = (I : \pi^\infty) = \{ F \in A[x_0, \dots, x_n] : \pi^NF \in I \text{ per qualche } N \ge 0 \} . $$ {#eq:flm-saturation}
Allora $J$ definisce il sottoschema chiuso $Z$ di $\mathbb{P}^n_A$ nel teorema. Il limite piatto è definito dall'immagine $J_o$ di $J$ in $\kappa(o)[x_0, \dots, x_n]$.
:::

::: proof
Su $D_+(x_i)$ sia $R = A[x_0/x_i, \dots, x_n/x_i]$. Sia $g = F/x_i^m \in R$ con una forma $F$ di grado $m$. Allora $g/1 \in J^\ast$ significa che $\pi^Nx_i^lF \in I$ per qualche $N$ e $l$. Questa è la condizione $x_i^lF \in J$ per qualche $l$, cioè $g$ appartiene all'ideale che $J$ definisce su $D_+(x_i)$. Quindi questo ideale è $J^{\mathrm{c}}$. L'ultima affermazione segue dividendo per $\pi$.
:::

## La cubica sghemba nel piano

::: example ex:flm-cubic (Una cubica sghemba diventa una cubica piana con un punto in più)
Calcoliamo il limite piatto delle curve $C_a$ in $\mathbb{P}^3$ su un campo qualsiasi $k$. Con $C = \mathbb{A}^1_k$ e la coordinata $a$, la chiusura di $C_a$ è l'immagine di
$$ (u : s) \mapsto (w : x : y : z) = (u^3 : us^2 - u^3 : s^3 - su^2 : asu^2) . $$
Quattro forme si annullano su di essa, anche considerando $a$ come variabile:
$$ z^2 - a^2w(x + w), \quad xz - ayw, \quad yz - ax(x + w), \quad y^2w - x^2(x + w) . $$ {#eq:flm-cubic-forms}
Sia $J \subseteq k[a][w, x, y, z]$ l'ideale da esse generato e $T$ il quoziente.

*L'anello $T$ è libero su $k[a]$.* Usiamo le quattro forme come regole: sostituiamo $z^2$, $xz$, $yz$ e $y^2w$ con gli altri termini. Assegniamo a $w, x, y, z$ i pesi $0, 2, 4, 3$. Ogni regola sostituisce un monomio con monomi di peso minore, quindi questo processo termina. Quindi $T$ è generato su $k[a]$ dai monomi che non sono divisibili per $z^2, xz, yz, y^2w$. In grado $m \ge 1$ essi sono
$$ w^{m - j}x^j \ (0 \le j \le m), \quad w^{m - 1 - j}x^jy \ (0 \le j < m), \quad x^{m - i}y^i \ (2 \le i \le m), \quad w^{m - 1}z . $$ {#eq:flm-cubic-monomials}
Sostituisci la parametrizzazione con $u = 1$. Otteniamo polinomi in $s$ dei gradi $2j$, poi $2j + 3$, poi $2m + i$, e $1$. Quindi ogni grado da $0$ a $3m$ compare esattamente una volta, e i coefficienti direttori sono $1$ o $a$. Quindi i monomi sono linearmente indipendenti su $k[a]$ dopo la sostituzione, e anche in $T$. Costituiscono una base di $T_m$, e sono $3m + 1$.

Quindi $T$ è senza torsione, e $J = (J : a^\infty)$. Dove $a$ è invertibile, i coefficienti direttori sono unità. Lì $T_m$ si manda suriettivamente sulle forme di grado $3m$ in $u$ e $s$, e $J$ definisce una cubica sghemba (@ex:lbd-twisted-cubic). Per il @cor:flm-limit-ideal il limite piatto è definito dalle forme con $a = 0$:
$$ J_0 = (z^2,\ xz,\ yz,\ y^2w - x^2(x + w)) . $$ {#eq:flm-cubic-limit}

*La forma del limite.* Nella carta $w = 1$ questo è l'ideale $(z^2, xz, yz, y^2 - x^2(x + 1))$. La funzione $z$ non è $0$ sul limite, e $x$, $y$ e $z$ lo uccidono. Se dividiamo per $z$, resta la cubica nodale nel piano $z = 0$. Quindi il limite è questa cubica insieme a un punto incorporato nel nodo $(0, 0, 0)$. Per $w = 0$ le forme danno $x = 0$ e $z = 0$. Questo è il punto $(0 : 0 : 1 : 0)$. Intorno ad esso $y$ è un'unità, quindi $yz = 0$ dà $z = 0$, e non c'è punto incorporato all'infinito.
:::

::: figure fig:flm-cubic {fig=g13-flm-cubic width=0.98}
Le curve $C_a$ per $a = 1$, $a = 1/2$ e $a = 1/5$, e il loro limite piatto. Il limite è la cubica nodale nel piano $z = 0$ con un punto incorporato nel nodo. I due punti contrassegnati corrispondono a $s = 1$ e $s = -1$. La freccia nel nodo indica la direzione di $z$.
:::

Perché il nodo conserva qualcosa? La curva $C_a$ passa per $(0, 0, a)$ con $s = 1$ e per $(0, 0, -a)$ con $s = -1$. Non si interseca da sé. Nel limite i due punti si avvicinano lungo la direzione di $z$, e la funzione $z$ vede ancora questa direzione: $z \neq 0$ ma $z^2 = 0$. In caratteristica $2$ si ha $1 = -1$, e la curva $y^2 = x^2(x + 1)$ è $(x + y)^2 = x^3$. Allora il punto singolare è una cuspide e non un nodo. Il calcolo del limite è lo stesso.

::: check chk:flm-limits
1. Sia $Z^\ast \subset \mathbb{A}^1 \times (\mathbb{A}^1 \setminus 0)$ dato da $tx = 1$. Qual è il suo limite piatto per $t = 0$ in $\mathbb{A}^1$, e qual è in $\mathbb{P}^1$?
2. Trova il limite piatto nel piano delle rette $y = x/t$ per $t \to 0$.
3. Dimostra che il limite piatto della famiglia $Z^\ast = Y \times C^\ast$ con un sottoschema chiuso fisso $Y$ di $\mathbb{P}^n_k$ è $Y$ (a meno del cambio di base a $\kappa(o)$).
4. Trova un elemento non nullo di $(I : a^\infty)$ che non appartiene a $I = (z^2 - a^2w(x + w),\ xz - ayw)$.
:::
