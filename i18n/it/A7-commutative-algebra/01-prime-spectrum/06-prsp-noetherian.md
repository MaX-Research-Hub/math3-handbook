---
title: Spazi noetheriani
source: content/A7-commutative-algebra/01-prime-spectrum/06-prsp-noetherian.md
source_hash: "8863f6d4"
translator: agent
reviewed_by: ""
---

Un anello noetheriano non ha catene infinite strettamente crescenti di ideali (@def:noeth-noetherian-ring). Gli insiemi chiusi invertono le inclusioni, quindi sullo spettro ciò diventa una condizione su catene decrescenti di insiemi chiusi.

::: definition def:prsp-noetherian-space (Spazio topologico noetheriano)
Uno spazio topologico $X$ è uno **spazio topologico noetheriano** se ogni catena discendente $F_1 \supseteq F_2 \supseteq \dots$ di sottoinsiemi chiusi di $X$ si arresta, cioè $F_n = F_{n + 1} = \dots$ per un certo $n$.
:::

::: lean def:prsp-noetherian-space
:::

Come per gli anelli, $X$ è noetheriano esattamente quando ogni insieme non vuoto di sottoinsiemi chiusi ha un elemento minimale. Ogni sottoinsieme di uno spazio noetheriano è noetheriano, poiché una catena decrescente di chiusi $Y \cap F_n$ di $Y$ dà la catena decrescente $\overline{Y \cap F_n}$ in $X$, e $Y \cap \overline{Y \cap F_n} = Y \cap F_n$.

::: proposition prop:prsp-noetherian-space (Lo spettro di un anello noetheriano)
Se $A$ è un anello noetheriano, allora $\operatorname{Spec} A$ è uno spazio topologico noetheriano.
:::

::: proof
Siano $Z_1 \supseteq Z_2 \supseteq \dots$ sottoinsiemi chiusi di $\operatorname{Spec} A$. Per il @thm:prsp-correspondence, $I(Z_1) \subseteq I(Z_2) \subseteq \dots$ è una catena crescente di ideali. Si arresta, poiché $A$ è noetheriano, e $Z_n = V(I(Z_n))$ dato che $Z_n$ è chiuso. Quindi anche la catena dei $Z_n$ si arresta.
:::

::: lean prop:prsp-noetherian-space
:::

La dimostrazione usa solo catene crescenti di ideali radicali, quindi il viceversa non vale. Sia $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$. Ogni primo contiene ogni $x_i$, poiché $x_i^2 = 0$, quindi $\operatorname{Spec} A$ è il solo punto $(x_1, x_2, \dots)$ ed è noetheriano. Ma la catena $(x_1) \subsetneq (x_1, x_2) \subsetneq \dots$ non si arresta mai, poiché ponendo $x_1 = \dots = x_n = 0$ si vede che $x_{n + 1} \notin (x_1, \dots, x_n)$.

::: theorem thm:prsp-components (Uno spazio noetheriano ha un numero finito di componenti)
Sia $X$ uno spazio topologico noetheriano. Allora $X$ è un'unione $Z_1 \cup \dots \cup Z_r$ di un numero finito di sottoinsiemi chiusi irriducibili. Se nessun $Z_i$ è contenuto in un altro $Z_j$, allora $Z_1, \dots, Z_r$ sono esattamente le componenti irriducibili di $X$.
:::

::: proof
L'esistenza segue dal ragionamento della @prop:noeth-components, per induzione noetheriana. Sia $\mathcal{S}$ l'insieme dei sottoinsiemi chiusi di $X$ che non sono unioni finite di insiemi chiusi irriducibili. Supponiamo che $\mathcal{S}$ non sia vuoto, e sia $F$ un suo elemento minimale. Allora $F \neq \emptyset$, poiché $\emptyset$ è l'unione vuota. Inoltre $F$ non è irriducibile, quindi $F = F_1 \cup F_2$ con $F_1, F_2$ chiusi più piccoli di $F$. Per minimalità non appartengono a $\mathcal{S}$, dunque sono unioni finite di chiusi irriducibili, e lo è anche $F$. Ciò contraddice $F \in \mathcal{S}$.

