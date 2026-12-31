---
title: Il teorema della rotazione delle tangenti
source: content/G3-curves-and-surfaces/02-global-plane-curves/03-gpc-turning-tangents.md
source_hash: "297ccc3e"
translator: agent
reviewed_by: ""
---

La figura a otto incontra se stessa e ha indice $0$, la limaçon incontra se stessa e ha indice $2$. In una curva che non incontra se stessa la tangente compie esattamente un giro. Questo è il **teorema della rotazione delle tangenti**, che Hopf dimostrò nel 1935 con un breve ragionamento sulle secanti. È il caso piano del teorema di Gauss-Bonnet del Capitolo 10, e il Capitolo 9 usa la forma per le curve con angoli.

Una curva chiusa $\boldsymbol{\beta}$ di lunghezza $L$, prolungata con periodo $L$, è una [[simple-closed-curve|curva chiusa semplice]], come in N2, se $\boldsymbol{\beta}(s_1) = \boldsymbol{\beta}(s_2)$ solo quando $s_1 - s_2$ è un multiplo di $L$. Per il teorema di Jordan (@thm:jordan-curve) la sua immagine delimita una regione, il suo interno.

::: theorem thm:gpc-hopf (Teorema della rotazione delle tangenti)
Una curva piana chiusa semplice e regolare di classe $C^1$ ha indice di rotazione $1$ o $-1$.
:::

La dimostrazione considera tutte le secanti della curva insieme. Sia $\boldsymbol{\beta}$ di velocità unitaria e di periodo $L$, e sia
$$ \Delta = \{ (s_1, s_2) : 0 \le s_1 \le s_2 \le L \} $$
un triangolo chiuso. Sul triangolo definiamo l'[applicazione secante]{.idx} $\boldsymbol{\psi} : \Delta \to S^1$ con
$$ \boldsymbol{\psi}(s_1, s_2) = \begin{cases} \mathbf{T}(s_1) & \text{se } s_1 = s_2 , \\ -\mathbf{T}(0) & \text{se } (s_1, s_2) = (0, L) , \\ \dfrac{\boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1)}{\lVert \boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) \rVert} & \text{altrimenti.} \end{cases} $$ {#eq:gpc-secant}
Nel terzo caso $0 < s_2 - s_1 < L$, quindi il denominatore non è $0$ perché la curva è semplice.

::: lemma lem:gpc-secant (L'applicazione secante è continua)
Per una curva piana chiusa semplice e regolare di classe $C^1$, l'applicazione $\boldsymbol{\psi}$ è continua su $\Delta$.
:::

::: proof
Per ogni $s_1, s_2 \in \mathbb{R}$ poniamo
$$ \mathbf{m}(s_1, s_2) = \int_0^1 \mathbf{T}\big(s_1 + u(s_2 - s_1)\big)\,du . $$
La funzione integranda è continua in $(s_1, s_2, u)$, quindi $\mathbf{m}$ è continua. Per il teorema fondamentale del calcolo $\boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) = (s_2 - s_1)\,\mathbf{m}(s_1, s_2)$, e $\mathbf{m}(s, s) = \mathbf{T}(s)$.

Su $\Delta$ privato dell'angolo $(0, L)$, il vettore $\mathbf{m}$ non è $\mathbf{0}$: fuori dalla diagonale perché la curva è semplice, e sulla diagonale perché $\mathbf{T}$ è un versore. Lì $\boldsymbol{\psi} = \mathbf{m}/\lVert \mathbf{m} \rVert$, che è continuo. Vicino all'angolo usiamo il periodo. Per $(s_1, s_2) \in \Delta$ vicino a $(0, L)$ ma diverso da $(0, L)$, $0 < s_1 + L - s_2$ è piccolo, e
$$ \boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) = -\big( \boldsymbol{\beta}(s_1 + L) - \boldsymbol{\beta}(s_2) \big) = -(s_1 + L - s_2)\,\mathbf{m}(s_2, s_1 + L) . $$
Quindi $\boldsymbol{\psi} = -\mathbf{m}(s_2, s_1 + L)/\lVert \mathbf{m}(s_2, s_1 + L) \rVert$ lì. Per $(s_1, s_2) \to (0, L)$ questo tende a $-\mathbf{m}(L, L)/1 = -\mathbf{T}(L) = -\mathbf{T}(0)$, il valore nell'angolo.
:::

