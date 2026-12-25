---
title: Equivalenza logica
source: content/F1-proofs/01-statements/04-equivalence.md
source_hash: "cd726c7a"
translator: agent
reviewed_by: ""
---

Confronta due frasi relative a una giornata: «non è vero che fa freddo e piove» e «o non fa freddo, o non piove». Con $p$ per «fa freddo» e $q$ per «piove» sono $\neg(p \wedge q)$ e $\neg p \vee \neg q$. Ecco le loro tavole di verità affiancate:

| $p$ | $q$ | $p \wedge q$ | $\neg(p \wedge q)$ | $\neg p$ | $\neg q$ | $\neg p \vee \neg q$ |
| --- | --- | --- | --- | --- | --- | --- |
| V | V | V | F | F | F | F |
| V | F | F | V | F | V | V |
| F | V | F | V | V | F | V |
| F | F | F | V | V | V | V |

La quarta e l'ultima colonna coincidono in ogni riga. Così, qualunque cosa dicano $p$ e $q$, e qualunque siano i loro valori di verità, le due formule danno lo stesso valore di verità. Sono due modi di scrivere un unico enunciato.

::: definition def:logical-equivalence (Equivalenza logica)
Due formule $A$ e $B$ sono **logicamente equivalenti** quando hanno lo stesso valore di verità in ogni riga della tavola di verità di tutte le lettere che vi compaiono. In tal caso scriviamo $A \equiv B$.
:::

Il segno $\equiv$ non è un connettivo. $A \Leftrightarrow B$ è una formula, che è vera in alcune righe e forse falsa in altre; $A \equiv B$ è un'affermazione sulle due formule, che dice che $A \Leftrightarrow B$ è vera in ogni riga. Un'equivalenza logica è la versione logica di un'identità algebrica come $(a + b)^2 = a^2 + 2ab + b^2$, che vale per tutti i numeri $a$ e $b$.

::: proposition prop:de-morgan-logic (Leggi di De Morgan)
Siano $p$ e $q$ enunciati. Allora
$$ \neg(p \wedge q) \equiv \neg p \vee \neg q \qquad\text{e}\qquad \neg(p \vee q) \equiv \neg p \wedge \neg q . $$
:::

::: proof
La tavola all'inizio di questa sezione dimostra la prima legge. Per la seconda legge:

| $p$ | $q$ | $p \vee q$ | $\neg(p \vee q)$ | $\neg p$ | $\neg q$ | $\neg p \wedge \neg q$ |
| --- | --- | --- | --- | --- | --- | --- |
| V | V | V | F | F | F | F |
| V | F | V | F | F | V | F |
| F | V | V | F | V | F | F |
| F | F | F | V | V | V | V |

La quarta e l'ultima colonna coincidono in ogni riga.
:::

::: lean prop:de-morgan-logic
:::

A parole: per negare un «e», nega entrambe le parti e trasforma l'«e» in un «o»; per negare un «o», nega entrambe le parti e trasforma l'«o» in un «e». La negazione di «$x \ge 1$ e $x \le 2$» è «$x < 1$ oppure $x > 2$». La negazione di «il numero è pari o primo» è «il numero è dispari e non è primo».

## Le leggi della logica

Le leggi di De Morgan sono due di una breve lista di equivalenze che usiamo di continuo. Ognuna si può verificare con una tavola, nello stesso modo.

::: proposition prop:stmt-laws (Leggi della logica)
Siano $p$, $q$ e $r$ degli enunciati.

1. Doppia negazione: $\neg\neg p \equiv p$.
2. Leggi commutative: $p \wedge q \equiv q \wedge p$ e $p \vee q \equiv q \vee p$.
3. Leggi associative: $(p \wedge q) \wedge r \equiv p \wedge (q \wedge r)$ e $(p \vee q) \vee r \equiv p \vee (q \vee r)$.
4. Leggi distributive: $p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)$ e $p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$.
5. Leggi idempotenti: $p \wedge p \equiv p$ e $p \vee p \equiv p$.
:::

::: proof
1. Quando $p$ è V, $\neg p$ è F e $\neg\neg p$ è V. Quando $p$ è F, $\neg p$ è V e $\neg\neg p$ è F. In entrambe le righe $\neg\neg p$ ha lo stesso valore di $p$.
2. Le definizioni di $\wedge$ e $\vee$ trattano le loro due parti allo stesso modo: «sono entrambe vere» e «almeno una è vera» non dipendono dall'ordine.
3. Ogni membro della prima legge è vero esattamente quando tutte e tre, $p$, $q$, $r$, sono vere. Ogni membro della seconda legge è falso esattamente quando tutte e tre sono false.
5. $p \wedge p$ è vero quando entrambe le parti sono vere, cioè quando $p$ è vero. $p \vee p$ è vero quando almeno una parte è vera, cioè quando $p$ è vero.

