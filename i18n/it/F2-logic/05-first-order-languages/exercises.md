---
title: Esercizi
source: content/F2-logic/05-first-order-languages/exercises.md
source_hash: "1481052e"
translator: agent
reviewed_by: ""
---

::: exercise exr:fol-terms-formulas {level=1}
Nel linguaggio $\mathcal{L}_{\mathrm{ar}}$, stabilisci per ogni stringa se sia un termine, una formula o nessuna delle due. Scrivi ogni termine e ogni formula nella notazione usuale.

1. $+ S x \cdot y 0$
2. $S + x$
3. ${<} S 0 + x y$
4. $\forall x = x$
5. $\exists x \, ({<} x y \to \forall y = x y)$
6. $\forall 0 \, {<} 0 0$
7. $\neg = \cdot x x S 0$
:::

::: exercise exr:fol-free-variables {level=1}
Nel linguaggio $\{c, f, R\}$, trova $\operatorname{FV}(\varphi)$ per ogni formula e indica quali formule sono enunciati.

1. $\forall x \, (R(x, y) \to \exists y \, R(y, x))$
2. $\exists x \, R(x, x) \wedge R(x, c)$
3. $\forall x \, \forall y \, (R(x, y) \to R(f(y), f(x)))$
4. $\exists z \, (f(z) = x) \to \forall x \, (f(z) = x)$

Poi dai una formula $\varphi$ con $\operatorname{FV}(\varphi) = \{x\}$ in cui $x$ abbia anche un'occorrenza legata.
:::

::: exercise exr:fol-evaluate-four {level=1}
Stabilisci se è vero ogni enunciato nella struttura $\mathfrak{A}$ della @fig:fol-structure-tables e dai un testimone o un controesempio.

1. $f(c) = f(f(f(f(c))))$
2. $\forall x \, \exists y \, (R(x, y) \wedge \neg (y = x))$
3. $\forall x \, \forall y \, \forall z \, ((R(x, y) \wedge R(y, z)) \to R(x, z))$
4. $\exists x \, R(x, c)$

Stabilisci se è vero ogni enunciato nel grafo $\mathfrak{G}$ della @fig:fol-digraph-structure.

5. $\forall x \, \forall y \, \forall z \, ((E(x, y) \wedge E(y, z)) \to E(z, x))$
6. $\exists x \, \exists y \, (E(x, y) \wedge E(y, x))$
7. $\forall x \, (\exists y \, E(y, x) \to \exists y \, E(x, y))$
:::

::: exercise exr:fol-evaluate-z5 {level=1}
Stabilisci se è vero ogni enunciato del linguaggio $\{0, 1, +, \cdot\}$ in $\mathbb{Z}_5$ e in $\mathbb{Z}_6$.

1. $\forall x \, \exists y \, (x + y = 0)$
2. $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$
3. $\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))$
4. $\exists x \, (x \cdot x = 1 + 1 + 1 + 1)$
5. $\forall x \, (x + x + x + x + x = 0)$
6. $\forall x \, \exists y \, (y \cdot y = x)$
:::

::: exercise exr:fol-count-structures {level=1}
1. Quante strutture per il linguaggio $\{c, f, R\}$ hanno universo $\{0, 1\}$?
2. Quante strutture per un linguaggio con un simbolo di costante e un simbolo di funzione binario hanno un universo con $n$ elementi fissato in anticipo? Calcola il numero per $n = 2$.
3. Quante strutture per $\{E\}$ con universo $\{0, 1, 2\}$ sono modelli di $\forall x \, \forall y \, (E(x, y) \to E(y, x))$?
:::

::: exercise exr:fol-write-sentences {level=2}
Scrivi un enunciato per ciascuna proprietà.

