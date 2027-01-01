---
title: Soluzioni
source: content/C1-numerical-analysis/04-best-approximation/solutions.md
source_hash: "607fe600"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bap-normed
1. $\lVert x \rVert_1 = 1$, $\lVert x \rVert_2 = \sqrt{2/3} \approx 0.816$ e $\lVert x \rVert_\infty = 1$. La catena è $1 \le \sqrt{2} \cdot 0.816 \approx 1.155 \le 2$.
2. La dimostrazione richiede che l'insieme chiuso e limitato $\{ w \in W : \lVert w \rVert \le 2 \lVert f \rVert \}$ sia compatto. In dimensione infinita un insieme chiuso e limitato non è necessariamente compatto, e una successione minimizzante può non ammettere una sottosuccessione convergente.
3. La costante ottimale nella norma 2 è il valore medio $\frac{1}{2} \int_{-1}^{1} x^2 \, dx = \frac{1}{3}$.
:::

::: answer chk:bap-least-squares
1. Le equazioni sono $c_0 + \frac{1}{2} c_1 = \frac{1}{3}$ e $\frac{1}{2} c_0 + \frac{1}{3} c_1 = \frac{1}{4}$. La loro soluzione è $c_1 = 1$, $c_0 = -\frac{1}{6}$, quindi la retta è $x - \frac{1}{6}$.
2. $p_0 = 1$, $p_1 = x - \frac{1}{2}$ e $p_2 = x^2 - x + \frac{1}{6}$.
3. $\int_{-1}^{1} \frac{1}{2}(3x^2 - 1) \, dx = \frac{1}{2}(2 - 2) = 0$.
:::

::: answer chk:bap-chebyshev
1. $T_5 = 16 x^5 - 20 x^3 + 5x$, e $T_5(\cos \frac{\pi}{5}) = \cos \pi = -1$.
2. Poni $x = 1 + t$. Un polinomio monico di terzo grado in $x$ è un polinomio monico di terzo grado in $t \in [-1, 1]$, quindi la norma minima è $2^{-2} \lVert T_3 \rVert_\infty = \frac{1}{4}$, raggiunta da $\frac{1}{4} T_3(x - 1)$.
3. Con $n = 5$ e $\lVert \sin^{(6)} \rVert_\infty \le 1$ la stima è $1/(2^5 \cdot 6!) = 1/23040 \approx 4.3 \cdot 10^{-5}$.
:::

::: answer chk:bap-minimax
1. L'errore $f - c$ assume tutti i valori tra $\min f - c$ e $\max f - c$, quindi la sua norma del massimo è minima quando questi hanno lo stesso valore assoluto e segni opposti. Allora l'errore raggiunge $\pm (\max f - \min f)/2$ con segni opposti in due punti, cioè $n + 2$ per $n = 0$.
2. I segni si alternano in $n + 2 = 3$ punti, quindi la @prop:bap-de-la-vallee-poussin dà $0.09 \le E_1(f)$, e la norma del massimo di questo errore, almeno $0.12$, è un limite superiore.
3. Le incognite sono gli $n + 1$ coefficienti di $p$ e il livello $E$, quindi il sistema lineare richiede $n + 2$ equazioni. Inoltre, il @thm:bap-equioscillation richiede l'alternanza in $n + 2$ punti.
:::

::: answer chk:bap-series
1. $x^3 = \frac{3}{4} T_1 + \frac{1}{4} T_3$, quindi $a_1 = \frac{3}{4}$, $a_3 = \frac{1}{4}$ e gli altri coefficienti sono $0$.
2. Il polo è in $2 = \frac{1}{2}(\rho + \rho^{-1})$, quindi $\rho = 2 + \sqrt{3} \approx 3.73$. Ogni grado fornisce $\log_{10} \rho \approx 0.57$ cifre.
3. $\operatorname{sign} x$ ha un salto di ampiezza $2$, quindi $V = 2$ e $\lvert a_k \rvert \le 4/(\pi k)$. I veri coefficienti dispari sono $\frac{4}{\pi} (-1)^{(k - 1)/2}/k$, quindi la stima è ottimale. Quelli di $\lvert x \rvert$, cioè il suo integrale, decrescono con una potenza di $k$ in più.
:::

