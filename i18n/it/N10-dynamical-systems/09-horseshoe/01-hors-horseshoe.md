---
title: Il ferro di cavallo
source: content/N10-dynamical-systems/09-horseshoe/01-hors-horseshoe.md
source_hash: "8c28521c"
translator: agent
reviewed_by: ""
---

Questa sezione scrive il ferro di cavallo della @fig:hors-opening come formula e trova l'insieme dei punti che restano sempre nel quadrato. La risposta è il prodotto di due insiemi di Cantor, perché l'applicazione agisce sulle due coordinate separatamente: dilata la prima e contrae la seconda.

## Dilatare, piegare, riportare

La @fig:hors-construction costruisce l'applicazione in tre passaggi. Il quadrato si dilata del fattore $3$ in orizzontale e si contrae del fattore $3$ in verticale. Poi il rettangolo lungo si piega in mezzo, e le due estremità tornano sopra il quadrato, quella destra capovolta.

::: figure fig:hors-construction {fig=n10-hors-construction panels=3 width=1.0}
Il ferro di cavallo in tre passaggi. (a) Il quadrato $S$ con le strisce $V_0$, $M$ e $V_1$. (b) Dilatato del fattore $3$ in orizzontale e contratto del fattore $3$ in verticale, nel rettangolo $[0, 3] \times [0, \frac13]$. (c) Piegato e riportato sopra $S$: $V_0$ va su $H_0$, $M$ sulla piega e $V_1$ su $H_1$, capovolta. Gli angoli $a = (0, 0)$ e $b = (1, 0)$ di $S$ seguono i passaggi; $f(a) = a$ e $f(b) = (0, 1)$.
:::

