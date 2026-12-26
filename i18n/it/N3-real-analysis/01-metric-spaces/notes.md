---
title: Note
source: content/N3-real-analysis/01-metric-spaces/notes.md
source_hash: "099415e4"
translator: agent
reviewed_by: ""
---

## Storia

Le distanze su insiemi astratti nascono dal calcolo delle funzioni. Nella sua tesi del 1906, Maurice Fréchet studiò limiti e continuità per insiemi i cui punti sono funzioni o curve [@frechet1906]. Assegnò a ogni coppia di punti un numero $(x, y)$, l'écart, e chiese solo le tre regole della @def:ms-metric-space. Li chiamò classi (E) e dimostrò che gran parte dell'analisi sulla retta vale anche lì. Felix Hausdorff diede loro il nome di spazi metrici nel suo libro del 1914 sulla teoria degli insiemi [@hausdorff1914]. Il libro definiva anche gli spazi topologici, che G1 studia, e fece degli spazi metrici un oggetto di uso comune.

Le distanze tra parole nascono dall'ingegneria. Nel 1950 Richard Hamming, presso i Bell Telephone Laboratories, pubblicò codici che correggono un errore e non lo rilevano soltanto [@hamming1950]. L'articolo misura la distanza tra due parole come numero di posizioni in cui differiscono, usa la disuguaglianza triangolare come nella @prop:ms-code-corrects e conta palle disgiunte come nel @thm:ms-packing-bound. Vladimir Levenshtein studiò nel 1965 codici binari che correggono cancellazioni e inserimenti di bit, e usò come distanza il numero minimo di tali modifiche [@levenshtein1966]. La tabella dell'@alg:ms-edit-distance fu trovata da diversi gruppi intorno al 1970, in lavori sul linguaggio parlato e sulle proteine. Robert Wagner e Michael Fischer ne diedero l'enunciato per la distanza di modifica tra stringhe nel 1974 [@wagner1974].

I numeri $p$-adici sono venuti prima degli spazi metrici. Kurt Hensel scrisse nel 1897 che un numero razionale può essere sviluppato in potenze di un primo $p$, nel modo in cui una funzione si sviluppa in una serie di potenze vicino a un punto [@hensel1897]. In questa prospettiva la serie $1 + 2 + 4 + \cdots$ dell'@ex:ms-2-adic-series converge, e la distanza $p$-adica misura quanto due sviluppi sono vicini. Alexander Ostrowski dimostrò nel 1916 che il valore assoluto usuale e quelli $p$-adici sono, a meno di una potenza, gli unici valori assoluti su $\mathbb{Q}$ [@ostrowski1916]; l'@exr:ms-ostrowski segue la sua dimostrazione. Kazimierz Kuratowski mostrò nel 1935 che ogni spazio metrico si inserisce per isometria in uno spazio di funzioni limitate [@kuratowski1935], il risultato dell'@exr:ms-kuratowski.

## Dove porta

Il Capitolo 2 usa le palle della @sec:ms-balls per definire insiemi aperti, insiemi chiusi e limiti in ogni spazio metrico, e la @sec:ms-isometries ci torna: metriche confrontabili a meno di fattori hanno gli stessi insiemi aperti. Il Capitolo 3 si chiede quali spazi di questo capitolo siano completi, e ricostruisce i numeri reali come completamento di $\mathbb{Q}$ con la distanza usuale. La stessa costruzione con la distanza $p$-adica dà il campo $\mathbb{Q}_p$ dei numeri $p$-adici. Il Capitolo 3 dimostra anche che $B(X)$ è completo, e il Capitolo 7 studia il suo sottospazio $C(K)$ delle funzioni continue, dove la distanza uniforme trasforma la convergenza uniforme in convergenza in uno spazio metrico. La distanza da un insieme ritorna nel Capitolo 5, dove costruisce funzioni continue che separano due insiemi chiusi. Gli spazi $\ell^p$ e la distanza $L^1$ conducono all'integrale di Lebesgue del Capitolo 13, e a N7 sull'analisi funzionale. Le distanze di Hamming e di modifica appartengono alla teoria dei codici e allo studio degli algoritmi sulle stringhe.

## Altri libri

[@rudin1976, Capitolo 2] definisce gli spazi metrici in poche righe e passa subito agli insiemi aperti e alla compattezza. [@pugh2015, Capitolo 2] ha molte figure ed esempi di spazi metrici, e buoni esercizi. [@tao2016b, Capitolo 1] dimostra ogni passaggio con cura, e la metrica discreta è tra i suoi primi esempi. [@searcoid2006] è un libro intero sugli spazi metrici, con molti esempi. [@gouvea1997, Capitoli 2 e 3] introduce i numeri $p$-adici per lettori che conoscono un po' di analisi, e dimostra il teorema di Ostrowski. Mathlib enuncia i risultati di questo capitolo per un tipo con la classe `MetricSpace`, con `Metric.ball`, `Metric.diam`, `Metric.infDist`, `Isometry`, `hammingDist` e `padicNorm` [@mathlib2026].
