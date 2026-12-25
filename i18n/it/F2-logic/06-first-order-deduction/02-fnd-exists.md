---
title: Regole per il quantificatore esistenziale
source: content/F2-logic/06-first-order-deduction/02-fnd-exists.md
source_hash: "d513cfac"
translator: agent
reviewed_by: ""
---

Per dimostrare «esiste un $x$ tale che $P(x)$», F1 fornisce un oggetto e mostra che possiede la proprietà. Per usare un enunciato del genere, F1 dice «sia $c$ un elemento tale che $P(c)$», ragiona su $c$ e trae una conclusione che non menziona $c$. La regola ${\exists}\mathrm{I}$ è la prima mossa, e ${\exists}\mathrm{E}$ è la seconda.

::: definition def:fnd-exists-rules (Regole per il quantificatore esistenziale)
Siano $\varphi$ e $\psi$ formule, $x$ una variabile e $t$ un termine.

1. La regola ${\exists}\mathrm{I}$ deriva $\exists x \, \varphi$ da $\varphi[t/x]$, per ogni termine $t$ sostituibile per $x$ in $\varphi$.
2. La regola ${\exists}\mathrm{E}$ ha due premesse, $\exists x \, \varphi$ e $\psi$, e la conclusione $\psi$. La regola scarica le ipotesi aperte $\varphi$ con la loro etichetta $n$ nella derivazione della seconda premessa. La sua variabile propria è $x$, e la condizione sulla variabile propria stabilisce che $x$ non sia libera in $\psi$ né libera in alcun'altra ipotesi aperta della derivazione di $\psi$.

$$ \dfrac{\varphi[t/x]}{\exists x \, \varphi}\ {\exists}\mathrm{I} \qquad \dfrac{\exists x \, \varphi \quad \begin{matrix} [\varphi]^{n} \\ \vdots \\ \psi \end{matrix}}{\psi}\ {\exists}\mathrm{E}^{n} $$
:::

::: lean def:fnd-exists-rules
:::

La regola ${\exists}\mathrm{I}$ è la seconda parte del @cor:fol-instance letta come regola. Il termine $t$ è il testimone. In ${\exists}\mathrm{E}$ la variabile propria $x$ svolge il ruolo del nome $c$ di F1. L'ipotesi $\varphi$ afferma che $x$ è un testimone, e la condizione afferma che il nome è nuovo: nessun'altra ipotesi aperta riguarda $x$, e la conclusione $\psi$ non lo menziona. La prima premessa $\exists x \, \varphi$ è la premessa maggiore, e la sua derivazione può avere ipotesi aperte in cui $x$ è libera; la condizione non le esamina.

La @fig:fnd-exists-elim disegna la regola con un riquadro attorno alla derivazione della seconda premessa. Dentro il riquadro, $x$ è il testimone, e possiamo usare $\varphi$ quante volte vogliamo. Fuori dalla riquadro, nulla può dipendere dalla scelta di $x$. Questa è il riquadro del layout in righe della @sec:pnd-checking, con la variabile propria scritta in cima.

::: figure fig:fnd-exists-elim {fig=f2-fnd-exists-elim width=0.95}
La regola ${\exists}\mathrm{E}$ come «sia $x$ un testimone». In alto: la derivazione dell'@ex:fnd-exists-and, con un riquadro attorno alla derivazione della seconda premessa; la variabile propria $x$ può essere libera solo dentro il riquadro, dove l'ipotesi $[P(x) \wedge Q(x)]^1$ è in vigore. In basso: la stessa dimostrazione in righe, con il riquadro aperto da «sia $x$ tale che» e chiuso prima della riga 6.
:::

::: example ex:fnd-exists-and (Un testimone usato due volte)
$\exists x \, (P(x) \wedge Q(x)) \vdash \exists x \, P(x) \wedge \exists x \, Q(x)$:
$$ \dfrac{\exists x \, (P(x) \wedge Q(x)) \qquad \dfrac{\dfrac{\dfrac{[P(x) \wedge Q(x)]^1}{P(x)}\ {\wedge}\mathrm{E}}{\exists x \, P(x)}\ {\exists}\mathrm{I} \quad \dfrac{\dfrac{[P(x) \wedge Q(x)]^1}{Q(x)}\ {\wedge}\mathrm{E}}{\exists x \, Q(x)}\ {\exists}\mathrm{I}}{\exists x \, P(x) \wedge \exists x \, Q(x)}\ {\wedge}\mathrm{I}}{\exists x \, P(x) \wedge \exists x \, Q(x)}\ {\exists}\mathrm{E}^1 $$
Entrambi i passi di ${\exists}\mathrm{I}$ usano il testimone $x$. La condizione di ${\exists}\mathrm{E}$ è soddisfatta: $x$ è legata nella conclusione, e le due foglie $P(x) \wedge Q(x)$ sono le ipotesi che la regola scarica.
:::

Il viceversa non vale. Da $\exists x \, P(x)$ e $\exists x \, Q(x)$ possiamo prendere un testimone per ciascuna, ma i due testimoni devono avere nomi diversi. Se usiamo ${\exists}\mathrm{E}$ su $x$ per entrambe, il passo interno ha nella sua derivazione l'ipotesi aperta $P(x)$ del passo esterno, e la sua condizione non è soddisfatta. La struttura con universo $\{0, 1\}$, $P = \{0\}$ e $Q = \{1\}$ mostra che nessuna derivazione può esistere: questa struttura soddisfa $\exists x \, P(x) \wedge \exists x \, Q(x)$ e non $\exists x \, (P(x) \wedge Q(x))$.

::: example ex:fnd-exists-faulty (Il testimone non può sfuggire)
L'albero
$$ \dfrac{\exists x \, P(x) \qquad [P(x)]^1}{P(x)}\ {\exists}\mathrm{E}^1 $$
non è una derivazione, poiché $x$ è libera nella conclusione. Se lo fosse, ${\forall}\mathrm{I}$ darebbe $\exists x \, P(x) \vdash \forall x \, P(x)$, perché $x$ non è libera nell'ipotesi aperta $\exists x \, P(x)$. Nella struttura con $\{0, 1\}$ e $P = \{0\}$ ciò deriverebbe un enunciato falso da uno vero.
:::

L'universo di una struttura non è vuoto, e le regole ne tengono conto. Da $\forall x \, P(x)$, la regola ${\forall}\mathrm{E}$ con il termine $x$ dà $P(x)$, e ${\exists}\mathrm{I}$ con il termine $x$ dà $\exists x \, P(x)$. Quindi $\forall x \, P(x) \vdash \exists x \, P(x)$, e la derivazione usa la variabile $x$ come se fosse un elemento. Nell'universo vuoto, che il Capitolo 5 esclude, l'ipotesi sarebbe vera e la conclusione falsa.

::: check chk:fnd-exists
1. Deriva $R(c, c) \vdash \exists x \, R(x, c)$ e $R(c, c) \vdash \exists x \, R(x, x)$. Indica la formula $\varphi$ e il termine $t$ di ogni passo di ${\exists}\mathrm{I}$.
2. Deriva $\exists x \, \forall y \, R(x, y) \vdash \exists x \, R(x, x)$, e verifica la condizione di ${\exists}\mathrm{E}$.
3. Nell'@ex:fnd-exists-and, scrivi $z$ al posto di $x$ nelle due ipotesi scaricate e nelle formule sopra i passi di ${\exists}\mathrm{I}$. Il risultato è una derivazione?
:::
