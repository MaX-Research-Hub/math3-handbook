---
title: Sottostrutture, isomorfismi e forma prenessa
source: content/F2-logic/05-first-order-languages/08-fol-isomorphism.md
source_hash: "5b5a14e4"
translator: agent
reviewed_by: ""
---

Questa sezione confronta strutture. Una sottostruttura è una parte di una struttura che è chiusa rispetto alle sue funzioni, e conserva le formule senza quantificatori. Un isomorfismo è un cambio dei nomi degli elementi, e conserva tutte le formule. L'ultima parte della sezione porta ogni formula in una forma con tutti i quantificatori in testa, che i capitoli successivi usano per misurare la complessità di una formula.

## Sottostrutture

::: definition def:fol-substructure (Sottostruttura)
Siano $\mathfrak{A}$ e $\mathfrak{B}$ $\mathcal{L}$-strutture. Allora $\mathfrak{A}$ è una **sottostruttura** di $\mathfrak{B}$, si scrive $\mathfrak{A} \subseteq \mathfrak{B}$, quando $A \subseteq B$ e:

1. $c^{\mathfrak{A}} = c^{\mathfrak{B}}$ per ogni simbolo di costante $c$;
2. $f^{\mathfrak{A}}(a_1, \dots, a_n) = f^{\mathfrak{B}}(a_1, \dots, a_n)$ per ogni simbolo di funzione $n$-ario $f$ e per tutti gli $a_1, \dots, a_n \in A$;
3. $R^{\mathfrak{A}} = R^{\mathfrak{B}} \cap A^n$ per ogni simbolo di relazione $n$-ario $R$.
:::

::: lean def:fol-substructure
:::

Quindi una sottostruttura è determinata dal suo universo: un [[subset|sottoinsieme]] non vuoto $A \subseteq B$ che contiene ogni $c^{\mathfrak{B}}$ ed è chiuso rispetto a ogni $f^{\mathfrak{B}}$. Le relazioni sono ristrette ad $A$. Per un linguaggio con soli simboli di relazione, ogni sottoinsieme non vuoto è l'universo di una sottostruttura.

::: example ex:fol-substructures (Sottostrutture)
1. $(\mathbb{Z}, <) \subseteq (\mathbb{Q}, <) \subseteq (\mathbb{R}, <)$, e ogni insieme non vuoto di numeri razionali, con l'ordine, è una sottostruttura di $(\mathbb{Q}, <)$.
2. Nel linguaggio $\{0, +\}$ gli interi pari formano una sottostruttura di $(\mathbb{Z}, 0, +)$. Nel linguaggio $\{0, 1, +, \cdot\}$ non lo formano, poiché $1$ non è pari.
3. Nella struttura $\mathfrak{A}$ della @fig:fol-structure-tables, una sottostruttura contiene $c^{\mathfrak{A}} = 0$ ed è chiusa rispetto a $f^{\mathfrak{A}}$, quindi contiene $0$, $1$, $2$ e $3$. L'unica sottostruttura di $\mathfrak{A}$ è $\mathfrak{A}$ stessa.
:::

::: proposition prop:fol-substructure-qf (Le sottostrutture conservano le formule senza quantificatori)
Sia $\mathfrak{A} \subseteq \mathfrak{B}$, sia $\varphi$ una formula senza quantificatori e sia $s$ un'assegnazione per $\mathfrak{A}$. Allora $\mathfrak{A} \models \varphi[s]$ se e solo se $\mathfrak{B} \models \varphi[s]$.
:::

::: proof
Un'assegnazione per $\mathfrak{A}$ è anche un'assegnazione per $\mathfrak{B}$, poiché $A \subseteq B$. Per induzione sui termini, $t^{\mathfrak{A}}[s] = t^{\mathfrak{B}}[s]$ per ogni termine $t$: ciò vale per le variabili e i simboli di costante per la clausola 1, e si estende ai simboli di funzione per la clausola 2. Per una formula atomica $R(t_1, \dots, t_n)$ l'ennupla dei valori appartiene ad $A^n$, e per la clausola 3 essa sta in $R^{\mathfrak{A}}$ esattamente quando sta in $R^{\mathfrak{B}}$. Le uguaglianze e $\bot$ sono le stesse in entrambe. I connettivi seguono per induzione.
:::

