---
title: Note
source: content/N3-real-analysis/06-connectedness/notes.md
source_hash: "240d1ed2"
translator: agent
reviewed_by: ""
---

## Storia

Il teorema dei valori intermedi è più antico della nozione di insieme connesso. Bernard Bolzano lo dimostrò nel 1817 senza ricorrere alla geometria [@russ1980; @oconnor2005b], e N1 racconta quella storia. La proprietà dell'intervallo alla base della sua dimostrazione attese quasi un altro secolo prima di assumere la forma attuale.

Georg Cantor diede la prima definizione nel 1883, nella quinta parte della sua serie sugli insiemi di punti [@cantor1883]. Chiamò connesso un insieme di punti quando due suoi punti qualsiasi sono uniti, per ogni $\varepsilon > 0$, da un numero finito di punti dell'insieme con passi minori di $\varepsilon$. Sono le ε-catene della @sec:mcon-components. Cantor chiamò poi un continuo un insieme perfetto connesso in questo senso. Con la sua definizione $\mathbb{Q}$ è connesso, e l'@exr:mcon-epsilon-chains mostra che la sua definizione coincide con quella attuale solo per gli insiemi compatti.

Camille Jordan e Arthur Schoenflies lavorarono con insiemi chiusi e limitati del piano, dove la definizione a catene funziona bene [@wilder1978]. Per gli insiemi non chiusi non va più bene, e la definizione attuale apparve tra il 1905 e il 1914. N. J. Lennes la annunciò nel 1905 e la pubblicò nel 1911 [@lennes1911]: un insieme è connesso quando non è l'unione di due insiemi non vuoti dei quali nessuno contiene un punto di accumulazione dell'altro. Frigyes Riesz diede una definizione analoga, e Felix Hausdorff inserì la definizione nel suo libro del 1914 [@hausdorff1914]. Hausdorff definì inoltre le componenti di un insieme come i suoi sottoinsiemi connessi massimali. Raymond Wilder ricostruì questa storia in un breve articolo [@wilder1978].

Gli insiemi connessi divennero un argomento a sé con il lungo articolo di Bronisław Knaster e Kazimierz Kuratowski del 1921 [@knasterkuratowski1921]. L'articolo studia le componenti e i punti di taglio, e fornisce un insieme connesso del piano che diventa totalmente disconnesso quando si rimuove un punto. Wacław Sierpiński dimostrò nel 1918 che un continuo non è l'unione di una quantità numerabile di insiemi chiusi non vuoti a due a due disgiunti, quando ce ne sono almeno due [@sierpinski1918]. L'@exr:mcon-sierpinski dimostra questo fatto per $[0, 1]$.

## Dove porta

Il Capitolo 8 dimostra i teoremi del punto fisso per le contrazioni e li confronta con il punto fisso dell'@ex:mcon-fixed-point, che non richiede alcuna contrazione. Nel Capitolo 11 la disuguaglianza del valor medio per applicazioni tra spazi normati funziona sugli insiemi che contengono il segmento tra due loro punti qualsiasi. Sugli insiemi aperti connessi essa mostra che un'applicazione con derivata nulla è costante, come nell'@exr:mcon-discrete-values. Nell'analisi complessa, in N5, un dominio è un insieme aperto e connesso del piano. Lì i cammini del @thm:mcon-open-path-connected trasportano gli integrali, e la connessione fa sì che una funzione olomorfa che si annulla su un piccolo disco si annulli ovunque. Il volume G1 definisce la connessione e le componenti per cammini degli spazi topologici, e usa il gruppo fondamentale per distinguere spazi che i punti di taglio non possono distinguere, come $\mathbb{R}^2$ e $\mathbb{R}^3$.

## Altri libri

[@rudin1976, Capitolo 2] definisce gli insiemi connessi tramite insiemi separati, come fece Lennes, e dimostra che i sottoinsiemi connessi di $\mathbb{R}$ sono gli intervalli. [@pugh2015, Capitolo 2] tratta la connessione e la connessione per cammini, con molte figure. [@tao2016b, Capitolo 2] tratta gli spazi metrici connessi, con il teorema dei valori intermedi come corollario. [@searcoid2006] tratta la connessione negli spazi metrici, con molti esempi. [@munkres2000, Capitolo 3] tratta spazi connessi e connessi per cammini nella topologia generale, con componenti, componenti per cammini e connessione locale. Mathlib chiama un insieme preconnesso quando non ammette separazione (`IsPreconnected`), e connesso quando inoltre non è vuoto (`IsConnected`). Gli intervalli sono i sottoinsiemi preconnessi di $\mathbb{R}$ per `isPreconnected_iff_ordConnected`, e il teorema dei valori intermedi è `IsPreconnected.intermediate_value`. Immagini e chiusure sono `IsPreconnected.image` e `IsConnected.closure`. La componente di un punto è `connectedComponent`, e uno spazio totalmente disconnesso è `TotallyDisconnectedSpace`. I cammini sono `Path`, gli insiemi connessi per cammini sono `IsPathConnected`, e `IsPathConnected.isConnected` e `IsOpen.isConnected_iff_isPathConnected` sono il @thm:mcon-path-connected e il @thm:mcon-open-path-connected [@mathlib2026].
