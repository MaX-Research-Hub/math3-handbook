---
title: Soluzioni
source: content/C1-numerical-analysis/10-one-step-methods/solutions.md
source_hash: "c8e302cd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:osm-ivp
1. Con $y_1 = u$, $y_2 = u'$, $y_3 = u''$: $y_1' = y_2$, $y_2' = y_3$, $y_3' = -y_1 y_3$, e $y(0) = (0, 0, 1)$.
2. $f(y) = (y_2, -\sin y_1)$, e $\lvert \sin y_1 - \sin z_1 \rvert \le \lvert y_1 - z_1 \rvert$, quindi $\lvert f(y) - f(z) \rvert_\infty \le \lvert y - z \rvert_\infty$, e $L = 1$.
3. Per l'@eq:osm-growth al più $e^{10} \cdot 10^{-8} \approx 2.2 \cdot 10^{-4}$.
:::

::: answer chk:osm-one-step
1. $\Phi(t, y; h) = f(t + \frac{1}{2} h, y + \frac{1}{2} h f(t, y))$ tende a $f(t, y)$ per $h \to 0$, perché $f$ è continua.
2. L'errore è circa $C h^{3}$, quindi diminuisce del fattore 8 fino a circa $1.25 \cdot 10^{-5}$.
3. Per il @lem:osm-discrete-gronwall con $h \Lambda = 0.01$: $a_{100} \le 10^{-6} (e - 1)/0.01 \approx 1.7 \cdot 10^{-4}$.
:::

::: answer chk:osm-taylor
1. $f^{[1]} = f_t + f_y f = 1 - (t - y) = 1 + y - t$, quindi $y_{n + 1} = y_n + h (t_n - y_n) + \frac{1}{2} h^{2} (1 + y_n - t_n)$.
2. Per $f = y$ ogni $f^{[k]}$ vale $y$, quindi $\Phi = (1 + \frac{1}{2} h + \dots + h^{p - 1}/p!) \, y$, e $y_{n + 1} = y_n + h \Phi$ dà la tesi.
3. $3 a_3 = 2 a_0 a_2 + a_1^{2} = 2 a_0^{4} + a_0^{4}$, quindi $a_3 = a_0^{4}$, e $f^{[2]}/3! = 6 y^{4}/6 = y^{4}$.
:::

::: answer chk:osm-runge-kutta
1. $c = (0, \frac{1}{2})$, $a_{21} = \frac{1}{2}$, $b = (0, 1)$: $\sum b_i = 1$ e $\sum b_i c_i = \frac{1}{2}$.
2. No. È il metodo di Eulero, poiché $k_2$ ha peso 0, e $\sum b_i c_i = 0 \ne \frac{1}{2}$.
3. $\log_2 (4.1 \cdot 10^{-6} / 2.6 \cdot 10^{-7}) = \log_2 15.8 \approx 3.98$, quindi ordine 4.
:::

::: answer chk:osm-step-control
1. Per l'@eq:osm-half-steps con $p = 4$: circa $3 \cdot 10^{-8} / 15 = 2 \cdot 10^{-9}$.
2. Viene respinto, poiché $\mathrm{err} > 1$. Allora $0.9 \cdot 32^{-1/5} = 0.9 \cdot 0.5 = 0.45$, che sta tra $0.2$ e $5$, quindi $h_{\mathrm{new}} = 0.45 h$.
3. Il valore dell'ultimo stadio è il nuovo $y_{n + 1}$, quindi $k_7$ è il $k_1$ del passo successivo, e un passo accettato richiede solo 6 nuove valutazioni.
:::

::: answer chk:osm-implicit
1. Eulero implicito: $y_1 = 1 - 0.5 y_1$, quindi $y_1 = \frac{2}{3} = 0.667$. Metodo dei trapezi: $y_1 = 1 - 0.25 (1 + y_1)$, quindi $y_1 = 0.75/1.25 = 0.6$. La soluzione vale $e^{-0.5} = 0.607$, quindi gli errori sono $0.060$ e $0.0065$.
2. L'iterazione $z \mapsto y_n - 1000 h z$ converge esattamente quando $1000 h < 1$, cioè $h < 10^{-3}$.
3. $G(z) = (I - hA) z - y_n$ è affine. Il metodo di Newton sostituisce $G$ con la sua linearizzazione, che qui coincide con $G$ stesso, quindi $z^{(1)} = (I - hA)^{-1} y_n$ è la soluzione esatta.
:::

