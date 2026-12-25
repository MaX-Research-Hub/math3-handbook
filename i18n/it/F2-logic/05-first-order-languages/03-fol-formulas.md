---
title: Formule, variabili libere e legate
source: content/F2-logic/05-first-order-languages/03-fol-formulas.md
source_hash: "c33b3d25"
translator: agent
reviewed_by: ""
---

I termini danno un nome agli oggetti. Le formule dicono qualcosa su di essi. Le formule più semplici dicono che due termini sono uguali o che una relazione vale tra termini. I connettivi del Capitolo 1 e i due quantificatori costruiscono il resto. Questa sezione definisce le formule, dimostra che ogni formula si legge in un solo modo e distingue le variabili di una formula in libere e legate.

## Formule

::: definition def:fol-formula (Formula del primo ordine)
Sia $\mathcal{L}$ un linguaggio. Una *formula atomica* di $\mathcal{L}$ è una stringa di una di queste forme:

1. $\bot$;
2. $= t_1 t_2$ per termini $t_1$ e $t_2$ di $\mathcal{L}$;
3. $R t_1 \cdots t_n$ per un simbolo di relazione $n$-ario $R$ di $\mathcal{L}$ e termini $t_1, \dots, t_n$ di $\mathcal{L}$.

Una *sequenza di costruzione di formule* è una sequenza finita di stringhe $\sigma_1, \dots, \sigma_m$ in cui ogni $\sigma_k$ è atomica, $\neg \sigma_i$, $(\sigma_i \circ \sigma_j)$ per un connettivo binario $\circ$, $\forall x \, \sigma_i$ oppure $\exists x \, \sigma_i$, con $i, j < k$. Una **formula del primo ordine** di $\mathcal{L}$, o formula, è l'ultima stringa di una qualche sequenza di costruzione di formule.
:::

::: lean def:fol-formula
:::

Quindi queste formule si costruiscono come le formule proposizionali della @def:plf-formula, con due modifiche. Le formule atomiche sono ora stringhe di termini con un simbolo di relazione o $=$ davanti, al posto delle variabili proposizionali. E ci sono due nuove regole: se $\varphi$ è una formula e $x$ è una variabile, allora $\forall x \, \varphi$ e $\exists x \, \varphi$ sono formule. Il quantificatore $\forall x$ si legge «per ogni $x$» e $\exists x$ si legge «esiste un $x$ tale che», come in F1 (@def:universal-quantifier, @def:existential-quantifier). Nota che $\forall x \, \varphi$ è una formula per ogni $\varphi$, anche quando $x$ non compare in $\varphi$.

Come per i termini, scriviamo le formule atomiche nella notazione usuale: $t_1 = t_2$ per $= t_1 t_2$, $R(t_1, \dots, t_n)$ per $R t_1 \cdots t_n$, e $t_1 < t_2$ per un simbolo di relazione binario che non è una lettera. Omettiamo le parentesi più esterne, come nel Capitolo 1. Mettiamo le parentesi attorno a una formula atomica nella notazione usuale dopo $\neg$ o un quantificatore, e scriviamo $\neg (x = y)$ e $\forall x \, (x < y)$, in modo che si veda dove finisce la formula atomica.

::: example ex:fol-formulas (Formule dell'aritmetica)
In $\mathcal{L}_{\mathrm{ar}}$ la stringa ufficiale $\forall x \, \exists y \, {<} x y$ è una formula, per la sequenza di costruzione ${<} x y$, $\exists y \, {<} x y$, $\forall x \, \exists y \, {<} x y$. Nella notazione usuale è $\forall x \, \exists y \, (x < y)$. La formula
$$
\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))
$$
dice che un prodotto è $0$ solo quando un fattore è $0$. Le stringhe $x + y$, $\forall x$, $\exists 0 \, (0 = 0)$ e $S(x < y)$ non sono formule. La prima è un termine, la seconda non ha corpo, la terza quantifica un simbolo di costante, e la quarta applica un simbolo di funzione a una formula.
:::

## Leggibilità unica delle formule

Una formula deve essere leggibile in un solo modo, così che le definizioni per ricorsione delle sezioni successive abbiano senso. La dimostrazione usa la leggibilità unica dei termini per le formule atomiche e un'induzione diretta per il resto.

::: proposition prop:fol-formula-readability (Leggibilità unica delle formule)
1. Se una formula è un segmento iniziale di un'altra formula, allora le due formule sono uguali.
2. Ogni formula è esattamente di una delle forme: atomica, $\neg \psi$, $(\psi \circ \chi)$, $\forall x \, \psi$ oppure $\exists x \, \psi$. Le formule $\psi$ e $\chi$, il connettivo $\circ$ e la variabile $x$ sono determinati dalla formula, e così pure i termini e il simbolo di una formula atomica.
:::

