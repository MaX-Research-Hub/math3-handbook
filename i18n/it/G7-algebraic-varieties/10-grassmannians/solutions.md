---
title: Soluzioni
source: content/G7-algebraic-varieties/10-grassmannians/solutions.md
source_hash: "ed6e11e8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:grsm-opening
1. Gli autovettori sono $(1, 0)$ per l'autovalore $2$ e $(0, 1)$ per $3$. Le trasversali sono $T_{(1, 0)} = \{ [s : 0 : t : 0] \}$ e $T_{(0, 1)} = \{ [0 : s : 0 : t] \}$. Incontrano $L_4$ dove $s/t$ è l'autovalore, in $[2 : 0 : 1 : 0]$ e $[0 : 3 : 0 : 1]$.
2. Un punto comune di $L_3$ e $L_4$ è un punto $[v : v]$ con $v = Av$ e $v \ne 0$. Esiste esattamente quando $1$ è un autovalore di $A$. Un punto comune di $L_1$ e $L_4$ è un punto $[0 : v]$ con $Av = 0$ e $v \ne 0$. Esiste esattamente quando $\det A = 0$.
3. In caratteristica $5$ si ha $x^2 - x - 1 = (x - 3)^2$, poiché $9 = -1$ e $-6 = -1$. Quindi $3$ è l'unico autovalore. La matrice $A$ non è una matrice scalare, quindi ha una sola retta di autovettori, ed esattamente una retta incontra tutte e quattro le rette.
:::

::: answer chk:grsm-variety
1. La retta per i punti coordinati $[e_i]$ e $[e_j]$ ha come unica coordinata non nulla $p_{ij} \ne 0$. Ci sono $6$ rette di questo tipo, perché un punto della grassmanniana determina la retta.
2. La relazione vale, poiché $-1 + 1 = 0$. Per $a = 0$ e $b = 2$, l'@alg:grsm-plucker dà i punti $[0 : 0 : 1 : 1]$ e $[-1 : -1 : 0 : 0]$. Quindi è la retta per $[0 : 0 : 1 : 1]$ e $[1 : 1 : 0 : 0]$.
:::

::: answer chk:grsm-klein
1. In tutti e due i vettori ogni prodotto in $Q$ ha un fattore $0$, quindi $Q = 0$ e tutte e due le rette esistono. Anche tutti i prodotti in $B$ sono $0$, quindi le rette si incontrano. La prima retta passa per $[0 : 1 : 0 : 0]$ e $[-1 : 0 : 0 : 1]$, la seconda per $[0 : 0 : 0 : 1]$ e $[1 : 1 : 0 : 0]$. Il punto comune è $[1 : 1 : 0 : -1]$.
2. Supponi che le rette siano distinte. Due di queste si incontrano in un punto $a$ e determinano un piano $h$. La terza retta le incontra tutte e due. Se non contiene $a$, le incontra in due punti distinti di $h$, quindi sta in $h$. Se due delle rette sono uguali, l'enunciato vale, poiché due rette che si incontrano stanno in un piano.
3. Infinite. I piani $\Pi_a$ contengono la retta $L$ per ogni punto $a \in L$, e i piani $\Pi_h$ per ogni piano $h \supset L$. Quindi il punto $L$ della quadrica appartiene a due famiglie di piani, una per i punti su $L$ e una per i piani per $L$. Ogni famiglia è parametrizzata da un $\mathbb{P}^1$.
:::

::: answer chk:grsm-incidence
1. La dimensione è $5$. Sopra un punto $x$ stanno i piani per $x$, un $\mathbb{P}^2$, e sopra un piano stanno i suoi punti, un $\mathbb{P}^2$. In tutti e due i casi ottieni $3 + 2$.
2. Per la parte 2 della @prop:grsm-incidence con $r = 3$ ci sono $\binom{d + 2}{2}$ condizioni. Le forme di grado $d$ nulle sul piano $x_0 = 0$ sono i prodotti di $x_0$ per una forma di grado $d - 1$. Quindi il numero di condizioni è $\binom{d + 3}{3} - \binom{d + 2}{3}$, che è lo stesso numero.
3. Ci si aspetta $4 - 2 = 2$. Per due rette sghembe $L$ e $L'$, l'applicazione $L \times L' \to \mathrm{Gr}(2, 4)$ che manda $([u], [v])$ in $[u \wedge v]$ è un morfismo. È iniettiva, perché una retta che incontra tutte e due e non è uguale a $L$ o $L'$ le incontra ognuna in un punto. La sua immagine è l'insieme delle rette che incontrano tutte e due. È chiusa e irriducibile, e la sua dimensione è $\dim(L \times L') = 2$ (@thm:vdim-fibres).
:::

::: answer chk:grsm-lines
1. Per $d = 4$ si ha $\dim J = N - 1$. Quindi $\pi(J)$ non può essere tutto lo spazio e la fibra finita non aiuta.
2. Sì. La proiezione $\pi$ manda insiemi chiusi in insiemi chiusi, poiché $J$ è proiettiva. Quindi l'insieme dei $[F]$ con $\dim \pi^{-1}([F]) \ge 1$ è chiuso per il @cor:vdim-semicontinuous. Non contiene $[xyz - w^3]$. Il suo complementare è l'insieme aperto che cerchiamo.
3. Con $n = 5$ e $d = 3$ il numero è $2 \cdot 3 - 4 = 2$.
:::

::: answer chk:grsm-schubert
1. L'eliminazione di Gauss dà la matrice a scalini ridotta
$$ \begin{pmatrix} 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & -1 \end{pmatrix} . $$
I pivot stanno nelle colonne $1$ e $2$, quindi la retta appartiene a $C_{12}$.
2. Per $01, 02, 03, 04, 12, 13, 14, 23, 24, 34$ i numeri $d(I)$ sono $6, 5, 4, 3, 4, 3, 2, 2, 1, 0$. Per $q = 2$ la somma è $64 + 32 + 16 + 8 + 16 + 8 + 4 + 4 + 2 + 1 = 155$. La formula del prodotto dà anche lei $(31 \cdot 30)/(3 \cdot 2) = 155$.
3. Sono le rette fuori da $C_{01}$, quindi il loro numero è $q^3 + 2q^2 + q + 1$.
:::

::: answer chk:grsm-four-lines
1. Le rette $u = \lambda v$ della quadrica formano la famiglia di $L_1$, insieme a $v = 0$. Quindi per $L_4 \ne L_2$ la matrice $A = \lambda$ è una matrice scalare. Tutte le trasversali delle prime tre rette incontrano $L_4$, e ce ne sono infinite.
2. Ora $b_{12} = b_{13} = 0$, quindi $x = y = 0$ e $\Delta = z^2 = (b_{14}b_{23})^2$. Se $L_1$ e $L_4$ sono sghembe e $L_2$ e $L_3$ sono sghembe, allora esattamente due rette incontrano tutte e quattro. Negli altri casi $\Delta = 0$, e la parte 1 del teorema non si applica.
3. $\sigma_1^3 = \sigma_1\sigma_2 + \sigma_1\sigma_{11} = 2\sigma_{21}$. Le trasversali di tre rette generali formano una curva nella quadrica di Klein che conta come due fasci: due delle sue rette incontrano una quarta retta generale. Per l'@ex:grsm-four-equations questa curva è una conica.
:::

