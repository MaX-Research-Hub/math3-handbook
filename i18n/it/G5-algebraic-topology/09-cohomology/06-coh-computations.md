---
title: Calcoli
source: content/G5-algebraic-topology/09-cohomology/06-coh-computations.md
source_hash: "e3c0d887"
translator: agent
reviewed_by: ""
---

Questa sezione calcola la coomologia degli spazi proiettivi, della bottiglia di Klein, degli spazi lenticolari e degli spazi con omologia libera.

## Spazi proiettivi reali

::: proposition prop:coh-rpn (La coomologia degli spazi proiettivi reali) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $n \ge 1$. Con coefficienti interi,
$$ H^k(\mathbb{R}P^n) \cong \begin{cases} \mathbb{Z} & k = 0, \text{ oppure } k = n \text{ dispari} , \\ \mathbb{Z}/2 & k \text{ pari}, \ 0 < k \le n , \\ 0 & \text{altrimenti} . \end{cases} $$ {#eq:coh-rpn}
Con coefficienti in $\mathbb{Z}/2$, $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per $0 \le k \le n$, e i gruppi sono $0$ per $k > n$.
:::

::: proof
Prendi la struttura CW della @prop:cw-projective, con una cella in ogni dimensione $0 \le k \le n$. Per la @prop:cell-rpn il suo bordo cellulare $d_k$ è $\pm 2$ per $k$ pari e $0$ per $k$ dispari. I segni non cambiano i gruppi, quindi li prendiamo tutti $+$. Il cobordo $\delta^k$ è la trasposta di $d_{k+1}$, quindi è $2$ per $k < n$ dispari e $0$ per $k$ pari e per $k = n$. Il complesso delle cocatene cellulari è
$$ \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \cdots \to \mathbb{Z} , $$
con l'ultimo gruppo in grado $n$. In grado $0$ il nucleo è $\mathbb{Z}$. Per $k$ pari con $0 < k \le n$ il nucleo è $\mathbb{Z}$ e l'immagine di $\delta^{k-1}$ è $2 \mathbb{Z}$, quindi $H^k \cong \mathbb{Z}/2$. Per $k < n$ dispari l'applicazione $\delta^k$ è iniettiva, quindi $H^k = 0$. Per $k = n$ dispari il nucleo è $\mathbb{Z}$ e l'immagine di $\delta^{n-1} = 0$ è $0$, quindi $H^n \cong \mathbb{Z}$. Con coefficienti $\mathbb{Z}/2$ ogni applicazione $\delta^k$ è $0$ oppure $2 = 0$, quindi ogni gruppo è $\mathbb{Z}/2$. Per la @prop:coh-cellular questi sono i gruppi singolari.
:::

Il teorema dei coefficienti universali dà gli stessi gruppi (@fig:coh-rpn-table) dall'omologia: $H_0 = \mathbb{Z}$, $H_k = \mathbb{Z}/2$ per $k < n$ dispari, $H_n = \mathbb{Z}$ per $n$ dispari, e $0$ altrimenti.

::: figure fig:coh-rpn-table {fig=g5-coh-rpn-table width=0.9}
I gruppi $H^k(\mathbb{R}P^n)$ in (a) e $H^k(\mathbb{R}P^n; \mathbb{Z}/2)$ in (b), per $1 \le n \le 6$ nelle righe e $0 \le k \le 6$ nelle colonne. In (a) i gruppi $\mathbb{Z}/2$ si trovano nei gradi pari, e un gruppo $\mathbb{Z}$ si trova nel grado massimo quando $n$ è dispari. In (b) ogni cella con $k \le n$ contiene $\mathbb{Z}/2$.
:::

## La bottiglia di Klein

Prendi il complesso Delta della bottiglia di Klein $K$ dalla Sezione 6.3 (@prop:shom-klein). Ha un vertice $v$, tre lati $a$, $b$, $c$ e due triangoli, con
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - c + b , \qquad \partial a = \partial b = \partial c = 0 . $$ {#eq:coh-klein-boundary}
Il cobordo di $v^*$ è $0$, poiché ogni lato inizia e finisce in $v$. Il duale dell'@eq:coh-klein-boundary dà
$$ \delta a^* = - \sigma^* + \tau^* , \qquad \delta b^* = \sigma^* + \tau^* , \qquad \delta c^* = \sigma^* - \tau^* . $$
Quindi $H^0(K) \cong \mathbb{Z}$. La cocatena $x a^* + y b^* + z c^*$ ha cobordo $(-x + y + z) \sigma^* + (x + y - z) \tau^*$. È un cociclo quando $y + z = x$ e $x + y = z$. Sommando le due equazioni ottieni $2 y = 0$, quindi $y = 0$ e $z = x$. I cocicli sono i multipli di $\varphi = a^* + c^*$ (@fig:coh-klein). Non ci sono cobordi in grado $1$, quindi $H^1(K) \cong \mathbb{Z}$, generato da $\varphi$. In grado $2$ i cobordi sono generati da $\tau^* - \sigma^*$ e $\sigma^* + \tau^*$, e contengono $\delta b^* - \delta a^* = 2 \sigma^*$. Formano un sottogruppo di indice $2$, quindi $H^2(K) \cong \mathbb{Z}/2$, generato dalla classe di $\sigma^*$.

L'omologia è $H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$ e $H_2(K) = 0$. Il teorema dei coefficienti universali dà $H^1(K) \cong \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}$ e $H^2(K) \cong \operatorname{Ext}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$, la stessa risposta.

::: figure fig:coh-klein {fig=g5-coh-klein width=0.9}
La bottiglia di Klein come un quadrato con i lati incollati, tagliata dalla diagonale $c$ nei triangoli $\sigma$ e $\tau$. (a) Il cociclo $\varphi = a^* + c^*$, disegnato come una curva che attraversa $a$ e $c$ una volta e non tocca $b$. Non è un cobordo, poiché il suo valore sul ciclo $a$ è $1$. (b) La cocatena $\sigma^*$. È un cociclo che non è un cobordo, ma il suo doppio è il cobordo $\delta b^* - \delta a^*$.
:::

## Spazi lenticolari

Lo spazio lenticolare $L(m, r)$ ha una struttura CW con una cella in ogni dimensione $0, 1, 2, 3$ (@prop:cw-lens). La Sezione 8.4 calcola i suoi bordi cellulari: $d_1 = 0$, $d_2 = m$ e $d_3 = 0$. Quindi il complesso delle cocatene cellulari è
$$ \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} , $$
e
$$ H^0(L(m, r)) \cong \mathbb{Z} , \quad H^1(L(m, r)) = 0 , \quad H^2(L(m, r)) \cong \mathbb{Z}/m , \quad H^3(L(m, r)) \cong \mathbb{Z} . $$ {#eq:coh-lens}
L'omologia è $\mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$, e l'@eq:coh-uct-z dà gli stessi gruppi. Per $m = 2$ ottieni $\mathbb{R}P^3 = L(2, 1)$, come nell'@eq:coh-rpn. I gruppi non dipendono da $r$.

## Quando l'omologia è libera

::: proposition prop:coh-free-case (Spazi con omologia libera) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $X$ uno spazio tale che ogni $H_n(X)$ sia libero di rango finito $b_n$. Allora per ogni gruppo abeliano $G$ e ogni $n$,
$$ H^n(X; G) \cong \operatorname{Hom}(H_n(X), G) \cong G^{b_n} . $$
Se $z_1, \dots, z_{b_n}$ sono cicli le cui classi formano una base di $H_n(X)$, esistono cocicli $\varphi_1, \dots, \varphi_{b_n}$ con $\varphi_j(z_i) = 1$ per $i = j$ e $0$ altrimenti. Le loro classi formano una base di $H^n(X)$.
:::

::: proof
I gruppi $H_{n-1}(X)$ sono liberi, quindi $\operatorname{Ext}(H_{n-1}(X), G) = 0$ per la @prop:coh-ext-cyclic. Allora il @thm:coh-uct dà $\operatorname{ev} \colon H^n(X; G) \cong \operatorname{Hom}(H_n(X), G)$. Inoltre $\operatorname{Hom}(\mathbb{Z}^{b_n}, G) \cong G^{b_n}$. Per $G = \mathbb{Z}$, sia $\psi_j \colon H_n(X) \to \mathbb{Z}$ la base duale, con $\psi_j[z_i] = 1$ per $i = j$ e $0$ altrimenti. Poiché $\operatorname{ev}$ è un isomorfismo, esistono cocicli $\varphi_j$ con $\operatorname{ev}[\varphi_j] = \psi_j$, e le loro classi formano una base.
:::

La proposizione vale per le sfere, per le superfici $M_g$, con $H^* \cong \mathbb{Z}, \mathbb{Z}^{2 g}, \mathbb{Z}$ (@prop:cell-surfaces), e per $\mathbb{C}P^n$, con $H^k(\mathbb{C}P^n) \cong \mathbb{Z}$ per $k \le 2 n$ pari e $0$ altrimenti (@prop:cell-cpn). In questi esempi la coomologia non dà gruppi nuovi, e il Capitolo 10 aggiunge il suo prodotto.

::: check chk:coh-computations
1. Trova $H^k(\mathbb{R}P^5)$ e $H^k(\mathbb{R}P^6)$ per ogni $k$.
2. Trova $H^k(L(6, 1); \mathbb{Z}/4)$ per ogni $k$.
3. Trova $H^1$ e $H^2$ della superficie non orientabile $N_3$, a partire da $H_1(N_3) \cong \mathbb{Z}^2 \oplus \mathbb{Z}/2$ e $H_2(N_3) = 0$.
:::
