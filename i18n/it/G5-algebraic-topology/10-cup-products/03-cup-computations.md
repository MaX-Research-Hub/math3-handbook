---
title: Calcoli
source: content/G5-algebraic-topology/10-cup-products/03-cup-computations.md
source_hash: "fe20bb86"
translator: agent
reviewed_by: ""
---

Questa sezione calcola i prodotti cup sui complessi Delta della Sezione 6.3, con la parte 3 del @thm:cup-properties.

## Il toro

Prendi il complesso Delta del toro $T$ dalla @prop:shom-torus: un vertice $v$, i lati $a$, $b$, $c$ e i triangoli $\sigma$, $\tau$ della @fig:cup-torus-delta, con
$$ \begin{gathered} \sigma = [(0,0), (1,0), (1,1)] , \quad (d_0 \sigma, d_1 \sigma, d_2 \sigma) = (b, c, a) , \\ \tau = [(0,0), (0,1), (1,1)] , \quad (d_0 \tau, d_1 \tau, d_2 \tau) = (a, c, b) . \end{gathered} $$
Quindi $\partial \sigma = \partial \tau = a + b - c$. Per un $2$-simplesso il lato anteriore è $d_2$ e quello posteriore è $d_0$. I lati anteriore e posteriore di $\sigma$ sono $a$ e $b$, e quelli di $\tau$ sono $b$ e $a$.

::: figure fig:cup-torus-delta {fig=g5-cup-torus-delta width=0.8}
Il complesso Delta del toro, un quadrato con i lati opposti incollati e la diagonale $c$. Il cociclo $\alpha = a^* + c^*$ è disegnato come curva verticale $A'$, che attraversa $a$ e $c$ una volta e non tocca $b$. Il cociclo $\beta = b^* + c^*$ è la curva orizzontale $B'$. In ogni triangolo una freccia piena indica il lato anteriore, letto dal primo fattore di un prodotto cup, e una freccia tratteggiata indica il lato posteriore, letto dal secondo.
:::

