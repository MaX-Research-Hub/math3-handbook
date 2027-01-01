---
title: Soluzioni
source: content/C1-numerical-analysis/08-iterative-methods/solutions.md
source_hash: "f1219e10"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:itm-model
1. $n = 100^{2} = 10^{4}$ incognite. Ognuna delle $2 \cdot 100 \cdot 99 = 19{,}800$ coppie di vicini dà due elementi $-1/h^{2}$, quindi ci sono $10^{4} + 39{,}600 = 49{,}600$ elementi non nulli, poco meno di $5n$.
2. Con $h = \frac{1}{2}$, $A_1 = (8)$ e $A_2 = (16)$, matrici di ordine 1. I loro autovalori sono 8 e 16, che coincidono con $\frac{4}{h^{2}} \sin^{2} \frac{\pi}{4} = 8$ e il doppio di questo.
3. Di circa $10^{2} = 100$, poiché $\kappa_2 \approx 4/(\pi^{2} h^{2})$.
:::

::: answer chk:itm-splitting
1. $M = \tau^{-1} I$, $N = \tau^{-1} I - A$ e $G = I - \tau A$.
2. Circa $6 \ln 10 / (-\ln 0.9) \approx 13.8 / 0.105 \approx 131$ passi.
3. $G = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ha $\rho(G) = 0$ e $G^{2} = 0$. Quindi $e_2 = G^{2} e_0 = 0$: l'iterazione termina dopo due passi per ogni punto di partenza.
:::

::: answer chk:itm-jacobi-gs
1. Jacobi: $x_1 = (\frac{3}{2}, \frac{3}{2})$. Gauss-Seidel: $(x_1)_1 = \frac{3}{2}$ e poi $(x_1)_2 = (3 - \frac{3}{2})/2 = \frac{3}{4}$. La soluzione è $(1, 1)$.
2. Ogni aggiornamento di Jacobi legge solo il vecchio vettore, quindi tutti gli aggiornamenti sono indipendenti. In Gauss-Seidel l'aggiornamento di un punto richiede il nuovo valore del vicino a sinistra, che richiede il nuovo valore del suo vicino a sinistra, e così via: gli aggiornamenti formano una catena.
3. Con $1 - \cos^{2} \pi h \approx \pi^{2} h^{2}$, otto cifre richiedono circa $18.4 / (\pi^{2} h^{2}) = 18.4 \cdot 101^{2} / \pi^{2} \approx 19{,}000$ passi.
:::

::: answer chk:itm-sor
1. $\det G_\omega = (1 - 1.5)^{4} = 0.0625$. Il prodotto dei quattro autovalori ha modulo $0.5^{4}$, quindi almeno uno ha modulo almeno $0.5$, e $\rho(G_\omega) \ge 0.5$.
2. $\sin(\pi/100) \approx 0.0314$, quindi $\omega_{\mathrm{opt}} \approx 1.939$ e $\rho \approx 0.939$. Otto cifre richiedono circa $18.4 / 0.063 \approx 293$ passi.
3. Allora $h \approx 10^{-4}$ e $n = 10^{8}$. SOR richiede circa $18.4 / (2\pi \cdot 10^{-4}) \approx 29{,}000$ passi da $8n$ flop ciascuno, circa $2 \cdot 10^{13}$ flop. Questo è molto più di un metodo i cui passi non crescono con $m$, come il multigrid.
:::

::: answer chk:itm-descent
1. $f(x) = x_1^{2} + 2 x_2^{2} - 2 x_1 - 4 x_2$, $x^{*} = (1, 1)$ e $f(x^{*}) = -3$.
2. $r_{k + 1}^{\mathsf T} r_k = r_k^{\mathsf T} r_k - \alpha_k r_k^{\mathsf T} A r_k = 0$ per la scelta di $\alpha_k$.
3. Il fattore per passo è circa $1 - 2/\kappa = 1 - 2 \cdot 10^{-4}$, quindi circa $6 \ln 10 / (2 \cdot 10^{-4}) \approx 69{,}000$ passi.
:::

::: answer chk:itm-cg
1. Ci sono tre autovalori distinti, 1, 2 e 5, quindi al massimo tre passi.
2. $\frac{10}{2} \ln(2 \cdot 10^{6}) \approx 5 \cdot 14.5 \approx 73$ passi.
3. La stima richiede circa $\frac{1}{2} 10^{6} \ln(2/\varepsilon)$ passi, ma il @cor:itm-cg-distinct dà la risposta in tre passi. La stima vede solo gli estremi dello spettro.
:::

