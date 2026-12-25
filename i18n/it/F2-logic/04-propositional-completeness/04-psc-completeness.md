---
title: Il teorema di completezza
source: content/F2-logic/04-propositional-completeness/04-psc-completeness.md
source_hash: "27c74112"
translator: agent
reviewed_by: ""
---

Ora leggiamo un'assegnazione da un insieme coerente massimale e dimostriamo che rende vere esattamente le formule dell'insieme. Con il lemma di Lindenbaum questo dimostra che ogni insieme coerente è soddisfacibile, e la completezza segue dalla @prop:psc-completeness-form.

## Il lemma di verità

Sia $\Gamma^*$ un insieme coerente massimale. Definiamo l'assegnazione $v$ su tutte le variabili mediante
$$ v(p) = \begin{cases} 1 & \text{se } p \in \Gamma^*, \\ 0 & \text{se } p \notin \Gamma^*. \end{cases} $$
La definizione considera solo le variabili. Il lemma successivo afferma che lo stesso vale per le formule.

::: lemma lem:psc-truth-lemma (Lemma di verità)
Sia $\Gamma^*$ un insieme coerente massimale e $v$ l'assegnazione qui sopra. Per ogni formula $\varphi$: $\overline{v}(\varphi) = 1$ se e solo se $\varphi \in \Gamma^*$.
:::

::: proof
Per induzione sulle formule (@thm:plf-induction-formulas). Come nella @sec:psc-soundness, $\neg \psi$ sta per $\psi \to \bot$ e $\psi \leftrightarrow \chi$ per una congiunzione di due implicazioni, quindi trattiamo le variabili, $\bot$, $\wedge$, $\vee$ e $\to$. Usiamo le parti della @prop:psc-maximal-properties.

1. Per una variabile $p$, l'affermazione è la definizione di $v$.
2. $\overline{v}(\bot) = 0$, e $\bot \notin \Gamma^*$ per il punto 2.
3. $\overline{v}(\psi \wedge \chi) = 1$ se e solo se $\overline{v}(\psi) = 1$ e $\overline{v}(\chi) = 1$. Per l'ipotesi induttiva ciò vale se e solo se $\psi \in \Gamma^*$ e $\chi \in \Gamma^*$, il che per il punto 4 vale se e solo se $\psi \wedge \chi \in \Gamma^*$.
4. $\overline{v}(\psi \vee \chi) = 1$ se e solo se $\overline{v}(\psi) = 1$ oppure $\overline{v}(\chi) = 1$, se e solo se $\psi \in \Gamma^*$ oppure $\chi \in \Gamma^*$, se e solo se $\psi \vee \chi \in \Gamma^*$ per il punto 5.
5. $\overline{v}(\psi \to \chi) = 1$ se e solo se $\overline{v}(\psi) = 0$ oppure $\overline{v}(\chi) = 1$, se e solo se $\psi \notin \Gamma^*$ oppure $\chi \in \Gamma^*$, se e solo se $\psi \to \chi \in \Gamma^*$ per il punto 6.
:::

::: lean lem:psc-truth-lemma
:::

Il lemma di verità è il punto in cui derivazioni e verità si incontrano. Ogni parte della @prop:psc-maximal-properties è stata dimostrata con le regole di un connettivo, e ogni caso dell'induzione usa la tavola di verità dello stesso connettivo. La @fig:psc-truth-lemma segue l'induzione su una formula.

::: figure fig:psc-truth-lemma {fig=f2-psc-truth-lemma width=0.8}
Il lemma di verità sull'albero di formazione di $(p \wedge \neg q) \to (q \vee r)$, per un insieme coerente massimale $\Gamma^*$ con $p \in \Gamma^*$, $q \notin \Gamma^*$ e $r \notin \Gamma^*$. Le foglie ricevono i loro valori da $v$. Ogni nodo sopra di esse appartiene a $\Gamma^*$ (contrassegnato) esattamente quando il suo valore è $1$, per la parte della @prop:psc-maximal-properties relativa al rispettivo connettivo. La radice non appartiene a $\Gamma^*$, e il suo valore è $0$.
:::

## Completezza

::: theorem thm:psc-completeness (Completezza)
1. Ogni insieme coerente di formule è soddisfacibile.
2. Per ogni insieme $\Gamma$ di formule e ogni formula $\varphi$: se $\Gamma \models \varphi$, allora $\Gamma \vdash \varphi$.
:::

