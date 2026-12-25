---
title: Fondazione e scelta
source: content/F3-set-theory/01-paradoxes-axioms/06-zfc-foundation-choice.md
source_hash: "8c47770a"
translator: agent
reviewed_by: ""
---

Restano due assiomi. La fondazione afferma che la relazione di appartenenza non ha catene infinite decrescenti, in una forma che una singola formula può enunciare. La scelta afferma che ogni famiglia di insiemi non vuoti ha una funzione che sceglie un elemento da ciascuno di essi. Con essi l'elenco degli assiomi di ZFC è completo.

## Fondazione

Sia $x$ un insieme non vuoto. Un elemento $y \in x$ è *$\in$-minimale* in $x$ se nessun elemento di $x$ è un elemento di $y$, cioè se $y \cap x = \emptyset$. Per esempio, $\emptyset$ è $\in$-minimale in ogni insieme che lo contiene, e $\{\emptyset\}$ è $\in$-minimale in $\{\{\emptyset\}, \{\{\emptyset\}\}\}$.

::: definition def:zfc-foundation (Assioma di fondazione)
L'**assioma di fondazione** afferma che ogni insieme non vuoto ha un elemento $\in$-minimale:
$$ \forall x \, \bigl( x \ne \emptyset \to \exists y \, (y \in x \wedge y \cap x = \emptyset) \bigr) . $$
È chiamato anche assioma di regolarità.
:::

::: lean def:zfc-foundation
:::

È il principio del buon ordinamento di F1 (@thm:well-ordering), con $\in$ al posto di $<$: ogni insieme non vuoto ha un elemento che non ne ha altri dell'insieme sotto di sé. La @fig:zfc-foundation mostra un insieme e i suoi elementi $\in$-minimali. La fondazione non afferma che l'elemento $\in$-minimale sia unico. Un insieme può averne diversi.

::: figure fig:zfc-foundation {fig=f3-zfc-foundation width=0.9}
Fondazione. A sinistra, l'insieme $x = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ con una freccia da $a$ a $b$ quando $a \in b$. L'elemento $\emptyset$ non ha frecce entranti da $x$, quindi è $\in$-minimale. A destra, un anello $a \in b \in a$, che la fondazione vieta: l'insieme $\{a, b\}$ non ha un elemento $\in$-minimale.
:::

::: theorem thm:zfc-no-self-member (Nessun insieme è un elemento di sé stesso)
Supponi la fondazione. Allora:

1. nessun insieme $a$ soddisfa $a \in a$;
2. nessuna coppia di insiemi $a, b$ soddisfa $a \in b$ e $b \in a$.
:::

::: proof
1. Sia $a$ un insieme con $a \in a$. L'insieme $\{a\}$ è non vuoto, quindi per la fondazione ha un elemento $y$ con $y \cap \{a\} = \emptyset$. L'unico elemento è $y = a$. Ma $a \in a \cap \{a\}$, quindi $a \cap \{a\} \ne \emptyset$, una contraddizione.
2. Sia $a \in b$ e $b \in a$. Applichiamo la fondazione a $\{a, b\}$ e sia $y$ un elemento $\in$-minimale. Se $y = a$, allora $b \in a \cap \{a, b\}$. Se $y = b$, allora $a \in b \cap \{a, b\}$. In entrambi i casi si ha una contraddizione.
:::

::: lean thm:zfc-no-self-member
:::

Lo stesso ragionamento vieta ogni anello finito $a_1 \in a_2 \in \dots \in a_n \in a_1$ (@exr:zfc-no-loops). Vieta anche una catena discendente infinita $\dots \in a_2 \in a_1 \in a_0$: l'insieme $\{a_0, a_1, a_2, \dots\}$ è un insieme per rimpiazzamento su $\omega$, e non ha un elemento $\in$-minimale. Nella direzione opposta, con l'assioma della scelta, un insieme senza catene infinite decrescenti ha un elemento $\in$-minimale. Quindi la fondazione afferma che ogni discesa lungo $\in$ termina dopo un numero finito di passi. Il Capitolo 4 lo rende preciso con un teorema sulle relazioni ben fondate, e il Capitolo 10 dimostra che ogni insieme appartiene a qualche stadio $V_\alpha$ della gerarchia cumulativa.

