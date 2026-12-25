---
title: Coppia, unione e insieme delle parti
source: content/F3-set-theory/01-paradoxes-axioms/04-zfc-pairing-union.md
source_hash: "7ad9da26"
translator: agent
reviewed_by: ""
---

La separazione produce solo insiemi più piccoli: ogni insieme che essa dà è un sottoinsieme di un insieme che hai già. Applicata a $\emptyset$, non produce nulla di nuovo, poiché ogni sottoinsieme di $\emptyset$ è $\emptyset$. Per costruire insiemi più grandi servono assiomi che affermino che insiemi più grandi esistano. Questa sezione ne presenta tre. Con essi possiamo costruire a partire da $\emptyset$ gli insiemi $\{\emptyset\}$, $\{\emptyset, \{\emptyset\}\}$ e tutti gli insiemi finiti che si possono scrivere con le graffe.

## Coppia

::: definition def:zfc-pairing (Assioma della coppia)
L'**assioma della coppia** afferma che per ogni $a$ e $b$ esiste un insieme che contiene entrambi:
$$ \forall a \, \forall b \, \exists c \, (a \in c \wedge b \in c) . $$
:::

::: lean def:zfc-pairing
:::

L'assioma dà un insieme $c$ contenente $a$ e $b$, ed eventualmente anche altri elementi. La separazione ritaglia poi $\{x \in c : x = a \vee x = b\}$, che ha esattamente gli elementi $a$ e $b$. Per l'estensionalità è unico e lo scriviamo $\{a, b\}$, la *coppia* di $a$ e $b$. Per $a = b$ si ottiene $\{a, a\} = \{a\}$, il *singoletto* di $a$.

Molti testi enunciano l'assioma con «esattamente»: esiste un insieme i cui elementi sono esattamente $a$ e $b$. La forma debole dell'assioma è più facile da verificare in un modello e, con la separazione, dà luogo alla forma forte. Usiamo lo stesso schema anche per l'unione e per l'insieme delle parti.

::: example ex:zfc-first-sets (I primi insiemi)
Da $\emptyset$, la coppia dà $\{\emptyset\}$, e poi $\{\{\emptyset\}\}$ e $\{\emptyset, \{\emptyset\}\}$. Questi insiemi sono tutti diversi. L'insieme $\emptyset$ non ha elementi, $\{\emptyset\}$ e $\{\{\emptyset\}\}$ ne hanno ciascuno uno, e sono diversi poiché $\emptyset \ne \{\emptyset\}$. L'insieme $\{\emptyset, \{\emptyset\}\}$ ha due elementi. Quindi la coppia genera infiniti insiemi, ma ciascuno di essi ha al più due elementi.
:::

## Unione

