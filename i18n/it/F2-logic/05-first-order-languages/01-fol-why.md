---
title: Oltre la logica proposizionale
source: content/F2-logic/05-first-order-languages/01-fol-why.md
source_hash: "8e0d122a"
translator: agent
reviewed_by: ""
---

I Capitoli da 1 a 4 hanno costruito la logica proposizionale in modo completo: formule, assegnazioni di verità, un sistema di dimostrazione e il teorema che il sistema di dimostrazione deriva esattamente le conseguenze tautologiche. Questa sezione mostra ciò che la logica proposizionale non può esprimere ed elenca le nuove parti di cui una logica per la matematica ha bisogno.

## Un ragionamento che la logica proposizionale non cattura

Prendi il vecchio ragionamento «Tutti gli uomini sono mortali. Socrate è un uomo. Quindi Socrate è mortale». Nessuna delle tre frasi ha connettivi, quindi in logica proposizionale ciascuna è una variabile: $p$, $q$ e $r$. La conseguenza $\{p, q\} \models r$ è falsa, perché l'assegnazione con $v(p) = v(q) = 1$ e $v(r) = 0$ è un contromodello. Eppure il ragionamento è corretto, e la sua correttezza dipende dalla forma interna delle frasi. La prima dice qualcosa su tutti gli oggetti, e le altre due parlano di un oggetto, Socrate, e di due proprietà degli oggetti.

Con i predicati $H(x)$ per «$x$ è un uomo» e $M(x)$ per «$x$ è mortale» e un nome $s$ per Socrate, il ragionamento è

$$
\forall x \, (H(x) \to M(x)), \quad H(s) \quad \text{quindi} \quad M(s).
$$

La conclusione segue perché il primo enunciato vale per ogni oggetto, in particolare per $s$. Per vedere questo, la logica deve guardare dentro un enunciato. Deve avere nomi per oggetti come $s$, variabili come $x$ che variano sugli oggetti, simboli per proprietà come $H$ e $M$, e i due quantificatori $\forall$ ed $\exists$.

## Di cosa ha bisogno la matematica

Un'affermazione di algebra o di analisi non usa solo proprietà. Usa operazioni, che costruiscono oggetti nuovi a partire da quelli vecchi, e relazioni tra due o più oggetti. Ecco tre enunciati, scritti con quantificatori.

1. Ogni intero $x$ ha un inverso additivo: $\forall x \, \exists y \, (x + y = 0)$.
2. L'ordine dei numeri razionali è denso: $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$.
3. Ogni elemento non nullo di $\mathbb{Z}_5$ ha un inverso moltiplicativo: $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$.

Ciascun enunciato usa un nome di un oggetto ($0$ o $1$), simboli per operazioni ($+$ e $\cdot$), un simbolo per una relazione ($<$), il simbolo di uguaglianza, connettivi, quantificatori e variabili. Il primo enunciato è vero per gli interi e falso per i naturali. Il secondo è vero per i numeri razionali e falso per gli interi. Il terzo è vero in $\mathbb{Z}_5$ e falso in $\mathbb{Z}_6$, dove $2 \cdot y$ non è mai $1$. Quindi un enunciato non ha un valore di verità suo. Lo ottiene quando fissiamo l'insieme degli oggetti e il significato dei simboli $0$, $1$, $+$, $\cdot$ e $<$ in quell'insieme.

Quindi il capitolo definisce prima le stringhe e poi il loro significato, come fece il Capitolo 1. La definizione di verità è una ricorsione sulle formule, come l'estensione $\overline{v}$ di un'assegnazione di verità nel @thm:plf-valuation-extension. Il caso nuovo è il quantificatore, e richiede un nuovo strumento: un'assegnazione di oggetti alle variabili.

## Che cosa vuol dire «del primo ordine»

In questa logica le variabili variano sugli oggetti della struttura, e solo su di essi. Una formula può dire «per ogni elemento $x$», ma non può dire «per ogni sottoinsieme $X$ dell'universo» o «per ogni funzione sull'universo». Questo è il significato di «del primo ordine». Una logica con variabili per insiemi di elementi è del secondo ordine. Il principio di induzione dei numeri naturali parla di tutti gli insiemi di numeri: ogni insieme che contiene $0$ e che contiene $n + 1$ ogni volta che contiene $n$ contiene tutti i numeri. Quindi non è un enunciato del primo ordine. Il Capitolo 10 lo sostituisce con una lista infinita di enunciati del primo ordine, uno per ogni formula.

La restrizione ha un costo e un guadagno. Il costo è il potere espressivo. Il Capitolo 8 mostra che nessun insieme di enunciati del primo ordine dice «l'universo è finito», e che nessun insieme di questo tipo ha i numeri naturali come unico modello a meno di isomorfismo. Il guadagno è un sistema di dimostrazione completo. Il Capitolo 6 dà regole di dimostrazione per i quantificatori, e il Capitolo 7 dimostra che le regole derivano ogni conseguenza. La logica del secondo ordine, letta con tutti i sottoinsiemi dell'universo, non ha un sistema di dimostrazione con questa proprietà.

## Lo stesso enunciato in molte strutture

Nella @fig:fol-opening il simbolo $<$ significa l'ordine usuale di ogni insieme, ma sono ammessi altri significati. Se $<$ significa «divide» sull'insieme $\{1, 2, 3, 4, 5, 6\}$, allora l'enunciato è vero, poiché ogni $x$ divide sé stesso. Se $<$ significa la relazione $x = y + 1$ su $\mathbb{N}$, allora l'enunciato è falso per $x = 0$. Una formula fissa solo la forma di un'affermazione. La struttura fissa il significato.

Questo punto di vista cambia le domande che ci poniamo. Per un enunciato $\sigma$ ci chiediamo: in quali strutture $\sigma$ è vero? $\sigma$ è vero in ogni struttura? $\sigma$ segue da un insieme di assiomi, cioè è vero in ogni struttura in cui gli assiomi sono veri? La @sec:fol-models rende precise queste domande, con gli assiomi di ordini, relazioni di equivalenza e gruppi come esempi.