::: lean prop:fol-substructure-qf
:::

I quantificatori non sono conservati. L'ordine $(\mathbb{Q}, <)$ soddisfa l'enunciato di densità
$$
\delta = \forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y)) ,
$$
e la sua sottostruttura $(\mathbb{Z}, <)$ no: non esiste un intero fra $0$ e $1$. Il testimone $z = 1/2$ in $\mathbb{Q}$ non appartiene alla sottostruttura. Ma un enunciato della forma $\forall x_1 \cdots \forall x_n \, \theta$, con $\theta$ privo di quantificatori, passa da $\mathfrak{B}$ a ogni sua sottostruttura (@exr:fol-universal-substructure).

## Isomorfismi

::: definition def:fol-isomorphism (Isomorfismo di strutture)
Siano $\mathfrak{A}$ e $\mathfrak{B}$ $\mathcal{L}$-strutture. Un **isomorfismo** da $\mathfrak{A}$ a $\mathfrak{B}$ è una funzione biiettiva $h \colon A \to B$ tale che:

1. $h(c^{\mathfrak{A}}) = c^{\mathfrak{B}}$ per ogni simbolo di costante $c$;
2. $h(f^{\mathfrak{A}}(a_1, \dots, a_n)) = f^{\mathfrak{B}}(h(a_1), \dots, h(a_n))$ per ogni simbolo di funzione $n$-ario $f$ e per tutti gli $a_1, \dots, a_n \in A$;
3. $(a_1, \dots, a_n) \in R^{\mathfrak{A}}$ se e solo se $(h(a_1), \dots, h(a_n)) \in R^{\mathfrak{B}}$, per ogni simbolo di relazione $n$-ario $R$ e per tutti gli $a_1, \dots, a_n \in A$.

Le strutture sono *isomorfe*, si scrive $\mathfrak{A} \cong \mathfrak{B}$, quando esiste un isomorfismo da $\mathfrak{A}$ a $\mathfrak{B}$.
:::

::: lean def:fol-isomorphism
:::

Un isomorfismo cambia i nomi degli elementi e conserva tutto ciò che il linguaggio può vedere. Qui biiezione è intesa nel senso della @def:bijective. L'inversa di un isomorfismo è un isomorfismo, e la composizione di due isomorfismi è un isomorfismo, quindi $\cong$ è una relazione di equivalenza sulle strutture di un linguaggio. L'applicazione $n \mapsto 2n$ è un isomorfismo da $(\mathbb{Z}, 0, +)$ alla sottostruttura degli interi pari, quindi una struttura può essere isomorfa a una sottostruttura propria di sé stessa. La @fig:fol-isomorphism mostra un isomorfismo fra due grafi.

::: figure fig:fol-isomorphism {fig=f2-fol-isomorphism width=0.95}
Due strutture per il linguaggio $\{E\}$ e un isomorfismo $h$ fra esse. Quella di sinistra è il grafo $\mathfrak{G}$ con universo $\{a, b, c, d\}$; quella di destra ha universo $\{1, 2, 3, 4\}$. L'applicazione $h$ manda $a \mapsto 2$, $b \mapsto 3$, $c \mapsto 1$ e $d \mapsto 4$, e ogni arco di $\mathfrak{G}$ va in un arco a destra, e ogni arco a destra proviene da un arco di $\mathfrak{G}$.
:::

::: theorem thm:fol-isomorphism-invariance (Gli isomorfismi preservano la soddisfazione)
Sia $h$ un isomorfismo da $\mathfrak{A}$ a $\mathfrak{B}$. Per ogni formula $\varphi$ e ogni assegnazione $s$ per $\mathfrak{A}$,
$$
\mathfrak{A} \models \varphi[s] \quad \text{se e solo se} \quad \mathfrak{B} \models \varphi[h \circ s] .
$$
In particolare, strutture isomorfe soddisfano gli stessi enunciati.
:::

