---
title: Famiglie equicontinue
source: content/N3-real-analysis/10-arzela-ascoli/01-asc-equicontinuous.md
source_hash: "ca491ad5"
translator: agent
reviewed_by: ""
---

Un insieme chiuso e limitato di $C[0, 1]$ non è sempre compatto (@cor:nsp-compact-ball). Le funzioni $x^n$ mostrano che cosa non funziona. Appartengono tutte alla palla unitaria chiusa e convergono puntualmente, a $0$ su $[0, 1)$ e a $1$ in $1$. Questo limite non è continuo, quindi nessuna sottosuccessione converge uniformemente. La @fig:asc-power-functions mostra la causa: vicino a $x = 1$ i grafici diventano sempre più ripidi al crescere di $n$.

::: figure fig:asc-power-functions {fig=n3-asc-power-functions width=0.55}
Le funzioni $x^n$ su $[0, 1]$ per $n = 2, 5, 12, 30$ e $80$. Tutte assumono il valore $1$ in $x = 1$. Sulla striscia colorata $[1 - \delta, 1]$ con $\delta = 0.1$, le ultime funzioni salgono da quasi $0$ a $1$. Con un $\delta$ più piccolo succede lo stesso per $n$ più grande.
:::

In $1$ il $\delta$ relativo a un dato $\varepsilon$ si rimpicciolisce al crescere di $n$. La condizione che lo esclude chiede un solo $\delta$ che valga per tutte le funzioni della famiglia.

## Definizioni

Siano $X$ e $Y$ spazi metrici e sia $\mathcal{F}$ un insieme di applicazioni $X \to Y$. Chiamiamo $\mathcal{F}$ una famiglia di applicazioni.

