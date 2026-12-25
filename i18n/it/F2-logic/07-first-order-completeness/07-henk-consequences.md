---
title: Che cosa dà e che cosa non dà la completezza
source: content/F2-logic/07-first-order-completeness/07-henk-consequences.md
source_hash: "f4a07875"
translator: agent
reviewed_by: ""
---

Il teorema di completezza afferma che ogni conseguenza ha una derivazione. Questa sezione trae due conclusioni sui programmi, una positiva e una negativa, e poi confronta il teorema con il teorema d'incompletezza del Capitolo 11.

## Elencare gli enunciati validi

Sia $\mathcal{L}$ un linguaggio finito. Una derivazione è un albero finito di formule, quindi si può scrivere come una stringa di simboli. Il verificatore del Capitolo 6 (@alg:fnd-eigenvariable) stabilisce se un dato albero è una derivazione e restituisce le sue ipotesi aperte.

::: proposition prop:henk-listable (Gli enunciati validi si possono elencare)
Sia $\mathcal{L}$ un linguaggio finito. Esiste un programma che gira all'infinito e stampa enunciati di $\mathcal{L}$, e quelli che stampa sono esattamente gli enunciati validi di $\mathcal{L}$.
:::

::: proof
Il programma (@fig:henk-listing) esamina tutte le stringhe sui simboli di $\mathcal{L}$, i simboli logici e i simboli che scrivono alberi, in ordine di lunghezza, e le stringhe di una stessa lunghezza in un ordine fisso. Le variabili sono $v_0, v_1, \dots$, e scriviamo $v_i$ con le cifre di $i$, in modo che l'insieme dei simboli sia finito. Per ogni stringa, il programma verifica se scrive un albero di formule e poi esegue il verificatore sull'albero. Quando l'albero è una derivazione senza ipotesi aperte e la sua conclusione è un enunciato, il programma stampa la conclusione. Ogni enunciato stampato $\sigma$ soddisfa $\vdash \sigma$, quindi è valido per la correttezza. Viceversa, sia $\sigma$ valido. Per il @cor:henk-strong-completeness, $\vdash \sigma$, quindi esiste una derivazione $D$ di $\sigma$ senza ipotesi aperte. La stringa di $D$ arriva a un certo punto dell'ordine, e allora il programma stampa $\sigma$.
:::

::: figure fig:henk-listing {fig=f2-henk-listing width=0.95}
Il programma della @prop:henk-listable. Le stringhe arrivano da sinistra in un ordine fisso. Il verificatore del Capitolo 6 scarta ogni stringa che non è una derivazione senza ipotesi aperte, e il programma stampa la conclusione di ogni stringa che lo è. Un enunciato valido viene stampato dopo un tempo finito, di cui non si conosce in anticipo nessun limite. Di un enunciato non valido, il programma non dice mai che non lo è.
:::

La stessa dimostrazione funziona per una teoria $T$ i cui assiomi un programma può elencare: al passo $n$, controlla le prime $n$ stringhe, con i primi $n$ assiomi come ipotesi aperte ammesse. Il programma stampa esattamente gli enunciati $\sigma$ con $T \models \sigma$. In termini di teoria della calcolabilità, l'insieme delle conseguenze di $T$ è *ricorsivamente elencabile*. F5, *Calcolabilità*, dà a questa nozione la sua forma esatta.

## La validità non è decidibile

Per decidere la validità, un programma deve fermarsi su ogni enunciato rispondendo sì o no. Il programma della @prop:henk-listable si ferma con sì sugli enunciati validi, ma non dà risposta sugli altri. Un secondo programma potrebbe cercare un contromodello tra le strutture finite, che si possono elencare e verificare con l'@alg:fol-eval. Ma alcuni enunciati che non sono validi sono veri in ogni struttura finita. Sia
$$ \sigma = \forall x \, \forall y \, (f(x) = f(y) \to x = y) \to \forall y \, \exists x \, (f(x) = y) . $$
In una struttura finita, una funzione iniettiva dall'universo a sé stessa è suriettiva, quindi $\sigma$ è vero. In $\mathbb{N}$ con $f$ l'applicazione $n \mapsto n + 1$, $\sigma$ è falso, poiché $0$ non è un valore. Quindi $\sigma$ non è valido, ma non esiste una derivazione di $\sigma$ né un contromodello finito. Entrambe le ricerche girano all'infinito su $\sigma$.