1. Nel linguaggio vuoto: l'universo ha esattamente tre elementi.
2. Nel linguaggio $\{<\}$: $<$ è un ordine totale stretto con un elemento minimo e nessun elemento massimo.
3. Nel linguaggio $\{0, 1, +, \cdot\}$: ogni elemento ha una radice quadrata; e ogni elemento diverso da $0$ ha esattamente due radici quadrate.
4. Nel linguaggio $\{E\}$: qualche vertice ha esattamente un arco uscente.
5. Nel linguaggio $\{c, f, R\}$: $f$ è una biiezione.

Quali degli enunciati del punto 3 sono veri in $\mathbb{Z}_5$?
:::

::: exercise exr:fol-coincidence-terms {level=2}
1. Siano $s_1$ e $s_2$ concordi su $\operatorname{var}(t)$. Dimostra che $t^{\mathfrak{A}}[s_1] = t^{\mathfrak{A}}[s_2]$, per induzione su $t$.
2. Dai una struttura, una formula $\varphi$ e due assegnazioni concordi su ogni variabile tranne una variabile di $\operatorname{FV}(\varphi)$, tali che un'assegnazione soddisfi $\varphi$ e l'altra no.
3. Spiega dove la definizione di $\mathfrak{A} \models \sigma$ per gli enunciati usa il @thm:fol-coincidence.
:::

::: exercise exr:fol-countermodel {level=2}
Dai un contromodello a ogni formula.

1. $\forall x \, (R(x) \vee S(x)) \to (\forall x \, R(x) \vee \forall x \, S(x))$
2. $(\exists x \, R(x) \wedge \exists x \, S(x)) \to \exists x \, (R(x) \wedge S(x))$
3. $\forall x \, \exists y \, R(x, y) \to \exists x \, R(x, x)$
4. $(\forall x \, \exists y \, R(x, y) \wedge \forall x \, \forall y \, \forall z \, ((R(x, y) \wedge R(y, z)) \to R(x, z))) \to \exists x \, R(x, x)$

Poi dimostra che la formula del punto 4 è vera in ogni struttura finita.
:::

::: exercise exr:fol-z-q-addition {level=2}
1. Dai un enunciato del linguaggio $\{0, +\}$ che sia vero in $(\mathbb{Q}, 0, +)$ e falso in $(\mathbb{Z}, 0, +)$. Concludi che le due strutture non sono isomorfe.
2. Dai un enunciato di $\{0, +\}$ che sia vero in $(\mathbb{Z}_5, 0, +)$ e falso in $(\mathbb{Z}, 0, +)$.
3. Sia $2\mathbb{Z}$ l'insieme dei numeri interi pari. Mostra che $(\mathbb{Z}, 0, +)$ e $(2\mathbb{Z}, 0, +)$ soddisfano gli stessi enunciati.
:::

::: exercise exr:fol-valid-or-not {level=2}
Stabilisci se ogni formula è valida. Dai una dimostrazione o un contromodello.

1. $\exists x \, (R(x) \wedge S(x)) \to (\exists x \, R(x) \wedge \exists x \, S(x))$
2. $\forall x \, (R(x) \to S(x)) \to (\exists x \, R(x) \to \exists x \, S(x))$
3. $(\forall x \, R(x) \to \forall x \, S(x)) \to \forall x \, (R(x) \to S(x))$
4. $\neg \exists y \, \forall x \, (R(x, y) \leftrightarrow \neg R(x, x))$
5. $\forall x \, (x = c) \to \forall x \, \forall y \, (x = y)$
6. $\exists x \, \exists y \, \neg (x = y)$
:::

::: exercise exr:fol-count-models {level=2 compute=true}
Usa la funzione `CountModels` di examples/F2/fol, oppure un programma tuo, per contare i modelli con universo $\{0, 1, \dots, n - 1\}$, per $n = 1, 2, 3, 4$, di:

1. gli assiomi di un ordine parziale nel linguaggio $\{<\}$, con $<$ interpretato come $\leq$: riflessività, antisimmetria e transitività;
2. gli assiomi di una relazione di equivalenza.

Spiega i numeri per le relazioni di equivalenza mediante F1, Capitolo 6. Quanto tempo impiega il tuo programma per $n = 4$, e perché $n = 5$ richiede molto più tempo?
:::

