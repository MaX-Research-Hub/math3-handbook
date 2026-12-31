---
title: Il problema dei due corpi
source: content/C8-classical-mechanics/01-newton-two-body/05-nwtn-two-body.md
source_hash: "ab851b01"
translator: agent
reviewed_by: ""
---

Il Sole non è un centro fisso: ogni pianeta lo attira così come attira l'altro pianeta. Questa sezione suddivide il moto di due corpi in un moto uniforme del loro centro di massa e nel moto di un corpo in un campo centrale fisso [@arnold1989, §10], [@landau1976, §13].

Il **problema dei due corpi** è il moto di due punti di masse $m_1, m_2 > 0$ con un'energia potenziale $U(r)$ di classe $C^2$, dove $r = \lvert \mathbf{x}_1 - \mathbf{x}_2 \rvert > 0$:
$$ m_1 \mathbf{x}_1'' = -U'(r) \frac{\mathbf{x}_1 - \mathbf{x}_2}{r} , \qquad m_2 \mathbf{x}_2'' = -U'(r) \frac{\mathbf{x}_2 - \mathbf{x}_1}{r} . $$ {#eq:nwtn-two-body}
Le forze sono uguali e opposte, come afferma il terzo principio della dinamica.

::: definition def:nwtn-reduced-mass (Massa ridotta)
La **massa ridotta** di due punti con masse $m_1$ e $m_2$ è $\mu = m_1 m_2/(m_1 + m_2)$, per cui $1/\mu = 1/m_1 + 1/m_2$.
:::

::: lean def:nwtn-reduced-mass
:::

La massa ridotta è minore di tutte e due le masse. Per un pianeta e il Sole, $\mu$ è vicina alla massa del pianeta.

::: theorem thm:nwtn-two-body (Riduzione del problema dei due corpi)
Sia $m = m_1 + m_2$, sia $\mathbf{X} = (m_1\mathbf{x}_1 + m_2\mathbf{x}_2)/m$ e sia $\mathbf{x} = \mathbf{x}_1 - \mathbf{x}_2$. Allora $(\mathbf{x}_1, \mathbf{x}_2)$ risolve l'@eq:nwtn-two-body esattamente quando
$$ \mathbf{X}'' = \mathbf{0} \qquad \text{e} \qquad \mu \, \mathbf{x}'' = -U'(\lvert \mathbf{x} \rvert) \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert} . $$ {#eq:nwtn-relative}
Quindi il centro di massa si muove uniformemente e $\mathbf{x}$ si muove come un punto di massa $\mu$ nel campo centrale con energia potenziale $U$. I corpi si trovano in
$$ \mathbf{x}_1 = \mathbf{X} + \frac{m_2}{m} \mathbf{x} , \qquad \mathbf{x}_2 = \mathbf{X} - \frac{m_1}{m} \mathbf{x} , $$ {#eq:nwtn-bodies}
e l'energia è $E = \frac12 m \lvert \mathbf{X}' \rvert^2 + \frac12 \mu \lvert \mathbf{x}' \rvert^2 + U(\lvert \mathbf{x} \rvert)$.
:::

::: proof
Un calcolo diretto verifica l'@eq:nwtn-bodies. Sia $\mathbf{G} = -U'(r)\mathbf{x}/r$, così che l'@eq:nwtn-two-body dice $m_1\mathbf{x}_1'' = \mathbf{G}$ e $m_2\mathbf{x}_2'' = -\mathbf{G}$. Se queste valgono, allora $m\mathbf{X}'' = \mathbf{G} - \mathbf{G} = \mathbf{0}$ e $\mathbf{x}'' = \mathbf{G}/m_1 + \mathbf{G}/m_2 = \mathbf{G}/\mu$. Viceversa, se vale l'@eq:nwtn-relative, allora dall'@eq:nwtn-bodies segue $m_1\mathbf{x}_1'' = (m_1 m_2/m) \mathbf{x}'' = \mathbf{G}$ e $m_2\mathbf{x}_2'' = -\mu\mathbf{x}'' = -\mathbf{G}$.

Per l'energia, sostituisci l'@eq:nwtn-bodies in $\frac12 m_1\lvert\mathbf{x}_1'\rvert^2 + \frac12 m_2\lvert\mathbf{x}_2'\rvert^2$. I termini misti $\pm (m_1 m_2/m) \mathbf{X}' \cdot \mathbf{x}'$ si cancellano e $(m_1 m_2^2 + m_2 m_1^2)/m^2 = \mu$.
:::

::: lean thm:nwtn-two-body
:::

Nel riferimento del centro di massa, $\mathbf{X} = \mathbf{0}$, e i due corpi percorrono copie dell'orbita relativa, dilatate del fattore $m_2/m$ e di $-m_1/m$. Quindi i risultati della @sec:nwtn-central valgono per $\mathbf{x}$, con $\mu$ al posto di $m$.

Per la gravitazione, $U = -G m_1 m_2/r$, e l'@eq:nwtn-relative diventa
$$ \mathbf{x}'' = -G(m_1 + m_2) \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert^3} . $$ {#eq:nwtn-relative-gravity}
La posizione relativa si muove come un corpo nel campo di un centro fisso di massa $m_1 + m_2$. Questo è il problema di Keplero della @sec:nwtn-kepler.

::: example ex:nwtn-two-body (Due corpi con rapporto tra le masse pari a 3)
Sia $G = 1$, $m_1 = 3/4$ e $m_2 = 1/4$. Allora $\mu = 3/16$ e $G(m_1 + m_2) = 1$, quindi $\mathbf{x}$ obbedisce all'equazione dell'orbita di esempio. Parti da $\mathbf{x} = (1, 0)$, $\mathbf{x}' = (0, 1.2)$ e il centro di massa in quiete in $\mathbf{0}$. Allora $\mathbf{x}$ percorre l'ellisse di esempio, e $\mathbf{x}_1 = \frac14 \mathbf{x}$, $\mathbf{x}_2 = -\frac34 \mathbf{x}$. Il corpo pesante percorre un'ellisse che è un terzo dell'ellisse del corpo leggero, dal lato opposto. Tutti e due hanno un fuoco nel centro di massa, come mostra la @fig:nwtn-two-body.
:::

::: figure fig:nwtn-two-body {fig=c8-nwtn-two-body width=0.85}
Due corpi con $m_1 = 3/4$ e $m_2 = 1/4$ attorno al loro centro di massa (crocetta). I segmenti uniscono i corpi in cinque istanti equidistanti e passano per il centro di massa. In una simulazione con Runge-Kutta il centro di massa resta in $\mathbf{0}$ entro $10^{-12}$, e $\mathbf{x}_1 - \mathbf{x}_2$ resta sull'ellisse di esempio entro $10^{-6}$.
:::

::: pitfall pit:nwtn-two-body-sun (Due corpi, non di più)
La riduzione è esatta solo per due corpi. Nel sistema solare i pianeti si attraggono anche tra loro, e il Sole si muove attorno al centro di massa dell'intero sistema. L'orbita a due corpi è il termine principale, e gli altri pianeti aggiungono una piccola correzione.
:::

::: check chk:nwtn-two-body
1. Trova la massa ridotta di due masse unitarie e le loro posizioni in termini di $\mathbf{x}$ quando $\mathbf{X} = \mathbf{0}$.
2. Nell'@ex:nwtn-two-body, qual è la distanza massima del corpo leggero dal centro di massa?
3. Due masse unitarie si attraggono con $U = -1/r$. Scrivi l'equazione per $\mathbf{x}$. Come cambia se si raddoppia $m_1$ e $U$ resta invariata?
:::
