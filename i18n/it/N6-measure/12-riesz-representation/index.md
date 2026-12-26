---
title: "Misure di Radon e teorema di rappresentazione di Riesz"
source: content/N6-measure/12-riesz-representation/index.md
source_hash: "a8b5d2d9"
translator: agent
reviewed_by: ""
---

Una misura $\mu$ su $\mathbb{R}$ che è finita sugli insiemi limitati trasforma ogni funzione continua $f$ che si annulla fuori da un insieme limitato in un numero $\int f \, d\mu$. Questa applicazione è lineare ed è $\ge 0$ sulle funzioni $f \ge 0$. In questo capitolo dimostriamo il viceversa: ogni applicazione di questo tipo viene da una e una sola misura con buone proprietà di regolarità. La dimostrazione ricava la misura di un insieme dai valori dell'applicazione su funzioni vicine all'indicatrice dell'insieme. La @fig:rmk-opening lo fa per l'intervallo $[1, 2]$.

::: figure fig:rmk-opening {fig=n6-rmk-opening width=0.95}
L'applicazione $\Lambda f = \int_0^3 f(x) \, dx + \frac12 f(2)$, che è la misura di Lebesgue su $[0, 3]$ più una massa puntuale $\frac12$ in $2$ (l'asta). A sinistra: le tende $T_h$ che valgono $1$ su $[1, 2]$ e $0$ fuori da $(1 - h, 2 + h)$, per $h = \frac12, \frac14, \frac18$, e le tende $t_h$ (tratteggiate) che valgono $0$ fuori da $[1 + h, 2 - h]$ e $1$ su $[1 + 2h, 2 - 2h]$, per $h = \frac18, \frac1{16}$. A destra: $\Lambda T_h = \frac32 + h$ e $\Lambda t_h = 1 - 3h$ per $h = 2^{-k}$, $k = 2, \dots, 10$. Tendono a $\mu([1, 2]) = \frac32$ dall'alto e a $\mu((1, 2)) = 1$ dal basso.
:::

Gli insiemi vivono in uno spazio di Hausdorff localmente compatto, e le misure sono le misure di Radon (@sec:rmk-radon). Le funzioni su cui lavoriamo sono le funzioni continue a supporto compatto, che esistono per il lemma di Urysohn (@sec:rmk-cc). Le applicazioni sono i funzionali lineari positivi (@sec:rmk-functionals), e la @sec:rmk-theorem dimostra il teorema. Su $\mathbb{R}^n$ ogni misura che è finita sugli insiemi compatti è una misura di Radon, e le funzioni continue sono dense in $L^p$ (@sec:rmk-regularity). Le ultime due sezioni determinano il duale dello spazio delle funzioni continue che tendono a zero all'infinito, con la convergenza debole delle misure (@sec:rmk-dual), e le misure invarianti sui gruppi (@sec:rmk-haar).

## Obiettivi

Dopo questo capitolo potrai:

- dire quando una misura di Borel è una misura di Radon, e verificare la definizione su esempi;
- costruire funzioni continue a supporto compatto comprese tra un insieme compatto e un insieme aperto, e partizioni dell'unità;
- dimostrare il teorema di rappresentazione di Riesz per i funzionali lineari positivi, e determinare la misura associata a un funzionale;
- dimostrare che una misura su $\mathbb{R}^n$ che è finita sugli insiemi compatti è regolare, e approssimare funzioni di $L^p$ con funzioni continue;
- enunciare il duale di $C_0(X)$, verificare la convergenza debole delle misure e determinare misure invarianti sui gruppi.

## Prerequisiti

Da G1 servono gli spazi localmente compatti, la compattificazione con un punto, gli spazi normali, il lemma di Urysohn e le partizioni dell'unità (@def:tcpt-locally-compact, @thm:tcpt-one-point, @thm:sax-compact-normal, @thm:ury-urysohn, @thm:ury-partition). Da N3 serve il teorema di rappresentazione di Riesz su $C[a, b]$ (@thm:bv-riesz). Da questo volume servono il teorema di Carathéodory, la regolarità della misura di Lebesgue, i teoremi di convergenza, gli spazi $L^p$ e le misure con segno (@thm:omeas-caratheodory, @thm:omeas-regularity, @thm:mct-monotone, @thm:mct-dominated, @thm:lsp-dense, @def:radn-signed).
