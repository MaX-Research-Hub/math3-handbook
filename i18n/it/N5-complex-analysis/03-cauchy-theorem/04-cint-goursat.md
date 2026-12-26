---
title: Il teorema di Goursat
source: content/N5-complex-analysis/03-cauchy-theorem/04-cint-goursat.md
source_hash: "59df169e"
translator: agent
reviewed_by: ""
---

Una funzione olomorfa su un disco dovrebbe avere una primitiva, e per il @cor:cint-primitive-star basta dimostrare che i suoi integrali lungo i bordi dei triangoli si annullano. Il teorema di Green lo dà subito quando $f'$ è continua, come mostra la @sec:cint-disc. Goursat trovò una dimostrazione che usa solo l'esistenza della derivata complessa in ogni punto.

## Triangoli e loro bordi

Sia $T$ un triangolo con vertici $z_0, z_1, z_2$, e sia $\partial T = [z_0, z_1, z_2, z_0]$. Siano $m_0, m_1, m_2$ i punti medi dei lati $[z_1, z_2]$, $[z_2, z_0]$ e $[z_0, z_1]$. I segmenti tra i punti medi dividono $T$ in quattro triangoli
$$ T^{(1)} = [z_0, m_2, m_1] , \quad T^{(2)} = [m_2, z_1, m_0] , \quad T^{(3)} = [m_1, m_0, z_2] , \quad T^{(4)} = [m_0, m_1, m_2] , $$
dove l'elenco dei vertici determina l'orientazione del bordo. Ciascun segmento interno compare in due dei quattro bordi, una volta in ciascuna delle due direzioni. Per la @prop:cint-reparametrization i due integrali si cancellano, e quindi
$$ \oint_{\partial T} f(z) \, dz = \sum_{j=1}^{4} \oint_{\partial T^{(j)}} f(z) \, dz $$ {#eq:cint-four-triangles}
per ogni funzione $f$ continua su $T$. Siano $d$ il diametro e $\ell$ il perimetro di $T$. Ciascun triangolino è simile a $T$ con rapporto $\frac12$, quindi il suo diametro e il suo perimetro sono la metà.

Se i tre vertici sono allineati, il triangolo è un segmento e il suo bordo percorre il segmento e torna indietro. Allora tutti gli integrali lungo $\partial T$ si annullano per i punti 3 e 4 della @prop:cint-reparametrization. Quindi solo i triangoli con un interno richiedono una dimostrazione.

## Il teorema

Il risultato seguente è il **teorema di Goursat**. La sua seconda parte ammette un punto in cui $f$ è solo continua.

::: theorem thm:cint-goursat (Teorema di Goursat)
Sia $U$ un insieme aperto e sia $T \subseteq U$ un triangolo.

1. Se $f$ è olomorfa su $U$, allora $\oint_{\partial T} f(z) \, dz = 0$.
2. Lo stesso vale se $f$ è continua su $U$ e olomorfa su $U \setminus \{p\}$ per un punto $p \in U$.
:::

::: proof
Punto 1. Sia $\eta = \big| \oint_{\partial T} f \big|$. Per l'@eq:cint-four-triangles uno dei quattro triangoli, chiamiamolo $T_1$, soddisfa $\big| \oint_{\partial T_1} f \big| \ge \eta / 4$. Ripeti con $T_1$ al posto di $T$, e così via. Si ottengono triangoli incapsulati $T \supseteq T_1 \supseteq T_2 \supseteq \cdots$ con
$$ \Big| \oint_{\partial T_n} f(z) \, dz \Big| \ge \frac{\eta}{4^n} , \qquad \operatorname{diam} T_n = \frac{d}{2^n} , \qquad L(\partial T_n) = \frac{\ell}{2^n} . $$
Gli insiemi $T_n$ sono chiusi, non vuoti e incapsulati, e i loro diametri tendono a $0$. Poiché $\mathbb{C}$ è completo, per il @thm:cmpl-cantor-intersection hanno esattamente un punto in comune $z_0$, e $z_0 \in T \subseteq U$.

La funzione $f$ ha derivata complessa in $z_0$. Quindi
$$ f(z) = f(z_0) + f'(z_0)(z - z_0) + \varepsilon(z)(z - z_0) , $$
dove $\varepsilon(z) \to 0$ per $z \to z_0$. La funzione lineare $f(z_0) + f'(z_0)(z - z_0)$ ha una primitiva, un polinomio di grado $2$. Il suo integrale lungo la curva chiusa $\partial T_n$ è $0$ per il @thm:cint-primitive-integral. Per $z \in \partial T_n$ si ha $|z - z_0| \le \operatorname{diam} T_n$, poiché $z_0 \in T_n$. Sia $\varepsilon_n = \sup_{z \in T_n} |\varepsilon(z)|$. La stima con la lunghezza dà
$$ \frac{\eta}{4^n} \le \Big| \oint_{\partial T_n} \varepsilon(z)(z - z_0) \, dz \Big| \le \varepsilon_n \, \frac{d}{2^n} \, \frac{\ell}{2^n} . $$
Quindi $\eta \le d \, \ell \, \varepsilon_n$ per ogni $n$. I triangoli $T_n$ si restringono a $z_0$, quindi $\varepsilon_n \to 0$ e $\eta = 0$.

Punto 2. Se $p \notin T$, il punto 1 si applica a $f$ sull'insieme aperto $U \setminus \{p\}$. Supponi che $p$ sia un vertice, diciamo $p = z_0$. Per $0 < s < 1$ poni $q = z_0 + s(z_1 - z_0)$ e $r = z_0 + s(z_2 - z_0)$. Il triangolo $T$ è l'unione dei triangoli $[z_0, q, r]$, $[q, z_1, z_2]$ e $[q, z_2, r]$, e i lati interni si cancellano come prima. Gli ultimi due triangoli non contengono $p$, quindi i loro integrali sono $0$. Il primo ha perimetro $s \ell$. Sia $M$ il massimo di $|f|$ su $T$. Allora
$$ \Big| \oint_{\partial T} f(z) \, dz \Big| = \Big| \oint_{[z_0, q, r, z_0]} f(z) \, dz \Big| \le M s \ell , $$
per ogni $s > 0$, e quindi l'integrale è $0$. Se $p$ appartiene a $T$ ma non è un vertice, i segmenti da $p$ ai tre vertici dividono $T$ in tre triangoli con vertice $p$. Alcuni di essi possono essere segmenti. La somma dei loro bordi è $\partial T$, e ciascuno ha integrale $0$.
:::

::: lean thm:cint-goursat
:::

La @fig:cint-goursat mostra i triangoli incapsulati. Solo $f'(z_0)$ nell'unico punto $z_0$ entra nella stima, ma $z_0$ non è noto in anticipo.

::: figure fig:cint-goursat {fig=n5-cint-goursat width=0.55}
Quattro passaggi della suddivisione nella dimostrazione del @thm:cint-goursat, per il triangolo con vertici $0$, $4$ e $1 + 3i$. A ogni passaggio il triangolo viene diviso in quattro dai segmenti tra i punti medi dei suoi lati e se ne mantiene uno. I triangoli mantenuti $T_1, \dots, T_4$ sono colorati sempre più scuri. Il perimetro di $T_4$ è $\frac{1}{16}$ del perimetro $4 + \sqrt{10} + \sqrt{18} \approx 11.405$ di $T$.
:::

## Rettangoli e altre forme

La stessa dimostrazione funziona per i rettangoli. Un rettangolo con lati paralleli agli assi è diviso in quattro rettangoli dalle parallele ai lati che passano per il suo centro, e gli integrali di bordo si sommano come nell'@eq:cint-four-triangles. L'@exr:cint-goursat-rectangle chiede i dettagli. Questa è la forma che compare nell'articolo di Goursat e in Mathlib.

Il teorema non vale per funzioni senza derivata complessa. Per $f(z) = \bar z$ e il triangolo $T$ con vertici $0$, $1$ e $i$, un calcolo lungo i tre lati dà $\oint_{\partial T} \bar z \, dz = i$, che è $2i$ volte l'area di $T$. L'@exr:cint-conjugate-area spiega il fattore $2i$ con il teorema di Green.

::: check chk:cint-goursat
1. Nella dimostrazione del punto 1, perché $|z - z_0| \le \operatorname{diam} T_n$ per $z \in \partial T_n$?
2. Calcola $\oint_{\partial T} z^2 \, dz$ per il triangolo con vertici $0$, $1$ e $i$, una volta con il teorema di Goursat e una volta con una primitiva.
3. Dove la dimostrazione del punto 1 usa che $T \subseteq U$, e non solo $\partial T \subseteq U$?
:::
