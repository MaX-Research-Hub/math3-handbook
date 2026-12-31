---
title: Le equazioni di Gauss e di Codazzi-Mainardi
source: content/G3-curves-and-surfaces/07-theorema-egregium/02-egr-compatibility.md
source_hash: "5f2bcd8a"
translator: agent
reviewed_by: ""
---

Le equazioni di Frenet di una curva valgono per qualsiasi curvatura e torsione, e il @thm:scv-fundamental costruisce una curva a partire da due funzioni qualsiasi di questo tipo. Per le superfici questo non vale. Le sei funzioni $E$, $F$, $G$, $e$, $f$, $g$ non si possono scegliere liberamente, perché le derivate terze di $\mathbf{x}$ non devono dipendere dall'ordine di derivazione. Questa sezione trasforma questa condizione in tre equazioni.

## Derivate miste del triedro

Per il @thm:schwarz, applicato a ogni coordinata di $\mathbf{x}_u$ e di $\mathbf{x}_v$,
$$ (\mathbf{x}_{uu})_v = (\mathbf{x}_{uv})_u , \qquad (\mathbf{x}_{uv})_v = (\mathbf{x}_{vv})_u . $$ {#eq:egr-mixed}
Sviluppiamo tutti e due i membri con l'@eq:egr-frame e l'@eq:gmap-weingarten. Per la prima equazione, la regola del prodotto dà
$$ (\mathbf{x}_{uu})_v = (\Gamma^1_{11})_v\,\mathbf{x}_u + \Gamma^1_{11}\,\mathbf{x}_{uv} + (\Gamma^2_{11})_v\,\mathbf{x}_v + \Gamma^2_{11}\,\mathbf{x}_{vv} + e_v\,\mathbf{N} + e\,\mathbf{N}_v , $$
$$ (\mathbf{x}_{uv})_u = (\Gamma^1_{12})_u\,\mathbf{x}_u + \Gamma^1_{12}\,\mathbf{x}_{uu} + (\Gamma^2_{12})_u\,\mathbf{x}_v + \Gamma^2_{12}\,\mathbf{x}_{uv} + f_u\,\mathbf{N} + f\,\mathbf{N}_u . $$
Ora scriviamo $\mathbf{x}_{uu}$, $\mathbf{x}_{uv}$, $\mathbf{x}_{vv}$ con l'@eq:egr-frame, e $\mathbf{N}_u = a_{11}\mathbf{x}_u + a_{21}\mathbf{x}_v$, $\mathbf{N}_v = a_{12}\mathbf{x}_u + a_{22}\mathbf{x}_v$. Allora tutti e due i membri sono combinazioni di $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$. Questi tre vettori formano una base, quindi i coefficienti nei due membri sono uguali. I coefficienti di $\mathbf{x}_v$ e di $\mathbf{N}$ danno i due teoremi di questa sezione.

## L'equazione di Gauss

::: theorem thm:egr-gauss-equation (L'equazione di Gauss)
I simboli di Christoffel di una carta e la curvatura gaussiana soddisfano
$$ (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} = -E\,K . $$ {#eq:egr-gauss}
:::

::: proof
In $(\mathbf{x}_{uu})_v$ il vettore $\mathbf{x}_v$ viene da quattro termini: $(\Gamma^2_{11})_v\,\mathbf{x}_v$, la parte $\Gamma^1_{11}\Gamma^2_{12}\,\mathbf{x}_v$ di $\Gamma^1_{11}\mathbf{x}_{uv}$, la parte $\Gamma^2_{11}\Gamma^2_{22}\,\mathbf{x}_v$ di $\Gamma^2_{11}\mathbf{x}_{vv}$, ed $e\,a_{22}\,\mathbf{x}_v$. In $(\mathbf{x}_{uv})_u$ viene da $(\Gamma^2_{12})_u$, $\Gamma^1_{12}\Gamma^2_{11}$, $\Gamma^2_{12}\Gamma^2_{12}$ ed $f a_{21}$. Quindi l'@eq:egr-mixed dà
$$ (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} = e\,a_{22} - f\,a_{21} . $$
Per il @thm:gmap-weingarten, con $D = EG - F^2$,
$$ e\,a_{22} - f\,a_{21} = \frac{e(fF - gE) - f(eF - fE)}{D} = -E\,\frac{eg - f^2}{D} = -E\,K , $$
per l'@eq:gcv-formulas.
:::

Chiamiamo l'@eq:egr-gauss l'**equazione di Gauss** della carta. Il suo primo membro contiene solo simboli di Christoffel e le loro derivate prime, e $E > 0$. Quindi dà $K$ con $E$, $F$, $G$ e le loro derivate fino al secondo ordine. Questo è il Theorema Egregium, e la @sec:egr-theorem ne trae le conseguenze. Il coefficiente di $\mathbf{x}_u$ nella stessa equazione dà, nello stesso modo,
$$ (\Gamma^1_{12})_u - (\Gamma^1_{11})_v + \Gamma^2_{12}\Gamma^1_{12} - \Gamma^2_{11}\Gamma^1_{22} = F\,K , $$ {#eq:egr-gauss-f}
poiché $e\,a_{12} - f\,a_{11} = FK$. La seconda equazione dell'@eq:egr-mixed dà altre due formule di questo tipo, per $GK$ e di nuovo per $FK$. Valgono per ogni carta, ma usiamo solo l'@eq:egr-gauss.

::: example ex:egr-gauss-revolution (L'equazione di Gauss per una superficie di rotazione)
Per l'@ex:egr-revolution la carta della @prop:gcv-revolution ha $\Gamma^1_{12} = \varphi'/\varphi$, $\Gamma^2_{11} = -\varphi\varphi'$ e tutti gli altri simboli nulli. Il primo membro dell'@eq:egr-gauss è
$$ 0 + (\varphi\varphi')' - \frac{\varphi'}{\varphi}\,\varphi\varphi' = \varphi'^2 + \varphi\varphi'' - \varphi'^2 = \varphi\varphi'' . $$
Con $E = \varphi^2$ l'equazione diventa $\varphi\varphi'' = -\varphi^2 K$, quindi $K = -\varphi''/\varphi$. Si ritrova l'@eq:gcv-revolution, questa volta senza la normale.
:::

## Le equazioni di Codazzi-Mainardi

::: theorem thm:egr-codazzi (Le equazioni di Codazzi-Mainardi)
I coefficienti della seconda forma fondamentale di una carta soddisfano
$$ \begin{aligned} e_v - f_u &= e\,\Gamma^1_{12} + f\,(\Gamma^2_{12} - \Gamma^1_{11}) - g\,\Gamma^2_{11} , \\ f_v - g_u &= e\,\Gamma^1_{22} + f\,(\Gamma^2_{22} - \Gamma^1_{12}) - g\,\Gamma^2_{12} . \end{aligned} $$ {#eq:egr-codazzi}
:::

::: proof
Il vettore $\mathbf{N}$ compare solo nei termini dell'@eq:egr-frame e in $e_v\mathbf{N}$, $f_u\mathbf{N}$, poiché $\mathbf{N}_u$ e $\mathbf{N}_v$ sono tangenti. In $(\mathbf{x}_{uu})_v$ il suo coefficiente è $\Gamma^1_{11} f + \Gamma^2_{11} g + e_v$, e in $(\mathbf{x}_{uv})_u$ è $\Gamma^1_{12} e + \Gamma^2_{12} f + f_u$. Sono uguali, e questa è la prima riga dell'@eq:egr-codazzi. Nella seconda equazione dell'@eq:egr-mixed,
$$ (\mathbf{x}_{uv})_v = (\Gamma^1_{12})_v\,\mathbf{x}_u + \Gamma^1_{12}\,\mathbf{x}_{uv} + (\Gamma^2_{12})_v\,\mathbf{x}_v + \Gamma^2_{12}\,\mathbf{x}_{vv} + f_v\,\mathbf{N} + f\,\mathbf{N}_v , $$
$$ (\mathbf{x}_{vv})_u = (\Gamma^1_{22})_u\,\mathbf{x}_u + \Gamma^1_{22}\,\mathbf{x}_{uu} + (\Gamma^2_{22})_u\,\mathbf{x}_v + \Gamma^2_{22}\,\mathbf{x}_{uv} + g_u\,\mathbf{N} + g\,\mathbf{N}_u . $$
I coefficienti di $\mathbf{N}$ sono $\Gamma^1_{12} f + \Gamma^2_{12} g + f_v$ e $\Gamma^1_{22} e + \Gamma^2_{22} f + g_u$, e sono uguali. Questa è la seconda riga.
:::

Le due equazioni dell'@eq:egr-codazzi sono le **equazioni di Codazzi-Mainardi**. Sono lineari in $e$, $f$, $g$, e i loro coefficienti sono determinati dalla prima forma fondamentale. L'equazione delle derivate miste di $\mathbf{N}$ non aggiunge nulla di nuovo: segue dalle tre equazioni qui sopra. Insieme, l'@eq:egr-gauss e l'@eq:egr-codazzi sono le [equazioni di compatibilità]{.idx} della superficie. La @sec:egr-bonnet mostra che non ce ne sono altre.

::: example ex:egr-codazzi-lines (Codazzi-Mainardi lungo le linee di curvatura)
Supponi che le curve coordinate siano linee di curvatura, quindi $F = f = 0$, e siano $k_1 = e/E$ e $k_2 = g/G$ le curvature principali lungo di esse. Con l'@eq:egr-christoffel-orthogonal, la prima riga dell'@eq:egr-codazzi è
$$ e_v = \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) = \frac{E_v}{2}\,(k_1 + k_2) . $$
Poiché $e_v = (k_1E)_v = (k_1)_v E + k_1E_v$, questa diventa $(k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$. Nello stesso modo, $(k_2)_u = \frac{G_u}{2G}(k_1 - k_2)$. Quindi una curvatura principale può variare lungo l'altra famiglia di linee di curvatura solo dove varia anche la metrica.
:::

## Una differenza tra curve e superfici

Per una curva, qualsiasi coppia di funzioni lisce $\kappa > 0$ e $\tau$ va bene. Per una superficie, i sei coefficienti devono soddisfare tre equazioni differenziali, e quasi nessuna scelta funziona.

::: example ex:egr-not-compatible (Forme che non appartengono a nessuna superficie)
Prendi $E = G = 1$, $F = 0$ ed $e = 1$, $f = 0$, $g = 0$ su un disco. Tutti i simboli di Christoffel sono nulli, quindi l'@eq:egr-gauss richiede $K = 0$, e infatti $eg - f^2 = 0$. Le equazioni di Codazzi-Mainardi richiedono $e_v = f_u$ e $f_v = g_u$, e anche queste sono soddisfatte. Queste sono le forme di un cilindro di raggio $1$ con la normale interna. Ora cambia $g$ in $1$. Allora $eg - f^2 = 1$, ma l'@eq:egr-gauss dice ancora che $K = 0$. Quindi nessuna superficie ha queste due forme.
:::

::: check chk:egr-compatibility
1. Per il piano polare dell'@ex:egr-polar, verifica l'@eq:egr-gauss con $K = 0$.
2. Una carta ha $E = G = 1$ e $F = 0$. Che cosa dicono le equazioni di Codazzi-Mainardi su $e$, $f$, $g$?
:::
