---
title: Soluzioni
source: content/C1-numerical-analysis/11-multistep-methods/solutions.md
source_hash: "7bc129e6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lmm-adams
1. Le funzioni della base di Lagrange hanno somma 1, poiché interpolano esattamente la costante 1. Integra $\sum_j \ell_j = 1$ sull'ultimo passo: nelle unità di $h$ la somma dei pesi è la lunghezza 1 del passo.
2. $y_2 = e^{-0.1} + 0.1 \, (-\frac{3}{2} e^{-0.1} + \frac{1}{2}) = 0.819112$, contro $e^{-0.2} = 0.818731$. L'errore è $-3.8 \cdot 10^{-4}$.
3. Per l'@eq:lmm-milne con il fattore $-\frac{1}{6}$: $-\frac{1}{6} (1.2316 - 1.2340) = 4 \cdot 10^{-4}$.
:::

::: answer chk:lmm-general
1. AB3: $\rho(\zeta) = \zeta^{3} - \zeta^{2}$, $\sigma(\zeta) = \frac{1}{12} (23 \zeta^{2} - 16 \zeta + 5)$. BDF2: $\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3}$, $\sigma(\zeta) = \frac{2}{3} \zeta^{2}$.
2. Con $\alpha = (0, -1, 1)$ e $\beta = (-\frac{1}{2}, \frac{3}{2}, 0)$: $C_0 = 0$, $C_1 = 1 - 1 = 0$, $C_2 = \frac{3}{2} - \frac{3}{2} = 0$ e $C_3 = \frac{7}{6} - \frac{3}{4} = \frac{5}{12}$. Poiché $\sigma(1) = 1$, la costante d'errore è $\frac{5}{12}$.
3. $C_0 = a - (1 + a) + 1 = 0$ per ogni $a$, e $C_1 = a + 2 - 2 = a$. Quindi $a = 0$.
:::

::: answer chk:lmm-consistency
1. AB3: $\rho'(1) = 3 - 2 = 1 = \sigma(1)$. BDF2: $\rho'(1) = 2 - \frac{4}{3} = \frac{2}{3} = \sigma(1)$. Milne-Simpson: $\rho'(1) = 2$ e $\sigma(1) = \frac{1}{3} (1 + 4 + 1) = 2$. In tutti e tre, $\rho(1) = 0$.
2. Sì: $\rho(1) = 0$ e $\rho'(1) = 1 = \sigma(1)$. Ma $C_2 = \frac{3}{2} - 2 = -\frac{1}{2}$, quindi l'ordine è 1.
3. $\rho'(1) = 2$ e $\sigma(1) = 1 + \beta_0$, quindi $\beta_0 = 1$. Questa è la regola dei trapezi su due passi.
:::

::: answer chk:lmm-zero-stability
1. Le radici di $\zeta^{2} - \zeta - 1$ sono $\phi = \frac{1}{2} (1 + \sqrt{5})$ e $\psi = \frac{1}{2} (1 - \sqrt{5})$, e $x_n = (\phi^{n} - \psi^{n})/\sqrt{5}$, i numeri di Fibonacci.
2. $\zeta^{3} - \zeta = \zeta (\zeta - 1)(\zeta + 1)$ ha le radici semplici $0, \pm 1$, quindi sì. $\zeta^{3} - \zeta^{2} - \zeta + 1 = (\zeta - 1)^{2} (\zeta + 1)$ ha la radice doppia 1 sulla circonferenza, quindi no.
3. $A = \begin{bmatrix} 0 & 1 \\ -\frac{1}{3} & \frac{4}{3} \end{bmatrix}$, con autovalori 1 e $\frac{1}{3}$, le radici di $\rho$.
:::

::: answer chk:lmm-equivalence
1. La convergenza richiede solo che i valori iniziali tendano a quelli esatti per $h \to 0$. I valori $x_n$ non tendono a 0, ma $\sqrt{h} \, x_n$ sì. La crescita di $x_n$ in $n = (T - t_0)/h$ è comunque più rapida di $1/\sqrt{h}$, quindi l'errore non tende a 0.
2. La zero-stabilità fornisce la norma in cui $\lVert A \rVert \le 1$, quindi la propagazione degli errori precedenti resta limitata. La consistenza fornisce errori locali $\tau_{n + k} = o(h)$ per l'@eq:lmm-tau-small, quindi la loro somma su tutti i passi tende a 0.
3. L'errore è $O(h^{3})$, quindi diminuisce del fattore 8 fino a circa $10^{-6}$.
:::

::: answer chk:lmm-first-barrier
1. Quello esplicito ha ordine al più 3, e quello implicito al più 4, poiché 3 è dispari.
2. Il metodo di Adams-Moulton con 2 passi ha $\rho(\zeta) = \zeta^{2} - \zeta$, quindi $a = 0$. Allora $\beta = (-\frac{1}{12}, \frac{2}{3}, \frac{5}{12})$, i coefficienti di AM3.
3. No. Per $k = 3$ la barriera è $k + 1 = 4$.
:::

