---
title: Le funzioni come insiemi
source: content/F3-set-theory/02-relations-naturals/03-zrel-functions.md
source_hash: "a31b2637"
translator: agent
reviewed_by: ""
---

F1 ha descritto una funzione $f \colon A \to B$ come una regola che assegna a ogni elemento di $A$ esattamente un elemento di $B$ (@def:function), e ha descritto il grafo della regola come un insieme di coppie. In ZFC non esistono regole al di fuori degli insiemi, quindi la funzione è il suo grafo. Non si perde nulla: due funzioni con lo stesso grafo danno lo stesso valore in ogni punto, e quindi erano la stessa funzione anche in F1.

::: definition def:zrel-function (Funzione)
Una *funzione* è una relazione $f$ tale che per ogni $x \in \operatorname{dom} f$ esiste esattamente un $y$ con $(x, y) \in f$. Scriviamo $f(x)$ per questo $y$. Una funzione da $A$ a $B$, scritta $f \colon A \to B$, è una funzione $f$ con $\operatorname{dom} f = A$ e $\operatorname{ran} f \subseteq B$.
:::

::: lean def:zrel-function
:::

La condizione dice che due coppie di $f$ non hanno mai la stessa prima coordinata e seconde coordinate diverse. La @fig:zrel-function-graph lo mostra per una funzione piccola: nella griglia di $A \times B$, ogni colonna ha esattamente un punto di $f$.

::: figure fig:zrel-function-graph {fig=f3-zrel-function-graph width=0.9}
Una funzione come insieme di coppie. A sinistra: la funzione $f \colon \{1, 2, 3\} \to \{x, y\}$ con $f(1) = x$, $f(2) = y$ e $f(3) = x$, come frecce. A destra: la stessa funzione come insieme $f = \{(1, x), (2, y), (3, x)\}$, tre dei sei punti di $A \times B$. Ogni colonna contiene esattamente un punto pieno, che è la condizione della @def:zrel-function.
:::

L'insieme $f$ determina il dominio $A$ ma non il codominio $B$: la funzione qui sopra è anche una funzione da $\{1, 2, 3\}$ a $\{x, y, z\}$. Quando il codominio conta, per esempio per dire che $f$ è suriettiva, lo indichiamo insieme alla funzione, come in «$f \colon A \to B$ è suriettiva».

Due funzioni $f$ e $g$ sono uguali quando lo sono come insiemi. Per estensionalità ciò vale quando hanno lo stesso dominio e $f(x) = g(x)$ per ogni $x$ in esso. La composizione $g \circ f$, l'inversa di una biiezione e la restrizione $f \restriction C$ della Sezione 2.2 sono funzioni quando lo sono $f$ e $g$, con i valori di F1.

## L'insieme di tutte le funzioni

::: proposition prop:zrel-functions-set (Le funzioni da A a B formano un insieme)
Per tutti gli insiemi $A$ e $B$ esiste esattamente un insieme $B^A$ i cui elementi sono le funzioni da $A$ a $B$.
:::

::: proof
Ogni funzione $f \colon A \to B$ è un insieme di coppie $(x, y)$ con $x \in A$ e $y \in B$, quindi $f \subseteq A \times B$ e $f \in \mathcal{P}(A \times B)$. «$f$ è una funzione da $A$ a $B$» è una formula con parametri $A$ e $B$. L'assioma di separazione dà
$$ B^A = \{f \in \mathcal{P}(A \times B) : f \text{ è una funzione da } A \text{ a } B\} . $$
L'estensionalità dà l'unicità.
:::

::: lean prop:zrel-functions-set
:::

::: example ex:zrel-small-exponents (Insiemi piccoli di funzioni)
1. Sia $A = B = \{0, 1\}$. Esistono quattro funzioni da $A$ a $B$: $\{(0, 0), (1, 0)\}$, $\{(0, 0), (1, 1)\}$, $\{(0, 1), (1, 0)\}$ e $\{(0, 1), (1, 1)\}$. Quindi $B^A$ ha $2^2 = 4$ elementi.
2. Per ogni $B$, l'insieme vuoto è una funzione da $\emptyset$ a $B$: è un insieme di coppie, il suo dominio è $\emptyset$, e la condizione sui suoi elementi vale a vuoto perché non ce ne sono. È l'unica, quindi $B^{\emptyset} = \{\emptyset\}$.
3. Per $A \ne \emptyset$ non esiste alcuna funzione da $A$ a $\emptyset$, perché un elemento di $A$ non avrebbe valore. Quindi $\emptyset^A = \emptyset$.
:::

