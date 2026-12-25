---
title: Modelli, validità e conseguenza
source: content/F2-logic/05-first-order-languages/06-fol-models.md
source_hash: "f2425fa7"
translator: agent
reviewed_by: ""
---

La soddisfazione dice quando una struttura rende vera una formula. Questa sezione la trasforma nelle nozioni che il Capitolo 1 aveva per la logica proposizionale: modelli al posto delle assegnazioni che soddisfano, formule valide al posto delle tautologie, e conseguenza. Mostra anche come gli insiemi di enunciati descrivono classi di strutture, come gli ordini o le relazioni di equivalenza.

## Modelli e conseguenza

::: definition def:fol-model (Modello)
Sia $\Gamma$ un insieme di enunciati di un linguaggio $\mathcal{L}$. Una $\mathcal{L}$-struttura $\mathfrak{A}$ è un **modello** di $\Gamma$, si scrive $\mathfrak{A} \models \Gamma$, quando $\mathfrak{A} \models \sigma$ per ogni $\sigma \in \Gamma$. L'insieme $\Gamma$ è *soddisfacibile* quando ammette un modello.
:::

::: lean def:fol-model
:::

Gli assiomi si scrivono come enunciati e i loro modelli sono le strutture che li rispettano. Per una formula $\varphi$ con variabili libere, scriviamo anche $\mathfrak{A} \models \varphi$ quando ogni assegnazione soddisfa $\varphi$. Se $\operatorname{FV}(\varphi) = \{x_1, \dots, x_n\}$, ciò vale esattamente quando $\mathfrak{A} \models \forall x_1 \cdots \forall x_n \, \varphi$, quindi le variabili libere di un assioma si leggono come universalmente quantificate, come quando si scrive la legge algebrica $x + y = y + x$.

::: definition def:fol-consequence (Conseguenza e validità)
Sia $\Gamma$ un insieme di formule e $\varphi$ una formula di $\mathcal{L}$. Allora $\varphi$ è una *conseguenza* di $\Gamma$, si scrive $\Gamma \models \varphi$, quando per ogni $\mathcal{L}$-struttura $\mathfrak{A}$ e ogni assegnazione $s$ per $\mathfrak{A}$: se $\mathfrak{A} \models \gamma[s]$ per ogni $\gamma \in \Gamma$, allora $\mathfrak{A} \models \varphi[s]$. Una formula $\varphi$ è **valida**, si scrive $\models \varphi$, quando $\varnothing \models \varphi$, cioè quando ogni struttura soddisfa $\varphi$ rispetto a ogni assegnazione. Due formule $\varphi$ e $\psi$ sono *logicamente equivalenti* quando $\varphi \models \psi$ e $\psi \models \varphi$.
:::

::: lean def:fol-consequence
:::

Per gli enunciati, $\Gamma \models \sigma$ dice: ogni modello di $\Gamma$ è un modello di $\sigma$. La notazione $\models$ ha ora tre usi: $\mathfrak{A} \models \varphi[s]$ con una struttura a sinistra, $\Gamma \models \varphi$ con un insieme di formule a sinistra e $\models \varphi$ senza nulla a sinistra. Ciò che sta a sinistra le distingue. Le formule valide svolgono il ruolo delle tautologie, e l'equivalenza logica estende l'[[logical-equivalence|equivalenza logica]] di F1 alle formule con quantificatori.

Le dimostrazioni della @prop:plf-consequence-unsat e della @prop:plf-semantic-deduction funzionano parola per parola, con strutture e assegnazioni al posto delle assegnazioni di verità. Quindi $\Gamma \models \varphi$ vale esattamente quando nessuna struttura e nessuna assegnazione soddisfano $\Gamma \cup \{\neg \varphi\}$, e $\Gamma \cup \{\varphi\} \models \psi$ vale esattamente quando $\Gamma \models \varphi \to \psi$. Per mostrare $\Gamma \not\models \varphi$, diamo un *contromodello*: una struttura e un'assegnazione che soddisfano $\Gamma$ ma non $\varphi$.

## Assiomi e loro modelli

Ecco alcuni insiemi di assiomi. Li scriviamo con variabili libere, lette come universalmente quantificate.