::: definition def:hors-horseshoe (L'applicazione del ferro di cavallo)
Dividi $S = [0, 1]^2$ nelle strisce verticali $V_0 = [0, \frac13] \times [0, 1]$, $M = (\frac13, \frac23) \times [0, 1]$ e $V_1 = [\frac23, 1] \times [0, 1]$. L'**applicazione del ferro di cavallo** $f \colon S \to \mathbb{R}^2$ è
$$ f(x, y) = \begin{cases} \big( 3x, \ \frac13 y \big) & \text{su } V_0 , \\ \big( 1 + r \cos\theta, \ \frac12 + r \sin\theta \big) , \quad \theta = 3\pi (x - \frac12) , \ r = \frac12 - \frac13 y , & \text{su } M , \\ \big( 3 - 3x, \ 1 - \frac13 y \big) & \text{su } V_1 . \end{cases} $$ {#eq:hors-map}
Il suo insieme invariante $\Lambda$ è l'insieme dei punti $p \in S$ per i quali esiste una successione $(p_k)_{k \in \mathbb{Z}}$ di punti di $S$ con $p_0 = p$ e $f(p_k) = p_{k+1}$ per ogni $k$.
:::

Le tre formule coincidono dove le strisce si incontrano. Per $x = \frac13$ l'angolo è $\theta = -\frac{\pi}{2}$, e la formula centrale dà $(1, \frac13 y)$, che è la prima formula in quel punto; per $x = \frac23$ tutte e due danno $(1, 1 - \frac13 y)$. Quindi $f$ è continua ed è iniettiva. Manda $V_0$ sulla striscia orizzontale $H_0 = [0, 1] \times [0, \frac13]$ e $V_1$ su $H_1 = [0, 1] \times [\frac23, 1]$. La striscia centrale va sul semianello di centro $(1, \frac12)$ e raggi $\frac16$ e $\frac12$. Su $M$ l'angolo sta strettamente tra $-\frac{\pi}{2}$ e $\frac{\pi}{2}$, quindi l'immagine sta nel semipiano $x > 1$, fuori da $S$. Quindi
$$ f(S) \cap S = H_0 \cup H_1 , \qquad f^{-1}(x, y) = \begin{cases} \big( \frac13 x, \ 3y \big) & \text{su } H_0 , \\ \big( 1 - \frac13 x, \ 3 - 3y \big) & \text{su } H_1 . \end{cases} $$ {#eq:hors-inverse}
Su $V_0$ la derivata è la matrice diagonale con elementi $3$ e $\frac13$, e su $V_1$ quella con $-3$ e $-\frac13$. Tutte e due hanno determinante $1$.

L'applicazione non è derivabile sulle rette $x = \frac13$ e $x = \frac23$, dove la piega incontra i pezzi rettilinei. Una piega liscia che conserva le formule affini su strisce più larghe $x \le \frac13 + \epsilon$ e $x \ge \frac23 - \epsilon$, le cui parti in più vanno a destra di $x = 1$, elimina gli angoli. Allora $f$ si prolunga a un diffeomorfismo del piano. Niente di quello che segue dipende dalla piega, poiché i punti che contano non entrano mai in $M$.

Cerchiamo i punti fissi striscia per striscia. Su $V_0$ le equazioni $3x = x$ e $\frac13 y = y$ danno $(0, 0)$. Su $V_1$ le equazioni $3 - 3x = x$ e $1 - \frac13 y = y$ danno $(\frac34, \frac34)$. La piega non ha punti fissi, poiché la sua immagine sta fuori da $S$.

## Una coordinata alla volta

Sia $T$ l'applicazione a tenda di pendenza $3$ su $[0, \frac13] \cup [\frac23, 1]$:
$$ T(t) = 3t \quad (0 \le t \le \tfrac13) , \qquad T(t) = 3 - 3t \quad (\tfrac23 \le t \le 1) . $$ {#eq:hors-tent}
Per l'@eq:hors-map, la prima coordinata di $f(x, y)$ è $T(x)$ per ogni punto di $V_0 \cup V_1$, qualunque sia $y$. Per l'@eq:hors-inverse, la seconda coordinata di $f^{-1}(x, y)$ è $T(y)$ per ogni punto di $H_0 \cup H_1$. Quindi il futuro di un punto è determinato dalla sua prima coordinata e il suo passato dalla seconda.

Sia $K_n$ l'insieme dei $t \in [0, 1]$ tali che $T^k(t) \in [0, \frac13] \cup [\frac23, 1]$ per $0 \le k < n$. Allora $K_n = C_n$, l'$n$-esimo stadio dell'insieme di Cantor della @def:cpt-cantor-set. Infatti $K_0 = [0, 1] = C_0$. Un punto $t$ appartiene a $K_{n+1}$ quando $t \le \frac13$ e $3t \in K_n$, oppure $t \ge \frac23$ e $3 - 3t \in K_n$, quindi
$$ K_{n+1} = \tfrac13 K_n \cup \big( 1 - \tfrac13 K_n \big) . $$
Ogni $C_n$ è simmetrico rispetto a $t \mapsto 1 - t$, per induzione dall'@eq:cpt-cantor-step. Quindi $1 - \frac13 C_n = \frac23 + \frac13 (1 - C_n) = \frac23 + \frac13 C_n$, e per induzione $K_n = C_n$ per ogni $n$.

::: proposition prop:hors-product-cantor (L'insieme invariante del ferro di cavallo)
Sia $C$ l'insieme di Cantor.

1. Un punto $p = (x, y)$ di $S$ soddisfa $f^k(p) \in S$ per ogni $k \ge 0$ se e solo se $x \in C$. Allora $f^k(p) \in V_0 \cup V_1$ per ogni $k \ge 0$.
2. Un punto $p = (x, y)$ di $S$ ha un'orbita all'indietro in $S$, cioè punti $p_{-k} \in S$ con $p_0 = p$ e $f(p_{-k-1}) = p_{-k}$ per ogni $k \ge 0$, se e solo se $y \in C$.
3. $\Lambda = C \times C$. È compatto, $f(\Lambda) = \Lambda$, e $\Lambda$ è omeomorfo a $C$.
:::

::: proof
1. Poiché $f(M)$ non incontra $S$, il punto $f^{k+1}(p)$ può appartenere a $S$ solo se $f^k(p)$ appartiene a $V_0 \cup V_1$. Finché l'orbita resta in $V_0 \cup V_1$, la prima coordinata di $f^k(p)$ è $T^k(x)$. Quindi $f^k(p) \in S$ per $k \le n$ se e solo se $x \in K_n = C_n$, e l'orbita resta in $S$ per sempre se e solo se $x \in \bigcap_n C_n = C$.
2. Un punto di $S$ ha una controimmagine in $S$ se e solo se appartiene a $f(S) \cap S = H_0 \cup H_1$, e allora la controimmagine è unica, data dall'@eq:hors-inverse, con seconda coordinata $T(y)$. Il punto appartiene a $H_0 \cup H_1$ se e solo se $y \in [0, \frac13] \cup [\frac23, 1]$. Il ragionamento della parte 1, con $y$ e $f^{-1}$, dà l'enunciato.
3. Per le parti 1 e 2, $\Lambda = C \times C$, che è compatto poiché $C$ lo è (per il @thm:cpt-cantor-set). Se $(p_k)$ è una successione per $p$ nella @def:hors-horseshoe, allora $(p_{k+1})$ è una successione per $f(p)$ e $(p_{k-1})$ una per $p_{-1}$, con $f(p_{-1}) = p$. Quindi $f(\Lambda) = \Lambda$. Infine $C$ è omeomorfo a $\Sigma_2$ per la @prop:symb-cantor, e $\Sigma_2 \times \Sigma_2$ è omeomorfo a $\Sigma_2$ con l'applicazione che alterna due successioni, $(s, t) \mapsto s_0 t_0 s_1 t_1 \ldots$. Quindi $\Lambda$ è omeomorfo a $C$.
:::

La @fig:hors-cantor-product disegna il quarto stadio $C_4 \times C_4$ con alcune orbite periodiche. I punti fissi $(0, 0)$ e $(\frac34, \frac34)$ appartengono a $\Lambda$, poiché $\frac34 = 0.2020\ldots$ in base $3$ ha solo le cifre $0$ e $2$ (@prop:cpt-cantor-digits). La sezione seguente trova tutti i punti periodici dai loro codici.

::: figure fig:hors-cantor-product {fig=n10-hors-cantor-product panels=1 width=0.9}
L'insieme invariante $\Lambda = C \times C$ del ferro di cavallo, disegnato come i $256$ quadrati di $C_4 \times C_4$, con $C_4$ sui due assi. Sono segnati i punti fissi $(0, 0)$ e $(\frac34, \frac34)$, l'orbita $\{ (\frac{3}{10}, \frac{9}{10}), (\frac{9}{10}, \frac{3}{10}) \}$ di periodo $2$, e le due orbite di periodo $3$ per $(\frac{3}{28}, \frac{27}{28})$ e $(\frac{3}{13}, \frac{9}{13})$, con cerchietti vuoti.
:::

La maggior parte dei punti di $S$ esce. I punti che restano per $n$ passi in avanti formano $C_n \times [0, 1]$, di area $(\frac23)^n$. Quindi l'insieme dei punti le cui orbite in avanti restano in $S$ ha area $0$, e lo stesso vale per $\Lambda$. Il ferro di cavallo non attira niente. È un insieme di tipo sella, attraverso il quale le orbite passano a lungo prima di uscire.

::: check chk:hors-horseshoe
1. Calcola $f(\frac14, \frac12)$ e $f(\frac56, \frac13)$. Il punto $(\frac14, \frac12)$ ha una controimmagine in $S$?
2. Dimostra che $\frac14 \in C$, iterando $T$. Quali dei punti $(\frac14, \frac14)$, $(\frac14, \frac12)$ e $(\frac12, \frac14)$ appartengono a $\Lambda$?
3. Qual è l'area dell'insieme dei punti di $S$ che restano in $S$ per due passi in avanti e uno indietro?
:::
