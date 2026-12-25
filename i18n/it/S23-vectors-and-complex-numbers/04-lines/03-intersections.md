---
title: Dove si incontrano due rette
source: content/S23-vectors-and-complex-numbers/04-lines/03-intersections.md
source_hash: "d1dc8c81"
translator: agent
reviewed_by: ""
---

Due strade si incrociano, e chi disegna la mappa deve trovare la posizione dell'incrocio. Due binari ferroviari corrono affiancati e non si incrociano mai. Una strada e un sentiero possono seguire per un tratto la stessa linea. Nel piano, due rette si comportano sempre in uno di questi tre modi: un punto in comune, nessun punto in comune, oppure tutti i punti in comune. In questa sezione lo dimostriamo con i vettori e troviamo il punto in comune.

## Tre casi

Un punto appartiene a entrambe le rette $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ e $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ quando il suo vettore posizione è $\mathbf{a} + t\mathbf{d}$ per un certo $t$ e anche $\mathbf{b} + s\mathbf{e}$ per un certo $s$. Dobbiamo quindi risolvere
$$ \mathbf{a} + t\mathbf{d} = \mathbf{b} + s\mathbf{e} $$ {#eq:lines-meet}
rispetto ai due numeri $t$ e $s$. Ogni soluzione dà un punto in comune.

::: theorem thm:lines-meet-plane (Due rette nel piano)
Sia $\ell$ la retta $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ e $m$ la retta $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ nel piano.

(a) Se $\mathbf{d}$ ed $\mathbf{e}$ non sono paralleli, le rette si incontrano in un punto solo.

(b) Se $\mathbf{d}$ ed $\mathbf{e}$ sono paralleli, le rette coincidono oppure non hanno alcun punto in comune.
:::

::: proof
(a) Scriviamo l'@eq:lines-meet come $t\mathbf{d} + (-s)\mathbf{e} = \mathbf{b} - \mathbf{a}$. Per il @thm:two-directions, esiste una sola coppia di numeri $t$ e $-s$ con questa proprietà, perché $\mathbf{d}$ ed $\mathbf{e}$ non sono paralleli. Esiste quindi esattamente una soluzione $(t, s)$, e le due rette hanno esattamente un punto in comune.

(b) Se $B$ appartiene a $\ell$, le due rette coincidono per la @prop:line-same-line. Supponiamo che $B$ non appartenga a $\ell$ e che $\mathbf{e} = k\mathbf{d}$. Se esistesse una soluzione $(t, s)$ dell'@eq:lines-meet, allora $\mathbf{b} = \mathbf{a} + t\mathbf{d} - sk\mathbf{d} = \mathbf{a} + (t - sk)\mathbf{d}$, e $B$ sarebbe su $\ell$. Quindi non esiste alcuna soluzione, e le rette non hanno alcun punto in comune.
:::

::: lean thm:lines-meet-plane
:::

Il riquadro qui sopra mostra il teorema così come lo enuncia l'assistente alle dimostrazioni Lean, nella libreria di questo libro, che un computer ha verificato. Per continuare a leggere non serve.

La @fig:line-three-cases mostra i tre casi. Nel caso (b) diciamo che le rette sono parallele, coincidenti o no.

::: figure fig:line-three-cases {fig=s23-line-three-cases width=0.95}
Due rette nel piano. (a) Le direzioni non sono parallele, e le rette si incontrano in un punto. (b) Le direzioni sono parallele, e le rette non hanno alcun punto in comune. (c) Le direzioni sono parallele, e le due equazioni danno una sola retta.
:::

## Trovare il punto d'incontro

In componenti, l'@eq:lines-meet è un sistema di due equazioni, una per $x$ e una per $y$, nelle due incognite $t$ e $s$. Lo risolvi come nei volumi di algebra. Poi sostituisci $t$ nella prima retta e verifichi con $s$ nella seconda.

::: example ex:line-meet
Trova il punto d'incontro delle rette $\ell_1$: $\mathbf{r} = (1, 1) + t(2, 1)$ e $\ell_2$: $\mathbf{r} = (7, 1) + s(-1, 1)$.

Le direzioni $(2, 1)$ e $(-1, 1)$ non sono parallele, quindi le rette si incontrano in un punto. L'@eq:lines-meet in componenti è
$$ 1 + 2t = 7 - s, \qquad 1 + t = 1 + s. $$
La seconda equazione dà $s = t$. Allora la prima dà $1 + 2t = 7 - t$, quindi $t = 2$ e $s = 2$. Il punto è $(1, 1) + 2(2, 1) = (5, 3)$. Verifica: $(7, 1) + 2(-1, 1) = (5, 3)$. La @fig:line-meet mostra le due rette; entrambe raggiungono il punto d'incontro con il valore 2 del parametro.
:::

::: figure fig:line-meet {fig=s23-line-meet width=0.55}
Le rette $\ell_1$ e $\ell_2$ si incontrano in $(5, 3)$. Ciascuna retta raggiunge questo punto con il valore del parametro $t = s = 2$.
:::

Quando una retta ha un'equazione vettoriale e l'altra ha un'equazione $n_1 x + n_2 y = c$, il lavoro è più breve. Sostituisci le equazioni parametriche della prima retta nell'equazione della seconda. Ottieni un'equazione con una sola incognita.

::: example ex:line-meet-normal
Dove la rotta della nave, $\mathbf{r} = (1, 1) + t(2, 1)$, incontra la retta $3x + 4y = 12$? Sostituisci $x = 1 + 2t$ e $y = 1 + t$ nell'equazione:
$$ 3(1 + 2t) + 4(1 + t) = 12, \qquad 7 + 10t = 12, \qquad t = \tfrac{1}{2}. $$
Il punto d'incontro è $(1, 1) + \tfrac{1}{2}(2, 1) = (2, 1.5)$, il punto della @fig:line-normal-equation. Se la nave parte alle 12:00, attraversa questa retta alle 12:05.

Se l'equazione in $t$ non ha soluzione, le rette non si incontrano. Per esempio, la stessa rotta e la retta $x - 2y = 3$ danno $(1 + 2t) - 2(1 + t) = 3$, cioè $-1 = 3$. Nessun valore di $t$ la soddisfa, quindi le rette sono parallele e distinte. Se l'equazione è verificata per ogni $t$, la rotta sta tutta sulla retta.
:::

::: pitfall pit:line-same-parameter (Usa due lettere diverse per due rette)
Due rette richiedono due parametri con nomi diversi. Con le rette dell'@ex:line-meet, se scrivi entrambe con $t$, devi risolvere $1 + 2t = 7 - t$ e $1 + t = 1 + t$. La prima equazione dà $t = 2$, e qui sei fortunato. Con la retta $\mathbf{r} = (7, 1) + t(-1, 2)$ invece, lo stesso errore dà $1 + 2t = 7 - t$ e $1 + t = 1 + 2t$, quindi $t = 2$ e $t = 0$, e concluderesti, sbagliando, che le rette non si incontrano. I due parametri appartengono a due rette diverse e possono assumere valori diversi nel punto in comune.
:::

Per due navi, la stessa lettera ha senso: lì $t$ è il tempo per entrambe. Due rotte possono incrociarsi anche se le navi non si incontrano mai, perché passano dall'incrocio a istanti diversi. L'@exr:line-two-ships ti chiede di esaminare un caso di questo tipo.

::: check chk:intersections
1. Trova il punto d'incontro di $\mathbf{r} = (0, 0) + t(1, 1)$ e $\mathbf{r} = (4, 0) + s(-1, 1)$.
2. Le rette $\mathbf{r} = (1, 0) + t(2, -1)$ e $\mathbf{r} = (0, 3) + s(-4, 2)$ si incontrano?
3. Dove la retta $\mathbf{r} = (0, 2) + t(1, 1)$ incontra la retta $x + 3y = 10$?
:::