::: proof
1. Sia $\Gamma$ coerente. Per il lemma di Lindenbaum (@thm:psc-lindenbaum), $\Gamma \subseteq \Gamma^*$ per un insieme coerente massimale $\Gamma^*$. Sia $v$ l'assegnazione definita da $\Gamma^*$. Per il @lem:psc-truth-lemma, $\overline{v}(\varphi) = 1$ per ogni $\varphi \in \Gamma^*$, e in particolare per ogni $\varphi \in \Gamma$. Quindi $v$ soddisfa $\Gamma$.
2. Ciò segue dal punto 1 per la @prop:psc-consistent-iff e la @prop:psc-completeness-form.
:::

::: lean thm:psc-completeness
:::

Il **teorema di completezza** e il teorema di correttezza insieme danno l'accordo che questo capitolo si era proposto di dimostrare.

::: corollary cor:psc-strong-completeness (Correttezza e completezza)
Per ogni insieme $\Gamma$ di formule e ogni formula $\varphi$, $\Gamma \vdash \varphi$ se e solo se $\Gamma \models \varphi$. Un insieme di formule è coerente se e solo se è soddisfacibile. In particolare, $\vdash \varphi$ se e solo se $\varphi$ è una tautologia.
:::

::: proof
La prima affermazione è il @thm:psc-soundness con il punto 2 del @thm:psc-completeness. La seconda è il @cor:psc-satisfiable-consistent con il punto 1 del @thm:psc-completeness. L'ultima affermazione è il caso $\Gamma = \varnothing$, poiché $\models \varphi$ afferma che $\varphi$ è una tautologia.
:::

::: lean cor:psc-strong-completeness
:::

Il caso $\Gamma = \varnothing$ è detto *completezza debole*. La forma per ogni insieme $\Gamma$, anche infinito, è la *completezza forte*, ed è la forma che dà la compattezza nella @sec:psc-compactness. E. Post dimostrò nel 1921 che le formule dimostrabili di un sistema di assiomi per la logica proposizionale sono esattamente le tautologie [@post1921].

La dimostrazione della completezza non produce una derivazione. Mostra che se non esiste una derivazione di $\varphi$ da $\Gamma$, allora esiste un contromodello, e quindi mostra che una derivazione esiste senza trovarla. Per una tautologia $\varphi$ con $n$ variabili, una derivazione si può trovare con una costruzione diretta che segue le $2^n$ righe della tavola (@exr:psc-rows). Esiste anche un metodo rozzo che funziona sempre per un $\Gamma$ finito. Si elencano tutte le derivazioni in ordine di grandezza e si verifica ciascuna con l'@alg:pnd-check finché una non deduce $\varphi$ da $\Gamma$. Per la completezza, la ricerca termina quando $\Gamma \models \varphi$.

## Decidere la derivabilità

::: corollary cor:psc-decidable (La derivabilità è decidibile)
Esiste un algoritmo che decide, per un insieme finito $\Gamma$ di formule e una formula $\varphi$, se $\Gamma \vdash \varphi$.
:::

::: proof
Per il @cor:psc-strong-completeness, $\Gamma \vdash \varphi$ vale esattamente quando $\Gamma \models \varphi$. La tavola di verità delle formule di $\Gamma$ e di $\varphi$ decide $\Gamma \models \varphi$ (@alg:plf-truth-table): si controllano le righe, in numero finito, sulle variabili di $\Gamma$ e $\varphi$.
:::

::: lean cor:psc-decidable
:::

Questo risponde a una domanda a cui il Capitolo 3 non poteva rispondere con le sole regole. La ricerca di una derivazione può durare per sempre, quando non ne esiste nessuna. La ricerca di un contromodello si ferma dopo $2^n$ righe. Le due ricerche insieme decidono la domanda, e anche la tavola da sola lo fa. Il programma `Countermodel` della @sec:psc-soundness dà la stessa risposta più rapidamente su molti ingressi. Allo stesso modo, la coerenza di un insieme finito è decidibile: $\Gamma$ è coerente esattamente quando la congiunzione delle sue formule è soddisfacibile.

Il tempo della tavola è esponenziale nel numero delle variabili. Non si conosce alcun algoritmo che decida la derivabilità in tempo polinomiale. La domanda $\vdash \varphi$ chiede se $\varphi$ sia una tautologia, cioè se $\neg \varphi$ sia insoddisfacibile. Questo è il problema SAT del Capitolo 2 con la risposta invertita.

::: check chk:psc-completeness
1. Supponiamo che $\Gamma^*$ contenga $p$, $\neg q$ e $r$. Contiene $(p \to q) \vee r$? Rispondi con il lemma di verità e senza derivazioni.
2. Quale parte della @prop:psc-maximal-properties serve nel caso $\to$ del lemma di verità? Quali regole della deduzione naturale usava quella parte?
3. Per il @cor:psc-strong-completeness, la formula $p \to (q \to p)$ è derivabile? E $(p \to q) \to p$?
:::
