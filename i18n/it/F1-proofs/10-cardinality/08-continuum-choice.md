---
title: L'ipotesi del continuo e l'assioma della scelta
source: content/F1-proofs/10-cardinality/08-continuum-choice.md
source_hash: "8360fc14"
translator: agent
reviewed_by: ""
---

Il capitolo ha trovato due grandezze infinite: la grandezza di $\mathbb{N}$ e la grandezza maggiore di $\mathbb{R}$ e $\mathcal{P}(\mathbb{N})$. Il teorema di Cantor fornisce grandezze sempre più grandi al di sopra di queste. Due domande restano aperte in questo capitolo. Esiste una grandezza tra le due? E due insiemi qualsiasi possono essere confrontati? Entrambe le domande conducono fuori da questo volume, agli assiomi della teoria degli insiemi. Questa sezione li enuncia e dice che cosa si sa. Le dimostrazioni appartengono a F3, il volume sulla teoria degli insiemi.

## Numeri cardinali

Per gli insiemi finiti, il numero $\lvert A \rvert$ misura la grandezza. Cantor assegnò grandezze anche agli insiemi infiniti e li chiamò numeri cardinali. La grandezza di $\mathbb{N}$ si scrive $\aleph_0$, si legge «alef zero», dalla prima lettera dell'alfabeto ebraico. Quindi un insieme ha grandezza $\aleph_0$ esattamente quando è infinito numerabile. La grandezza di $\mathbb{R}$ è chiamata grandezza del continuo, l'antica parola per la retta. F3 definisce i numeri cardinali come insiemi, così che ogni insieme ha un numero cardinale e due insiemi hanno lo stesso numero cardinale esattamente quando sono equinumerosi. In questo capitolo ci servono solo le relazioni $\approx$, $\preceq$ e $\prec$ tra insiemi.

## L'ipotesi del continuo

::: remark rem:card-continuum-hypothesis (L'ipotesi del continuo)
Ogni sottoinsieme infinito di $\mathbb{R}$ che Cantor seppe descrivere era o numerabile o equinumeroso a $\mathbb{R}$. Nel 1878 congetturò che ciò sia sempre così [@cantor1878]. Questa è l'ipotesi del continuo: non esiste un insieme $S$ con $\mathbb{N} \prec S \prec \mathbb{R}$. Cantor cercò di dimostrarla per il resto della sua vita. Nel 1900 David Hilbert la mise al primo posto nella sua lista di 23 problemi per il nuovo secolo. Nel 1938 Kurt Gödel dimostrò che gli assiomi usuali degli insiemi, gli assiomi di Zermelo e Fraenkel con l'assioma della scelta, non possono confutare l'ipotesi [@godel1938]. Nel 1963 Paul Cohen dimostrò che non possono nemmeno dimostrarla [@cohen1963]. Quindi l'ipotesi del continuo è indipendente dagli assiomi usuali. Il metodo di Cohen, chiamato forcing, ha successivamente mostrato che molti altri enunciati sono indipendenti.
:::

L'indipendenza è un enunciato sulle dimostrazioni a partire dagli assiomi, e il Capitolo 1 e il Capitolo 3 spiegano che cosa è una dimostrazione. Significa che alcuni modelli degli assiomi, mondi di insiemi in cui valgono tutti gli assiomi, contengono un insieme tra $\mathbb{N}$ e $\mathbb{R}$, e altri no. I teorici degli insiemi studiano ancora quali nuovi assiomi potrebbero risolvere la questione.

## L'assioma della scelta

L'assioma della scelta afferma che per ogni famiglia di insiemi non vuoti esiste una funzione che sceglie un elemento da ogni insieme della famiglia. Il Capitolo 5 lo ha usato per costruire inversi destre delle suriezioni, e la @rem:card-countable-choice ne ha usato una forma debole.

::: remark rem:card-axiom-of-choice (L'assioma della scelta e il confronto tra grandezze)
Ernst Zermelo enunciò l'assioma della scelta nel 1904 e lo usò per dimostrare che ogni insieme ammette un buon ordinamento [@zermelo1904]. Ciò significa che i suoi elementi possono essere disposti in modo che ogni sottoinsieme non vuoto abbia un elemento minimo, come in $\mathbb{N}$. L'assioma fu dibattuto per anni, poiché afferma l'esistenza di una funzione senza fornirne una regola. Il lavoro di Gödel del 1938 mostrò che non si può confutare a partire dagli altri assiomi, e quello di Cohen del 1963 mostrò che non si può dimostrare a partire da essi. Con l'assioma della scelta si può dimostrare che due insiemi qualsiasi possono essere confrontati: per tutti gli insiemi $A$ e $B$, $A \preceq B$ oppure $B \preceq A$. Nel 1915 Friedrich Hartogs dimostrò il viceversa: se due insiemi qualsiasi possono essere confrontati, allora vale l'assioma della scelta. Quindi «le grandezze si confrontano sempre» è un'altra forma dell'assioma.
:::

La matematica odierna usa liberamente l'assioma della scelta, così come questo libro e Mathlib di Lean. Lean lo chiama `Classical.choice`. Alcuni risultati, come il teorema di Cantor e il teorema di Schröder-Bernstein, non richiedono la scelta, ed è buona pratica notare quando una dimostrazione effettua infinite scelte senza una regola. L'assioma ha anche conseguenze strane. Per esempio, permette di tagliare una palla in cinque pezzi e ricomporli, per rotazioni e traslazioni, in due palle della stessa grandezza della prima. È il paradosso di Banach-Tarski, e i pezzi sono insiemi privi di volume. F3 dimostra l'equivalenza dell'assioma della scelta con il teorema del buon ordinamento e con il lemma di Zorn.

::: pitfall pit:card-ch-open
L'ipotesi del continuo non è un problema aperto nel senso usuale, in attesa di una dimostrazione ingegnosa. Si sa che gli assiomi usuali non possono né dimostrarla né confutarla. Una presunta dimostrazione a partire da questi assiomi contiene un errore.
:::

::: check chk:card-ch
1. Quali due grandezze riguarda l'ipotesi del continuo?
2. Quale risultato di questo capitolo ha usato una forma debole dell'assioma della scelta, e quale non ne ha bisogno?
:::
