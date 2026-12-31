---
title: Un criterio di irriducibilità
source: content/G7-algebraic-varieties/04-dimension-of-varieties/06-vdim-irreducible.md
source_hash: "bb6d0391"
translator: agent
reviewed_by: ""
---

## Punti su iperpiani

Può essere difficile vedere dalle equazioni che una varietà è irriducibile. Spesso c'è un modo più semplice: manda la varietà su una varietà irriducibile e guarda le fibre.

::: example ex:vdim-incidence (Un punto su un iperpiano)
Un iperpiano $a_0x_0 + \dots + a_nx_n = 0$ in $\mathbb{P}^n$ è determinato da un punto $a = [a_0 : \dots : a_n]$ di un altro $\mathbb{P}^n$. Le coppie di un punto e di un iperpiano che passa per quel punto formano l'insieme chiuso
$$ I = \{ (x, a) \in \mathbb{P}^n \times \mathbb{P}^n : a_0x_0 + \dots + a_nx_n = 0 \} . $$
La fibra della seconda proiezione sopra $a$ è l'iperpiano stesso, un $\mathbb{P}^{n - 1}$. Ci si aspetta quindi che $I$ sia irriducibile di dimensione $n + (n - 1) = 2n - 1$. Per $n = 1$ questo è vero: $I$ è il grafico di $[a_0 : a_1] \mapsto [-a_1 : a_0]$, una curva isomorfa a $\mathbb{P}^1$.
:::

::: theorem thm:vdim-irreducible (Irriducibilità dalle fibre) {lean="none: Mathlib has no theorem on the dimension of fibres of morphisms of varieties, so this criterion for irreducibility has no statement there"}
Sia $\varphi : X \to Y$ un morfismo suriettivo tra varietà quasi-proiettive che manda insiemi chiusi in insiemi chiusi, per esempio con $X$ proiettiva (@cor:mrat-image). Supponi che $Y$ sia irriducibile e che tutte le fibre di $\varphi$ siano irriducibili e abbiano la stessa dimensione $e$. Allora $X$ è irriducibile e $\dim X = \dim Y + e$.
:::

::: proof
Siano $X_1, \dots, X_l$ le componenti di $X$. Gli insiemi $\varphi(X_i)$ sono chiusi e la loro unione è l'insieme irriducibile $Y$. Quindi alcuni di essi coincidono con $Y$, diciamo quelli con $i \le t$. Per $i \le t$ poni $e_i = \dim X_i - \dim Y$ e sia $\varphi_i : X_i \to Y$ la restrizione di $\varphi$.

Per il @thm:vdim-fibres esiste un sottoinsieme aperto non vuoto di $Y$ sopra il quale ogni fibra $\varphi_i^{-1}(q)$ con $i \le t$ ha dimensione $e_i$. Lo restringiamo in modo che non incontri gli insiemi chiusi $\varphi(X_i)$ con $i > t$. Scegli lì un punto $q$. La fibra $\varphi^{-1}(q)$ è irriducibile ed è l'unione degli insiemi chiusi $\varphi_1^{-1}(q), \dots, \varphi_t^{-1}(q)$. Quindi coincide con uno di essi, diciamo con il primo. Quindi $e_1 = e$.

Ora sia $q$ un punto qualsiasi di $Y$. L'insieme $\varphi_1^{-1}(q)$ non è vuoto, poiché $\varphi(X_1) = Y$. Per la parte 1 del @thm:vdim-fibres la sua dimensione è almeno $e_1 = e$. È un sottoinsieme chiuso dell'insieme irriducibile $\varphi^{-1}(q)$ di dimensione $e$, quindi i due insiemi coincidono. Questo vale per ogni $q$, quindi $X_1 = X$.
:::

Nell'@ex:vdim-incidence la varietà $I$ è proiettiva e tutte le fibre sopra $\mathbb{P}^n$ sono irriducibili di dimensione $n - 1$. Quindi $I$ è irriducibile di dimensione $2n - 1$, per ogni $n \ge 1$.

