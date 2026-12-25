---
title: Riepilogo
source: content/F3-set-theory/04-transfinite-recursion/summary.md
source_hash: "f80bb0a9"
translator: agent
reviewed_by: ""
---

- L'induzione transfinita dimostra un enunciato per ogni punto di un buon ordinamento, e per ogni ordinale, con un singolo passo: se vale sotto $\alpha$, allora vale in $\alpha$ (@thm:tfr-induction). Il passo si divide nei casi $0$, successore e limite (@prop:tfr-induction-three). Il caso limite serve per passare ad $\omega$.
- Una relazione è ben fondata quando ogni sottoinsieme non vuoto ha un elemento minimale (@def:tfr-well-founded). L'induzione funziona su ogni relazione ben fondata (@prop:tfr-well-founded-induction). L'appartenenza è ben fondata su ogni insieme per l'assioma di fondazione, e ogni classe non vuota ha un elemento $\in$-minimale (@prop:tfr-epsilon-well-founded).
- Il rango di un punto di una relazione ben fondata finita è la lunghezza della catena discendente più lunga che parte da lì. L'@alg:tfr-rank lo calcola per ricorsione e individua i cicli.
- Una funzione di classe è data da una formula (@def:tfr-class-function). Per ogni funzione di classe $G$ esiste esattamente una funzione di classe $F$ sugli ordinali tale che $F(\alpha) = G(F \restriction \alpha)$ (@thm:tfr-recursion, @prop:tfr-recursion-unique). La dimostrazione incolla le approssimazioni e usa il rimpiazzamento per raccoglierle in un limite. Lo stesso vale su una relazione ben fondata (@thm:tfr-recursion-wf).
- La ricorsione con tre casi assegna $F(0)$, $F(\alpha + 1)$ da $F(\alpha)$ e $F(\lambda)$ dai valori precedenti (@prop:tfr-three-cases). Esempi sono le iterate di una funzione, la somma $\alpha + \beta$ con $1 + \omega = \omega \ne \omega + 1$ e gli stadi $V_\alpha$.
- Una funzione normale è strettamente crescente e continua nei limiti (@def:tfr-normal). Vale $f(\alpha) \ge \alpha$, e $\sup_n f^n(\alpha)$ è il suo minimo punto fisso maggiore o uguale ad $\alpha$ (@thm:tfr-fixed-point). Il minimo punto fisso di $\alpha \mapsto \omega + \alpha$ è $\omega^2$.
- Una relazione estensionale ben fondata su un insieme è isomorfa a $\in$ su esattamente un insieme transitivo, tramite il collasso $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$ (@def:tfr-extensional, @thm:tfr-mostowski). Il collasso di un buon ordinamento è il suo tipo d'ordine. L'@alg:tfr-collapse calcola il collasso di una relazione finita come codici di Ackermann.
- In Mathlib, `WellFounded.fix` è la ricorsione su una relazione ben fondata, `Ordinal.limitRecOn` è la ricorsione con tre casi, `Order.IsNormal` è una funzione normale e `Ordinal.nfp` è il punto fisso successivo. Mathlib non ha il collasso di Mostowski.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{pred}_{R}(x)$ | l'insieme dei predecessori di $x$ rispetto a una relazione $R$ | @sec:tfr-well-founded |
| $\operatorname{rk}_{R}(x)$ | il rango di $x$ in una relazione ben fondata $R$ | @sec:tfr-well-founded |
| $\pi$ | il collasso di Mostowski di una relazione estensionale ben fondata | @sec:tfr-mostowski |