1. Gli assiomi di un ordine stretto, nel linguaggio $\{<\}$: irreflessività $\neg (x < x)$ e transitività $(x < y \wedge y < z) \to x < z$. Un *ordine totale stretto* ha anche la tricotomia, $(x < y \vee x = y) \vee y < x$, e un *ordine denso* ha anche $x < y \to \exists z \, (x < z \wedge z < y)$.
2. Gli assiomi di una relazione di equivalenza, nel linguaggio $\{E\}$: $E(x, x)$, $E(x, y) \to E(y, x)$ e $(E(x, y) \wedge E(y, z)) \to E(x, z)$.
3. Gli assiomi di un gruppo, nel linguaggio $\{e, \cdot\}$: $(x \cdot y) \cdot z = x \cdot (y \cdot z)$, $x \cdot e = x \wedge e \cdot x = x$ ed $\exists y \, (x \cdot y = e \wedge y \cdot x = e)$.

I modelli del primo insieme sono esattamente gli ordini stretti. I modelli del secondo sono esattamente gli insiemi con una relazione di equivalenza, nel senso della @def:equivalence-relation. I modelli del terzo sono esattamente i gruppi. Un teorema sugli ordini stretti che usa solo gli assiomi è una conseguenza degli assiomi. Per esempio, gli assiomi di un ordine stretto hanno come conseguenza $x < y \to \neg (y < x)$: se $a < b$ e $b < a$ in un modello, allora $a < a$ per transitività, e l'irreflessività lo vieta.

Gli assiomi di un ordine stretto non hanno la tricotomia come conseguenza. Un contromodello è l'universo $\{0, 1\}$ con la relazione vuota: è irreflessiva e transitiva, e $0$ e $1$ non sono confrontabili. Questo è il modo generale di mostrare che un assioma non segue dagli altri: dare un modello degli altri in cui quell'assioma non vale.

## Formule valide

::: proposition prop:fol-valid-examples (Alcune formule valide)
Per tutte le formule $\varphi$ e $\psi$, tutte le variabili $x$ e $y$ e ogni termine $t$, queste formule sono valide:

1. ogni formula ottenuta da una tautologia $\theta(p_1, \dots, p_n)$ sostituendo ogni $p_i$ con una formula $\varphi_i$;
2. $\forall x \, \varphi \to \exists x \, \varphi$;
3. $\neg \forall x \, \varphi \leftrightarrow \exists x \, \neg \varphi$ e $\neg \exists x \, \varphi \leftrightarrow \forall x \, \neg \varphi$;
4. $\exists x \, \forall y \, \varphi \to \forall y \, \exists x \, \varphi$;
5. $\forall x \, (\varphi \to \psi) \to (\forall x \, \varphi \to \forall x \, \psi)$;
6. $\varphi \to \forall x \, \varphi$, quando $x \notin \operatorname{FV}(\varphi)$;
7. $t = t$.
:::

::: proof
Fissiamo una struttura $\mathfrak{A}$ e un'assegnazione $s$.

1. Definiamo un'assegnazione di verità $v$ ponendo $v(p_i) = 1$ quando $\mathfrak{A} \models \varphi_i[s]$, e $v(p_i) = 0$ altrimenti. L'induzione su $\theta$, come nel @lem:plf-substitution-values, mostra che $\mathfrak{A}$ soddisfa la formula sostituita rispetto a $s$ esattamente quando $\overline{v}(\theta) = 1$. Poiché $\theta$ è una tautologia, $\overline{v}(\theta) = 1$.
2. Se $\mathfrak{A} \models \varphi[s(x \mid a)]$ per ogni $a \in A$, allora per un certo $a$, poiché $A$ non è vuoto.
3. Le clausole 4, 6 e 7 della @def:fol-satisfaction trasformano la prima formula in «non è il caso che per ogni $a$, $\varphi$ valga rispetto a $s(x \mid a)$» e la seconda in «esiste un $a$ per cui $\varphi$ non vale rispetto a $s(x \mid a)$». Queste sono la stessa cosa per la legge di negazione di F1 (@prop:negate-forall). La seconda formula è la stessa con la @prop:negate-exists.
4. Questa è la @prop:exists-forall-implies-forall-exists di F1, applicata al predicato «$\mathfrak{A} \models \varphi[s(x \mid a)(y \mid b)]$» di $a$ e $b$.
5. Supponiamo che $\mathfrak{A}$ soddisfi $\forall x \, (\varphi \to \psi)$ e $\forall x \, \varphi$ rispetto a $s$. Per ogni $a$, sia $\varphi \to \psi$ sia $\varphi$ valgono rispetto a $s(x \mid a)$, quindi $\psi$ vale rispetto a $s(x \mid a)$.
6. Se $\mathfrak{A} \models \varphi[s]$, allora $\mathfrak{A} \models \varphi[s(x \mid a)]$ per ogni $a$ per il @thm:fol-coincidence, perché $s$ e $s(x \mid a)$ concordano su $\operatorname{FV}(\varphi)$.
7. $t^{\mathfrak{A}}[s] = t^{\mathfrak{A}}[s]$.
:::

