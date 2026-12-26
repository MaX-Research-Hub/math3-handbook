---
title: Esercizi
source: content/N5-complex-analysis/10-riemann-mapping/exercises.md
source_hash: "c8e19462"
translator: agent
reviewed_by: ""
---

::: exercise exr:rmt-locally-bounded {level=1}
Quali di queste famiglie sono localmente limitate su $\mathbb{D}$? (a) $\{ z^n : n \ge 1 \}$; (b) $\{ n z^n : n \ge 1 \}$; (c) $\{ n z : n \ge 1 \}$; (d) le applicazioni $\frac{c}{1 - z}$ con $|c| \le 1$.
:::

::: exercise exr:rmt-normal-which {level=1}
Dimostra che la famiglia $\{ z^n : n \ge 1 \}$ è normale su $\mathbb{D}$ e non è normale su $\{ |z| > 1 \}$. È normale sul disco $D(1, \frac12)$?
:::

::: exercise exr:rmt-half-planes {level=1}
Trova l'applicazione di Riemann del semipiano destro $\{ \operatorname{Re} z > 0 \}$ con punto base $1$. Confronta il suo raggio conforme in $1$ con le stime dell'@eq:rmt-conformal-radius.
:::

::: exercise exr:rmt-bounded-compact {level=2}
Sia $U$ una regione. Dimostra che $\{ f \in H(U) : |f(z)| \le 1 \text{ per ogni } z \in U \}$ è un sottoinsieme compatto di $H(U)$ con la metrica @eq:rmt-metric.
:::

::: exercise exr:rmt-slit-plane {level=2}
Dimostra che $f(z) = \frac{\sqrt{z} - 1}{\sqrt{z} + 1}$, con la radice quadrata principale, è l'applicazione di Riemann di $\mathbb{C} \setminus (-\infty, 0]$ con punto base $1$, e che $f'(1) = \frac14$.
:::

::: exercise exr:rmt-plane-not-disc {level=2}
1. Dimostra con il teorema di Liouville che $\mathbb{C}$ non è conformemente equivalente a $\mathbb{D}$.
2. Dimostra che $\mathbb{D} \setminus \{ 0 \}$ non è conformemente equivalente a $\mathbb{D}$. Suggerimento: estendi un'applicazione conforme $g \colon \mathbb{D} \setminus \{ 0 \} \to \mathbb{D}$ in $0$.
:::

::: exercise exr:rmt-positive-real {level=2}
Sia $\mathcal{P}$ la famiglia delle funzioni $f$ olomorfe su $\mathbb{D}$ con $\operatorname{Re} f > 0$ e $f(0) = 1$. Dimostra che $|f(z)| \le \frac{1 + |z|}{1 - |z|}$ per $f \in \mathcal{P}$, e che $\mathcal{P}$ è una famiglia normale.
:::

::: exercise exr:rmt-annulus {level=2}
Sia $A = \{ 1 < |z| < 2 \}$. Dimostra senza il @thm:rmt-simply-connected che non esiste alcuna funzione $g$ olomorfa su $A$ con $g(z)^2 = z$. Suggerimento: integra $g'/g$ lungo la circonferenza $|z| = \frac32$.
:::

::: exercise exr:rmt-conformal-radius {level=2}
Trova l'applicazione di Riemann e il raggio conforme di (a) la striscia $\{ 0 < \operatorname{Im} z < \pi \}$ in $\frac{i\pi}{2}$, e (b) il quadrante $\{ \operatorname{Re} z > 0, \operatorname{Im} z > 0 \}$ in $1 + i$. Verifica le stime dell'@eq:rmt-conformal-radius.
:::

::: exercise exr:rmt-real-symmetric {level=2}
Sia $U \ne \mathbb{C}$ semplicemente connessa con $\bar z \in U$ per ogni $z \in U$, e sia $a \in U$ reale. Dimostra che l'applicazione di Riemann con punto base $a$ soddisfa $f(\bar z) = \overline{f(z)}$, e che $f$ è reale su $U \cap \mathbb{R}$.
:::

::: exercise exr:rmt-montel-converse {level=2}
Dimostra che una famiglia normale in $H(U)$ è localmente limitata.
:::

::: exercise exr:rmt-vitali {level=3}
Sia $(f_n)$ una successione localmente limitata in $H(U)$, con $U$ regione, e supponi che $\lim f_n(z)$ esista per ogni $z$ in un insieme $E \subseteq U$ con un punto di accumulazione in $U$. Dimostra che $(f_n)$ converge localmente uniformemente su $U$. Questo è il teorema di Vitali.
:::