Per le leggi distributive (punto 4), la prima legge ha questa tavola, con otto righe per le tre lettere:

| $p$ | $q$ | $r$ | $q \vee r$ | $p \wedge (q \vee r)$ | $p \wedge q$ | $p \wedge r$ | $(p \wedge q) \vee (p \wedge r)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | V | V | V |
| V | V | F | V | V | V | F | V |
| V | F | V | V | V | F | V | V |
| V | F | F | F | F | F | F | F |
| F | V | V | V | F | F | F | F |
| F | V | F | V | F | F | F | F |
| F | F | V | V | F | F | F | F |
| F | F | F | F | F | F | F | F |

La quinta e l'ultima colonna coincidono. La seconda legge ha una tavola della stessa dimensione, che l'@exr:stmt-second-distributive ti chiede di scrivere.
:::

Le leggi distributive sembrano la legge $a(b + c) = ab + ac$ dei numeri, con $\wedge$ al posto del prodotto e $\vee$ al posto della somma. Ma la logica ne ha due, mentre i numeri ne hanno solo una: $a + bc = (a + b)(a + c)$ è falsa per quasi tutti i numeri.

Due regole ci permettono di usare le leggi all'interno di formule più grandi. Entrambe valgono perché una legge è vera in ogni riga, qualunque siano i valori di verità delle sue lettere.

::: remark rem:stmt-substitution (Usare una legge dentro una formula)
1. In un'equivalenza logica possiamo sostituire una lettera con una formula qualsiasi, la stessa formula in ogni posizione in cui la lettera compare. Per esempio, la prima legge di De Morgan con $\neg r$ al posto di $q$ dà $\neg(p \wedge \neg r) \equiv \neg p \vee \neg\neg r$.
2. Se $A \equiv B$, e $A$ è una parte di una formula più grande, allora possiamo sostituire quella parte con $B$, e la nuova formula è equivalente alla vecchia. Per esempio, $\neg\neg r \equiv r$, quindi $\neg p \vee \neg\neg r \equiv \neg p \vee r$.
3. Se $A \equiv B$ e $B \equiv C$, allora $A \equiv C$. Quindi possiamo scrivere una catena $A \equiv B \equiv C \equiv \dots$ e leggere la prima e l'ultima formula.
:::

## Le implicazioni in altre forme

L'implicazione ha due forme senza la freccia. Sono entrambe la fonte di molte dimostrazioni del Capitolo 3.