Le formule del punto 1 sono *tautologiche*: la loro validità deriva dalla logica proposizionale e non richiede alcun fatto sui quantificatori. Per esempio, $\forall x \, R(x) \vee \neg \forall x \, R(x)$ è tautologica: è l'istanza di $p \vee \neg p$ con $\forall x \, R(x)$ al posto di $p$. La formula $\forall x \, R(x) \to R(c)$ è valida, per il @cor:fol-instance, ma non tautologica: l'istanza $p \to q$ della sua forma proposizionale non è una tautologia.

Il viceversa del punto 4 non è valido. Nel linguaggio vuoto, $\forall y \, \exists x \, (x = y)$ è vera in ogni struttura, con il testimone $x = y$, mentre $\exists x \, \forall y \, (x = y)$ è vera solo nelle strutture con un solo elemento. Quindi una struttura con due elementi è un contromodello di $\forall y \, \exists x \, (x = y) \to \exists x \, \forall y \, (x = y)$. Il punto 6 ha bisogno della sua condizione: $x = c \to \forall x \, (x = c)$ non vale in una struttura con due elementi, rispetto a un'assegnazione con $s(x) = c^{\mathfrak{A}}$.

## Contare gli elementi

Anche il linguaggio vuoto può parlare del numero degli elementi. Per $n \geq 1$ sia
$$
\lambda_n = \exists x_1 \, \exists x_2 \cdots \exists x_n \bigwedge_{1 \leq i < j \leq n} \neg (x_i = x_j) ,
$$
dove la grande congiunzione è la congiunzione delle $\binom{n}{2}$ formule $\neg (x_i = x_j)$, raggruppate a sinistra, e $\lambda_1 = \exists x_1 \, \neg \bot$.

::: proposition prop:fol-at-least-n (Contare con gli enunciati)
Per ogni struttura $\mathfrak{A}$ e ogni $n \geq 1$:

1. $\mathfrak{A} \models \lambda_n$ se e solo se $A$ ha almeno $n$ elementi;
2. $\mathfrak{A} \models \lambda_n \wedge \neg \lambda_{n + 1}$ se e solo se $A$ ha esattamente $n$ elementi;
3. $\mathfrak{A}$ è un modello di $\{\lambda_n : n \geq 1\}$ se e solo se $A$ è infinito.
:::

::: proof
Per la clausola 7 della @def:fol-satisfaction, applicata $n$ volte, $\mathfrak{A} \models \lambda_n$ quando esistono $a_1, \dots, a_n \in A$ che soddisfano ogni $\neg (x_i = x_j)$, cioè $a_i \neq a_j$ per $i < j$. Elementi così esistono esattamente quando $A$ ha almeno $n$ elementi. I punti 2 e 3 seguono dal punto 1.
:::

::: lean prop:fol-at-least-n
:::

Quindi «l'universo ha esattamente $n$ elementi» e «l'universo è infinito» si possono dire in logica del primo ordine, il primo con un enunciato e il secondo con un insieme infinito di enunciati. Il Capitolo 8 mostra che «l'universo è finito» non si può dire con alcun insieme di enunciati.

Gli enunciati con un simbolo di relazione individuano classi più ristrette. Sull'universo $\{0, 1, \dots, n - 1\}$, i modelli degli assiomi di un ordine totale stretto sono gli $n!$ ordini totali stretti, uno per ogni elenco degli elementi dal minore al maggiore. La funzione `CountModels` di examples/F2/fol esegue l'@alg:fol-eval su ogni relazione su $n$ elementi e conta $1$, $2$, $6$, $24$ e $120$ modelli per $n = 1, \dots, 5$. Per $n = 5$ scarta le relazioni con una coppia $(a, a)$, che violano l'irreflessività. L'@exr:fol-count-models conta i modelli di altri assiomi nello stesso modo.

::: check chk:fol-models
1. Dai un contromodello a $\forall x \, \exists y \, R(x, y) \to \exists y \, \forall x \, R(x, y)$.
2. $\exists x \, (R(x) \to \forall y \, R(y))$ è valida? (Prova i casi: qualche elemento non soddisfa $R$, oppure nessuno lo soddisfa.)
3. Scrivi un enunciato del linguaggio vuoto che sia vero esattamente nelle strutture con al più due elementi.
:::
