---
title: "Collegamento: densità di variabili trasformate"
source: content/N6-measure/11-change-of-variables-rn/06-cvar-link-p1.md
source_hash: "1ea10253"
translator: agent
reviewed_by: ""
---

P1 ha trovato la densità di $T(X, Y)$ per un cambio di variabili nel piano (@thm:jd-change-of-variables), la densità di una somma come convoluzione (@thm:convolution-density) e il metodo di Box-Muller (@thm:box-muller). Questa sezione dimostra tutti e tre risultati con il @thm:cvar-change-of-variables, in ogni dimensione.

## La densità di $\varphi(X)$ {#sec:cvar-probability link=P1}

Un [[random-vector|vettore casuale]] $X$ in $\mathbb{R}^n$ ha la [[joint-density|densità]] $f$ quando $\mathbb{P}(X \in B) = \int_B f \, dm$ per ogni insieme di Borel $B$. Le scatole formano un π-sistema che genera gli insiemi di Borel, quindi per la @prop:salg-sigma-finite-uniqueness basta che questo valga per le scatole, come nella @def:joint-density.

::: proposition prop:cvar-density (Densità di un vettore trasformato)
Siano $U, V \subseteq \mathbb{R}^n$ aperti, sia $\varphi : U \to V$ un diffeomorfismo di classe $C^1$ e sia $X$ con densità $f$ nulla fuori da $U$. Allora $Y = \varphi(X)$ ha densità
$$ g(y) = f(\varphi^{-1}(y)) \, |\det D\varphi^{-1}(y)| \quad (y \in V) , \qquad g = 0 \text{ fuori da } V . $$
:::

::: proof
Poiché $f = 0$ fuori da $U$, si ha $\mathbb{P}(X \notin U) = 0$. Quindi $X \in U$ quasi certamente e $Y = \varphi(X)$ è definito quasi certamente. Sia $\psi = \varphi^{-1}$ e sia $B$ un insieme di Borel. Allora $\mathbb{P}(Y \in B) = \mathbb{P}(X \in \psi(B \cap V)) = \int_U f \, \mathbf{1}_{\psi(B \cap V)} \, dm$. Applica l'@eq:cvar-cov al diffeomorfismo $\psi : V \to U$. Poiché $\mathbf{1}_{\psi(B \cap V)} \circ \psi = \mathbf{1}_{B \cap V}$, l'integrale vale $\int_{B \cap V} (f \circ \psi) |\det D\psi| \, dm = \int_B g \, dm$.
:::

Siano $X$ e $Y$ [[independent-random-variables|indipendenti]] con densità $f_X$ e $f_Y$. Il vettore $(X, Y)$ ha densità $f_X(x) f_Y(y)$ per il @thm:independence-product-density. L'applicazione lineare $\varphi(x, y) = (x + y, y)$ ha $\det D\varphi = 1$ e inversa $(s, y) \mapsto (s - y, y)$. Quindi $(X + Y, Y)$ ha densità $f_X(s - y) f_Y(y)$ e per il teorema di Tonelli $X + Y$ ha densità
$$ f_{X+Y}(s) = \int_{\mathbb{R}} f_X(s - y) f_Y(y) \, dy = (f_X * f_Y)(s) , $$
la [[convolution|convoluzione]] della @def:fub-convolution. Questo dimostra il @thm:convolution-density per tutte le densità.

::: proposition prop:cvar-box-muller (Il metodo di Box-Muller)
Siano $U_1$ e $U_2$ indipendenti e uniformi su $(0, 1)$ e poni
$$ X = \sqrt{-2 \ln U_1} \, \cos(2\pi U_2) , \qquad Y = \sqrt{-2 \ln U_1} \, \sin(2\pi U_2) . $$
Allora $X$ e $Y$ sono indipendenti e [[standard-normal-distribution|normali standard]].
:::

::: proof
L'applicazione $\varphi(u_1, u_2) = \sqrt{-2 \ln u_1} \, (\cos 2\pi u_2, \sin 2\pi u_2)$ è l'applicazione polare $P$ seguita da $(u_1, u_2) \mapsto (\sqrt{-2 \ln u_1}, 2\pi u_2)$. Dunque è un diffeomorfismo di classe $C^1$ di $(0, 1)^2$ sul piano privato della semiretta $\{ (x, 0) : x \ge 0 \}$, con inversa $u_1 = e^{-(x^2 + y^2)/2}$. Ponendo $\rho = \sqrt{-2 \ln u_1}$ si ha $\frac{d\rho}{du_1} = -\frac{1}{\rho u_1}$, quindi
$$ \det D\varphi(u_1, u_2) = \rho \cdot \Big( -\frac{1}{\rho u_1} \Big) \cdot 2\pi = -\frac{2\pi}{u_1} . $$
La densità di $(U_1, U_2)$ vale $1$ su $(0, 1)^2$. Per la @prop:cvar-density, $(X, Y)$ ha densità $\frac{u_1}{2\pi} = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$ a meno di una semiretta di misura nulla. È il prodotto di due densità normali standard, quindi $X$ e $Y$ sono indipendenti e normali standard per il @thm:independence-product-density.
:::

La @fig:cvar-box-muller mostra l'applicazione su $300$ punti.

::: figure fig:cvar-box-muller {fig=n6-cvar-box-muller width=0.9}
A sinistra: $300$ punti $(u_1, u_2)$, uniformi nel quadrato unitario, con le rette $u_1 = \frac12$ e $u_2 = \frac18$. A destra: le loro immagini tramite l'applicazione di Box-Muller. La retta $u_1 = \frac12$ va nella circonferenza di raggio $\sqrt{2 \ln 2} \approx 1.18$ e la retta $u_2 = \frac18$ nella semiretta $y = x > 0$. I punti con $u_1 > \frac12$ cadono dentro la circonferenza.
:::

::: check chk:cvar-link-p1
1. Sia $X$ uniforme su $(0, 1)$. Trova la densità di $Y = e^X$.
2. Siano $X$ e $Y$ indipendenti e uniformi su $(0, 1)$. Trova la densità di $X + Y$.
3. Nel metodo di Box-Muller, trova $\mathbb{P}(X^2 + Y^2 \le 2 \ln 2)$.
:::
