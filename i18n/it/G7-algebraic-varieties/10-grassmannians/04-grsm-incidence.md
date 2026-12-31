---
title: Varietà di incidenza
source: content/G7-algebraic-varieties/10-grassmannians/04-grsm-incidence.md
source_hash: "7ef50028"
translator: agent
reviewed_by: ""
---

## Due proiezioni

Quanto è grande l'insieme di tutte le rette di $\mathbb{P}^3$ che incontrano una data curva? Possiamo scegliere un punto della curva, con un parametro, e poi una retta per questo punto, con due parametri. Ma così contiamo coppie di un punto *e* una retta. Una retta che incontra la curva in due punti viene contata due volte.

Studiiamo quindi le coppie stesse. Prendi prima tutte le coppie di un punto e di una retta per quel punto. L'insieme
$$ I = \{ (x, L) \in \mathbb{P}^3 \times \mathrm{Gr}(2, 4) : x \in L \} . $$
ha due proiezioni (@fig:grsm-incidence). Sopra un punto $x$ sta il piano $\Pi_x$ di tutte le rette per $x$. Sopra una retta $L$ sta la retta stessa. Tutti e due i modi di contare danno la stessa dimensione: $3 + 2 = 5$ e $4 + 1 = 5$.

::: figure fig:grsm-incidence {fig=g7-grsm-incidence width=0.85}
La varietà di incidenza dei punti e delle rette nello spazio, con le sue due proiezioni. Ogni numero è una dimensione. La dimensione in alto è la somma della dimensione in basso e della dimensione della fibra, da tutte e due le parti.
:::

Una **varietà di incidenza** è un sottoinsieme chiuso di un prodotto di varietà i cui punti sono le coppie di oggetti in una data posizione l'uno rispetto all'altro. Esempi di posizioni sono «$x$ appartiene a $W$» e «$W$ è contenuto in $X$». Una proiezione ha spesso fibre facili da comprendere, e l'altra risponde alla domanda. Gli strumenti sono il @thm:vdim-irreducible per la prima proiezione e il @thm:vdim-fibres per la seconda, come nell'@ex:vdim-incidence.

Per $d \ge 1$ sia $S_d$ lo spazio delle forme di grado $d$ in $S = k[x_0, \dots, x_{n - 1}]$. Le ipersuperfici di grado $d$ in $\mathbb{P}^{n - 1}$ sono date dai punti $[F]$ dello spazio proiettivo $\mathbb{P}(S_d)$ di dimensione $\binom{n - 1 + d}{d} - 1$. Ammettiamo tutte le forme non nulle, anche quelle con fattori multipli.

::: proposition prop:grsm-incidence (Due varietà di incidenza) {lean="none: Mathlib has no products of Grassmannians with projective spaces as varieties and no theorem on the dimension of fibres, so these incidence varieties have no statement there"}
Sia $0 < r < n$ e $d \ge 1$.

