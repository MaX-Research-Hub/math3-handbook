---
title: Riepilogo
source: content/N9-partial-differential-equations/05-heat-equation/summary.md
source_hash: "5d09b15f"
translator: agent
reviewed_by: ""
---

- Se $u(x, t)$ risolve $u_t = \Delta u$, allora lo risolve anche $u(\lambda x, \lambda^2 t)$. Il nucleo del calore $K_t$ è la soluzione di similitudine con integrale $1$ (@def:pht-similarity, @prop:pht-kernel).
- Per dati con $|g| \le Ae^{a|x|^2}$ la funzione $K_t * g$ è una soluzione liscia per $0 < t < \frac{1}{4a}$, e per ogni $t > 0$ se $g$ è limitata. Tende a $g$ localmente uniformemente se $g$ è continua (@thm:pht-cauchy).
- Un dato iniziale pari a $0$ fuori da un insieme limitato agisce subito ovunque, ma il suo effetto è minuscolo a distanze molto maggiori di $\sqrt t$ (@def:pht-infinite-speed). Per dati integrabili alla fine conta solo la quantità totale (@prop:pht-decay).
- Una sorgente $f$ aggiunge l'integrale su $s$ delle soluzioni che partono da $f(\cdot, s)$ al tempo $s$. Questa è una soluzione se $f$ e le sue derivate prime in $x$ sono continue e limitate (@thm:pht-duhamel).
- Su una semiretta si usa il prolungamento dispari o quello pari. Una parete a temperatura fissa dà $\operatorname{erf}\big( \frac{x}{\sqrt{4kt}} \big)$ (@prop:pht-half-line), e una temperatura periodica della superficie dà un'onda smorzata che arriva in ritardo (@prop:pht-cellar).
- Su un insieme limitato il valore massimo di una soluzione si trova sul bordo parabolico (@thm:pht-maximum). Quindi le soluzioni sono uniche e si possono confrontare (@cor:pht-uniqueness-bounded).
- Su $\mathbb{R}^n$ vale lo stesso per funzioni con $u \le Ae^{a|x|^2}$ (@thm:pht-growth). Nella classe delle soluzioni con una maggiorazione di questo tipo per $|u|$, il problema di Cauchy è ben posto (@cor:pht-well-posed). Senza questa condizione ha infinite soluzioni (@thm:pht-tychonoff).
- Ogni soluzione è liscia in $(x, t)$ e analitica in $x$ all'interno (@prop:pht-interior). Quindi per la maggior parte dei dati non c'è nessuna soluzione all'indietro nel tempo.
- Lo schema esplicito è stabile per $\tau \le \frac{h^2}{2}$ in dimensione $1$ (@prop:pht-explicit), mentre lo schema implicito lo è per ogni $\tau$ (@prop:pht-implicit). Per soluzioni lisce entrambi hanno un errore dell'ordine di $\tau + h^2$ nella norma del massimo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $K_t$ | il nucleo del calore su $\mathbb{R}^n$ al tempo $t$ | @sec:pht-opening |
| $T_a$ | il tempo $1/(4a)$ fino al quale i dati con costante di crescita $a$ hanno una soluzione | @sec:pht-cauchy |
| $\operatorname{erf}$ | la funzione errore | @sec:pht-cauchy |
| $U_T$ | il cilindro spazio-temporale $U \times (0, T]$ | @sec:pht-maximum |
| $\Gamma_T$ | il bordo parabolico del cilindro | @sec:pht-maximum |
| $\Phi_S$ | la funzione di confronto che diventa infinita al tempo $S$ | @sec:pht-growth |
| $\mathcal{E}_T$ | le soluzioni su $[0, T]$ con una maggiorazione della forma $B e^{b \lvert x \rvert^2}$ | @sec:pht-growth |
| $\varphi$ | la funzione piatta $\exp(-1/t^2)$ per $t > 0$ e $0$ per $t \le 0$ | @sec:pht-tychonoff |
| $\lambda$ | il rapporto tra il passo di tempo e il quadrato del passo nello spazio | @sec:pht-schemes |
| $U_j^k$ | il valore che lo schema calcola in $x = jh$ al tempo $k$ volte il passo di tempo | @sec:pht-schemes |