::: answer chk:osm-long-time
1. $(1 + 10^{-4})^{1000} = e^{0.09995} \approx 1.105$, un aumento di circa il $10.5$ per cento.
2. $R(z) = 1/(1 - z)$ e $\lvert R(-ih) \rvert = 1/\sqrt{1 + h^{2}} < 1$, quindi l'energia decade.
3. $p_1 = -h$ e $q_1 = 1 - h^{2}$, quindi $p_1^{2} + q_1^{2} = 1 - h^{2} + h^{4} \ne 1$ per $0 < h < 1$.
:::

## Esercizi

::: solution exr:osm-by-hand
1. $y_1 = 1 + 0.5 (0 - 1) = 0.5$ e $y_2 = 0.5 + 0.5 (0.5 - 0.5) = 0.5$. La soluzione vale $y(1) = 2/e = 0.7358$, quindi l'errore è $0.236$.
2. $k_1 = f(0, 1) = -1$, $k_2 = f(0.5, 0.5) = 0$, $k_3 = f(0.5, 1) = -0.5$ e $k_4 = f(1, 0.5) = 0.5$. Quindi $y_1 = 1 + (-1 + 0 - 1 + 0.5)/6 = 0.75$, con errore $0.0142$, circa 17 volte più piccolo di quello di Eulero, a fronte del doppio delle valutazioni.
:::

::: solution exr:osm-heun-tableau
1. $c = (0, 1)$, $a_{21} = 1$, $b = (\frac{1}{2}, \frac{1}{2})$. Allora $\sum b_i = 1$ e $\sum b_i c_i = \frac{1}{2}$. La condizione $\sum b_i c_i^{2} = \frac{1}{3}$ non è soddisfatta, poiché la somma vale $\frac{1}{2}$; inoltre $\sum b_i a_{ij} c_j = 0 \ne \frac{1}{6}$.
2. Sia $k_2(y) = f(t + h, y + h f(t, y))$. Allora $\lvert k_2(y) - k_2(z) \rvert \le L (\lvert y - z \rvert + h L \lvert y - z \rvert)$. Quindi $\lvert \Phi(y) - \Phi(z) \rvert \le \frac{1}{2} (L + L + h L^{2}) \lvert y - z \rvert = L (1 + \frac{1}{2} h L) \lvert y - z \rvert$.
:::

::: solution exr:osm-midpoint-lte
1. Un passo dà $y_{n + 1} = (1 + h\lambda + \frac{1}{2} h^{2} \lambda^{2}) \, y_n$, quindi $\tau_{n + 1} = (e^{h\lambda} - 1 - h\lambda - \frac{1}{2} h^{2} \lambda^{2}) \, y(t_n) = (\frac{1}{6} h^{3} \lambda^{3} + O(h^{4})) \, y(t_n)$.
2. Il passo aggiunge $h \cdot 3 (\frac{1}{2} h)^{2} = \frac{3}{4} h^{3}$, mentre la soluzione aggiunge $h^{3}$, quindi $\tau_{n + 1} = \frac{1}{4} h^{3}$.

Entrambi gli errori sono $O(h^{3})$ e non $O(h^{4})$, come richiede l'ordine esattamente 2.
:::

::: solution exr:osm-pendulum-system
Con $y_1 = u$ e $y_2 = u'$: $y_1' = y_2$, $y_2' = -\sin y_1$, $y(0) = (1, 0)$. La costante di Lipschitz è quella della domanda 2 in fondo alla @sec:osm-ivp. Lungo una soluzione, $E' = y_2 y_2' + \sin y_1 \, y_1' = -y_2 \sin y_1 + y_2 \sin y_1 = 0$.
:::

::: solution exr:osm-two-stage-order
$\sum b_i = 1$ e $\sum b_i c_i = \frac{3}{4} \cdot \frac{2}{3} = \frac{1}{2}$, quindi l'ordine è almeno 2. Tra le condizioni di ordine 3, $\sum b_i c_i^{2} = \frac{3}{4} \cdot \frac{4}{9} = \frac{1}{3}$ è soddisfatta, ma $\sum b_i a_{ij} c_j = b_2 a_{21} c_1 = 0$ non lo è. Quindi l'ordine è 2. Su $y' = y$ si ha $k_1 = y_n$, $k_2 = (1 + \frac{2}{3} h) y_n$ e $y_{n + 1} = (1 + h + \frac{1}{2} h^{2}) y_n$, che omette il termine $\frac{1}{6} h^{3}$ di $e^{h}$.
:::