::: answer chk:bap-near-best
1. $b_3 = b_4 = 0$, $b_2 = 3$, $b_1 = 2 + 2 \cdot \frac{1}{2} \cdot 3 = 5$, quindi $p(\frac{1}{2}) = 1 + \frac{1}{2} \cdot 5 - 3 = \frac{1}{2}$. Direttamente, $1 + 2 \cdot \frac{1}{2} + 3 (2 \cdot \frac{1}{4} - 1) = \frac{1}{2}$.
2. Per l'@eq:bap-degree, $n \approx 12 \log 10/\log 2 \approx 40$.
3. La formula dà $2/(1 - 4) = -\frac{2}{3}$, e $\int_{-1}^{1} (2x^2 - 1) \, dx = \frac{4}{3} - 2 = -\frac{2}{3}$.
:::

## Esercizi

::: hint exr:bap-t4-t5
Usa due volte $T_{n + 1} = 2x T_n - T_{n - 1}$, partendo da $T_2 = 2x^2 - 1$ e $T_3 = 4x^3 - 3x$.
:::

::: solution exr:bap-t4-t5
1. $T_4 = 2x(4x^3 - 3x) - (2x^2 - 1) = 8x^4 - 8x^2 + 1$ e $T_5 = 2x T_4 - T_3 = 16 x^5 - 20 x^3 + 5x$.
2. $T_4(\frac{1}{2}) = \frac{1}{2} - 2 + 1 = -\frac{1}{2}$, e $\cos \frac{4\pi}{3} = -\frac{1}{2}$.
3. Da $T_4 = 8x^4 - 8x^2 + 1$ e $x^2 = \frac{1}{2}(T_0 + T_2)$ ottieni $x^4 = \frac{1}{8}(3 T_0 + 4 T_2 + T_4)$.
:::

::: hint exr:bap-zeros-t3
Gli zeri sono $\cos \frac{(2j - 1)\pi}{6}$ e gli estremi sono $\cos \frac{j \pi}{3}$.
:::

::: solution exr:bap-zeros-t3
1. Gli zeri sono $\frac{\sqrt{3}}{2}$, $0$ e $-\frac{\sqrt{3}}{2}$. Gli estremi sono $1, \frac{1}{2}, -\frac{1}{2}, -1$, dove $T_3 = 1, -1, 1, -1$.
2. $\frac{1}{4} T_3 = x^3 - \frac{3}{4} x$ è monico, e la sua norma del massimo è $\frac{1}{4} \lVert T_3 \rVert_\infty = \frac{1}{4}$.
3. $x(x^2 - 1)$ ha i suoi valori estremi in $\pm 1/\sqrt{3}$, di entità $2/(3\sqrt{3}) \approx 0.385$. Questo è circa $1.54$ volte più grande.
:::

::: hint exr:bap-ls-line
La matrice di Gram è $H_2$, e il secondo membro è $(\int_0^1 e^{x} \, dx, \int_0^1 x e^{x} \, dx) = (e - 1, 1)$. Per la parte 3, l'errore della retta minimax ha un estremo doppio dove la sua derivata si annulla.
:::

::: solution exr:bap-ls-line
1. $c_1 = 12 \bigl( 1 - \frac{1}{2}(e - 1) \bigr) = 1.6903$ e $c_0 = e - 1 - \frac{1}{2} c_1 = 0.8731$.
2. L'errore è massimo in $x = 1$, dove vale $e - 0.8731 - 1.6903 = 0.1548$.
3. L'errore $e^{x} - c - (e - 1)x$ vale $1 - c$ a entrambi gli estremi, ed è minimo in $x^* = \log(e - 1) = 0.5413$. Imponendo valori assoluti uguali e segni alterni si trova $c = 0.8941$ ed $E_1 = 0.1059$. La retta dei minimi quadrati ha un errore massimo $1.46$ volte più grande.
:::

