---
title: Esercizi
source: content/C1-numerical-analysis/12-stiffness/exercises.md
source_hash: "e998a388"
translator: agent
reviewed_by: ""
---

::: exercise exr:stf-three-r {level=1}
Trova la funzione di stabilità $R(z)$ del metodo di Eulero esplicito, di Eulero implicito e del metodo dei trapezi, a partire dai metodi stessi e dai loro tableau con l'@eq:stf-stability-function.
:::

::: exercise exr:stf-euler-step {level=1}
Applica il metodo di Eulero esplicito a $y' = -100 \, y$. Trova il passo $h$ massimo per cui la soluzione calcolata non cresce, e il passo massimo per cui non cambia segno.
:::

::: exercise exr:stf-ab2-poly {level=1}
Scrivi il polinomio di stabilità $\rho(\zeta) - z \sigma(\zeta)$ di AB2, e trova le sue radici per $z = -1$. $z = -1$ appartiene alla regione di AB2?
:::

::: exercise exr:stf-midpoint {level=1}
Il metodo del punto medio esplicito $y_1 = y_0 + h f(t_0 + \frac{1}{2} h, y_0 + \frac{1}{2} h f(t_0, y_0))$ è A-stabile? La regola del punto medio implicita della @sec:stf-implicit-rk è A-stabile?
:::

::: exercise exr:stf-rk4-r {level=2}
Calcola $R(z)$ per il RK4 dal suo tableau con l'@eq:stf-stability-function. Poi trova l'estremo sinistro del suo intervallo di stabilità sull'asse reale con tre cifre significative.
:::

::: exercise exr:stf-trapezoid-l {level=2}
Dimostra che il metodo dei trapezi è A-stabile ma non L-stabile. Applicalo a $y' = -10^{4} (y - \cos t) - \sin t$ con $y(0) = 2$ e $h = 0.1$, e descrivi l'errore nei primi cinque passi.
:::

::: exercise exr:stf-am1-locus {level=2}
Trova il luogo di frontiera di AM1, che è il metodo di Eulero implicito come metodo a più passi a un passo. Da quale lato della curva si trova la regione di stabilità assoluta?
:::

::: exercise exr:stf-bdf2-a-stable {level=2}
Dimostra che il luogo di frontiera di BDF2 soddisfa $\operatorname{Re} z(\theta) = (1 - \cos \theta)^{2}$. Usa la @prop:stf-boundary-locus per concludere che BDF2 è A-stabile.
:::

::: exercise exr:stf-gauss-one {level=2}
Trova il metodo di Gauss con un stadio dalla @def:stf-collocation, e dimostra che coincide con la regola del punto medio implicita. Qual è il suo ordine?
:::

::: exercise exr:stf-rk4-robertson {level=2}
A $t = 40$ la soluzione dell'@eq:stf-robertson è $y \approx (0.7158, \, 9.186 \cdot 10^{-6}, \, 0.2842)$. Scrivi la matrice jacobiana in quel punto e trova i suoi autovalori. Stima il passo massimo stabile del RK4, e il numero di passi RK4 su $[0, 40]$ se questo passo andasse bene su tutto l'intervallo.
:::

::: exercise exr:stf-robertson-compute {level=2 compute=true}
Usa `Radau`, `BDF2`, `Robertson`, `RobertsonJac` da `examples/C1/stiff/` e `DoPri` da `examples/C1/ode/`.

1. Risolvi l'@eq:stf-robertson su $[0, 40]$ con Radau IIA e BDF2 alle tolleranze relative $10^{-6}$ e $10^{-8}$, e con Dormand-Prince a $10^{-6}$. Registra i passi, le valutazioni e i passi rifiutati.
2. Spiega come il numero di passi di ciascun metodo implicito varia con la tolleranza in base al suo ordine.
:::

::: exercise exr:stf-explicit-bound {level=3}
Il @thm:stf-explicit-not-a-stable afferma che la regione di un metodo di Runge-Kutta esplicito è limitata. Rendi quantitativo questo risultato: se un metodo esplicito con $s$ stadi e ordine almeno 1 è stabile sull'intervallo reale $[-\beta, 0]$, allora $\beta \le 2 s^{2}$. Dimostra che $R(z) = T_s(1 + z/s^{2})$ raggiunge il limite, dove $T_s$ è il polinomio di Chebyshev.
:::

::: exercise exr:stf-pade {level=3}
Dimostra che la funzione di stabilità di un metodo di collocazione con $s$ stadi è una funzione razionale con gradi al massimo $s$ su $s$. Dimostra che per il metodo di Gauss è l'approssimante di Padé di $e^{z}$ con gradi $s$ e $s$, e per Radau IIA quello con gradi $s - 1$ e $s$.
:::

::: exercise exr:stf-barrier-two {level=3}
Dimostra a mano il @thm:stf-second-barrier per $k = 2$. Dimostra che i metodi impliciti a 2 passi di ordine almeno 3 hanno $\rho(\zeta) = (\zeta - 1)(\zeta - a)$, $\sigma(\zeta) = \frac{1}{12} ((5 + a) \zeta^{2} + 8 (1 - a) \zeta - (1 + 5 a))$, e che nessuno di quelli zero-stabili è A-stabile.
:::

::: exercise exr:stf-bdf3-angle {level=3}
Calcola l'angolo $\alpha$ di BDF3 dal suo luogo di frontiera. Trova il valore di $\theta$ per cui $\lvert \arg(-z(\theta)) \rvert$ è minimo, e il punto $z$ corrispondente.
:::

::: exercise exr:stf-dahlquist {level=4 source=dahlquist1963}
Leggi l'articolo di Dahlquist del 1963. Confronta la sua dimostrazione della seconda barriera con i sei passi della @sec:stf-second-barrier, e individua il punto in cui usa una proprietà delle funzioni a parte reale positiva.
:::

::: exercise exr:stf-order-stars {level=4 source=wanner1978}
Leggi come Wanner, Hairer e Nørsett usano le stelle d'ordine per decidere quali approssimanti di Padé di $e^{z}$ sono A-stabili. Spiega il loro argomento per l'approssimante con grado del numeratore 0 e grado del denominatore 3, e disegna la sua stella d'ordine.
:::

## Approfondimenti

- La @fig:stf-opening mostra la coppia esplicita che compie 30217 passi su una soluzione liscia. Come spiegheresti a un collega perché una tolleranza più piccola non risolve il problema?
- La seconda barriera vale per i metodi a più passi ma non per i metodi di Runge-Kutta impliciti. Che cosa pagano i metodi di Runge-Kutta per ottenere l'A-stabilità a ordine elevato?
- Il metodo dei trapezi è una buona scelta per un problema rigido? Quando diventa rilevante la sua mancanza di L-stabilità?
- Piccolo progetto: aggiungi al codice BDF il controllo del passo e il cambio di ordine da BDF1 a BDF5. Confrontalo con Radau IIA sul problema di Robertson e sull'equazione del calore @eq:stf-heat con $N = 100$.