::: definition def:zfc-union (Assioma dell'unione)
L'**assioma dell'unione** afferma che per ogni insieme $A$ esiste un insieme che contiene ogni elemento di ogni elemento di $A$:
$$ \forall A \, \exists U \, \forall Y \, \forall x \, \bigl( (x \in Y \wedge Y \in A) \to x \in U \bigr) . $$
:::

::: lean def:zfc-union
:::

Con la separazione otteniamo l'insieme $\bigcup A = \{x \in U : \exists Y \in A \; x \in Y\}$, l'*unione* di $A$. I suoi elementi sono gli elementi degli elementi di $A$. Per due insiemi, $A \cup B = \bigcup \{A, B\}$. Questa è l'unione di F1, e richiede due assiomi: la coppia per formare $\{A, B\}$ e l'unione per aprirlo. La @fig:zfc-pairing-union mostra entrambi gli assiomi come operazioni su alberi.

::: figure fig:zfc-pairing-union {fig=f3-zfc-pairing-union width=0.95}
Insiemi disegnati come alberi: i figli di un nodo sono i suoi elementi. A sinistra: la coppia $\{a, b\}$ è una nuova radice sopra $a$ e $b$. A destra: l'unione $\bigcup A$ elimina il primo livello di $A$. I suoi elementi sono i nipoti della radice di $A$, e un elemento che compare sotto due figli conta una volta sola.
:::

::: example ex:zfc-union-small (Un'unione)
Sia $A = \{\{1, 2\}, \{2, 3\}, \{4\}\}$. Allora $\bigcup A = \{1, 2, 3, 4\}$. Sia $B = \{\emptyset, \{\emptyset\}\}$. I suoi elementi sono $\emptyset$, che non ha elementi, e $\{\emptyset\}$, il cui elemento è $\emptyset$. Quindi $\bigcup B = \{\emptyset\}$. Inoltre $\bigcup \emptyset = \emptyset$ e $\bigcup \{a\} = a$ per ogni insieme $a$.
:::

Con la coppia e l'unione si ottiene ogni insieme finito che si può scrivere come elenco. L'insieme $\{a, b, c\}$ è $\{a, b\} \cup \{c\}$, e $\{a_1, \dots, a_n\}$ è $\{a_1, \dots, a_{n-1}\} \cup \{a_n\}$. Questa è una ricorsione nel metalinguaggio: per ogni elenco che si scrive, gli assiomi danno l'insieme. Il Capitolo 2 trasforma i numeri naturali in insiemi, e allora «per ogni $n$» diventa un enunciato all'interno della teoria.

## Insieme delle parti

::: definition def:zfc-power-set (Assioma dell'insieme delle parti)
L'**assioma dell'insieme delle parti** afferma che per ogni insieme $A$ esiste un insieme che contiene ogni sottoinsieme di $A$:
$$ \forall A \, \exists P \, \forall x \, (x \subseteq A \to x \in P) . $$
:::

::: lean def:zfc-power-set
:::

Con la separazione otteniamo $\mathcal{P}(A) = \{x \in P : x \subseteq A\}$, l'*insieme delle parti* di $A$, i cui elementi sono esattamente i sottoinsiemi di $A$. Per il @thm:cantor-power-set esso è più grande di $A$: non esiste una suriezione da $A$ su $\mathcal{P}(A)$. Quindi l'assioma dell'insieme delle parti è il primo che dà insiemi più grandi per cardinalità, e non soltanto più insiemi.

::: example ex:zfc-power-small (Insiemi delle parti di insiemi piccoli)
$\mathcal{P}(\emptyset) = \{\emptyset\}$, poiché l'unico sottoinsieme di $\emptyset$ è $\emptyset$. Allora $\mathcal{P}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$ e
$$ \mathcal{P}(\{\emptyset, \{\emptyset\}\}) = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\} . $$
Ogni passo da $A$ a $\mathcal{P}(A)$ trasforma un insieme con $n$ elementi in uno con $2^n$ elementi, quindi le cardinalità sono $0, 1, 2, 4, 16, 65536$, e così via. La Sezione 1.7 conta questi insiemi con un programma.
:::

L'assioma dell'insieme delle parti è meno innocuo di quanto appaia. Afferma che tutti i sottoinsiemi di $A$ formano un insieme, ma non dice quali sottoinsiemi siano. Per un $A$ finito possiamo elencarli. Per $A = \omega$, l'insieme dei numeri naturali della Sezione 1.5, i sottoinsiemi di $\omega$ comprendono tutti gli insiemi che possiamo definire e molti che non possiamo. Le domande su $\mathcal{P}(\omega)$, come l'ipotesi del continuo del Capitolo 8, non sono decise dagli assiomi.

## I prodotti richiedono questi assiomi

Il prodotto $A \times B$ di F1 è un insieme di coppie ordinate. Il Capitolo 2 definisce la coppia $(a, b)$ come l'insieme $\{\{a\}, \{a, b\}\}$. Se $a \in A$ e $b \in B$, allora $\{a\}$ e $\{a, b\}$ sono sottoinsiemi di $A \cup B$, quindi $(a, b)$ è un sottoinsieme di $\mathcal{P}(A \cup B)$. Quindi $A \times B$ viene ritagliato per separazione da $\mathcal{P}(\mathcal{P}(A \cup B))$. Tutti e quattro gli assiomi di questa sezione e della Sezione 1.3 intervengono.

::: check chk:zfc-pairing-union
1. Calcola $\bigcup \{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ e $\bigcup \bigcup \{\{\{\emptyset\}\}\}$.
2. Dimostra che $\bigcup \mathcal{P}(A) = A$ per ogni insieme $A$.
3. Quali assiomi usa l'esistenza di $\{a, b, c\}$?
:::