::: hint exr:bap-check-alternation
Trova i valori estremi di ciascun errore e conta i punti in cui si alternano. Per una retta servono 3 punti, per il grado 2 ne servono 4.
:::

::: solution exr:bap-check-alternation
1. Vero. L'errore $x^2 - \frac{1}{2}$ vale $\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}$ in $-1, 0, 1$, tre punti.
2. Vero. L'errore $x^3 - \frac{3}{4} x = \frac{1}{4} T_3$ si alterna nei quattro punti estremi di $T_3$.
3. Falso. L'errore $x^2 - x$ raggiunge il suo valore estremo $-\frac{1}{4}$ solo in $\frac{1}{2}$. La retta ottimale è $x - \frac{1}{8}$, come nella @sec:bap-minimax.
:::

::: hint exr:bap-strict-convex
Supponi che $p \ne q$ siano entrambi ottimali, alla distanza $d > 0$, e applica la definizione a $(f - p)/d$ e $(f - q)/d$.
:::

::: solution exr:bap-strict-convex
1. Se $d = 0$ allora $f \in W$ e $f$ è l'unica migliore approssimazione di se stessa. Altrimenti $u = (f - p)/d$ e $v = (f - q)/d$ hanno norma $1$ e $u \ne v$. Allora $\lVert f - \frac{1}{2}(p + q) \rVert = d \lVert \frac{1}{2}(u + v) \rVert < d$, e $\frac{1}{2}(p + q) \in W$ è più vicino dell'migliore approssimazione, il che è impossibile.
2. Per la legge del parallelogramma, $\lVert \frac{1}{2}(u + v) \rVert_2^2 = 1 - \lVert \frac{1}{2}(u - v) \rVert_2^2 < 1$ per $u \ne v$ di norma $1$.
3. $\lVert 1 \rVert_\infty = \lVert x \rVert_\infty = 1$, e anche $\frac{1}{2}(1 + x)$ raggiunge $1$ in $x = 1$.
:::

::: hint exr:bap-nonhaar
Osserva l'errore in $x = 0$ e in $x = \pm 1$.
:::

::: solution exr:bap-nonhaar
1. L'errore $1 - \lvert x \rvert - cx$ vale $1$ in $x = 0$, $-c$ in $x = 1$ e $c$ in $x = -1$. È lineare su $[-1, 0]$ e su $[0, 1]$, quindi la sua norma del massimo è $\max(1, \lvert c \rvert)$.
2. Ogni $cx$ con $\lvert c \rvert \le 1$ ha errore $1$, e nessun elemento di $W$ fa meglio perché ogni elemento vale $0$ in $0$.
3. La dimostrazione di unicità prende la differenza $q$ di due migliori approssimazioni e mostra che ha troppi zeri. Per $\mathcal{P}_n$, un $q$ non nullo ha al massimo $n$ zeri. In $W$ l'elemento non nullo $x$ si annulla in $0$, che è l'unico punto estremo dell'errore, quindi non si arriva a una contraddizione. La condizione di Haar [@haar1918] vieta questo.
:::

::: hint exr:bap-legendre-rec
$\alpha_k = \langle x p_k, p_k \rangle / \langle p_k, p_k \rangle$ e $\beta_k = \langle p_k, p_k \rangle / \langle p_{k - 1}, p_{k - 1} \rangle$.
:::

