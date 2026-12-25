---
title: Congiunzione e implicazione
source: content/F2-logic/03-propositional-deduction/03-pnd-and-implies.md
source_hash: "f61c5ccd"
translator: agent
reviewed_by: ""
---

Ogni regola della @fig:pnd-rule-chart indica come una dimostrazione di F1 usa o produce un enunciato di una data forma. Una regola che ha un connettivo nella conclusione e costruisce una formula con quel connettivo a partire dalle sue parti è una **regola di introduzione** per esso. Una regola che ha il connettivo in una premessa, la premessa maggiore, e trae da essa una conclusione è una **regola di eliminazione**. Questa sezione tratta $\wedge$ e $\to$.

## Congiunzione

Per dimostrare «$A$ e $B$», dimostra $A$ e dimostra $B$. Da «$A$ e $B$» possiamo usare $A$, e possiamo usare $B$. Queste sono le tre regole per $\wedge$:
$$ \dfrac{\varphi \quad \psi}{\varphi \wedge \psi}\ {\wedge}\mathrm{I} \qquad \dfrac{\varphi \wedge \psi}{\varphi}\ {\wedge}\mathrm{E} \qquad \dfrac{\varphi \wedge \psi}{\psi}\ {\wedge}\mathrm{E} $$
Nessuna di esse scarica un'ipotesi.

::: example ex:pnd-and-commute (La congiunzione è commutativa)
Dall'unica ipotesi $p \wedge q$ deriviamo $q \wedge p$:
$$ \dfrac{\dfrac{p \wedge q}{q}\ {\wedge}\mathrm{E} \qquad \dfrac{p \wedge q}{p}\ {\wedge}\mathrm{E}}{q \wedge p}\ {\wedge}\mathrm{I} $$
L'ipotesi $p \wedge q$ compare due volte, come due foglie, ed entrambe sono aperte con etichetta 0. Quindi $p \wedge q \vdash q \wedge p$.
:::

## Implicazione

Per dimostrare «se $A$ allora $B$» in F1, supponiamo $A$ e dimostriamo $B$; dopo, l'ipotesi $A$ non è più in vigore. La regola ${\to}\mathrm{I}$ fa lo stesso, e l'etichetta mostra quale ipotesi rimuove. Per usare «se $A$ allora $B$», dimostriamo $A$ e concludiamo $B$: questo è il modus ponens di F1 ([[modus-ponens|modus ponens]]), la regola ${\to}\mathrm{E}$.
$$ \dfrac{\begin{matrix} [\varphi]^{n} \\ \vdots \\ \psi \end{matrix}}{\varphi \to \psi}\ {\to}\mathrm{I}^{n} \qquad \dfrac{\varphi \to \psi \quad \varphi}{\psi}\ {\to}\mathrm{E} $$
In ${\to}\mathrm{I}$, i punti indicano una derivazione di $\psi$, e la regola scarica ogni ipotesi aperta $\varphi$ con etichetta $n$ in essa. La premessa di ${\to}\mathrm{I}$ può avere altre ipotesi aperte, che restano aperte.

::: example ex:pnd-h1 (Il primo assioma di Hilbert)
Per tutte le formule $\varphi$ e $\psi$, $\vdash \varphi \to (\psi \to \varphi)$:
$$ \dfrac{\dfrac{[\varphi]^1}{\psi \to \varphi}\ {\to}\mathrm{I}^2}{\varphi \to (\psi \to \varphi)}\ {\to}\mathrm{I}^1 $$
La regola ${\to}\mathrm{I}^2$ non scarica alcuna ipotesi $\psi$, poiché nessuna è aperta. Questo è l'albero di destra della @fig:pnd-discharge con $\varphi$ e $\psi$ al posto di $p$ e $q$. Corrisponde al ragionamento: supponi $\varphi$; allora $\varphi$ vale sotto qualsiasi altra ipotesi $\psi$.
:::

