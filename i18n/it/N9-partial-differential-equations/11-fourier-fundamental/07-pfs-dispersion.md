---
title: La dispersione
source: content/N9-partial-differential-equations/11-fourier-fundamental/07-pfs-dispersion.md
source_hash: "8fc255b4"
translator: agent
reviewed_by: ""
---

## Onde piane

Sostituisci $u(x, t) = e^{i(k \cdot x - \omega t)}$ in un'equazione a coefficienti costanti, con $k \in \mathbb{R}^n$ e $\omega \in \mathbb{C}$. Ogni $\partial_{x_l}$ dà il fattore $ik_l$ e ogni $\partial_t$ il fattore $-i\omega$.

::: definition def:pfs-dispersion (Relazione di dispersione)
Sia $P(\partial_x, \partial_t)$ un operatore a coefficienti costanti su $\mathbb{R}^n \times \mathbb{R}$. La sua **relazione di dispersione** è l'equazione $P(ik, -i\omega) = 0$ tra il vettore d'onda $k \in \mathbb{R}^n$ e la frequenza $\omega$. Sia $\omega(k)$ una sua soluzione reale e differenziabile. Per $k \ne 0$ la *velocità di fase* è $\frac{\omega(k)}{|k|}$, e la *velocità di gruppo* è il gradiente $\nabla\omega(k)$. Per $n = 1$ la velocità di gruppo è $\omega'(k)$.
:::

::: lean def:pfs-dispersion
:::

I fronti d'onda si muovono nella direzione di $k$ con la velocità di fase. Qui $k = 2\pi\xi$ nella notazione della trasformata. La @fig:pfs-dispersion mostra cinque equazioni sulla retta:

| Equazione | Relazione | Velocità di fase | Velocità di gruppo |
| --- | --- | --- | --- |
| Trasporto, $u_t + cu_x = 0$ | $\omega = ck$ | $c$ | $c$ |
| Onde, $u_{tt} = u_{xx}$ | $\omega^2 = k^2$ | $\pm 1$ | $\pm 1$ |
| Klein-Gordon, $u_{tt} = u_{xx} - \mu^2 u$ | $\omega^2 = k^2 + \mu^2$ | $\frac{\omega}{k}$ | $\frac{k}{\omega}$ |
| Schrödinger, $iu_t + u_{xx} = 0$ | $\omega = k^2$ | $k$ | $2k$ |
| Korteweg-de Vries lineare, $u_t + u_x + u_{xxx} = 0$ | $\omega = k - k^3$ | $1 - k^2$ | $1 - 3k^2$ |

Le velocità di fase nella tabella sono $\frac{\omega}{k}$ con il segno della direzione. Nelle prime due righe non dipendono da $k$. Nelle altre le onde con $k$ diverso si separano, e questo si chiama *dispersione*. Per l'equazione del calore $\omega = -ik^2$ non è reale. L'onda si smorza e niente si propaga.

::: figure fig:pfs-dispersion {fig=n9-pfs-dispersion width=0.75}
Il ramo $\omega \ge 0$, oppure l'unico ramo, delle cinque relazioni: trasporto con $c = \frac12$, onde, Klein-Gordon con $\mu = 1$, Schrödinger e Korteweg-de Vries lineare. La pendenza di una curva è la velocità di gruppo, e la pendenza della retta dall'origine al punto è la velocità di fase. L'ultima curva ha pendenza $0$ in $k = \frac{1}{\sqrt3} = 0.577$.
:::

## Perché i pacchetti si muovono con la derivata

