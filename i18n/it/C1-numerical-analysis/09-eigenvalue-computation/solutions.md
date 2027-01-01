---
title: Soluzioni
source: content/C1-numerical-analysis/09-eigenvalue-computation/solutions.md
source_hash: "32ab4beb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:evc-conditioning
1. Per $\lambda = 1$: $x = (1, 0)^{\mathsf T}$ e $y = (1, -100)^{\mathsf T}$, quindi $\kappa = \sqrt{10001} \approx 100$. Per $\lambda = 1.1$: $x = (100, 1)^{\mathsf T}$ e $y = (0, 1)^{\mathsf T}$, con lo stesso $\kappa \approx 100$.
2. Poiché $A^{\mathsf T} = A$, un autovettore destro $x$ è anche uno sinistro, quindi $y = x$ e $\kappa = \lVert x \rVert^{2} / \lvert x^{\mathsf T} x \rvert = 1$.
3. Per la @prop:evc-jordan-perturbation al più $(4 \cdot 10^{-12})^{1/4} \approx 1.4 \cdot 10^{-3}$.
:::

::: answer chk:evc-power
1. Il rapporto è $3.9/4 = 0.975$, quindi per una cifra occorrono $\ln 10 / (-\ln 0.975) \approx 91$ passi.
2. $\tan \theta_{10} \le 2^{-10} \approx 10^{-3}$, quindi l'angolo è inferiore a $10^{-3}$ radianti.
3. I suoi autovalori sono $\pm i$, di uguale modulo, quindi nessun autovalore è dominante. Ogni passo ruota il vettore di $90°$, e la direzione non si stabilizza mai.
:::

::: answer chk:evc-inverse
1. L'autovettore di 2, l'autovalore più vicino. Il successivo più vicino è 1, quindi il fattore è $0.2/1.2 = \frac{1}{6}$.
2. Il grande errore della soluzione è lungo l'autovettore desiderato, quindi cambia la lunghezza del vettore ma non la sua direzione. La stabilità all'indietro fa sì che il passo calcolato sia un passo esatto per una matrice vicina.
3. $M \tan^{2} \theta_0 = 10^{-3} < 1$, quindi $\tan \theta_1 \le 10 \cdot 10^{-6} = 10^{-5}$ e $\tan \theta_2 \le 10 \cdot 10^{-15} = 10^{-14}$.
:::

::: answer chk:evc-qr
1. Da $A_{k - 1} = Q_k R_k$ si ha $R_k = Q_k^{\mathsf T} A_{k - 1}$, quindi $A_k = R_k Q_k = Q_k^{\mathsf T} A_{k - 1} Q_k$.
2. I rapporti $4/8$, $2/4$ e $1/2$ sono tutti $\frac{1}{2}$, quindi ogni elemento sottodiagonale si dimezza a ogni passo.
3. Qui $\delta = 0$, quindi $s = 2 - 1 = 1$. Il blocco ha autovalori 1 e 3, entrambi a distanza 1 da $d = 2$, e la convenzione $\operatorname{sign}(0) = 1$ sceglie 1.
:::

::: answer chk:evc-sturm
1. $d_1 = 1$, $d_2 = -2 - 1 = -3$ e $d_3 = 1 + \frac{1}{3} = \frac{4}{3}$. Un pivot è negativo, quindi un autovalore è negativo.
2. Serve $8 \cdot 2^{-m} \le 10^{-10}$, cioè $2^{m} \ge 8 \cdot 10^{10}$, quindi occorrono $m = 37$ passi.
3. $6 - 2 \cdot 2 = 2$.
:::

::: answer chk:evc-uses
1. $C = \begin{pmatrix} 0 & -2 \\ 1 & 3 \end{pmatrix}$, e $(1, 2) C = (2, 4) = 2 \, (1, 2)$, per l'autovalore 2.
2. Una perturbazione generale $E$ distrugge la forma compagna. Il polinomio caratteristico di $C + E$ ha coefficienti che variano di $\lVert E \rVert$ volte fattori che possono essere grandi, quindi una piccola $E$ non implica subito una piccola variazione relativa di ogni coefficiente.
3. Gli autovalori sono $\pm 1/\sqrt{3}$, con autovettori unitari $(1, \pm 1)^{\mathsf T}/\sqrt{2}$. Entrambi i pesi sono $2 \cdot \frac{1}{2} = 1$.
:::

