---
title: Riepilogo
source: content/S22-statistics/11-mistakes/summary.md
source_hash: "bfaa356b"
translator: agent
reviewed_by: ""
---

1. Un asse troncato rappresenta il valore $v$ come lunghezza $v - c$ e, per $0 < c < a < b$, il rapporto disegnato $\frac{b - c}{a - c}$ è maggiore di $\frac{b}{a}$ (@prop:mis-truncated). Un'immagine ingrandita di $k$ in ogni direzione ha un'area $k^2$ volte più grande (@prop:mis-area).
2. Un tasso complessivo è una media ponderata dei tassi dei gruppi, con le quote dei gruppi come pesi (@prop:mis-rate-weights). Pesi diversi possono invertire un confronto che vale in ogni gruppo; pesi uguali non possono (@prop:mis-equal-weights).
3. A Berkeley nel 1973 gli uomini avevano il tasso di ammissione complessivo più alto, ma con pesi uguali il tasso delle donne era almeno altrettanto alto (@ex:mis-standard).
4. Un ordine temporale non dimostra una causa. Un gruppo scelto per un valore estremo si avvicina alla media quando si misura di nuovo (@prop:mis-regression), quindi solo un gruppo di controllo randomizzato può mostrare l'effetto di un'azione su di esso.
5. Un valore p non è la probabilità che $H_0$ sia vera. La frazione di risultati significativi che provengono da un'$H_0$ vera è $\frac{(1 - f)\alpha}{(1 - f)\alpha + f w}$ (@prop:mis-false-share).
6. Se ciascuna di $k$ ipotesi si verifica al livello $\frac{\alpha}{k}$, la probabilità che almeno un risultato significativo sia falso è al massimo $\alpha$ (@prop:mis-bonferroni).
7. Un passaggio da $p_1\%$ a $p_2\%$ corrisponde a $p_2 - p_1$ punti percentuali. Variazioni percentuali successive si moltiplicano (@prop:mis-successive) e un aumento seguito da una diminuzione della stessa percentuale $p$ lascia $1 - p^2$ (@cor:mis-up-down).
