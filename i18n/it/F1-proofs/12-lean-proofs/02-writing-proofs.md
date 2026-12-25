---
title: Come scrivere una dimostrazione
source: content/F1-proofs/12-lean-proofs/02-writing-proofs.md
source_hash: "85fe2913"
translator: agent
reviewed_by: ""
---

Una dimostrazione si scrive per un lettore. In questo libro il lettore è un compagno di corso che conosce i capitoli precedenti, che è disposto a lavorare e che non vede dentro la tua testa. La dimostrazione deve permettere a questo lettore di controllare ogni passo senza doverti chiedere nulla. Questa sezione dà le regole che rendono questo possibile: l'ordine di una dimostrazione, le parole che ne trasportano la logica, l'uso della notazione e il livello di dettaglio.

## Prima una bozza, poi si scrive

Poche dimostrazioni vengono trovate già nella loro forma definitiva. Si provano esempi, si disegnano figure, si procede a ritroso dall'obiettivo e si scrivono equazioni in qualsiasi ordine. Questa è la bozza, e sta su un foglio di brutta copia. Una volta che hai capito perché l'affermazione è vera, riscrivi la dimostrazione, in avanti, per il lettore. La @fig:draft-and-final mostra una bozza e il testo definitivo della dimostrazione che una composizione di suriezioni è suriettiva (@prop:comp-surjective).

::: figure fig:draft-and-final {fig=f1-draft-and-final width=1.0}
Una bozza e la dimostrazione definitiva che $g \circ f$ è suriettiva quando $f \colon A \to B$ e $g \colon B \to C$ lo sono. La bozza a sinistra procede a ritroso da $z$, con frecce e senza frasi. Il testo definitivo a destra comincia con «Sia», nomina ogni oggetto quando compare per la prima volta, dà un motivo per ogni passo e finisce con l'affermazione.
:::

La bozza procede a ritroso: per arrivare a $z$ serve un $y$ con $g(y) = z$, e per arrivare a $y$ serve un $x$ con $f(x) = y$. La dimostrazione definitiva procede in avanti:

*Dimostrazione.* Sia $z \in C$. Poiché $g$ è suriettiva, esiste $y \in B$ con $g(y) = z$. Poiché $f$ è suriettiva, esiste $x \in A$ con $f(x) = y$. Allora $(g \circ f)(x) = g(f(x)) = g(y) = z$. Quindi ogni elemento di $C$ è un valore di $g \circ f$, e $g \circ f$ è suriettiva.

Ogni frase del testo definitivo fa una cosa sola, e le sue prime parole dicono quale.

## L'ordine di una dimostrazione

Una dimostrazione segue la forma del suo enunciato, come il Capitolo 3 ha spiegato.

1. Introdurre gli oggetti. Per un enunciato «per ogni $x \in A$, ...», si comincia con «Sia $x \in A$». Per un'implicazione, si comincia con «Supponiamo che ...». Il lettore sa così che cosa è fissato e che cosa è supposto.
2. Annunciare il programma quando non si tratta di una dimostrazione diretta: «Usiamo l'induzione su $n$», «Supponiamo, per assurdo, che ...», «Dimostriamo il contronominale».
3. Dare i passi, ognuno con la sua ragione.
4. Finire con l'enunciato da dimostrare, nelle parole dell'affermazione. Per un'affermazione di esistenza, la conclusione mostra l'oggetto e ne verifica le proprietà.

Una dimostrazione con più parti, come un «se e solo se» o una dimostrazione per casi, dice dove comincia ciascuna parte: «Supponiamo dapprima che ...», «Viceversa, ...», «Caso 1: $n$ è pari».

## Le parole di una dimostrazione

Un piccolo insieme di parole trasporta la logica di una dimostrazione. Usa ciascuna per il suo compito.

| Parole | Compito | Esempio |
| --- | --- | --- |
| sia, prendiamo, fissiamo | introdurre un oggetto arbitrario | Sia $x \in A$. |
| supponiamo che, ammettiamo che | introdurre un'ipotesi | Supponiamo che $n$ sia dispari. |
| allora, quindi, dunque, perciò | affermare una conseguenza di quanto viene prima | Dunque $p \mid 1$. |
| poiché, perché, per | dare il motivo di un passo | Per il @thm:strong-induction, ... |
| esiste, scegliamo | usare un enunciato di esistenza | Scegliamo $k$ con $n = 2k + 1$. |
| basta dimostrare | sostituire l'obiettivo con uno più forte | Basta dimostrare che $f$ è iniettiva. |
| questo contraddice | chiudere una dimostrazione per assurdo | Questo contraddice la scelta di $b$. |

Evita le parole che dicono al lettore che un passo è facile. Se un passo è facile, il lettore lo vede senza bisogno di una parola simile. Se è difficile, la parola non aiuta, e un lettore che trova difficile quel passo si sente perso. Evita «abbiamo» come inizio di ogni frase: nasconde se il fatto è supposto, dimostrato o sta per essere dimostrato.

Scrivi in frasi. Una catena di simboli come «$x \in A \Rightarrow f(x) \in B \Rightarrow \ldots$» è difficile da leggere, perché la freccia può voler dire «implica», «quindi» oppure «e poi». Le formule sono parti delle frasi, e una frase finisce con un punto anche quando finisce con una formula.

## Notazione

- Nomina ogni oggetto quando compare per la prima volta, e di' che tipo di oggetto è: «sia $k$ un intero», e non soltanto «sia $k$».
- Non usare una stessa lettera per due oggetti. Se compaiono due numeri dispari, servono due lettere, $m = 2k + 1$ e $n = 2l + 1$.
- Mantieni la notazione dell'enunciato. Se l'enunciato dice $f \colon A \to B$, non passare a $\varphi$ nella dimostrazione.
- Introduci un nuovo simbolo solo se lo usi più di una volta.

## Il livello di dettaglio giusto

Ogni passo dev'essere controllabile dal tuo compagno di corso in pochi secondi. Un passo che usa solo una definizione e una riga di algebra non ha bisogno di altre parole. Un passo che usa un risultato precedente lo nomina. Un passo che richiede un ragionamento tutto suo diventa un lemma, oppure un'affermazione dentro la dimostrazione con la sua breve dimostrazione.

Troppo poco dettaglio nasconde il lavoro, come «$m$ ha un divisore primo» nell'@ex:lp-euclid. Troppi dettagli nascondono l'idea. Una dimostrazione che verifica $2 + 3 = 5$ a partire dagli assiomi di Peano in mezzo a una dimostrazione sui numeri primi è corretta, ma il lettore perde il filo. Scrivi al livello del capitolo in cui ti trovi. In questo capitolo, le regole dell'aritmetica del Capitolo 11 sono note, e le puoi usare senza aggiungere nulla.

::: check chk:lp-write
1. Riscrivi in frasi: «$n$ dispari $\Rightarrow$ $n = 2k + 1$ $\Rightarrow$ $n^2 = 4k^2 + 4k + 1$ $\Rightarrow$ dispari».
2. Quali parole della tabella qui sopra annunciano una dimostrazione per assurdo?
3. Nella dimostrazione definitiva della @fig:draft-and-final, quale frase usa il fatto che $f$ è suriettiva?
:::
