---
title: Esercizi
source: content/C1-numerical-analysis/11-multistep-methods/exercises.md
source_hash: "b36344b1"
translator: agent
reviewed_by: ""
---

::: exercise exr:lmm-ab2 {level=1}
Ricava i coefficienti di AB2 dall'@eq:lmm-ab: interpola $f$ in $t_n$ e $t_{n + 1}$ e integra su $[t_{n + 1}, t_{n + 2}]$. Poi calcola $\gamma_2$ della @prop:lmm-adams-coefficients.
:::

::: exercise exr:lmm-am-polys {level=1}
Scrivi $\rho$ e $\sigma$ per AM2 e AM3, e verifica che entrambi i metodi sono consistenti.
:::

::: exercise exr:lmm-consistency-three {level=1}
Quali di questi metodi sono consistenti e quali sono zero-stabili?

1. $y_{n + 2} - y_n = 2h f_{n + 2}$.
2. $y_{n + 3} - y_n = 3h f_{n + 1}$.
3. $y_{n + 2} - 2 y_{n + 1} + y_n = h (f_{n + 1} - f_n)$.
:::

::: exercise exr:lmm-bdf2-roots {level=1}
Trova le radici di $\rho$ per BDF2. Risolvi la ricorrenza di BDF2 per $y' = 0$ con $y_0 = 1$ e $y_1 = 1 + \varepsilon$, e trova il limite di $y_n$.
:::

::: exercise exr:lmm-leapfrog-order {level=2}
Calcola $C_0, \dots, C_3$ per il metodo del punto medio esplicito $y_{n + 2} - y_n = 2h f_{n + 1}$. Determinane l'ordine e la costante d'errore, e stabilisci se è zero-stabile.
:::

::: exercise exr:lmm-error-constants {level=2}
Calcola le costanti d'errore di AB2 e AM2 dall'@eq:lmm-constants, e usale per spiegare il fattore 5 tra le due linee di ordine 2 nella @fig:lmm-adams-errors.
:::

::: exercise exr:lmm-double-root {level=2}
Trova la soluzione generale di $x_{n + 2} - 2 x_{n + 1} + x_n = 0$, e la soluzione con $x_0 = 1$, $x_1 = 1.1$. Poi spiega perché il metodo con $\rho(\zeta) = (\zeta - 1)^{2}$ non può convergere.
:::

::: exercise exr:lmm-milne-stable {level=2}
Dimostra che il metodo di Milne-Simpson è zero-stabile. Poi trova le due radici di $\rho(\zeta) - h \lambda \sigma(\zeta)$ al primo ordine in $h \lambda$.
:::

::: exercise exr:lmm-pece2 {level=2}
Esegui un passo PECE con AB2 e AM2 per $y' = -y$, $h = 0.1$, $y_0 = 1$, $y_1 = e^{-0.1}$. Confronta la stima di Milne @eq:lmm-milne con l'errore effettivo di $y_2$.
:::

::: exercise exr:lmm-bdf3 {level=2}
Ricava BDF3 dall'@eq:lmm-bdf, e verifica con l'@eq:lmm-constants che ha ordine 3 e costante d'errore $-\frac{1}{4}$.
:::

::: exercise exr:lmm-barrier-compute {level=2 compute=true}
Usa `New`, `Order`, `ErrorConstant`, `RootCondition`, `AdamsMoulton` e `BDF` da `examples/C1/multistep/`.

1. Trova l'ordine e la costante d'errore di $y_{n + 3} - y_n = \frac{3h}{8} (f_{n + 3} + 3 f_{n + 2} + 3 f_{n + 1} + f_n)$.
2. Risolvi le condizioni d'ordine per il metodo implicito a 3 passi di ordine 6 e per il metodo esplicito a 4 passi di ordine 7 con frazioni esatte, e verifica che nessuno dei due è zero-stabile.
3. Trova gli ordini di AM5 (4 passi) e BDF4, e verifica che entrambi soddisfano la barriera.
:::

::: exercise exr:lmm-repeated-root {level=3}
Dimostra il @thm:lmm-difference-equation senza la forma di Jordan. Mostra che $n^{l} \zeta^{n}$ risolve l'@eq:lmm-difference quando $\zeta$ è una radice di molteplicità $m > l$, e che le $k$ successioni sono linearmente indipendenti.
:::

::: exercise exr:lmm-explicit-two {level=3}
Mostra che tra i metodi espliciti a 2 passi ce n'è esattamente uno di ordine 3, il metodo della @prop:lmm-unstable-example, e che ogni metodo esplicito a 2 passi zero-stabile ha ordine al più 2.
:::

::: exercise exr:lmm-wrong-equation {level=3}
Supponi che $\rho(1) = 0$, che $\rho$ soddisfi la condizione sulle radici e che $\sigma(1) \ne 0$. Mostra che il metodo $(\rho, \sigma)$ converge alla soluzione di $y' = K f(t, y)$ con $K = \sigma(1)/\rho'(1)$, e applica questo risultato a $y_{n + 2} - y_n = h f_{n + 1}$.
:::

::: exercise exr:lmm-leapfrog {level=3}
Applica il metodo del punto medio esplicito a $y' = -y$, $y(0) = 1$. Trova le radici $\zeta_1, \zeta_2$ di $\zeta^{2} + 2h \zeta - 1$, mostra che $\zeta_2 \approx -e^{h}$, e spiega perché la soluzione calcolata oscilla con un'ampiezza che cresce come $e^{t}$. Verifica il risultato con il codice Go per $h = 0.01$ fino a $t = 20$.
:::

::: exercise exr:lmm-dahlquist {level=4 source=dahlquist1956}
Leggi la dimostrazione della barriera d'ordine nell'articolo di Dahlquist. Svolgi la dimostrazione generale abbozzata nella @sec:lmm-first-barrier, inclusi i segni dei coefficienti di $z / \log \frac{1 + z}{1 - z}$.
:::

::: exercise exr:lmm-adams-history {level=4 source=bashforth1883}
Adams descrisse il suo metodo in un libro del 1883 di Bashforth sulle gocce di fluido. Scopri quale ordine usò e come faceva partire il metodo, e confronta le sue formule con la forma alle differenze all'indietro dei metodi di Adams in [@hairer1993, Capitolo III].
:::

## Approfondimenti

- Il metodo della @fig:lmm-opening ha un errore locale minore di AB2, eppure fallisce. Come spiegheresti questo a qualcuno che si fida dell'ordine di un metodo?
- La zero-stabilità dipende solo da $\rho$, mentre l'ordine dipende da $\rho$ e $\sigma$. Perché la barriera coinvolge comunque entrambi?
- Un collega esegue il metodo di Milne-Simpson su un problema con soluzioni decrescenti e osserva oscillazioni violente nella parte finale della simulazione. Che cosa suggeriresti?
- Piccolo progetto: scrivi un codice Adams PECE con controllo del passo con il criterio di Milne e variazione del passo per interpolazione, e confrontalo con Dormand-Prince sul problema di Keplero con $e = 0.5$ e $e = 0.9$.