::: exercise exr:rmt-automorphisms {level=3}
Sia $U \ne \mathbb{C}$ semplicemente connessa, $a \in U$, e $f$ l'applicazione di Riemann con punto base $a$.

1. Dimostra che gli automorfismi di $U$ sono le applicazioni $f^{-1} \circ T \circ f$ con $T$ automorfismo di $\mathbb{D}$.
2. Dimostra che un automorfismo $S$ di $U$ con $S(a) = a$ è $f^{-1}(e^{i\theta} f)$ per un certo $\theta$ reale, e che $S$ è l'identità se inoltre $S'(a) > 0$.
3. Dimostra che gli automorfismi di $U$ agiscono transitivamente su $U$.
:::

::: exercise exr:rmt-quarter {level=4 source=bieberbach1916}
Questo esercizio dimostra il teorema del quarto di Koebe.

1. Sia $g(z) = z + b_0 + \sum_{n \ge 1} b_n z^{-n}$ iniettiva e olomorfa su $\{ |z| > 1 \}$. L'immagine della circonferenza $|z| = r > 1$ delimita una regione di area $\frac{1}{2i} \oint \bar g \, dg$. Dimostra che quest'area è $\pi \big( r^2 - \sum_n n |b_n|^2 r^{-2n} \big)$, e deduci $\sum_n n |b_n|^2 \le 1$.
2. Sia $f(z) = z + a_2 z^2 + \dots$ univalente su $\mathbb{D}$. Dimostra che $h(z) = z \sqrt{f(z^2)/z^2}$ è una funzione dispari e univalente, e applica il punto 1 a $g(z) = 1/h(1/z)$ per ottenere $|a_2| \le 2$.
3. Sia $w \notin f(\mathbb{D})$. Applica il punto 2 a $\frac{w f}{w - f}$ e deduci $|w| \ge \frac14$.
:::

::: exercise exr:rmt-caratheodory {level=4 source=caratheodory1913}
Sia $U$ l'interno di una curva di Jordan $J$, e $g \colon \mathbb{D} \to U$ conforme. Sia $|z_0| = 1$, $0 < \delta < 1$, e sia $L(\rho)$ la lunghezza dell'immagine mediante $g$ dell'arco $C_\rho = \{ |z - z_0| = \rho \} \cap \mathbb{D}$.

1. Dimostra che $\int_\delta^{\sqrt\delta} L(\rho)^2 \frac{d\rho}{\rho} \le \pi \operatorname{area}(U)$, e deduci che qualche $\rho \in (\delta, \sqrt\delta)$ soddisfa $L(\rho)^2 \le \frac{2\pi \operatorname{area}(U)}{\log(1/\delta)}$.
2. Usa il punto 1 per dimostrare che $g$ è uniformemente continua su $\mathbb{D}$, così che si estende continuamente a $\bar{\mathbb{D}}$. Puoi usare il fatto che per ogni $\varepsilon > 0$ esiste $\eta > 0$ tale che due punti di $J$ a distanza minore di $\eta$ dividono $J$ in due archi, uno di diametro minore di $\varepsilon$.
:::

::: exercise exr:rmt-square-compute {level=2 compute=true}
1. Calcola $K = \int_0^1 (1 - t^4)^{-1/2} \, dt$ e $\int_0^1 (1 + t^4)^{-1/2} \, dt$ con sei cifre, e verifica che la seconda vale $K/\sqrt{2}$. Spiega il risultato con l'@eq:rmt-square.
2. Esegui il pacchetto Go `riemannmap` sul quadrato $Q$ con $200$ e $400$ passi, e verifica che l'intervallo contenga $\sqrt{2} K$.
3. Supponi che $1 - r_n \approx C/n$. Stima $C$ dalla tabella nella @sec:rmt-computing, e il numero di passi per un intervallo di ampiezza $10^{-3}$.
:::

::: exercise exr:rmt-lean {level=2 lean=true}
Dimostra in Lean con Mathlib la versione del teorema di Arzelà-Ascoli usata nel teorema di Montel. Su uno spazio compatto, prendi un insieme di funzioni continue limitate a valori in $\mathbb{C}$, limitato da $R$ in ogni punto ed equicontinuo. Dimostra che la sua chiusura è compatta. Usa `BoundedContinuousFunction.arzela_ascoli`. Poi dimostra che un limite localmente uniforme di funzioni olomorfe su un insieme aperto è olomorfo, con `TendstoLocallyUniformlyOn.differentiableOn`.
:::

::: lean exr:rmt-lean
:::