## Esercizi

::: solution exr:evc-power-steps
1. $x_1 = (1, \frac{1}{2})$, $x_2 = (1, \frac{4}{5})$ e $x_3 = (1, \frac{13}{14})$. Per $x = (1, t)$ il quoziente di Rayleigh è $R = 2 + 2t/(1 + t^{2})$, che dà $2.8$, $2.9756$ e $2.99726$.
2. $\tan \angle(x, v_1) = (1 - t)/(1 + t)$, che vale $1$, $\frac{1}{3}$, $\frac{1}{9}$ e $\frac{1}{27}$. Ogni rapporto è esattamente $\lambda_2 / \lambda_1 = \frac{1}{3}$: per una matrice $2 \times 2$ la stima è un'uguaglianza.
3. Gli errori sono $3 - R = (1 - t)^{2}/(1 + t^{2})$: $0.2$, $0.0244$ e $0.00274$, che diminuiscono di un fattore $\frac{1}{9}$. Valgono $2 \sin^{2} \theta_k$, quindi l'@eq:evc-rayleigh-error vale con uguaglianza.
:::

::: solution exr:evc-rayleigh-vector
1. $Ax = (3, 4, 3)^{\mathsf T}$, quindi $R(x) = 10/3 \approx 3.3333$, con errore $2 + \sqrt{2} - \frac{10}{3} = \sqrt{2} - \frac{4}{3} \approx 0.0809$.
2. $\cos^{2} \angle(x, v) = (2 + \sqrt{2})^{2}/12$, quindi $\sin^{2} = (6 - 4\sqrt{2})/12 \approx 0.0286$. La stima è $2\sqrt{2} \cdot 0.0286 = \sqrt{2} - \frac{4}{3}$, lo stesso valore.
3. $x$ è ortogonale all'autovettore $(1, 0, -1)^{\mathsf T}$ relativo a 2. Quindi $x$ appartiene al piano generato dagli autovettori di $\lambda_{\max}$ e $\lambda_{\min}$, e $R(x) = \lambda_{\max} \cos^{2} \theta + \lambda_{\min} \sin^{2} \theta$, il cui errore è esattamente $(\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta$.
:::

::: solution exr:evc-sturm-3x3
1. In $x = 0$: $d = (2, \frac{3}{2}, \frac{4}{3})$ e $\nu = 0$. In $1.5$: $(\frac{1}{2}, -\frac{3}{2}, \frac{7}{6})$ e $\nu = 1$. In $2.5$: $(-\frac{1}{2}, \frac{3}{2}, -\frac{7}{6})$ e $\nu = 2$. In $4$: $(-2, -\frac{3}{2}, -\frac{4}{3})$ e $\nu = 3$.
2. Gli intervalli $(0, 1.5)$, $(1.5, 2.5)$ e $(2.5, 4)$ contengono ciascuno un autovalore: $0.586$, $2$ e $3.414$.
3. In $x = 1$, $d_1 = 1$ e $d_2 = 1 - 1 = 0$. Il numero 1 è un autovalore del blocco principale $T_2$, quindi $q_2(1) = 0$ e il @thm:evc-sturm-count non si applica.
:::

::: solution exr:evc-companion-cubic
1. Qui $c_0 = -5$, $c_1 = -2$ e $c_2 = 0$, quindi $C = \begin{pmatrix} 0 & 0 & 5 \\ 1 & 0 & 2 \\ 0 & 1 & 0 \end{pmatrix}$.
2. Sviluppa $\det \begin{pmatrix} x & 0 & -5 \\ -1 & x & -2 \\ 0 & -1 & x \end{pmatrix}$ lungo la prima riga: $x(x^{2} - 2) - 5 \cdot 1 = x^{3} - 2x - 5$.
3. Con $r = 2.09455$, $r^{2} = 4.38714$, e $(1, r, r^{2}) C = (r, r^{2}, 5 + 2r) = (2.09455, 4.38714, 9.18910)$. Poiché anche $r^{3} = 9.18910$, questo è $r \, (1, r, r^{2})$.
:::