::: answer chk:lmm-practice
1. AB4 richiede una valutazione per passo: 4000, più le poche per i valori iniziali. La coppia PECE ne richiede due: 8000.
2. Un metodo a un passo usa solo $y_n$, quindi qualsiasi $h$ va bene per il passo successivo. Un metodo a più passi usa valori passati su una griglia con passo $h$, e un nuovo passo richiede nuovi valori passati.
3. Per il @thm:lmm-order-convergence gli errori iniziali devono essere $O(h^{6})$. Altrimenti limitano l'errore globale e il metodo si comporta come uno di ordine inferiore.
:::

## Esercizi

::: solution exr:lmm-ab2
Con $t = t_n + sh$, la base dei nodi $s = 0, 1$ è $\ell_0(s) = 1 - s$ e $\ell_1(s) = s$. Sul passo da $s = 1$ a $s = 2$,
$$ \int_1^2 (1 - s) \, ds = -\tfrac{1}{2} , \qquad \int_1^2 s \, ds = \tfrac{3}{2} , $$
quindi $y_{n + 2} = y_{n + 1} + h (\frac{3}{2} f_{n + 1} - \frac{1}{2} f_n)$. Per la @prop:lmm-adams-coefficients, $\gamma_2 = \frac{1}{2} \int_1^2 s (s - 1) \, ds = \frac{1}{2} \big( \frac{7}{3} - \frac{3}{2} \big) = \frac{5}{12}$.
:::

::: solution exr:lmm-am-polys
AM2 è il metodo dei trapezi: $\rho(\zeta) = \zeta - 1$ e $\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$, con $\rho'(1) = 1 = \sigma(1)$. AM3 ha $\rho(\zeta) = \zeta^{2} - \zeta$ e $\sigma(\zeta) = \frac{1}{12} (5 \zeta^{2} + 8 \zeta - 1)$, con $\rho'(1) = 1$ e $\sigma(1) = \frac{12}{12} = 1$. In entrambi, $\rho(1) = 0$.
:::

::: solution exr:lmm-consistency-three
1. $\rho(\zeta) = \zeta^{2} - 1$ e $\sigma(\zeta) = 2 \zeta^{2}$: $\rho(1) = 0$ e $\rho'(1) = 2 = \sigma(1)$, quindi è consistente. Le radici $\pm 1$ sono semplici, quindi è zero-stabile.
2. $\rho(\zeta) = \zeta^{3} - 1$ e $\sigma(\zeta) = 3 \zeta$: consistente, poiché $\rho'(1) = 3 = \sigma(1)$. Le radici sono le tre radici cubiche di 1, tutte semplici e sulla circonferenza, quindi è zero-stabile. Il suo ordine è 1, poiché $C_2 = \frac{9}{2} - 3 \ne 0$.
3. $\rho(\zeta) = (\zeta - 1)^{2}$ e $\sigma(\zeta) = \zeta - 1$: $\rho(1) = 0$ e $\rho'(1) = 0 = \sigma(1)$, quindi è consistente. La radice doppia 1 viola la condizione sulle radici, quindi non è zero-stabile, e per il @thm:lmm-equivalence non converge.
:::

::: solution exr:lmm-bdf2-roots
$\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3} = (\zeta - 1)(\zeta - \frac{1}{3})$. Su $y' = 0$, $y_n = c_1 + c_2 3^{-n}$, e $c_1 + c_2 = 1$, $c_1 + \frac{1}{3} c_2 = 1 + \varepsilon$ danno $c_2 = -\frac{3}{2} \varepsilon$ e $c_1 = 1 + \frac{3}{2} \varepsilon$. Quindi $y_n \to 1 + \frac{3}{2} \varepsilon$. L'errore iniziale resta limitato e tende a 0 con $\varepsilon$.
:::

::: solution exr:lmm-leapfrog-order
Qui $\alpha = (-1, 0, 1)$ e $\beta = (0, 2, 0)$. Allora $C_0 = 0$, $C_1 = 2 - 2 = 0$, $C_2 = \frac{4}{2} - 2 = 0$ e $C_3 = \frac{8}{6} - \frac{2}{2} = \frac{1}{3}$. Quindi l'ordine è 2, e con $\sigma(1) = 2$ la costante d'errore è $\frac{1}{6}$. Le radici $\pm 1$ di $\rho(\zeta) = \zeta^{2} - 1$ sono semplici, quindi il metodo è zero-stabile.
:::

