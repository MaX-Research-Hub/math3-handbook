---
title: Riepilogo
source: content/G9-differential-topology/11-immersions-h-principle/summary.md
source_hash: "deac534c"
translator: agent
reviewed_by: ""
---

- Un'omotopia regolare è un'omotopia liscia attraverso immersioni. Un'immersione formale è un'applicazione insieme ad applicazioni lineari iniettive sugli spazi tangenti, che non sono per forza i suoi differenziali (@def:hpri-regular-homotopy, @def:hpri-formal-immersion).
- Due curve chiuse regolari nel piano sono regolarmente omotope se e solo se hanno lo stesso numero di rotazione (@thm:hpri-whitney-graustein). In $\mathbb{R}^n$ con $n \geq 3$ tutte sono regolarmente omotope (@prop:hpri-space-curves per $n = 3$, @exr:hpri-space-classes per ogni $n$).
- Una relazione del primo ordine è un insieme di getti. Soddisfa l'h-principio se ogni soluzione formale può essere deformata in una soluzione (@def:hpri-relation, @def:hpri-h-principle).
- Se $g$ sta nell'interno dell'inviluppo convesso di un aperto connesso, allora è la media di un laccio liscio nell'insieme. I lacci possono dipendere in modo liscio dai parametri e restare costanti dove il punto iniziale è $g$ (@lem:hpri-loop).
- Una corrugazione modifica un'applicazione di $O(1/N)$. La derivata in una direzione diventa il valore di un laccio, e le altre derivate cambiano di $O(1/N)$ (@prop:hpri-corrugation).
- Una relazione aperta e ampia soddisfa l'h-principio, vicino all'applicazione di partenza, con parametri e con valori fissi vicino a un insieme chiuso (@def:hpri-ample, @thm:hpri-ample).
- Per $m < n$ le immersioni di $M$ in $N$ sono classificate a meno di omotopia regolare dalle classi di omotopia di omomorfismi di fibrati iniettivi (@prop:hpri-immersions-ample, @thm:hpri-smale-hirsch).
- Tutte le immersioni di $S^2$ in $\mathbb{R}^3$ sono regolarmente omotope, quindi la sfera si può girare al rovescio (@cor:hpri-smale-sphere, @thm:hpri-eversion). La sfera $S^n$ in $\mathbb{R}^{n+1}$ si può girare al rovescio solo per $n = 0, 2, 6$ (@thm:hpri-which-spheres).
- Su varietà aperte l'h-principio vale anche senza relazione ampia, per molte relazioni (@thm:hpri-open-manifolds). Anche gli embedding isometrici di classe $C^1$ sono flessibili (@thm:hpri-nash-kuiper).
- Esiste un'eversione esplicita con formule, e l'aritmetica degli intervalli dimostra che una famiglia non ha pieghe (@prop:hpri-explicit, @lem:hpri-clear, @alg:hpri-crease-test).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{tn}(c)$ | il numero di rotazione della curva chiusa regolare $c$ | @sec:hpri-regular |
| $\mathcal{R}$ | una relazione del primo ordine, un sottoinsieme della varietà dei 1-getti | @sec:hpri-relations |
| $\operatorname{conv} S$ | l'inviluppo convesso dell'insieme $S$ | @sec:hpri-loops |
| $\overline{\gamma}$ | la media del laccio $\gamma$ su un periodo | @sec:hpri-loops |
