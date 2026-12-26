---
title: La semiretta
source: content/N9-partial-differential-equations/05-heat-equation/04-pht-half-line.md
source_hash: "8879adcd"
translator: agent
reviewed_by: ""
---

## Riflessione

Una lunga barra occupa la semiretta $x > 0$ e ha dato iniziale $g$. Il suo estremo $x = 0$ è mantenuto alla temperatura $0$. Prolunga $g$ a tutta la retta come funzione dispari, con $g(-y) = -g(y)$. Allora per ogni goccia di calore in $y > 0$ c'è una goccia di freddo in $-y$, la sua riflessione, e in $x = 0$ i loro effetti si cancellano.

::: proposition prop:pht-half-line (Una parete a temperatura fissa) {lean="none: needs the solution of the Cauchy problem for the heat equation with odd extension, which Mathlib does not have"}
Sia $g$ limitata e misurabile su $(0, \infty)$ e per $x \ge 0$ e $t > 0$ sia
$$ u(x, t) = \int_0^\infty \big( K_t(x - y) - K_t(x + y) \big) g(y) \, dy . $$ {#eq:pht-half-line}
Allora $u$ è continua su $[0, \infty) \times (0, \infty)$ con $u(0, t) = 0$. È regolare su $(0, \infty) \times (0, \infty)$, dove risolve $u_t = u_{xx}$. Se $g$ è continua in $x_0 > 0$, allora $u(x, t) \to g(x_0)$ per $(x, t) \to (x_0, 0)$. Per $g = 1$,
$$ u(x, t) = \operatorname{erf}\Big( \frac{x}{\sqrt{4t}} \Big) . $$ {#eq:pht-wall}
:::

::: proof
Sia $\tilde g(y) = g(y)$ per $y > 0$, $\tilde g(y) = -g(-y)$ per $y < 0$ e $\tilde g(0) = 0$. Allora $\tilde g$ è limitata e misurabile, e
$$ (K_t * \tilde g)(x) = \int_0^\infty K_t(x - y) g(y) \, dy - \int_{-\infty}^0 K_t(x - y) g(-y) \, dy . $$
La sostituzione $y \to -y$ nell'ultimo integrale dà l'@eq:pht-half-line. Quindi $u$ è la restrizione della soluzione del @thm:pht-cauchy con dato $\tilde g$, e le parti 1 e 2 di quel teorema danno la regolarità, l'equazione e il limite. Per $x = 0$ i due nuclei sono uguali, quindi $u(0, t) = 0$.

Per $g = 1$ l'integrale è $\int_{-\infty}^x K_t(z) \, dz - \int_x^\infty K_t(z) \, dz$. Poiché $K_t$ è pari, questo dà $\int_{-x}^x K_t(z) \, dz = \operatorname{erf}\big( \frac{x}{\sqrt{4t}} \big)$.
:::

La funzione dell'@eq:pht-wall è una soluzione di similitudine con $\alpha = 0$. Per linearità, un corpo con dato iniziale $T_0$ la cui parete è mantenuta a $T_1$ da $t = 0$ in poi ha temperatura
$$ T_1 + (T_0 - T_1) \operatorname{erf}\Big( \frac{x}{\sqrt{4kt}} \Big) , $$ {#eq:pht-wall-general}
ora con diffusività $k$. Il suo gradiente sulla parete è $\frac{T_0 - T_1}{\sqrt{\pi k t}}$, poiché $\operatorname{erf}'(0) = \frac{2}{\sqrt\pi}$. Per un estremo isolato, dove $u_x(0, t) = 0$, usa il prolungamento pari e la somma dei due nuclei (@exr:pht-odd).

## L'età della Terra

In una miniera la temperatura aumenta con la profondità. Il calore esce dalla Terra, quindi la Terra si raffredda. Nel 1862 William Thomson, in seguito Lord Kelvin, trasformò questo fatto in un orologio [@thomson1862]. Suppose che la Terra fosse stata un tempo roccia alla temperatura di fusione, ovunque la stessa, e che da allora la superficie si sia raffreddata.

::: example ex:pht-kelvin (L'età della Terra secondo Kelvin)
All'inizio la roccia sia a $T_0 = 3900 \, \mathrm{K}$ sopra la temperatura della superficie, con diffusività $k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$. Vicino alla superficie il gradiente misurato è $G = 1 \, \mathrm{K}$ ogni $27.4 \, \mathrm{m}$. Trattiamo la Terra come un semispazio con $T_1 = 0$. Allora $G = T_0/\sqrt{\pi k t}$ dalla formula del gradiente sulla parete, quindi
$$ t = \frac{T_0^2}{\pi k G^2} = \frac{(3900 \cdot 27.4)^2}{\pi \cdot 1.2 \cdot 10^{-6}} \, \mathrm{s} = 3.03 \cdot 10^{15} \, \mathrm{s} , $$
cioè $96$ milioni di anni. In questo tempo la lunghezza $\sqrt{4kt}$ è $121 \, \mathrm{km}$, piccola rispetto al raggio $6371 \, \mathrm{km}$ della Terra. Quindi trattarla come un semispazio era una buona approssimazione.

La Terra ha circa $4.5$ miliardi di anni, quasi $50$ volte di più. Il calcolo è corretto, ma il modello è sbagliato. Trascura il calore degli elementi radioattivi nella roccia, una sorgente $f > 0$ che nessuno conosceva nel 1862. Trascura anche che la roccia calda in profondità scorre lentamente e porta calore verso lo strato freddo vicino alla superficie. Questo mantiene grande il gradiente alla superficie. Dopo $4.5$ miliardi di anni il modello dà un gradiente di soli $5.3 \, \mathrm{K}$ per chilometro, invece dei $36.5$ misurati.
:::

## Una cantina

La temperatura della superficie sale e scende con le stagioni. Fino a che profondità se ne avverte l'effetto?

::: proposition prop:pht-cellar (Una temperatura superficiale periodica)
Sia $B$ un numero reale, siano $\omega, k > 0$ e poni $\beta = \sqrt{\frac{\omega}{2k}}$. La funzione
$$ u(x, t) = B e^{-\beta x} \cos(\omega t - \beta x) $$ {#eq:pht-cellar}
è limitata su $[0, \infty) \times \mathbb{R}$, risolve $u_t = k u_{xx}$ e ha valori $u(0, t) = B \cos \omega t$ sulla superficie.
:::

::: proof
Cerchiamo una soluzione $e^{i\omega t - \mu x}$ con un numero complesso $\mu$. L'equazione è soddisfatta se e solo se $i\omega = k\mu^2$. Poiché $(1 + i)^2 = 2i$, la radice con parte reale positiva è $\mu = (1 + i)\beta$. L'equazione è lineare a coefficienti reali, quindi la parte reale di $B e^{i\omega t - (1 + i)\beta x}$ è anch'essa una soluzione, ed è l'@eq:pht-cellar.
:::

::: lean prop:pht-cellar
:::

Alla profondità $x$ l'oscillazione è minore del fattore $e^{-\beta x}$ e arriva in ritardo di $\frac{\beta x}{\omega}$.

::: example ex:pht-cellar (L'onda annuale)
Sia ancora $k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$ e sia $\frac{2\pi}{\omega}$ un anno. L'oscillazione si riduce del fattore $e$ alla profondità $\frac1\beta = 3.5 \, \mathrm{m}$.

Supponi che la superficie oscilli di $12 \, \mathrm{K}$ attorno alla sua media. Alla profondità $\frac{\pi}{2\beta} = 5.5 \, \mathrm{m}$ l'oscillazione è $12 \, e^{-\pi/2} = 2.5 \, \mathrm{K}$, con un quarto d'anno di ritardo. A $\frac{\pi}{\beta} = 10.9 \, \mathrm{m}$ è $0.5 \, \mathrm{K}$, con mezzo anno di ritardo: la cantina è più calda in inverno. Per l'onda giornaliera $\frac1\beta$ è solo $0.18 \, \mathrm{m}$. La @fig:pht-cellar mostra l'onda annuale.
:::

::: figure fig:pht-cellar {fig=n9-pht-cellar width=0.95}
L'onda annuale @eq:pht-cellar con $B = 1$ e $\frac1\beta = 3.5 \, \mathrm{m}$. (a) La temperatura alle profondità $0$, $3.5$ e $7$ metri nell'arco di due anni. (b) La temperatura in funzione della profondità ai tempi $0$, $\frac14$, $\frac12$ e $\frac34$ di un anno, dove la superficie ha valori $1$, $0$, $-1$ e $0$, tra le curve $\pm e^{-\beta x}$. La profondità cresce verso il basso.
:::

Fourier trattò questo problema nel suo libro del 1822 [@fourier1822].

::: check chk:pht-half-line
1. Una parete spessa a $20$ gradi viene raffreddata sulla superficie a $0$ gradi da $t = 0$ in poi. Sia $k = 10^{-6} \, \mathrm{m^2/s}$. Qual è la temperatura alla profondità $0.1 \, \mathrm{m}$ dopo $10^4$ secondi? Usa $\operatorname{erf}(0.5) = 0.5205$.
2. L'età di Kelvin è proporzionale a una potenza di $T_0$. Quale? Quale età segue da $T_0 = 1950 \, \mathrm{K}$?
3. Per quale periodo la lunghezza di smorzamento $\frac1\beta$ è uguale a $35 \, \mathrm{m}$, con $k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$?
:::
