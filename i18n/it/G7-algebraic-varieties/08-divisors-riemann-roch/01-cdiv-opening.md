---
title: Zeri e poli
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/01-cdiv-opening.md
source_hash: "d4bce05a"
translator: agent
reviewed_by: ""
---

## Funzioni sulla retta

Sia $t$ la coordinata di $\mathbb{A}^1 \subseteq \mathbb{P}^1$ e sia $f \in k(t)$ una funzione razionale non nulla. Sul campo algebricamente chiuso $k$ è una costante per un prodotto di fattori $(t - a)^{n_a}$ con interi $n_a$. Chiamiamo $n_a$ l'ordine di $f$ nel punto $a$. Se $n_a > 0$, allora $f$ ha uno zero di ordine $n_a$ in $a$. Se $n_a < 0$, ha un polo di ordine $-n_a$. Nel punto $\infty = [1 : 0]$ usiamo la coordinata $u = 1/t$. Poiché $t - a = u^{-1}(1 - au)$, l'ordine di $f$ in $\infty$ è $-\sum_a n_a$.

Quindi la somma degli ordini in tutti i punti di $\mathbb{P}^1$ vale $0$: una funzione razionale ha tanti zeri quanti poli, quando ognuno è contato con il proprio ordine. Nella funzione della @fig:cdiv-opening il punto $\infty$ è necessario per l'equilibrio.

Non ci sono altri vincoli sugli ordini. Scegli un numero finito di punti di $\mathbb{P}^1$ e per loro degli interi di somma $0$. Allora il prodotto dei $(t - a)^{n_a}$ sui punti scelti $a \ne \infty$ ha questi ordini, anche in $\infty$. Due funzioni con gli stessi ordini hanno un quoziente di ordine $0$ ovunque. Questo quoziente è una costante.

| Funzione | Zeri | Poli | Somma degli ordini |
| --- | --- | --- | --- |
| $t$ | $0$ | $\infty$ | $1 - 1$ |
| $1/(t^2 - t)$ | $\infty$ due volte | $0$ e $1$ | $2 - 1 - 1$ |
| $t^2(t - 2)/(t - 1)$ | $0$ due volte, $2$ | $1$, $\infty$ due volte | $2 + 1 - 1 - 2$ |

## Funzioni su una cubica

Ora supponi $\operatorname{char} k \ne 2$ e sia $C \subseteq \mathbb{P}^2$ la chiusura proiettiva della curva $y^2 = x^3 - x$. La sua equazione è $y^2z = x^3 - xz^2$. Ha esattamente un punto con $z = 0$, cioè $O = [0 : 1 : 0]$. Gli altri punti formano la curva affine $U = C \setminus \{ O \}$. Cerchiamo una funzione su $C$ che abbia un solo polo, in $O$, di ordine $1$.

*Ordini in $O$.* Nel pezzo affine $y = 1$ la curva ha equazione $z = x^3 - xz^2$. Per evitare confusioni scriviamo $w$ per $x/y$ e $v$ per $z/y$. Allora
$$ v \, (1 + wv) = w^3 . $$ {#eq:cdiv-cubic-infinity}
Il punto $O$ è $w = v = 0$, e lì $1 + wv$ non è $0$. Quindi $v$ è $w^3$ moltiplicato per una funzione senza zeri né poli in $O$. La funzione $w$ è una coordinata della curva vicino a $O$, come $u$ lo era sulla retta vicino a $\infty$. Perciò $v$ ha uno zero di ordine $3$, e le funzioni
$$ x = \frac{w}{v} , \qquad y = \frac{1}{v} $$ {#eq:cdiv-cubic-orders}
hanno poli di ordine $2$ e $3$ in $O$.

*Tutte le funzioni con poli solo in $O$.* Una funzione che è regolare su $U$ appartiene all'anello delle coordinate $k[U] = k[x, y]/(y^2 - x^3 + x)$ (@thm:mrat-affine-regular). Lì possiamo sostituire $y^2$ con $x^3 - x$. Così ogni funzione di questo tipo è $P(x) + yQ(x)$ con polinomi $P$ e $Q$. Se $P$ ha grado $a$, allora $P(x)$ ha un polo di ordine pari $2a$ in $O$. Se $Q$ ha grado $b$, allora $yQ(x)$ ha un polo di ordine dispari $2b + 3$. I due ordini sono diversi, quindi i termini non possono annullarsi. L'ordine del polo della funzione è il maggiore dei due, e non è mai $1$.

Quindi nessuna funzione su $C$ ha un polo di ordine $1$ in $O$ e nessun altro polo. Nella Sezione 8.3 lo stesso vale per ogni altro punto di $C$.

## Che cosa decide?

La @fig:cdiv-gaps confronta tre curve.

::: figure fig:cdiv-gaps {fig=g7-cdiv-gaps width=0.95}
Gli ordini dei poli nel punto all'infinito delle funzioni che non hanno altri poli. Sulla retta compaiono tutti $n = 0, 1, 2, \dots$. Su $y^2 = x^3 - x$ manca l'ordine $1$. Su $y^2 = x^5 - 1$ mancano gli ordini $1$ e $3$, se $\operatorname{char} k \ne 2, 5$.
:::

Sulla curva $y^2 = x^5 - 1$ le funzioni $x$ e $y$ hanno poli di ordine $2$ e $5$ nell'unico punto all'infinito, e il ragionamento di prima dà gli ordini mancanti $1$ e $3$. Vedremo che il *numero* di ordini mancanti non dipende dal punto. È un numero che appartiene alla curva e lo chiamiamo genere. È $0$ per la retta, $1$ per la cubica e $2$ per la terza curva.

Una parola sui disegni. I punti reali di $y^2 = x^3 - x$ formano un ovale e un ramo. Questo disegno mostra bene le tangenti e le secanti. Ma mostra solo pochi punti sopra $\mathbb{C}$, e nessun punto sopra $\overline{\mathbb{F}}_p$. Quando contiamo gli zeri di una funzione, contiamo punti con coordinate in $k$.

::: check chk:cdiv-opening
1. Trova l'ordine di $(t^3 - 1)/t^5$ in ogni punto di $\mathbb{P}^1$ per $k = \mathbb{C}$ e per un campo $k$ di caratteristica $3$.
2. Quale funzione ha zeri di ordine $1$ in $0$ e $1$ e un polo di ordine $2$ in $2$, e nessun altro zero né polo su $\mathbb{P}^1$?
3. Quali ordini hanno $x^2$, $xy$ e $x^3 - y^2$ nel punto $O$ di $y^2 = x^3 - x$?
:::
