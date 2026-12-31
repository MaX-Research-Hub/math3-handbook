---
title: Il teorema di Minding
source: content/G3-curves-and-surfaces/12-constant-curvature/02-ccs-minding.md
source_hash: "6f395403"
translator: agent
reviewed_by: ""
---

Un'isometria locale conserva la curvatura gaussiana, per il Theorema Egregium (@thm:egr-theorema-egregium). Il viceversa in generale non vale (@prop:egr-same-k-not-isometric), ma vale quando la curvatura è costante. Ferdinand Minding lo dimostrò nel 1839 [@minding1839]: è il **teorema di Minding**. Lo dimostriamo con coordinate polari geodetiche.

## La metrica in coordinate polari

Sia $p \in S$ e sia $\varepsilon > 0$ così piccolo che $\exp_p$ sia un diffeomorfismo del disco aperto $B_\varepsilon$ di raggio $\varepsilon$ in $T_pS$ su un insieme aperto di $S$ (per il @thm:geo-exp-diffeo). Una base ortonormale $\mathbf{e}_1, \mathbf{e}_2$ di $T_pS$ dà le coordinate polari geodetiche della @def:geo-polar-coordinates,
$$ \mathbf{x}(\rho, \theta) = \exp_p(\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2) , \qquad 0 < \rho < \varepsilon . $$
In esse $E = 1$ e $F = 0$, e per il @thm:geo-jacobi-polar la funzione $g = \sqrt{G}$ soddisfa
$$ g_{\rho\rho} + K g = 0 , \qquad g \to 0 \ \text{ e } \ g_\rho \to 1 \ \text{ per } \rho \to 0 . $$ {#eq:ccs-jacobi}
Quando $K$ è costante, l'@eq:ccs-jacobi è un'equazione lineare a coefficienti costanti per ogni $\theta$ fissato. Le sue soluzioni su $(0, \varepsilon)$ sono $A\,c(\rho) + B\,s(\rho)$, dove $c$ e $s$ sono le soluzioni con $c(0) = 1$, $c'(0) = 0$ e $s(0) = 0$, $s'(0) = 1$. I due limiti danno $A = 0$ e $B = 1$. Quindi
$$ \sqrt{G} = \begin{cases} \sin(\sqrt{K}\rho)/\sqrt{K} , & K > 0 , \\ \rho , & K = 0 , \\ \sinh(\sqrt{-K}\rho)/\sqrt{-K} , & K < 0 . \end{cases} $$ {#eq:ccs-polar-metric}
La metrica è la stessa per tutte le superfici con la stessa curvatura costante. Per $K = -1$ è $d\rho^2 + \sinh^2\rho\,d\theta^2$.

## Il teorema

::: theorem thm:ccs-minding (Minding)
Siano $S$ e $\bar S$ superfici regolari con la stessa curvatura gaussiana costante $K$. Sia $p \in S$, $\bar p \in \bar S$ e sia $L \colon T_pS \to T_{\bar p}\bar S$ un'isometria lineare. Allora esistono intorni $V$ di $p$ e $\bar V$ di $\bar p$ e un'isometria $\psi \colon V \to \bar V$ con $\psi(p) = \bar p$ e $d\psi_p = L$.
:::

::: proof
Scegliamo $\varepsilon > 0$ in modo che $\exp_p$ e $\exp_{\bar p}$ siano diffeomorfismi sui dischi $B_\varepsilon$ di $T_pS$ e di $T_{\bar p}\bar S$. Sia $V = \exp_p(B_\varepsilon)$, $\bar V = \exp_{\bar p}(B_\varepsilon)$ e
$$ \psi = \exp_{\bar p} \circ L \circ \exp_p^{-1} \colon V \to \bar V . $$
L'applicazione $L$ manda $B_\varepsilon$ su $B_\varepsilon$, quindi $\psi$ è un diffeomorfismo di $V$ su $\bar V$ con $\psi(p) = \bar p$. Il differenziale di $\exp_p$ in $\mathbf{0}$ è l'identità, e lo è anche quello di $\exp_{\bar p}$. Quindi $d\psi_p = L$, che conserva i prodotti scalari.

Sia $\mathbf{e}_1, \mathbf{e}_2$ una base ortonormale di $T_pS$ e sia $\bar{\mathbf{e}}_i = L\mathbf{e}_i$, una base ortonormale di $T_{\bar p}\bar S$. Siano $\mathbf{x}$ e $\bar{\mathbf{x}}$ le coordinate polari relative a queste basi. Poiché $L$ è lineare, manda $\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2$ in $\rho\cos\theta\,\bar{\mathbf{e}}_1 + \rho\sin\theta\,\bar{\mathbf{e}}_2$. Quindi $\psi \circ \mathbf{x} = \bar{\mathbf{x}}$. Tutte e due le carte hanno $E = 1$, $F = 0$ e lo stesso $G$, dato dall'@eq:ccs-polar-metric. Su ogni insieme $0 < \theta - \theta_0 < 2\pi$ le coordinate polari sono carte, quindi, per il @thm:ffm-isometry-criterion, $\psi$ conserva la prima forma fondamentale in ogni punto di $V \setminus \{p\}$. La conserva anche in $p$, poiché $d\psi_p = L$. Quindi $\psi$ è un'isometria.
:::

Prendiamo $\bar S = S$ e $\bar p = p$. Allora $L$ può essere una qualsiasi rotazione di $T_pS$, e il teorema dà un'isometria di un intorno di $p$ che ruota la superficie attorno a $p$. Se invece $\bar p \ne p$, il teorema trasporta un piccolo pezzo di $S$ in un altro punto qualsiasi. Quindi su una superficie a curvatura costante una figura piccola può muoversi e ruotare senza che cambino le sue lunghezze e i suoi angoli. Hermann von Helmholtz chiamò questa proprietà *mobilità libera*, ed è il motivo per cui la congruenza dei triangoli funziona su queste superfici come nel piano. Vale anche il viceversa. Se due punti qualsiasi di una superficie connessa hanno intorni isometrici, allora $K$ ha lo stesso valore in due punti qualsiasi, per il Theorema Egregium, quindi $K$ è costante.

Il teorema è locale. Il cilindro e il piano hanno $K = 0$, ma il cilindro contiene geodetiche chiuse e il piano no, quindi non sono isometrici. Il teorema dà le isometrie tra pezzi piccoli, e il prossimo esempio ne scrive alcune in modo esplicito.

::: example ex:ccs-spindle (Fusi e rigonfiamenti sono pezzi della sfera)
Il fuso e il rigonfiamento della @sec:ccs-revolution hanno la carta dell'@eq:ccs-chart con $E = 1$, $F = 0$ e $G = C^2\cos^2 s$. Sia $\boldsymbol{\sigma}(s, \lambda) = (\cos s\cos\lambda, \ \cos s\sin\lambda, \ \sin s)$ la sfera unitaria con latitudine $s$ e longitudine $\lambda$, con $E = 1$, $F = 0$ e $G = \cos^2 s$. L'applicazione $(s, \theta) \mapsto \boldsymbol{\sigma}(s, C\theta)$ ha $d\lambda = C\,d\theta$, quindi porta la metrica $ds^2 + \cos^2 s\,d\lambda^2$ della sfera in $ds^2 + C^2\cos^2 s\,d\theta^2$. Quindi l'applicazione dalla superficie di rotazione alla sfera che manda $\mathbf{x}(s, \theta)$ in $\boldsymbol{\sigma}(s, C\theta)$, per $\theta$ in un intervallo di lunghezza minore di $2\pi$, è un'isometria locale. Un fuso con $C < 1$ è uno spicchio di sfera di angolo $2\pi C$, piegato in modo che i suoi due bordi si incontrino. Un rigonfiamento con $C > 1$ viene dalla parte della fascia $\lvert \sin s \rvert \le 1/C$ su un intervallo di longitudini di lunghezza $2\pi C$, che fa più di un giro attorno alla sfera.
:::

La stessa idea dà il cono da un settore del piano, e l'@exr:ccs-minding-explicit scrive le superfici con $K = -1$ come pezzi del piano iperbolico della prossima sezione.

::: check chk:ccs-minding
1. Scrivi la metrica della sfera unitaria in coordinate polari geodetiche nel polo nord, e verifica l'@eq:ccs-polar-metric.
2. Perché nessun pezzo della sfera di raggio $2$ ha un'isometria su un pezzo della sfera unitaria?
3. Sia $S$ con $K = -1$. Qual è la lunghezza della circonferenza geodetica di raggio $\rho$ attorno a $p$, per $\rho$ piccolo?
:::
