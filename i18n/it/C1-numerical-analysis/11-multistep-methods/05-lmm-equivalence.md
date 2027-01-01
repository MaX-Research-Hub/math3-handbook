---
title: Teorema di equivalenza di Dahlquist
source: content/C1-numerical-analysis/11-multistep-methods/05-lmm-equivalence.md
source_hash: "80f56f54"
translator: agent
reviewed_by: ""
---

Ora abbiamo due condizioni su un metodo: la consistenza, che rende piccolo l'errore locale, e la zero-stabilità, che impedisce alla ricorrenza di amplificare gli errori. In questa sezione dimostriamo che insieme sono esattamente ciò che serve per la convergenza.

## Convergenza di un metodo a più passi

Un metodo a più passi richiede valori iniziali $y_0, \dots, y_{k - 1}$, che si ottengono da un altro metodo. Quindi la convergenza deve ammettere errori in tali valori che tendono a zero per $h \to 0$. Usiamo la norma del massimo $\lvert \cdot \rvert$ su $\mathbb{R}^{d}$ e prendiamo $h$ abbastanza piccolo perché l'equazione di un metodo implicito ammetta un'unica soluzione, $h \lvert \beta_k \rvert L < 1$.

::: definition def:lmm-convergent (Metodo a più passi convergente)
Il metodo @eq:lmm-method è [[convergent-method|convergente]] se, per ogni problema di Cauchy @eq:osm-ivp su $[t_0, T]$ la cui $f$ è continua e soddisfa una condizione di Lipschitz in $y$, e per tutti i valori iniziali con
$$ \max_{0 \le j < k} \lvert y(t_j) - y_j \rvert \to 0 \qquad (h \to 0) , $$
i valori calcolati soddisfano $\max_{t_n \le T} \lvert y(t_n) - y_n \rvert \to 0$ per $h \to 0$.
:::

::: lean def:lmm-convergent
:::

Il teorema seguente è il **teorema di equivalenza di Dahlquist** [@dahlquist1956]. La @fig:lmm-equivalence mostra lo schema della sua dimostrazione.

::: theorem thm:lmm-equivalence (Teorema di equivalenza di Dahlquist) {lean="none: the proof is long: it needs the bounded powers of the companion matrix and a discrete Gronwall bound"}
Un metodo lineare a più passi è convergente se e solo se è consistente e zero-stabile.
:::

::: figure fig:lmm-equivalence {fig=c1-lmm-equivalence width=0.85}
Struttura della dimostrazione del @thm:lmm-equivalence. Le frecce piene formano la parte di sufficienza. Il metodo diventa un'applicazione di un passo su $k$ valori, la matrice compagna ha norma al più 1 in una norma opportuna, e il lemma di Grönwall discreto somma gli errori locali. Le frecce tratteggiate formano le parti di necessità, ciascuna dimostrata su una singola equazione semplice.
:::

## Dimostrazione della necessità

Supponi che il metodo sia convergente. Possiamo prendere $t_0 = 0$ e $T = 1$.

*Zero-stabilità.* Supponi che $\rho$ abbia una radice $\zeta$ con $\lvert \zeta \rvert > 1$, oppure una radice multipla con $\lvert \zeta \rvert = 1$. Poni $x_n = \zeta^{n}$ nel primo caso e $x_n = n \zeta^{n}$ nel secondo. Per il @thm:lmm-difference-equation, $\sum_j \alpha_j x_{n + j} = 0$. Considera il problema $y' = 0$, $y(0) = 0$ in $\mathbb{R}^{2}$, con soluzione $y = 0$. Identifica $\mathbb{R}^{2}$ con $\mathbb{C}$. Il metodo ha coefficienti reali e $f = 0$, quindi agisce sui numeri complessi come sui vettori di $\mathbb{R}^{2}$, e $y_n = \sqrt{h} \, x_n$ è la successione che calcola a partire dai valori iniziali $y_j = \sqrt{h} \, x_j$, $j < k$. Questi tendono a 0 per $h \to 0$. Poni $h = 1/N$. In $t_N = 1$ si ha $\lvert y_N \rvert = \lvert \zeta \rvert^{N} / \sqrt{N}$ nel primo caso e $\lvert y_N \rvert = \sqrt{N}$ nel secondo, e in entrambi i casi tendono all'infinito. Questo contraddice la convergenza. Quindi il metodo è zero-stabile.

