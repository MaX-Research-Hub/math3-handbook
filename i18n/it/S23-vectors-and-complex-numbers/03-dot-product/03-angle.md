---
title: L'angolo tra due vettori
source: content/S23-vectors-and-complex-numbers/03-dot-product/03-angle.md
source_hash: "bde0c58f"
translator: agent
reviewed_by: ""
---

Siano $\mathbf{u}$ e $\mathbf{v}$ vettori non nulli. Disegniamo le loro frecce da un punto $O$ ai punti $A$ e $B$. L'[[angle>|angolo]] $\theta$ tra $\mathbf{u}$ e $\mathbf{v}$ è l'angolo $AOB$, con $0^\circ \le \theta \le 180^\circ$. Non dipende dal punto $O$, perché le frecce che partono da un altro punto si ottengono da queste con una traslazione. Il teorema seguente collega questo angolo al prodotto scalare.

::: theorem thm:dot-cosine (Il prodotto scalare e l'angolo)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori diversi da $\mathbf{0}$ e sia $\theta$ l'angolo tra di loro. Allora
$$ \mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta. $$ {#eq:dot-cosine}
:::

Idea della dimostrazione: calcolare il terzo lato del triangolo $OAB$ in due modi, con il teorema del coseno e con le regole del prodotto scalare, e confrontare.

::: proof
Supponiamo dapprima che $\mathbf{u}$ e $\mathbf{v}$ non siano paralleli. Allora $O$, $A$ e $B$ formano un triangolo con $\overrightarrow{OA} = \mathbf{u}$, $\overrightarrow{OB} = \mathbf{v}$ e $\overrightarrow{AB} = \mathbf{v} - \mathbf{u}$ (@fig:dot-cosine-rule). Il teorema del coseno per l'angolo $\theta$ in $O$ dà
$$ \lVert \mathbf{v} - \mathbf{u} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta. $$
Per l'@eq:dot-square-difference, il primo membro è anche $\lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v}$. Confrontiamo le due espressioni: $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$.

Ora sia $\mathbf{v} = t\mathbf{u}$ con $t \ne 0$. Se $t > 0$, allora $\theta = 0^\circ$, ed entrambi i membri dell'@eq:dot-cosine valgono $t\lVert \mathbf{u} \rVert^2$. Se $t < 0$, allora $\theta = 180^\circ$, ed entrambi i membri valgono di nuovo $t\lVert \mathbf{u} \rVert^2$, poiché $\lVert \mathbf{v} \rVert = -t\lVert \mathbf{u} \rVert$ e $\cos 180^\circ = -1$.
:::

::: figure fig:dot-cosine-rule {fig=s23-dot-cosine-rule width=0.5}
Il triangolo $OAB$ con lati $\mathbf{u}$, $\mathbf{v}$ e $\mathbf{v} - \mathbf{u}$, e l'angolo $\theta$ in $O$. Il teorema del coseno per questo triangolo dà il @thm:dot-cosine.
:::

::: lean thm:dot-cosine
:::

Il prodotto scalare ha quindi un significato che non dipende dagli assi: è il prodotto dei due moduli e del coseno dell'angolo. In particolare il lavoro di una forza è $\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert \cos\theta$ per uno spostamento in una qualsiasi direzione, come promesso nella @sec:work.

## Calcolo degli angoli

Ricaviamo il coseno dall'@eq:dot-cosine:
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert}. $$ {#eq:dot-angle}
Poiché $\theta$ è compreso tra $0^\circ$ e $180^\circ$, il coseno determina l'angolo.

::: example ex:dot-angle
Trova l'angolo tra $\mathbf{u} = (3, 1)$ e $\mathbf{v} = (1, 2)$.

Si ha $\mathbf{u} \cdot \mathbf{v} = 3 + 2 = 5$, $\lVert \mathbf{u} \rVert = \sqrt{10}$ e $\lVert \mathbf{v} \rVert = \sqrt{5}$. Quindi $\cos\theta = 5 / \sqrt{50} = 1/\sqrt{2}$, e $\theta = 45^\circ$.

Per $\mathbf{u} = (2, 1)$ e $\mathbf{w} = (-3, 1)$ si ottiene $\mathbf{u} \cdot \mathbf{w} = -5$ e $\cos\theta = -5/\sqrt{50} = -1/\sqrt{2}$, quindi $\theta = 135^\circ$.
:::

I moduli nell'@eq:dot-angle sono positivi, quindi il segno del coseno è il segno del prodotto scalare. Questo dà un criterio rapido (@fig:dot-sign): l'angolo è acuto quando $\mathbf{u} \cdot \mathbf{v} > 0$, retto quando $\mathbf{u} \cdot \mathbf{v} = 0$, e ottuso quando $\mathbf{u} \cdot \mathbf{v} < 0$.

::: figure fig:dot-sign {fig=s23-dot-sign width=0.95}
Il segno del prodotto scalare con $\mathbf{u} = (3, 0)$. (a) $\mathbf{v} = (2, 2)$, angolo acuto, $\mathbf{u} \cdot \mathbf{v} = 6$. (b) $\mathbf{v} = (0, 2.5)$, angolo retto, $\mathbf{u} \cdot \mathbf{v} = 0$. (c) $\mathbf{v} = (-2, 2)$, angolo ottuso, $\mathbf{u} \cdot \mathbf{v} = -6$.
:::

## Angoli retti

Il caso dell'angolo retto è il più utile.

::: corollary cor:dot-perpendicular (Un criterio per gli angoli retti)
Due vettori $\mathbf{u}$ e $\mathbf{v}$ non nulli sono perpendicolari esattamente quando $\mathbf{u} \cdot \mathbf{v} = 0$.
:::

::: proof
Per l'@eq:dot-cosine, $\mathbf{u} \cdot \mathbf{v} = 0$ esattamente quando $\cos\theta = 0$, poiché entrambi i moduli sono positivi. Per $0^\circ \le \theta \le 180^\circ$ ciò accade solo per $\theta = 90^\circ$.
:::

::: lean cor:dot-perpendicular
:::

I vettori perpendicolari sono detti anche [[orthogonal>|ortogonali]]. Diciamo che anche il vettore nullo è ortogonale a ogni vettore, perché $\mathbf{0} \cdot \mathbf{v} = 0$. Così il criterio «prodotto scalare 0» non ha eccezioni.

::: example ex:dot-right-angle
Nell'@ex:coord-triangle-sides del Capitolo 2 abbiamo trovato un angolo retto in $A$ nel triangolo $A = (1, 1)$, $B = (5, 3)$, $C = (0, 3)$ calcolando tre moduli. Con il prodotto scalare basta una riga: $\overrightarrow{AB} \cdot \overrightarrow{AC} = (4, 2) \cdot (-1, 2) = -4 + 4 = 0$.
:::

Per ruotare un vettore di un angolo retto, scambia le sue componenti e cambia un segno. Il vettore $(-b, a)$ ha la stessa lunghezza di $(a, b)$, e $(a, b) \cdot (-b, a) = -ab + ba = 0$. È la rotazione di $(a, b)$ di $90^\circ$ in senso antiorario (@fig:dot-turn), e $(b, -a)$ è la rotazione in senso orario.

::: figure fig:dot-turn {fig=s23-dot-turn width=0.5}
Il vettore $(4, 1)$ e le sue rotazioni di $90^\circ$: $(-1, 4)$ in senso antiorario e $(1, -4)$ in senso orario. Tutti e tre hanno modulo $\sqrt{17}$.
:::

La tradizione greca attribuisce il teorema seguente a Talete di Mileto. Qui ne diamo una dimostrazione con il prodotto scalare.

::: theorem thm:dot-thales (Angolo inscritto in una semicirconferenza)
Sia $AB$ un diametro di una circonferenza, e sia $P$ un punto della circonferenza diverso da $A$ e $B$. Allora l'angolo $APB$ è retto.
:::

::: proof
Mettiamo l'origine nel centro della circonferenza e sia $r$ il suo raggio (@fig:dot-thales). Allora $\mathbf{b} = -\mathbf{a}$ e $\lVert \mathbf{a} \rVert = \lVert \mathbf{p} \rVert = r$. Per l'@eq:dot-square-difference,
$$ \overrightarrow{PA} \cdot \overrightarrow{PB} = (\mathbf{a} - \mathbf{p}) \cdot (-\mathbf{a} - \mathbf{p}) = -(\mathbf{a} - \mathbf{p}) \cdot (\mathbf{a} + \mathbf{p}) = -(\lVert \mathbf{a} \rVert^2 - \lVert \mathbf{p} \rVert^2) = 0. $$
I due vettori non sono $\mathbf{0}$, poiché $P \ne A$ e $P \ne B$. Per il @cor:dot-perpendicular sono perpendicolari.
:::

::: lean thm:dot-thales
:::

::: figure fig:dot-thales {fig=s23-dot-thales width=0.55}
Teorema di Talete. Con l'origine nel centro, $\mathbf{b} = -\mathbf{a}$ e $\lVert \mathbf{p} \rVert = \lVert \mathbf{a} \rVert$, quindi $\overrightarrow{PA} \cdot \overrightarrow{PB} = 0$ per ogni punto $P$ della circonferenza.
:::

## L'angolo di un triangolo

Per trovare l'angolo di un triangolo in un vertice, entrambe le frecce devono partire da quel vertice (@fig:dot-tails).

::: pitfall pit:dot-tails (Entrambe le frecce partono dal vertice)
L'angolo del triangolo $ABC$ in $B$ è l'angolo tra $\overrightarrow{BA}$ e $\overrightarrow{BC}$. Se usi $\overrightarrow{AB}$ e $\overrightarrow{BC}$, le frecce sono una in coda all'altra, e l'@eq:dot-angle dà $180^\circ$ meno l'angolo in $B$. Il segno del coseno cambia, quindi un angolo acuto sembra ottuso.
:::

::: figure fig:dot-tails {fig=s23-dot-tails width=0.85}
L'angolo in $B$. (a) Corretto: $\overrightarrow{BA}$ e $\overrightarrow{BC}$ partono entrambi da $B$, e formano l'angolo del triangolo. (b) Sbagliato: $\overrightarrow{AB}$ e $\overrightarrow{BC}$ sono uno in coda all'altro, e formano l'angolo esterno in $B$.
:::

::: remark rem:dot-bound
Poiché $|\cos\theta| \le 1$, l'@eq:dot-cosine dà $|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ per tutti i vettori $\mathbf{u}$ e $\mathbf{v}$. Questa è la disuguaglianza di Cauchy-Schwarz. In A1, *Algebra lineare*, si dimostra senza angoli, e poi si usa per definire l'angolo in spazi di qualsiasi dimensione. L'@exr:dot-sum-of-squares e l'@exr:dot-triangle-inequality la usano.
:::

::: check chk:dot-angle
1. Trova l'angolo tra $(1, 0)$ e $(-1, 1)$.
2. Per quali valori di $k$ i vettori $(k, 2)$ e $(3, -6)$ sono perpendicolari?
3. L'angolo tra $(5, -2)$ e $(1, 3)$ è acuto, retto o ottuso?
4. Ruota $(2, -5)$ di $90^\circ$ in senso antiorario.
:::