::: proof
Per prima cosa, $h(t^{\mathfrak{A}}[s]) = t^{\mathfrak{B}}[h \circ s]$ per ogni termine $t$, per induzione su $t$: per una variabile entrambi i membri sono $h(s(x))$, per un simbolo di costante si usa la clausola 1, e per $f(t_1, \dots, t_n)$ si usa la clausola 2 e l'ipotesi induttiva. Ora si usa l'induzione su $\varphi$, per tutte le $s$ insieme.

Per $R(t_1, \dots, t_n)$, la clausola 3 e il fatto sui termini danno la tesi. Per $t_1 = t_2$: $t_1^{\mathfrak{A}}[s] = t_2^{\mathfrak{A}}[s]$ vale se e solo se $h(t_1^{\mathfrak{A}}[s]) = h(t_2^{\mathfrak{A}}[s])$, poiché $h$ è iniettiva, e questo è $t_1^{\mathfrak{B}}[h \circ s] = t_2^{\mathfrak{B}}[h \circ s]$. I connettivi seguono dall'ipotesi induttiva.

Per $\forall x \, \psi$: osserva che $h \circ (s(x \mid a)) = (h \circ s)(x \mid h(a))$. Quindi $\mathfrak{A} \models \forall x \, \psi[s]$ significa che $\mathfrak{A} \models \psi[s(x \mid a)]$ per ogni $a \in A$, il che per ipotesi induttiva significa che $\mathfrak{B} \models \psi[(h \circ s)(x \mid h(a))]$ per ogni $a \in A$. Poiché $h$ è suriettiva, $h(a)$ percorre tutto $B$ quando $a$ percorre $A$, quindi ciò significa che $\mathfrak{B} \models \psi[(h \circ s)(x \mid b)]$ per ogni $b \in B$, cioè $\mathfrak{B} \models \forall x \, \psi[h \circ s]$. Il caso $\exists x \, \psi$ è analogo.
:::

::: lean thm:fol-isomorphism-invariance
:::

La dimostrazione usa ogni proprietà di $h$ in un punto preciso. La clausola sulle relazioni gestisce i simboli di relazione, l'iniettività gestisce $=$, e la suriettività gestisce i quantificatori. I test di examples/F2/fol verificano il teorema sulla struttura $\mathfrak{A}$, trasportata tramite una biiezione di $\{0, 1, 2, 3\}$, per una lista di formule e tutte le assegnazioni.

Il teorema è il principale strumento per dimostrare che due strutture non sono isomorfe: trova un enunciato vero in una e falso nell'altra. La @fig:fol-zq-orders mostra due esempi con ordini.

::: figure fig:fol-zq-orders {fig=f2-fol-zq-orders width=0.95}
Tre ordini che gli enunciati distinguono. $(\mathbb{N}, <)$ ha un elemento minimo, e $(\mathbb{Z}, <)$ non ne ha nessuno, quindi l'enunciato $\exists x \, \forall y \, \neg (y < x)$ li distingue. $(\mathbb{Z}, <)$ ha un buco fra $0$ e $1$, e $(\mathbb{Q}, <)$ ha un punto in ogni intervallo, quindi l'enunciato di densità $\delta$ li distingue.
:::

Quindi $(\mathbb{N}, <)$, $(\mathbb{Z}, <)$ e $(\mathbb{Q}, <)$ non sono isomorfe, benché i tre insiemi abbiano la stessa cardinalità, come mostra F1, Capitolo 10. Il viceversa del teorema non vale. Gli ordini $(\mathbb{Q}, <)$ e $(\mathbb{R}, <)$ non sono isomorfi, poiché $\mathbb{Q}$ è numerabile e $\mathbb{R}$ no, e quindi non esiste alcuna biiezione fra essi. Eppure soddisfano gli stessi enunciati, come dimostra il Capitolo 9. Gli enunciati del primo ordine possono distinguere alcune strutture non isomorfe, ma non tutte.

Su $n$ elementi, una struttura per $\{E\}$ è una delle $2^{n^2}$ relazioni, e due relazioni danno strutture isomorfe quando una permutazione degli elementi manda una sull'altra. Un programma che prova ogni permutazione trova $2$, $10$ e $104$ classi per $n = 1, 2, 3$, e l'@exr:fol-relations-three trova $104$ a mano.

## Forma prenessa