::: solution exr:osm-two-stage-family
Con $c_2 = a_{21} = \alpha$, le condizioni sono $b_1 + b_2 = 1$ e $b_2 \alpha = \frac{1}{2}$. Quindi $\alpha \ne 0$, $b_2 = 1/(2\alpha)$ e $b_1 = 1 - 1/(2\alpha)$. Per $\alpha = 1$ si ottiene il metodo di Heun, e per $\alpha = \frac{1}{2}$ il metodo del punto medio. Nessun membro ha ordine 3, perché $\sum b_i a_{ij} c_j = b_2 a_{21} c_1 = 0$ poiché $c_1 = 0$.
:::

::: solution exr:osm-taylor-two
1. $f^{[1]} = f_t + f_y f = 1 + 2 y (t + y^{2})$, quindi $y_{n + 1} = y_n + h (t_n + y_n^{2}) + \frac{1}{2} h^{2} \big( 1 + 2 y_n (t_n + y_n^{2}) \big)$.
2. Da $(0, 0)$: $y_1 = 0 + 0 + 0.005 \cdot 1 = 0.005$.
3. $y(0.1) = 0.005 + 5 \cdot 10^{-7} + \dots$, quindi l'errore locale è circa $5 \cdot 10^{-7}$, molto meno di $h^{3} = 10^{-3}$. La stima contiene il fattore $y'''(\xi)/6$, e qui $y''' = 2 y'^{2} + 2 y y''$ vale $0$ in $t = 0$ ed è piccolo su $[0, 0.1]$.
:::

::: solution exr:osm-implicit-newton
1. $z = 1 - 0.1 z^{2}$, quindi $0.1 z^{2} + z - 1 = 0$ e $z = (\sqrt{1.4} - 1)/0.2 = 0.9160798$.
2. Con $G(z) = z - 1 + 0.1 z^{2}$ e $G'(z) = 1 + 0.2 z$: $z^{(1)} = 1 - 0.1/1.2 = 0.9166667$, e $G(z^{(1)}) = 6.94 \cdot 10^{-4}$, quindi $z^{(2)} = 0.9166667 - 6.94 \cdot 10^{-4}/1.18333 = 0.9160798$. L'errore scende da $5.9 \cdot 10^{-4}$ a meno di $10^{-7}$, con velocità quadratica. La soluzione vale $y(0.1) = 0.9090909$, quindi l'errore locale del metodo, $7.0 \cdot 10^{-3}$, è molto maggiore dell'errore dell'iterata di Newton.
3. $\Phi(y) = f(t + h, y + h \Phi(y))$, quindi $\lvert \Phi(y) - \Phi(z) \rvert \le L \lvert y - z \rvert + h L \lvert \Phi(y) - \Phi(z) \rvert$, e $\lvert \Phi(y) - \Phi(z) \rvert \le L \lvert y - z \rvert / (1 - hL)$.
:::

::: solution exr:osm-discrete-gronwall
Per induzione. Per $n = 0$ la tesi è $a_0 \le a_0$. Se vale per $n$, allora con $1 + h_n \Lambda \le e^{h_n \Lambda}$
$$ a_{n + 1} \le e^{h_n \Lambda} e^{\Lambda (t_n - t_0)} \Big( a_0 + \sum_{j < n} \delta_j \Big) + \delta_n \le e^{\Lambda (t_{n + 1} - t_0)} \Big( a_0 + \sum_{j \le n} \delta_j \Big) , $$
poiché $e^{\Lambda (t_{n + 1} - t_0)} \ge 1$. Per passo fisso e $\delta_j = C h^{p + 1}$ la somma è $n C h^{p + 1} = (t_n - t_0) C h^{p}$, quindi $a_n \le e^{\Lambda (t_n - t_0)} (a_0 + (t_n - t_0) C h^{p})$. Si tratta dello stesso ordine $h^{p}$. La costante è un po' peggiore rispetto all'@eq:osm-gronwall, poiché $(e^{x} - 1)/x \le e^{x}$.
:::

::: solution exr:osm-half-steps
Poni $C = C(t_n)$. Un passo dà $y(t_n + h) - y_h = C h^{p + 1} + O(h^{p + 2})$. Due mezzi passi producono due errori locali $C (h/2)^{p + 1} + O(h^{p + 2})$. Il primo viene trasportato attraverso il secondo mezzo passo, che lo modifica di un fattore $1 + O(h)$, e $C(t_n + h/2) = C + O(h)$. Quindi $y(t_n + h) - w = 2 C (h/2)^{p + 1} + O(h^{p + 2})$. Sottraendo: $w - y_h = C h^{p + 1} (1 - 2^{-p}) + O(h^{p + 2})$. Quindi $y(t_n + h) - w = 2^{-p} C h^{p + 1} + O(h^{p + 2}) = (w - y_h)/(2^{p} - 1) + O(h^{p + 2})$, che è l'@eq:osm-half-steps, e mostra inoltre che $w + (w - y_h)/(2^{p} - 1)$ ha errore locale $O(h^{p + 2})$.
:::

::: solution exr:osm-arenstorf-work
Un'esecuzione del pacchetto su un server Linux ha prodotto questi numeri.

1. RK4 con $20{,}000$ passi ($80{,}000$ valutazioni) chiude l'orbita solo fino a $0.46$, e con $40{,}000$ passi ($160{,}000$ valutazioni) fino a $0.023$. Il rapporto $20$ è vicino a $2^{4} = 16$. Per ottenere $10^{-6}$ l'errore deve diminuire di un altro fattore $23{,}000 \approx 12.3^{4}$, quindi servono circa $490{,}000$ passi, cioè $2 \cdot 10^{6}$ valutazioni.
2. `DoPri` con $\mathrm{tol} = 10^{-8}$ richiede $2{,}113$ valutazioni per l'errore $1.5 \cdot 10^{-4}$; con $10^{-10}$, $4{,}771$ valutazioni per $3.3 \cdot 10^{-6}$; con $10^{-11}$, $7{,}561$ valutazioni per $3.6 \cdot 10^{-7}$.
3. Per sei cifre la coppia adattiva richiede circa $7{,}600$ valutazioni e RK4 a passo fisso circa $2 \cdot 10^{6}$, circa 260 volte più. Il passo fisso deve essere abbastanza piccolo vicino alla Luna, e quindi dappertutto. Osserva inoltre che l'errore globale qui è circa 30 000 volte la tolleranza, come avverte il @pit:osm-tolerance: l'orbita è sensibile a piccole variazioni vicino alla Luna.
:::

::: hint exr:osm-order-three
Le quattro condizioni di ordine 3 con $c = (0, \frac{1}{2}, 1)$ danno $b = (\frac{1}{6}, \frac{2}{3}, \frac{1}{6})$ dalle tre condizioni su $\sum b_i c_i^{k}$; poi $b_3 a_{32} c_2 = \frac{1}{6}$ dà $a_{32} = 2$, e $c_3 = a_{31} + a_{32}$ dà $a_{31} = -1$. Il metodo è unico. Per $f$ indipendente da $y$, i pesi $\frac{1}{6}, \frac{2}{3}, \frac{1}{6}$ in $0, \frac{1}{2}, 1$ costituiscono la regola di Simpson.
:::

::: hint exr:osm-stage-barrier
Su $y' = y$, dimostra per induzione su $i$ che $k_i = P_i(h) y_n$ con un polinomio $P_i$ di grado al più $i - 1$. Allora $y_{n + 1} = P(h) y_n$ con $\deg P \le s$, e $e^{h} - P(h)$ ha un termine $h^{s + 1}/(s + 1)!$ che $P$ non può annullare. Per l'ordine $s$ il polinomio deve coincidere con $e^{h}$ fino a $h^{s}$.
:::

::: hint exr:osm-trapezoid-energy
Scrivi il passo come $y_{n + 1} - y_n = \frac{1}{2} h A (y_n + y_{n + 1})$ e moltiplica a sinistra per $(y_n + y_{n + 1})^{\mathsf T}$ (nella parte 2 per $(y_n + y_{n + 1})^{\mathsf T} S$). Per la parte 3 usa $\lvert R(-ih) \rvert$ dalla @sec:osm-long-time.
:::

::: hint exr:osm-step-formula
Risolvi $C h_{\mathrm{new}}^{q + 1} = 1$ con $C = \mathrm{err}/h^{q + 1}$. Sotto il modello esatto il successivo $\mathrm{err}$ è $0.9^{q + 1}$, che vale $0.59$ per $q = 4$. Con $\mathrm{err}/h \approx C h^{q}$ l'esponente diventa $1/q$.
:::

::: hint exr:osm-rooted-trees
Il peso di un albero è una somma su tutte le etichette dei suoi vertici. La radice porta $b_i$, e ogni arco da un vertice $j$ a un vertice $k$ porta $a_{jk}$. Sommando sull'etichetta di una foglia si ottiene un fattore $c_j$. Vedi [@butcher1963] e [@hairer1993, Sezione II.2]. Ci sono 9 alberi con 5 vertici.
:::

::: hint exr:osm-dormand-prince
Usa le frazioni in un sistema di algebra computerizzata o in Python. L'articolo [@dormand1980] elenca le condizioni aggiuntive di ordine 5 soddisfatte da $b$ e spiega perché i coefficienti minimizzano l'errore del metodo di ordine 5.
:::