::: answer chk:itm-preconditioning
1. Allora $M^{-1} A = I$ ha un solo autovalore, quindi un passo basta. Ma quel passo calcola $z_0 = A^{-1} b$, che è il problema originale.
2. $D^{-1} A = I$, quindi $\hat{\kappa} = 1$ e un passo basta.
3. Circa 51 vettori di lunghezza $10^{6}$, quindi $51 \cdot 8 \cdot 10^{6}$ byte, circa 400 megabyte, contro 8 megabyte per un vettore.
:::

## Esercizi

::: solution exr:itm-jacobi-gs-steps
1. $4 - 2 = 2$, $-1 + 8 - 3 = 4$ e $-2 + 12 = 10$.
2. Jacobi: $x_1 = (0.5, 1, 2.5)$ e $x_2 = (0.75, 1.75, 2.75)$, con errore $0.25$. Gauss-Seidel: $x_1 = (0.5, 1.125, 2.78125)$ e $x_2 = (0.78125, 1.890625, 2.97265625)$, con errore $0.21875$, nel primo elemento.
3. $G_J = \frac{1}{4} \operatorname{tridiag}(1, 0, 1)$ ha autovalori $\frac{1}{2} \cos \frac{k\pi}{4}$, quindi $\rho(G_J) = \sqrt{2}/4 \approx 0.354$. La matrice è tridiagonale, quindi è ordinata in modo coerente, e $\rho(G_{GS}) = \rho(G_J)^{2} = \frac{1}{8}$.
:::

::: solution exr:itm-laplacian-n3
1. $A_1 = 16 \operatorname{tridiag}(-1, 2, -1)$. I suoi autovalori sono $64 \sin^{2}(\pi/8) \approx 9.37$, $64 \sin^{2}(\pi/4) = 32$ e $64 \sin^{2}(3\pi/8) \approx 54.6$.
2. Con $v = (\frac{\sqrt{2}}{2}, 1, \frac{\sqrt{2}}{2})$: la prima riga dà $32 \cdot \frac{\sqrt{2}}{2} - 16 = 16\sqrt{2} - 16 \approx 6.63$, e la seconda dà $-16\sqrt{2} + 32 \approx 9.37$. Entrambi sono $9.37$ volte l'elemento di $v$, e la terza riga è di nuovo la prima.
3. $\kappa_2 = 54.6 / 9.37 \approx 5.83$, che è $\cot^{2}(\pi/8) = (1 + \sqrt{2})^{2} \approx 5.828$. La stima $4/(\pi^{2} h^{2}) = 64/\pi^{2} \approx 6.5$ è troppo grande dell'11 per cento per questo $h$ così grosso.
:::

::: solution exr:itm-cg-step
1. $r_0 = p_0 = (1, 1)$ e $\alpha_0 = 2/7$, quindi $x_1 = (\frac{2}{7}, \frac{2}{7})$ e $r_1 = (1, 1) - \frac{2}{7}(4, 3) = (-\frac{1}{7}, \frac{1}{7})$. Allora $\beta_0 = \frac{2/49}{2} = \frac{1}{49}$ e $p_1 = (-\frac{6}{49}, \frac{8}{49})$. Ora $A p_1 = (-\frac{10}{49}, \frac{10}{49})$, $p_1^{\mathsf T} A p_1 = \frac{140}{2401}$, e $\alpha_1 = \frac{2/49}{140/2401} = \frac{7}{10}$. Quindi $x_2 = (\frac{2}{7} - \frac{6}{70}, \frac{2}{7} + \frac{8}{70}) = (\frac{1}{5}, \frac{2}{5})$.
2. $3 \cdot \frac{1}{5} + \frac{2}{5} = 1$ e $\frac{1}{5} + 2 \cdot \frac{2}{5} = 1$. La matrice ha due autovalori distinti, quindi due passi bastano.
3. $r_1^{\mathsf T} r_0 = -\frac{1}{7} + \frac{1}{7} = 0$ e $p_1^{\mathsf T} A p_0 = -\frac{24}{49} + \frac{24}{49} = 0$.
:::

::: hint exr:itm-jacobi-spd-diverges
$A = (1 - a) I + a J$, dove $J$ è la matrice con tutti gli elementi uguali a 1, i cui autovalori sono 3, 0 e 0.
:::