## Esercizi

::: solution exr:grsm-two-lines
La prima retta passa per $[1 : 0 : 1 : 0]$ e $[0 : 1 : 0 : -1]$. Quindi $p_{02} = p_{13} = 0$ e
$$ p_{01} = 1 , \qquad p_{03} = 1 \cdot (-1) - 0 = -1 , \qquad p_{12} = 0 - 1 \cdot 1 = -1 , \qquad p_{23} = 1 \cdot (-1) - 0 = -1 . $$

La seconda retta passa per $[0 : 1 : -1 : 0]$ e $[0 : 1 : 0 : -1]$. Quindi $p'_{01} = p'_{02} = p'_{03} = 0$ e
$$ p'_{12} = 1 \cdot 0 - (-1) \cdot 1 = 1 , \qquad p'_{13} = 1 \cdot (-1) - 0 \cdot 1 = -1 , \qquad p'_{23} = (-1)(-1) - 0 = 1 . $$
In $B(p, p')$ restano solo i termini con $p'_{12}$, $p'_{13}$ e $p'_{23}$, quindi $B(p, p') = p_{01}p'_{23} - p_{02}p'_{13} + p_{03}p'_{12} = 1 - 0 - 1 = 0$ e le rette si incontrano. Il punto comune è $[0 : 1 : 0 : -1]$.
:::

::: solution exr:grsm-dimension
La dimensione è $3 \cdot 4 = 12$ e ci sono $\binom{7}{3} = 35$ coordinate, quindi $\mathrm{Gr}(3, 7) \subset \mathbb{P}^{34}$. L'equazione $r(7 - r) = 12$ ha come soluzioni $r = 3$ e $r = 4$. Quindi $\mathrm{Gr}(4, 7)$ è l'unica altra. Per l'@exr:grsm-dual le due varietà sono anche isomorfe.
:::

::: solution exr:grsm-point-plane
Le rette per $a$ hanno le coordinate di $w \wedge x$ con $w = (1, 0, 2, 0)$ e $x \in k^4$:
$$ p_{01} = x_1 , \quad p_{02} = x_2 - 2x_0 , \quad p_{03} = x_3 , \quad p_{12} = -2x_1 , \quad p_{13} = 0 , \quad p_{23} = 2x_3 . $$
Quindi il piano $\Pi_a$ è dato da
$$ p_{12} = -2p_{01} , \qquad p_{13} = 0 , \qquad p_{23} = 2p_{03} , $$
e $p_{01}, p_{02}, p_{03}$ sono le sue coordinate. Queste tre equazioni sono indipendenti, quindi descrivono un piano, che contiene il piano $\Pi_a$. Lì $Q = p_{01} \cdot 2p_{03} - p_{02} \cdot 0 + p_{03} \cdot (-2p_{01}) = 0$.

Una retta per $a$ e $[x]$ sta nel piano $x_1 = 0$ esattamente quando $x_1 = 0$, cioè $p_{01} = 0$. Quindi queste rette formano la retta $p_{01} = 0$ in $\Pi_a$, un fascio.
:::

::: solution exr:grsm-f7
Le celle hanno $7^4, 7^3, 7^2, 7^2, 7, 1$ punti. La somma è $2401 + 343 + 49 + 49 + 7 + 1 = 2850$.

Per il secondo conteggio, $\mathbb{P}^3$ ha $1 + 7 + 49 + 343 = 400$ punti su $\mathbb{F}_7$. Le rette per un punto corrispondono ai punti di un $\mathbb{P}^2$, quindi ce ne sono $57$. Ogni retta ha $8$ punti. Quindi il numero delle rette è $400 \cdot 57/8 = 50 \cdot 57 = 2850$.
:::

::: solution exr:grsm-dual
La forma $\sum_j x_jy_j$ è non degenere. Quindi $\dim W^\perp = n - r$ e $(W^\perp)^\perp = W$. Quindi l'applicazione è biiettiva e la sua inversa è l'applicazione dello stesso tipo da $\mathrm{Gr}(n - r, n)$. Basta mostrare che ogni applicazione così è un morfismo, e questo si può fare sulle carte $G_I$.

Sia $I$ un insieme di $r$ numeri di colonna e sia $I^c$ il suo complementare. Un $W \in G_I$ ha la matrice $X$ della @prop:grsm-charts, con la matrice unità nelle colonne $I$ e gli elementi $x_{ij}$ per $i \in I$, $j \in I^c$. Qui numeriamo le righe con gli elementi di $I$. Per $j \in I^c$ sia $y_j$ il vettore con l'elemento $1$ nella colonna $j$, l'elemento $-x_{ij}$ nella colonna $i$ per ogni $i \in I$, e $0$ nelle altre colonne. Il prodotto di $y_j$ con la riga $i$ di $X$ è $-x_{ij} + x_{ij} = 0$. Quindi gli $n - r$ vettori $y_j$ appartengono a $W^\perp$. Sono indipendenti, quindi formano una base. Formano la matrice di $W^\perp$ nella carta $G_{I^c}$. Nelle coordinate delle carte l'applicazione è $x_{ij} \mapsto -x_{ij}$, che è un morfismo.

Ora sia $r = 2$ e $n = 4$. Se $a = [w]$, allora le rette $\mathbb{P}(W)$ per $a$ sono quelle con $w \in W$, cioè quelle con $W^\perp \subset w^\perp$. Quindi $\Pi_a$ va in $\Pi_h$ con $h = \mathbb{P}(w^\perp)$. Allo stesso modo $\Pi_h$ va in un piano $\Pi_a$. L'applicazione scambia le due famiglie.
:::

::: solution exr:grsm-cone
Una matrice $g \in \mathrm{GL}_4(k)$ agisce su $\mathbb{P}^5$ con un'applicazione proiettiva che manda $\mathrm{Gr}(2, 4)$ in se stessa e rette incidenti in rette incidenti. Quindi possiamo supporre che $L$ sia la retta $x_0 = x_1 = 0$. La sua unica coordinata non nulla è $p_{23}$. Per la parte 2 della @prop:grsm-klein, una retta con coordinate $x_{ij}$ appartiene a $Y$ esattamente quando $x_{01} = 0$. Quindi $Y$ è il sottoinsieme di $\mathbb{P}^4$ con coordinate $x_{02}, x_{03}, x_{12}, x_{13}, x_{23}$ definito da
$$ g = x_{03}x_{12} - x_{02}x_{13} = 0 . $$
Come polinomio in $x_{03}$, $g$ ha grado $1$ e i suoi coefficienti $x_{12}$ e $-x_{02}x_{13}$ non hanno fattori comuni. Quindi $g$ è irriducibile, e $Y$ è irriducibile di dimensione $3$ e $I(Y) = (g)$ (@thm:pvar-nullstellensatz).

Poiché $I(Y) = (g)$, un punto di $Y$ è singolare esattamente quando tutte le derivate parziali di $g$ lì si annullano (@def:tspc-projective: altrimenti lo spazio tangente proiettivo ha dimensione $3$). Le derivate sono $x_{12}$, $x_{03}$, $-x_{13}$, $-x_{02}$ e $0$ rispetto a $x_{23}$. Il loro unico zero comune è il punto con $x_{02} = x_{03} = x_{12} = x_{13} = 0$. Questo è il punto $L$.

Da qui si può vedere la forma di $Y$. La variabile $x_{23}$ non compare in $g$. Quindi $Y$ è un cono di vertice $L$ sulla quadrica $x_{03}x_{12} = x_{02}x_{13}$ in $\mathbb{P}^3$.
:::

::: solution exr:grsm-incidence
Chiama l'insieme $J$. Sia $W \in G_I$ e sia $X$ la sua matrice nella carta, con righe $X_1, \dots, X_r$.

*Chiuso.* Vale $F = 0$ su $W$ se e solo se la forma $F(t_1X_1 + \dots + t_rX_r)$ nelle variabili $t_1, \dots, t_r$ è identicamente $0$. Qui usiamo che $k$ è infinito. I coefficienti di questa forma sono polinomi negli elementi $x_{lj}$ di $X$ e nei coefficienti di $F$, e sono lineari nei coefficienti di $F$. Quindi per la parte 4 della @prop:mrat-product, $J \cap (G_I \times \mathbb{P}(S_d))$ è chiuso in $G_I \times \mathbb{P}(S_d)$. Gli insiemi aperti $G_I \times \mathbb{P}(S_d)$ ricoprono il prodotto. Quindi $J$ è chiuso ed è una varietà proiettiva.

*Fibre.* Sia dato $W$ e scegli una base di $k^n$ i cui primi $r$ vettori siano una base di $W$. Nelle coordinate $y_1, \dots, y_n$ relative a questa base, la restrizione di una forma a $W$ è la sostituzione $y_{r + 1} = \dots = y_n = 0$. È un'applicazione lineare suriettiva da $S_d$ allo spazio delle forme di grado $d$ in $y_1, \dots, y_r$, e questo spazio ha dimensione $\binom{r - 1 + d}{d}$. Il nucleo contiene $y_n^d$, poiché $r < n$, quindi non è nullo. Quindi la fibra di $J \to \mathrm{Gr}(r, n)$ sopra $W$ è uno spazio proiettivo, un sottospazio lineare di $\mathbb{P}(S_d)$, di dimensione $\dim \mathbb{P}(S_d) - \binom{r - 1 + d}{d} \ge 0$. Questo numero non dipende da $W$.

*Conclusione.* La proiezione è suriettiva, $\mathrm{Gr}(r, n)$ è irriducibile di dimensione $r(n - r)$ e le fibre sono irriducibili della stessa dimensione. Quindi il @thm:vdim-irreducible mostra che $J$ è irriducibile, della dimensione nell'@eq:grsm-incidence-dim.
:::

::: solution exr:grsm-quadric-line
Cerchiamo un sottospazio di dimensione $2$ in $k^4$ su cui $F$ è $0$. La funzione $\beta$ è una forma bilineare simmetrica, e $\beta(x, x) = F(2x) - 2F(x) = 2F(x)$. Inoltre
$$ F(sx + ty) = s^2F(x) + st\,\beta(x, y) + t^2F(y) . $$
L'insieme $V(F)$ non è vuoto (@thm:vdim-hypersurface). Sia $p \ne 0$ con $F(p) = 0$ e sia $p^\perp$ lo spazio di tutti gli $x$ con $\beta(p, x) = 0$. È dato da un'equazione lineare, quindi la sua dimensione è almeno $3$. Contiene $p$, perché $\beta(p, p) = 2F(p) = 0$.

Quindi esiste un sottospazio $E \subset p^\perp$ di dimensione $2$ che non contiene $p$. La restrizione di $F$ a $E$ è una forma di grado $2$ in due variabili, oppure è $0$. In tutti e due i casi ammette uno zero $e \in E$ con $e \ne 0$ (@prop:pvar-line-hypersurface). Allora $p$ ed $e$ sono indipendenti, e $F(sp + te) = 0$ per ogni $s, t$, poiché $F(p) = \beta(p, e) = F(e) = 0$. Quindi la retta per $[p]$ ed $[e]$ è contenuta in $V(F)$. La dimostrazione funziona in ogni caratteristica.
:::

::: solution exr:grsm-full-flags
1. Per $1 \le m \le n - 1$ poni $Y_m = \mathrm{Fl}(1, \dots, m; n)$. Allora $Y_1 = \mathbb{P}^{n - 1}$ e $Y_{n - 1} = \mathrm{Fl}_n$. La proiezione $Y_{m + 1} \to Y_m$ dimentica $W_{m + 1}$. È un morfismo di varietà proiettive ed è suriettivo. La fibra sopra $(W_1, \dots, W_m)$ è l'insieme di tutti i $W_{m + 1} \supset W_m$ di dimensione $m + 1$. Se $\omega$ è il prodotto esterno di una base di $W_m$, questi sono i punti $[\omega \wedge v]$ con $v \notin W_m$. Formano lo spazio proiettivo dell'immagine dell'applicazione lineare $v \mapsto \omega \wedge v$. Questa applicazione ha nucleo $W_m$ (@cor:wedge-span), quindi l'immagine ha dimensione $n - m$. Quindi la fibra è irriducibile di dimensione $n - m - 1$.

Per il @thm:vdim-irreducible tutti gli $Y_m$ sono irriducibili, e
$$ \dim \mathrm{Fl}_n = (n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2} . $$
2. Una bandiera viene scelta negli stessi passi. Quando è dato $W_m$, i sottospazi $W_{m + 1}$ di $\mathbb{F}_q^n$ che lo contengono corrispondono alle rette per $0$ in $\mathbb{F}_q^n/W_m$, uno spazio di dimensione $n - m$. Ce ne sono $(q^{n - m} - 1)/(q - 1)$. Per $m = 0, 1, \dots, n - 2$ si ottengono i fattori con $j = n, n - 1, \dots, 2$. Il fattore per $j = 1$ è $1$.
:::

::: solution exr:grsm-ideal
1. Come polinomio in $p_{01}$, $Q$ ha grado $1$, con coefficienti $p_{23}$ e $-p_{02}p_{13} + p_{03}p_{12}$. La variabile $p_{23}$ è irriducibile e non divide il secondo coefficiente. Quindi i coefficienti non hanno un fattore comune e $Q$ è irriducibile. Quindi $(Q)$ è un ideale primo, poiché $R$ ha fattorizzazione unica, ed è uguale al proprio radicale. Per la @prop:grsm-klein e il @thm:pvar-nullstellensatz, $I(\mathrm{Gr}(2, 4)) = I(V(Q)) = (Q)$.
2. La relazione di Plücker dice che $Q \in \ker \varphi$. Ora sia $f \in \ker \varphi$. L'omomorfismo $\varphi$ manda forme di grado $d$ in forme di grado $2d$. Quindi ogni parte omogenea di $f$ sta nel nucleo, e possiamo supporre che $f$ sia una forma. Per ogni coppia $(u, v)$ di vettori indipendenti in $k^4$ si ha $f(p(u, v)) = 0$. Quindi $f$ è $0$ in tutti i punti di $\mathrm{Gr}(2, 4)$, e la parte 1 dà $f \in (Q)$. (Una costante non nulla $f$ non sta nel nucleo.)
3. Le forme di grado $d$ nell'ideale $(Q)$ sono i prodotti $Qg$ con $g$ di grado $d - 2$, e $g$ è determinato da $Qg$. Quindi la dimensione è
$$ \binom{d + 5}{5} - \binom{d + 3}{5} , $$
   dove il secondo numero è $0$ per $d < 2$. Per $d = 1$ è $6$, e per $d = 2$ è $21 - 1 = 20$.
:::

::: solution exr:grsm-quadric-conics
1. Per l'@exr:grsm-quadric-line esiste una retta in $X$, e scegli le coordinate in modo che sia $x_0 = x_1 = 0$. Ogni monomio di $F$ contiene allora $x_0$ oppure $x_1$. Quindi $F = x_0A + x_1B$ con forme lineari $A$ e $B$. Le derivate prime di $F$ sono combinazioni lineari di $x_0, x_1, A, B$ con coefficienti in $k$, e ogni termine di $F$ contiene una di queste quattro forme. Se queste quattro forme lineari fossero dipendenti, avrebbero uno zero comune in $\mathbb{P}^3$. Lì $F$ e tutte le sue derivate sarebbero nulle, ma $F$ è una forma liscia. Quindi le quattro forme sono indipendenti, e possiamo prendere le nuove coordinate $u_0 = x_0$, $v_1 = A$, $u_1 = x_1$, $v_0 = -B$. Allora $F = u_0v_1 - u_1v_0$.
2. Un punto $[u : v]$ appartiene a $X$ se e solo se $u$ e $v$ sono proporzionali, cioè $[u : v] = [sa : ta]$ con $a \in k^2$, $a \ne 0$ e $[s : t] \in \mathbb{P}^1$. Quindi $X$ contiene le rette
$$ T_a = \{ [sa : ta] : [s : t] \in \mathbb{P}^1 \} , \qquad L_{[s : t]} = \{ [sb : tb] : b \in k^2 , \ b \ne 0 \} . $$

*Non esistono altre rette.* Sia una retta di $X$ per i punti distinti $[sa : ta]$ e $[s'b : t'b]$. Tutti i punti $[sa + s'cb : ta + t'cb]$ con $c \in k$ appartengono a $X$. Quindi il determinante dei due vettori $sa + s'cb$ e $ta + t'cb$ di $k^2$ è $0$. È uguale a $c(st' - s't)\det(a, b)$. Quindi $[s : t] = [s' : t']$ oppure $a$ e $b$ sono proporzionali. Nel primo caso la retta è $L_{[s : t]}$, nel secondo è $T_a$.

*Coordinate.* Come nell'@ex:grsm-four-equations, poni $x_0 = u_0$, $x_1 = u_1$, $x_2 = v_0$, $x_3 = v_1$. Per $a = (a_0, a_1)$ la retta $T_a$ passa per $[a : 0]$ e $[0 : a]$, quindi
$$ p_{01} = p_{23} = 0 , \quad p_{02} = a_0^2 , \quad p_{03} = p_{12} = a_0a_1 , \quad p_{13} = a_1^2 . $$
Questi sono i punti della conica $p_{02}p_{13} = p_{03}^2$ nel piano $p_{01} = p_{23} = 0$, $p_{03} = p_{12}$. La retta $L_{[s : t]}$ passa per $[s : 0 : t : 0]$ e $[0 : s : 0 : t]$, quindi
$$ p_{02} = p_{13} = 0 , \quad p_{01} = s^2 , \quad p_{03} = st , \quad p_{12} = -st , \quad p_{23} = t^2 . $$
Questi sono i punti della conica $p_{01}p_{23} = p_{03}^2$ nel piano $p_{02} = p_{13} = 0$, $p_{12} = -p_{03}$. Sulla prima conica $p_{02}$ oppure $p_{13}$ non è $0$, mentre sulla seconda tutti e due sono $0$. Quindi le due coniche sono disgiunte.
:::

::: solution exr:grsm-chow
Scriviamo $\bar R = R/(Q)$. Per l'@exr:grsm-ideal questo è un dominio d'integrità e le sue forme sono le forme in $R$ come funzioni su $\mathrm{Gr}(2, 4)$.

1. Per la @prop:grsm-meeting, $Z$ è chiusa e irriducibile di dimensione $3$. *Dimostrazione.* Su una carta $Z$ è un'ipersuperficie in $\mathbb{A}^4$, quindi lì ha una sola equazione. La rendiamo omogenea e mostriamo che non si perde niente all'infinito.

Qualche coordinata $p_{ij}$ non è $0$ su tutto $Z$. Numeriamo le coordinate di $k^4$ in modo che questa sia $p_{01}$. L'insieme $Z' = Z \cap G_{01}$ è un sottoinsieme aperto non vuoto di $Z$, quindi è irriducibile di dimensione $3$, ed è chiuso in $G_{01} \cong \mathbb{A}^4$. Prendi un polinomio $f \ne 0$ in $k[\mathbb{A}^4]$ che è $0$ su $Z'$. Uno dei suoi fattori irriducibili $g$ è $0$ su $Z'$, poiché $Z'$ è irriducibile. Quindi $Z' \subseteq V(g)$. Tutti e due gli insiemi sono irriducibili di dimensione $3$, quindi $Z' = V(g)$, e $I(Z') = (g)$ (@prop:avar-hypersurface).

Le coordinate su $G_{01}$ sono $p_{02}/p_{01}$, $p_{03}/p_{01}$, $p_{12}/p_{01}$, $p_{13}/p_{01}$ a meno di segno, e $p_{23}/p_{01}$ è un polinomio in queste. Quindi $g = G/p_{01}^e$ con una forma $G \in \bar R$ di grado $e$. Scegli il più piccolo $e \ge 0$ possibile. Allora $p_{01}$ non divide $G$ in $\bar R$, oppure $e = 0$. Il caso $e = 0$ è impossibile, poiché $g$ non è costante.

L'elemento $p_{01}$ è un elemento primo di $\bar R$. Infatti $\bar R/(p_{01}) = R/(p_{01}, p_{02}p_{13} - p_{03}p_{12})$. È un anello di polinomi in cinque variabili modulo un polinomio irriducibile, quindi è un dominio d'integrità.

Sia ora $H \in \bar R$ una forma di grado $m$ che è $0$ su $Z$. Allora $H/p_{01}^m$ è $0$ su $Z'$, quindi è un multiplo di $g$ in $k[G_{01}]$. Moltiplicando per potenze di $p_{01}$ ottieni $p_{01}^NH = GA$ in $\bar R$ con una forma $A$ e $N \ge 0$. Poiché $p_{01}$ è primo e non divide $G$, divide $A$ se $N \ge 1$. Eliminiamo un fattore $p_{01}$ dopo l'altro e otteniamo $H = GA'$. Quindi $H$ è un multiplo di $G$. Viceversa, $G$ è $0$ su $Z'$, che è denso in $Z$, quindi $G$ è $0$ su $Z$.

Quindi l'ideale di $Z$ in $\bar R$ è generato da $G$. L'insieme chiuso $Z$ è l'insieme degli zeri del suo ideale, quindi è l'insieme degli zeri di $G$ su $\mathrm{Gr}(2, 4)$.

2. *Il piano della dimostrazione.* Le bandiere $(a, h)$ di un punto in un piano formano una varietà irriducibile $\mathcal{F} = \mathrm{Fl}(1, 3; 4)$ di dimensione $3 + 2 = 5$. Mostriamo che fuori da un insieme chiuso di dimensione al più $4$ la forma $G$ ha $e$ zeri semplici sul fascio $(a, h)$ e che questi zeri corrispondono ai punti di $C \cap h$.

*Gli zeri sono i punti di $C \cap h$.* Le rette del fascio $(a, h)$ che stanno in $Z$ sono le rette che uniscono $a$ ai punti di $C \cap h$, se $a \notin C$. Supponi che $C \not\subset h$, così che $C \cap h$ sia finito, e che $a$ non stia su una retta per due punti di $C \cap h$. Allora punti distinti di $C \cap h$ danno rette distinte del fascio. Quindi il numero delle rette del fascio in $Z$ è $\lvert C \cap h \rvert$.

Le bandiere senza queste proprietà formano un insieme di dimensione al più $4$. Se $a \in C$, ci sono $1 + 2 = 3$ parametri. Ora sia $a$ sulla retta per due punti distinti $c, c' \in C \cap h$. Ci sono $2$ parametri per $(c, c')$, $1$ per il piano $h$ contenente tutti e due e $1$ per il punto $a$ sulla retta, in tutto $4$. Se $C \subset h$, allora o $C$ è una retta, con $1$ parametro per $h$ e $2$ per $a$, oppure esiste un solo piano $h$ così, con $2$ parametri per $a$. In ogni caso l'insieme è immagine di una varietà di questa dimensione.

