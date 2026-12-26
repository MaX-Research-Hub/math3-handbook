---
title: Anelli locali regolari
label: sec:rlr-regular
source: content/A7-commutative-algebra/11-regular-local-rings/03-rlr-regular.md
source_hash: "f6a2bdcf"
translator: agent
reviewed_by: ""
---

## Definizione e primi esempi

::: definition def:rlr-regular-local (Anello locale regolare)
Un anello locale noetheriano $(A, \mathfrak{m}, k)$ è un **anello locale regolare** se $\operatorname{edim} A = \dim A$.
:::

::: lean def:rlr-regular-local
:::

Per la @prop:rlr-dim-edim questo significa che $\mathfrak{m}$ ha un insieme di $\dim A$ generatori. Dalla disuguaglianza $\dim A \le \operatorname{edim} A$ si ricava un criterio comodo: se $\mathfrak{m}$ ha $r$ generatori e $\dim A \ge r$, allora $A$ è regolare di dimensione $r$. In dimensione $0$ la definizione richiede $\mathfrak{m} = 0$. Quindi gli anelli locali regolari di dimensione $0$ sono i campi, e $k[x]/(x^2)$ non è regolare.

::: example ex:rlr-first (Anelli locali regolari)
- $\mathbb{Z}_{(p)}$ ha l'ideale massimale $(p)$ e dimensione $1$.
- $k[[x_1, \dots, x_n]]$ è il completamento di $k[x_1, \dots, x_n]_{(x_1, \dots, x_n)}$ (@prop:acmp-power-series). È noetheriano e locale, il suo ideale massimale è $(x_1, \dots, x_n)$, e la sua dimensione è $n$ per il @cor:hsam-completion. Quindi è regolare.
- L'anello $\mathbb{Z}[x]_{(p, x)}$ ha l'ideale massimale $(p, x)$, e $0 \subset (p) \subset (p, x)$ dà $\dim \ge 2$. Quindi è regolare di dimensione $2$, e non contiene nessun campo.
:::

Nell'origine il nodo, la cuspide e il cono non sono regolari, per l'@ex:rlr-edim. La @fig:rlr-edim confronta le due curve con una retta.

::: figure fig:rlr-edim {fig=a7-rlr-edim width=0.95}
Una retta, un nodo e una cuspide nell'origine, con la dimensione e la dimensione di immersione dell'anello locale. L'anello è regolare per la retta, dove i numeri coincidono. Per le due curve singolari i numeri sono $1$ e $2$.
:::

## Punti dello spazio affine

Su un campo algebricamente chiuso gli ideali massimali di $k[x_1, \dots, x_n]$ sono gli ideali $(x_1 - a_1, \dots, x_n - a_n)$, con $n$ generatori. Su altri campi ci sono più ideali massimali, come $(x^2 + 1)$ in $\mathbb{R}[x]$. Nemmeno per questi servono più di $n$ generatori.

::: proposition prop:rlr-polynomial-local (Anelli locali dello spazio affine)
Sia $k$ un campo qualsiasi, $P = k[x_1, \dots, x_n]$ e $\mathfrak{n}$ un ideale massimale di $P$. Allora $\mathfrak{n}$ è generato da $n$ elementi, e $P_{\mathfrak{n}}$ è un anello locale regolare di dimensione $n$.
:::

::: proof
Troviamo un generatore per ogni variabile. Per $0 \le i \le n$ poniamo $P_i = k[x_1, \dots, x_i]$ e $\mathfrak{n}_i = \mathfrak{n} \cap P_i$. Per la @prop:nlst-residue-fields, applicata all'inclusione $P_i \subseteq P$, $\mathfrak{n}_i$ è un ideale massimale di $P_i$. Quindi $K_i = P_i/\mathfrak{n}_i$ è un campo.

Mostriamo per induzione su $i$ che $\mathfrak{n}_i$ è generato da $i$ elementi. Per $i = 0$ si ha $\mathfrak{n}_0 = 0$. Per $i \ge 1$ il quoziente di $P_i = P_{i-1}[x_i]$ per $\mathfrak{n}_{i-1}P_i$ è $K_{i-1}[x_i]$. L'immagine di $\mathfrak{n}_i$ è un ideale massimale di questo dominio a ideali principali, quindi è generato da un polinomio. Solleviamolo a $h_i \in \mathfrak{n}_i$. Allora $\mathfrak{n}_i = \mathfrak{n}_{i-1}P_i + (h_i)$, che ha $i$ generatori.

Quindi $\mathfrak{n} = \mathfrak{n}_n$ ha $n$ generatori, ed essi generano l'ideale massimale di $P_{\mathfrak{n}}$. Per il @cor:nlst-polynomial-dimension l'altezza di $\mathfrak{n}$ è $n$, e $\dim P_{\mathfrak{n}} = n$. Quindi $\operatorname{edim} P_{\mathfrak{n}} \le n = \dim P_{\mathfrak{n}}$, e $P_{\mathfrak{n}}$ è regolare.
:::

::: lean prop:rlr-polynomial-local
:::

Per $\mathfrak{n} = (x^2 + 1, y - x)$ in $\mathbb{R}[x, y]$ il campo residuo è $\mathbb{C}$. La dimostrazione trova $h_1 = x^2 + 1$ e $h_2 = y - x$. Lo spazio cotangente ha dimensione $2$ su $\mathbb{C}$, e dimensione $4$ su $\mathbb{R}$.

## Dimensione uno

::: proposition prop:rlr-dimension-one (Regolare di dimensione uno)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano di dimensione $1$. Allora $A$ è regolare esattamente quando $A$ è un anello di valutazione discreta.
:::

::: proof
L'ideale massimale di un DVR è principale per il @thm:dede-dvr, quindi $\operatorname{edim} A \le 1 = \dim A$, e $A$ è regolare.

Viceversa, sia $\mathfrak{m} = (\pi)$. Mostriamo prima che $A$ è un dominio. Se $\pi$ fosse nilpotente, allora $\mathfrak{m}$ sarebbe l'unico ideale primo, e $\dim A = 0$. Quindi $\pi^n \ne 0$ per ogni $n$. Siano $a, b \in A$ non nulli. Per il teorema di intersezione di Krull (@thm:acmp-krull-intersection), $\bigcap_n \mathfrak{m}^n = 0$. Quindi esiste il più grande $r$ tale che $a \in (\pi^r)$, e $a = u\pi^r$ con $u \notin \mathfrak{m}$, un elemento invertibile. Allo stesso modo $b = v\pi^s$ con un elemento invertibile $v$. Allora $ab = uv\pi^{r+s} \ne 0$. Quindi $A$ è un dominio con un ideale massimale principale, e si applica il @thm:dede-dvr.
:::

::: lean prop:rlr-dimension-one
:::

Quindi gli anelli locali regolari generalizzano i DVR a ogni dimensione. Qui non serve supporre che $A$ sia un dominio. La prossima sezione lo dimostra in ogni dimensione.

::: check chk:rlr-regular
1. $\mathbb{Z}/p^2$ è un anello locale regolare? E $\mathbb{Z}/p$?
2. Trova due generatori dell'ideale massimale di $\mathbb{Q}[x, y]$ nel punto $(\sqrt 2, \sqrt 2)$, il nucleo di $x, y \mapsto \sqrt 2$.
3. Per quali $n$ l'anello locale di $k[x, y]/(y - x^n)$ nell'origine è un DVR, dove $n \ge 1$?
:::