::: exercise exr:fol-simultaneous-substitution {level=3}
La *sostituzione simultanea* $\varphi[t_1/x_1, \dots, t_n/x_n]$, per variabili distinte $x_1, \dots, x_n$, sostituisce ogni occorrenza libera di ogni $x_i$ con $t_i$ in un solo passo.

1. Definiscila per ricorsione sui termini e sulle formule, come nella @def:fol-term-substitution.
2. Mostra che $R(x, y)[y/x, x/y] = R(y, x)$, mentre $(R(x, y)[y/x])[x/y] = R(x, x)$. Quindi la sostituzione simultanea non è la sostituzione fatta una variabile alla volta.
3. Definisci «sostituibile» per la sostituzione simultanea e dimostra: se ogni $t_i$ è sostituibile per $x_i$ in $\varphi$, allora $\mathfrak{A} \models \varphi[t_1/x_1, \dots, t_n/x_n][s]$ se e solo se $\mathfrak{A} \models \varphi[s']$, dove $s'(x_i) = t_i^{\mathfrak{A}}[s]$ per ogni $i$ e $s'(y) = s(y)$ per le altre variabili $y$.
:::

::: exercise exr:fol-homomorphism-positive {level=3}
Sia $h \colon A \to B$ una funzione biiettiva che soddisfa le clausole 1 e 2 della @def:fol-isomorphism, e solo una direzione della clausola 3: se $(a_1, \dots, a_n) \in R^{\mathfrak{A}}$, allora $(h(a_1), \dots, h(a_n)) \in R^{\mathfrak{B}}$.

1. Sia $\varphi$ costruita da formule atomiche diverse da $\bot$ con solo $\wedge$, $\vee$, $\forall$ ed $\exists$. Dimostra che $\mathfrak{A} \models \varphi[s]$ implica $\mathfrak{B} \models \varphi[h \circ s]$.
2. Dai un esempio di una $h$ di questo tipo e di una formula con $\neg$ che sia vera in $\mathfrak{A}$ e falsa in $\mathfrak{B}$.
3. Dove nella dimostrazione del punto 1 si usa che $h$ è suriettiva? Si usa che $h$ è iniettiva?
:::

::: exercise exr:fol-prenex-forms {level=3}
1. Trova una forma prenessa di $(\forall x \, R(x) \wedge \exists x \, S(x)) \to \exists x \, (R(x) \wedge S(x))$.
2. Trova una forma prenessa di $\neg \forall x \, (R(x) \to \exists y \, S(x, y))$.
3. Trova una forma prenessa di $\exists x \, R(x) \leftrightarrow \exists y \, S(y)$ e conta i quantificatori in essa.
4. Mostra con un contromodello che $\forall x \, R(x) \vee \forall x \, S(x)$ non è logicamente equivalente a $\forall x \, (R(x) \vee S(x))$. Quale passo della dimostrazione del @thm:fol-prenex impedisce questo errore?
:::

::: exercise exr:fol-relations-three {level=3}
Una permutazione $\pi$ di $\{0, 1, 2\}$ manda una relazione $E$ su $\{0, 1, 2\}$ in $\pi(E) = \{(\pi(a), \pi(b)) : (a, b) \in E\}$, e due relazioni danno strutture isomorfe per $\{E\}$ quando qualche $\pi$ manda una sull'altra.

1. Mostra che una relazione $E$ con $\pi(E) = E$ è un'unione di orbite di $\pi$ sull'insieme delle coppie, e conta le relazioni con $\pi(E) = E$ per ciascuna delle sei permutazioni.
2. Usa il lemma di conteggio di Burnside, che dice che il numero di classi è la media di questi sei numeri, per mostrare che ci sono $104$ classi di isomorfismo.
3. Fai lo stesso per $\{0, 1\}$ e verifica la risposta $10$ con un elenco delle classi.
:::

::: exercise exr:fol-universal-substructure {level=3}
Un enunciato *universale* è un enunciato $\forall x_1 \cdots \forall x_n \, \theta$ con $\theta$ privo di quantificatori, e un enunciato *esistenziale* è $\exists x_1 \cdots \exists x_n \, \theta$.

1. Dimostra: se $\mathfrak{A} \subseteq \mathfrak{B}$ e un enunciato universale è vero in $\mathfrak{B}$, allora è vero in $\mathfrak{A}$.
2. Dimostra: se $\mathfrak{A} \subseteq \mathfrak{B}$ e un enunciato esistenziale è vero in $\mathfrak{A}$, allora è vero in $\mathfrak{B}$.
3. Concludi che ogni sottoinsieme non vuoto di un ordine totale stretto, con l'ordine ristretto ad esso, è un ordine totale stretto.
4. Mostra che l'enunciato di densità $\delta$ non è logicamente equivalente ad alcun enunciato universale.
:::

::: exercise exr:fol-tarski-sequences {level=4 source=tarski1971}
Questo esercizio scrive la definizione di soddisfazione con successioni al posto delle assegnazioni. Leggi la definizione di soddisfazione nell'articolo della fonte e confrontala con la @def:fol-satisfaction. Sia $\mathfrak{A}$ una struttura e sia una *successione* una funzione $\mathbb{N} \to A$, in modo che la successione $(a_0, a_1, a_2, \dots)$ assegni $a_i$ alla variabile $v_i$.

1. Mostra che $s \mapsto (s(v_0), s(v_1), \dots)$ è una biiezione dalle assegnazioni alle successioni.
2. Scrivi le clausole 6 e 7 della @def:fol-satisfaction per le successioni: una successione soddisfa $\forall v_i \, \varphi$ quando ogni successione che da essa differisce al massimo in posizione $i$ soddisfa $\varphi$.
3. Mostra che un enunciato è soddisfatto da tutte le successioni o da nessuna.
4. Spiega perché la verità non può essere definita per una ricorsione solo sugli enunciati: quale clausola avrebbe bisogno della verità di una formula che non è un enunciato?
:::

::: exercise exr:fol-many-sorted {level=4 source=enderton2001}
Un linguaggio *a più tipi* ha un insieme di tipi, variabili di ogni tipo, e simboli i cui argomenti e valori hanno tipi assegnati. Una struttura ha un universo non vuoto $A_i$ per ogni tipo $i$, e un quantificatore su una variabile di tipo $i$ varia su $A_i$. Per esempio, uno spazio vettoriale su un campo è una struttura con due tipi, scalari e vettori.

1. Trasforma un linguaggio a più tipi $\mathcal{L}$ in un linguaggio $\mathcal{L}^*$ con un solo tipo, mediante un nuovo simbolo di relazione unario $S_i$ per ogni tipo $i$. Traduci ogni formula $\varphi$ di $\mathcal{L}$ in una formula $\varphi^*$ di $\mathcal{L}^*$, sostituendo $\forall x \, \psi$, con $x$ di tipo $i$, con $\forall x \, (S_i(x) \to \psi^*)$, e $\exists x \, \psi$ con $\exists x \, (S_i(x) \wedge \psi^*)$.
2. Trasforma una struttura a più tipi $\mathfrak{A}$ in una $\mathcal{L}^*$-struttura $\mathfrak{A}^*$ con l'unione degli $A_i$ come universo, supponendo che gli $A_i$ siano disgiunti. Spiega come interpretare un simbolo di funzione al di fuori dei suoi tipi.
3. Dimostra che $\mathfrak{A} \models \sigma$ se e solo se $\mathfrak{A}^* \models \sigma^*$, per ogni enunciato $\sigma$ di $\mathcal{L}$.
4. Scrivi un insieme di enunciati di $\mathcal{L}^*$ i cui modelli siano, a meno della scelta nel punto 2, esattamente le strutture $\mathfrak{A}^*$.
:::