::: proof
1. Sia $\varphi$ un segmento iniziale di $\psi$. Usiamo l'induzione forte sulla lunghezza di $\varphi$, la stringa più corta. Le due stringhe iniziano con lo stesso simbolo, e il primo simbolo decide la forma, per definizione.

   - Se è $\bot$, allora $\varphi = \psi = \bot$.
   - Se è un simbolo di relazione $R$, allora $\varphi = R t_1 \cdots t_n$ e $\psi = R u_1 \cdots u_n$, e uno dei due termini $t_1$ e $u_1$ è un segmento iniziale dell'altro. Quindi $t_1 = u_1$ per il @cor:fol-term-no-prefix, e nello stesso modo $t_2 = u_2$, fino a $t_n = u_n$. Quindi $\varphi = \psi$. Il simbolo $=$ è il caso $n = 2$.
   - Se è $\neg$, allora $\varphi = \neg \varphi'$ e $\psi = \neg \psi'$, e $\varphi'$ è un segmento iniziale di $\psi'$ più corto di $\varphi$. Per l'ipotesi induttiva $\varphi' = \psi'$.
   - Se è un quantificatore, allora il secondo simbolo di entrambe le stringhe è la stessa variabile $x$, e il ragionamento è lo stesso che per $\neg$.
   - Se è $($, allora $\varphi = (\varphi_1 \circ \varphi_2)$ e $\psi = (\psi_1 \circ' \psi_2)$. Una delle formule $\varphi_1$ e $\psi_1$ è un segmento iniziale dell'altra, e quella più corta è più corta di $\varphi$. Per l'ipotesi induttiva, applicata alla più corta, $\varphi_1 = \psi_1$. Quindi $\circ = \circ'$, e $\varphi_2 )$ è un segmento iniziale di $\psi_2 )$. Allora una delle formule $\varphi_2$ e $\psi_2$ è un segmento iniziale dell'altra, e come prima $\varphi_2 = \psi_2$.

