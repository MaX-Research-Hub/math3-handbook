---
title: La seconda barriera di Dahlquist
source: content/C1-numerical-analysis/12-stiffness/05-stf-second-barrier.md
source_hash: "be398b76"
translator: agent
reviewed_by: ""
---

Il metodo dei trapezi è un metodo lineare a più passi A-stabile di ordine 2, e BDF2 è un altro. La @fig:stf-bdf-regions suggerisce che i metodi BDF di ordine più alto perdono l'A-stabilità, e la @fig:stf-adams-regions mostra lo stesso per i metodi di Adams. Dahlquist dimostrò nel 1963 che non è un caso [@dahlquist1963]. Il risultato è la **seconda barriera di Dahlquist**.

::: theorem thm:stf-second-barrier (Seconda barriera di Dahlquist) {lean="none: the proof needs the order star argument or a map of the left half plane by a rational function, and it is long"}
Sia dato un metodo lineare a più passi consistente e A-stabile, e siano $\rho$ e $\sigma$ privi di radici comuni. Allora il suo ordine è al più 2. Se l'ordine è 2, la sua costante d'errore $C = C_3/\sigma(1)$ soddisfa
$$ C \le -\frac{1}{12} . $$ {#eq:stf-barrier-constant}
Il metodo dei trapezi ha ordine 2 e $C = -\frac{1}{12}$.
:::

Quindi tra i metodi A-stabili di ordine 2, il metodo dei trapezi ha la costante d'errore di modulo più piccolo; BDF2 ha $C = -\frac{1}{3}$. La dimostrazione segue l'idea di Dahlquist nella forma di Hairer e Wanner [@hairer1996, Sezione V.1]. Trasformiamo l'A-stabilità in una condizione di segno sulla funzione $\sigma/\rho$, portiamo questa funzione su un semipiano e confrontiamo due sviluppi all'infinito.

## La dimostrazione

::: proof
Sia $p \ge 1$ l'ordine e sia $q(\zeta) = \sigma(\zeta)/\rho(\zeta)$.

*Passo 1: una condizione di segno.* Poiché $0 \in \mathbb{C}^{-} \subseteq \mathcal{S}$, il metodo è zero-stabile, quindi $\rho$ non ha radici con $\lvert \zeta \rvert > 1$ e le sue radici sulla circonferenza goniometrica sono semplici. Sia $\lvert \zeta \rvert > 1$. Se $\sigma(\zeta) = 0$, allora $q(\zeta) = 0$. Altrimenti poni $z = \rho(\zeta)/\sigma(\zeta)$. Allora $\zeta$ è una radice di $\rho - z \sigma$ esterna al disco chiuso, quindi $z \notin \mathcal{S}$, e l'A-stabilità dà $\operatorname{Re} z > 0$. Quindi $\operatorname{Re} q(\zeta) = \operatorname{Re} z / \lvert z \rvert^{2} > 0$. Quindi $q$ è olomorfa per $\lvert \zeta \rvert > 1$, anche in $\infty$ con valore $\beta_k$, e $\operatorname{Re} q \ge 0$ lì.

*Passo 2: lo sviluppo in $\zeta = 1$.* Per il @thm:lmm-order-conditions con $y = e^{t}$, l'ordine $p$ significa $\rho(e^{h}) - h \sigma(e^{h}) = C_{p + 1} h^{p + 1} + O(h^{p + 2})$. Poni $h = \log \zeta$, che è $(\zeta - 1) + O((\zeta - 1)^{2})$ vicino a $\zeta = 1$:
$$ \rho(\zeta) - \log \zeta \, \sigma(\zeta) = C_{p + 1} (\zeta - 1)^{p + 1} + O((\zeta - 1)^{p + 2}) . $$
Dividi per $\rho(\zeta) \log \zeta = \rho'(1) (\zeta - 1)^{2} + O((\zeta - 1)^{3})$ e usa $\rho'(1) = \sigma(1) \ne 0$, che segue dalla consistenza e dalla zero-stabilità:
$$ q(\zeta) = \frac{1}{\log \zeta} - C (\zeta - 1)^{p - 1} + O((\zeta - 1)^{p}) . $$ {#eq:stf-q-expansion}
Sia $q$ sia $1/\log \zeta$ hanno un polo semplice in 1 con residuo 1, quindi la loro differenza è olomorfa vicino a 1 e l'@eq:stf-q-expansion vale in un intorno pieno di 1.

*Passo 3: il semipiano.* Poni $\zeta = (w + 1)/(w - 1)$, quindi $w = (\zeta + 1)/(\zeta - 1)$. Allora $\lvert \zeta \rvert > 1$ se e solo se $\lvert w + 1 \rvert > \lvert w - 1 \rvert$, cioè $\operatorname{Re} w > 0$. La circonferenza $\lvert \zeta \rvert = 1$ va sull'asse immaginario, $\zeta = 1$ va a $w = \infty$ e $\zeta = \infty$ va a $w = 1$. Sia $Q(w) = q((w + 1)/(w - 1))$. Per il Passo 1, $Q$ è olomorfa per $\operatorname{Re} w > 0$ con $\operatorname{Re} Q \ge 0$, e si estende in modo continuo all'asse immaginario tranne nei punti $w_j = i \eta_j$ che provengono dalle radici $\zeta_j \ne 1$ di $\rho$ sulla circonferenza. Vicino a $w = \infty$ si ha $\zeta - 1 = 2/(w - 1)$ e
$$ \log \zeta = \log \frac{1 + 1/w}{1 - 1/w} = 2 \Big( \frac{1}{w} + \frac{1}{3 w^{3}} + \dots \Big) , \qquad \frac{1}{\log \zeta} = \frac{w}{2} - \frac{1}{6 w} + O(w^{-3}) , $$
quindi l'@eq:stf-q-expansion diventa
$$ Q(w) = \frac{w}{2} - \frac{1}{6 w} - C \Big( \frac{2}{w - 1} \Big)^{p - 1} + O(w^{-p}) . $$ {#eq:stf-qw-expansion}

*Passo 4: i poli sull'asse.* Ciascun $\zeta_j$ è una radice semplice di $\rho$ e $\sigma(\zeta_j) \ne 0$, quindi $Q(w) = c_j/(w - w_j) + g_j(w)$ con $c_j \ne 0$ e $g_j$ olomorfa vicino a $w_j$. Per $w = w_j + \varepsilon e^{i \phi}$ con $\lvert \phi \rvert < \pi/2$ ed $\varepsilon$ piccolo, $\operatorname{Re} Q(w) \ge 0$ dà $\operatorname{Re} (c_j e^{-i \phi}) \ge -O(\varepsilon)$. Al limite $\varepsilon \to 0$ si ha $\operatorname{Re} (c_j e^{-i \phi}) \ge 0$ per ogni $\lvert \phi \rvert < \pi/2$, il che impone $c_j > 0$.

*Passo 5: una funzione con parte reale non negativa.* Sia
$$ k(w) = Q(w) - \frac{w}{2} - \sum_j \frac{c_j}{w - w_j} . $$
È olomorfa su $\operatorname{Re} w > 0$ e continua su $\operatorname{Re} w \ge 0$, poiché i poli sono rimossi. Sull'asse immaginario $w/2$ e ogni $c_j/(w - w_j)$ sono immaginari, quindi $\operatorname{Re} k(i y) = \operatorname{Re} Q(i y) \ge 0$. Supponi ora $p \ge 2$. Allora $k(w) \to 0$ per $\lvert w \rvert \to \infty$ per l'@eq:stf-qw-expansion. La parte reale di $k$ è una [[harmonic-function|funzione armonica]]. Sul semidisco $\lvert w \rvert < r$, $\operatorname{Re} w > 0$ non scende sotto il suo minimo sul bordo, che tende a un numero $\ge 0$ per $r \to \infty$. Quindi $\operatorname{Re} k \ge 0$ su tutto il semipiano.

*Passo 6: il confronto.* Per $x \to \infty$ reale, $Q(x)$ è reale e con $S = \sum_j c_j \ge 0$,
$$ \operatorname{Re} \frac{c_j}{x - i \eta_j} = \frac{c_j x}{x^{2} + \eta_j^{2}} = \frac{c_j}{x} + O(x^{-3}) . $$
Quindi l'@eq:stf-qw-expansion dà
$$ x \, \operatorname{Re} k(x) \to \begin{cases} -\frac{1}{6} - S & \text{se } p \ge 3 , \\ -\frac{1}{6} - 2 C - S & \text{se } p = 2 . \end{cases} $$
Per $p \ge 3$ il limite è negativo, in contraddizione con il Passo 5. Quindi $p \le 2$. Per $p = 2$ il limite deve essere $\ge 0$, quindi $C \le -\frac{1}{12} - \frac{1}{2} S \le -\frac{1}{12}$.

Per il metodo dei trapezi $\rho(\zeta) = \zeta - 1$ e $\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$, quindi $C_3 = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{2} = -\frac{1}{12}$ per l'@eq:lmm-constants e $\sigma(1) = 1$.
:::

La @fig:stf-barrier-proof mostra il cambio di variabili del Passo 3. L'esterno del disco unitario, dove il Passo 1 dà la condizione di segno, diventa il semipiano destro, e le circonferenze $\lvert \zeta \rvert = r$ diventano circonferenze intorno al punto $w = 1$, immagine di $\zeta = \infty$.

::: figure fig:stf-barrier-proof {fig=c1-stf-barrier-proof width=0.95}
L'applicazione $w = (\zeta + 1)/(\zeta - 1)$. (a) Il piano $\zeta$ con la circonferenza goniometrica e le circonferenze $\lvert \zeta \rvert = 1.5$, $2$ e $3$; l'esterno del disco è ombreggiato. (b) Il piano $w$: la circonferenza goniometrica va sull'asse immaginario, l'esterno del disco va in $\operatorname{Re} w > 0$, e $\lvert \zeta \rvert = r$ va nella circonferenza di centro $(r^{2} + 1)/(r^{2} - 1)$ e raggio $2 r/(r^{2} - 1)$. I punti da A a E sono $\zeta = -1$, $i$, $-i$, $2$ e $-2$.
:::

Per il metodo dei trapezi $q(\zeta) = (\zeta + 1)/(2 (\zeta - 1)) = w/2$, quindi $Q(w) = w/2$ esattamente e $k = 0$: è il caso limite della dimostrazione. La dimostrazione mostra anche quando vale l'uguaglianza nell'@eq:stf-barrier-constant: allora $S = 0$, quindi $\rho$ non ha radici sulla circonferenza goniometrica diverse da 1.

## Stelle d'ordine

G. Wanner, E. Hairer e S. P. Nørsett nel 1978 trovarono uno strumento geometrico che dà queste barriere in poche righe [@wanner1978]. Per un metodo di Runge-Kutta con funzione di stabilità $R$, la **stella d'ordine** è l'insieme
$$ A_{+} = \{ z \in \mathbb{C} : \lvert R(z) \rvert > \lvert e^{z} \rvert \} , $$ {#eq:stf-order-star}
insieme a $A_{-} = \{ \lvert R(z) \rvert < \lvert e^{z} \rvert \}$. Confronta il metodo con la soluzione esatta dell'equazione di prova e non con il numero 1. Tre fatti lo rendono utile.

1. Vicino a 0, $R(z) e^{-z} = 1 + K z^{p + 1} + O(z^{p + 2})$ con $K \ne 0$ quando $p$ è l'ordine esatto. Quindi $\lvert R e^{-z} \rvert > 1$ su $p + 1$ settori di apertura $\pi/(p + 1)$ in 0, che si alternano a $p + 1$ settori di $A_{-}$: la stella ha $2 (p + 1)$ bracci.
2. Ciascuna componente connessa e limitata di $A_{+}$ contiene un polo di $R$. Se una componente limitata $F$ non avesse poli, allora $g = R e^{-z}$ sarebbe olomorfa sulla chiusura di $F$, con $\lvert g \rvert = 1$ sul bordo e $\lvert g \rvert > 1$ all'interno, in contraddizione con il principio del modulo massimo. Allo stesso modo, ciascuna componente limitata di $A_{-}$ contiene uno zero di $R$.
3. Sull'asse immaginario $\lvert e^{z} \rvert = 1$. Per la @prop:stf-maximum-principle, il metodo è A-stabile se e solo se $R$ non ha poli in $\mathbb{C}^{-}$ e $A_{+}$ non incontra l'asse immaginario.

La @fig:stf-order-star mostra due stelle d'ordine. Per il metodo dei trapezi di ordine 2 sei bracci si incontrano in 0. L'asse immaginario fa parte del bordo, e l'unica componente limitata di $A_{+}$, a destra, contiene il polo $z = 2$. RK4 ha ordine 4 e dieci bracci. La sua $R$ è un polinomio senza poli, quindi per il fatto 2 ogni componente di $A_{+}$ è illimitata, e $A_{+}$ attraversa l'asse immaginario dove $\lvert y \rvert > 2 \sqrt{2}$.

::: figure fig:stf-order-star {fig=c1-stf-order-star width=0.95}
Stelle d'ordine, con $A_{+} = \{ \lvert R(z) \rvert > \lvert e^{z} \rvert \}$ ombreggiato. (a) Il metodo dei trapezi: 6 bracci si incontrano in 0, $A_{+}$ non attraversa mai l'asse immaginario e la sua parte limitata a destra contiene il polo $z = 2$. (b) RK4: 10 bracci, e $A_{+}$ attraversa l'asse immaginario per $\lvert \operatorname{Im} z \rvert > 2 \sqrt{2}$, quindi RK4 non è A-stabile.
:::

Quando il metodo è A-stabile, i bracci di $A_{+}$ che entrano nel semipiano destro non possono attraversare l'asse immaginario. Wanner, Hairer e Nørsett dimostrarono che questi bracci stanno in componenti limitate, ciascuna con un polo. Confrontando il numero dei bracci con quello dei poli dimostrarono che una funzione razionale A-stabile $R$ con denominatore di grado $j$ ha ordine $p \le 2 j$. Decisero anche quali approssimazioni di Padé di $e^{z}$ sono A-stabili [@wanner1978]. Per un metodo a più passi le radici di $\rho - z \sigma$ formano una funzione algebrica di $z$ con $k$ rami, e la stella d'ordine sta sulla sua superficie di Riemann. Lo stesso conteggio dà allora di nuovo la seconda barriera [@wanner1978; @hairer1996, Sezione V.4].

::: check chk:stf-second-barrier
1. Calcola la costante d'errore di BDF2 a partire da $\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3}$ e $\sigma(\zeta) = \frac{2}{3} \zeta^{2}$, e confrontala con l'@eq:stf-barrier-constant.
2. Trova le immagini di $\zeta = 3$ e $\zeta = e^{i \pi/3}$ con $w = (\zeta + 1)/(\zeta - 1)$.
3. Quanti bracci ha la stella d'ordine del metodo di Eulero implicito, e dove sta il polo di $R$?
:::