::: example ex:pnd-h2 (Il secondo assioma di Hilbert)
Per tutte le formule $\varphi$, $\psi$ e $\chi$, $\vdash (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))$. Supponi $\varphi \to (\psi \to \chi)$ con etichetta 1, $\varphi \to \psi$ con etichetta 2, e $\varphi$ con etichetta 3. Tre passi di ${\to}\mathrm{E}$ danno $\chi$:
$$ \dfrac{\dfrac{[\varphi \to (\psi \to \chi)]^1 \quad [\varphi]^3}{\psi \to \chi}\ {\to}\mathrm{E} \qquad \dfrac{[\varphi \to \psi]^2 \quad [\varphi]^3}{\psi}\ {\to}\mathrm{E}}{\chi}\ {\to}\mathrm{E} $$
Poi ${\to}\mathrm{I}^3$ dà $\varphi \to \chi$, ${\to}\mathrm{I}^2$ dà $(\varphi \to \psi) \to (\varphi \to \chi)$, e ${\to}\mathrm{I}^1$ dà la formula. L'ipotesi $\varphi$ è usata due volte, come due foglie con la stessa etichetta, e ${\to}\mathrm{I}^3$ le scarica entrambe. La @fig:pnd-checker nella @sec:pnd-checking disegna l'albero intero.
:::

Le due formule dell'@ex:pnd-h1 e dell'@ex:pnd-h2 sono i primi due assiomi del sistema di Hilbert della @sec:pnd-hilbert. Nella deduzione naturale non sono assiomi ma formule derivabili, con derivazioni brevi.

## Congiunzione e implicazione insieme

::: example ex:pnd-curry (Due premesse o una congiunzione)
Per ogni $\varphi$, $\psi$ e $\chi$, $\varphi \to (\psi \to \chi) \vdash (\varphi \wedge \psi) \to \chi$:
$$ \dfrac{\dfrac{\dfrac{\varphi \to (\psi \to \chi) \quad \dfrac{[\varphi \wedge \psi]^1}{\varphi}\ {\wedge}\mathrm{E}}{\psi \to \chi}\ {\to}\mathrm{E} \qquad \dfrac{[\varphi \wedge \psi]^1}{\psi}\ {\wedge}\mathrm{E}}{\chi}\ {\to}\mathrm{E}}{(\varphi \wedge \psi) \to \chi}\ {\to}\mathrm{I}^1 $$
Il viceversa $(\varphi \wedge \psi) \to \chi \vdash \varphi \to (\psi \to \chi)$ è il @chk:pnd-and-implies. In programmazione, il passaggio da una forma all'altra si chiama *currying*.
:::

Come si trova una derivazione così? Si lavora dal basso verso l'alto. Per derivare un'implicazione $\alpha \to \beta$, supponi $\alpha$ con una nuova etichetta e deduci $\beta$. Per derivare una congiunzione, deduci entrambe le parti. Quando l'obiettivo è un atomo o $\bot$, guarda le ipotesi e usa una regola di eliminazione su una di esse. Nell'@ex:pnd-curry l'obiettivo $(\varphi \wedge \psi) \to \chi$ è un'implicazione, quindi supponiamo $\varphi \wedge \psi$. L'obiettivo $\chi$ è la conclusione dell'ipotesi $\varphi \to (\psi \to \chi)$, quindi eliminiamo due volte, e le due premesse $\varphi$ e $\psi$ vengono da $\varphi \wedge \psi$ per ${\wedge}\mathrm{E}$.

Un'introduzione seguita subito da un'eliminazione dello stesso connettivo è una deviazione. Per esempio, ${\wedge}\mathrm{I}$ su derivazioni di $\varphi$ e $\psi$, seguito da ${\wedge}\mathrm{E}$ fino a $\varphi$, restituisce la derivazione di $\varphi$ con cui abbiamo cominciato. Ogni regola di eliminazione toglie da una formula ciò che la regola di introduzione vi ha messo, niente di più e niente di meno. Le derivazioni senza deviazioni sono studiate nella teoria delle dimostrazioni (F13), e sono il punto di partenza del calcolo dei sequenti della @sec:pnd-hilbert.

::: check chk:pnd-and-implies
1. Deduci $(\varphi \wedge \psi) \to \chi \vdash \varphi \to (\psi \to \chi)$.
2. Deduci $\vdash (\varphi \wedge \psi) \to \varphi$ e $\vdash \varphi \to (\varphi \wedge \varphi)$.
3. Quali regole della @fig:pnd-rule-chart sono regole di eliminazione, e qual è la premessa maggiore di ciascuna?
:::