I quantificatori di una formula possono sempre essere spostati in testa.

::: definition def:fol-prenex (Forma prenessa)
Una formula è in **forma prenessa** quando è della forma $Q_1 x_1 \, Q_2 x_2 \cdots Q_n x_n \, \theta$, dove ogni $Q_i$ è $\forall$ oppure $\exists$, le variabili $x_1, \dots, x_n$ sono distinte e $\theta$ non ha quantificatori. La stringa $Q_1 x_1 \cdots Q_n x_n$ è il *prefisso*, e $\theta$ è la *matrice*.
:::

::: lean def:fol-prenex
:::

Per esempio, l'enunciato di densità $\delta$ non è in forma prenessa, e $\forall x \, \forall y \, \exists z \, (x < y \to (x < z \wedge z < y))$ è una formula prenessa logicamente equivalente ad essa. Le mosse che portano una formula in forma prenessa sono le seguenti.

::: lemma lem:fol-prenex-rules (Spostamento dei quantificatori)
Sia $x$ una variabile con $x \notin \operatorname{FV}(\psi)$. Allora ogni formula a sinistra è logicamente equivalente alla formula a destra:

1. $\neg \forall x \, \varphi$ e $\exists x \, \neg \varphi$; $\neg \exists x \, \varphi$ e $\forall x \, \neg \varphi$;
2. $\forall x \, \varphi \wedge \psi$ e $\forall x \, (\varphi \wedge \psi)$; $\exists x \, \varphi \wedge \psi$ e $\exists x \, (\varphi \wedge \psi)$; lo stesso con $\vee$ al posto di $\wedge$, e con $\psi$ a sinistra di $\wedge$ o $\vee$;
3. $\forall x \, \varphi \to \psi$ e $\exists x \, (\varphi \to \psi)$; $\exists x \, \varphi \to \psi$ e $\forall x \, (\varphi \to \psi)$;
4. $\psi \to \forall x \, \varphi$ e $\forall x \, (\psi \to \varphi)$; $\psi \to \exists x \, \varphi$ e $\exists x \, (\psi \to \varphi)$.
:::

::: proof
Il punto 1 è il punto 3 della @prop:fol-valid-examples. Per gli altri punti, fissa $\mathfrak{A}$ e $s$, e osserva che $\psi$ vale rispetto a $s(x \mid a)$ esattamente quando vale rispetto a $s$, per il @thm:fol-coincidence, poiché $x \notin \operatorname{FV}(\psi)$. Dimostriamo la prima equivalenza del punto 3; le altre sono analoghe.

Supponiamo $\mathfrak{A} \models (\forall x \, \varphi \to \psi)[s]$. Se $\varphi$ non vale rispetto a $s(x \mid a)$ per un certo $a$, allora $\varphi \to \psi$ vale rispetto a $s(x \mid a)$, e $\exists x \, (\varphi \to \psi)$ vale. Altrimenti $\forall x \, \varphi$ vale, quindi $\psi$ vale rispetto a $s$, e quindi rispetto a $s(x \mid a)$ per ogni $a$; scegliamo un qualsiasi $a \in A$, che esiste poiché $A$ non è vuoto. Viceversa, supponiamo che $\varphi \to \psi$ valga rispetto a $s(x \mid a)$ per un certo $a$. Se $\forall x \, \varphi$ vale rispetto a $s$, allora $\varphi$ vale rispetto a $s(x \mid a)$, quindi $\psi$ vale rispetto a $s(x \mid a)$, e quindi rispetto a $s$.
:::

La regola per $\forall x \, \varphi \to \psi$ trasforma $\forall$ in $\exists$, perché il quantificatore sta nell'ipotesi dell'implicazione, come in $\neg \forall x \, \varphi \vee \psi$. Alcune regole usano il fatto che l'universo non è vuoto. Su un universo vuoto, $\forall x \, (\varphi \wedge \psi)$ sarebbe vera e $\forall x \, \varphi \wedge \psi$ falsa quando $\psi$ è falsa. Questo è un motivo per cui la @def:fol-structure richiede un universo non vuoto.