::: solution exr:evc-condition-triangular
1. $x = (1, 0)^{\mathsf T}$ e $y = (\delta, -1)^{\mathsf T}$, quindi $y^{\mathsf T} x = \delta$ e $\kappa = \sqrt{1 + \delta^{2}}/\delta \approx 1000$.
2. Gli autovalori sono $1 + \frac{\delta}{2} \pm \sqrt{\delta^{2}/4 + \varepsilon}$. Con $E = \varepsilon e_2 e_1^{\mathsf T}$, l'@eq:evc-first-order dà la variazione $y^{\mathsf T} E x / y^{\mathsf T} x = -\varepsilon/\delta$.
3. Per $\varepsilon = 10^{-8}$ la variazione esatta è $-9.90 \cdot 10^{-6}$ contro $-10^{-5}$. Per $\varepsilon = 10^{-5}$ è $-2.70 \cdot 10^{-3}$ contro $-10^{-2}$. Lo sviluppo della radice quadrata vale solo per $\varepsilon$ piccolo rispetto a $\delta^{2}/4 = 2.5 \cdot 10^{-7}$; oltre tale valore i due autovalori interagiscono, e la teoria del primo ordine non dice niente.
:::

::: solution exr:evc-inverse-exact
1. $A - 2I = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$, quindi $\ell_{21} = 1$ e $u_{22} = 1 - 1 = 0$.
2. $Lz = (1, 0)^{\mathsf T}$ dà $z = (1, -1)^{\mathsf T}$, e poi $y_2 = -1/\eta$ e $y_1 = 1 + 1/\eta$. Quindi $y = \eta^{-1} (1, -1)^{\mathsf T} + (1, 0)^{\mathsf T}$. Le sue componenti lungo $(1, -1)^{\mathsf T}/\sqrt{2}$ e $(1, 1)^{\mathsf T}/\sqrt{2}$ sono $(1 + 2/\eta)/\sqrt{2}$ e $1/\sqrt{2}$, quindi la tangente dell'angolo è $1/(1 + 2/\eta) \approx \eta/2$.
3. Il pivot piccolo moltiplica la componente lungo l'autovettore desiderato per circa $1/\eta$ e lascia le altre di dimensione normale. L'errore è grande, ma è diretto lungo l'autovettore.
:::

::: solution exr:evc-power-opposite
1. $x_k$ è un multiplo di $(1, (-1)^{k}, 2^{-k})^{\mathsf T}$. I vettori di indice pari tendono a $(1, 1, 0)^{\mathsf T}/\sqrt{2}$ e quelle dispari a $(1, -1, 0)^{\mathsf T}/\sqrt{2}$. Nessuno dei due è un autovettore, poiché $A$ manda ciascuno nell'altro.
2. $R(x_k) = (1 - 1 + \frac{1}{2} 4^{-k}) / (2 + 4^{-k}) \to 0$.
3. $A + I = \operatorname{diag}(2, 0, \frac{3}{2})$. Il metodo delle potenze trova $e_1$ e l'autovalore 2, cioè l'autovalore 1 di $A$, con fattore $\frac{3}{4}$.
:::

