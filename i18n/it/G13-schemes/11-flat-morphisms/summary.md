---
title: Riepilogo
source: content/G13-schemes/11-flat-morphisms/summary.md
source_hash: "a44deaeb"
translator: agent
reviewed_by: ""
---

- Un morfismo è piatto se tutti i suoi anelli locali sono piatti sugli anelli locali della base. I morfismi piatti sono stabili per composizione e per cambio di base (@prop:flm-permanence).
- Su una curva regolare uno schema localmente noetheriano è piatto esattamente quando tutti i primi associati dei suoi aperti affini stanno sopra il punto generico. Quindi nessuna componente e nessun punto incorporato sta in una fibra (@prop:flm-curve).
- Per un morfismo piatto $\dim\mathcal{O}_{X,x} = \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x}$ (@thm:flm-dimension). Per schemi irriducibili su un campo tutte le fibre non vuote hanno dimensione $\dim X - \dim S$ (@cor:flm-equal-dimension).
- Un morfismo di tipo finito verso uno schema noetheriano integro è piatto su un aperto non vuoto (@cor:flm-generic-flat).
- Un morfismo piatto localmente di tipo finito su uno schema localmente noetheriano è aperto (@thm:flm-open).
- Liscio significa piatto con fibre lisce (@thm:flm-smooth).
- Su una curva una famiglia piatta su $C \setminus \{o\}$ ha esattamente un'estensione piatta, la sua chiusura. La fibra sopra $o$ è il limite piatto (@thm:flm-limit). Può avere punti incorporati, come per le cubiche torte (@ex:flm-cubic).
- Il polinomio di Hilbert è costante in una famiglia piatta proiettiva su una base connessa (@thm:flm-hilbert), e abbiamo dimostrato questo per i limiti (@prop:flm-limit-hilbert).
- Se $A \to B$ è un morfismo fedelmente piatto, allora il complesso di Amitsur è esatto e un modulo su $A$ è un modulo su $B$ con un dato di discesa (@thm:flm-descent).
- Per un'estensione di Galois finita un dato di discesa è un'azione semilineare, e i vettori invariati danno lo spazio su $K$ (@thm:flm-galois). La retta proiettiva su $\mathbb{R}$ ha un'altra forma, una conica senza punti reali (@ex:flm-conic).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $Z^\ast$ | la parte di una famiglia su $C \setminus \{o\}$ | @sec:flm-limits |
| $Z_o$ | il limite piatto in $o$ | @sec:flm-limits |
| $(I : \pi^\infty)$ | la saturazione di $I$ nel parametro $\pi$ | @sec:flm-limits |
| $P_Z$ | il polinomio di Hilbert di $Z \subseteq \mathbb{P}^n_K$ | @sec:flm-hilbert |
| $B^{\otimes n}$ | il prodotto tensoriale $B \otimes_A \dots \otimes_A B$ con $n$ fattori | @sec:flm-descent |
| $e_i$ | l'applicazione che inserisce un $1$ dopo $i$ fattori di $B$ | @sec:flm-descent |
| $\varphi_{12}$, $\varphi_{23}$, $\varphi_{13}$ | le tre pullback di $\varphi$ a $B^{\otimes 3}$ | @sec:flm-descent |
| $V^G$ | i vettori fissi da $G$ | @sec:flm-galois |
| $\rho_s$ | l'azione di $s \in G$ su $Y_L$ | @sec:flm-galois |
