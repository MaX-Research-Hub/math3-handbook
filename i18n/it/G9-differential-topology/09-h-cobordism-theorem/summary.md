---
title: Riepilogo
source: content/G9-differential-topology/09-h-cobordism-theorem/summary.md
source_hash: "cbd652f8"
translator: agent
reviewed_by: ""
---

- Un h-cobordismo è una varietà compatta $W$ con $\partial W = V \sqcup V'$ tale che tutte e due le inclusioni sono equivalenze omotopiche (@def:hcob-h-cobordism). Per $W$, $V$ e $V'$ semplicemente connessi, la condizione $H_*(W, V) = 0$ è sufficiente (@prop:hcob-homology-form).
- Teorema dell'h-cobordismo: se inoltre $\dim W \geq 6$, allora $W$ è diffeomorfa a $V \times [0, 1]$ (@thm:hcob-h-cobordism).
- Un $\lambda$-manico e un $(\lambda+1)$-manico si cancellano se la sfera di attaccamento del secondo incontra la sfera di cintura del primo in un punto, in modo trasversale. Il framing non conta (@thm:hcob-first-cancellation, @cor:hcob-remove-pair).
- Due punti di intersezione con segni opposti scompaiono se esiste un disco di Whitney tra loro. Il disco esiste in dimensione almeno $5$ se un laccio è contraibile, e i segni danno il riferimento su di esso (@lem:hcob-disc-exists, @lem:hcob-frame, @thm:hcob-whitney-trick).
- Quindi un numero di intersezione $\pm 1$ è sufficiente per una cancellazione se $2 \leq \lambda \leq n - 4$, $n \geq 6$ e $V$ è semplicemente connessa (@thm:hcob-second-cancellation).
- In una $W$ semplicemente connessa di dimensione almeno $5$ possiamo scambiare ogni 1-manico con un 3-manico (@prop:hcob-index-0-1). Il motivo è che le circonferenze omotope sono isotope in dimensione almeno $4$ (@lem:hcob-circles).
- Gli scorrimenti e i cambi di orientazione realizzano ogni matrice intera con determinante $\pm 1$ come cambio di base (@lem:hcob-elementary, @thm:hcob-basis).
- Una varietà compatta di dimensione $n \geq 6$ con l'omologia di un punto è un disco se la varietà e il suo bordo sono semplicemente connessi (@thm:hcob-disc).
- Una sfera di omotopia di dimensione $n \geq 6$ è formata da due dischi con un'applicazione di incollaggio, un diffeomorfismo di $S^{n-1}$. Quindi è omeomorfa a $S^n$, ma non sempre vi è diffeomorfa (@thm:hcob-poincare).
- Le varietà chiuse semplicemente connesse di dimensione almeno $5$ sono h-cobordanti esattamente quando sono diffeomorfe (@cor:hcob-diffeomorphic).
- Con altri gruppi fondamentali, la torsione in $\operatorname{Wh}(\pi)$ è l'ostruzione (@thm:hcob-s-cobordism). Per $\dim W = 5$ il teorema vale per omeomorfismi e non vale per diffeomorfismi (@thm:hcob-freedman-donaldson).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V \sqcup V'$ | il bordo inferiore e il bordo superiore di un cobordismo $W$ | @sec:hcob-statement |
| $C$, $C'$ | i due archi da $p$ a $q$ che delimitano un disco di Whitney | @sec:hcob-whitney |
| $D^n \cup_\varphi D^n$ | due dischi incollati con un diffeomorfismo del bordo | @sec:hcob-spheres |
| $\mathbb{Z}[\pi]$ | l'anello di gruppo del gruppo fondamentale | @sec:hcob-limits |
| $\operatorname{Wh}(\pi)$ | il gruppo di Whitehead del gruppo fondamentale | @sec:hcob-limits |
| $\tau(W, V)$ | la torsione di un h-cobordismo | @sec:hcob-limits |
