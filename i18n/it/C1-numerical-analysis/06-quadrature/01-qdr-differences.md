---
title: Differenze finite
source: content/C1-numerical-analysis/06-quadrature/01-qdr-differences.md
source_hash: "972b6ac4"
translator: agent
reviewed_by: ""
---

Un programma che minimizza una funzione, o che risolve $f(x) = 0$ con il metodo di Newton, spesso ha bisogno di $f'(x)$ quando ha a disposizione solo un programma che calcola $f$. La definizione $f'(x) = \lim_{h \to 0} (f(x + h) - f(x))/h$ suggerisce di prendere un $h$ piccolo. Per $f = \exp$ in $x = 1$ e $h = 10^{-4}$ il rapporto vale $2.7184177$, contro $e = 2.7182818$: quattro cifre esatte.

## Formule dal teorema di Taylor

::: definition def:qdr-finite-difference (Formula di differenza finita)
Sia $k \ge 1$, siano $j_0 < j_1 < \dots < j_r$ interi e siano $c_0, \dots, c_r$ numeri reali. La **formula di differenza finita** con lo schema di punti (stencil) $j_0, \dots, j_r$ e i coefficienti $c_i$ approssima la derivata $f^{(k)}(x)$ con
$$ D_h f(x) = \frac{1}{h^{k}} \sum_{i = 0}^{r} c_i \, f(x + j_i h) . $$
Ha ordine $p$ se $D_h f(x) - f^{(k)}(x) = O(h^{p})$ per $h \to 0$ per ogni $f$ con abbastanza derivate continue.
:::

::: lean def:qdr-finite-difference
:::

