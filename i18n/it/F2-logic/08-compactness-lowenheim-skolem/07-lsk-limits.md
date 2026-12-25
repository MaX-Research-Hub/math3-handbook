---
title: Ciò che la logica del primo ordine non può dire
source: content/F2-logic/08-compactness-lowenheim-skolem/07-lsk-limits.md
source_hash: "b79d03ef"
translator: agent
reviewed_by: ""
---

La compattezza e i teoremi di Löwenheim-Skolem sono fatti sulla logica del primo ordine, e le pongono dei limiti. Una proprietà delle strutture è *assiomatizzabile al primo ordine* quando esiste un insieme di enunciati i cui modelli sono esattamente le strutture con quella proprietà. Questa sezione raccoglie proprietà che non sono assiomatizzabili al primo ordine, e poi esamina una logica che può esprimerle, e il prezzo da pagare.

## Quattro proprietà

La finitezza non è assiomatizzabile al primo ordine (@prop:lsk-finite-not-axiomatizable). La dimostrazione aggiungeva gli enunciati $\lambda_n$ e usava la compattezza. Lo stesso schema funziona per gli ordini. Un ordine lineare $<$ su un insieme è un *buon ordinamento* quando ogni sottoinsieme non vuoto ha un elemento minimo. L'ordine di $\mathbb{N}$ è un buon ordinamento. L'ordine di $\mathbb{Z}$ non lo è, poiché $\mathbb{Z}$ non ha un elemento minimo.

::: proposition prop:lsk-well-order-not-axiomatizable (Il buon ordinamento non è una proprietà del primo ordine)
Sia $\mathcal{L} = \{ < \}$. Non esiste un insieme $T$ di enunciati di $\mathcal{L}$ i cui modelli siano esattamente gli insiemi ben ordinati.
:::

::: proof
Supponiamo che i modelli di $T$ siano i buon ordinamenti. Aggiungiamo nuovi simboli di costante $c_0, c_1, c_2, \dots$ e poniamo $T' = T \cup \{ c_{n + 1} < c_n : n \in \mathbb{N} \}$. Un sottoinsieme finito di $T'$ menziona $c_0, \dots, c_m$ per un certo $m$. Interpreta $c_k$ come $m - k$ in $(\mathbb{N}, <)$, un modello di $T$, per $k \leq m$, e le altre costanti come $0$. Allora $c_{k + 1} < c_k$ vale per $k < m$, quindi questa struttura è un modello del sottoinsieme finito. Per il @thm:lsk-compactness, $T'$ ha un modello $\mathfrak{A}$. Senza le costanti, $\mathfrak{A}$ è un modello di $T$, quindi è un buon ordinamento. Ma l'insieme $\{ c_n^{\mathfrak{A}} : n \in \mathbb{N} \}$ non è vuoto e non ha un elemento minimo, poiché $c_{n + 1}^{\mathfrak{A}} < c_n^{\mathfrak{A}}$ per ogni $n$. Questa è una contraddizione.
:::

I numeri naturali standard non possono essere fissati nemmeno così. Per la @prop:lsk-nonstandard-n, ogni insieme di enunciati del primo ordine che vale in $\mathfrak{N}$ vale anche in una struttura numerabile non isomorfa a $\mathfrak{N}$. Quindi nessuna teoria del primo ordine descrive $\mathfrak{N}$ a meno di isomorfismo, nemmeno la teoria di tutti gli enunciati veri. La quarta proprietà è la connettività: nel linguaggio con un solo simbolo di relazione binario per gli archi, nessun insieme di enunciati ha come modelli i grafi connessi. L'@exr:lsk-connected dimostra questo fatto, con gli enunciati che dicono «non esiste un cammino di lunghezza $n$ da $c$ a $d$». La @fig:lsk-limits raccoglie i quattro ragionamenti.

::: figure fig:lsk-limits {fig=f2-lsk-limits width=0.95}
Quattro proprietà non assiomatizzabili al primo ordine, ciascuna con i nuovi enunciati che il ragionamento per compattezza aggiunge. Ogni parte finita del nuovo insieme ha un modello con la proprietà, e un modello dell'intero insieme non ce l'ha.
:::

