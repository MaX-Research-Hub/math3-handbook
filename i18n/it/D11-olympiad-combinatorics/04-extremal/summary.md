---
title: Riepilogo
source: content/D11-olympiad-combinatorics/04-extremal/summary.md
source_hash: "3b6ad21e"
translator: agent
reviewed_by: ""
---

- Il [[extremal-principle|principio dell'estremo]] ha tre passi: scegliere una quantità, verificare che esista un oggetto che la rende massima o minima, e dimostrare che tale oggetto ha la proprietà che desideriamo (@def:xtr-extremal-principle). Un insieme finito non vuoto di numeri reali ha sempre un elemento massimo e uno minimo, e un insieme non vuoto di numeri naturali ha un elemento minimo. Un insieme infinito di numeri reali può non avere né l'uno né l'altro.
- Un estremo di un cammino di lunghezza massima ha tutti i suoi vicini sul cammino (@lem:xtr-end). Quindi un grafo con $\delta(G) = d \ge 2$ ha un ciclo di lunghezza almeno $d + 1$ (@prop:xtr-long-cycle).
- Una coppia di punti più vicini dà un'induzione per la battaglia di torte (@ex:xtr-pie). Un punto e una retta alla distanza minima $d(P, \ell)$ danno la dimostrazione di Kelly del teorema di Sylvester-Gallai: un numero finito di punti, non tutti su una retta, ha una retta ordinaria (@thm:xtr-sylvester-gallai).
- Un controesempio minimo non può esistere quando darebbe luogo a uno più piccolo. Trasformata in una regola da ripetere, è la discesa infinita. Nell'IMO 1988, Problema 6, il salto $(a, b) \mapsto (kb - a, b)$ abbassa $a + b$ finché non si raggiunge una coppia con uno 0, quindi $k$ è un quadrato (@prop:xtr-imo1988).
- Una disposizione che rende una quantità minima non ha difetti se ogni riparazione di un difetto abbassa la quantità. Una somma di prodotti è minima quando i due elenchi sono in ordine opposto (@ex:xtr-rearrange). Un accoppiamento di lunghezza totale minima non ha incroci (@prop:xtr-noncrossing), e il processo che elimina gli incroci si ferma perché la lunghezza è un monovariante.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $d(P, \ell)$ | la distanza da un punto $P$ a una retta, la distanza minima da $P$ a un punto della retta | @sec:xtr-geometry |