*Consistenza.* Prendi $y' = 0$, $y(0) = 1$ e i valori iniziali esatti $y_j = 1$. Allora il metodo dà $y_k = -\sum_{j < k} \alpha_j = 1 - \rho(1)$ per ogni $h$. Poiché $y_k \to 1$ per $h \to 0$, si ha $\rho(1) = 0$. Ora prendi $y' = 1$, $y(0) = 0$, con soluzione $y = t$. Per la prima parte 1 è una radice semplice di $\rho$, quindi $\rho'(1) \ne 0$. Sia $K = \sigma(1)/\rho'(1)$ e $y_n = n h K$. Allora
$$ \sum_j \alpha_j (n + j) h K = h K \big( n \rho(1) + \rho'(1) \big) = h \sigma(1) = h \sum_j \beta_j \cdot 1 , $$
quindi questi $y_n$ sono i valori che il metodo calcola a partire dai valori iniziali $y_j = jhK$, che tendono a 0. In $t_N = 1$ il metodo dà $y_N = K$, e la convergenza impone $K = 1$, cioè $\rho'(1) = \sigma(1)$. $\square$

## Dimostrazione della sufficienza

Supponi che il metodo sia consistente e zero-stabile, e che $f$ soddisfi la condizione di Lipschitz con costante $L$. Poni $e_n = y(t_n) - y_n$. La soluzione soddisfa il metodo a meno di $\tau_{n + k}$, mentre i valori calcolati lo soddisfano esattamente. La differenza è
$$ \sum_{j = 0}^{k} \alpha_j e_{n + j} = h \sum_{j = 0}^{k} \beta_j \delta_{n + j} + \tau_{n + k} , \qquad \delta_m = f(t_m, y(t_m)) - f(t_m, y_m) , $$ {#eq:lmm-error-equation}
con $\lvert \delta_m \rvert \le L \lvert e_m \rvert$. Questa è un'equazione alle differenze lineare per gli errori, con secondo membro piccolo. Mettiamo in colonna $k$ errori, $E_n = (e_n, \dots, e_{n + k - 1})$, un vettore di $k$ blocchi in $\mathbb{C}^{d}$. Poiché $\alpha_k = 1$, l'@eq:lmm-error-equation dice
$$ E_{n + 1} = \mathcal{A} E_n + (0, \dots, 0, \psi_n) , \qquad \psi_n = h \sum_{j = 0}^{k} \beta_j \delta_{n + j} + \tau_{n + k} , $$
dove $\mathcal{A}$ applica la matrice @eq:lmm-companion ai blocchi: il blocco $i$ di $\mathcal{A} E$ è $\sum_l A_{il} E_l$. In questa forma il metodo a più passi è un metodo a un passo su $k$ valori, come nel Capitolo 10.

Per il @lem:lmm-companion-norm esiste una matrice $S$ tale che $B = S^{-1} A S$ e $\lVert B \rVert_\infty \le 1$. Per $E$ con blocchi $E_1, \dots, E_k$, poni $W_i = \sum_l (S^{-1})_{il} E_l$ e $\lVert E \rVert = \max_i \lvert W_i \rvert$. Questa è una norma, e i blocchi di $\mathcal{A} E$ trasformano i blocchi $W_i$ in $\sum_l B_{il} W_l$. Quindi
$$ \lVert \mathcal{A} E \rVert = \max_i \Big\lvert \sum_l B_{il} W_l \Big\rvert \le \max_i \sum_l \lvert B_{il} \rvert \, \lVert E \rVert \le \lVert E \rVert . $$
La norma è equivalente a $\max_i \lvert E_i \rvert$: esistono $c_1, c_2 > 0$, che dipendono solo da $S$, tali che $c_1 \max_i \lvert E_i \rvert \le \lVert E \rVert \le c_2 \max_i \lvert E_i \rvert$.

Poni $a_n = \lVert E_n \rVert$ e $b = \max_j \lvert \beta_j \rvert$. Allora $a_{n + 1} \le a_n + c_2 \lvert \psi_n \rvert$. Gli errori $e_n, \dots, e_{n + k - 1}$ sono blocchi di $E_n$, e $e_{n + k}$ è un blocco di $E_{n + 1}$, quindi
$$ \lvert \psi_n \rvert \le h b L \big( k a_n + a_{n + 1} \big)/c_1 + \lvert \tau_{n + k} \rvert . $$
Con $\Lambda_0 = c_2 b L k / c_1$ ottieni $(1 - h \Lambda_0) a_{n + 1} \le (1 + h \Lambda_0) a_n + c_2 \lvert \tau_{n + k} \rvert$. Se $h \Lambda_0 \le \frac{1}{2}$, allora $(1 + h \Lambda_0)/(1 - h \Lambda_0) \le 1 + 4 h \Lambda_0$ e $1/(1 - h \Lambda_0) \le 2$, quindi
$$ a_{n + 1} \le (1 + h \Lambda) a_n + 2 c_2 \max_m \lvert \tau_m \rvert , \qquad \Lambda = 4 \Lambda_0 . $$
Il lemma di Grönwall discreto @eq:osm-gronwall dà, per $t_n \le T$,
$$ \lvert e_n \rvert \le \frac{a_n}{c_1} \le \frac{c_2}{c_1} e^{\Lambda (T - t_0)} \max_{j < k} \lvert e_j \rvert + \frac{2 c_2}{c_1 \Lambda} \big( e^{\Lambda (T - t_0)} - 1 \big) \max_m \frac{\lvert \tau_m \rvert}{h} . $$ {#eq:lmm-global-bound}
Il primo termine tende a 0 per l'ipotesi sui valori iniziali. Per la @prop:lmm-consistency, $\lvert \tau_m \rvert / h \le c \, \omega(kh) \to 0$. Quindi il metodo converge. $\square$

## L'ordine di convergenza

La stima @eq:lmm-global-bound dà qualcosa di più della convergenza. Se gli errori locali sono $O(h^{p + 1})$, la loro somma su $(T - t_0)/h$ passi è $O(h^{p})$.

::: theorem thm:lmm-order-convergence (Ordine di convergenza) {lean="none: the proof is long: it needs the bounded powers of the companion matrix and a discrete Gronwall bound"}
Sia il metodo @eq:lmm-method zero-stabile e di ordine $p \ge 1$, sia la soluzione $y$ in $C^{p + 1}[t_0, T]$, e siano i valori iniziali tali che $\max_{j < k} \lvert y(t_j) - y_j \rvert \le C_0 h^{p}$. Allora esistono $C$ e $h_0 > 0$ tali che
$$ \max_{t_n \le T} \lvert y(t_n) - y_n \rvert \le C h^{p} \qquad (0 < h \le h_0) . $$
:::

::: proof
Sviluppa $y(t_n + jh)$ all'ordine $p$ e $y'(t_n + jh)$ all'ordine $p - 1$ con il resto della formula di Taylor. Poiché $C_0 = \dots = C_p = 0$, tutti i termini prima dei resti si cancellano, e $\lvert \tau_m \rvert \le C' h^{p + 1}$ con $C'$ multiplo di $\max \lvert y^{(p + 1)} \rvert$. Sostituisci questo e $\max_j \lvert e_j \rvert \le C_0 h^{p}$ nell'@eq:lmm-global-bound.
:::

Quindi l'errore globale di un metodo zero-stabile di ordine $p$ è $O(h^{p})$, come per i metodi a un passo (@thm:osm-convergence), e le pendenze misurate nella @fig:lmm-adams-errors sono spiegate. Il fattore $c_2/c_1$ è il numero di condizionamento di $S$. È grande quando le potenze di $A$ sono grandi, come per BDF6 nella @fig:lmm-companion-powers, e allora gli errori iniziali e gli errori locali possono essere amplificati prima di assestarsi.

::: pitfall pit:lmm-start-errors
Il teorema richiede errori iniziali $O(h^{p})$. Un metodo di ordine $p$ avviato con valori di accuratezza inferiore converge, ma solo con l'ordine dell'avvio. Nella @fig:lmm-adams-errors i valori iniziali provengono dal metodo classico di Runge-Kutta con lo stesso passo, che è accurato abbastanza per $p \le 4$.
:::

::: check chk:lmm-equivalence
1. Perché la dimostrazione della necessità della zero-stabilità usa $\sqrt{h} \, x_n$ e non $x_n$ come valori iniziali?
2. Nella dimostrazione della sufficienza, dove si usa la zero-stabilità e dove si usa la consistenza?
3. Un metodo zero-stabile di ordine 3 ha errore globale $8 \cdot 10^{-6}$ con $h = 0.02$. Stima l'errore con $h = 0.01$.
:::