::: proof (Dimostrazione del @thm:gpc-hopf)
La seconda coordinata $y$ di $\boldsymbol{\beta}$ raggiunge il suo minimo per un certo valore del parametro (@thm:extreme-value). Per la parte 3 del @thm:gpc-rotation-integer possiamo far iniziare la curva da lì, quindi $y(s) \ge y(0)$ per ogni $s$. Allora $y'(0) = 0$ e $\mathbf{T}(0) = \pm\mathbf{e}_1$. Se $\mathbf{T}(0) = -\mathbf{e}_1$, riflettiamo la curva rispetto all'asse $y$. Questo cambia il segno dell'indice (@exr:gpc-reflection-sign), ma la curva resta semplice e il punto più basso resta lo stesso. Quindi possiamo supporre $\mathbf{T}(0) = \mathbf{e}_1$.

Per il @lem:gpc-secant e il @thm:gpc-lifting, $\boldsymbol{\psi}$ ha una funzione angolo $\Psi$ su $\Delta$ con $\Psi(0, 0) = 0$. Sulla diagonale, $s \mapsto \Psi(s, s)$ è una funzione angolo di $\mathbf{T}$, quindi
$$ 2\pi n_{\boldsymbol{\beta}} = \Psi(L, L) - \Psi(0, 0) = \big( \Psi(0, L) - \Psi(0, 0) \big) + \big( \Psi(L, L) - \Psi(0, L) \big) . $$
Seguiamo gli altri due lati del triangolo, come nella @fig:gpc-secant.

Sul lato $s_1 = 0$, il vettore $\boldsymbol{\psi}(0, s_2)$ punta dal punto più basso $\boldsymbol{\beta}(0)$ a $\boldsymbol{\beta}(s_2)$, quindi la sua seconda coordinata è almeno $0$. Così $\sin\Psi(0, s_2) \ge 0$ per ogni $s_2$. La funzione continua $s_2 \mapsto \Psi(0, s_2)$ inizia in $0$ e non può passare per un valore con seno negativo. Quindi resta in $[0, \pi]$, per il teorema dei valori intermedi. Termina con un angolo di $\boldsymbol{\psi}(0, L) = -\mathbf{e}_1$, che è $\pi$. Quindi $\Psi(0, L) = \pi$.

Sul lato $s_2 = L$, il vettore $\boldsymbol{\psi}(s_1, L)$ punta da $\boldsymbol{\beta}(s_1)$ a $\boldsymbol{\beta}(L) = \boldsymbol{\beta}(0)$, il punto più basso, quindi la sua seconda coordinata è al più $0$. Così $s_1 \mapsto \Psi(s_1, L)$ inizia in $\pi$, resta in $[\pi, 2\pi]$, e termina con un angolo di $\boldsymbol{\psi}(L, L) = \mathbf{e}_1$, che è $2\pi$.

Insieme, $2\pi n_{\boldsymbol{\beta}} = \pi + \pi$, quindi $n_{\boldsymbol{\beta}} = 1$. Prima della riflessione, l'indice era $1$ o $-1$.
:::

::: figure fig:gpc-secant {fig=g3-gpc-secant width=1.0}
Dimostrazione di Hopf. A sinistra: una curva chiusa semplice che inizia nel suo punto più basso $\boldsymbol{\beta}(0)$, con le secanti da $\boldsymbol{\beta}(0)$, che puntano tutte verso il semipiano superiore. A destra: il triangolo $\Delta$. Sulla diagonale $\boldsymbol{\psi}$ è la tangente, sul lato sinistro il suo angolo cresce da $0$ a $\pi$, e sul lato superiore da $\pi$ a $2\pi$.
:::

Il segno dell'indice indica la direzione. Una curva chiusa semplice ha indice $1$ quando è percorsa in senso antiorario, con il suo interno a sinistra, come il bordo positivamente orientato di N2 (@thm:green-general). Non dimostriamo questo. Abbiamo usato solo che la curva è semplice e di classe $C^1$. In particolare la dimostrazione non usa il teorema di Jordan.

## Curve con angoli

Il bordo di un poligono o di una regione su una superficie ha spesso angoli. Il teorema si estende a queste curve, se si tiene conto della rotazione in ogni angolo.

