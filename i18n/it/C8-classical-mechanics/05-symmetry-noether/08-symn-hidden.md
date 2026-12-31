---
title: Una simmetria nascosta
source: content/C8-classical-mechanics/05-symmetry-noether/08-symn-hidden.md
source_hash: "0c3d9d24"
translator: agent
reviewed_by: ""
---

Il problema di Keplero ha come gruppo di simmetrie $SO(3)$, e l'applicazione momento dà $\mathbf{M}$. Il tempo dà $E$. Il Capitolo 1 ha trovato un'altra costante, il vettore di Runge-Lenz $\mathbf{A} = \mathbf{x}' \times \mathbf{M} - k\mathbf{x}/\lvert\mathbf{x}\rvert$ (@def:nwtn-runge-lenz, @thm:nwtn-runge-lenz). Da quale simmetria deriva?

## Nessuna applicazione dello spazio lo dà

::: proposition prop:symn-not-from-space (Il vettore di Runge-Lenz non è un integrale di Noether dello spazio)
Sia $L = \frac12m\lvert\mathbf{v}\rvert^2 + k/\lvert\mathbf{x}\rvert$ su $Q = \mathbb{R}^3 \setminus \{\mathbf{0}\}$ con $k > 0$, e sia $\mathbf{w} \ne \mathbf{0}$. Non esistono un campo vettoriale liscio $X$ e una funzione liscia $f$ su $Q$ tali che $\mathbf{A} \cdot \mathbf{w} = I_X - f$ su $TQ$.
:::

::: proof
Qui $I_X - f = m\mathbf{v} \cdot X(\mathbf{x}) - f(\mathbf{x})$. Per $\mathbf{x}$ fissato questo è un polinomio di grado al più $1$ in $\mathbf{v}$. Per la regola del doppio prodotto vettoriale,
$$ \mathbf{A} \cdot \mathbf{w} = m\bigl( \lvert\mathbf{v}\rvert^2(\mathbf{x} \cdot \mathbf{w}) - (\mathbf{x} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{w}) \bigr) - \frac{k\,\mathbf{x} \cdot \mathbf{w}}{\lvert\mathbf{x}\rvert} . $$ {#eq:symn-a-quadratic}
Poni $\mathbf{x} = \mathbf{w}$ e sia $\mathbf{v} = s\mathbf{n}$ con $\mathbf{n}$ versore ortogonale a $\mathbf{w}$. Il secondo membro è $ms^2\lvert\mathbf{w}\rvert^2 - k\lvert\mathbf{w}\rvert$, che ha grado $2$ in $s$. Quindi le due funzioni sono diverse.
:::

::: lean prop:symn-not-from-space
:::

La funzione $f$ nell'enunciato copre anche i campi che lasciano $L$ invariata a meno di una derivata temporale, come nella @prop:symn-up-to-derivative. Lì $X$ e $f$ possono dipendere anche da $t$, e la stessa dimostrazione vale a ogni istante fissato. La proposizione riguarda solo campi su $Q$. La simmetria di $\mathbf{A}$ mescola posizioni e velocità, e il Capitolo 7 costruisce gli strumenti necessari. Il Capitolo 8 mostra che $\mathbf{M}$ e $\mathbf{A}$ si chiudono rispetto alla parentesi di Poisson, come generatori di un gruppo più grande.

## Orbite di una stessa energia

Possiamo vedere l'effetto della simmetria nascosta senza questi strumenti. Una rotazione dello spazio mantiene la forma di un'orbita. Nel problema di Keplero anche orbite di forma diversa appartengono alla stessa famiglia.

::: proposition prop:symn-same-axis (Orbite di una stessa energia)
Considera i moti del problema di Keplero con $\mathbf{M} \ne \mathbf{0}$ e energia fissata $E < 0$. Tutte le loro orbite hanno lo stesso semiasse maggiore $a = -k/(2E)$ e lo stesso periodo. Ogni eccentricità $0 \le e < 1$ si realizza. Ponendo $\mathbf{D} = \sqrt{m/(-2E)}\,\mathbf{A}$ si ha
$$ \mathbf{M} \cdot \mathbf{D} = 0 , \qquad \lvert\mathbf{M}\rvert^2 + \lvert\mathbf{D}\rvert^2 = \frac{mk^2}{-2E} . $$ {#eq:symn-spheres}
:::

::: proof
Il semiasse è dato dal @thm:nwtn-kepler-orbit, e il periodo $2\pi\sqrt{ma^3/k}$ nella @prop:nwtn-third-law dipende solo da $a$. Per $0 \le e < 1$, una partenza alla distanza $r = a(1 - e)$ con velocità ortogonale a $\mathbf{x}$ e $\frac12mv^2 = E + k/r$ è possibile, poiché $E + k/r = \frac{k(1 + e)}{2a(1 - e)} > 0$. Allora $M^2 = m^2r^2v^2 = mka(1 - e^2)$, e l'@eq:nwtn-p-e dà l'eccentricità $e$. I vettori $\mathbf{A}$ e $\mathbf{M}$ sono ortogonali per il @thm:nwtn-runge-lenz. Per il @cor:nwtn-orbit-from-a e l'@eq:nwtn-p-e, $\lvert\mathbf{A}\rvert^2 = k^2e^2 = k^2 + 2E\lvert\mathbf{M}\rvert^2/m$. Moltiplica per $m/(-2E)$.
:::

::: lean prop:symn-same-axis
:::

Una famiglia di queste orbite è nella @fig:symn-same-axis.

::: figure fig:symn-same-axis {fig=c8-symn-same-axis width=0.8}
Quattro orbite di Keplero dell'energia $-0.28$ attorno allo stesso sole, con $m = k = 1$. Le loro eccentricità sono $0$, $0.272$, $0.44$ e $0.72$. Tutte hanno semiasse maggiore $1.785714$ e periodo $14.993321$.
:::

Per l'@eq:symn-spheres i vettori $\mathbf{M} + \mathbf{D}$ e $\mathbf{M} - \mathbf{D}$ hanno la stessa lunghezza, che dipende solo da $E$. Le rotazioni dello spazio ruotano tutti e due i vettori insieme. Una simmetria che li ruota separatamente cambia la forma di un'orbita e ne mantiene l'energia. Questa immagine appartiene al gruppo delle rotazioni di uno spazio a quattro dimensioni.

::: check chk:symn-hidden
1. $\mathbf{M} \cdot \mathbf{w}$ è un polinomio di grado $1$ in $\mathbf{v}$? Quale campo su $Q$ lo dà?
2. Due satelliti passano dallo stesso punto con la stessa velocità, in direzioni diverse, e seguono ellissi. Tornano al punto dopo lo stesso tempo?
3. Per l'orbita di esempio calcola $\lvert\mathbf{M}\rvert^2$, $\lvert\mathbf{D}\rvert^2$ e verifica l'@eq:symn-spheres.
:::