Questo non è un difetto delle due ricerche. Alonzo Church dimostrò che nessun programma decide la validità degli enunciati del primo ordine [@church1936], e Alan Turing lo dimostrò indipendentemente con le sue macchine [@turing1937]. Il risultato vale per linguaggi finiti opportuni, e qui lo enunciamo senza dimostrazione.

::: theorem thm:henk-church (Teorema di Church, solo enunciato)
Esiste un linguaggio finito $\mathcal{L}$ tale che nessun programma decide, per ogni enunciato $\sigma$ di $\mathcal{L}$, se $\sigma$ è valido.
:::

La dimostrazione richiede una definizione esatta di programma, e F5, *Calcolabilità*, la dà insieme alla dimostrazione. Con la @prop:henk-listable, il teorema mostra che gli enunciati che *non* sono validi non si possono elencare con un programma. Se lo potessero, faremmo girare entrambe le liste in parallelo finché $\sigma$ compare in una di esse, e questo deciderebbe la validità. Quindi il teorema di completezza dà una dimostrazione per ogni enunciato valido, ma non dà una procedura per mostrare che un enunciato non è valido. La logica proposizionale è diversa: lì una tavola di verità decide ogni formula, e la ricerca di una derivazione può sempre fermarsi.

## Completezza e incompletezza

Il Capitolo 11 dimostra il teorema d'incompletezza di Gödel: per ogni teoria coerente $T$ che un programma può elencare e che contiene una piccola parte dell'aritmetica, esiste un enunciato $\sigma$ tale che $T \nvdash \sigma$ e $T \nvdash \neg \sigma$. I due teoremi hanno lo stesso autore e nomi simili, e non sono in conflitto.

Il teorema di completezza riguarda la logica. Afferma che $\vdash$ e $\models$ sono la stessa relazione, per ogni teoria. Il teorema d'incompletezza riguarda certe teorie. Afferma che una teoria così non decide ogni enunciato. Con la completezza, $T \nvdash \sigma$ significa che $T \cup \{\neg \sigma\}$ ha un modello, e $T \nvdash \neg \sigma$ significa che $T \cup \{\sigma\}$ ha un modello. Quindi $\sigma$ è vero in alcuni modelli di $T$ e falso in altri. La struttura $\mathbb{N}$ è uno dei modelli, e rende vero $\sigma$ o $\neg \sigma$. Quindi uno dei due è un enunciato vero in $\mathbb{N}$ e non derivabile da $T$. Gli altri modelli sono i modelli non standard del Capitolo 10, e la completezza è ciò che ne garantisce l'esistenza.

La compattezza è l'altra conseguenza principale del teorema di completezza. Una derivazione ha un numero finito di ipotesi aperte. Quindi se una teoria è incoerente, una sua parte finita è incoerente. Per il @cor:henk-strong-completeness, se ogni parte finita di una teoria ha un modello, allora la teoria ha un modello. Il Capitolo 8 dimostra questo teorema di compattezza e ne trae le conseguenze sulle dimensioni dei modelli.

::: check chk:henk-consequences
1. Perché il programma della @prop:henk-listable ha bisogno dell'ordine «per lunghezza, poi in un ordine fisso», e non dell'ordine «prima tutte le stringhe che iniziano con $\forall$»?
2. L'enunciato $\forall x \, \forall y \, (f(x) = f(y) \to x = y) \to \exists x \, (x = x)$ è valido? Il programma della @prop:henk-listable lo stamperebbe?
3. Una teoria $T$ che un programma può elencare decide ogni enunciato: per ogni $\sigma$, $T \vdash \sigma$ oppure $T \vdash \neg \sigma$. Descrivi un programma che decide, per ogni enunciato $\sigma$, se $T \vdash \sigma$, quando $T$ è coerente.
:::