::: pitfall pit:vdim-closed-map (L'applicazione deve essere chiusa)
Sia $X = V(xy - 1) \cup \{ (0, 0) \}$ e sia $\varphi : X \to \mathbb{A}^1$ la proiezione sulla coordinata $x$. Tutte le fibre sono punti singoli, quindi sono irriducibili di dimensione $0$, e $\mathbb{A}^1$ è irriducibile. Ma $X$ ha due componenti. L'immagine dell'insieme chiuso $V(xy - 1)$ non è chiusa.
:::

## Matrici di rango piccolo

Identifica le matrici $m \times n$ su $k$ con i punti di $\mathbb{A}^{mn}$. Le matrici di rango al più $r$ formano un sottoinsieme chiuso $M_r$, poiché sono gli zeri comuni di tutti i [[minor|minori]] di ordine $r + 1$.

::: definition def:vdim-determinantal (Varietà determinantale)
Per $0 \le r \le \min(m, n)$ la **varietà determinantale** $M_r = M_r(m, n) \subseteq \mathbb{A}^{mn}$ è l'insieme delle matrici $m \times n$ di rango al più $r$.
:::

::: lean def:vdim-determinantal
:::

Quanti parametri ha una matrice di rango $1$ e dimensione $2 \times 3$? È un prodotto $BC$ di una colonna $B \in k^2$ e di una riga $C \in k^3$. Sono $5$ parametri. Ma $(gB)(g^{-1}C)$ dà la stessa matrice per ogni $g \ne 0$. Quindi si perde un parametro e ci si aspetta dimensione $4$ (@fig:vdim-ranks). La dimostrazione generale è la stessa.

::: figure fig:vdim-ranks {fig=g7-vdim-ranks width=0.72}
Le matrici $2 \times 3$ per rango, in uno schizzo. La matrice nulla è un punto, le matrici di rango al più $1$ formano una varietà di dimensione $4$, e tutte le matrici formano $\mathbb{A}^6$.
:::

::: proposition prop:vdim-determinantal (Dimensione delle varietà determinantali) {lean="none: Mathlib has the variety of matrices of rank at most r only as a set, without its irreducibility and the dimension r(m + n - r)"}
Sia $0 \le r \le \min(m, n)$. La varietà $M_r \subseteq \mathbb{A}^{mn}$ è irriducibile e
$$ \dim M_r = r(m + n - r) , \qquad mn - \dim M_r = (m - r)(n - r) . $$ {#eq:vdim-determinantal}
:::

::: proof
Per $r = 0$ l'insieme è un punto. Sia $r \ge 1$. Una matrice ha rango al più $r$ esattamente quando è il prodotto di una matrice $m \times r$ per una matrice $r \times n$. Quindi il morfismo
$$ \mu : \mathbb{A}^{m \times r} \times \mathbb{A}^{r \times n} \to M_r , \qquad (B, C) \mapsto BC $$
è suriettivo. Il dominio è uno spazio affine di dimensione $mr + rn$. L'immagine di un insieme irriducibile è irriducibile, quindi $M_r$ è irriducibile.

Sia $A = B_0C_0$ di rango esattamente $r$. Allora $B_0$ e $C_0$ hanno rango $r$. Mostriamo che
$$ \mathrm{GL}_r(k) \to \mu^{-1}(A) , \qquad g \mapsto (B_0g, \, g^{-1}C_0) $$ {#eq:vdim-rank-fibre}
è un isomorfismo di varietà. Sia $BC = A$. Le colonne di $B$ generano lo spazio delle colonne di $A$, e allo stesso modo le colonne di $B_0$. Quindi $B = B_0g$ per un unico $g \in \mathrm{GL}_r(k)$. Allora $B_0(gC) = B_0C_0$. Poiché $B_0$ è iniettiva come applicazione lineare, $C = g^{-1}C_0$. Quindi l'applicazione è biiettiva. Per la sua inversa scegli $r$ righe di $B_0$ che formano una matrice invertibile $B_0'$ e siano $B'$ le stesse righe di $B$. Allora $g = (B_0')^{-1}B'$ è dato da polinomi negli elementi di $B$.

Le matrici di rango esattamente $r$ formano un sottoinsieme aperto non vuoto di $M_r$. Sopra i suoi punti le fibre di $\mu$ hanno dimensione $\dim \mathrm{GL}_r(k) = r^2$. Per la parte 2 del @thm:vdim-fibres questo dà $mr + rn - \dim M_r$. Quindi $\dim M_r = r(m + n - r)$ e $mn - r(m + n - r) = (m - r)(n - r)$.
:::

Il numero dei minori $(r + 1) \times (r + 1)$ è di solito molto maggiore della codimensione. Per le matrici $2 \times 3$ di rango al più $1$ ci sono tre minori e la codimensione è $2$. La varietà proiettiva con cono $M_1(2, 3)$ è la varietà di Segre $\mathbb{P}^1 \times \mathbb{P}^2 \subseteq \mathbb{P}^5$ (@prop:mrat-segre). La sua dimensione è $3 = 4 - 1$, come dice il @lem:vdim-cone.

::: check chk:vdim-irreducible
1. Trova la dimensione della varietà di tutte le matrici $n \times n$ di determinante $0$, prima con una sola equazione, poi con l'@eq:vdim-determinantal.
2. La varietà di tutte le coppie $(p, q) \in \mathbb{P}^n \times \mathbb{P}^n$ con $p = q$ è irriducibile? Quali sono le fibre della prima proiezione?
3. Sia $\varphi : X \to Y$ come nel @thm:vdim-irreducible, ma supponi soltanto che le fibre siano irriducibili, non che abbiano tutte la stessa dimensione. Trova un $X$ riducibile. *Suggerimento:* prendi $X \subseteq \mathbb{P}^1 \times \mathbb{P}^1$.
:::