::: solution exr:bap-legendre-rec
1. Per induzione $p_k$ è pari o dispari come $x^{k}$, quindi $x p_k^2$ è dispari e il suo integrale su $[-1, 1]$ è $0$.
2. $\langle 1, 1 \rangle = 2$ e $\langle x, x \rangle = \frac{2}{3}$, quindi $\beta_1 = \frac{1}{3}$ e $p_2 = x^2 - \frac{1}{3}$. Poi $\langle p_2, p_2 \rangle = \frac{2}{5} - \frac{4}{9} + \frac{2}{9} = \frac{8}{45}$, quindi $\beta_2 = \frac{4}{15}$ e $p_3 = x p_2 - \frac{4}{15} x = x^3 - \frac{3}{5} x$.
3. $P_2 = \frac{1}{2}(3x^2 - 1) = \frac{3}{2} p_2$ e $P_3 = \frac{1}{2}(5x^3 - 3x) = \frac{5}{2} p_3$.
:::

::: hint exr:bap-best-constant
Nella norma 1, considera come varia $\int \lvert f - c \rvert$ quando $c$ varia di una piccola quantità.
:::

::: solution exr:bap-best-constant
1. Nella norma del massimo la costante ottimale è $\frac{1}{2}(e + e^{-1}) = \cosh 1 \approx 1.543$, come nella @sec:bap-minimax. Nella norma 2 è la media $\frac{1}{2}(e - e^{-1}) = \sinh 1 \approx 1.175$. Nella norma 1 è $1 = e^{0}$, per la parte 2.
2. La derivata di $\int_{-1}^{1} \lvert f - c \rvert \, dx$ rispetto a $c$ è la lunghezza di $\{ f < c \}$ meno la lunghezza di $\{ f > c \}$. Si annulla quando le due lunghezze sono uguali, e $e^{x} > 1$ esattamente per $x > 0$.
3. $1 < 1.175 < 1.543$. La funzione è convessa e cresce rapidamente vicino a $x = 1$; la norma del massimo reagisce di più ai valori grandi là, la norma 1 meno.
:::

::: hint exr:bap-sqrt-line
L'errore è concavo, quindi i suoi punti di alternanza sono $0$, un punto interno e $1$.
:::

::: solution exr:bap-sqrt-line
1. Sia l'errore $\sqrt{x} - a - bx$. Valori uguali in $0$ e $1$ danno $b = 1$; l'estremo interno è dove $1/(2\sqrt{x}) = 1$, cioè in $x = \frac{1}{4}$. Allora $-a = -E$ e $\frac{1}{4} - a = E$ danno $a = E = \frac{1}{8}$.
2. Le equazioni normali $c_0 + \frac{1}{2} c_1 = \frac{2}{3}$, $\frac{1}{2} c_0 + \frac{1}{3} c_1 = \frac{2}{5}$ danno $\frac{4}{15} + \frac{4}{5} x$. Il suo errore massimo è $\frac{4}{15}$, in $x = 0$, più del doppio di $\frac{1}{8}$.
3. Con $x = t^2$ l'errore è $t - \frac{1}{8} - t^2$, con i valori $-\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}$ in $t = 0, \frac{1}{2}, 1$. Lo spazio $\operatorname{span}\{1, t^2\}$ soddisfa la condizione di Haar su $[0, 1]$, quindi anche tre punti di alternanza dimostrano che la risposta è ottimale.
:::

::: hint exr:bap-abs-coeffs
Per simmetria i coefficienti dispari si annullano. Per $k = 2m$ usa $2 \cos \theta \cos 2m\theta = \cos(2m + 1)\theta + \cos(2m - 1)\theta$ su $[0, \frac{\pi}{2}]$.
:::

::: solution exr:bap-abs-coeffs
1. $a_{2m} = \frac{2}{\pi} \int_0^{\pi/2} \bigl( \cos(2m + 1)\theta + \cos(2m - 1)\theta \bigr) d\theta = \frac{2}{\pi} \Bigl( \frac{(-1)^{m}}{2m + 1} + \frac{(-1)^{m + 1}}{2m - 1} \Bigr) = \frac{4}{\pi} \cdot \frac{(-1)^{m + 1}}{4m^2 - 1}$, e $a_0 = \frac{1}{2} \cdot \frac{4}{\pi}$.
2. Poiché $\lvert T_k \rvert \le 1$, l'errore è al più $\frac{4}{\pi} \sum_{m > M} \frac{1}{4m^2 - 1} = \frac{2}{\pi} \sum_{m > M} \Bigl( \frac{1}{2m - 1} - \frac{1}{2m + 1} \Bigr) = \frac{2}{\pi (2M + 1)}$ per $n = 2M$ oppure $2M + 1$. In $x = 0$ tutti i termini tralasciati hanno lo stesso segno, quindi la stima è raggiunta.
3. L'errore di troncamento è circa $2/(\pi n) \approx 0.64/n$, e $E_n(\lvert x \rvert) \approx 0.28/n$, quindi il troncamento perde un fattore di circa $2.3$.
:::