::: solution exr:itm-jacobi-spd-diverges
1. Gli autovalori sono $1 + 2a$, con autovettore $(1, 1, 1)$, e $1 - a$ due volte. Sono tutti positivi esattamente quando $-\frac{1}{2} < a < 1$.
2. $G_J = I - A$ ha autovalori $-2a$, $a$ e $a$, quindi $\rho(G_J) = 2\lvert a \rvert$. Per $\frac{1}{2} \le a < 1$, $\rho(G_J) \ge 1$, e per il @thm:itm-splitting-converges qualche punto di partenza dà un errore che non tende a 0. Per $e_0 = (1, 1, 1)$ l'errore è $(-2a)^{k} e_0$.
3. Gauss-Seidel converge per ogni $a$ in $(-\frac{1}{2}, 1)$.
:::

::: solution exr:itm-gs-1d
1. $(D - L)^{-1} = \begin{pmatrix} \frac{1}{2} & 0 & 0 \\ \frac{1}{4} & \frac{1}{2} & 0 \\ \frac{1}{8} & \frac{1}{4} & \frac{1}{2} \end{pmatrix}$ e $G_{GS} = \begin{pmatrix} 0 & \frac{1}{2} & 0 \\ 0 & \frac{1}{4} & \frac{1}{2} \\ 0 & \frac{1}{8} & \frac{1}{4} \end{pmatrix}$.
2. Sviluppando lungo la prima colonna, gli autovalori sono 0 e quelli di $\begin{pmatrix} \frac{1}{4} & \frac{1}{2} \\ \frac{1}{8} & \frac{1}{4} \end{pmatrix}$, che ha traccia $\frac{1}{2}$ e determinante 0. Quindi sono 0, 0 e $\frac{1}{2}$. Gli autovalori di $G_J$ sono $\frac{\sqrt{2}}{2}$, 0 e $-\frac{\sqrt{2}}{2}$, e $(\pm\frac{\sqrt{2}}{2})^{2} = \frac{1}{2}$.
3. La relazione riguarda solo i $\lambda$ non nulli, e $\mu = 0$ darebbe $\lambda = 0$. L'autovalore 0 di $G_{GS}$ ha molteplicità algebrica 2, come al punto 2. Uno zero deriva dalla prima colonna, che è nulla perché il vecchio valore di $x_1$ non viene mai usato, e l'altro dal blocco $2 \times 2$, il cui determinante è 0. Il rango di $G_{GS}$ è 2, quindi l'autospazio di 0 ha dimensione solo 1.
:::

::: solution exr:itm-sor-two
1. $(D - 2L)^{-1} = \begin{pmatrix} \frac{1}{2} & 0 \\ \frac{1}{2} & \frac{1}{2} \end{pmatrix}$, e il prodotto con $\begin{pmatrix} -2 & 2 \\ 0 & -2 \end{pmatrix}$ è $\begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$.
2. Il polinomio caratteristico è $\lambda^{2} + \lambda + 1$, con radici $e^{\pm 2\pi\mathrm{i}/3}$. Sono distinte e soddisfano $\lambda^{3} = 1$, quindi $G_2$ è diagonalizzabile con $G_2^{3} = I$.
3. L'errore si ripete con periodo 3: $e_3 = e_0$. SOR non converge e non diverge. Qui $\rho(G_2) = 1 = \lvert \omega - 1 \rvert$, quindi la stima di Kahan vale con uguaglianza.
:::

::: solution exr:itm-descent-identity
1. Se $e_1 = e_0 - \alpha_0 A e_0 = 0$, allora $A e_0 = \alpha_0^{-1} e_0$. Viceversa, se $A e_0 = \lambda e_0$, allora $r_0 = \lambda e_0$ e $\alpha_0 = \frac{\lambda^{2} e_0^{\mathsf T} e_0}{\lambda^{3} e_0^{\mathsf T} e_0} = \frac{1}{\lambda}$, quindi $e_1 = e_0 - e_0 = 0$.
2. Per $A = cI$ ogni vettore è un autovettore. Se $A$ non è un multiplo di $I$, ha due autovettori $q_1, q_2$ per autovalori diversi, e $e_0 = q_1 + q_2$ non è un autovettore.
3. Prendi $x_0 = (1, 1)$. Se $e_k = (u, v)$ con $u, v \ne 0$, allora $\alpha_k = \frac{u^{2} + 16 v^{2}}{u^{2} + 64 v^{2}}$ sta strettamente tra $\frac{1}{4}$ e 1, quindi $e_{k + 1} = ((1 - \alpha_k) u, (1 - 4\alpha_k) v)$ ha di nuovo due elementi non nulli. Per induzione $e_k \ne 0$ per ogni $k$.
:::

