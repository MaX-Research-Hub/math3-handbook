---
title: L'assioma di completezza
source: content/N1-calculus/01-real-numbers/03-completeness-axiom.md
source_hash: "32599ef6"
translator: agent
reviewed_by: ""
---

I razionali soddisfano tutte le regole della @def:reals-ordered-field, eppure hanno il buco descritto dalla @prop:reals-rationals-gap. Quindi il buco non è una questione di aritmetica o di ordine. È una questione di insiemi: un insieme di razionali limitato superiormente può non avere estremo superiore. L'assioma di completezza dice che ciò non accade mai in $\mathbb{R}$.

## Maggioranti ed estremo superiore

F1, Capitolo 6 definisce maggioranti ed estremi superiori in un insieme ordinato qualsiasi. Riprendiamo le definizioni per un campo ordinato $F$ e aggiungiamo quelle che riguardano l'altro lato.

::: definition def:reals-bounded (Insiemi limitati)
Sia $A$ un sottoinsieme di un campo ordinato $F$. Un numero $b$ è un **maggiorante** di $A$ se $a \le b$ per ogni $a \in A$, e un **minorante** di $A$ se $a \ge b$ per ogni $a \in A$. L'insieme $A$ è **limitato superiormente** se ha un maggiorante, **limitato inferiormente** se ha un minorante, e un **insieme limitato** se ha entrambi.
:::

::: definition def:reals-supremum (Estremo superiore)
Sia $A$ un sottoinsieme di un campo ordinato. Un numero $s$ è l'**estremo superiore** di $A$ se $s$ è un maggiorante di $A$, e $s \le b$ per ogni maggiorante $b$ di $A$. Scriviamo $s = \sup A$.
:::

Quindi l'estremo superiore è il minimo dei maggioranti. Un insieme ha al massimo un estremo superiore: se $s$ e $s'$ sono entrambi estremi superiori, allora $s \le s'$ perché $s'$ è un maggiorante, e $s' \le s$ per lo stesso motivo, quindi $s = s'$. Quando l'estremo superiore appartiene ad $A$, è l'elemento più grande di $A$, cioè il suo massimo $\max A$.

::: definition def:reals-infimum (Estremo inferiore)
Un numero $t$ è l'**estremo inferiore** di $A$ se $t$ è un minorante di $A$, e $t \ge b$ per ogni minorante $b$ di $A$. Scriviamo $t = \inf A$. Quando $\inf A$ appartiene ad $A$, è il minimo $\min A$.
:::

::: example ex:reals-sup-examples (Estremi superiori e inferiori)
1. Un insieme finito non vuoto ha un massimo e un minimo, e sono rispettivamente il suo estremo superiore e il suo estremo inferiore. Per $A = \{3, -1, 7, 2\}$, $\sup A = 7$ e $\inf A = -1$.
2. Sia $A = \{ 1 - 1/n : n = 1, 2, 3, \dots \} = \{ 0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots \}$. Ogni elemento è minore di 1, quindi 1 è un maggiorante. Nessun numero $b < 1$ è un maggiorante: appena $1/n < 1 - b$, l'elemento $1 - 1/n$ è maggiore di $b$. Quindi $\sup A = 1$, e 1 non appartiene ad $A$, quindi $A$ non ha massimo. Il suo estremo inferiore è $0 = \min A$. La @fig:reals-sup-inf disegna un insieme di questo tipo.
3. L'insieme $\{x \in \mathbb{Q} : x < 5\}$ ha estremo superiore 5 e non è limitato inferiormente, quindi non ha estremo inferiore.
4. Ogni numero è un maggiorante dell'insieme vuoto, quindi l'insieme vuoto non ha estremo superiore.
:::

::: figure fig:reals-sup-inf {fig=n1-sup-inf width=1}
Un insieme limitato $A$ sulla retta dei numeri, disegnato con dei punti. I suoi maggioranti riempiono una semiretta a destra, e i suoi minoranti una semiretta a sinistra. L'estremo superiore è l'estremo sinistro della semiretta dei maggioranti, e l'estremo inferiore è l'estremo destro della semiretta dei minoranti. Qui $\sup A$ non appartiene ad $A$, mentre $\inf A$ appartiene ad $A$.
:::

Il ragionamento del punto 2 usa un fatto che dimostriamo solo nella @sec:archimedean: per ogni $\varepsilon$ positivo esiste un $n$ tale che $1/n < \varepsilon$. Usiamo l'esempio qui per la figura, e il @cor:reals-one-over-n lo trasforma in una dimostrazione.

## L'assioma

::: definition def:reals-complete-field (Campo ordinato completo)
Un campo ordinato $F$ è un **campo ordinato completo** se ogni sottoinsieme non vuoto di $F$ limitato superiormente ha un estremo superiore in $F$.
:::

::: lean def:reals-complete-field
:::

Per la @prop:reals-rationals-gap, $\mathbb{Q}$ non è un campo ordinato completo. Prendiamo l'esistenza di un campo ordinato completo come punto di partenza del volume.

::: definition def:reals-real-numbers (I numeri reali)
Il sistema dei **numeri reali** $\mathbb{R}$ è un campo ordinato completo. I suoi elementi sono i numeri reali.
:::