::: hint exr:bap-remez-exp
L'errore $e^{x} - f_n$ è vicino a $a_{n + 1} T_{n + 1}$, e $I_k(1) \approx 2^{-k}/k!$ per $k$ grande.
:::

::: solution exr:bap-remez-exp
1. Il programma stampa $E_n \cdot 2^{n} (n + 1)!$ che cala da circa $1.12$ in $n = 1$ a $1.0496$ in $n = 4$ e $1.0278$ in $n = 8$.
2. L'errore di troncamento $e^{x} - f_n$ è $a_{n + 1} T_{n + 1}$ più termini molto più piccoli, quindi quasi equioscilla negli $n + 2$ punti estremi di $T_{n + 1}$ con entità $a_{n + 1}$. Per la @prop:bap-de-la-vallee-poussin, $E_n$ è vicino a $a_{n + 1} = 2 I_{n + 1}(1) \approx 2^{-n}/(n + 1)!$, e il rapporto tende a $1$.
3. Il rapporto tra l'errore di interpolazione ed $E_n$ tende a $2$, come mostra l'output nella @sec:bap-near-best.
:::

::: hint exr:bap-weak-alternation
Per la parte 1, la somma è la differenza divisa $q[x_0, \dots, x_n]$. Per la parte 3, applica il risultato a $2^{1 - n} T_n - p$ negli $n + 1$ punti estremi di $T_n$.
:::

::: solution exr:bap-weak-alternation
1. La forma di Lagrange dà $q[x_0, \dots, x_n] = \sum_j q(x_j)/\ell'(x_j)$, il coefficiente direttivo dell'interpolante di grado $n$. Tale interpolante è $q$ stesso, di grado inferiore a $n$, quindi la somma è $0$.
2. $\ell'(x_j) = \prod_{i \ne j} (x_j - x_i)$ ha $n - j$ fattori negativi, quindi il suo segno è $(-1)^{n - j}$. Allora ogni termine $q(x_j)/\ell'(x_j)$ ha il segno di $(-1)^{n}$ oppure è $0$. La somma è $0$, quindi ogni termine è $0$ e $q$ ha $n + 1$ zeri. Quindi $q = 0$.
3. Sia $p$ monico di grado $n$ con $\lVert p \rVert_\infty \le 2^{1 - n}$ e sia $q = 2^{1 - n} T_n - p \in \mathcal{P}_{n - 1}$. Nei punti estremi $\cos(j\pi/n)$, in ordine crescente, $T_n$ assume i valori $\pm 1$ con segni alterni, quindi $\pm (-1)^{j} q(x_j) = 2^{1 - n} \mp (-1)^{j} p(x_j) \ge 0$ con un segno fisso. La parte 2 dà $q = 0$.
4. Siano $p^*$ e $p$ le migliori approssimazioni e sia $f - p^*$ uguale a $\sigma (-1)^{j} E_n(f)$ in $x_0 < \dots < x_{n + 1}$. Allora $q = p - p^* \in \mathcal{P}_n$ soddisfa $\sigma (-1)^{j} q(x_j) = E_n(f) - \sigma (-1)^{j} (f - p)(x_j) \ge 0$. La parte 2 con $n + 1$ al posto di $n$ dà $q = 0$.
:::