Sia $\boldsymbol{\beta} : [0, L] \to \mathbb{R}^2$ una curva chiusa semplice, regolare e di classe $C^1$ su ogni pezzo $[s_{i-1}, s_i]$ di una partizione $0 = s_0 < s_1 < \dots < s_k = L$. Nell'angolo $\boldsymbol{\beta}(s_i)$ la curva arriva con il versore tangente $\mathbf{T}^-_i$, quella del pezzo precedente, e parte con $\mathbf{T}^+_i$, quella del pezzo successivo. In $s_k = L$ il pezzo successivo è il primo. Se $\mathbf{T}^+_i \ne -\mathbf{T}^-_i$, l'[angolo esterno]{.idx} nel punto è il numero $\varepsilon_i \in (-\pi, \pi)$ con $\mathbf{T}^+_i = \mathbf{e}(\alpha + \varepsilon_i)$ per un angolo $\alpha$ di $\mathbf{T}^-_i$. È positivo quando la curva lì gira a sinistra. Un angolo con $\mathbf{T}^+_i = -\mathbf{T}^-_i$ è una cuspide, dove la curva inverte la direzione. La @fig:gpc-piecewise mostra una curva con tre angoli.

::: theorem thm:gpc-hopf-piecewise (Rotazione delle tangenti per curve con angoli)
Sia $\boldsymbol{\beta}$ una curva chiusa semplice, regolare e di classe $C^1$ su ognuno dei suoi pezzi, senza cuspidi. Sia $\theta_i$ una funzione angolo di $\mathbf{T}$ sull'$i$-esimo pezzo e $\varepsilon_i$ l'angolo esterno alla sua fine. Allora
$$ \sum_{i=1}^{k} \big( \theta_i(s_i) - \theta_i(s_{i-1}) \big) + \sum_{i=1}^{k} \varepsilon_i = \pm 2\pi . $$ {#eq:gpc-hopf-piecewise}
Se i pezzi sono di classe $C^2$, la prima somma è $\int_0^L \kappa_s\,ds$.
:::

Il primo membro è un multiplo di $2\pi$ per lo stesso motivo di prima: segue la tangente da $\mathbf{T}(0)$ attraverso tutti i pezzi e gli angoli fino a tornare a $\mathbf{T}(0)$. La dimostrazione di Hopf funziona con una modifica. Sulla diagonale di $\Delta$ l'applicazione secante ha un salto in ogni angolo, quindi si sostituisce ogni angolo con l'arco di $S^1$ da $\mathbf{T}^-_i$ a $\mathbf{T}^+_i$ di angolo $\varepsilon_i$. Hopf tratta gli angoli in questo modo nel suo articolo [@hopf1935, Nr. 4]. Un'altra dimostrazione arrotonda ogni angolo con un piccolo arco e applica il @thm:gpc-hopf alla curva arrotondata (@exr:gpc-rounded-triangle).

::: example ex:gpc-polygon-angles (Gli angoli di un poligono)
Per un poligono convesso percorso in senso antiorario, i pezzi sono segmenti con $\theta_i$ costante, quindi la prima somma nell'@eq:gpc-hopf-piecewise è $0$, e la somma degli angoli esterni è $2\pi$. L'angolo esterno in un vertice è $\pi$ meno l'angolo interno $\alpha_i$. Quindi $k\pi - \sum \alpha_i = 2\pi$, e la somma degli angoli interni di un poligono convesso di $k$ lati è $(k - 2)\pi$. Per un triangolo questo dà $\pi$.
:::

::: figure fig:gpc-piecewise {fig=g3-gpc-piecewise width=0.7}
Un triangolo curvilineo delimitato da due archi di circonferenza e un segmento, percorso in senso antiorario. In ogni angolo le frecce mostrano $\mathbf{T}^-_i$ e $\mathbf{T}^+_i$, e l'arco segna l'angolo esterno $\varepsilon_i$. La rotazione della tangente lungo gli archi più i tre angoli esterni dà $2\pi$.
:::

La somma nell'@eq:gpc-hopf-piecewise torna nel Capitolo 9, per curve su una superficie, dove la rotazione della tangente è misurata dalla curvatura geodetica e compare un termine in più con la curvatura gaussiana.

::: check chk:gpc-turning-tangents
1. Quale passo della dimostrazione di Hopf non funziona per la figura a otto, che ha indice $0$?
2. Una curva chiusa semplice di classe $C^2$ ha $\kappa_s > 0$ ovunque. Dimostra che ha indice di rotazione $1$.
3. Trova gli angoli esterni di un quadrato percorso in senso orario, e verifica l'@eq:gpc-hopf-piecewise.
:::