Questa definizione richiede due fatti che non dimostriamo in questo capitolo: esiste un campo ordinato completo, e due campi ordinati completi qualsiasi sono lo stesso campo, a meno di cambiare nome agli elementi. La @sec:constructions-of-r ne costruisce uno a partire da $\mathbb{Q}$ ed enuncia il secondo fatto come @prop:reals-unique-field. Da qui in poi, tutto ciò che usiamo di $\mathbb{R}$ è l'elenco degli assiomi da A1 a O4 e la completezza. Ogni fatto sui numeri reali in questo volume è un teorema che segue da essi.

La completezza è enunciata per i maggioranti, ma dà senza altro lavoro anche il caso dei minoranti. Basta ribaltare la retta rispetto a 0.

::: proposition prop:reals-inf-exists (Esistenza degli estremi inferiori)
Ogni sottoinsieme non vuoto $A$ di $\mathbb{R}$ limitato inferiormente ha un estremo inferiore, e $\inf A = -\sup(-A)$, dove $-A = \{ -a : a \in A \}$.
:::

::: proof
Per il punto 2 della @prop:reals-order-rules, $b$ è un minorante di $A$ se e solo se $-b$ è un maggiorante di $-A$. Quindi $-A$ è non vuoto e limitato superiormente, e ha un estremo superiore $s$. Allora $-s$ è un minorante di $A$. Se $b$ è un qualsiasi minorante di $A$, allora $-b$ è un maggiorante di $-A$, quindi $s \le -b$, e $-s \ge b$. Quindi $-s$ è il massimo dei minoranti.
:::

## Vicino all'estremo superiore

L'estremo superiore è un maggiorante che non si può spostare più a sinistra. Se lo sposti a sinistra di qualsiasi quantità $\varepsilon > 0$, il nuovo punto non è più un maggiorante, quindi qualche elemento dell'insieme lo supera. Questa è la forma in cui le dimostrazioni del volume usano l'estremo superiore. La @fig:reals-sup-approx la mostra per un insieme.

::: proposition prop:reals-sup-approx (Proprietà di approssimazione)
Sia $A$ un sottoinsieme non vuoto di $\mathbb{R}$ e sia $s$ un maggiorante di $A$. Allora $s = \sup A$ se e solo se per ogni $\varepsilon > 0$ esiste un $a \in A$ con $a > s - \varepsilon$.
:::

::: proof
Sia $s = \sup A$ e $\varepsilon > 0$. Il numero $s - \varepsilon$ è minore di $s$, quindi non è un maggiorante di $A$. Quindi qualche $a \in A$ ha $a > s - \varepsilon$.

Viceversa, supponiamo che la condizione valga e sia $b$ un maggiorante di $A$. Se $b < s$, prendiamo $\varepsilon = s - b$. Qualche $a \in A$ ha $a > s - \varepsilon = b$, il che contraddice la scelta di $b$. Quindi $b \ge s$, e $s$ è il minimo dei maggioranti.
:::

::: figure fig:reals-sup-approx {fig=n1-sup-approx width=1}
La proprietà di approssimazione per $A = \{1 - 1/n\}$ con $\sup A = 1$. Per ogni $\varepsilon$, qualche elemento di $A$ cade nella fascia da $1 - \varepsilon$ a 1. (a) $\varepsilon = 0.3$: l'elemento $3/4$ è nella fascia. (b) $\varepsilon = 0.1$: la fascia è più stretta, e il primo elemento che vi cade è $10/11$.
:::

::: example ex:reals-sup-approx-numbers (La proprietà con i numeri)
Per $A = \{1 - 1/n\}$ e $\varepsilon = 0.1$, serve $1 - 1/n > 0.9$, cioè $n > 10$. L'elemento $1 - 1/11 = 10/11 \approx 0.909$ è il primo nella fascia. Per $\varepsilon = 0.001$ serve $n > 1000$. Per quanto piccolo sia $\varepsilon$, c'è un elemento di $A$ che dista da 1 meno di $\varepsilon$, e nessuno supera 1.
:::

L'estremo inferiore ha la proprietà speculare: $t = \inf A$ per un minorante $t$ se e solo se per ogni $\varepsilon > 0$ qualche $a \in A$ ha $a < t + \varepsilon$.

::: pitfall pit:reals-sup-not-max
L'estremo superiore può non appartenere all'insieme, e un insieme limitato superiormente può non avere un massimo. «Sia $a$ l'elemento più grande di $A$» è un errore, a meno che $A$ sia finito o che tu abbia dimostrato che $\sup A \in A$. Al suo posto si usa la proprietà di approssimazione: dà elementi vicini quanto vuoi a $\sup A$.
:::

::: check chk:completeness-axiom
1. Trova $\sup$ e $\inf$ di $\{ (-1)^n / n : n = 1, 2, 3, \dots \}$. Quale di essi appartiene all'insieme?
2. $\mathbb{N}$ è limitato inferiormente? Limitato superiormente?
3. Sia $A = \{ x \in \mathbb{R} : 0 < x < 1 \}$ e $\varepsilon = 0.01$. Trova un $a \in A$ con $a > \sup A - \varepsilon$.
:::