::: solution exr:evc-jacobi-rotation
1. $\tau = 0$, quindi $t = 1$ e $c = s = 1/\sqrt{2}$. Allora $A' = \begin{pmatrix} 1 & 0 & -1/\sqrt{2} \\ 0 & 3 & 1/\sqrt{2} \\ -1/\sqrt{2} & 1/\sqrt{2} & 2 \end{pmatrix}$.
2. $\operatorname{off}(A)^{2} = 4$ e $\operatorname{off}(A')^{2} = 4 \cdot \frac{1}{2} = 2 = 4 - 2 \cdot 1$.
3. La rotazione nel piano $(1, 3)$ sostituisce la riga 1 con una combinazione delle righe 1 e 3, quindi il nuovo elemento $(1, 2)$ è $c \, a'_{12} - s \, a'_{32} = -s/\sqrt{2} \ne 0$.
:::

::: solution exr:evc-qr-by-hand
1. $R = Q^{\mathsf T} A = \frac{1}{\sqrt{5}} \begin{pmatrix} 5 & 4 \\ 0 & 3 \end{pmatrix}$ e $A_1 = RQ = \begin{pmatrix} 2.8 & 0.6 \\ 0.6 & 1.2 \end{pmatrix}$.
2. Lo shift di Rayleigh è $h_{22} = 2$ e $A - 2I$ è la matrice dell'@ex:evc-qr-stall, quindi il passo restituisce $A$. Lo shift di Wilkinson è $1$, un autovalore, e un passo dà $\operatorname{diag}(3, 1)$ a meno dell'arrotondamento.
3. Il passo dà l'elemento $0.105$. La tangente dell'angolo dell'ultima colonna passa da 1 a $0.1/1.9 \approx 0.053$, come afferma la @prop:evc-inverse-rate, e l'elemento è $2 \sin\theta \cos\theta$ (@exr:evc-qr-two), che passa da 1 a $0.105$.
:::

::: solution exr:evc-jordan-3
1. $x^{3} - \varepsilon$, quindi gli autovalori sono $\varepsilon^{1/3}$ moltiplicato per le tre radici cubiche di 1.
2. Hanno modulo $10^{-3}$ e la stima è $(3 \cdot 10^{-9})^{1/3} \approx 1.44 \cdot 10^{-3}$.
3. Ora il polinomio caratteristico è $x(x^{2} - \varepsilon)$, quindi gli autovalori sono $0$ e $\pm \sqrt{\varepsilon} \approx \pm 3.2 \cdot 10^{-5}$. L'angolo è il posto più sensibile a una variazione.
:::

::: hint exr:evc-rqi-quadratic
1. Poiché $(A - \lambda I) v = 0$, l'errore è $\bigl( v^{\mathsf T} (A - \lambda I) e + e^{\mathsf T} (A - \lambda I) e \bigr) / \lVert v + e \rVert^{2}$, e il primo termine si annulla solo se $v$ è anche un autovettore sinistro. Prova con $A = \begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$, $v = e_1$ ed $e = (0, \eta)^{\mathsf T}$, dove $R - 1 \approx \eta$.
2. Usa $(A - \lambda I) v = 0$ e $w^{\mathsf T} (A - \lambda I) = 0$.
3. Nella base degli autovettori, la dimostrazione del @thm:evc-rqi-cubic dà $\tan \theta_{k + 1} \le C \lvert \lambda - \sigma_k \rvert \tan \theta_k$, e la parte 1 dà $\lvert \lambda - \sigma_k \rvert \le C' \sin \theta_k$.
:::

::: solution exr:evc-qr-two
1. Scrivi $q_1 = \cos\theta_k \, v_1 + \sin\theta_k \, v_2$ per la prima colonna di $\bar Q_k$. La seconda colonna è $\pm(-\sin\theta_k \, v_1 + \cos\theta_k \, v_2)$. Per l'@eq:evc-qr-power l'elemento $(2, 1)$ di $A_k$ è $q_2^{\mathsf T} A q_1 = \pm(\lambda_2 - \lambda_1) \sin\theta_k \cos\theta_k$.
2. Per il @thm:evc-qr-simultaneous, $q_1$ è $A^{k} e_1$ scalato, quindi $\tan\theta_k = \tan\theta_0 \, (\lambda_2/\lambda_1)^{k}$. Poiché $\sin\theta \cos\theta = \tan\theta / (1 + \tan^{2}\theta)$, l'elemento diminuisce di un fattore che tende a $\lambda_2/\lambda_1$.
3. $\tan\theta_0 = 1$, quindi $\tan\theta_1 = \frac{1}{3}$ e $\tan\theta_2 = \frac{1}{9}$. La formula dà $2 \cdot \frac{1/3}{10/9} = 0.6$ e $2 \cdot \frac{1/9}{82/81} \approx 0.2195$, che sono gli elementi di $A_1$ e $A_2$.
:::

::: solution exr:evc-sturm-interlacing
1. Se $q_i(x) = q_{i - 1}(x) = 0$, allora l'@eq:evc-sturm dà $b_{i - 1}^{2} q_{i - 2}(x) = 0$, quindi $q_{i - 2}(x) = 0$. Scendendo si arriva a $q_0(x) = 0$, ma $q_0 = 1$.
2. Il @cor:man-interlacing dà $\mu_j \le \mu'_j \le \mu_{j + 1}$. Un'uguaglianza sarebbe uno zero comune di $q_{i - 1}$ e $q_i$, cosa esclusa dalla parte 1.
3. Un autovalore doppio $\mu_j = \mu_{j + 1}$ di $T_i$ imporrebbe $\mu'_j = \mu_j$, in contraddizione con la parte 2. Quindi gli autovalori di ogni $T_i$, e di $T$, sono semplici.
:::

::: solution exr:evc-gershgorin-sturm
1. $[1, 3]$, $[-3, 1]$, $[1, 5]$, $[-2, 2]$, $[-1, 3]$ e $[3, 5]$, con unione $[-3, 5]$.
2. In 0 i pivot sono $2, -1.5, 3.67, -0.27, 4.67, 3.79$, quindi $\nu(0) = 2$. In $2.1$ sono $-0.1, 6.9, 0.755, -3.42, -0.81, 3.14$, quindi $\nu(2.1) = 3$. Quindi $[0, 2.1]$ contiene un autovalore, che è $1.2245$.
3. Ogni autovalore richiede $\lceil \log_2 (8 \cdot 10^{12}) \rceil = 43$ passi, quindi al massimo 258 conteggi. Mantieni un elenco di intervalli con i conteggi alle loro estremità. Un intervallo con $\nu(h) - \nu(\ell) = m \ge 2$ viene diviso nel suo punto medio, e quel singolo conteggio serve tutti gli $m$ autovalori al suo interno, finché non si trovano in intervalli separati.
:::

::: hint exr:evc-francis
Il prodotto $(H - sI)(H - \bar s I) = H^{2} - 2 \operatorname{Re}(s) H + \lvert s \rvert^{2} I$ è reale, e la sua prima colonna ha solo tre elementi non nulli. Cerca il risultato secondo cui una matrice ortogonale $Q$ tale che $Q^{\mathsf T} H Q$ sia Hessenberg non ridotta è determinata dalla sua prima colonna, noto come teorema Q implicito.
:::

::: hint exr:evc-mises
L'articolo tratta sistemi lineari e autovalori insieme. Nota come il vettore viene normalizzato a ogni passo e quale proprietà della matrice viene supposta.
:::

::: solution exr:evc-roots-compute
1. Tutte le venti radici si trovano entro $10^{-13}$ dalla circonferenza unitaria. Queste radici sono ben condizionate: $p'(r) = 20 r^{19}$ ha modulo 20 in ogni radice.
2. Il test Go trova errori nelle parti reali fino a circa $0.33$. LAPACK, con NumPy, trova errori fino a circa $0.04$.
3. Il Capitolo 1 mostra che la radice 16 ha numero di condizionamento $3.2 \cdot 10^{10}$ rispetto al coefficiente di $x^{19}$, e che arrotondando i coefficienti a doppia precisione la radice 14 si sposta già a $14.00055$. Un metodo stabile all'indietro commette un errore di poche unità di arrotondamento in ogni coefficiente, e la somma di questi effetti sposta le radici centrali di quantità fino alla grandezza trovata. La differenza tra i due programmi deriva dai dettagli del bilanciamento e degli shift. L'errore viene dal problema, non da `Roots`: $x^{20} - 1$ è risolto con piena accuratezza dallo stesso codice.
:::