In ogni caso la proprietà riguarda tutti i sottoinsiemi dell'universo oppure tutte le lunghezze finite contemporaneamente. Un buon ordinamento richiede un elemento minimo in ogni sottoinsieme non vuoto. I numeri standard sono il più piccolo insieme che contiene $0$ ed è chiuso rispetto a $S$. Una formula del primo ordine quantifica solo sugli elementi, e la compattezza permette ai nuovi enunciati di spingere il modello oltre ogni limite finito.

## Logica del secondo ordine

Nella *logica del secondo ordine* esistono anche variabili $X, Y, \dots$ per relazioni sull'universo, e quantificatori su di esse. Una struttura le interpreta mediante tutte le relazioni dell'arità giusta. La logica del secondo ordine può esprimere ciascuna delle quattro proprietà. Per esempio, l'assioma di induzione di Peano,
$$ \forall X \, \bigl( (X(0) \wedge \forall x \, (X(x) \to X(S(x)))) \to \forall x \, X(x) \bigr) , $$
dice che ogni insieme che contiene $0$ ed è chiuso rispetto a $S$ è l'intero universo. Con gli assiomi che dicono che $S$ è iniettiva e che $0$ non è un valore di $S$, ogni modello di questo enunciato è isomorfo a $(\mathbb{N}, 0, S)$. La finitezza è l'enunciato che ogni funzione iniettiva dall'universo in sé stesso è suriettiva, con una variabile $F$ per una relazione binaria che è il grafico di una funzione.

Il prezzo è la compattezza. Sia $\mathrm{Fin}$ l'enunciato del secondo ordine per la finitezza. Ogni sottoinsieme finito di $\{ \mathrm{Fin} \} \cup \{ \lambda_n : n \geq 1 \}$ ha un modello, e l'intero insieme non ne ha nessuno. Quindi la compattezza non vale per la logica del secondo ordine. Allora non vale nemmeno la completezza. Supponiamo che esista un sistema di dimostrazione con derivazioni finite tale che $T \models \sigma$ comporti $T \vdash \sigma$ per enunciati del secondo ordine. La dimostrazione del @thm:lsk-compactness funzionerebbe, poiché usava solo la completezza e la finitezza delle derivazioni. Quindi non esiste un sistema di dimostrazione così. Anche il teorema di Löwenheim-Skolem discendente non vale, poiché la proprietà dell'estremo superiore di $\mathfrak{R}$ è un enunciato del secondo ordine, e l'@ex:lsk-countable-reals mostra che i suoi modelli non sono numerabili.

## Teorema di Lindström

La logica del primo ordine è un equilibrio: dice meno della logica del secondo ordine e in cambio ha la compattezza e i teoremi di Löwenheim-Skolem. Lindström ha dimostrato che l'equilibrio è esatto [@lindstrom1969]. Ha definito, in termini generali, una logica come una classe di enunciati con una relazione di soddisfazione che rispetta l'isomorfismo. Supponiamo che una logica dica tutto ciò che può dire la logica del primo ordine. Supponiamo inoltre che abbia il teorema di compattezza e il teorema di Löwenheim-Skolem discendente, nella forma che ogni enunciato con un modello infinito ha un modello numerabile. Il suo teorema dice che una logica così non può dire più della logica del primo ordine. L'enunciato esatto e una dimostrazione si trovano in [@ebbinghaus2021].

::: check chk:lsk-limits
1. Nella dimostrazione della @prop:lsk-well-order-not-axiomatizable, scrivi l'interpretazione di $c_0$, $c_1$, $c_2$ e $c_3$ per il sottoinsieme finito che menziona $c_0, \dots, c_3$.
2. La classe degli ordini lineari con un elemento minimo è assiomatizzabile al primo ordine? Dai un enunciato, oppure spiega perché no.
3. Quale passo della dimostrazione del @thm:lsk-compactness non funziona per la logica del secondo ordine?
:::