1. L'insieme $\{ (x, W) \in \mathbb{P}^{n - 1} \times \mathrm{Gr}(r, n) : x \in W \}$ è chiuso e irriducibile, di dimensione $r(n - r) + r - 1$.
2. L'insieme $\{ (W, [F]) \in \mathrm{Gr}(r, n) \times \mathbb{P}(S_d) : F = 0 \text{ su } W \}$ è chiuso e irriducibile, di dimensione
$$ r(n - r) + \dim \mathbb{P}(S_d) - \binom{r - 1 + d}{d} . $$ {#eq:grsm-incidence-dim}
:::

::: proof
Dimostriamo la parte 1. La parte 2 è l'@exr:grsm-incidence.

Sia $x = [w]$ e sia $\omega$ il prodotto esterno di una base di $W$. Allora $w \in W$ se e solo se $w \wedge \omega = 0$ (@cor:wedge-span). Le coordinate di $w \wedge \omega$ sono biomogenee di grado $(1, 1)$ nelle coordinate di $w$ e nelle $p_I(W)$. Quindi l'insieme è chiuso (@prop:mrat-product). È una varietà proiettiva.

Prendi ora la proiezione su $\mathrm{Gr}(r, n)$. La fibra sopra $W$ è lo spazio lineare $\mathbb{P}(W)$ di $\mathbb{P}^{n - 1}$. È irriducibile di dimensione $r - 1$ e non è mai vuota. La varietà $\mathrm{Gr}(r, n)$ è irriducibile di dimensione $r(n - r)$ per la @prop:grsm-charts. Quindi il @thm:vdim-irreducible dà l'affermazione.
:::

Nella parte 2 il numero $\binom{r - 1 + d}{d}$ è il numero di condizioni: è la dimensione dello spazio delle forme di grado $d$ su $W$. Per una retta ci sono $d + 1$ condizioni.

## Rette che incontrano una varietà

::: proposition prop:grsm-meeting (Rette che incontrano una varietà) {lean="none: Mathlib has no Grassmannian as a variety and no theorem on the dimension of fibres, so the variety of lines that meet X has no statement there"}
Sia $X \subsetneq \mathbb{P}^{n - 1}$ una varietà proiettiva irriducibile di dimensione $m$, con $n \ge 3$. L'insieme delle rette che incontrano $X$ è un sottoinsieme chiuso e irriducibile di $\mathrm{Gr}(2, n)$ di dimensione $m + n - 2$.
:::

::: proof
Sia $I_X$ l'insieme delle coppie $(x, L)$ con $x \in X \cap L$. Per la parte 1 della @prop:grsm-incidence è una varietà proiettiva. La fibra sopra un punto $x = [w]$ di $X$ è l'insieme di tutte le rette per $x$. Sono i punti $[w \wedge v]$, e formano uno spazio lineare dello spazio di Plücker, di dimensione $n - 2$. Quindi $I_X$ è irriducibile di dimensione $m + n - 2$ per il @thm:vdim-irreducible.

L'insieme in questione è l'immagine $Z$ di $I_X$ in $\mathrm{Gr}(2, n)$. Quindi è chiuso (@cor:mrat-image) e irriducibile. Per la sua dimensione scegli un punto $q \notin X$, un punto $x \in X$ e la retta $L$ per $q$ e $x$. L'insieme $X \cap L$ è un sottoinsieme chiuso di $L$. Non è $L$ e non è vuoto, quindi è finito. Perciò la fibra di $I_X \to Z$ sopra $L$ ha dimensione $0$. Per la parte 1 del @thm:vdim-fibres, $0 \ge \dim I_X - \dim Z$. Poiché $\dim Z \le \dim I_X$, le due dimensioni sono uguali.
:::

Per un punto di $\mathbb{P}^3$ otteniamo il piano $\Pi_x$, di dimensione $2$. Per una retta di $\mathbb{P}^3$ otteniamo la dimensione $3$, in accordo con la sezione iperpiana della @sec:grsm-klein. Anche per una curva la dimensione è $3$. L'@exr:grsm-chow mostra che c'è una sola equazione, e il suo grado è il numero di punti in cui un piano generale incontra la curva. Tutte le rette incontrano una superficie in $\mathbb{P}^3$: la dimensione è $2 + 2 = 4$.

## Bandiere

Un punto su una retta in un piano è una *bandiera* in $\mathbb{P}^3$. In A2 una bandiera ha un sottospazio di ogni dimensione, e lo chiamiamo *bandiera completa*. Qui una bandiera è una catena di sottospazi di date dimensioni.

::: definition def:grsm-flag (Varietà di bandiere)
Sia $0 < r_1 < r_2 < \dots < r_m < n$. La **varietà di bandiere** $\mathrm{Fl}(r_1, \dots, r_m; n)$ è l'insieme delle catene
$$ W_1 \subset W_2 \subset \dots \subset W_m \subset k^n , \qquad \dim W_i = r_i , $$
come sottoinsieme di $\mathrm{Gr}(r_1, n) \times \dots \times \mathrm{Gr}(r_m, n)$.
:::

::: lean def:grsm-flag
:::

Questo insieme è chiuso, quindi è una varietà proiettiva. Per vederlo, sia $\omega$ il prodotto esterno di una base di $W_2$. La condizione $W_1 \subset W_2$ dice che $w \wedge \omega = 0$ per i vettori di base $w$ di $W_1$. Su una carta $G_I$ di $\mathrm{Gr}(r_1, n)$ questi vettori sono le righe della matrice $X$ della @prop:grsm-charts. Quindi la condizione è data da polinomi nelle coordinate della carta e in $\omega$, lineari in $\omega$. Per la @prop:mrat-product questo è un insieme chiuso sopra ogni carta. Le carte formano un ricoprimento aperto, quindi la condizione è chiusa. Le condizioni per gli altri passi sono analoghe.

::: example ex:grsm-flags (Un punto, una retta e un piano)
La varietà di incidenza $I$ della @fig:grsm-incidence è $\mathrm{Fl}(1, 2; 4)$. La varietà $\mathrm{Fl}(1, 2, 3; 4)$ di tutte le bandiere complete in $\mathbb{P}^3$ va su $\mathbb{P}^3$ per mezzo del punto. Le rette per questo punto formano un $\mathbb{P}^2$, e i piani che contengono una retta data formano un $\mathbb{P}^1$. Quindi la dimensione è $3 + 2 + 1 = 6$.
:::

L'@exr:grsm-full-flags tratta le bandiere complete in $k^n$.

::: check chk:grsm-incidence
1. Qual è la dimensione della varietà delle coppie $(x, h)$ di un punto $x$ e un piano $h$ in $\mathbb{P}^3$ con $x \in h$? Calcola con tutte e due le proiezioni.
2. Quante condizioni sono per una superficie di grado $d$ in $\mathbb{P}^3$ contenere un piano dato? Confronta con la dimensione dello spazio delle forme di grado $d - 1$.
3. Siano $C$ e $C'$ due curve disgiunte in $\mathbb{P}^3$. Quale dimensione ti aspetti per l'insieme delle rette che incontrano tutte e due? Dimostralo per due rette sghembe.
:::