::: definition def:asc-equicontinuous-at (Equicontinuità in un punto)
La famiglia $\mathcal{F}$ è **equicontinua** nel punto $x_0 \in X$ quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ d_Y(f(x), f(x_0)) < \varepsilon \qquad \text{per ogni } f \in \mathcal{F} \text{ e ogni } x \in X \text{ con } d_X(x, x_0) < \delta . $$ {#eq:asc-equicontinuous-at}
:::

::: lean def:asc-equicontinuous-at
:::

::: definition def:asc-equicontinuous (Famiglia equicontinua)
La famiglia $\mathcal{F}$ è una **famiglia equicontinua** quando è equicontinua in ogni punto di $X$.
:::

::: lean def:asc-equicontinuous
:::

Il numero $\delta$ nell'@eq:asc-equicontinuous-at può dipendere da $\varepsilon$ e da $x_0$, ma non da $f$. Ogni applicazione di una famiglia equicontinua è continua. Una successione $(f_n)$ è equicontinua quando lo è la famiglia $\{ f_n : n \ge 1 \}$. Quando $\delta$ non dipende nemmeno da $x_0$, si ottiene la forma uniforme.

::: definition def:asc-uniformly-equicontinuous (Famiglia uniformemente equicontinua)
La famiglia $\mathcal{F}$ è **uniformemente equicontinua** quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ d_Y(f(x), f(x')) < \varepsilon \qquad \text{per ogni } f \in \mathcal{F} \text{ e ogni } x, x' \in X \text{ con } d_X(x, x') < \delta . $$ {#eq:asc-uniformly-equicontinuous}
:::

::: lean def:asc-uniformly-equicontinuous
:::

Nella terminologia della @def:mcont-modulus, la famiglia è uniformemente equicontinua esattamente quando $\sup_{f \in \mathcal{F}} \omega_f(\delta) \to 0$ per $\delta \to 0$. Le applicazioni hanno quindi un modulo di continuità in comune. La @fig:asc-equicontinuous-delta mostra tre funzioni con pendenze al più $1$. Una scatola di larghezza $2\delta$ e altezza $2\varepsilon$, con $\delta = \varepsilon$, contiene ciascun grafico in ogni punto.

::: figure fig:asc-equicontinuous-delta {fig=n3-asc-equicontinuous-delta width=0.7}
Tre funzioni $0.6 \sin(1.5 x + c) + 0.9 c$ per $c = 0, 1, 2$, con pendenze al più $1$. Nei punti $x_0$ e $x_1$ ogni grafico ha attorno a sé una scatola di larghezza $2\delta$ e altezza $2\varepsilon$, con $\varepsilon = 0.3$ e $\delta = \varepsilon$. Ogni grafico esce dalla scatola per i due lati verticali. Lo stesso $\delta$ vale per ogni funzione e per ogni punto.
:::

::: example ex:asc-equicontinuous (Famiglie equicontinue e non equicontinue)
1. Una famiglia finita di applicazioni continue è equicontinua. In $x_0$ si prende il minore dei numeri $\delta$ delle applicazioni della famiglia.
2. Le funzioni $f_n(x) = x^n$ su $[0, 1]$ sono equicontinue in ogni punto $x_0 < 1$, ma non in $1$. Sia $q = (1 + x_0)/2$. Su $[0, q]$ il teorema di Lagrange dà $|x^n - x_0^n| \le n q^{n-1} |x - x_0|$. I numeri $n q^{n-1}$ tendono a $0$, quindi hanno un maggiorante $C$. Per $\delta = \min(\varepsilon/C, q - x_0)$ la condizione dell'@eq:asc-equicontinuous-at vale per ogni $n$. In $x_0 = 1$, sia $\delta > 0$ e prendiamo $n > 1/\delta$ e $x = 1 - \tfrac1n$. Allora $|x - 1| < \delta$ e $1 - x^n \ge 1 - e^{-1} > \tfrac12$, poiché $(1 - \tfrac1n)^n \le e^{-1}$. Quindi per $\varepsilon = \tfrac12$ non esiste alcun $\delta$.
3. Le funzioni $f_n(x) = \sin(nx)$ su $[0, \pi]$ non sono equicontinue in alcun punto (@exr:asc-equicontinuous-or-not). Le funzioni $\sin(x + n)$ su $\mathbb{R}$ hanno pendenze al più $1$, quindi sono uniformemente equicontinue per la proposizione seguente.
:::

## Famiglie di Lipschitz

Gli esempi suggeriscono un criterio che usa le pendenze.

::: proposition prop:asc-lipschitz-family (Famiglie con un'unica costante di Lipschitz)
Sia $L \ge 0$ e supponiamo che ogni applicazione $f \in \mathcal{F}$ soddisfi $d_Y(f(x), f(x')) \le L \, d_X(x, x')$ per ogni $x, x' \in X$. Allora $\mathcal{F}$ è uniformemente equicontinua. In particolare, una famiglia di funzioni derivabili su un intervallo con $|f'| \le L$ per ogni $f$ è uniformemente equicontinua.
:::

::: proof
Sia $\varepsilon > 0$ e $\delta = \varepsilon/(L + 1)$. Se $d_X(x, x') < \delta$, allora $d_Y(f(x), f(x')) \le L\delta < \varepsilon$ per ogni $f \in \mathcal{F}$. Per le funzioni derivabili su un intervallo, il teorema di Lagrange dà $|f(x) - f(x')| \le L |x - x'|$.
:::

::: lean prop:asc-lipschitz-family
:::

Per ogni $g \in C[a, b]$ con $\lVert g \rVert_\infty \le 1$ la funzione $F_g(x) = \int_a^x g$ soddisfa $|F_g(x) - F_g(x')| \le |x - x'|$. Quindi la famiglia delle funzioni $F_g$ è uniformemente equicontinua. Inoltre una soluzione di $y' = f(t, y)$ con $|f| \le M$ ha pendenze al più $M$, quindi le soluzioni di un'equazione di questo tipo formano una famiglia uniformemente equicontinua. La @sec:asc-peano usa questo fatto.

## Spazi compatti

Su uno spazio compatto ogni applicazione continua è uniformemente continua (@thm:mcont-heine-cantor). Lo stesso ragionamento vale per le famiglie.

::: theorem thm:asc-uniform-equicontinuity (L'equicontinuità su uno spazio compatto è uniforme)
Sia $K$ uno spazio metrico compatto e sia $\mathcal{F}$ una famiglia equicontinua di applicazioni $K \to Y$. Allora $\mathcal{F}$ è uniformemente equicontinua.
:::

::: proof
Supponiamo il contrario. Allora esiste un $\varepsilon > 0$ tale che nessun $\delta$ soddisfa l'@eq:asc-uniformly-equicontinuous. Con $\delta = \tfrac1n$ si ottengono punti $x_n, x_n' \in K$ e applicazioni $f_n \in \mathcal{F}$ tali che
$$ d(x_n, x_n') < \tfrac1n \qquad \text{e} \qquad d(f_n(x_n), f_n(x_n')) \ge \varepsilon . $$
Lo spazio $K$ è sequenzialmente compatto (@thm:cpt-sequential-equivalence), quindi una sottosuccessione $x_{n_k}$ converge a un punto $x \in K$. Allora anche $x_{n_k}' \to x$. L'equicontinuità in $x$ fornisce un $\delta > 0$ con $d(f(z), f(x)) < \varepsilon/2$ per ogni $f \in \mathcal{F}$ e ogni $z$ con $d(z, x) < \delta$. Per $k$ abbastanza grande sia $x_{n_k}$ sia $x_{n_k}'$ distano da $x$ meno di $\delta$, e la disuguaglianza triangolare dà $d(f_{n_k}(x_{n_k}), f_{n_k}(x_{n_k}')) < \varepsilon$. Questa è una contraddizione.
:::

::: lean thm:asc-uniform-equicontinuity
:::

::: check chk:asc-equicontinuous
1. La famiglia di tutte le funzioni costanti su $\mathbb{R}$ è equicontinua? È limitata?
2. La famiglia $\{ x \mapsto cx : |c| \le 3 \}$ di funzioni su $\mathbb{R}$ è uniformemente equicontinua? La famiglia $\{ x \mapsto cx : c \in \mathbb{R} \}$ è equicontinua in $0$?
3. Dimostra che le funzioni $f_n(x) = x/n$ su $\mathbb{R}$ formano una famiglia uniformemente equicontinua, benché nessun numero limiti tutti i loro valori.
:::
