---
title: Aritmetica di Robinson e aritmetica di Peano
source: content/F2-logic/10-peano-arithmetic/02-pa-axioms.md
source_hash: "f77c13b5"
translator: agent
reviewed_by: ""
---

Questa sezione fissa il linguaggio e scrive due insiemi di assiomi. Il primo è un elenco finito di fatti sul successore, la somma e il prodotto. Il secondo aggiunge l'assioma di induzione della @sec:pa-two-kinds per ogni formula.

## Il linguaggio e il modello standard

::: definition def:pa-language (Linguaggio dell'aritmetica)
Il *linguaggio dell'aritmetica* $\mathcal{L}_A$ ha un simbolo di costante $0$, un simbolo di funzione unario $S$, due simboli di funzione binari $+$ e $\cdot$, e un simbolo di relazione binario $<$.
:::

::: lean def:pa-language
:::

Questo è il linguaggio $\mathcal{L}_{\mathrm{ar}}$ del Capitolo 5 e $\mathcal{L}_A$ del Capitolo 8. Scriviamo $x + y$, $x \cdot y$ e $x < y$, con il simbolo tra gli argomenti, $x \leq y$ per $x < y \vee x = y$, e $x \neq y$ per $\neg (x = y)$.

::: definition def:pa-standard-model (Modello standard)
Il **modello standard dell'aritmetica** è la $\mathcal{L}_A$-struttura $\mathfrak{N} = (\mathbb{N}, 0, S, +, \cdot, <)$ con universo $\mathbb{N}$, in cui $0$ è il numero $0$, $S(n) = n + 1$, e $+$, $\cdot$ e $<$ hanno il loro significato abituale. La sua teoria $\operatorname{Th}(\mathfrak{N})$ si chiama *aritmetica vera*.
:::

::: lean def:pa-standard-model
:::

::: definition def:pa-numeral (Numerale)
Per ogni $n \in \mathbb{N}$ il **numerale** $\bar{n}$ è il termine chiuso definito per ricorsione: $\bar{0} = 0$ e $\overline{n + 1} = S(\bar{n})$.
:::

::: lean def:pa-numeral
:::

Quindi $\bar{3}$ è $S(S(S(0)))$. In $\mathfrak{N}$ il valore di $\bar{n}$ è $n$, per induzione su $n$. In un'altra struttura $\mathfrak{M}$ il valore $\bar{n}^{\mathfrak{M}}$ è l'elemento raggiunto da $0^{\mathfrak{M}}$ con $n$ passi di $S^{\mathfrak{M}}$.

## Aritmetica di Robinson

::: definition def:pa-robinson (Aritmetica di Robinson)
L'**aritmetica di Robinson** $\mathsf{Q}$ è l'insieme delle chiusure universali di queste otto formule.

| Nome | Assioma |
|---|---|
| Q1 | $S(x) \neq 0$ |
| Q2 | $S(x) = S(y) \to x = y$ |
| Q3 | $x \neq 0 \to \exists y \, (x = S(y))$ |
| Q4 | $x + 0 = x$ |
| Q5 | $x + S(y) = S(x + y)$ |
| Q6 | $x \cdot 0 = 0$ |
| Q7 | $x \cdot S(y) = x \cdot y + x$ |
| Q8 | $x < y \leftrightarrow \exists z \, (x + S(z) = y)$ |
:::

::: lean def:pa-robinson
:::

Gli assiomi da Q1 a Q7 sono quelli di R. M. Robinson. Q8 definisce l'ordine a partire dalla somma, poiché il nostro linguaggio ha il simbolo $<$. Ogni assioma è vero in $\mathfrak{N}$. Gli assiomi da Q4 a Q7 sono le definizioni ricorsive della somma e del prodotto date nel Capitolo 7 di F1.

Per dimostrare che $\mathsf{Q} \vdash \sigma$ mostreremo che ogni modello di $\mathsf{Q}$ soddisfa $\sigma$. Allora $\mathsf{Q} \models \sigma$, e $\mathsf{Q} \vdash \sigma$ per il @cor:henk-strong-completeness. Nelle dimostrazioni diamo nomi agli elementi di un modello mediante i termini del linguaggio, e scriviamo $0$, $S$, $+$, $\cdot$ e $<$ per i loro valori nel modello. Usiamo questo metodo in tutto il capitolo.

::: proposition prop:pa-numerals (Q calcola con i numerali)
Per tutti gli $n, m \in \mathbb{N}$:

1. $\mathsf{Q} \vdash \bar{n} + \bar{m} = \overline{n + m}$ e $\mathsf{Q} \vdash \bar{n} \cdot \bar{m} = \overline{n m}$;
2. se $n \neq m$, allora $\mathsf{Q} \vdash \bar{n} \neq \bar{m}$;
3. $\mathsf{Q} \vdash \neg (x < 0)$ e $\mathsf{Q} \vdash x < S(y) \leftrightarrow (x < y \vee x = y)$; quindi per $n \geq 1$, $\mathsf{Q} \vdash x < \bar{n} \leftrightarrow (x = \bar{0} \vee x = \bar{1} \vee \dots \vee x = \overline{n - 1})$;
4. se $n < m$, allora $\mathsf{Q} \vdash \bar{n} < \bar{m}$, e se $n \geq m$, allora $\mathsf{Q} \vdash \neg (\bar{n} < \bar{m})$.
:::

::: proof
Sia $\mathfrak{M}$ un modello di $\mathsf{Q}$. Ogni induzione qui sotto è su un numero $m$ o $n$ di $\mathbb{N}$, fuori dalla teoria. La teoria $\mathsf{Q}$ non ha assiomi di induzione.

1. Per $m = 0$ vale $\bar{n} + \bar{0} = \bar{n}$ per Q4. Per il passo, $\bar{n} + \overline{m + 1} = \bar{n} + S(\bar{m}) = S(\bar{n} + \bar{m}) = S(\overline{n + m}) = \overline{n + m + 1}$ per Q5 e l'ipotesi induttiva. Per il prodotto, $\bar{n} \cdot \bar{0} = 0$ per Q6, e $\bar{n} \cdot S(\bar{m}) = \bar{n} \cdot \bar{m} + \bar{n} = \overline{n m} + \bar{n} = \overline{n m + n}$ per Q7, l'ipotesi e la parte relativa alla somma.
2. Sia $n < m$, e usiamo l'induzione su $n$. Se $n = 0$, allora $\bar{m} = S(\overline{m - 1}) \neq 0$ per Q1. Se $n \geq 1$ e $\bar{n} = \bar{m}$, allora $S(\overline{n - 1}) = S(\overline{m - 1})$, quindi $\overline{n - 1} = \overline{m - 1}$ per Q2, in contraddizione con l'ipotesi.
3. Per Q8, $x < 0$ significa $x + S(z) = 0$ per un certo $z$. Ma $x + S(z) = S(x + z) \neq 0$ per Q5 e Q1. Inoltre, $x < S(y)$ significa $x + S(z) = S(y)$ per un certo $z$, cioè $S(x + z) = S(y)$, cioè $x + z = y$ per Q2. Per Q3, $z = 0$ oppure $z = S(w)$. Se $z = 0$, allora $x = y$ per Q4. Se $z = S(w)$, allora $x + S(w) = y$, quindi $x < y$. Il viceversa segue gli stessi passi al contrario. L'ultima affermazione segue per induzione su $n$.
4. Se $n < m$, allora $\bar{n}$ è uno dei termini nell'elenco del punto 3 per $\bar{m}$. Se $n \geq m$ e $\bar{n} < \bar{m}$, allora $\bar{n} = \bar{k}$ per un certo $k < m \leq n$ per il punto 3, in contraddizione con il punto 2.
:::

Quindi $\mathsf{Q}$ decide ogni enunciato senza variabili. Un enunciato così confronta termini chiusi. Per il punto 1 ogni termine chiuso è uguale a un numerale in $\mathsf{Q}$, e i punti 2 e 4 decidono il confronto. La @sec:pa-proves estende questo fatto agli enunciati con quantificatori limitati.

## Che cosa Q non dimostra

La teoria $\mathsf{Q}$ dimostra fatti su numeri particolari. Non dimostra leggi generali come $x + y = y + x$. Per vedere questo costruiamo un modello in cui la legge non vale.

::: proposition prop:pa-q-not-commutative (Un modello di Q dove l'addizione non è commutativa)
$\mathsf{Q} \nvdash \forall x \, \forall y \, (x + y = y + x)$.
:::

::: proof
Sia $M = \mathbb{N} \cup \{a, b\}$ con due nuovi elementi $a$ e $b$. Chiamiamo $a$ e $b$ *nuovi*. Definiamo le operazioni di $\mathfrak{M}$ come segue. Su $\mathbb{N}$ sono quelle abituali. Sia $S(a) = a$ e $S(b) = b$. Per la somma, $x + y = y$ quando $y$ è nuovo, e $x + n = x$ quando $x$ è nuovo e $n \in \mathbb{N}$. Per il prodotto, $x \cdot 0 = 0$, $x \cdot n = x$ quando $x$ è nuovo e $n \geq 1$, $0 \cdot y = 0$ e $n \cdot y = y$ quando $y$ è nuovo e $n \geq 1$, e $x \cdot y = x$ quando $x$ e $y$ sono nuovi. Definiamo $<$ tramite Q8.

Q1, Q2 e Q3 valgono: $S$ è iniettiva, $0$ non è un valore di $S$, e $a = S(a)$, $b = S(b)$. Q4 vale per ogni $x$. Per Q5, se $y$ è nuovo, entrambi i membri sono uguali a $y$, perché $S(y) = y$. Se $y \in \mathbb{N}$ e $x$ è nuovo, entrambi i membri sono uguali a $x$. Su $\mathbb{N}$, Q5 è la legge abituale. Le verifiche di Q6 e Q7 sono simili. Per esempio, per $x$ e $y$ nuovi, $x \cdot S(y) = x \cdot y = x$ e $x \cdot y + x = x + x = x$. Quindi $\mathfrak{M} \models \mathsf{Q}$. Ma $a + b = b$ e $b + a = a$. Quindi $\mathfrak{M}$ non soddisfa $\forall x \, \forall y \, (x + y = y + x)$, e per la correttezza (@thm:fnd-soundness), $\mathsf{Q}$ non lo dimostra.
:::

La @fig:pa-q-countermodel mostra questa struttura. Lo stesso modello mostra che $\mathsf{Q}$ non dimostra $S(x) \neq x$, né $\neg (x < x)$, poiché $a + S(a) = a$.

::: figure fig:pa-q-countermodel {fig=f2-pa-q-countermodel width=0.95}
Il modello di $\mathsf{Q}$ nella @prop:pa-q-not-commutative. I numeri $0, 1, 2, \dots$ con le frecce del successore, e due nuovi punti $a$ e $b$, ciascuno successore di sé stesso. La tabella dà $x + y$ per i punti nuovi: un elemento nuovo a destra vince, e un numero aggiunto a un elemento nuovo lo lascia invariato. Quindi $a + b = b$ mentre $b + a = a$.
:::

## Aritmetica di Peano

::: definition def:pa-induction-schema (Schema di induzione)
Sia $\varphi(x, y_1, \dots, y_m)$ una formula di $\mathcal{L}_A$. Il suo *assioma di induzione* $\mathrm{I}_\varphi$ è l'enunciato
$$ \forall y_1 \cdots \forall y_m \, \Bigl( \bigl( \varphi(0, \bar{y}) \wedge \forall x \, (\varphi(x, \bar{y}) \to \varphi(S(x), \bar{y})) \bigr) \to \forall x \, \varphi(x, \bar{y}) \Bigr) , $$
dove $\bar{y}$ sta per $y_1, \dots, y_m$. Lo **schema di induzione** è l'insieme degli enunciati $\mathrm{I}_\varphi$ per tutte le formule $\varphi$.
:::

::: lean def:pa-induction-schema
:::

Un insieme di assiomi di una sola forma, con un assioma per ogni formula, è uno **schema di assiomi**. Lo schema di induzione è infinito, ma un programma può elencarne i membri e può decidere se un dato enunciato ne sia uno. La @fig:pa-induction-schema elenca i primi membri. Le variabili $y_j$ sono i parametri. In un modello $\mathfrak{M}$, l'assioma $\mathrm{I}_\varphi$ dice che ogni insieme definito da $\varphi$ con parametri in $M$ è tutto $M$, se contiene $0$ ed è chiuso rispetto a $S$.

::: figure fig:pa-induction-schema {fig=f2-pa-induction-schema width=0.95}
Lo schema di induzione come una colonna di assiomi, uno per ogni formula $\varphi$. Ogni assioma copre l'insieme che la sua formula definisce. La colonna va avanti all'infinito, ma raggiunge solo gli insiemi definibili, rappresentati come punti tra i sottoinsiemi del modello.
:::

::: definition def:pa-peano-arithmetic (Aritmetica di Peano)
L'**aritmetica di Peano** $\mathsf{PA}$ è l'insieme di enunciati formato dagli assiomi di $\mathsf{Q}$ e dello schema di induzione.
:::

::: lean def:pa-peano-arithmetic
:::

Ogni assioma di $\mathsf{PA}$ è vero in $\mathfrak{N}$: ogni $\mathrm{I}_\varphi$ vale perché $\mathbb{N}$ soddisfa l'induzione per tutti i sottoinsiemi. Quindi $\mathfrak{N} \models \mathsf{PA}$, e $\mathsf{PA}$ è coerente (@cor:fnd-consistent-if-model). Come nel Capitolo 9, $\operatorname{Cn}(\mathsf{PA})$ è l'insieme degli enunciati che $\mathsf{PA}$ deriva. È contenuto in $\operatorname{Th}(\mathfrak{N})$. Il Capitolo 11 mostra che i due insiemi differiscono.

::: check chk:pa-axioms
1. Usa gli assiomi di $\mathsf{Q}$ per derivare $\bar{1} + \bar{1} = \bar{2}$, indicando l'assioma a ogni passo.
2. Quale assioma di $\mathsf{Q}$ non vale in $(\mathbb{Z}, 0, x \mapsto x + 1, +, \cdot, <)$? L'ordine è ancora dato da Q8?
3. Scrivi l'assioma di induzione $\mathrm{I}_\varphi$ per $\varphi(x, y)$ uguale a $y + x = x + y$. Di quale insieme parla in un modello?
:::