*Zeri semplici.* Un fascio è una retta in $\mathbb{P}^5$, quindi la restrizione di $G$ a questa retta è una forma di grado $e$ in due variabili. Sia $\mathcal{W}$ l'insieme delle terne $(L, a, h)$ con $a \in L \subset h$ e $L \in Z$. La fibra di $\mathcal{W} \to Z$ sopra $L$ è il prodotto di $L$ per il $\mathbb{P}^1$ dei piani per $L$. Quindi $\mathcal{W}$ è irriducibile di dimensione $3 + 2 = 5$ (@thm:vdim-irreducible). Sia $\mathcal{D} \subset \mathcal{W}$ l'insieme delle terne per cui $G$ ha almeno uno zero doppio in $L$ sul fascio $(a, h)$, oppure è identicamente $0$ su tutto il fascio. Con $a = [w]$, $L = [w \wedge x]$ e $h = \mathbb{P}(\langle w, x, y \rangle)$, questo significa che il coefficiente di $t$ in $G(w \wedge (x + ty))$ è $0$. Localmente su $\mathcal{W}$ possiamo scegliere $w, x, y$ come funzioni regolari, quindi $\mathcal{D}$ è chiuso.

Mostriamo che $\mathcal{D} \ne \mathcal{W}$. Per il @thm:tspc-smooth-dense l'ipersuperficie $Z' = V(g) \subset \mathbb{A}^4$ ha un punto liscio $L$. Lì il differenziale $dg$ non è $0$, poiché $I(Z') = (g)$. Cambiamo le coordinate di $k^4$ in modo che $L$ sia l'origine della carta $G_{01}$, cioè $L = [e_0 \wedge e_1]$. Se $L$ passa per $e_0 + c$ e $e_1 + c'$ con $c, c' \in \langle e_2, e_3 \rangle$, l'applicazione che manda $e_0 \mapsto e_0 - c$ e $e_1 \mapsto e_1 - c'$ fissando $e_2$ e $e_3$ va bene. Mantiene la carta ed è una traslazione di $\mathbb{A}^4$, quindi $dg$ in $L$ è ancora diverso da $0$. I punti della carta sono le matrici $N$ di tipo $2 \times 2$, e a $N$ corrisponde la retta per $e_0 + N_1$ e $e_1 + N_2$. Qui $N_1$ e $N_2$ sono le righe di $N$, come vettori in $\langle e_2, e_3 \rangle$. Sia $N$ di rango $1$, con righe $N_1 = \lambda_0 y$ e $N_2 = \lambda_1 y$. Le rette delle matrici $tN$ contengono il punto $a = [\lambda_1e_0 - \lambda_0e_1]$ e stanno nel piano $h = \mathbb{P}(\langle e_0, e_1, y \rangle)$. Quindi sono le rette del fascio $(a, h)$ tranne una. Il coefficiente di $t$ in $g(tN)$ è $dg(N)$. Le matrici di rango $1$ generano lo spazio di tutte le matrici $2 \times 2$, e $dg \ne 0$. Quindi $dg(N) \ne 0$ per qualche $N$ di rango $1$. Allora $G$ ha uno zero semplice in $L$ su questo fascio, e $(L, a, h) \notin \mathcal{D}$.

Quindi $\dim \mathcal{D} \le 4$ e l'immagine di $\mathcal{D}$ in $\mathcal{F}$ è un insieme chiuso di dimensione al più $4$. Se $(a, h)$ non appartiene a questa immagine, allora $G$ non è identicamente $0$ su tutto il fascio: altrimenti ogni retta $L$ del fascio starebbe in $Z$ e si avrebbe $(L, a, h) \in \mathcal{D}$. Quindi $G$ ha solo zeri semplici sul fascio e sono esattamente $e$ (@prop:pvar-line-hypersurface).

*Conclusione.* Sia $E \subset \mathcal{F}$ la chiusura dell'insieme di tutte le bandiere che abbiamo escluso. La sua dimensione è al più $4$. L'insieme dei piani $h$ per i quali tutte le bandiere $(a, h)$ appartengono a $E$ è chiuso per il @cor:vdim-semicontinuous, poiché sono i piani la cui fibra in $E$ ha dimensione almeno $2$. Non è l'insieme di tutti i piani, altrimenti $\dim E = 5$. Per ogni altro piano $h$ esiste un punto $a$ con $(a, h) \notin E$, e allora $\lvert C \cap h \rvert = e$.
:::

::: solution exr:grsm-f2-cubic
Scrivi le coordinate come $x, y, z, w$. La forma
$$ N = x^3 + y^3 + z^3 + x^2y + y^2z + xz^2 + xyz $$
ha valore $1$ in ognuno dei sette vettori non nulli di $\mathbb{F}_2^3$. Prendi
$$ F = N + w(x^2 + y^2 + z^2 + xy + yz + zx) + w^3 . $$

*Nessuna retta su $\mathbb{F}_2$.* Una retta generata da due punti su $\mathbb{F}_2$ incontra il piano $w = 0$ in un punto su $\mathbb{F}_2$: questa è un'equazione lineare su $\mathbb{F}_2$ in due incognite. Ma su questo piano $F = N$, e $N$ non ha uno zero su $\mathbb{F}_2$. Quindi la retta non è contenuta in $V(F)$.

*Da dove proviene $N$.* Sia $\theta$ uno zero di $x^3 + x^2 + 1$. Questo polinomio non ha uno zero in $\mathbb{F}_2$, quindi è irriducibile, e $\theta \in \mathbb{F}_8$. I suoi zeri sono $\theta, \theta^2, \theta^4$. Quindi la loro somma è $1$, la somma dei prodotti di due di questi è $0$, e il loro prodotto è $1$. Poni
$$ a = \theta x + \theta^2 y + \theta^4 z , \qquad b = \theta^2 x + \theta^4 y + \theta z , \qquad c = \theta^4 x + \theta y + \theta^2 z . $$
Allora $a + b + c = x + y + z$. In $ab + bc + ca$ il coefficiente di $x^2$ è $0$, e lo sono anche quelli di $y^2$ e $z^2$. Il coefficiente di $xy$ è la somma di sei prodotti, cioè
$$ (\theta \cdot \theta^4 + \theta^2 \cdot \theta^2) + (\theta^2 \cdot \theta + \theta^4 \cdot \theta^4) + (\theta^4 \cdot \theta^2 + \theta \cdot \theta) = 0 + (\theta + \theta^2 + \theta^4)^2 = 1 , $$
e nello stesso modo per $yz$ e $zx$. Quindi $ab + bc + ca = xy + yz + zx$.

Calcoliamo $abc$ nello stesso modo. Il coefficiente di $x^3$ è $\theta^7 = 1$. Il coefficiente di $x^2y$ è $\theta^4 + \theta^9 + \theta^8 = \theta^4 + \theta^2 + \theta = 1$, e quello di $xy^2$ è $\theta^6 + \theta^5 + \theta^{10} = \theta^6 + \theta^5 + \theta^3 = 0$. I sei termini del coefficiente di $xyz$ sono $1, 1, 1, \theta^3, \theta^6, \theta^{12} = \theta^5$, con somma $1$. Se sostituiamo $x, y, z$ con $y, z, x$, allora $a, b, c$ vengono solo permutati, quindi gli altri coefficienti seguono. Quindi $abc = N$.

Per $x, y, z \in \mathbb{F}_2$ si ha $b = a^2$ e $c = b^2 = a^4$, poiché l'elevamento al quadrato è additivo in caratteristica $2$. Quindi $N = a^7$. Se $a \ne 0$, allora $N = 1$, perché $\mathbb{F}_8 \setminus \{ 0 \}$ ha $7$ elementi. E $a = 0$ vale solo per $x = y = z = 0$, perché $\theta, \theta^2, \theta^4$ sono tre elementi non nulli distinti la cui somma è $1 \ne 0$. Questo dimostra l'enunciato sui valori di $N$, che si può verificare anche con una tabella con sette righe.

*Liscezza.* Il passaggio da $(x, y, z)$ a $(a, b, c)$ è invertibile. La sua matrice $D$ è simmetrica con righe $(\theta, \theta^2, \theta^4)$, $(\theta^2, \theta^4, \theta)$, $(\theta^4, \theta, \theta^2)$, e $D^2$ è la matrice unità, per le somme sopra. Con $s = a + b + c$ e $e_2 = ab + bc + ca$ si ha
$$ F = abc + w(s^2 + e_2) + w^3 . $$
In caratteristica $2$ la derivata di $s^2$ è $0$. Quindi le derivate parziali rispetto ad $a$, $b$, $c$ e $w$ sono
$$ bc + w(b + c) , \qquad ca + w(c + a) , \qquad ab + w(a + b) , \qquad s^2 + e_2 + w^2 . $$
Supponi che tutte e quattro siano $0$ in un punto con coordinate nella chiusura algebrica. La somma delle prime tre è $e_2 + 2ws = e_2$, quindi $e_2 = 0$. L'ultima dà $w^2 = s^2$, quindi $w = s$. Allora la prima diventa
$$ bc + (a + b + c)(b + c) = bc + ab + ac + b^2 + c^2 = e_2 + (b + c)^2 = (b + c)^2 . $$
Quindi $b = c$. Per simmetria $a = b = c$. Allora $0 = e_2 = 3a^2 = a^2$, quindi $a = b = c = 0$ e $w = s = 0$. Questo non è un punto di $\mathbb{P}^3$. Quindi $F$ è una forma liscia, e $V(F)$ è una superficie liscia (@prop:tspc-smooth-form).
:::

::: solution exr:grsm-closure
Sia $Z_I$ l'unione delle celle $C_J$ con $J \ge I$, come nella @prop:grsm-closure. Per $J \ge I$ e $J \ne I$ si ha $p_I = 0$ su $C_J$, perché $I \ge J$ è falso. Quindi $C_I$ è l'insieme dei punti di $Z_I$ con $p_I \ne 0$. È aperto in $Z_I$ e non vuoto. Se $Z_I$ è irriducibile, allora $C_I$ è denso in $Z_I$ (@prop:avar-dense) e la sua chiusura è $Z_I$. Dobbiamo quindi mostrare che i sei insiemi $Z_I$ sono irriducibili. L'insieme $Z_I$ è definito da $p_J = 0$ per ogni $J$ con $J \not\ge I$.

- $Z_{01} = \mathrm{Gr}(2, 4)$ è irriducibile per la @prop:grsm-charts.
- $Z_{02}$ è dato da $p_{01} = 0$. Sono le rette che incontrano $M$. L'insieme è irriducibile per la @prop:grsm-meeting.
- $Z_{03}$ è dato da $p_{01} = p_{02} = p_{12} = 0$. Per la @prop:grsm-closure è l'unione di $C_{03}$, $C_{13}$ e $C_{23}$. Sono i $W$ con un pivot nell'ultima colonna, cioè con $e_3 \in W$. Quindi $Z_{03}$ è il piano $\Pi_P$.
- $Z_{12}$ è dato da $p_{01} = p_{02} = p_{03} = 0$. Sono i $W$ senza un pivot nella colonna $0$, cioè con $W \subset E_1$. Quindi $Z_{12}$ è il piano $\Pi_H$.
- $Z_{13}$ è l'unione di $C_{13}$ e $C_{23}$. Sono i $W$ con $e_3 \in W \subset E_1$. Questo è il fascio $(P, H)$, una retta in $\mathbb{P}^5$.
- $Z_{23}$ è un punto.
:::

::: solution exr:grsm-catalan
Sia $V = k^{n + 1}$, così le rette di $\mathbb{P}^n$ sono i punti di $\mathrm{Gr}(2, n + 1)$, una varietà di dimensione $2(n - 1)$.

1. Sia $I = \{ i_1 < i_2 \}$ un sottoinsieme di $\{ 0, \dots, n \}$. Scrivi $W \in C_I$ come $\langle w_1, w_2 \rangle$ con $w_l \in E_{i_l}$. Allora $W \subset E_{i_1}$ e $W$ incontra $E_{i_2}$ in uno spazio di dimensione almeno $1$. Tutte e due le condizioni sono chiuse e valgono su $X_I$. Viceversa, una retta che soddisfa tutte e due ha salti $j_1 \ge i_1$ e $j_2 \ge i_2$. L'insieme di tutte queste rette è l'immagine dell'insieme delle coppie $(x, L)$ con $x \in L \cap A$ e $L \subset B$, con $A = \mathbb{P}(E_{i_2})$ e $B = \mathbb{P}(E_{i_1})$. Questo insieme di coppie sta sopra $A$ con fibre $\mathbb{P}(E_{i_1}/x)$. È quindi irriducibile, e anche l'insieme delle rette è irriducibile. Contiene $C_I$ come sottoinsieme aperto $p_I \ne 0$. È quindi $X_I$.

Con $\dim A = n - i_2 = n - 1 - a$ e $\dim B = n - i_1 = n - b$ si ha $a = i_2 - 1$ e $b = i_1$. Quindi $n - 1 \ge a \ge b \ge 0$ e tutte queste coppie si ottengono. Il numero $d(I)$ è $(n - i_1 - 1) + (n - i_2) = 2(n - 1) - a - b$, quindi la codimensione è $a + b$.

2. Siano $N(\dots)$ i numeri del @thm:grsm-schubert. Possono essere calcolati con un qualsiasi elenco generale di bandiere. Qui $\sigma_{n - 1, n - 1}$ è la classe di un punto.

*Due condizioni.* Supponi $a + b + c + d = 2(n - 1)$. Prendi bandiere generali, $A \subset B$ per $\sigma_{a, b}$ e $A' \subset B'$ per $\sigma_{c, d}$. Una retta $L$ che soddisfa tutte e due le condizioni incontra $A$ e sta in $B'$, quindi incontra $A \cap B'$. Allo stesso modo incontra $A' \cap B$. Per sottospazi generali le dimensioni sono
$$ \dim(A \cap B') = n - 1 - a - d , \qquad \dim(A' \cap B) = n - 1 - c - b , $$
dove un numero negativo significa che l'intersezione è vuota. La somma dei due numeri è $0$. Se non sono tutti e due $0$, uno è negativo e non esiste nessuna retta $L$. Se tutti e due sono $0$, allora $d = n - 1 - a$ e $c = n - 1 - b$. Le intersezioni sono due punti $x$ e $y$. Qui $A \cap A' = \emptyset$, perché la sua dimensione sarebbe $n - 2 - a - c = b - a - 1 < 0$. Quindi $x \ne y$. La retta $xy$ sta in $B \cap B'$, incontra $A$ e $A'$, ed è l'unica soluzione. Quindi $N = 1$ se $(c, d) = (n - 1 - b, n - 1 - a)$, e $N = 0$ altrimenti.

Quindi il coefficiente di $\sigma_{e, f}$ in una classe $\tau$ di codimensione $e + f$ è il coefficiente del punto in $\tau \cdot \sigma_{n - 1 - f, n - 1 - e}$. Applica questo a $\tau = \sigma_{1, 0}\sigma_{a, b}$.

*Tre condizioni.* Sia $a + b + c + d = 2(n - 1) - 1$ e sia $K$ un sottospazio generale di codimensione $2$. Contiamo le rette $L$ che incontrano $K$ e soddisfano le condizioni per $(a, b)$ e $(c, d)$. Ora i numeri $\dim(A \cap B')$ e $\dim(A' \cap B)$ hanno somma $1$. Se uno è negativo, non esiste nessuna retta. Restano due casi.

*Caso 1:* $\dim(A \cap B') = 1$ e $A' \cap B$ è un punto $y$. Allora $d = n - 2 - a$ e $c = n - 1 - b$. La dimensione di $A \cap A'$ sarebbe $n - 2 - a - c = b - a - 1 < 0$, quindi $y$ non appartiene alla retta $A \cap B'$. Le rette $L$ che soddisfano le due condizioni sono le rette per $y$ e un punto di $A \cap B'$. Formano un fascio in un piano. Il sottospazio generale $K$ incontra questo piano in un punto diverso da $y$, quindi esattamente una di queste rette incontra $K$. Quindi $N = 1$. La classe $\sigma_{e, f}$ con $(c, d) = (n - 1 - f, n - 1 - e)$ è $\sigma_{a + 1, b}$, e $d \ge 0$ significa $a + 1 \le n - 1$.

*Caso 2:* $A \cap B'$ è un punto $x$ e $\dim(A' \cap B) = 1$. Allora $d = n - 1 - a$ e $c = n - 2 - b$, e la classe è $\sigma_{a, b + 1}$. Se $a > b$, allora $\dim(A \cap A')$ sarebbe $b - a < 0$. Quindi $x$ non sta sulla retta $A' \cap B$ e come nel caso 1 ottieni $N = 1$. Se $a = b$, allora $c = n - 2 - a < d$, quindi $(c, d)$ non è una coppia ammessa e $\sigma_{a, b + 1}$ è $0$ per definizione.

Allora $\sigma_{1, 0}\sigma_{a, b}$ ha coefficiente $1$ in $\sigma_{a + 1, b}$ e in $\sigma_{a, b + 1}$, se queste esistono, e $0$ in tutte le altre classi.

3. Un sottospazio di codimensione $2$ dà la condizione $\sigma_{1, 0}$: qui $\dim A = n - 2$ e $B = \mathbb{P}^n$. Quindi il numero è il coefficiente di $\sigma_{n - 1, n - 1}$ in $\sigma_{1, 0}^{2(n - 1)}$. Poni $m = n - 1$. Per la parte 2 è il numero dei cammini da $(0, 0)$ a $(m, m)$ con passi $(1, 0)$ e $(0, 1)$ per i quali $a \ge b$ vale in ogni punto $(a, b)$.

Senza la condizione ci sono $\binom{2m}{m}$ cammini. Un cammino cattivo ha un primo punto con $b = a + 1$. Scambia i due tipi di passi nella parte del cammino dopo questo punto. Il nuovo cammino termina in $(m - 1, m + 1)$. Viceversa, ogni cammino verso $(m - 1, m + 1)$ ha un primo punto con $b = a + 1$, e la stessa scambio dà un cammino cattivo verso $(m, m)$. Quindi ci sono $\binom{2m}{m + 1}$ cammini cattivi, e
$$ \binom{2m}{m} - \binom{2m}{m + 1} = \binom{2m}{m}\Big( 1 - \frac{m}{m + 1} \Big) = \frac{1}{m + 1}\binom{2m}{m} = \frac{1}{n}\binom{2n - 2}{n - 1} . $$
   Per $n = 3$ ottieni $\frac{1}{3} \cdot 6 = 2$, il numero del @thm:grsm-four-lines. Per $n = 4$ ottieni $\frac{1}{4} \cdot 20 = 5$: cinque rette in $\mathbb{P}^4$ incontrano sei piani generali.
:::

::: solution exr:grsm-quintic
1. Il prodotto ha $d + 1 = 2n - 2 = 2(n - 1)$ fattori, e questa è la dimensione di $\mathrm{Gr}(2, n + 1)$. Nell'@ex:grsm-expected, con $n + 1$ al posto di $n$, questo dice che la dimensione prevista della famiglia delle rette è $0$.
2. La classe $p = \sigma_{1, 1}$ corrisponde a $\dim A = n - 2$ e $\dim B = n - 1$. Ogni retta nell'iperpiano $B$ incontra $A$. Quindi la condizione è «$L$ sta nell'iperpiano $B$». Basta trattare un prodotto $f$ di $n - 2$ o più classi $s$ e $p$ di codimensione totale $2(n - 2)$, poiché $f(s, p)$ è una somma di questi prodotti. Il coefficiente del punto in $p \cdot f(s, p)$ è il numero delle rette in un iperpiano $H \cong \mathbb{P}^{n - 1}$ che soddisfano le condizioni di $f$ per bandiere generali. Una retta in $H$ incontra un sottospazio $K$ di codimensione $2$ in $\mathbb{P}^n$ se e solo se incontra $K \cap H$. L'insieme $K \cap H$ è un sottospazio di codimensione $2$ in $H$. La retta sta in un iperpiano $H'$ se e solo se sta in $H \cap H'$. Quindi queste sono le stesse condizioni per $H$ al posto di $\mathbb{P}^n$, e ogni scelta generale in $H$ si ottiene in questo modo.
3. Per $n = 3$ e $d = 3$ il prodotto è
$$ 3\alpha(2\alpha + \beta)(\alpha + 2\beta)3\beta = 9\alpha\beta(2\alpha^2 + 5\alpha\beta + 2\beta^2) = 9p(2s^2 + p) . $$
   Dalla parte 2 serve il coefficiente del punto in $2s^2 + p$ per le rette di $\mathbb{P}^2$. Lì $s$ significa «contiene un punto dato», poiché un sottospazio di codimensione $2$ è un punto. Esattamente una retta contiene due punti dati, quindi $s^2$ dà $1$. La classe $p$ significa «è una retta data», quindi dà $1$. Il numero è $9(2 + 1) = 27$.
4. Per $n = 4$ e $d = 5$ il prodotto è
$$ 5\alpha \cdot 5\beta \cdot (4\alpha + \beta)(\alpha + 4\beta) \cdot (3\alpha + 2\beta)(2\alpha + 3\beta) . $$
   Qui $(4\alpha + \beta)(\alpha + 4\beta) = 4\alpha^2 + 17\alpha\beta + 4\beta^2 = 4s^2 + 9p$ e $(3\alpha + 2\beta)(2\alpha + 3\beta) = 6\alpha^2 + 13\alpha\beta + 6\beta^2 = 6s^2 + p$. Quindi il prodotto è
$$ 25p(4s^2 + 9p)(6s^2 + p) = 25p(24s^4 + 58s^2p + 9p^2) . $$
   Servono i coefficienti del punto per le rette di $\mathbb{P}^3$. Dall'@eq:grsm-sigma-four, $s^4$ dà $2$. Dalla parte 2, $s^2p$ dà il coefficiente di $s^2$ in $\mathbb{P}^2$, che è $1$, e $p^2$ dà quello di $p$ in $\mathbb{P}^2$, che è $1$. Quindi il numero delle rette è
$$ 25(24 \cdot 2 + 58 + 9) = 25 \cdot 115 = 2875 . $$
:::

::: solution exr:grsm-random
1. Il tipo `Tally` in `examples/G7/grassmannian` contiene i contatori. Questo è il passo per un elenco `ls` di quattro rette.

```go file=examples/G7/grassmannian/grassmannian.go region=tally
lines, infinite := Transversals(ls, p)
switch {
case infinite:
    t.Infinite++
case len(lines) == 0:
    t.None++
case len(lines) == 1:
    t.One++
default:
    t.Two++
}
```

In $100000$ prove per ogni $p$ il test del pacchetto trova queste quote.

| $p$ | nessuna | una | due | infinite |
| --- | --- | --- | --- | --- |
| $2$ | $0.5\,\%$ | $6.6\,\%$ | $36.2\,\%$ | $56.7\,\%$ |
| $3$ | $3.2\,\%$ | $12.7\,\%$ | $55.7\,\%$ | $28.4\,\%$ |
| $11$ | $27.5\,\%$ | $8.4\,\%$ | $63.0\,\%$ | $1.0\,\%$ |
| $101$ | $47.1\,\%$ | $0.9\,\%$ | $52.0\,\%$ | $0.0\,\%$ |

Su un campo piccolo, due delle quattro rette spesso si incontrano o coincidono, e i casi speciali diventano frequenti. Per $p = 101$ i casi con due rette e con nessuna retta hanno quasi la stessa quota. È quello che ci si aspetta: il discriminante $\Delta$ è un quadrato in $\mathbb{F}_p$ per circa metà dei suoi valori.

2. Le rette $T_a$ su $\mathbb{F}_p$ che incontrano $L_4$ corrispondono alle rette di autovettori di $A$ in $\mathbb{F}_p^2$.

*Due rette.* Allora $A$ ha due autovalori distinti in $\mathbb{F}_p$. Una matrice così è determinata da un insieme di due autovalori distinti e dalle due rette di autovettori distinte. Esistono $\binom{p}{2}$ insiemi e $(p + 1)p$ coppie ordinate di rette di autovettori. Quindi ci sono $\frac{1}{2}p(p - 1) \cdot p(p + 1) = \frac{1}{2}p^2(p^2 - 1)$ matrici.

*Una retta.* Allora $A$ ha un autovalore $\lambda$ in $\mathbb{F}_p$ ed è uno zero doppio del polinomio caratteristico, poiché anche l'altro zero sta in $\mathbb{F}_p$. Quindi $A - \lambda \ne 0$ ha quadrato nullo. Il suo nucleo e la sua immagine sono la stessa retta. Esistono $p$ valori di $\lambda$, $p + 1$ rette e $p - 1$ matrici $A - \lambda$ per ogni retta. Quindi ci sono $p(p + 1)(p - 1) = p(p^2 - 1)$ matrici.

*Infinite.* Sono le $p$ matrici scalari.

*Nessuna retta.* Queste sono le altre matrici. Il loro numero è
$$ p^4 - \tfrac{1}{2}p^2(p^2 - 1) - p(p^2 - 1) - p = \tfrac{1}{2}p^2(p^2 - 2p + 1) = \tfrac{1}{2}p^2(p - 1)^2 . $$
   Le quote sono $\frac{p^2 - 1}{2p^2}$ per due rette, $\frac{(p - 1)^2}{2p^2}$ per nessuna, $\frac{p^2 - 1}{p^3}$ per una e $\frac{1}{p^3}$ per infinite. Per $p$ grande, due rette e nessuna retta sono quasi ugualmente frequenti, mentre gli altri casi sono rari. Il programma trova questi numeri per $p = 2, 3, 5, 7, 11$.
:::

::: solution exr:grsm-lean
Dopo lo svolgimento della funzione `m`, l'affermazione è un'identità tra polinomi negli otto elementi, e `ring` la dimostra.

```lean
import Mathlib.Tactic.Ring

example {K : Type*} [CommRing K] (u v : Fin 4 → K) :
    let m := fun i j => u i * v j - u j * v i
    m 0 1 * m 2 3 - m 0 2 * m 1 3 + m 0 3 * m 1 2 = 0 := by
  intro m
  simp only [m]
  ring
```
:::
