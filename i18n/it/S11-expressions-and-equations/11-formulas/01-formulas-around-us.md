---
title: Le formule intorno a noi
source: content/S11-expressions-and-equations/11-formulas/01-formulas-around-us.md
source_hash: "9a295328"
translator: agent
reviewed_by: ""
---

Un rettangolo ha lunghezza $l$ e larghezza $w$. Facendo il giro completo si percorrono due lunghezze e due larghezze. Quindi il suo perimetro è $P = 2l + 2w$. Per coprirlo con quadrati unitari servono $l$ file di $w$ quadrati. Quindi la sua area è $A = lw$. La @fig:for-rectangle mostra un rettangolo con $l = 5$ cm e $w = 3$ cm.

::: figure fig:for-rectangle {fig=s11-for-rectangle width=0.6}
Un rettangolo con $l = 5$ e $w = 3$. Facendo il giro si ottiene $P = 2 \cdot 5 + 2 \cdot 3 = 16$. Contando i quadrati si ottiene $A = 5 \cdot 3 = 15$.
:::

Le due regole valgono per ogni rettangolo. Ogni lettera rappresenta una quantità: un numero con un'unità. Quando conosciamo $l$ e $w$, le regole danno $P$ e $A$.

::: definition def:for-formula (Formula) {lean="none: a word of school language for an equation that a user reads as a rule"}
Una **formula** è un'equazione che esprime una quantità per mezzo di altre quantità. Ogni lettera di una formula rappresenta una quantità, cioè un numero con un'unità dichiarata.
:::

Quindi $P = 2l + 2w$ e $A = lw$ sono formule. Con $l = 5$ cm e $w = 3$ cm danno $P = 16$ cm e $A = 15$ centimetri quadrati. Le unità si ricavano da quelle delle lettere.

## Formule della vita quotidiana

Una compagnia di taxi chiede 3 euro alla partenza e 2 euro per ogni chilometro. Per un viaggio di $k$ km il costo in euro è

$$
C = 3 + 2k
$$

La @fig:for-taxi mostra il costo di un viaggio di 6 km con uno schema a barre.

::: figure fig:for-taxi {fig=s11-for-taxi width=0.8}
Il costo di un viaggio in taxi di $6$ km. La parte grigia è la quota di partenza, $3$ euro. Ogni parte colorata è un chilometro, $2$ euro. La barra intera è $3 + 2 \cdot 6 = 15$ euro.
:::

Un'auto viaggia a velocità costante $v = 60$ km all'ora. In $t$ ore percorre $d = vt$ chilometri. La @fig:for-distance mostra la distanza dopo ogni ora: ogni ora aggiunge $60$ km.

::: figure fig:for-distance {fig=s11-for-distance width=0.9}
La distanza $d = 60t$ su una strada, per $t = 0, 1, 2, 3, 4$ ore. Ogni ora aggiunge gli stessi $60$ km.
:::

::: example ex:for-use-formula (Usare una formula in passi ordinati)
La temperatura è $C = 25$ gradi Celsius. Trovala in gradi Fahrenheit con la formula $F = 1.8C + 32$.

$$
\begin{aligned} F&=1.8 \cdot (25)+32&& \text{sostituisci con le parentesi}\\ &=45+32&& \text{prima moltiplica}\\ &=77&& \text{poi aggiungi} \end{aligned}
$$

Quindi $25$ gradi Celsius sono $77$ gradi Fahrenheit. Copri la parte destra e rifai i passi per $C = 10$. Ottieni $50$.
:::

::: example ex:for-distance (Distanza con le unità)
Un ciclista pedala a $v = 18$ km all'ora per $t = 2.5$ ore. Allora $d = vt = 18 \cdot 2.5 = 45$, e l'unità è km all'ora per ore, cioè km. Il ciclista pedala $45$ km.
:::

Non tutte le righe con lettere sono formule. L'espressione $3n + 1$ non è una formula, perché non ha il segno «$=$» e non dice quanto vale una quantità. L'equazione $2 + 3 = 5$ non è una formula, perché non ha lettere. Nemmeno l'equazione $x + 3 = 10$ è una formula: non esprime una quantità per mezzo di altre, ma chiede un numero, $x = 7$.

::: pitfall pit:for-units (Usare le unità della formula)
La formula $d = vt$ con $v$ in km all'ora richiede $t$ in ore. Un viaggio di $30$ minuti a $60$ km all'ora è $d = 60 \cdot 0.5 = 30$ km, perché $30$ minuti sono $0.5$ ore. Se scrivi $t = 30$, ottieni $1800$ km, che è troppo. Cambia le unità prima di sostituire.
:::

::: check chk:for-formulas
1. Trova $P$ e $A$ per un rettangolo con $l = 7$ m e $w = 4$ m. Indica le unità.
2. Con $C = 3 + 2k$, quanto costa un viaggio di $10$ km?
3. Trova $F$ per $C = 0$ e per $C = 100$. Confronta con la @fig:for-opening.
4. Un pedone cammina a $5$ km all'ora per $90$ minuti. Quanta distanza percorre?
:::