2. Il primo simbolo decide la forma. Le parti sono determinate dagli stessi passi del punto 1. Se $(\varphi_1 \circ \varphi_2) = (\psi_1 \circ' \psi_2)$, allora una delle formule $\varphi_1$ e $\psi_1$ è un segmento iniziale dell'altra, quindi sono uguali per il punto 1, e il resto segue.
:::

Quindi ogni formula ha un solo albero di formazione, e le definizioni per ricorsione sulle formule funzionano, con la dimostrazione del @thm:plf-recursion-formulas. Le sottoformule di una formula sono definite come nella @def:plf-subformula, con la nuova clausola $\operatorname{Sub}(\forall x \, \psi) = \{\forall x \, \psi\} \cup \operatorname{Sub}(\psi)$, e lo stesso per $\exists$. La *profondità dei quantificatori* $\operatorname{qd}(\varphi)$ è $0$ per una formula atomica, è $\operatorname{qd}(\psi) + 1$ per $\forall x \, \psi$ e $\exists x \, \psi$, e i connettivi non la cambiano: $\operatorname{qd}(\neg \psi) = \operatorname{qd}(\psi)$ e $\operatorname{qd}((\psi \circ \chi)) = \max(\operatorname{qd}(\psi), \operatorname{qd}(\chi))$. L'induzione sulle formule dimostra un'affermazione su tutte le formule a partire dal caso atomico e un passo per ogni connettivo e ogni quantificatore.

## Occorrenze libere e legate

In $\forall x \, (x < y)$ le variabili $x$ e $y$ svolgono ruoli diversi. La formula dice qualcosa su $y$: che ogni elemento è minore di $y$. Non dice nulla su un particolare $x$, e $\forall z \, (z < y)$ dice la stessa cosa. F1 chiamava $x$ una [[bound-variable|variabile legata]] qui. In una formula una variabile può comparire molte volte, e la stessa variabile può essere legata in un punto e non in un altro, quindi classifichiamo le occorrenze, non le variabili.

::: definition def:fol-free-occurrence (Occorrenze libere e legate)
Un'occorrenza di un quantificatore $\forall x$ o $\exists x$ in una formula $\varphi$ dà inizio a una sottoformula $\forall x \, \psi$ o $\exists x \, \psi$ di $\varphi$, e $\psi$ è l'*ambito* di questa occorrenza. Un'occorrenza di una variabile $x$ in $\varphi$ è *legata* quando si trova in una sottoformula $\forall x \, \psi$ o $\exists x \, \psi$ di $\varphi$, con la stessa variabile $x$. Altrimenti è un'occorrenza **libera**. L'insieme $\operatorname{FV}(\varphi)$ è l'insieme delle variabili che hanno un'occorrenza libera in $\varphi$.
:::

La $x$ subito dopo $\forall$ è essa stessa legata, per questa definizione. Un'occorrenza di $x$ in un termine $t$ è libera nelle formule atomiche che contengono $t$, poiché una formula atomica non ha quantificatori. L'insieme $\operatorname{FV}$ ha una ricorsione, che le dimostrazioni e i programmi usano.

::: lemma lem:fol-free-variables (Le variabili libere per ricorsione)
Per le formule atomiche, $\operatorname{FV}(\bot) = \varnothing$, $\operatorname{FV}(t_1 = t_2) = \operatorname{var}(t_1) \cup \operatorname{var}(t_2)$ e $\operatorname{FV}(R(t_1, \dots, t_n)) = \operatorname{var}(t_1) \cup \dots \cup \operatorname{var}(t_n)$. Per le altre forme,
$$
\operatorname{FV}(\neg \psi) = \operatorname{FV}(\psi), \quad \operatorname{FV}((\psi \circ \chi)) = \operatorname{FV}(\psi) \cup \operatorname{FV}(\chi), \quad \operatorname{FV}(\forall x \, \psi) = \operatorname{FV}(\exists x \, \psi) = \operatorname{FV}(\psi) \setminus \{x\} .
$$
:::

::: proof
Una formula atomica non ha quantificatori, quindi ogni occorrenza di una variabile in essa è libera. Le sottoformule di $\neg \psi$ diverse da $\neg \psi$ stessa sono le sottoformule di $\psi$, e $\neg \psi$ non inizia con un quantificatore, quindi un'occorrenza in $\psi$ è libera in $\neg \psi$ esattamente quando è libera in $\psi$. Lo stesso vale per $(\psi \circ \chi)$. In $\forall x \, \psi$ ogni occorrenza di $x$ si trova nella sottoformula $\forall x \, \psi$, quindi è legata. Un'occorrenza di una variabile $y \neq x$ si trova in una sottoformula $\forall y \, \theta$ di $\forall x \, \psi$ esattamente quando si trova in una sottoformula di questo tipo di $\psi$.
:::

::: definition def:fol-sentence (Enunciato)
Un **enunciato** è una formula senza occorrenze libere di una variabile, cioè una formula $\sigma$ con $\operatorname{FV}(\sigma) = \varnothing$.
:::

::: lean def:fol-sentence
:::

L'enunciato $\forall x \, \exists y \, (x < y)$ fa un'affermazione su una struttura, vera o falsa. La formula $\exists y \, (x < y)$ fa un'affermazione su un elemento $x$, ed è vera per alcuni elementi e falsa per altri. In questo modo una formula con variabili libere si comporta come un predicato in F1, e un enunciato come una proposizione.

::: example ex:fol-free-bound (Una variabile sia libera sia legata)
Sia $\varphi$ la formula $\forall x \, R(x, y) \to \exists y \, R(x, y)$, nel linguaggio $\{c, f, R\}$. La $x$ dopo $\forall$ e la $x$ in $R(x, y)$ nella prima parte sono legate. La $y$ nella prima parte è libera. Nella seconda parte la $y$ dopo $\exists$ e la $y$ in $R(x, y)$ sono legate, e $x$ è libera. Quindi $\operatorname{FV}(\varphi) = \{x, y\}$, ed entrambe le variabili hanno anche occorrenze legate. La @fig:fol-free-bound segna ogni occorrenza.
:::

::: figure fig:fol-free-bound {fig=f2-fol-free-bound width=0.9}
La formula $\forall x \, R(x, y) \to \exists y \, R(x, y)$ con le sue occorrenze di variabili. Un arco unisce ogni occorrenza legata al quantificatore che la lega. Le occorrenze libere, $y$ nella prima parte e $x$ nella seconda, non hanno arco.
:::

Una formula come quella dell'@ex:fol-free-bound è lecita ma difficile da leggere. Quando scriviamo formule, cerchiamo di usare ogni variabile solo libera o solo legata, e di legare ogni variabile una sola volta. La @prop:fol-renaming mostra che una variabile legata si può sempre rinominare, quindi non perdiamo nulla.

Scriviamo $\varphi(x_1, \dots, x_n)$ per una formula $\varphi$ quando vogliamo indicare che $\operatorname{FV}(\varphi) \subseteq \{x_1, \dots, x_n\}$, con variabili distinte $x_1, \dots, x_n$. La notazione non afferma che ogni $x_i$ compaia libera in $\varphi$. Nel pacchetto examples/F2/fol, la funzione `FreeVars` calcola $\operatorname{FV}(\varphi)$ mediante la ricorsione del @lem:fol-free-variables, e per la formula dell'@ex:fol-free-bound restituisce la lista $y, x$, nell'ordine della prima occorrenza libera.

::: check chk:fol-formulas
1. Scrivi $\forall x \, (R(x, c) \to \exists y \, \neg R(f(y), x))$ in forma ufficiale, ed elenca le sue sottoformule.
2. Trova $\operatorname{FV}$ di $\exists x \, (x < y) \wedge \forall y \, (y < x)$, e segna ogni occorrenza di $x$ e $y$ come libera o legata.
3. Quali di queste sono enunciati: $\forall x \, (x = x)$, $\forall x \, (x = y)$, $\exists y \, \forall x \, (x = y)$, $0 < S(0)$?
:::