::: solution exr:lmm-error-constants
AB2 ha $C_3 = \frac{5}{12}$ (@chk:lmm-general) e $\sigma(1) = 1$. AM2 ha $\alpha = (-1, 1)$ e $\beta = (\frac{1}{2}, \frac{1}{2})$, quindi $C_3 = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{2} = -\frac{1}{12}$, e $\sigma(1) = 1$. Gli errori locali hanno termini principali $\frac{5}{12} h^{3} y'''$ e $-\frac{1}{12} h^{3} y'''$. Sullo stesso problema l'errore globale è, all'ordine principale, una funzione lineare del termine principale dell'errore locale. Quindi i due errori globali differiscono per il fattore $-5$, e sulla scala logaritmica le rette di ordine 2 sono parallele con fattore 5 tra loro.
:::

::: solution exr:lmm-double-root
$\rho(\zeta) = (\zeta - 1)^{2}$ ha la radice doppia 1, quindi per il @thm:lmm-difference-equation $x_n = a + bn$. Da $x_0 = 1$ e $x_1 = 1.1$, $x_n = 1 + 0.1 n$. Per il metodo su $y' = 0$, prendi $y_0 = 0$ e $y_1 = h$. I valori iniziali tendono al valore esatto 0, ma $y_n = nh$, quindi a $t = T$ il valore è $T - t_0$ per ogni $h$. L'errore non tende a 0.
:::

::: solution exr:lmm-milne-stable
$\rho(\zeta) = \zeta^{2} - 1$ ha le radici semplici $\pm 1$, quindi il metodo è zero-stabile. Con $\sigma(\zeta) = \frac{1}{3} (\zeta^{2} + 4 \zeta + 1)$, cerca le radici di $\rho - h \lambda \sigma$ vicino a $\pm 1$. Poni $\zeta = 1 + \delta$: al primo ordine, $2 \delta = h \lambda \sigma(1) = 2 h \lambda$, quindi $\zeta_1 \approx 1 + h \lambda$. Poni $\zeta = -1 + \delta$: $-2 \delta = h \lambda \sigma(-1) = -\frac{2}{3} h \lambda$, quindi $\zeta_2 \approx -1 + \frac{1}{3} h \lambda$. La prima radice segue $e^{h \lambda}$, e la seconda è la radice parassita della @sec:lmm-first-barrier.
:::

::: solution exr:lmm-pece2
P: $y^{P} = e^{-0.1} + 0.1 \, (-\frac{3}{2} e^{-0.1} + \frac{1}{2}) = 0.8191118$. E: $f^{P} = -0.8191118$. C: $y^{C} = e^{-0.1} + 0.05 \, (f^{P} - e^{-0.1}) = 0.8186400$. Il valore esatto è $e^{-0.2} = 0.8187308$, quindi l'errore reale è $9.08 \cdot 10^{-5}$. La stima di Milne è $-\frac{1}{6} (y^{C} - y^{P}) = -\frac{1}{6} \cdot (-4.72 \cdot 10^{-4}) = 7.86 \cdot 10^{-5}$, che è 0.87 volte l'errore reale.
:::

::: solution exr:lmm-bdf3
Sui nodi $0, 1, 2, 3$, le derivate della base in $s = 3$ sono $\ell_0'(3) = -\frac{1}{3}$, $\ell_1'(3) = \frac{3}{2}$, $\ell_2'(3) = -3$ e $\ell_3'(3) = \frac{11}{6}$. Dividi per $\frac{11}{6}$:
$$ y_{n + 3} - \tfrac{18}{11} y_{n + 2} + \tfrac{9}{11} y_{n + 1} - \tfrac{2}{11} y_n = \tfrac{6}{11} h f_{n + 3} . $$
Con l'@eq:lmm-constants, $C_0 = C_1 = C_2 = C_3 = 0$, e $C_4 = \frac{1}{24} \cdot \frac{612}{11} - \frac{1}{6} \cdot 27 \cdot \frac{6}{11} = \frac{51}{22} - \frac{54}{22} = -\frac{3}{22}$. Con $\sigma(1) = \frac{6}{11}$ la costante d'errore è $-\frac{3}{22} \cdot \frac{11}{6} = -\frac{1}{4}$.
:::