::: proposition prop:cup-torus (L'anello del toro) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Siano $\alpha, \beta \in H^1(T)$ la base duale ai lacci $a$ e $b$, e sia $\gamma \in H^2(T)$ il generatore con $\gamma [T] = 1$, dove $[T] = [\sigma - \tau]$ genera $H_2(T)$. Allora
$$ \alpha \smile \alpha = \beta \smile \beta = 0 , \qquad \alpha \smile \beta = \gamma = - \beta \smile \alpha . $$ {#eq:cup-torus}
:::

::: proof
La cocatena $a^* + c^*$ ha valore $1 - 1 = 0$ su $a + b - c$, quindi è un cociclo. Vale $1$ su $a$ e $0$ su $b$, quindi rappresenta $\alpha$ per la @prop:coh-free-case. Allo stesso modo $\beta = [b^* + c^*]$. Per l'@eq:cup-cup, $(\varphi \smile \psi)(\sigma) = \varphi(a) \psi(b)$ e $(\varphi \smile \psi)(\tau) = \varphi(b) \psi(a)$. Con $\varphi$, $\psi$ in $\{ a^* + c^*, b^* + c^* \}$ questo dà
$$ (a^* + c^*) \smile (b^* + c^*) = \sigma^* , \qquad (b^* + c^*) \smile (a^* + c^*) = \tau^* , $$
e $0$ per i due quadrati. Poiché $\sigma^*(\sigma - \tau) = 1$, $[\sigma^*] = \gamma$. Poiché $\delta c^* = - \sigma^* - \tau^*$, la classe di $\tau^*$ è $- \gamma$.
:::

Il valore $(\alpha \smile \beta)[T] = 1$ ha una rappresentazione grafica. Le curve $A'$ e $B'$ si incontrano in un punto, nel triangolo $\sigma$, dove $\alpha$ legge il lato anteriore $a$ e $\beta$ legge il lato posteriore $b$ (@fig:cup-intersection). Il Capitolo 11 rende questo preciso: il prodotto cup è duale all'intersezione delle curve.

::: figure fig:cup-intersection {fig=g5-cup-intersection width=0.85}
Il prodotto cup sul toro come intersezione. (a) Le curve $A'$ e $B'$ sul quadrato, dove si incontrano in un punto. (b) Le stesse curve sul toro nello spazio, il meridiano e il parallelo per un punto. Il numero $(\alpha \smile \beta)[T] = 1$ conta quel punto.
:::

## Il piano proiettivo e la bottiglia di Klein

Su $\mathbb{Z}$ le classi di grado $1$ su $\mathbb{R}P^2$ e sulla bottiglia di Klein danno poco: $H^1(\mathbb{R}P^2) = 0$, e $H^1(K) \cong \mathbb{Z}$ è generato da $\varphi = a^* + c^*$, con $\varphi \smile \varphi = 0$ a livello di cocatene. Con coefficienti in $\mathbb{Z}/2$ ci sono più classi, e alcune hanno quadrato diverso da $0$.

::: example ex:cup-rp2 (Il piano proiettivo)
Prendi il complesso Delta di $\mathbb{R}P^2$ dalla @prop:shom-rp2, con $\partial \sigma = b - a + c$ e $\partial \tau = a - b + c$. Il lato anteriore di tutti e due i triangoli è $c$, e i lati posteriori sono $b$ per $\sigma$ e $a$ per $\tau$. Per il calcolo dopo l'@eq:coh-rp2-delta, $H^1(\mathbb{R}P^2; \mathbb{Z}/2)$ è generato da $\alpha = [a^* + c^*]$. Inoltre $H^2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$, dove i cobordi sono $0$ e $\sigma^* + \tau^*$. Allora
$$ (a^* + c^*) \smile (a^* + c^*) = 0 \cdot \sigma^* + 1 \cdot \tau^* = \tau^* , $$
poiché i fattori leggono $c$ e $b$ su $\sigma$, e $c$ e $a$ su $\tau$. La cocatena $\tau^*$ non è un cobordo. Quindi $\alpha \smile \alpha \ne 0$ (@fig:cup-rp2), e $H^*(\mathbb{R}P^2; \mathbb{Z}/2)$ ha base $1$, $\alpha$, $\alpha^2$.
:::

::: figure fig:cup-rp2 {fig=g5-cup-rp2 width=0.85}
Il quadrato $\alpha^2$ su $\mathbb{R}P^2$. (a) Il complesso Delta, con il cociclo $a^* + c^*$ disegnato come curva. (b) Il piano proiettivo come disco con i punti antipodali del bordo incollati. La classe $\alpha$ è duale a una retta proiettiva, e due rette proiettive si incontrano in un punto. Quindi $\alpha^2 \ne 0$ modulo $2$.
:::

::: example ex:cup-klein (La bottiglia di Klein)
Prendi il complesso Delta di $K$ dalla @prop:shom-klein, con $\partial \sigma = b - a + c$ e $\partial \tau = a - c + b$. I lati anteriore e posteriore sono $c$ e $b$ per $\sigma$, e $b$ e $a$ per $\tau$. Modulo $2$ ogni lato ha cobordo $\sigma^* + \tau^*$, quindi $\alpha = [a^* + c^*]$ e $\beta = [b^* + c^*]$ formano una base di $H^1(K; \mathbb{Z}/2)$. In $H^2(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$ le classi $[\sigma^*]$ e $[\tau^*]$ sono uguali e generano. Leggendo i lati come per il toro ottieni
$$ \alpha^2 = 0 , \qquad \alpha \beta = \sigma^* , \qquad \beta \alpha = \tau^* , \qquad \beta^2 = \sigma^* . $$
Quindi nella base $\alpha$, $\beta$ il prodotto cup $H^1 \times H^1 \to H^2$ ha matrice $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 1 \end{smallmatrix} \right)$. Per il toro modulo $2$ la matrice è $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$, e ogni $x \in H^1(T; \mathbb{Z}/2)$ ha $x^2 = 0$, poiché $(s \alpha + t \beta)^2 = 2 s t \gamma = 0$. Su $K$ la classe $\beta$ ha $\beta^2 \ne 0$.
:::

## Somme wedge

Siano $x_0 \in X$ e $y_0 \in Y$ punti tali che $(X, \{ x_0 \})$ e $(Y, \{ y_0 \})$ siano coppie buone. Siano $i_X \colon X \to X \vee Y$ e $i_Y$ le inclusioni, e sia $r_X \colon X \vee Y \to X$ l'applicazione che manda $Y$ in $x_0$, e sia $r_Y$ quella corrispondente per $Y$.

::: proposition prop:cup-wedge (L'anello di una somma wedge) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Per $n \ge 1$ l'applicazione $(a, b) \mapsto r_X^* a + r_Y^* b$ è un isomorfismo $H^n(X; R) \oplus H^n(Y; R) \to H^n(X \vee Y; R)$, con inversa $(i_X^*, i_Y^*)$. Per $a \in H^p(X; R)$ e $b \in H^q(Y; R)$ con $p, q \ge 1$,
$$ r_X^* a \smile r_Y^* b = 0 . $$
Quindi nei gradi $n \ge 1$ l'anello di $X \vee Y$ è il prodotto degli anelli di $X$ e $Y$.
:::

::: proof
Le inclusioni danno un'applicazione di catene $C_\bullet(X, x_0) \oplus C_\bullet(Y, y_0) \to C_\bullet(X \vee Y, x_0)$ tra complessi di catene liberi. È un isomorfismo in omologia per l'@eq:exc-wedge, quindi per il @cor:coh-quasi-iso è un isomorfismo in coomologia. Per $n \ge 1$ i gruppi relativi di una coppia $(Z, \text{punto})$ coincidono con quelli assoluti, per la successione della coppia. Quindi $(i_X^*, i_Y^*)$ è un isomorfismo per $n \ge 1$. Ora $r_X i_X$ è l'identità, e $r_X i_Y$ è costante, quindi induce $0$ nei gradi $n \ge 1$. Perciò $(i_X^*, i_Y^*)$ manda $r_X^* a + r_Y^* b$ in $(a, b)$, ed è l'applicazione inversa. Per il prodotto, $i_X^*(r_X^* a \smile r_Y^* b) = a \smile (r_Y i_X)^* b = 0$, e allo stesso modo $i_Y^*$ del prodotto è $0$. Poiché $(i_X^*, i_Y^*)$ è iniettiva in grado $p + q$, il prodotto è $0$.
:::

::: proposition prop:cup-torus-not-wedge (Il toro non è una somma wedge) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Il toro $T^2$ e $W = S^1 \vee S^1 \vee S^2$ hanno gruppi di coomologia isomorfi ma non sono omotopicamente equivalenti. Con qualsiasi anello di coefficienti $R \ne 0$, ogni prodotto di due classi di grado $1$ è $0$ in $H^*(W; R)$, ma non in $H^*(T^2; R)$.
:::

::: proof
Per la @prop:cup-wedge, applicata due volte, ogni classe di grado $1$ su $W$ è $r_1^* x + r_2^* y$ con $x, y$ che vengono dalle due circonferenze. I prodotti di classi di addendi diversi sono $0$, e $x \smile x' \in H^2(S^1; R) = 0$. Quindi tutti i prodotti di classi di grado $1$ su $W$ si annullano. Sul toro $\alpha \smile \beta = \gamma$ per l'@eq:cup-torus, e per la parte 4 del @thm:cup-properties vale lo stesso per le immagini di $\alpha$, $\beta$, $\gamma$ su $R$. Poiché $H_1(T^2)$ è libero, il @thm:coh-uct dà $H^2(T^2; R) \cong \operatorname{Hom}(H_2(T^2), R) \cong R$, e l'immagine di $\gamma$ ha valore $1$ su $[T]$, quindi non è $0$. Un'equivalenza omotopica $W \to T^2$ indurrebbe un isomorfismo di anelli (@thm:cup-properties), e manderebbe $\alpha \smile \beta \ne 0$ in un prodotto di due classi di grado $1$ su $W$, che è $0$.
:::

## Le superfici di genere g

Sia $M_g$ la superficie della parola $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ (@prop:svk-surfaces), con un vertice, i $2g$ lacci $a_i$, $b_i$ e una $2$-cella. Nel $4g$-gono $P$, disegna le $g - 1$ diagonali dal primo vertice ai vertici dove si incontrano i blocchi $a_i b_i a_i^{-1} b_i^{-1}$. Dividono $P$ in $g$ poligoni $P_1, \ldots, P_g$, dove $P_i$ porta il blocco di $a_i$ e $b_i$. In $M_g$ ogni diagonale è un laccio nel vertice. Contraendo tutte le diagonali nel vertice, $P_i$ diventa il quadrato di un toro $T_i$, e ottieni un'applicazione quoziente
$$ q \colon M_g \to T_1 \vee \cdots \vee T_g $$
che è l'identità sui lacci $a_i$ e $b_i$ (@fig:cup-genus-two).

::: figure fig:cup-genus-two {fig=g5-cup-genus-two width=0.95}
La superficie $M_2$ di genere $2$. (a) L'ottagono con la parola $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ e la diagonale che lo divide in $P_1$ e $P_2$. (b) Curve sulla superficie che rappresentano le classi $\alpha_1, \beta_1, \alpha_2, \beta_2$, come $A'$ e $B'$ rappresentano $\alpha$ e $\beta$ nella @fig:cup-torus-delta. Le curve di $\alpha_i$ e $\beta_i$ si incontrano in un punto, e curve di manici diversi non si incontrano. Quindi $\alpha_i \beta_i$ è il generatore, e gli altri prodotti di due curve diverse sono $0$.
:::

::: proposition prop:cup-surfaces (L'anello di una superficie) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Siano $\alpha_1, \beta_1, \ldots, \alpha_g, \beta_g \in H^1(M_g)$ la base duale ai lacci $a_1, b_1, \ldots, a_g, b_g$, e sia $\gamma \in H^2(M_g)$ il generatore con $\gamma [M_g] = 1$. Allora
$$ \alpha_i \beta_i = \gamma = - \beta_i \alpha_i , $$
e tutti gli altri prodotti di due elementi della base sono $0$. Quindi la matrice del prodotto cup su $H^1(M_g)$ è la matrice a blocchi con $g$ blocchi $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$ sulla diagonale.
:::

::: proof
Dai a $M_g$ la struttura con le $g$ celle $P_i$ e le diagonali come lati aggiuntivi. La catena $P_1 + \cdots + P_g$ è un ciclo cellulare, poiché ogni diagonale sta in due delle $P_i$ con segni opposti, e ogni lettera si cancella come nella @prop:cell-surfaces. I suoi coefficienti sono $1$, quindi genera $H_2(M_g) \cong \mathbb{Z}$, ed è $[M_g]$. L'applicazione $q$ manda $P_i$ sulla $2$-cella di $T_i$, quindi $q_* [M_g] = [T_1] + \cdots + [T_g]$.

Sia $r_i$ l'applicazione dalla somma wedge a $T_i$ che contrae in un punto gli altri tori, e siano $\alpha$, $\beta$, $\gamma_T$ le classi della @prop:cup-torus. La classe $q^* r_i^* \alpha$ vale $1$ su $a_i$ e $0$ sugli altri lacci, quindi è $\alpha_i$. Allo stesso modo $q^* r_i^* \beta = \beta_i$. Inoltre $(q^* r_i^* \gamma_T)[M_g] = \gamma_T [T_i] = 1$, quindi $q^* r_i^* \gamma_T = \gamma$. Per la naturalità e la (@eq:cup-torus), $\alpha_i \beta_i = q^* r_i^* (\alpha \beta) = \gamma$, e $\alpha_i^2 = \beta_i^2 = 0$. Per $i \ne j$, un prodotto di una classe di $T_i$ e una classe di $T_j$ è $0$ sulla somma wedge per la @prop:cup-wedge, e lo è la sua immagine con $q^*$.
:::

## Prodotti con un computer

Un complesso Delta finito è un elenco di simplessi con le loro facce. In ogni dimensione $n$ i simplessi sono numerati $0, \ldots, c_n - 1$, e una cocatena è un vettore di lunghezza $c_n$.

::: algorithm alg:cup-aw (Prodotto cup di due cocatene)
1. In ingresso: un complesso Delta, una $p$-cocatena $\varphi$, una $q$-cocatena $\psi$ e un modulo $m$, con $m = 0$ per $\mathbb{Z}$
2. per ogni $(p + q)$-simplesso $x$, trova la sua faccia anteriore $f = d_{p+1} \cdots d_{p+q} x$ applicando prima $d_{p+q}$, e la sua faccia posteriore $b = d_0^{\, p} x$
3. poni $\xi(x) = \varphi(f) \, \psi(b)$, ridotto modulo $m$
4. restituisci la $(p+q)$-cocatena $\xi$
:::

::: algorithm alg:cup-table (La matrice del prodotto cup sulla prima coomologia)
1. In ingresso: un complesso Delta di dimensione $2$ e un primo $\ell$
2. calcola le matrici di cobordo $\delta_0$, $\delta_1$ modulo $\ell$, e i cocicli $\alpha_1, \ldots, \alpha_r$ di grado $1$ le cui classi formano una base di $H^1$
3. se il conucleo di $\delta_1$ ha dimensione $\ne 1$, fermati; altrimenti fissa una $2$-cocatena $\omega$ la cui classe genera $H^2$
4. per ogni coppia $(i, j)$, calcola $\alpha_i \smile \alpha_j$ con l'@alg:cup-aw, e scrivi la sua classe come $t_{i j} [\omega]$ risolvendo un sistema lineare modulo $\ell$
5. restituisci la matrice $(t_{i j})$
:::

Le funzioni `Cup` e `Table` di `examples/G5/cup/cup.go` seguono i due algoritmi, e `FromFacets` costruisce un complesso simpliciale ordinato.

::: check chk:cup-computations
1. Calcola $(\alpha + \beta) \smile (\alpha - \beta)$ e $(\alpha + \beta)^2$ in $H^2(T)$ con l'@eq:cup-torus.
2. Sulla bottiglia di Klein con coefficienti in $\mathbb{Z}$, dimostra che $\varphi \smile \varphi = 0$ sulle cocatene, per $\varphi = a^* + c^*$.
3. Sia $X = S^1 \vee S^2$. Descrivi l'anello $H^*(X)$.
:::