::: theorem thm:fol-prenex (Forma prenessa)
Ogni formula $\varphi$ è logicamente equivalente a una formula in forma prenessa con le stesse variabili libere.
:::

::: proof
Prima di tutto sostituisci ogni parte $\psi \leftrightarrow \chi$ con $(\psi \to \chi) \wedge (\chi \to \psi)$, che le è logicamente equivalente per il punto 1 della @prop:fol-valid-examples, e usa il @lem:fol-replacement. Ora usa l'induzione sulle formule senza $\leftrightarrow$. In ogni passo, la nuova formula ha le stesse variabili libere di quella vecchia.

Una formula atomica è in forma prenessa, con un prefisso vuoto. Se $\varphi = Q x \, \psi$, e $\psi$ è equivalente alla formula prenessa $\psi^*$, allora $\varphi$ è equivalente a $Q x \, \psi^*$ per il @lem:fol-replacement. Se la variabile $x$ compare nel prefisso di $\psi^*$, rinomina prima quella variabile legata interna tramite la @prop:fol-renaming; allora $Q x \, \psi^*$ è in forma prenessa. Se $\varphi = \neg \psi$ e $\psi$ è equivalente a $Q_1 x_1 \cdots Q_n x_n \, \theta$, allora il punto 1 del @lem:fol-prenex-rules, applicato $n$ volte, porta il $\neg$ all'interno, oltre ogni quantificatore, e scambia $\forall$ ed $\exists$ in ogni $Q_i$.

Sia $\varphi = \psi \circ \chi$ con $\circ$ uno fra $\wedge$, $\vee$ e $\to$, e siano $\psi^*$ e $\chi^*$ forme prenesse di $\psi$ e $\chi$. Per la @prop:fol-renaming, rinomina le variabili legate di $\psi^*$ e $\chi^*$ con nuove variabili, in modo che nessuna variabile legata di una formula compaia nell'altra, e tutte le variabili legate siano distinte. Ora sia $\psi^* = Q x \, \psi'$. Allora $x \notin \operatorname{FV}(\chi^*)$, quindi i punti 2 e 3 del @lem:fol-prenex-rules spostano $Q x$ in testa a $\psi^* \circ \chi^*$, scambiando $\forall$ ed $\exists$ quando $\circ$ è $\to$. Ripeti per ogni quantificatore di $\psi^*$, e poi, con il punto 2 e il punto 4, per ogni quantificatore di $\chi^*$. Il risultato è in forma prenessa.
:::

::: lean thm:fol-prenex
:::

La dimostrazione è un algoritmo. La @fig:fol-prenex-steps lo esegue su una formula.

::: figure fig:fol-prenex-steps {fig=f2-fol-prenex-steps width=0.95}
La forma prenessa di $\forall x \, R(x, y) \to \neg \exists x \, R(y, x)$, passo per passo. Ogni riga è logicamente equivalente alla riga precedente. Le regole, indicate a destra, portano il $\neg$ all'interno (punto 1) ed estraggono $\forall x$ dall'ipotesi come $\exists x$ (punto 3). Poi rinominano in $z$ la seconda $x$ legata ed estraggono $\forall z$ dalla conclusione (punto 4).
:::

Una formula ha molte forme prenesse. Nella @fig:fol-prenex-steps avremmo potuto estrarre prima $\forall z$ e ottenere $\forall z \, \exists x \, (R(x, y) \to \neg R(y, z))$. Il prefisso dà una prima misura della complessità di una formula. Una formula prenessa con solo $\forall$ nel prefisso è *universale*, e una con solo $\exists$ è *esistenziale*. Per l'@exr:fol-universal-substructure, un enunciato universale vero in una struttura è vero in ogni sua sottostruttura.

::: check chk:fol-isomorphism
1. Trova tutti gli isomorfismi da $(\{0, 1, 2\}, <)$ a sé stessa.
2. Dai un enunciato vero in $(\mathbb{N}, <)$ e falso in $(\{0, 1, 2, 3\}, <)$, e un enunciato vero in $(\{0, 1, 2, 3\}, <)$ e falso in $(\mathbb{N}, <)$.
3. Porta $\exists x \, R(x) \to \exists x \, S(x)$ in forma prenessa in due modi diversi.
:::
