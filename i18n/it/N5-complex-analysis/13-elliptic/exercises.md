---
title: Esercizi
source: content/N5-complex-analysis/13-elliptic/exercises.md
source_hash: "ac422f57"
translator: agent
reviewed_by: ""
---

::: exercise exr:ell-periods-orders {level=1}
Trova l'ordine di ciascuna funzione ellittica per $\Lambda$: (a) $\wp^2$; (b) $\wp'^2$; (c) $\wp(2z)$; (d) $\frac{1}{\wp - e_1}$; (e) $\wp(z) + \wp(z + \frac{\omega_1}{2})$. In ogni caso indica i poli in un parallelogramma fondamentale.
:::

::: exercise exr:ell-laurent {level=1}
Per il reticolo quadrato $\mathbb{Z} + \mathbb{Z} i$, usa $g_2 = 4 e_1^2 \approx 189.07$ dal @chk:ell-differential-equation e $G_6 = 0$ per scrivere la serie di Laurent di $\wp$ in $0$ fino al termine con $z^4$. Stima $\wp(0.1)$ e limita il termine successivo con l'@exr:ell-g8.
:::

::: exercise exr:ell-real-cubics {level=1}
Per ciascuna cubica calcola $g_2^3 - 27 g_3^2$, stabilisci se definisce una curva ellittica e disegna i suoi punti reali: (a) $y^2 = 4x^3 - 4x$; (b) $y^2 = 4x^3 - 4$; (c) $y^2 = 4x^3$. Per (c), trova il punto singolare e dimostra che $t \mapsto (t^{-2}, -2t^{-3})$ manda $\mathbb{C} \setminus \{ 0 \}$ sugli altri punti della curva.
:::

::: exercise exr:ell-half-period-shift {level=2}
Dimostra che
$$ \wp \left( z + \frac{\omega_1}{2} \right) - e_1 = \frac{(e_1 - e_2)(e_1 - e_3)}{\wp(z) - e_1} . $$
Confronta gli zeri e i poli dei due membri, e valuta in $z = \frac{\omega_2}{2}$.
:::

::: exercise exr:ell-duplication {level=2}
Usa l'@eq:ell-duplication e l'@eq:ell-wp-second per dimostrare
$$ \wp(2z) = \frac{\wp^4 + \frac12 g_2 \wp^2 + 2 g_3 \wp + \frac{1}{16} g_2^2}{4 \wp^3 - g_2 \wp - g_3} , \qquad \wp = \wp(z) . $$
Verifica l'ordine di entrambi i membri con l'@exr:ell-periods-orders.
:::

::: exercise exr:ell-agm-quadratic {level=2}
Dimostra l'@eq:ell-agm-quadratic. Per $a = \sqrt 2$ e $b = 1$, dimostra che $a_n - b_n \le 8 \, (\frac{\sqrt2 - 1}{8})^{2^n}$, e trova quanti passi servono per calcolare $M(\sqrt 2, 1)$ con $100$ cifre.
:::

::: exercise exr:ell-pendulum-90 {level=2}
Un pendolo oscilla con ampiezza $\theta_0 = 90^\circ$. Calcola $M(1, \frac{1}{\sqrt 2})$ con sei cifre a mano usando l'@eq:ell-agm, e poi $K(\frac{1}{\sqrt 2})$ e il rapporto $T/T_0$. Dai $T$ e $T_0$ per $L = 1$ m e $g = 9.81$ m/s².
:::

::: exercise exr:ell-g8 {level=2}
Confronta i coefficienti di $z^4$ in entrambi i membri dell'@eq:ell-wp-second, e dimostra che $G_8 = \frac37 G_4^2$. Spiega perché ogni $G_{2k}$ con $k \ge 4$ è un polinomio in $G_4$ e $G_6$ a coefficienti razionali.
:::

::: exercise exr:ell-j-real {level=2}
(a) Dimostra che $g_2(\bar\Lambda) = \overline{g_2(\Lambda)}$ e $g_3(\bar\Lambda) = \overline{g_3(\Lambda)}$, dove $\bar\Lambda$ è l'insieme dei coniugati. (b) Dimostra che $\bar\Lambda_\tau = \Lambda_\tau$ per $\tau$ sull'asse immaginario e per $\operatorname{Re} \tau = \pm \frac12$, e che $\bar\Lambda_\tau = \tau^{-1} \Lambda_\tau$ per $|\tau| = 1$. (c) Deduci che $j$ è reale sul bordo di $F$ e sull'asse immaginario.
:::

