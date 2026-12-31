---
title: Quantità di moto ed energia
source: content/C8-classical-mechanics/01-newton-two-body/02-nwtn-energy.md
source_hash: "df90958a"
translator: agent
reviewed_by: ""
---

In generale non possiamo risolvere le equazioni del moto di Newton in forma chiusa. Ma alcune funzioni dello stato restano costanti lungo ogni moto, e ognuna elimina un'incognita. Questa sezione ne trova due [@arnold1989, §§3, 10]. Il sistema ha $N$ punti con masse $m_i > 0$ e massa totale $m = m_1 + \dots + m_N$.

## Quantità di moto

::: definition def:nwtn-linear-momentum (Quantità di moto)
La **quantità di moto** del sistema è $\mathbf{P} = \sum_i m_i \mathbf{x}_i'$. Il suo centro di massa è $\mathbf{X} = \frac{1}{m} \sum_i m_i \mathbf{x}_i$.
:::

::: lean def:nwtn-linear-momentum
:::

Questo è il [[centre-of-mass|centro di massa]] della @def:centre-of-mass con masse in un numero finito di punti al posto di una densità. Poiché $m\mathbf{X}' = \mathbf{P}$, e $\mathbf{P}' = \sum_i \mathbf{F}_i$ per le equazioni del moto di Newton, la derivata della quantità di moto è la forza totale.

::: proposition prop:nwtn-momentum (Conservazione della quantità di moto)
Sia $\mathbf{F}_1 + \dots + \mathbf{F}_N = \mathbf{0}$ in ogni stato. Allora $\mathbf{P}$ è costante lungo ogni moto, e il centro di massa si muove di moto rettilineo uniforme: $\mathbf{X}(t) = \mathbf{X}(0) + t\mathbf{P}/m$. L'ipotesi vale in due casi:

1. le forze si presentano a coppie, $\mathbf{F}_i = \sum_{j \ne i} \mathbf{F}_{ij}$ con $\mathbf{F}_{ji} = -\mathbf{F}_{ij}$;
2. $\mathbf{F}_i = -\partial U / \partial \mathbf{x}_i$ per una funzione $U$ di classe $C^2$ con $U(\mathbf{x}_1 + \mathbf{b}, \dots, \mathbf{x}_N + \mathbf{b}) = U(\mathbf{x}_1, \dots, \mathbf{x}_N)$ per ogni $\mathbf{b} \in \mathbb{R}^3$.
:::

::: proof
Vale $\mathbf{P}' = \sum_i \mathbf{F}_i = \mathbf{0}$, quindi $\mathbf{P}$ e $\mathbf{X}' = \mathbf{P}/m$ sono costanti. Nel caso 1 i termini $\mathbf{F}_{ij}$ e $\mathbf{F}_{ji}$ della somma si cancellano. Nel caso 2 deriva l'identità per $U$ rispetto a $\mathbf{b}$ in $\mathbf{b} = \mathbf{0}$. La regola della catena dà $\sum_i \partial U / \partial \mathbf{x}_i = \mathbf{0}$.
:::

::: lean prop:nwtn-momentum
:::

Il caso 1 è il terzo principio della dinamica. Non segue dalla @prop:nwtn-galilean-invariance, quindi è un'altra legge di natura. Per le forze con un potenziale, il caso 2 lo ricava dall'invarianza di $U$ rispetto alle traslazioni.

## Energia cinetica e forze conservative

::: definition def:nwtn-kinetic-energy (Energia cinetica)
L'**energia cinetica** del sistema è $T = \frac12 \sum_i m_i \lvert \mathbf{x}_i' \rvert^2$.
:::

::: lean def:nwtn-kinetic-energy
:::

Lungo un moto, $T' = \sum_i m_i \mathbf{x}_i' \cdot \mathbf{x}_i'' = \sum_i \mathbf{F}_i \cdot \mathbf{x}_i'$. Quando le forze dipendono solo dalle posizioni, integrando si ottiene il lavoro di $\mathbf{F} = (\mathbf{F}_1, \dots, \mathbf{F}_N)$ lungo il cammino $\boldsymbol{\gamma}$ di $\mathbf{x}$ in $\mathbb{R}^{3N}$:
$$ T(t_1) - T(t_0) = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} . $$ {#eq:nwtn-work}
Il sistema è conservativo quando $\mathbf{F}$ è un [[conservative-field|campo conservativo]] su un aperto $D \subseteq \mathbb{R}^{3N}$. Scrivi il suo potenziale come $-U$, quindi $\mathbf{F}_i = -\partial U / \partial \mathbf{x}_i$, e chiama $U$ energia potenziale. Se $D$ è connesso per archi, il @thm:conservative-iff-path-independent afferma che questo vale esattamente quando il lavoro @eq:nwtn-work dipende solo dagli estremi del cammino. Il lavoro è allora $U(\mathbf{x}(t_0)) - U(\mathbf{x}(t_1))$.

::: theorem thm:nwtn-energy (Conservazione dell'energia)
Sia il sistema conservativo con energia potenziale $U$ di classe $C^2$. Allora l'**energia totale** $E = T + U$ è costante lungo ogni moto.
:::

::: proof
Per la regola della catena e le equazioni del moto di Newton,
$$ E' = \sum_i m_i \mathbf{x}_i' \cdot \mathbf{x}_i'' + \sum_i \frac{\partial U}{\partial \mathbf{x}_i} \cdot \mathbf{x}_i' = \sum_i \mathbf{x}_i' \cdot \Bigl( \mathbf{F}_i + \frac{\partial U}{\partial \mathbf{x}_i} \Bigr) = 0 . $$
:::

::: lean thm:nwtn-energy
:::

Per un punto su una retta questo è il @thm:phpl-energy. L'attrito dipende dalla velocità e non ha potenziale, e con l'attrito l'energia diminuisce.

::: example ex:nwtn-gravity (La gravitazione di N corpi)
La legge di gravitazione di Newton, con la costante $G > 0$, ha energia potenziale
$$ U = -\sum_{i < j} \frac{G m_i m_j}{\lvert \mathbf{x}_i - \mathbf{x}_j \rvert} $$
dove nessun paio di punti coincide. La forza $-\partial U / \partial \mathbf{x}_i$ attira il punto $i$ verso ogni altro punto $j$ con intensità $G m_i m_j / \lvert \mathbf{x}_i - \mathbf{x}_j \rvert^2$. La funzione $U$ è invariante per traslazioni, quindi il centro di massa si muove uniformemente, ed $E$ è costante. Per $N = 2$ queste costanti risolvono il moto, come mostra la @sec:nwtn-two-body.
:::

::: pitfall pit:nwtn-energy-frame (L'energia dipende dal sistema di riferimento)
In un sistema di riferimento che si muove con velocità $-\mathbf{u}$, la quantità di moto diventa $\mathbf{P} + m\mathbf{u}$, e anche $T$ cambia. Le leggi di conservazione valgono in ogni sistema inerziale, con costanti diverse.
:::

::: check chk:nwtn-energy
1. Due punti di massa 1 e 3 si trovano in $(0, 0, 0)$ e $(4, 0, 0)$. Dove si trova il loro centro di massa?
2. Una massa unitaria si muove nel campo $(-x, -4y, 0)$. Trova un'energia potenziale $U$, e l'energia del moto che passa per $(1, 0, 0)$ con velocità $(0, 1, 0)$.
3. Il campo $(-y, x, 0)$ è conservativo? Che effetto ha sull'energia cinetica di un punto che percorre in senso antiorario la circonferenza $x^2 + y^2 = 1$?
:::