Considera una somma di onde con $k$ vicino a un $k_0$ fissato, sulla retta, $u(x, t) = \int_{\mathbb{R}} a(k) \, e^{i(kx - \omega(k)t)} \, dk$, dove $a$ e $k^2 a$ sono integrabili. Poni $\omega_0 = \omega(k_0)$, $\omega_0' = \omega'(k_0)$ e $A(y) = \int a(k_0 + q) e^{iqy} \, dq$. Se sostituisci $\omega(k_0 + q)$ con $\omega_0 + \omega_0' q$, ottieni
$$ u(x, t) \approx e^{i(k_0 x - \omega_0 t)} \, A(x - \omega_0' t) . $$ {#eq:pfs-packet}
I fronti nel primo fattore si muovono con la velocità di fase $\frac{\omega_0}{k_0}$. L'inviluppo $|A|$ si muove con la velocità di gruppo $\omega_0'$ (@fig:pfs-packet). Questa è un'approssimazione, e possiamo stimare l'errore. Se $|\omega''| \le M$, la formula di Taylor e $|e^{i\alpha} - 1| \le |\alpha|$ mostrano che i due membri differiscono al più di $\frac{M|t|}{2} \int |a(k_0 + q)| \, q^2 \, dq$. Quindi la formula vale per un tempo lungo se $a$ è concentrata vicino a $k_0$. Più tardi l'inviluppo si allarga (@ex:fpde-packet).

::: figure fig:pfs-packet {fig=n9-pfs-packet width=0.95}
Un pacchetto dell'equazione di Klein-Gordon con $\mu = 4$, $k_0 = 3$, $\omega_0 = 5$ e inviluppo $e^{-x^2/8}$ per $t = 0$, cioè $a(k) = \sqrt{2/\pi} \, e^{-2(k-3)^2}$. Le curve sono $\operatorname{Re} u$ agli istanti $0$, $4$ e $8$, calcolate dall'integrale. L'inviluppo tratteggiato è $|A(x - 0.6t)|$ dell'approssimazione (@eq:pfs-packet). Il punto segna un fronte, che si muove circa con la velocità di fase $\frac53$ e attraversa il pacchetto. Per $t = 8$ il valore esatto $|u|$ ha massimo $0.984$ invece di $1$.
:::

## L'equazione di Klein-Gordon

Sia $\mu > 0$. L'**equazione di Klein-Gordon** è
$$ u_{tt} = \Delta u - \mu^2 u . $$ {#eq:pfs-klein-gordon}
Descrive una corda che delle molle riportano alla posizione di riposo, e in fisica quantistica una particella libera di massa $\mu$, con velocità della luce $1$. Poni $\omega(k) = \sqrt{|k|^2 + \mu^2}$ per $k \in \mathbb{R}^n$.

::: proposition prop:pfs-klein-gordon (L'equazione di Klein-Gordon)
1. Per $k \ne 0$ la velocità di fase $\frac{\omega(k)}{|k|}$ è maggiore di $1$. La velocità di gruppo $\nabla\omega(k) = \frac{k}{\omega(k)}$ ha modulo minore di $1$, e il prodotto delle due velocità è $1$.
2. Siano $g, h \in \mathcal{S}(\mathbb{R}^n)$ e poni $\omega = \omega(2\pi\xi)$. Allora
$$ \hat u(\xi, t) = \cos(\omega t) \, \hat g(\xi) + \frac{\sin(\omega t)}{\omega} \, \hat h(\xi) $$ {#eq:pfs-klein-gordon-solution}
è la trasformata in $x$ di una soluzione liscia dell'@eq:pfs-klein-gordon con $u = g$ e $u_t = h$ per $t = 0$. È l'unica soluzione di classe $C^2$ su $\mathbb{R}^n \times \mathbb{R}$ con questi dati e con la proprietà seguente: le funzioni $u$, $u_t$, $u_{tt}$ e le derivate di $u$ in $x$ fino all'ordine $2$ decrescono rapidamente. Per ogni $T$ sono in modulo al più $C_T(1 + |x|)^{-n-1}$ per $|t| \le T$, con una costante $C_T$.
3. L'energia $\frac12 \int_{\mathbb{R}^n} \big( |u_t|^2 + |\nabla u|^2 + \mu^2|u|^2 \big) \, dx$ di questa soluzione non dipende da $t$.
:::

::: proof
*Parte 1.* Vale $\omega > |k|$, e la derivata di $\sqrt{|k|^2 + \mu^2}$ è $\frac{k}{\omega}$.

*Parte 2.* Le funzioni $\cos(\omega t)$ e $\frac{\sin(\omega t)}{\omega}$ e tutte le loro derivate in $\xi$ e $t$ sono al più $C(1 + |\xi|)^N$ per $|t| \le T$, con $C$ e $N$ che dipendono da $T$ e dalla derivata. Quindi $\hat u(\cdot, t)$ e le sue derivate in $t$ sono funzioni di Schwartz, con seminorme limitate per $|t| \le T$. La trasformata inversa conserva queste maggiorazioni (@thm:ftr-schwartz-invariant e @thm:ftr-inversion), quindi lo stesso vale per $u(\cdot, t)$, e $u$ ha la proprietà nell'enunciato. Poiché $\hat u_{tt} = -\omega^2 \hat u = -(4\pi^2|\xi|^2 + \mu^2)\hat u$, l'equazione vale.

Sia $u$ una qualsiasi soluzione con la proprietà. La maggiorante è integrabile su $\mathbb{R}^n$. Quindi possiamo prendere la trasformata dell'equazione e derivare due volte in $t$ sotto il segno di integrale. Per la @prop:ftr-derivative $\hat u_{tt} = -\omega^2\hat u$ per ogni $\xi$, con $\hat u = \hat g$ e $\hat u_t = \hat h$ per $t = 0$. L'unica soluzione è quella dell'@eq:pfs-klein-gordon-solution, e $\hat u$ determina $u$.

*Parte 3.* Per il teorema di Plancherel (@thm:plch-plancherel) l'energia è $\frac12 \int (|\hat u_t|^2 + \omega^2|\hat u|^2) \, d\xi$. Per ogni $\xi$ la funzione integranda è costante in $t$: per la formula è $\omega^2|\hat g|^2 + |\hat h|^2$ a ogni istante.
:::

::: lean prop:pfs-klein-gordon
:::

I fronti d'onda si muovono più velocemente della luce. I segnali no. Per $n = 1$ e $n = 2$ poni $v(x, y, t) = u(x, t) \cos \mu y$ con una variabile aggiuntiva $y$. Allora $v_{tt} - v_{yy} - \Delta v = (u_{tt} - \Delta u + \mu^2 u) \cos \mu y = 0$. Quindi $v$ risolve l'equazione delle onde in $n + 1$ dimensioni, e per la @prop:pwv-huygens $u(x, t)$ dipende solo dai dati a distanza al più $|t|$ da $x$.

::: example ex:pfs-group-speed (Fronti d'onda, pacchetti ed energia)
Sia $n = 1$, $\mu = 4$ e $k = 3$. Allora $\omega = 5$. La velocità di fase è $\frac53$ e la velocità di gruppo è $\frac35$. In fisica $\omega$ è l'energia e $k$ è la quantità di moto, a meno di una costante, e $\frac k\omega$ è la velocità di una particella di massa $\mu$.
:::

::: check chk:pfs-dispersion
1. Trova la relazione di dispersione della barra, $u_{tt} + u_{xxxx} = 0$, e le sue due velocità.
2. Per quali $k$ un pacchetto dell'equazione di Korteweg-de Vries lineare si muove verso sinistra?
3. Qual è la velocità di gruppo dell'equazione di Klein-Gordon per $k \to 0$ e $|k| \to \infty$?
:::
