---
title: La funzione di Weierstrass
source: content/N5-complex-analysis/13-elliptic/03-ell-weierstrass-p.md
source_hash: "4d7f0aab"
translator: agent
reviewed_by: ""
---

Una funzione ellittica non costante ha ordine almeno $2$. La scelta più semplice è un polo doppio in ogni punto del reticolo con parte principale $1/(z - \omega)^2$ e residuo nullo. La somma $\sum_\omega (z - \omega)^{-2}$ non converge, ma una piccola correzione la rende convergente. In tutta la sezione, $\Lambda$ è un reticolo, $h$ è il numero dell'@eq:ell-height e $\sum'$ indica una somma su $\omega \in \Lambda \setminus \{ 0 \}$.

## Somme sul reticolo

::: proposition prop:ell-lattice-sum (Convergenza delle somme sul reticolo)
La serie $\sum'_{\omega \in \Lambda} |\omega|^{-s}$ converge per $s > 2$ e diverge per $s \le 2$. Per $s > 2$ e $N \ge 1$,
$$ \sum_{\max(|m|, |n|) > N} |m \omega_1 + n \omega_2|^{-s} \le \frac{8}{(s - 2) \, h^s N^{s - 2}} . $$ {#eq:ell-tail}
:::

::: proof
Raggruppiamo i punti del reticolo in strati: lo strato $k \ge 1$ contiene gli $8k$ punti $m \omega_1 + n \omega_2$ con $\max(|m|, |n|) = k$. Nello strato $k$ si ha $|\omega| \ge h k$ per il @lem:ell-lattice-bound, e $|\omega| \le k (|\omega_1| + |\omega_2|) = C k$. Quindi lo strato $k$ contribuisce con un valore tra $8k (C k)^{-s}$ e $8k (h k)^{-s}$. La somma di $k^{1 - s}$ converge esattamente quando $s > 2$. Per la coda, $\sum_{k > N} k^{1-s} \le \int_N^\infty x^{1 - s} \, dx = \frac{N^{2 - s}}{s - 2}$, e questo dà l'@eq:ell-tail.
:::

::: lean prop:ell-lattice-sum
:::

## La definizione

::: definition def:ell-wp (Funzione di Weierstrass)
La **funzione ℘ di Weierstrass** del reticolo $\Lambda$ è
$$ \wp(z) = \frac{1}{z^2} + {\sum_{\omega \in \Lambda}}' \left( \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \right) . $$ {#eq:ell-wp}
Quando è necessario precisare il reticolo, scriviamo $\wp(z; \Lambda)$.
:::

::: lean def:ell-wp
:::

Le costanti sottratte $1/\omega^2$ rendono i termini piccoli. Per $|\omega| \ge 2|z|$,
$$ \left| \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \right| = \frac{|z| \, |2\omega - z|}{|\omega|^2 \, |z - \omega|^2} \le \frac{|z| \cdot \frac52 |\omega|}{|\omega|^2 \cdot \frac14 |\omega|^2} = \frac{10 |z|}{|\omega|^3} . $$ {#eq:ell-wp-term}
Fissato $R > 0$, solo un numero finito di $\omega$ soddisfa $|\omega| < 2R$. Per gli altri, l'@eq:ell-wp-term limita i termini su $\bar D(0, R)$ con $10R / |\omega|^3$, e queste stime hanno somma finita per la @prop:ell-lattice-sum. Per il criterio di Weierstrass (@prop:nsp-m-test), la serie privata di questi termini converge uniformemente su $\bar D(0, R)$ a una funzione olomorfa (@thm:cif-weierstrass). I termini esclusi, in numero finito, sono funzioni razionali con poli doppi nei loro punti del reticolo.

Quindi $\wp$ è meromorfa su $\mathbb{C}$. Ha un polo doppio in ogni punto del reticolo, con parte principale $(z - \omega)^{-2}$, e nessun altro polo. Per lo stesso teorema possiamo derivare termine a termine:
$$ \wp'(z) = -2 \sum_{\omega \in \Lambda} \frac{1}{(z - \omega)^3} , $$ {#eq:ell-wp-prime}
dove ora la somma è estesa a tutto $\Lambda$ e converge assolutamente per la @prop:ell-lattice-sum.

## Periodicità

::: theorem thm:ell-wp-elliptic (℘ è ellittica)
La funzione $\wp$ è pari ed ellittica rispetto a $\Lambda$, di ordine $2$. La sua derivata $\wp'$ è dispari ed ellittica rispetto a $\Lambda$, di ordine $3$.
:::

::: proof
L'applicazione $\omega \mapsto -\omega$ è una biiezione di $\Lambda \setminus \{ 0 \}$, e la serie @eq:ell-wp converge assolutamente, quindi i suoi termini possono essere riordinati. Sostituendo $z$ con $-z$ e $\omega$ con $-\omega$, ogni termine si trasforma in se stesso, poiché $(-z + \omega)^2 = (z - \omega)^2$. Quindi $\wp(-z) = \wp(z)$, e derivando si ottiene $\wp'(-z) = -\wp'(z)$.

L'applicazione $\omega \mapsto \omega - \omega_1$ è una biiezione di $\Lambda$, quindi l'@eq:ell-wp-prime dà $\wp'(z + \omega_1) = \wp'(z)$. Allo stesso modo $\wp'(z + \omega_2) = \wp'(z)$, dunque $\wp'$ è ellittica.

Allora $\wp(z + \omega_1) - \wp(z)$ ha derivata $0$ sull'insieme connesso $\mathbb{C} \setminus \Lambda$, quindi è una costante $c$. In $z = -\omega_1/2$, che non è un punto del reticolo, si ottiene $c = \wp(\omega_1/2) - \wp(-\omega_1/2) = 0$, poiché $\wp$ è pari. Lo stesso ragionamento vale per $\omega_2$. In ogni parallelogramma fondamentale $\wp$ ha un polo doppio e $\wp'$ un polo triplo, quindi i loro ordini sono $2$ e $3$.
:::

::: lean thm:ell-wp-elliptic
:::

La @fig:ell-wp-real mostra $\wp$ per il reticolo quadrato $\mathbb{Z} + \mathbb{Z} i$ su due rette orizzontali. Sull'asse reale $\wp$ è reale, poiché il reticolo è simmetrico rispetto alla coniugazione complessa e quindi $\wp(\bar z) = \overline{\wp(z)}$. Sulla retta $\operatorname{Im} z = \frac12$ è reale anch'essa, poiché $\overline{\wp(x + \frac{i}{2})} = \wp(x - \frac{i}{2}) = \wp(x + \frac{i}{2})$ per periodicità.

::: figure fig:ell-wp-real {fig=n5-ell-wp-real width=1}
La funzione $\wp$ del reticolo $\mathbb{Z} + \mathbb{Z} i$. A sinistra: su $(0, 1)$ decresce da $+\infty$ a $e_1 = \wp(\frac12) \approx 6.8752$ e poi cresce di nuovo. A destra: sulla retta per $\frac{i}{2}$ cresce da $e_3 = \wp(\frac{i}{2}) = -e_1$ a $e_2 = \wp(\frac{1 + i}{2}) = 0$ e poi decresce.
:::

I valori $e_1$, $e_2$, $e_3$ nella figura sono i valori di $\wp$ nei tre semiperiodi $\frac{\omega_1}{2}$, $\frac{\omega_1 + \omega_2}{2}$, $\frac{\omega_2}{2}$. Svolgono un ruolo centrale nella @sec:ell-differential-equation. La @fig:ell-wp-levels mostra $|\wp|$ su un parallelogramma fondamentale di un reticolo obliquo. Per il @thm:ell-zeros-poles, $\wp$ vi ha due zeri, contati con molteplicità. Poiché $\wp$ è pari, gli zeri sono $z_0$ e $-z_0$ modulo $\Lambda$.

::: figure fig:ell-wp-levels {fig=n5-ell-wp-levels width=0.6}
Curve di livello di $\log |\wp|$ per il reticolo con base $1$ e $0.4 + 1.1i$, sul parallelogramma dei punti $s\omega_1 + t\omega_2$ con $|s|, |t| \le \frac12$. Il polo doppio è in $0$ e i due zeri sono in $\pm z_0$. Nei tre semiperiodi (vuoti) $\wp' = 0$.
:::

## Serie di Eisenstein e serie di Laurent

::: definition def:ell-eisenstein (Serie di Eisenstein)
Per un intero $k \ge 3$ la **serie di Eisenstein** di peso $k$ del reticolo $\Lambda$ è
$$ G_k(\Lambda) = {\sum_{\omega \in \Lambda}}' \frac{1}{\omega^k} . $$ {#eq:ell-eisenstein}
:::

::: lean def:ell-eisenstein
:::

La serie converge assolutamente per la @prop:ell-lattice-sum. Per $k$ dispari i termini corrispondenti a $\omega$ e $-\omega$ si cancellano, quindi $G_k = 0$. Un cambio di scala moltiplica la serie per una potenza: $G_k(c\Lambda) = c^{-k} G_k(\Lambda)$ per $c \ne 0$.

::: proposition prop:ell-wp-laurent (La serie di Laurent di ℘)
Sia $r = \min \{ |\omega| : \omega \in \Lambda, \omega \ne 0 \}$. Per $0 < |z| < r$,
$$ \wp(z) = \frac{1}{z^2} + \sum_{n = 1}^{\infty} (2n + 1) \, G_{2n + 2} \, z^{2n} = \frac{1}{z^2} + 3 G_4 z^2 + 5 G_6 z^4 + 7 G_8 z^6 + \cdots . $$ {#eq:ell-wp-laurent}
:::

::: proof
Per $|z| < |\omega|$ la serie geometrica dà $\frac{1}{(1 - u)^2} = \sum_{k \ge 0} (k + 1) u^k$ con $u = z/\omega$, quindi
$$ \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} = \frac{1}{\omega^2} \left( \frac{1}{(1 - z/\omega)^2} - 1 \right) = \sum_{k = 1}^{\infty} (k + 1) \frac{z^k}{\omega^{k + 2}} . $$
Fissiamo $z$ con $|z| = \rho < r$. La doppia serie $\sum'_\omega \sum_k (k + 1) \rho^k |\omega|^{-k-2}$ converge. Infatti $|\omega|^{-k-2} \le r^{-k+1} |\omega|^{-3}$ per $k \ge 1$, e sia $\sum_k (k + 1)(\rho/r)^k$ sia $\sum'_\omega |\omega|^{-3}$ convergono. Quindi possiamo sommare prima su $\omega$, e questo dà il coefficiente $(k + 1) G_{k + 2}$ di $z^k$. I valori dispari di $k$ scompaiono, poiché allora $G_{k + 2} = 0$.
:::

::: lean prop:ell-wp-laurent
:::

Il termine costante della serie è $0$. Questo fissa la costante additiva che il @cor:ell-same-poles lascia indeterminata: $\wp$ è l'unica funzione ellittica con parti principali $(z - \omega)^{-2}$ e con $\wp(z) - z^{-2} \to 0$ per $z \to 0$.

::: check chk:ell-wp
(a) Scrivi la serie di Laurent di $\wp'$ in $0$ fino al termine con $z^3$. (b) Dimostra che $\wp(iz; \Lambda) = -\wp(z; \Lambda)$ quando $i\Lambda = \Lambda$, come per il reticolo quadrato. Deduci che $G_6(\mathbb{Z} + \mathbb{Z} i) = 0$ e $e_2 = 0$ nella @fig:ell-wp-real.
:::