::: solution exr:lmm-barrier-compute
1. `New("3/8", []string{"-1", "0", "0", "1"}, []string{"3/8", "9/8", "9/8", "3/8"})` dà l'ordine 4 con $C_5 = -\frac{3}{80}$, e la costante d'errore $-\frac{1}{80}$. Le radici di $\zeta^{3} - 1$ sono semplici sulla circonferenza, quindi il metodo è zero-stabile, e si trova sulla barriera $k + 1 = 4$.
2. Le condizioni $C_0 = \dots = C_p = 0$ con $\alpha_k = 1$ formano un sistema lineare quadrato in entrambi i casi. Risolvilo con `big.Rat`. Il metodo implicito a 3 passi di ordine 6 è
$$ \alpha = (-1, -\tfrac{27}{11}, \tfrac{27}{11}, 1) , \qquad \beta = \tfrac{1}{11} (3, 27, 27, 3) , $$
con $C_7 = -\frac{3}{1540}$; le radici di $\rho$ sono $1$, $-0.319$ e $-3.136$. Il metodo esplicito a 4 passi di ordine 7 è $\alpha = (-\frac{47}{3}, -64, 36, \frac{128}{3}, 1)$, $\beta = (4, 48, 72, 16, 0)$, con $C_8 = \frac{1}{70}$; le radici di $\rho$ sono $1$, $-0.224$, $-1.674$ e $-41.77$. `RootCondition` restituisce false per entrambi, come richiede la barriera.
3. `AdamsMoulton(5)` ha 4 passi, l'ordine 5 e la costante d'errore $-\frac{3}{160}$; la barriera per $k = 4$ è 6. `BDF(4)` ha l'ordine 4 e la costante d'errore $-\frac{1}{5}$, e le radici di $\rho$ sono $1$, $0.381$ e $0.269 \pm 0.492 i$, di modulo $0.561$. Entrambi sono zero-stabili e sotto la barriera.
:::

::: hint exr:lmm-repeated-root
Se $\zeta$ è una radice di molteplicità $m$, allora $\rho(\zeta) = \rho'(\zeta) = \dots = \rho^{(m - 1)}(\zeta) = 0$. Applica l'operatore $(\zeta \frac{d}{d\zeta})^{l}$ a $\zeta^{n} \rho(\zeta) = \sum_j \alpha_j \zeta^{n + j}$. Per l'indipendenza, dimostra che una combinazione $\sum_i q_i(n) \zeta_i^{n}$ con polinomi $q_i$ si annulla per ogni $n$ solo quando tutti i $q_i = 0$.
:::

::: hint exr:lmm-explicit-two
Usa la famiglia della @sec:lmm-first-barrier con $\rho(\zeta) = (\zeta - 1)(\zeta - a)$. L'ordine 3 richiede $\beta_2 = \frac{5 + a}{12} = 0$, quindi $a = -5$, e allora $\beta_1 = 4$ e $\beta_0 = 2$. Per ogni $a$, le condizioni $C_1 = C_2 = 0$ con $\beta_2 = 0$ fissano $\beta_0$ e $\beta_1$, quindi esiste un metodo esplicito di ordine almeno 2. Il suo ordine è 3 solo per $a = -5$, e la condizione sulle radici richiede $-1 \le a < 1$.
:::

::: hint exr:lmm-wrong-equation
Scrivi $\sigma(\zeta) = K \tilde{\sigma}(\zeta)$ con $K = \sigma(1)/\rho'(1)$. Il metodo $(\rho, \tilde{\sigma})$ è consistente e zero-stabile. Applicato a $y' = K f$ dà gli stessi valori di $(\rho, \sigma)$ applicato a $y' = f$. Poi usa il @thm:lmm-equivalence. Per l'esempio, $K = \frac{1}{2}$.
:::

::: hint exr:lmm-leapfrog
Il metodo su $y' = -y$ è $y_{n + 2} + 2h y_{n + 1} - y_n = 0$, quindi $y_n = c_1 \zeta_1^{n} + c_2 \zeta_2^{n}$ con $\zeta_{1, 2} = -h \pm \sqrt{1 + h^{2}}$. Sviluppa: $\zeta_1 = 1 - h + \frac{1}{2} h^{2} + O(h^{3}) = e^{-h} + O(h^{3})$ e $\zeta_2 = -(1 + h + \frac{1}{2} h^{2}) + O(h^{3})$. I valori iniziali rendono $c_2$ piccolo ma non 0. Con $h = 0.01$ e $y_1 = e^{-h}$, il valore calcolato a $t = 20$ è circa 40, contro $e^{-20} \approx 2 \cdot 10^{-9}$.
:::

::: hint exr:lmm-dahlquist
L'articolo di Dahlquist è lungo. Segui la versione in [@hairer1993, Sezione III.3]. Prima dimostra che i coefficienti di $r$ hanno un solo segno. Poi calcola la serie di $z / \log \frac{1 + z}{1 - z}$ da $\log \frac{1 + z}{1 - z} = 2 (z + z^{3}/3 + z^{5}/5 + \dots)$, e dimostra i segni dei suoi coefficienti con una formula integrale per essi.
:::

::: hint exr:lmm-adams-history
Cerca le tabelle delle differenze in [@bashforth1883]: Adams scrisse le sue formule con differenze all'indietro $\nabla^{j} f_n$, non con i valori $f_{n + j}$. Per confrontare, sviluppa $\nabla^{j} f_n$ nei valori e confronta i pesi con la tabella della @sec:lmm-adams.
:::