Eliminiamo i duplicati, poi ogni $Z_i$ che è strettamente contenuto in un altro. Sia $Z$ una componente. Allora $Z = (Z \cap Z_1) \cup \dots \cup (Z \cap Z_r)$, un'unione di sottoinsiemi chiusi di $Z$. Poiché $Z$ è irriducibile, $Z \subseteq Z_i$ per un certo $i$, e $Z = Z_i$ dato che $Z$ è una componente. Viceversa, $Z_i$ è contenuto in una componente, che è qualche $Z_j$ per quanto abbiamo dimostrato. Allora $Z_i \subseteq Z_j$ dà $i = j$, quindi $Z_i$ è una componente.
:::

::: lean thm:prsp-components
:::

Con il @cor:prsp-minimal-components e la @prop:prsp-noetherian-space ciò dà un enunciato sugli anelli. Sia $A$ un anello noetheriano e $I$ un ideale. Le componenti di $V(I)$ corrispondono ai primi minimali sopra $I$, e $V(I)$ è noetheriano come sottoinsieme di $\operatorname{Spec} A$. Quindi $I$ ha sopra di sé un numero finito di primi minimali $\mathfrak{p}_1, \dots, \mathfrak{p}_r$. In particolare $A$ ha un numero finito di primi minimali. Ogni primo che contiene $I$ contiene uno dei $\mathfrak{p}_i$ per la @prop:prsp-minimal-exist, quindi il @cor:prsp-radical-primes dà
$$ \operatorname{rad}(I) = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r . $$ {#eq:prsp-radical-minimal}

Per $I = (12)$ in $\mathbb{Z}$ questo dà $\operatorname{rad}(12) = (2) \cap (3)$. Per $I = (xy, xz)$ in $k[x, y, z]$ dà $(x) \cap (y, z)$. Senza la condizione noetheriana possono esserci infiniti primi minimali. In $\mathbb{F}_2^{\mathbb{N}}$, il prodotto di una quantità numerabile di copie di $\mathbb{F}_2$, ogni elemento è idempotente. Quindi un primo $\mathfrak{p}$ dà un dominio in cui ogni elemento è idempotente, cioè $\mathbb{F}_2$. Così ogni primo è massimale e anche minimale. I nuclei delle proiezioni sono infiniti primi di questo tipo.

## Il legame con le varietà

A4 ha dimostrato che ogni varietà affine in $F^n$ è un'unione finita di varietà irriducibili (@prop:noeth-components). Il punto $a \in F^n$ dà l'ideale massimale $(x_1 - a_1, \dots, x_n - a_n)$, che appartiene a $V(I)$ esattamente quando ogni $f \in I$ soddisfa $f(a) = 0$. Il Capitolo 6 dimostra il Nullstellensatz: per $F$ algebricamente chiuso, afferma che questi ideali sono tutti gli ideali massimali. Allora la varietà è l'insieme dei punti chiusi di $V(I)$, e le due decomposizioni corrispondono.

La condizione noetheriana dà la quasicompattezza a ogni sottoinsieme, non solo allo spazio intero.

::: example ex:prsp-noetherian-compact (Insiemi aperti di spettri noetheriani)
Sia $X$ noetheriano, $Y \subseteq X$ e $Y \subseteq \bigcup_j U_j$ con $U_j$ aperti. I complementari delle unioni finite dei $U_j$ formano un insieme non vuoto di chiusi, che ha un elemento minimale. Quindi una delle unioni finite, $U$, è massimale. Allora $U_j \subseteq U$ per ogni $j$, altrimenti $U \cup U_j$ sarebbe più grande, dunque $Y \subseteq U$. Così ogni sottoinsieme di $X$ è quasicompatto. Per un anello non noetheriano ciò non vale. In $\operatorname{Spec} k[x_1, x_2, \dots]$ l'aperto $U = D(x_1) \cup D(x_2) \cup \dots$ non è quasicompatto. Il punto $(x_1, \dots, x_n)$ appartiene a $D(x_{n + 1}) \subseteq U$, ma non a $D(x_1) \cup \dots \cup D(x_n)$.
:::

::: check chk:prsp-noetherian
1. Trova le componenti irriducibili di $\operatorname{Spec} k[x, y]/(x^2 y - y)$.
2. Trova i primi minimali di $\mathbb{Z}/360$ e verifica che la loro intersezione sia il nilradicale.
3. Ogni spazio topologico finito è noetheriano?
:::