::: solution exr:itm-jacobi-digits
1. Jacobi: $13.8 / (1 - \cos(\pi/100)) \approx 28{,}000$ passi. Gauss-Seidel: circa $14{,}000$. SOR ottimale: circa $220$.
2. $\kappa \approx 4{,}052$, quindi $\frac{1}{2} \sqrt{4{,}052} \ln(2 \cdot 10^{6}) \approx 462$ passi. Il numero osservato è circa tre volte più piccolo.
3. Con $n = 9{,}801$: Jacobi circa $1.6 \cdot 10^{9}$ flop, Gauss-Seidel $8 \cdot 10^{8}$, SOR $1.7 \cdot 10^{7}$, e gradiente coniugato $7 \cdot 10^{7}$ secondo la stima, o circa $2.5 \cdot 10^{7}$ con il numero osservato. SOR è circa 50 volte più economico di Gauss-Seidel, e il gradiente coniugato è circa 30 volte più economico con il numero osservato.
:::

::: solution exr:itm-cg-monotone
1. $x_{k + 1}$ minimizza l'errore in norma $A$ su $\mathcal{K}_{k + 1}$, che contiene $x_k$. Quindi $\lVert e_{k + 1} \rVert_A \le \lVert e_k \rVert_A$.
2. $r_0 = p_0 = (1, 0.1)$, $r_0^{\mathsf T} r_0 = 1.01$ e $p_0^{\mathsf T} A p_0 = 2$, quindi $\alpha_0 = 0.505$ e $r_1 = (0.495, -4.95)$. Allora $\lVert r_1 \rVert_2 / \lVert r_0 \rVert_2 \approx 4.975 / 1.005 \approx 4.95$. Con $e_0 = x^{*} = (1, 0.001)$ e $e_1 = (0.495, -0.0495)$, $\lVert e_0 \rVert_A^{2} = 1.0001$ e $\lVert e_1 \rVert_A^{2} = 0.49$, quindi l'errore in norma $A$ diminuisce del fattore $0.70$.
3. Il residuo può crescere mentre l'errore diminuisce. Un test sul residuo può far eseguire il metodo più del necessario, e un residuo che aumenta per qualche passo non è un segno di fallimento.
:::

::: hint exr:itm-gs-dominant
Sia $\ell_i = \sum_{j < i} \lvert a_{ij} \rvert / \lvert a_{ii} \rvert$ e $u_i = \sum_{j > i} \lvert a_{ij} \rvert / \lvert a_{ii} \rvert$. Allora $\ell_i + u_i \le \gamma$.
:::

::: solution exr:itm-gs-dominant
1. $(D - L) y = U x$ dà $y_i = -\frac{1}{a_{ii}} \bigl( \sum_{j < i} a_{ij} y_j + \sum_{j > i} a_{ij} x_j \bigr)$.
2. Supponi $\lvert y_j \rvert \le \gamma$ per $j < i$. Allora $\lvert y_i \rvert \le \ell_i \gamma + u_i \le \ell_i + u_i \le \gamma$, poiché $\gamma < 1$. Il caso $i = 1$ ha $\ell_1 = 0$ ed è incluso.
3. Quindi $\lVert G_{GS} x \rVert_\infty \le \gamma$ per ogni $x$ con $\lVert x \rVert_\infty = 1$, cioè $\lVert G_{GS} \rVert_\infty \le \gamma < 1$, e Gauss-Seidel converge con l'argomento del @thm:itm-jacobi-dominant.
:::

::: hint exr:itm-sor-2x2
$\det\bigl( \lambda (I - \omega L) - (1 - \omega) I - \omega U \bigr) = 0$ con $L = \begin{pmatrix} 0 & 0 \\ a & 0 \end{pmatrix}$ e $U = \begin{pmatrix} 0 & a \\ 0 & 0 \end{pmatrix}$.
:::

::: solution exr:itm-sor-2x2
1. Il determinante è $\det \begin{pmatrix} \lambda + \omega - 1 & -\omega a \\ -\lambda\omega a & \lambda + \omega - 1 \end{pmatrix} = (\lambda + \omega - 1)^{2} - \lambda\omega^{2} a^{2}$.
2. Questa è la relazione di Young con $\mu = a$, l'unico autovalore non negativo di $G_J$. Come nella @prop:itm-optimal-omega, $\omega_{\mathrm{opt}} = 2/(1 + \sqrt{1 - a^{2}})$ e $\rho = \omega_{\mathrm{opt}} - 1 = (1 - \sqrt{1 - a^{2}})/(1 + \sqrt{1 - a^{2}})$.
3. Per $a = 0.99$: $\rho(G_J) = 0.99$, $\rho(G_{GS}) = 0.9801$, $\omega_{\mathrm{opt}} \approx 1.753$ e $\rho \approx 0.753$. Otto cifre richiedono circa 1833, 916 e 65 passi.
:::