::: hint exr:bap-gauss-nodes
Per la parte 1, prendi $w_j = \int_a^b \ell_j \, w \, dx$ con la base di Lagrange sugli zeri. Per la parte 2, scrivi $q = s p_n + r$ con $s, r \in \mathcal{P}_{n - 1}$.
:::

::: solution exr:bap-gauss-nodes
1. Ogni $q \in \mathcal{P}_{n - 1}$ coincide con il suo interpolante $\sum_j q(x_j) \ell_j$, quindi $\int q w = \sum_j q(x_j) \int \ell_j w$.
2. Ponendo $q = s p_n + r$, l'integrale $\int s p_n w$ vale $0$ perché $p_n$ è ortogonale a $\mathcal{P}_{n - 1}$. Inoltre $q(x_j) = r(x_j)$, poiché $p_n(x_j) = 0$. Quindi $\int q w = \int r w = \sum_j w_j r(x_j) = \sum_j w_j q(x_j)$.
3. $\ell_j^2 \in \mathcal{P}_{2n - 2}$ e $\ell_j(x_i) = 0$ per $i \ne j$, quindi $w_j = \sum_i w_i \ell_j(x_i)^2 = \int \ell_j^2 w \, dx > 0$.
:::

::: hint exr:bap-hilbert-cond
Per la parte 2, poni $x = \frac{1}{2}(1 + t)$ e usa il @thm:bap-chebyshev-minimal su $[-1, 1]$.
:::

::: solution exr:bap-hilbert-cond
1. $\lambda_{\max} \ge e_0^{\mathsf T} H_n e_0 = 1$, e il quoziente di Rayleigh di qualsiasi $c$ è compreso tra $\lambda_{\min}$ e $\lambda_{\max}$.
2. Un polinomio monico di grado $m$ in $x$ è $2^{-m}$ volte un polinomio monico in $t$, quindi la norma minima è $2^{-m} \cdot 2^{1 - m} = 2 \cdot 4^{-m}$. Con $m = n - 1$ questa è $2 \cdot 4^{1 - n}$.
3. Per questi coefficienti $c^{\mathsf T} H_n c = \int_0^1 p^2 \, dx \le 4 \cdot 16^{1 - n}$, e $c^{\mathsf T} c \ge 1$ perché il coefficiente direttivo è $1$. Quindi $\lambda_{\min} \le 64/16^{n}$ e $\kappa_2(H_n) \ge 16^{n}/64$. Per $n = 10$ questo dà $1.7 \cdot 10^{10}$, contro il valore vero $1.6 \cdot 10^{13}$; la crescita vera per riga è vicina a $33$ per $n = 10$, non $16$.
:::

::: hint exr:bap-bv-one
Integra $f' = \sum b_k T_k$ termine per termine usando l'identità, oppure integra l'@eq:bap-cheb-coeff per parti in $\theta$.
:::

::: solution exr:bap-bv-one
1. L'integrazione per parti nell'@eq:bap-cheb-coeff dà $a_k = \frac{2}{\pi k} \int_0^{\pi} f'(\cos \theta) \sin \theta \sin k\theta \, d\theta$, poiché i termini di frontiera si annullano. Con $2 \sin \theta \sin k\theta = \cos(k - 1)\theta - \cos(k + 1)\theta$ ciò diventa $(b_{k - 1} - b_{k + 1})/(2k)$ per $k \ge 2$.
2. Il caso $\nu = 0$ dà $\lvert b_j \rvert \le 2V/(\pi j)$, quindi $\lvert a_k \rvert \le \frac{V}{\pi k} \Bigl( \frac{1}{k - 1} + \frac{1}{k + 1} \Bigr) = \frac{2V}{\pi (k^2 - 1)}$.
3. Per $\lvert x \rvert$, $f' = \operatorname{sign} x$ e $V = 2$, quindi la stima è $4/(\pi (k^2 - 1))$. Per l'@exr:bap-abs-coeffs questa è esattamente $\lvert a_k \rvert$ per $k$ pari.
:::
