---
title: Regioni elementari
source: content/N2-multivariable-calculus/13-green/02-green-elementary.md
source_hash: "da6070b4"
translator: agent
reviewed_by: ""
---

Nel Capitolo 10 abbiamo integrato su regioni comprese tra due grafici, sia grafici rispetto all'asse $x$ sia grafici rispetto all'asse $y$. La dimostrazione dell'ultima sezione funziona per una regione di entrambi i tipi.

::: definition def:elementary-region (Regione elementare)
Un insieme $D \subseteq \mathbb{R}^2$ è una **regione elementare** se soddisfa le tre proprietà seguenti.

1. $D = \{ (x, y) : a \le x \le b, \ \varphi_1(x) \le y \le \varphi_2(x) \}$ per funzioni continue $\varphi_1 \le \varphi_2$ su $[a, b]$.
2. $D = \{ (x, y) : c \le y \le d, \ \psi_1(y) \le x \le \psi_2(y) \}$ per funzioni continue $\psi_1 \le \psi_2$ su $[c, d]$.
3. Il bordo di $D$ è una curva chiusa di classe $C^1$ a tratti.
:::

::: lean def:elementary-region
:::

Un disco, un triangolo, un rettangolo e la regione compresa tra i grafici di $y = x^2$ e $y = x$ per $0 \le x \le 1$ sono regioni elementari. La @fig:green-elementary mostra l'ultima descritta in entrambi i modi. Una corona circolare non lo è, perché una retta verticale che passa per il buco l'incontra in due segmenti.

::: figure fig:green-elementary {fig=n2-green-elementary width=0.95}
La regione $D$ compresa tra $y = x^2$ e $y = x$ per $0 \le x \le 1$, descritta in due modi. A sinistra è la regione tra i grafici di $\varphi_1(x) = x^2$ e $\varphi_2(x) = x$, tagliata da strisce verticali. A destra è la regione tra i grafici di $\psi_1(y) = y$ e $\psi_2(y) = \sqrt{y}$ rispetto all'asse $y$, tagliata da strisce orizzontali. In entrambi i disegni il bordo è percorso in senso antiorario.
:::

::: theorem thm:green-elementary (Teorema di Green per una regione elementare) {lean="none: the proof needs line integrals over the graphs that bound an elementary region, and it is long"}
Sia $D$ una regione elementare, sia $U$ un insieme aperto che contiene $D$ e sia $\mathbf{F} = (P, Q)$ un campo vettoriale di classe $C^1$ su $U$. Allora
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
:::

::: proof
Come per il rettangolo, dimostriamo le due formule dell'@eq:green-two-halves con $D$ al posto di $R$.

Usiamo la prima descrizione di $D$ per l'integrale di $P \, dx$. Il bordo orientato positivamente è formato da quattro pezzi. Vengono prima il grafico $C_1$ di $\varphi_1$ da sinistra a destra e il segmento $C_2$ sulla retta $x = b$ verso l'alto. Vengono poi il grafico $C_3$ di $\varphi_2$ da destra a sinistra e il segmento $C_4$ sulla retta $x = a$ verso il basso. Un segmento può essere un solo punto, come ai due estremi nella @fig:green-elementary, e allora non dà nulla. Su $C_2$ e $C_4$ la coordinata $x$ è costante, quindi danno 0.

Sia $(x(t), y(t))$ per $\alpha \le t \le \beta$ una parametrizzazione di classe $C^1$ a tratti di $C_1$, con $x(\alpha) = a$ e $x(\beta) = b$. I punti stanno sul grafico di $\varphi_1$, quindi $y(t) = \varphi_1(x(t))$. La funzione $g(u) = P(u, \varphi_1(u))$ è continua su $[a, b]$. La regola di sostituzione di N1 (@thm:substitution), applicata a ciascun pezzo in cui la parametrizzazione è di classe $C^1$, dà
$$ \int_{C_1} P \, dx = \int_\alpha^\beta g(x(t)) \, x'(t) \, dt = \int_a^b P(u, \varphi_1(u)) \, du . $$
 Allo stesso modo $C_3$ è percorso da $u = b$ a $u = a$ e dà $-\int_a^b P(u, \varphi_2(u)) \, du$. Per ogni $u$ il teorema fondamentale del calcolo in $y$ dà $P(u, \varphi_2(u)) - P(u, \varphi_1(u)) = \int_{\varphi_1(u)}^{\varphi_2(u)} \partial P / \partial y \, (u, y) \, dy$. Quindi per il teorema di Fubini per una regione (@thm:fubini-region)
