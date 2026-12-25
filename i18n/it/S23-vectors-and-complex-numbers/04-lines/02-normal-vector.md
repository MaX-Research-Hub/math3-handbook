---
title: Un vettore normale
source: content/S23-vectors-and-complex-numbers/04-lines/02-normal-vector.md
source_hash: "d2a81935"
translator: agent
reviewed_by: ""
---

Un falegname controlla che una mensola sia in bolla con un filo a piombo. La mensola è in bolla quando è perpendicolare al filo a piombo, che pende verticalmente. Il falegname individua quindi la direzione della mensola con un vettore perpendicolare, non parallelo. Allo stesso modo, una retta nel piano è individuata da un suo punto e da un vettore perpendicolare alla retta. Questo dà un significato vettoriale alle equazioni ben note come $3x + 4y = 12$.

## L'equazione di una retta con un vettore normale

Un vettore non nullo $\mathbf{n}$ è perpendicolare a una retta quando è perpendicolare a un vettore direzione $\mathbf{d}$ della retta, cioè quando $\mathbf{n} \cdot \mathbf{d} = 0$. Un vettore così è un [[normal-vector>|vettore normale]] della retta, o semplicemente una sua [normale]{.idx}. Per il Capitolo 3, il [[dot-product>|prodotto scalare]] è $0$ esattamente quando due vettori sono perpendicolari. Ogni retta ha vettori normali: se $\mathbf{d} = (d_1, d_2)$, allora $\mathbf{n} = (-d_2, d_1)$ non è $\mathbf{0}$, e
$$ \mathbf{n} \cdot \mathbf{d} = -d_2 d_1 + d_1 d_2 = 0. $$
Il vettore $(-d_2, d_1)$ è $\mathbf{d}$ ruotato di un quarto di giro in senso antiorario.