I tre esempi fondamentali, per la derivata prima e la derivata seconda, sono
$$ \frac{f(x + h) - f(x)}{h} , \qquad \frac{f(x + h) - f(x - h)}{2h} , \qquad \frac{f(x + h) - 2 f(x) + f(x - h)}{h^{2}} , $$ {#eq:qdr-basic-differences}
la differenza in avanti, la differenza centrale e la differenza seconda centrale. I coefficienti di una qualsiasi formula si ricavano dal teorema di Taylor. Sviluppa $f(x + jh) = \sum_{m} f^{(m)}(x) (jh)^{m}/m!$ e imponi che la combinazione $\sum_i c_i f(x + j_i h)$ abbia coefficiente $h^{k}$ davanti a $f^{(k)}(x)$ e 0 davanti alle altre derivate di ordine basso:
$$ \sum_{i = 0}^{r} c_i \, j_i^{m} = k! \, \delta_{mk} , \qquad m = 0, 1, \dots, r . $$ {#eq:qdr-difference-moments}
Questo è un sistema di Vandermonde (@def:itp-vandermonde) con nodi distinti $j_i$, quindi ha esattamente una soluzione. Per lo stencil $-1, 0, 1$ e $k = 1$ le equazioni sono $c_0 + c_1 + c_2 = 0$, $-c_0 + c_2 = 1$ e $c_0 + c_2 = 0$, quindi $c = (-\frac{1}{2}, 0, \frac{1}{2})$: la differenza centrale.

::: proposition prop:qdr-central-error (Errore di troncamento delle differenze)
Sia $f$ reale su un intervallo che contiene $[x - h, x + h]$.

1. Se $f \in C^{2}$, allora $\dfrac{f(x + h) - f(x)}{h} - f'(x) = \dfrac{h}{2} f''(\xi)$ per un opportuno $\xi \in (x, x + h)$.
2. Se $f \in C^{3}$, allora $\dfrac{f(x + h) - f(x - h)}{2h} - f'(x) = \dfrac{h^{2}}{6} f'''(\xi)$ per un opportuno $\xi \in (x - h, x + h)$.
3. Se $f \in C^{4}$, allora $\dfrac{f(x + h) - 2f(x) + f(x - h)}{h^{2}} - f''(x) = \dfrac{h^{2}}{12} f^{(4)}(\xi)$ per un opportuno $\xi \in (x - h, x + h)$.
:::

::: proof
1. Per il @thm:taylor-lagrange, $f(x + h) = f(x) + h f'(x) + \frac{h^{2}}{2} f''(\xi)$. Sottrai $f(x)$ e dividi per $h$.
2. Per il @thm:taylor-lagrange, $f(x \pm h) = f(x) \pm h f'(x) + \frac{h^{2}}{2} f''(x) \pm \frac{h^{3}}{6} f'''(\xi_\pm)$ con $\xi_+ \in (x, x + h)$ e $\xi_- \in (x - h, x)$. La differenza delle due espressioni, divisa per $2h$, è $f'(x) + \frac{h^{2}}{6} \cdot \frac{1}{2} (f'''(\xi_+) + f'''(\xi_-))$. La media di due valori della funzione continua $f'''$ è un valore $f'''(\xi)$ compreso tra essi, per il teorema dei valori intermedi.
3. Lo stesso ragionamento con un termine in più: la somma dei due sviluppi di ordine 4 annulla i termini dispari e lascia $2 f(x) + h^{2} f''(x) + \frac{h^{4}}{24} (f^{(4)}(\xi_+) + f^{(4)}(\xi_-))$.
:::

::: lean prop:qdr-central-error
:::

Quindi la differenza in avanti ha ordine 1 e le due differenze centrali hanno ordine 2. La differenza centrale costa lo stesso numero di valori di $f$ della differenza in avanti, due, e guadagna un ordine per simmetria.

```go file=examples/C1/quad/quad.go region=central
return (f(x+h) - f(x-h)) / (2 * h)
```

L'estrapolazione di Richardson (@eq:num-richardson) si applica qui come si è applicata alla regola dei trapezi in N1. L'errore della differenza centrale è $c_2 h^{2} + c_4 h^{4} + \dots$ con sole potenze pari, quindi $(4 D_{h/2} - D_h)/3$ ha ordine 4. In forma di stencil è $(f(x - 2h) - 8 f(x - h) + 8 f(x + h) - f(x + 2h))/(12 h)$, che si ottiene comunque dall'@eq:qdr-difference-moments.

## Errore di arrotondamento e passo ottimale

La tabella degli errori per $e^{x}$ in $x = 1$ mostra il problema della @fig:qdr-opening:

| $h$ | $10^{-2}$ | $10^{-4}$ | $10^{-6}$ | $10^{-8}$ | $10^{-10}$ | $10^{-12}$ |
| --- | --- | --- | --- | --- | --- | --- |
| in avanti | $1.4 \cdot 10^{-2}$ | $1.4 \cdot 10^{-4}$ | $1.4 \cdot 10^{-6}$ | $6.6 \cdot 10^{-9}$ | $1.5 \cdot 10^{-6}$ | $4.3 \cdot 10^{-4}$ |
| centrale | $4.5 \cdot 10^{-5}$ | $4.5 \cdot 10^{-9}$ | $1.6 \cdot 10^{-10}$ | $6.6 \cdot 10^{-9}$ | $6.7 \cdot 10^{-7}$ | $2.1 \cdot 10^{-4}$ |

I valori calcolati $\hat{f}(x \pm h)$ hanno errori relativi dell'ordine di $u$, e il numeratore sottrae due numeri quasi uguali. È la cancellazione della @def:flp-cancellation: l'errore assoluto del numeratore resta vicino a $u \lvert f \rvert$ mentre il numeratore diminuisce come $h$.

::: proposition prop:qdr-best-step (Il passo ottimale)
Siano $\lvert f \rvert \le M_0$ e $\lvert f''' \rvert \le M_3$ vicino a $x$, siano $x \pm h$ numeri in virgola mobile e siano i valori calcolati tali che $\hat{f}(x \pm h) = f(x \pm h)(1 + \delta_\pm)$ con $\lvert \delta_\pm \rvert \le \varepsilon$. Se la sottrazione e la divisione vengono eseguite esattamente, la differenza centrale calcolata $\hat{D}$ soddisfa
$$ \lvert \hat{D} - f'(x) \rvert \le \frac{M_3 h^{2}}{6} + \frac{\varepsilon M_0}{h} . $$ {#eq:qdr-best-step}
La stima è minima per $h_* = (3 \varepsilon M_0/M_3)^{1/3}$, dove vale $\frac{3}{2} \varepsilon M_0/h_*$, che è dell'ordine di $\varepsilon^{2/3}$.
:::

::: proof
$\hat{D} - D_h = (f(x + h) \delta_+ - f(x - h) \delta_-)/(2h)$, che in valore assoluto è al più $2 \varepsilon M_0/(2h)$. Aggiungi l'errore di troncamento della @prop:qdr-central-error. La derivata di $g(h) = M_3 h^{2}/6 + \varepsilon M_0/h$ è $M_3 h/3 - \varepsilon M_0/h^{2}$, che si annulla in $h_*$. Lì $M_3 h_*^{2}/6 = \frac{1}{2} \varepsilon M_0/h_*$, quindi $g(h_*) = \frac{3}{2} \varepsilon M_0/h_*$.
:::

::: lean prop:qdr-best-step
:::

Per $e^{x}$ in $1$ con $\varepsilon = u = 1.1 \cdot 10^{-16}$ e $M_0 = M_3 = e$, il passo ottimale è $h_* = (3u)^{1/3} = 6.9 \cdot 10^{-6}$ e la stima vale $6.6 \cdot 10^{-11}$. Gli errori misurati per $h = 10^{-5}$ e $10^{-6}$ sono $5.9 \cdot 10^{-11}$ e $1.6 \cdot 10^{-10}$. Lo stesso ragionamento per la differenza in avanti dà la stima $M_2 h/2 + 2\varepsilon M_0/h$, con passo ottimale $2 (\varepsilon M_0/M_2)^{1/2}$ e un errore dell'ordine di $\sqrt{\varepsilon}$. In doppia precisione le regole sono: circa 8 cifre con la differenza in avanti e $h \approx \sqrt{u}$, e circa 10 cifre con la differenza centrale e $h \approx u^{1/3}$. Una formula di ordine $p$ dà circa $u^{p/(p + 1)}$ con $h \approx u^{1/(p + 1)}$, quindi un ordine più alto aiuta, ma la precisione piena resta irraggiungibile.

Un caso contrario: quando $f$ è un dato misurato con rumore relativo $\varepsilon = 10^{-3}$, il passo ottimale per la differenza centrale dà solo circa $\varepsilon^{2/3} = 10^{-2}$, due cifre. La derivazione amplifica il rumore, e nessuna scelta di formula lo elimina.

## Il passo complesso

Se il programma per $f$ accetta anche argomenti complessi, la sottrazione si può evitare.

::: definition def:qdr-complex-step (Derivata a passo complesso)
Sia $f$ analitica in un disco attorno al punto reale $x$ e reale sull'asse reale. Per un reale $h > 0$, la **derivata a passo complesso** è
$$ D^{\mathrm{cs}}_h f(x) = \frac{\operatorname{Im} f(x + ih)}{h} . $$
:::

::: lean def:qdr-complex-step
:::

La serie di Taylor in $x$ ha coefficienti reali, quindi
$$ f(x + ih) = f(x) - \frac{h^{2}}{2} f''(x) + \dots + i \Bigl( h f'(x) - \frac{h^{3}}{6} f'''(x) + \dots \Bigr) , $$
e $D^{\mathrm{cs}}_h f(x) = f'(x) - \frac{h^{2}}{6} f'''(x) + O(h^{4})$. L'errore di troncamento è quello della differenza centrale, ma non si sottraggono due valori: la parte immaginaria viene calcolata direttamente, con un piccolo errore relativo. Quindi si può prendere un $h$ piccolo quanto si vuole. Per $e^{x}$ il passo complesso è $e \sin h/h$ e, nella @fig:qdr-opening, il suo errore cala come $h^{2}$ fino a $4.4 \cdot 10^{-15}$ per $h = 10^{-7}$, ed è 0 o un'unità di arrotondamento per tutti gli $h$ più piccoli. L'@exr:qdr-complex-step-error rende rigoroso il ragionamento.

```go file=examples/C1/quad/quad.go region=complex-step
return imag(f(complex(x, h))) / h
```

Per $f(z) = z^{2}$ in $x = 3$ si ha $\operatorname{Im}(3 + ih)^{2}/h = 6h/h = 6$ per ogni $h$: la formula è esatta per i polinomi di secondo grado.

::: pitfall pit:qdr-complex-step-code
Il passo complesso richiede che il programma per $f$ calcoli una funzione analitica di $z$. Un programma che usa $\lvert z \rvert$, $\bar{z}$, o un confronto come `if x > 0` sulla variabile complessa rovina tutto. Per esempio $f(z) = z \bar{z}$ vale $x^{2}$ sull'asse reale, ma il passo complesso restituisce $0$ invece di $2x$. Usa al suo posto $z^{2}$.
:::

::: check chk:qdr-differences
1. Usa la @prop:qdr-central-error per prevedere l'errore della differenza in avanti per $e^{x}$ in $1$ con $h = 10^{-3}$.
2. Perché la differenza centrale per $e^{x}$ in $1$ è peggiore con $h = 10^{-12}$ che con $h = 10^{-4}$?
3. Calcola il passo complesso per $f(z) = z^{3}$ in $x = 1$ con $h = 0.1$ e confrontalo con $f'(1) = 3$.
:::