$$ \int_{\partial D} P \, dx = -\int_a^b \int_{\varphi_1(u)}^{\varphi_2(u)} \frac{\partial P}{\partial y}(u, y) \, dy \, du = -\iint_D \frac{\partial P}{\partial y} \, dA . $$

Per l'integrale di $Q \, dy$ usiamo la seconda descrizione. Ora il bordo è formato dal grafico di $\psi_2$ verso l'alto, da un segmento orizzontale a $y = d$, dal grafico di $\psi_1$ verso il basso e da un segmento orizzontale a $y = c$. È la stessa curva chiusa con lo stesso verso, solo tagliata in pezzi diversi, quindi l'integrale di linea è lo stesso. I segmenti orizzontali danno 0 a $\int Q \, dy$, e il calcolo precedente con $x$ e $y$ scambiati dà
$$ \int_{\partial D} Q \, dy = \int_c^d \big( Q(\psi_2(v), v) - Q(\psi_1(v), v) \big) \, dv = \iint_D \frac{\partial Q}{\partial x} \, dA . $$
 La somma delle due formule è il teorema.
:::

La terza condizione della @def:elementary-region garantisce che l'integrale di linea su $\partial D$ esista. La dimostrazione usa solo la continuità di $\varphi_1$ e $\varphi_2$, non le loro derivate. Questo è importante per un disco: la semicirconferenza inferiore è il grafico di $-\sqrt{r^2 - x^2}$, che non ha derivata in $x = \pm r$, ma la circonferenza stessa è una curva di classe $C^1$.

::: example ex:green-parabola-region (Una regione tra due grafici)
Sia $D$ la regione della @fig:green-elementary e $\mathbf{F} = (xy, x^2)$. Allora $\operatorname{curl} \mathbf{F} = 2x - x = x$, e
$$ \iint_D x \, dA = \int_0^1 \int_{x^2}^{x} x \, dy \, dx = \int_0^1 (x^2 - x^3) \, dx = \frac{1}{3} - \frac{1}{4} = \frac{1}{12} . $$
Per verificare, calcoliamo l'integrale di linea. Sulla curva inferiore $(t, t^2)$ per $0 \le t \le 1$ si ha $dx = dt$ e $dy = 2t \, dt$, quindi dà $\int_0^1 (t^3 + 2t^3) \, dt = 3/4$. La curva superiore è $(t, t)$, percorsa da $t = 1$ a $t = 0$. Dà $\int_1^0 (t^2 + t^2) \, dt = -2/3$. La somma è $3/4 - 2/3 = 1/12$.
:::

::: example ex:green-triangle (Un integrale di linea attorno a un triangolo)
Sia $T$ il triangolo con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$, con il bordo percorso in senso antiorario. Per calcolare direttamente $\int_{\partial T} (x + y^2) \, dx + (3x + \sin y) \, dy$, servono tre integrali. Per il teorema di Green si ha
$$ \iint_T (3 - 2y) \, dA = 3 \cdot \frac{1}{2} - 2 \int_0^1 \int_0^{1 - x} y \, dy \, dx = \frac{3}{2} - \int_0^1 (1 - x)^2 \, dx = \frac{3}{2} - \frac{1}{3} = \frac{7}{6} . $$
Il termine $\sin y$ non dà alcun contributo, poiché la sua derivata parziale rispetto a $x$ è 0.
:::

::: check chk:green-elementary
1. Descrivi il disco chiuso di raggio 2 centrato nell'origine nei due modi della @def:elementary-region.
2. Usa il teorema di Green per calcolare $\int_{\partial D} y^3 \, dx - x^3 \, dy$ per il disco unitario $D$.
:::