::: hint exr:itm-cg-cluster
Usa il polinomio del testo e limita ciascuno dei suoi due fattori su $[a, b]$ e nei valori anomali.
:::

::: solution exr:itm-cg-cluster
1. Il polinomio $p$ del testo appartiene a $\mathcal{P}_k$ e si annulla in ogni $\mu_j$. Su $[a, b]$ il prodotto ha modulo al massimo 1, e per la dimostrazione del @thm:itm-cg-chebyshev con $b/a$ al posto di $\kappa$ il fattore di Chebyshev ha modulo al massimo $2 q^{k - r}$, $q = (\sqrt{b/a} - 1)/(\sqrt{b/a} + 1)$. Poi usa l'@eq:itm-cg-minmax.
2. $b/a = 1.2$ e $r = 10$ danno $q \approx 0.0455$. La stima raggiunge $10^{-8}$ quando $k - 10 \ge \ln(2 \cdot 10^{8}) / \ln(1/q) \approx 6.2$, quindi a $k = 17$. L'errore calcolato nella @fig:itm-clusters raggiunge $10^{-8}$ circa allo stesso passo.
3. Per $\mu < a$, il fattore $\lvert 1 - t/\mu \rvert$ è grande fino a $b/\mu - 1$ su $[a, b]$, il che è enorme per $\mu$ vicino a 0. I valori anomali piccoli costano molto più di quelli grandi.
:::

::: hint exr:itm-laplacian-kronecker
Nell'ordine riga per riga, $I \otimes A_1$ agisce all'interno di ogni riga della griglia, e $A_1 \otimes I$ accoppia posizioni uguali in righe vicine.
:::

::: solution exr:itm-laplacian-kronecker
1. $I \otimes A_1$ è diagonale a blocchi con i blocchi $A_1$: dà le differenze lungo ogni riga della griglia. $A_1 \otimes I$ ha i blocchi $(A_1)_{ii'} I$: dà $h^{-2}(2u_{ij} - u_{i - 1, j} - u_{i + 1, j})$. La somma è l'@eq:itm-five-point.
2. Il blocco $i$ di $(B \otimes C)(v \otimes w)$ è $\sum_j b_{ij} C (v_j w) = (Bv)_i \, Cw$. Quindi $A_2 (v_l \otimes v_k) = v_l \otimes \lambda_k v_k + \lambda_l v_l \otimes v_k = (\lambda_k + \lambda_l)(v_l \otimes v_k)$, e $v_l \otimes v_k$ ha l'elemento $\sin(il\pi h) \sin(jk\pi h)$ nel punto $(i, j)$.
3. $A_3 = I \otimes I \otimes A_1 + I \otimes A_1 \otimes I + A_1 \otimes I \otimes I$, di ordine $m^{3}$. I suoi autovalori sono $\lambda_k + \lambda_l + \lambda_p$, e $\kappa_2 = 3\lambda_m / 3\lambda_1 = \cot^{2}(\pi h/2)$, lo stesso che in una e due dimensioni.
:::

::: solution exr:itm-counts
1. Un'esecuzione ha dato questi passi per $m = 16, 32, 64$, con la previsione tra parentesi. Jacobi: 1064, 4020 e 15 599 (1073, 4059 e 15 765). Gauss-Seidel: 533, 2011 e 7801 (536, 2029 e 7882). SOR: 64, 124 e 248 (50, 97 e 190). Gradiente coniugato: 28, 59 e 119 (limite 103, 200 e 395). Il SOR è più lento del previsto a causa del suo blocco di Jordan (@pit:itm-sor-count), e il gradiente coniugato batte il limite di un fattore tre o quattro.
2. Per $m = 32$: 219 passi con $\omega_{\mathrm{opt}} - 0.05$ e 160 con $\omega_{\mathrm{opt}} + 0.05$, contro 124. Per $m = 64$: 545 e 500 contro 248. Un valore troppo piccolo costa di più, perché la curva della @fig:itm-sor-omega è più ripida a sinistra.
3. Tra $m = 32$ e $m = 64$: Jacobi e Gauss-Seidel $\alpha \approx 1.96$, SOR $\alpha \approx 1.0$ e gradiente coniugato $\alpha \approx 1.01$.
:::