::: proposition prop:implication-as-or (Un'implicazione come un o)
Siano $p$ e $q$ degli enunciati. Allora $p \Rightarrow q \equiv \neg p \vee q$.
:::

::: proof
| $p$ | $q$ | $p \Rightarrow q$ | $\neg p$ | $\neg p \vee q$ |
| --- | --- | --- | --- | --- |
| V | V | V | F | V |
| V | F | F | F | F |
| F | V | V | V | V |
| F | F | V | V | V |

La terza e l'ultima colonna coincidono in ogni riga.
:::

La proposizione dice ciò che promette la @sec:if-then: «o non piove, o prendo l'ombrello». Da essa e dalle leggi ricaviamo la negazione di un'implicazione. Scriviamo i passi come una catena, con il motivo di ogni passo a destra. Il primo passo usa la @prop:implication-as-or.

::: example ex:stmt-negate-implication (La negazione di un'implicazione)
$$ \begin{aligned} \neg(p \Rightarrow q) &\equiv \neg(\neg p \vee q) && \text{implicazione come un o} \\ &\equiv \neg\neg p \wedge \neg q && \text{legge di De Morgan} \\ &\equiv p \wedge \neg q && \text{doppia negazione.} \end{aligned} $$
Quindi la negazione di «se piove, prendo l'ombrello» è «piove e non prendo l'ombrello», l'unico caso della @fig:stmt-promise-cases che tradisce la promessa. La negazione di un'implicazione non è un'implicazione.
:::

Ora scambia le due parti di $p \Rightarrow q$ e negale entrambe. Il risultato è il **contronominale** $\neg q \Rightarrow \neg p$ dell'implicazione $p \Rightarrow q$. Il contronominale di «se piove, prendo l'ombrello» è «se non prendo l'ombrello, non piove». Dice la stessa cosa con altre parole: ogni volta che l'ombrello resta a casa, non stava piovendo, perché pioggia senza ombrello non può accadere.

::: proposition prop:contrapositive (Un'implicazione e il suo contronominale)
Siano $p$ e $q$ degli enunciati. Allora $p \Rightarrow q \equiv \neg q \Rightarrow \neg p$.
:::

::: proof
Lo dimostriamo con una catena di leggi, che la @fig:stmt-equivalence-chain rappresenta. Qui «implicazione come un o» designa la @prop:implication-as-or:
$$ \begin{aligned} p \Rightarrow q &\equiv \neg p \vee q && \text{implicazione come un o} \\ &\equiv q \vee \neg p && \text{legge commutativa} \\ &\equiv \neg\neg q \vee \neg p && \text{doppia negazione} \\ &\equiv \neg q \Rightarrow \neg p && \text{implicazione come un o.} \end{aligned} $$
L'ultimo passo usa la @prop:implication-as-or da destra a sinistra, con $\neg q$ al posto di $p$ e $\neg p$ al posto di $q$ (@rem:stmt-substitution).
:::

::: figure fig:stmt-equivalence-chain {fig=f1-equivalence-chain width=1}
La dimostrazione della @prop:contrapositive come catena. Ogni freccia è una legge, e ogni formula è equivalente alla precedente, così la prima formula è equivalente all'ultima.
:::

Una dimostrazione per catena di leggi non ha bisogno di nessuna tavola, e mostra perché le due formule coincidono. Una tavola controlla ogni riga e non richiede alcuna idea. Entrambe sono dimostrazioni complete. Per una formula con molte lettere la catena è più breve: una tavola con cinque lettere ha 32 righe.

::: proposition prop:stmt-iff-two-implications (Un bicondizionale come due implicazioni)
Siano $p$ e $q$ degli enunciati. Allora $p \Leftrightarrow q \equiv (p \Rightarrow q) \wedge (q \Rightarrow p)$.
:::

::: proof
| $p$ | $q$ | $p \Rightarrow q$ | $q \Rightarrow p$ | $(p \Rightarrow q) \wedge (q \Rightarrow p)$ | $p \Leftrightarrow q$ |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | V |
| V | F | F | V | F | F |
| F | V | V | F | F | F |
| F | F | V | V | V | V |

Le ultime due colonne coincidono in ogni riga.
:::

È così che nel Capitolo 3 dimostriamo un enunciato «$p$ se e solo se $q$»: dimostriamo $p \Rightarrow q$, e poi dimostriamo $q \Rightarrow p$.

::: pitfall pit:stmt-four-implications
Un'implicazione $p \Rightarrow q$ ha tre parenti: il viceversa $q \Rightarrow p$, il contronominale $\neg q \Rightarrow \neg p$ e la contraria $\neg p \Rightarrow \neg q$. Solo il contronominale è equivalente all'implicazione. La contraria è il contronominale del viceversa, quindi è equivalente al viceversa. Per gli interi: «se $n$ è divisibile per 4, allora $n$ è pari» è vero, e lo è anche il suo contronominale «se $n$ è dispari, allora $n$ non è divisibile per 4». Il suo viceversa «se $n$ è pari, allora $n$ è divisibile per 4» e la sua contraria «se $n$ non è divisibile per 4, allora $n$ è dispari» sono entrambi falsi per $n = 6$.
:::

::: pitfall pit:stmt-negate-and-carelessly
La negazione di «$p$ e $q$» non è «non $p$ e non $q$». La negazione di «il numero è pari e maggiore di 10» è «il numero è dispari o è minore o uguale a 10». Il numero 4 rende falso l'enunciato originale, ma non è dispari.
:::

::: check chk:stmt-equivalence
1. Scrivi la negazione di «$x > 0$ e $y > 0$», per numeri reali $x$ e $y$, senza usare la parola «non».
2. Scrivi il contronominale e il viceversa di «se un numero intero termina per 5, allora è divisibile per 5». Quale dei due è vero?
3. Dimostra con una catena di leggi che $\neg(p \vee \neg q) \equiv \neg p \wedge q$.
4. $p \Rightarrow q$ è equivalente a $\neg p \Rightarrow \neg q$? Indica una riga della tavola di verità che lo stabilisca.
:::
