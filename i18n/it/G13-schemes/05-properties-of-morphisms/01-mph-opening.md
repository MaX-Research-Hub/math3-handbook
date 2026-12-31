---
title: Quali immagini sono possibili
source: content/G13-schemes/05-properties-of-morphisms/01-mph-opening.md
source_hash: "6ee34b14"
translator: agent
reviewed_by: ""
---

## Un'applicazione del piano

Sia $k$ un campo e $f : \mathbb{A}^2_k \to \mathbb{A}^2_k$ il morfismo $(x, y) \mapsto (x, xy)$. Corrisponde all'omomorfismo $k[u, v] \to k[x, y]$ con $u \mapsto x$ e $v \mapsto xy$. Nell'@exr:fpr-chart-of-blowup hai trovato la fibra sopra ogni punto $P$ del codominio, chiusa o meno. Siano $a$ e $b$ i valori di $u$ e $v$ in $\kappa(P)$. La fibra è $\operatorname{Spec}\kappa(P)[x, y]/(x - a, xy - b)$.

- Per $a \ne 0$ la fibra è un punto, con $y = b/a$.
- Per $a = 0$ e $b \ne 0$ la fibra è vuota.
- Per $a = b = 0$ la fibra è la retta $\operatorname{Spec} k[y]$.

Quindi l'immagine è
$$ f(\mathbb{A}^2_k) = D(u) \cup V(u, v) . $$ {#eq:mph-opening-image}

::: example ex:mph-opening (Un'immagine che non è né aperta né chiusa)
L'insieme @eq:mph-opening-image contiene l'aperto $D(u)$, che è denso. Non è tutto il piano, quindi non è chiuso. È aperto? Il complementare contiene il punto $(u)$, il punto generico della retta $V(u)$: lì $a = 0$, e $b$ è la coordinata della retta. La chiusura di questo punto è $V(u)$, che contiene l'origine. L'origine appartiene all'immagine. Quindi il complementare non è chiuso, e l'immagine non è aperta.

Non è nemmeno l'intersezione di un aperto $U$ e di un chiuso $Z$. Un tale $Z$ contiene l'insieme denso $D(u)$. Quindi $Z$ è il piano, e l'immagine sarebbe $U$. Ma essa è l'unione di due intersezioni di questo tipo, $D(u)$ e $V(u, v)$.
:::

Un insieme della forma $U \cap Z$, con $U$ aperto e $Z$ chiuso, si dice *localmente chiuso*. Quindi qui l'immagine è un'unione di due insiemi localmente chiusi.

Possiamo contare l'immagine sopra un campo finito. I punti di $f(\mathbb{A}^2_k)$ con valori in $\mathbb{F}_p$, per $k = \mathbb{F}_p$, sono le coppie $(a, b)$ con $a \ne 0$ e la coppia $(0, 0)$. Questo dà $(p - 1)p + 1 = p^2 - p + 1$ coppie. Un programma che applica $f$ a tutte le $p^2$ coppie trova lo stesso risultato.

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
| --- | --- | --- | --- | --- | --- | --- |
| coppie nell'immagine | $3$ | $7$ | $21$ | $43$ | $111$ | $157$ |

## Ciò che una figura reale nasconde

La @fig:mph-opening mostra punti con coordinate reali. Per l'applicazione $f$ questo dà la risposta giusta. Per l'applicazione $g : \mathbb{A}^1_{\mathbb{R}} \to \mathbb{A}^1_{\mathbb{R}}$, $t \mapsto t^2$, non lo dà. I numeri reali che sono quadrati formano una semiretta. Un sottoinsieme di $\mathbb{R}$ descritto da equazioni polinomiali e dalle loro negazioni è finito o ha complementare finito, e per una semiretta non vale nessuna delle due cose. Ma $g$ è suriettiva come applicazione di schemi. La fibra sopra $-1$ è $\operatorname{Spec}\mathbb{R}[t]/(t^2 + 1) = \operatorname{Spec}\mathbb{C}$, un punto.

::: pitfall pit:mph-rational-image (L'immagine dei punti e i punti dell'immagine)
Sia $f : X \to Y$ un morfismo di schemi su un campo $k$. Un punto $y$ appartiene a $f(X)$ quando la fibra $X_y$ non è vuota. È l'immagine di un punto a valori in $k$ solo quando $X_y$ ne ha uno. In questo capitolo la parola immagine significa $f(X)$, l'insieme di tutti i $y$ con $X_y \ne \varnothing$.
:::

## Immagini sopra gli interi

La stessa domanda ha senso sopra $\mathbb{Z}$. Considera tre morfismi verso $\operatorname{Spec}\mathbb{Z}$.

1. L'anello $\mathbb{Z}[x]/(2x - 1)$ è $\mathbb{Z}[1/2]$. La fibra sopra un primo dispari $p$ è un punto, e lo stesso vale per la fibra sopra $(0)$. La fibra sopra $2$ è lo spettro di $\mathbb{F}_2[x]/(-1) = 0$, quindi è vuota. L'immagine è l'aperto $D(2)$. Non è chiuso, poiché contiene il punto generico.
2. L'anello $\mathbb{Z}/6$ dà due punti, sopra $2$ e $3$. L'immagine è chiusa.
3. L'anello $\mathbb{Q}$ dà un punto, sopra $(0)$. L'immagine è $\{(0)\}$. Un aperto di $\operatorname{Spec}\mathbb{Z}$ non vuoto contiene tutti i primi tranne un numero finito. Quindi un insieme localmente chiuso che contiene $(0)$ è infinito, e l'immagine non è un'unione finita di insiemi localmente chiusi.

Qual è la differenza tra $\mathbb{Z}[1/2]$ e $\mathbb{Q}$? Per $\mathbb{Z}[1/2]$ basta un nuovo elemento. Per $\mathbb{Q}$ non basta nessun numero finito di nuovi elementi: un numero finito di frazioni ha solo un numero finito di primi ai denominatori. Questa è la condizione della @sec:mph-finite-type, e lì dimostriamo che è l'unica che ci serve.

::: check chk:mph-opening
1. Trova l'immagine di $(x, y) \mapsto (x, x^2y)$ e di $(x, y) \mapsto (xy, xy^2)$, come nell'@eq:mph-opening-image.
2. Sia $k = \mathbb{F}_p$ con $p$ dispari. Quante coppie di $\mathbb{F}_p^2$ sono immagini di coppie con $(x, y) \mapsto (x, y^2)$? Qual è l'immagine di questo morfismo di schemi?
3. Trova l'immagine di $\operatorname{Spec}\mathbb{Z}[x]/(6x^2 - 2x) \to \operatorname{Spec}\mathbb{Z}$.
4. L'immagine di $\operatorname{Spec}\mathbb{Z}_{(2)} \to \operatorname{Spec}\mathbb{Z}$ è un'unione finita di insiemi localmente chiusi?
:::
