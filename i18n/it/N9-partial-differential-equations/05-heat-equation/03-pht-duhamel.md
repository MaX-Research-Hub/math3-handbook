---
title: Sorgenti
source: content/N9-partial-differential-equations/05-heat-equation/03-pht-duhamel.md
source_hash: "1015b30f"
translator: agent
reviewed_by: ""
---

## Una sorgente è una somma di partenze

Ora il calore viene prodotto all'interno del corpo, al tasso $f(x, t)$. Cerchiamo la soluzione di
$$ u_t = \Delta u + f \ \text{ per } t > 0 , \qquad u(x, 0) = 0 . $$ {#eq:pht-source}
In un breve intervallo di tempo da $s$ a $s + ds$ la sorgente aggiunge la temperatura $f(y, s) \, ds$ nel punto $y$. Questa quantità si diffonde come un dato iniziale al tempo $s$. Somma su tutti gli $y$ e $s$:
$$ u(x, t) = \int_0^t \int_{\mathbb{R}^n} K_{t-s}(x - y) f(y, s) \, dy \, ds . $$ {#eq:pht-duhamel}

::: definition def:pht-duhamel (Principio di Duhamel) {lean="none: an informal description of a method, not a definition to state"}
Il **principio di Duhamel** tratta un'equazione lineare di evoluzione con una sorgente $f$ e condizione iniziale $0$. Dice che la soluzione è l'integrale rispetto a $s$ delle soluzioni senza sorgente che partono al tempo $s$ con i dati $f(\cdot, s)$.
:::

Per i sistemi lineari di equazioni differenziali ordinarie questa è la variazione delle costanti (@thm:lsys-variation-constants). La @fig:pht-duhamel illustra il principio con quattro partenze.

::: figure fig:pht-duhamel {fig=n9-pht-duhamel width=0.8}
La sorgente $f(x, s) = e^{-x^2}$ per $0 \le s \le 2$, e la temperatura per $t = 2$. La sorgente è sostituita da quattro partenze con dati $\frac12 e^{-x^2}$ ai tempi $s = \frac14, \frac34, \frac54, \frac74$. Le curve sottili sono le somme della prima, delle prime due, delle prime tre e di tutte e quattro le partenze. La curva spessa è la temperatura esatta dell'@eq:pht-duhamel. In $x = 0$ le quattro partenze danno $0.984$, e il valore esatto è $1$.
:::

::: example ex:pht-duhamel (Due sorgenti)
Sia $n = 1$. Per $f(x, t) = \cos x$ la partenza $\cos x$ del tempo $s$ è diventata $e^{-(t - s)} \cos x$. Quindi $u(x, t) = \int_0^t e^{-(t-s)} \, ds \, \cos x = (1 - e^{-t}) \cos x$.

Per $f(x, t) = e^{-x^2}$, l'@eq:pht-gaussian-solution dà $u(0, t) = \int_0^t \frac{dr}{\sqrt{1 + 4r}} = \frac12 \big( \sqrt{1 + 4t} - 1 \big)$ con $r = t - s$. Per $t = 2$ questo vale $1$. La temperatura in $0$ cresce senza limite, come $\sqrt t$.
:::

## La dimostrazione

Vale $\int |\partial_t K_r(z)| \, dz = \frac{c}{r}$ con una costante $c > 0$, e $\frac1r$ non è integrabile vicino a $r = 0$. Quindi non possiamo derivare due volte l'@eq:pht-duhamel sotto il segno di integrale, e spostiamo una derivata su $f$. Le derivate prime del nucleo sono integrabili fino a $r = 0$:
$$ \int_{\mathbb{R}^n} |\partial_{z_i} K_r(z)| \, dz = \frac{1}{2r} \int_{\mathbb{R}^n} |z_i| K_r(z) \, dz = \frac{1}{\sqrt{\pi r}} . $$ {#eq:pht-kernel-gradient}
Infatti, dopo l'integrazione sulle altre variabili, l'ultimo integrale è $2 \int_0^\infty \frac{z}{\sqrt{4\pi r}} e^{-z^2/(4r)} \, dz = \frac{4r}{\sqrt{4\pi r}}$.

::: theorem thm:pht-duhamel (Formula di Duhamel) {lean="none: Mathlib has no Duhamel formula and no differentiation of the parameter integral of a heat convolution"}
Sia $f$ continua e limitata su $\mathbb{R}^n \times [0, \infty)$, con derivate parziali $f_{x_1}, \dots, f_{x_n}$ continue e limitate. Sia $u$ data dall'@eq:pht-duhamel per $t > 0$, e sia $u(x, 0) = 0$.

1. $u$ è continua su $\mathbb{R}^n \times [0, \infty)$, e $|u(x, t)| \le t \sup |f|$.
2. Le derivate $u_t$, $u_{x_i}$ e $u_{x_i x_j}$ esistono e sono continue su $\mathbb{R}^n \times (0, \infty)$.
3. $u_t = \Delta u + f$ su $\mathbb{R}^n \times (0, \infty)$.
:::

::: proof
Sia $|f| \le F$ e $|f_{x_i}| \le F_1$ per ogni $i$. Il piano. I passi da 1 a 3 maggiorano $u$ e trattano le sue derivate in $x$, con una derivata sul nucleo e una su $f$. Il passo 4 elimina l'ultimo breve intervallo di tempo $\varepsilon$, calcola la derivata in $t$ e fa tendere $\varepsilon \to 0$.

Passo 1. Per $0 \le s < t$ sia
$$ h(x, t, s) = \int_{\mathbb{R}^n} K_{t-s}(x - y) f(y, s) \, dy = \int_{\mathbb{R}^n} K_{t-s}(z) f(x - z, s) \, dz . $$ {#eq:pht-one-start}
Questa è la soluzione che parte al tempo $s$ con i dati $f(\cdot, s)$. Per la parte 4 del @thm:pht-cauchy, $|h| \le F$. Quindi $u(x, t) = \int_0^t h(x, t, s) \, ds$ soddisfa $|u| \le tF$, e questo mostra anche che $u$ è continua nei punti con $t = 0$.

Passo 2. Nella seconda forma di $h$ possiamo derivare sotto il segno di integrale, poiché $|f_{x_i}| \le F_1$ e $K_{t-s}$ è integrabile. Quindi
$$ h_{x_i}(x, t, s) = \int_{\mathbb{R}^n} K_{t-s}(x - y) f_{x_i}(y, s) \, dy , \qquad |h_{x_i}| \le F_1 . $$
Anche questa è della forma del @thm:pht-cauchy, con i dati limitati e continui $f_{x_i}(\cdot, s)$. Quindi
$$ h_{x_i x_j}(x, t, s) = \int_{\mathbb{R}^n} \partial_{x_j} K_{t-s}(x - y) \, f_{x_i}(y, s) \, dy , \qquad |h_{x_i x_j}| \le \frac{F_1}{\sqrt{\pi(t - s)}} $$ {#eq:pht-second-derivative}
per l'@eq:pht-kernel-gradient. Entrambe le maggiorazioni sono integrabili su $0 < s < t$ e non dipendono da $x$. Per il @thm:mct-parameter-derivative, usato due volte, $u_{x_i} = \int_0^t h_{x_i} \, ds$ e $u_{x_i x_j} = \int_0^t h_{x_i x_j} \, ds$.

Passo 3. Poni $r = t - s$ e $z = x - y$. Allora
$$ u_{x_i x_j}(x, t) = \int_0^\infty \int_{\mathbb{R}^n} \mathbf{1}_{\{r < t\}} \, \partial_{z_j} K_r(z) \, f_{x_i}(x - z, t - r) \, dz \, dr . $$
Sia $t \le T$. La funzione integranda è al più $F_1 \, |\partial_{z_j} K_r(z)|$ per $r < T$ e $0$ per $r \ge T$. Questa funzione è integrabile, poiché il suo integrale è $F_1 \int_0^T \frac{dr}{\sqrt{\pi r}} = 2F_1 \sqrt{T/\pi}$. Per $(r, z)$ fissi con $r \ne t_0$, la funzione integranda è continua in $(x, t)$ in $(x_0, t_0)$. Quindi $u_{x_i x_j}$ è continua per il @thm:mct-parameter-continuity. Lo stesso ragionamento con $K_r$ al posto di $\partial_{z_j} K_r$ dà la continuità di $u$ e $u_{x_i}$.

Passo 4. Fissa $0 < t_0 < T$, sia $0 < \varepsilon < t_0$, e per $t_0 \le t \le T$ poni $u_\varepsilon(x, t) = \int_0^{t - \varepsilon} h(x, t, s) \, ds$. Qui $t - s \ge \varepsilon$, quindi il nucleo non ha singolarità. Per il @thm:pht-cauchy $h_t = \Delta h$, con il laplaciano in $x$. Le funzioni $h$ e $h_t$ sono continue in $(t, s)$ per $s \le t - \varepsilon$, per la convergenza dominata con la maggiorazione dell'@eq:pht-envelope. Quindi possiamo derivare sotto il segno di integrale, e la regola della catena, per l'estremo di integrazione e per la funzione integranda, dà
$$ \partial_t u_\varepsilon(x, t) = h(x, t, t - \varepsilon) + \int_0^{t - \varepsilon} \Delta h(x, t, s) \, ds . $$ {#eq:pht-cut-derivative}

Ora fai tendere $\varepsilon \to 0$, con $x$ fissato. Per l'@eq:pht-second-derivative l'integrale differisce da $\int_0^t \Delta h \, ds = \Delta u(x, t)$ per al più $nF_1 \int_0^\varepsilon \frac{dr}{\sqrt{\pi r}} = 2nF_1 \sqrt{\varepsilon/\pi}$. Il primo termine è $\int_{\mathbb{R}^n} K_\varepsilon(z) f(x - z, t - \varepsilon) \, dz$. Tende a $f(x, t)$ uniformemente per $t_0 \le t \le T$. Per vederlo, usa la continuità uniforme di $f$ su un compatto per $|z| \le \delta$, e la maggiorazione $2F \int_{|z| > \delta} K_\varepsilon \, dz$ per il resto, come nell'@eq:pht-near-far.

Quindi $\partial_t u_\varepsilon \to \Delta u + f$ uniformemente su $[t_0, T]$, e $|u_\varepsilon - u| \le \varepsilon F$. Per il @thm:uniform-limit-derivative, $u_t$ esiste ed è $\Delta u + f$. Questa funzione è continua per il Passo 3.
:::

Se $f$ è solo continua, $u$ potrebbe non avere derivate seconde. La formula serve allora come definizione di soluzione in un senso più debole.

Sia $g$ come nel @thm:pht-cauchy e continua, sia $0 < T < T_a$, e sia $f$ come nel @thm:pht-duhamel. Per linearità, per $t \le T$ la somma dell'@eq:pht-solution e dell'@eq:pht-duhamel risolve $u_t = \Delta u + f$ con $u(x, 0) = g(x)$.

::: check chk:pht-duhamel
1. Risolvi $u_t = u_{xx} + e^{-t} \cos x$ con $u(x, 0) = 0$.
2. In quale punto della dimostrazione si usa che $f_{x_i}$ è limitata?
3. La sorgente $f(x, t) = 1$ dà $u = t$. Quali termini dell'@eq:pht-cut-derivative non sono $0$ in questo caso?
:::
