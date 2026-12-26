---
title: Note
source: content/G1-topology/09-tychonoff/notes.md
source_hash: "c67aee7d"
translator: agent
reviewed_by: ""
---

## Storia

Andrej Tychonoff dimostrò nel 1930 che un prodotto di un numero qualsiasi di copie dell'intervallo $[0, 1]$ è compatto, e lo usò per immergere gli spazi completamente regolari negli spazi compatti [@tychonoff1930]. In un breve articolo del 1935 su uno spazio di funzioni enunciò il teorema per prodotti di spazi compatti arbitrari, osservando che la dimostrazione del 1930 vale senza modifiche [@tychonoff1935]. Eduard Čech diede la prima dimostrazione dettagliata del teorema generale nel 1937, nell'articolo che costruì anche la compattificazione $\beta X$ come chiusura in un cubo [@cech1937]. Marshall Stone trovò lo stesso spazio nello stesso anno con le algebre di Boole, e per uno spazio discreto è lo spazio degli ultrafiltri del @thm:tych-beta-n [@stone1937].

La dimostrazione della Sezione 2, con gli ultrafiltri, risale alle note di Henri Cartan sui filtri del 1937 [@cartan1937], e Bourbaki ne fece la dimostrazione standard. James Alexander pubblicò il suo lemma sulla sottobase nel 1939 [@alexander1939]. John Kelley dimostrò nel 1950 che il teorema di Tychonoff implica l'assioma di scelta [@kelley1950], nello stesso anno del suo articolo sulle reti [@kelley1950conv]. N. G. de Bruijn e Paul Erdős dimostrarono il loro teorema sulle colorazioni nel 1951, e la compattezza dei prodotti è uno dei modi per dimostrarlo [@debruijn1951].

## Dove porta questo capitolo

Il Capitolo 10 usa il cubo di Hilbert compatto $[0, 1]^{\mathbb{N}}$ per dimostrare il teorema di metrizzazione di Urysohn. Il Capitolo 12 mostra che la topologia di convergenza puntuale su uno spazio di funzioni è una topologia prodotto, quindi vale il teorema di Tychonoff. In N7, il teorema di Banach-Alaoglu colloca la palla unitaria di uno spazio duale in un prodotto di intervalli e ricava la sua compattezza debole\* dal @thm:tych-tychonoff. Lo spazio $\beta \mathbb{N}$ porta ai limiti lungo gli ultrafiltri, che danno un limite a ogni successione limitata e una breve dimostrazione del teorema di Hindman in combinatoria. I cubi di Cantor $\{ 0, 1 \}^J$ sono gli spazi di Stone delle algebre di Boole libere, ed è lì che la dualità di Stone di F2 incontra questo capitolo.

## Altri libri

[@munkres2000, Capitolo 5] dimostra il teorema di Tychonoff con una famiglia massimale con la proprietà dell'intersezione finita, e costruisce la compattificazione di Stone-Čech. [@engelking1989, Sezioni 3.2 e 3.6] dimostra il teorema e tratta $\beta X$ e $\beta \mathbb{N}$ in modo completo, con la dimostrazione che $\beta \mathbb{N}$ ha $2^{\mathfrak{c}}$ punti. In Mathlib, il teorema di Tychonoff è `isCompact_univ_pi` per prodotti di insiemi compatti, e l'istanza `Pi.compactSpace` per prodotti di spazi compatti [@mathlib2026]. Anche lì la dimostrazione usa gli ultrafiltri, come nella Sezione 2. La convergenza in un prodotto è `tendsto_pi_nhds`, la compattificazione di Stone-Čech è `StoneCech` con l'applicazione `stoneCechUnit` e l'estensione `stoneCechExtend`, e il lemma di Alexander sulla sottobase è `isCompact_generateFrom`.