::: pitfall
La fondazione non aiuta a dimostrare che certi insiemi esistono. Il suo uso è l'opposto: esclude insiemi come $a = \{a\}$. Nessun teorema della matematica ordinaria fuori dalla teoria degli insiemi la richiede. La manteniamo perché rende facile descrivere l'universo degli insiemi: ogni insieme è costruito per stadi a partire da $\emptyset$. Senza fondazione, anche gli altri assiomi sono coerenti con insiemi $a = \{a\}$; lo studio di tali insiemi è una parte della teoria degli insiemi a sé stante.
:::

## Scelta

::: definition def:zfc-choice (Assioma della scelta)
L'**assioma della scelta** afferma che per ogni insieme $\mathcal{F}$ di insiemi non vuoti esiste una funzione $f$ con dominio $\mathcal{F}$ tale che $f(X) \in X$ per ogni $X \in \mathcal{F}$. Una tale $f$ è una *funzione di scelta* per $\mathcal{F}$.
:::

::: lean def:zfc-choice
:::

Se $\mathcal{F}$ è finito, non serve un assioma: una scelta per ogni insieme, per induzione sul numero degli insiemi, dà la funzione. Se ogni insieme in $\mathcal{F}$ è un insieme di numeri naturali, l'assioma non serve comunque: sia $f(X)$ l'elemento minimo di $X$. L'assioma è necessario per famiglie infinite senza una regola per scegliere un elemento. Un esempio classico è la scelta di un calzino da ciascuna coppia in un insieme infinito di coppie di calzini, dove i due calzini di ogni coppia sono identici.

La scelta è diversa dagli altri assiomi in un punto. Gli altri assiomi che danno insiemi dicono quale sia l'insieme: la separazione dà $\{x \in A : \varphi(x)\}$, l'unione dà $\bigcup A$, e così via. La scelta afferma che esiste una funzione, ma non quale. Per questo fu molto discussa dopo che Zermelo la usò nel 1904 per dimostrare che ogni insieme può essere ben ordinato [@zermelo1904]. Il Capitolo 7 dimostra che la scelta è equivalente al teorema del buon ordinamento e al lemma di Zorn, e presenta i risultati in algebra e analisi che da essa dipendono.

## Gli assiomi di ZFC

::: definition def:zfc-zfc (ZFC)
**ZFC** è la teoria nel linguaggio $\{\in\}$ con questi assiomi: estensionalità, separazione (uno schema), coppia, unione, insieme delle parti, infinito, rimpiazzamento (uno schema), fondazione e scelta. La teoria ZF è ZFC senza scelta.
:::

::: lean def:zfc-zfc
:::

Le lettere stanno per Zermelo, Fraenkel e scelta. La tabella elenca gli assiomi e ciò che ciascuno dà.

| Assioma | Dà |
| --- | --- |
| Estensionalità | Insiemi con gli stessi elementi sono uguali |
| Separazione | $\{x \in A : \varphi(x)\}$ |
| Coppia | $\{a, b\}$ |
| Unione | $\bigcup A$ |
| Insieme delle parti | $\mathcal{P}(A)$ |
| Infinito | Un insieme induttivo, e quindi $\omega$ |
| Rimpiazzamento | $F[A]$ per una funzione di classe $F$ |
| Fondazione | Ogni insieme non vuoto ha un elemento $\in$-minimale |
| Scelta | Una funzione di scelta per ogni insieme di insiemi non vuoti |

ZFC è la base usuale della matematica. Il resto di questo volume costruisce al suo interno i sistemi numerici, gli ordinali e i cardinali. Per il secondo teorema d'incompletezza di Gödel, se ZFC è coerente, allora ZFC non può dimostrare la propria coerenza. Quindi non possiamo dimostrare in ZFC che ZFC non ha contraddizioni. Possiamo però mostrare che i paradossi della Sezione 1.1 non vi si presentano e che le sue parti sono coerenti tra loro. La Sezione 1.7 dà un esempio: gli assiomi senza infinito hanno un modello formato da insiemi finiti.

::: check chk:zfc-foundation-choice
1. Trova tutti gli elementi $\in$-minimali di $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$.
2. Perché $\{a, \{a\}\}$ non è mai uguale ad $a$ per la fondazione?
3. Dai una funzione di scelta per l'insieme di tutti i sottoinsiemi non vuoti di $\omega$ che non usi l'assioma della scelta.
:::
