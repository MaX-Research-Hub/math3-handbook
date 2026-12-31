---
title: Riepilogo
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/summary.md
source_hash: "4cc74a36"
translator: agent
reviewed_by: ""
---

- Un problema su persone, voli o commissioni diventa un problema sui grafi dopo una scelta di vertici e archi. Il lemma delle strette di mano rende la somma dei gradi pari, quindi, tra nove persone, non è possibile che ognuna ne conosca esattamente tre (@ex:ogr-nine-people). I quattro cavalli si muovono su un ciclo di otto caselle, quindi mantengono il loro ordine e hanno bisogno di 16 mosse (@ex:ogr-knights). Un grado minimo di almeno $(n - 1)/2$ mette due vertici qualsiasi a distanza al più 2 (@prop:ogr-close).
- Ogni torneo ha un cammino attraverso tutti i suoi giocatori (@thm:ogr-redei). L'inserimento con una ricerca per bisezione costruisce il cammino con circa $n \log_2 n$ partite (@alg:ogr-insertion). Un giocatore con il punteggio massimo $s(v)$ raggiunge ogni altro giocatore in al più due passi, quindi è un re (@prop:ogr-king).
- Un grafo senza triangoli ha al più $n^2/4$ archi, per induzione sui due estremi di un arco (@prop:ogr-triangle). Un grafo con $m$ archi ha almeno $m (4m - n^2)/(3n)$ triangoli, contando i vicini comuni agli estremi di ogni arco (@prop:ogr-many-triangles).
- Una passeggiata lungo archi non usati assegna a ogni vertice due etichette consecutive, e risolve il problema dell'IMO 1991 (@prop:ogr-imo1991). I vertici di ogni grafo si dividono in due insiemi con tutti i gradi pari all'interno di ciascuno, togliendo un vertice di grado dispari e scambiando archi e non archi tra i suoi vicini (@thm:ogr-gallai-even).
- Se i gradi in una parte di un multigrafo bipartito sono almeno $d$ e nell'altra sono al più $d$, un accoppiamento copre la prima parte (@lem:ogr-degree-hall). Questo decide il gioco delle cinque carte: una strategia esiste esattamente per i mazzi di al più 124 carte (@prop:ogr-card-trick). Un multigrafo bipartito si scompone in $\Delta(G)$ accoppiamenti, e questo dà orari con il minor numero di fasce (@prop:ogr-timetable).
- Tra diciassette persone e con tre argomenti, tre persone si scrivono dello stesso argomento (@prop:ogr-scientists). Gli angoli misti contano i triangoli monocromatici: ce ne sono almeno $\binom{n}{3} - \frac{n}{2} \lfloor (n - 1)^2/4 \rfloor$ (@prop:ogr-goodman). Nell'IMO 1992, 33 segmenti colorati tra nove punti impongono un triangolo di un solo colore, mentre 32 no (@prop:ogr-imo1992).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $s(v)$ | il punteggio di un giocatore $v$ di un torneo, il numero di giocatori che $v$ batte | @sec:ogr-tournaments |
