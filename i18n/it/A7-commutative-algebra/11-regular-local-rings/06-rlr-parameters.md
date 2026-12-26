---
title: I sistemi regolari di parametri
label: sec:rlr-parameters
source: content/A7-commutative-algebra/11-regular-local-rings/06-rlr-parameters.md
source_hash: "14707d83"
translator: agent
reviewed_by: ""
---

## Coordinate in un punto

::: definition def:rlr-regular-parameters (Sistema regolare di parametri)
Sia $(A, \mathfrak{m}, k)$ un anello locale regolare di dimensione $d$. Un **sistema regolare di parametri** di $A$ è una successione di $d$ elementi $x_1, \dots, x_d$ che genera $\mathfrak{m}$.
:::

::: lean def:rlr-regular-parameters
:::

È un [[system-of-parameters|sistema di parametri]], ma la definizione chiede qualcosa di più. In $k[x, y]_{(x, y)}$ la successione $x, y^2$ è un sistema di parametri, ma non regolare. Per la @prop:rlr-dim-edim, $d$ elementi di $\mathfrak{m}$ formano un sistema regolare di parametri esattamente quando le loro classi formano una base di $\mathfrak{m}/\mathfrak{m}^2$. Per un DVR è un solo elemento, un uniformizzante.

::: proposition prop:rlr-quotient (Quozienti regolari)
Sia $(A, \mathfrak{m}, k)$ un anello locale regolare di dimensione $d$.

1. Siano $x_1, \dots, x_i \in \mathfrak{m}$. Le tre condizioni seguenti sono equivalenti. L'anello $A/(x_1, \dots, x_i)$ è regolare di dimensione $d - i$. Le classi di $x_1, \dots, x_i$ in $\mathfrak{m}/\mathfrak{m}^2$ sono linearmente indipendenti. Gli elementi $x_1, \dots, x_i$ fanno parte di un sistema regolare di parametri di $A$.
2. Sia $I \subseteq \mathfrak{m}$ un ideale tale che $A/I$ sia regolare. Allora $I$ è generato da una parte di un sistema regolare di parametri di $A$.
:::

::: proof
1. Le classi indipendenti si completano a una base di $\mathfrak{m}/\mathfrak{m}^2$, e i sollevamenti di una base formano un sistema regolare di parametri. Quindi le ultime due condizioni sono equivalenti. Poniamo $B = A/(x_1, \dots, x_i)$ e sia $w$ la dimensione dello spazio generato dalle classi. Per il @lem:rlr-cut, $\operatorname{edim} B = d - w \ge d - i$. Se $B$ è regolare di dimensione $d - i$, allora $w = i$ e le classi sono indipendenti. Viceversa, sia $w = i$. Per la @prop:hsam-parameters-exist, $\dim B \ge d - i = \operatorname{edim} B$. Poiché $\dim B \le \operatorname{edim} B$, $B$ è regolare di dimensione $d - i$.
2. Sia $W$ l'immagine di $I$ in $\mathfrak{m}/\mathfrak{m}^2$ e sia $i = \dim_k W$. Per il @lem:rlr-cut, $\dim A/I = \operatorname{edim} A/I = d - i$. Scegliamo $x_1, \dots, x_i \in I$ le cui classi formano una base di $W$. Per il punto 1, $B = A/(x_1, \dots, x_i)$ è regolare di dimensione $d - i$, quindi è un dominio per il @thm:rlr-domain. Sia $J = I/(x_1, \dots, x_i)$, un ideale di $B$ con $B/J = A/I$. Se $J \neq 0$, prendiamo una catena di primi di $B$ che contengono $J$, di lunghezza $\dim B/J$. Il primo $0$ di $B$ non contiene $J$, quindi rende la catena più lunga, e $\dim B > \dim B/J = d - i$, il che è falso. Dunque $J = 0$ e $I = (x_1, \dots, x_i)$.
:::

::: lean prop:rlr-quotient
:::

::: corollary cor:rlr-hypersurface (Dividere per un elemento)
Sia $A$ un anello locale regolare e $f \in \mathfrak{m}$ non nullo. Allora $A/(f)$ è regolare se e solo se $f \notin \mathfrak{m}^2$.
:::

::: proof
Poiché $A$ è un dominio, $\dim A/(f) = \dim A - 1$ (@prop:hsam-hypersurface). Per il @lem:rlr-cut, $\operatorname{edim} A/(f)$ è $\dim A - 1$ se $f \notin \mathfrak{m}^2$ e $\dim A$ se $f \in \mathfrak{m}^2$.
:::