::: exercise exr:ell-legendre {level=3}
Sia $\zeta(z) = \frac1z + \sum_{\omega \ne 0} \left( \frac{1}{z - \omega} + \frac{1}{\omega} + \frac{z}{\omega^2} \right)$, la *funzione zeta di Weierstrass*. (a) Dimostra che la serie converge localmente uniformemente su $\mathbb{C} \setminus \Lambda$ e che $\zeta' = -\wp$. (b) Dimostra che $\zeta(z + \omega_k) - \zeta(z)$ è una costante $\eta_k$ per $k = 1, 2$. (c) Con $\operatorname{Im}(\omega_2/\omega_1) > 0$, integra $\zeta$ lungo un parallelogramma come nella @fig:ell-parallelogram-contour, e dimostra la relazione di Legendre $\eta_1 \omega_2 - \eta_2 \omega_1 = 2\pi i$. (d) Deduci che $\wp$ non ha primitiva ellittica.
:::

::: exercise exr:ell-period-group {level=3}
Sia $G$ un sottogruppo discreto di $\mathbb{C}$. Dimostra che $G$ è $\{ 0 \}$, un gruppo $\mathbb{Z} \omega$ con $\omega \ne 0$, oppure un reticolo. (Sia $\omega_1 \in G \setminus \{ 0 \}$ di modulo minimo. Se $G \not\subseteq \mathbb{R}\omega_1$, prendi $\omega_2 \in G \setminus \mathbb{R}\omega_1$ di modulo minimo, e dimostra che un punto di $G$ nel parallelogramma generato da $\omega_1$ e $\omega_2$ è un vertice.)
:::

::: exercise exr:ell-rectangle {level=3}
Sia $\omega_1 > 0$ e $\omega_2 \in i\mathbb{R}$ con $\operatorname{Im} \omega_2 > 0$, e sia $R$ il rettangolo aperto con vertici $0$, $\frac{\omega_1}{2}$, $\frac{\omega_1 + \omega_2}{2}$, $\frac{\omega_2}{2}$. Dimostra che $\wp$ manda $R$ in modo biunivoco sul semipiano inferiore. Usa $\wp(\bar z) = \overline{\wp(z)}$, $\wp(-z) = \wp(z)$ e l'ordine di $\wp$. Confronta con l'applicazione di un rettangolo su un semipiano nell'@alg:conf-schwarz-christoffel.
:::

::: exercise exr:ell-group-law {level=4 source=mckeanmoll1997}
(a) Dimostra l'@eq:ell-group-law nei casi che il @thm:ell-addition non tratta: $w \equiv z$ con la retta tangente, $w \equiv -z$ con la retta verticale, e $w \equiv 0$. (b) Deduci che la costruzione con la corda rende $E$ un gruppo abeliano. (c) Sulla curva $y^2 = 4x^3 - 4x + 4$ siano $P = (0, 2)$ e $Q = (1, 2)$. Calcola $(P + P) + Q$ e $P + (P + Q)$ con le formule della costruzione con la corda, e verifica che coincidono.
:::

::: exercise exr:ell-lemniscate {level=4 source=abel1827b}
L'arco della lemniscata $(x^2 + y^2)^2 = x^2 - y^2$ dall'origine a un punto a distanza $r$ dall'origine ha lunghezza $u = \int_0^r \frac{dt}{\sqrt{1 - t^4}}$. Scrivi $r = \operatorname{sl}(u)$ per la funzione inversa su $[0, \frac{\varpi}{2}]$, con $\varpi$ dall'@exr:conf-lemniscate. (a) Sostituisci $t = s^{-1/2}$ e dimostra che $\operatorname{sl}(u)^2 = 1/\wp(u)$, dove $\wp$ ha $g_2 = 4$ e $g_3 = 0$. (b) Dimostra che il reticolo di questa $\wp$ è $\mathbb{Z}\varpi + \mathbb{Z} i\varpi$ e che $\varpi = \pi / M(\sqrt2, 1)$. (c) Usa l'@exr:ell-duplication per dimostrare che $\operatorname{sl}(\frac{\varpi}{4})^2 = \sqrt 2 - 1$. Quindi il punto che dimezza l'arco del primo quarto è costruibile con riga e compasso.
:::

::: exercise exr:ell-wp-compute {level=2 compute=true}
Esegui il programma dell'@alg:ell-wp per $\omega_1 = 1$, $\omega_2 = 0.4 + 1.1i$ e $z = 0.3 + 0.2i$ con $n = 25, 50, 100, 200$. Calcola $g_2$ e $g_3$ con lo stesso taglio, e stampa $|\wp'^2 - 4\wp^3 + g_2\wp + g_3|$. Quanto rapidamente decresce al crescere di $n$? Verifica che $\wp'$ è quasi nullo nei tre semiperiodi.
:::

::: exercise exr:ell-lean {level=2 lean=true}
In Mathlib un reticolo è dato da un `PeriodPair` `L`, e `L.weierstrassP` e `L.derivWeierstrassP` sono $\wp$ e $\wp'$. Dimostra che $\wp$ è pari, e che $\wp'(\frac{\omega_1}{2}) = 0$, come nella dimostrazione della @prop:ell-distinct-roots. Usa `PeriodPair.weierstrassP_neg`, `PeriodPair.derivWeierstrassP_neg` e `PeriodPair.derivWeierstrassP_add_coe`.
:::

::: lean exr:ell-lean
:::