La notazione $B^A$ è coerente con il conteggio di F1: se $A$ ha $m$ elementi e $B$ ne ha $n$, allora $B^A$ ha $n^m$ elementi. Con i numeri naturali della Sezione 2.4, $2 = \{0, 1\}$, quindi $2^A$ è l'insieme delle funzioni da $A$ a $\{0, 1\}$. Una tale funzione è l'indicatrice del sottoinsieme $\{x \in A : f(x) = 1\}$, il che dà la biiezione tra $2^A$ e $\mathcal{P}(A)$ che F1 usava per contare i sottoinsiemi.

## Famiglie, unioni e prodotti

Una famiglia indicizzata $(A_i)_{i \in I}$ di F1 è ora una funzione $i \mapsto A_i$ con dominio $I$. La sua unione è l'unione dell'immagine della funzione:
$$ \bigcup_{i \in I} A_i = \textstyle\bigcup \{A_i : i \in I\} , $$
che è un insieme per l'assioma dell'unione. Il suo prodotto è l'insieme delle funzioni che scelgono un elemento da ogni $A_i$:
$$ \prod_{i \in I} A_i = \{f \in (\textstyle\bigcup_{i \in I} A_i)^I : f(i) \in A_i \text{ per ogni } i \in I\} . $$
È un insieme per la @prop:zrel-functions-set e per separazione. Per $I = \{0, 1\}$ il prodotto è un insieme di funzioni $f$ con $f(0) \in A_0$ e $f(1) \in A_1$, e l'applicazione $f \mapsto (f(0), f(1))$ è una biiezione su $A_0 \times A_1$. Quindi i due prodotti coincidono rispetto a questa biiezione. Una successione $(a_0, a_1, \dots)$ è una funzione con dominio $\omega$, e una lista di lunghezza $n$ è una funzione con dominio $n = \{0, \dots, n - 1\}$.

Il prodotto di insiemi non vuoti è non vuoto? Per un numero finito di insiemi, sì: scegli un elemento di ogni insieme, uno alla volta, e gli assiomi danno la funzione. Per una famiglia infinita, un elemento del prodotto è una funzione che sceglie un elemento da ogni $A_i$ senza alcuna regola, e ZF non sempre può dimostrare che esista. L'assioma della scelta (@def:zfc-choice) afferma che esiste.

Con la scelta la risposta è sì. Sia $\mathcal{F} = \{A_i : i \in I\}$, un insieme di insiemi non vuoti. L'assioma della scelta dà una funzione $c$ con dominio $\mathcal{F}$ e $c(X) \in X$ per ogni $X \in \mathcal{F}$. Allora
$$ f = \{(i, y) \in I \times \textstyle\bigcup_{i \in I} A_i : y = c(A_i)\} $$
è una funzione con $f(i) = c(A_i) \in A_i$, quindi $f$ è un elemento del prodotto.

Il Capitolo 7 dimostra il viceversa: se ogni prodotto di insiemi non vuoti è non vuoto, allora vale l'assioma della scelta. Quindi «ogni prodotto di insiemi non vuoti è non vuoto» è un'altra forma dell'assioma della scelta.

## Funzioni date da formule

In pratica una funzione è spesso data da una formula: $f(x)$ è l'unico $y$ tale che $\psi(x, y)$. Se conosciamo un insieme $B$ che contiene tutti i valori, la separazione dà $f = \{(x, y) \in A \times B : \psi(x, y)\}$. Se non conosciamo un tale $B$, l'assioma di rimpiazzamento (@def:zfc-replacement) dà l'insieme dei valori, e allora lo stesso passo funziona. È per questo che le ricorsioni della Sezione 2.5 e del Capitolo 4 richiedono il rimpiazzamento quando i loro valori non appartengono a un insieme dato in anticipo.

::: check chk:zrel-functions
1. È $\{(0, 1), (1, 1), (0, 0)\}$ una funzione? È $\{(0, 1), (1, 1)\}$?
2. Quanti elementi ha $\{0, 1, 2\}^{\{0, 1\}}$? Elenca due di essi come insiemi di coppie.
3. Scrivi il prodotto $\prod_{i \in \{0, 1\}} A_i$ per $A_0 = \{0\}$ e $A_1 = \{0, 1\}$.
:::