::: lean cor:rlr-hypersurface
:::

Insieme alla @prop:rlr-polynomial-local questo risolve il caso delle ipersuperfici su ogni campo. Sia $P = k[x_1, \dots, x_n]$ e sia $f \ne 0$ contenuto in un ideale massimale $\mathfrak{n}$ di $P$. L'anello locale di $P/(f)$ in $\mathfrak{n}$ è regolare esattamente quando $f$ non appartiene a $\mathfrak{n}^2P_{\mathfrak{n}}$.

Come suggerisce la @fig:rlr-parameters, con un sistema regolare di parametri si abbassa la dimensione di $A$ di uno alla volta. Ogni anello $A/(x_1, \dots, x_i)$ lungo il percorso è un anello locale regolare, quindi è un dominio. Dunque i primi
$$ 0 \subset (x_1) \subset (x_1, x_2) \subset \dots \subset (x_1, \dots, x_d) = \mathfrak{m} $$ {#eq:rlr-chain}
formano una catena di lunghezza $d$. In ogni quoziente l'elemento successivo $x_{i+1}$ non è un divisore dello zero.

::: figure fig:rlr-parameters {fig=a7-rlr-parameters width=0.6}
Una superficie liscia vicino a un punto, con due curve $x_1 = 0$ e $x_2 = 0$ su di essa che si intersecano nel punto in direzioni diverse. Le funzioni $x_1$ e $x_2$ formano un sistema regolare di parametri. Dividendo per una di esse si ottiene l'anello locale di una curva, e dividendo per tutte e due resta il punto.
:::

## Il completamento

::: proposition prop:rlr-completion (Regolarità e completamento)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano con completamento $\mathfrak{m}$-adico $\hat A$. Allora $A$ è regolare se e solo se $\hat A$ è regolare. In tal caso un sistema regolare di parametri di $A$ è anche un sistema regolare di parametri di $\hat A$.
:::

::: proof
Per il @thm:acmp-noetherian e la @prop:acmp-local, $\hat A$ è un anello locale noetheriano con ideale massimale $\hat{\mathfrak{m}} = \mathfrak{m}\hat A$ e campo residuo $k$. Per la @prop:acmp-complete, $\hat A/\hat{\mathfrak{m}}^2 \cong A/\mathfrak{m}^2$. Gli ideali massimali di questi due anelli corrispondono, quindi $\hat{\mathfrak{m}}/\hat{\mathfrak{m}}^2 \cong \mathfrak{m}/\mathfrak{m}^2$ e $\operatorname{edim} \hat A = \operatorname{edim} A$. Inoltre $\dim \hat A = \dim A$ (@cor:hsam-completion). Questo dimostra la prima affermazione. Se $x_1, \dots, x_d$ generano $\mathfrak{m}$, generano $\mathfrak{m}\hat A$.
:::

::: lean prop:rlr-completion
:::

Dunque il completamento di un anello locale regolare è di nuovo un dominio (@thm:rlr-domain). Questo è più forte della stessa affermazione per $A$. L'anello locale del nodo nell'@ex:rlr-two-branches è un dominio, ma per $\operatorname{char} k \ne 2$ il suo completamento non lo è. In questo senso, solo un ramo passa per un punto regolare.

Ad esempio, $k[x, y]_{(x, y)}$ e l'anello locale della sfera $x^2 + y^2 + z^2 = 1$ su $\mathbb{Q}$ in $(0, 0, 1)$ sono regolari di dimensione $2$. Hanno entrambi completamento $k[[X, Y]]$ con $k = \mathbb{Q}$. In generale, se un anello locale regolare di dimensione $d$ contiene un campo che la proiezione sul quoziente manda isomorficamente sul campo residuo, allora il suo completamento è $k[[X_1, \dots, X_d]]$ (@exr:rlr-completion).

::: check chk:rlr-parameters
1. Quali delle coppie $(x + y, x - y)$, $(x + y^2, y)$ e $(x, xy)$ sono sistemi regolari di parametri di $\mathbb{Q}[x, y]_{(x, y)}$?
2. Per quali primi $p$ l'anello $\mathbb{Z}[x]_{(p, x)}/(x^2 - p)$ è regolare? E $\mathbb{Z}[x]_{(p, x)}/(x^2 - p^2)$?
3. Scrivi la catena dell'@eq:rlr-chain per $\mathbb{Z}[x]_{(p, x)}$ con $x_1 = p$.
:::