::: proposition prop:line-normal-equation (Equazione normale di una retta)
Sia $\ell$ la retta per il punto $A$ con vettore normale $\mathbf{n} = (n_1, n_2)$. Un punto $P$ appartiene a $\ell$ se e solo se
$$ \mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0. $$ {#eq:line-normal}
In componenti, con $\mathbf{p} = (x, y)$ e $c = \mathbf{n} \cdot \mathbf{a}$, questa è l'equazione $n_1 x + n_2 y = c$. Viceversa, per ogni vettore non nullo $\mathbf{n}$ e ogni numero $c$, i punti $(x, y)$ con $n_1 x + n_2 y = c$ formano una retta con vettore normale $\mathbf{n}$.
:::

::: proof
Dimostriamo prima un fatto sui vettori $\mathbf{w}$ con $\mathbf{n} \cdot \mathbf{w} = 0$: ciascuno di essi è un multiplo di $\mathbf{m} = (-n_2, n_1)$. Se $n_1 \ne 0$, poniamo $k = w_2 / n_1$. Da $n_1 w_1 + n_2 w_2 = 0$ si ricava $w_1 = -n_2 w_2 / n_1 = -k n_2$, quindi $\mathbf{w} = k\mathbf{m}$. Se $n_1 = 0$, allora $n_2 \ne 0$, quindi $w_2 = 0$, e $\mathbf{w} = k\mathbf{m}$ con $k = -w_1 / n_2$.

Sia $\mathbf{d}$ un vettore direzione di $\ell$. Poiché $\mathbf{n} \cdot \mathbf{d} = 0$, questo fatto dà $\mathbf{d} = k\mathbf{m}$ con $k \ne 0$, quindi anche $\mathbf{m}$ è un vettore direzione di $\ell$. Se $P$ appartiene a $\ell$, allora $\mathbf{p} - \mathbf{a} = t\mathbf{m}$ per un certo $t$, e $\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = t\,\mathbf{n} \cdot \mathbf{m} = 0$. Se $\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0$, lo stesso fatto dà $\mathbf{p} - \mathbf{a} = t\mathbf{m}$ per un certo $t$, quindi $P$ appartiene a $\ell$. In componenti, $\mathbf{n} \cdot \mathbf{p} = n_1 x + n_2 y$, quindi l'@eq:line-normal è $n_1 x + n_2 y = \mathbf{n} \cdot \mathbf{a} = c$.

Per il viceversa, cerchiamo un punto $A$ con $n_1 a_1 + n_2 a_2 = c$. Se $n_1 \ne 0$, prendiamo $A = (c / n_1, 0)$; se $n_1 = 0$, prendiamo $A = (0, c / n_2)$. Allora $n_1 x + n_2 y = c$ equivale a $\mathbf{n} \cdot \mathbf{p} = \mathbf{n} \cdot \mathbf{a}$, che è l'@eq:line-normal. Per la prima parte, questi punti formano la retta per $A$ con direzione $\mathbf{m}$, e $\mathbf{n}$ è un suo vettore normale.
:::

::: lean prop:line-normal-equation
:::

La @fig:line-normal mostra il significato dell'@eq:line-normal. Un punto $P$ della retta dà una freccia $\overrightarrow{AP}$ parallela alla retta, perpendicolare a $\mathbf{n}$. Un punto $Q$ fuori dalla retta dà una freccia $\overrightarrow{AQ}$ che non è perpendicolare a $\mathbf{n}$.

::: figure fig:line-normal {fig=s23-line-normal width=0.55}
Una retta per $A$ con vettore normale $\mathbf{n}$. Per il punto $P$ sulla retta, $\overrightarrow{AP}$ è perpendicolare a $\mathbf{n}$. Per il punto $Q$ fuori dalla retta, $\overrightarrow{AQ}$ non lo è.
:::

Quindi i coefficienti di $x$ e $y$ nell'equazione di una retta sono le componenti di un vettore normale. Una normale si legge subito, e con un altro passo si ha un vettore direzione.

::: example ex:line-normal-equation
L'equazione $3x + 4y = 12$ descrive una retta con vettore normale $\mathbf{n} = (3, 4)$. Un vettore direzione è $\mathbf{d} = (-4, 3)$, perché $\mathbf{n} \cdot \mathbf{d} = -12 + 12 = 0$. Per un punto, poni $y = 0$: allora $x = 4$. Quindi la retta ha equazione vettoriale $\mathbf{r} = (4, 0) + t(-4, 3)$. La @fig:line-normal-equation mostra la retta con $\mathbf{n}$ e $\mathbf{d}$.

Nell'altro senso, prendi la retta $\mathbf{r} = (1, 1) + t(2, 1)$ della nave. Un vettore normale è $(-1, 2)$, oppure il suo multiplo $\mathbf{n} = (1, -2)$. Allora $c = \mathbf{n} \cdot \mathbf{a} = 1 - 2 = -1$, e la retta è $x - 2y = -1$, come nell'@ex:line-ship.
:::

::: figure fig:line-normal-equation {fig=s23-line-normal-equation width=0.5}
La retta $3x + 4y = 12$ incontra gli assi in $(4, 0)$ e $(0, 3)$. Nel suo punto $(2, 1.5)$ tracciamo il vettore normale $\mathbf{n} = (3, 4)$ e il vettore direzione $\mathbf{d} = (-4, 3)$, tutti e due accorciati.
:::

::: pitfall pit:line-normal-not-direction (I coefficienti dell'equazione danno una normale)
Per la retta $3x + 4y = 12$, il vettore $(3, 4)$ è perpendicolare alla retta, non parallelo. La retta sale di 3 per ogni 4 verso sinistra, nella direzione $(-4, 3)$. Se prendi $(3, 4)$ come direzione, ottieni una retta perpendicolare a quella giusta. Verifica con la pendenza: la pendenza di $3x + 4y = 12$ è $-\tfrac{3}{4}$, e $(-4, 3)$ ha questa pendenza.
:::

## Rette parallele e rette perpendicolari

Due rette sono parallele quando i loro vettori direzione sono paralleli, e perpendicolari quando i loro vettori direzione sono perpendicolari. Con i vettori normali funzionano gli stessi criteri, perché una normale è un vettore direzione ruotato di un quarto di giro. Per esempio, $3x + 4y = 12$ e $6x + 8y = 5$ sono parallele, poiché $(6, 8) = 2(3, 4)$. Le rette $3x + 4y = 12$ e $4x - 3y = 1$ sono perpendicolari, poiché $(3, 4) \cdot (4, -3) = 0$.

## L'angolo tra due rette

Due rette che si incontrano formano quattro angoli nel punto d'incontro: due angoli uguali $\theta$ e due angoli uguali $180^\circ - \theta$. L'angolo tra le rette è quello che non supera $90^\circ$. L'[[angle>|angolo]] tra due vettori del Capitolo 3 può superare $90^\circ$, quindi bisogna fare attenzione.

::: proposition prop:line-angle (Angolo tra due rette)
Siano date due rette con vettori direzione $\mathbf{d}$ e $\mathbf{e}$. L'[angolo tra le rette]{.idx sub="tra due rette"} è l'angolo $\theta$ con $0^\circ \le \theta \le 90^\circ$ e
$$ \cos\theta = \frac{|\mathbf{d} \cdot \mathbf{e}|}{\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert}. $$ {#eq:line-angle}
In particolare, le rette sono perpendicolari se e solo se $\mathbf{d} \cdot \mathbf{e} = 0$.
:::

::: proof
Sia $\varphi$ l'angolo tra i vettori $\mathbf{d}$ e $\mathbf{e}$, per cui $\cos\varphi = \mathbf{d} \cdot \mathbf{e} / (\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert)$ per il Capitolo 3. Le frecce di $\mathbf{d}$ e $\mathbf{e}$ dal punto d'incontro sono parallele alle due rette, quindi $\varphi$ è uno degli angoli tra le rette. Se $\mathbf{d} \cdot \mathbf{e} \ge 0$, allora $\varphi \le 90^\circ$, quindi $\theta = \varphi$ e $\cos\theta = |\mathbf{d} \cdot \mathbf{e}| / (\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert)$. Se $\mathbf{d} \cdot \mathbf{e} < 0$, allora $\theta = 180^\circ - \varphi$, e $\cos\theta = -\cos\varphi$, cioè di nuovo l'@eq:line-angle. Le rette sono perpendicolari quando $\theta = 90^\circ$, cioè quando $\cos\theta = 0$, cioè quando $\mathbf{d} \cdot \mathbf{e} = 0$.
:::

::: lean prop:line-angle
:::

La @fig:line-angle mostra i due casi. Con $\mathbf{d} = (3, 1)$ e $\mathbf{e} = (-2, 3)$ si ottiene $\mathbf{d} \cdot \mathbf{e} = -6 + 3 = -3$, quindi l'angolo tra i vettori è maggiore di $90^\circ$. L'@eq:line-angle dà $\cos\theta = 3 / (\sqrt{10}\,\sqrt{13}) = 3 / \sqrt{130}$, quindi $\theta \approx 74.7^\circ$. Questo è anche l'angolo tra $\mathbf{d}$ e $-\mathbf{e}$, un altro vettore direzione della seconda retta.

::: figure fig:line-angle {fig=s23-line-angle width=0.7}
L'angolo tra due rette. (a) I vettori direzione $\mathbf{d}$ e $\mathbf{e}$ formano un angolo di circa $105.3^\circ$. (b) Con $-\mathbf{e}$ al posto di $\mathbf{e}$ l'angolo è di circa $74.7^\circ$, ed è questo l'angolo tra le rette.
:::

::: pitfall pit:line-angle-acute (L'angolo tra due rette è al massimo un angolo retto)
La formula per l'angolo tra due vettori, senza valore assoluto, può dare un angolo superiore a $90^\circ$. Quello è l'angolo tra due vettori direzione scelti, non l'angolo tra le rette. Se ottieni un angolo $\varphi > 90^\circ$, l'angolo tra le rette è $180^\circ - \varphi$.
:::

::: check chk:normal-vector
1. Determina un vettore normale e un vettore direzione della retta $5x - 2y = 7$.
2. Scrivi la retta $\mathbf{r} = (2, -1) + t(1, 3)$ come equazione $n_1 x + n_2 y = c$.
3. Le rette $\mathbf{r} = (0, 0) + t(2, 3)$ e $3x - 2y = 4$ sono parallele, perpendicolari o nessuna delle due?
4. Calcola l'angolo tra le rette $y = x$ e $y = 0$ con l'@eq:line-angle.
:::
