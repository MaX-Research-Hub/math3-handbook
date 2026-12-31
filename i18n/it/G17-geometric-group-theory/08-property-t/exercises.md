---
title: Esercizi
source: content/G17-geometric-group-theory/08-property-t/exercises.md
source_hash: "5daa0a60"
translator: agent
reviewed_by: ""
---

::: exercise exr:kazh-integers {level=1}
Per $\theta \in \mathbb{R}$ il numero $k \in \mathbb{Z}$ agisca su $\mathbb{C}$ come moltiplicazione per $e^{ik\theta}$. Sia $S \subseteq \mathbb{Z}$ finito e $\varepsilon > 0$. Trova un $\theta$ tale che $v = 1$ sia $(S, \varepsilon)$-invariante e nessun vettore $\neq 0$ sia fisso.
:::

::: exercise exr:kazh-free {level=1}
Dimostra che $F_2$ non ha la proprietà (T), prima con un quoziente e poi con un'azione su un albero.
:::

::: exercise exr:kazh-complete {level=1}
Calcola il gap del grafo completo con $n \geq 2$ vertici. Perché i grafi completi non formano una famiglia di espansori?
:::

::: exercise exr:kazh-constant-one {level=1}
Calcola il numero $\varepsilon$ dell'@eq:kazh-zuk-constant per $\lambda_1 = 1$. Dimostra che il grafo bipartito completo con $m \geq 2$ vertici per parte ha $\lambda_1 = 1$.
:::

::: exercise exr:kazh-generators {level=2}
Sia $(S, \varepsilon)$ una coppia di Kazhdan di $G$ e sia $S'$ un insieme finito che genera $G$. Trova un $\varepsilon' > 0$ tale che $(S', \varepsilon')$ sia una coppia di Kazhdan.
:::

::: exercise exr:kazh-plane {level=2}
Un piano proiettivo di ordine $q \geq 2$ ha $q^2 + q + 1$ punti e altrettante rette. Ogni retta contiene $q + 1$ punti, ogni punto appartiene a $q + 1$ rette e due punti qualsiasi stanno su esattamente una retta. Collega ogni punto alle sue rette. Trova gli autovalori di $A$ per questo grafo e dimostra che $\lambda_1 > \frac12$.
:::

::: exercise exr:kazh-index {level=2}
Sia $H$ un sottogruppo di indice finito in un gruppo $G$ con la proprietà (T). Dimostra che $H$ ha la proprietà (T). Suggerimento: fai agire $H$ su $\mathcal{H}$ con $\alpha$ e considera le applicazioni $f \colon G \to \mathcal{H}$ con $f(gh) = \alpha(h)^{-1}f(g)$ per $h \in H$.
:::

::: exercise exr:kazh-one-end {level=2}
Dimostra che un gruppo infinito con la proprietà (T) ha esattamente un'estremità.
:::

::: exercise exr:kazh-extension {level=3}
Sia $N$ un sottogruppo normale di $G$. Dimostra che $G$ ha la proprietà (T) se ce l'hanno $N$ e $G/N$.
:::

::: exercise exr:kazh-embedding {level=3}
Sia $\Gamma$ un grafo finito connesso con $n$ vertici, $d \geq 2$ lati per vertice e gap $\lambda_1$. Sia $\varphi$ un'applicazione che manda i suoi vertici in uno spazio di Hilbert con $a\,d(x, y) \leq \|\varphi(x) - \varphi(y)\| \leq b\,d(x, y)$ per ogni $x, y$, dove $a > 0$. Dimostra che $\frac ba \geq r\sqrt{\lambda_1/2}$ per ogni intero $r \geq 1$ con $d^{r+1} \leq \frac n2$. Che cosa ci dice questo su una famiglia di espansori?
:::

::: exercise exr:kazh-free-pair {level=3}
Sia $F \subseteq SL(2, \mathbb{Z})$ il gruppo generato da $u^2$ e $l^2$. È libero per l'@ex:hypg-sanov. Dimostra che $(\{ e_1, e_2, u^2, l^2 \}, \frac15)$ è una coppia di Kazhdan di $(\mathbb{Z}^2 \rtimes F, \mathbb{Z}^2)$.
:::

::: exercise exr:kazh-explicit {level=4 source=shalom1999}
Dimostra che $\frac15$ nel @thm:kazh-relative si può sostituire con $\sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4} = 0.2588$. Suggerimento: sostituisci le misure con le proiezioni associate agli insiemi e usa il fatto che le parti di un vettore relative a insiemi disgiunti sono ortogonali.
:::

::: exercise exr:kazh-frobenius {level=2 compute=true}
Sia $G$ il gruppo con $21$ elementi generato da $a$ e $t$ con $a^7 = t^3 = 1$ e $tat^{-1} = a^2$, e sia $S = \{ a, a^{-1}, t, t^{-1} \}$. Trova il più grande $\varepsilon$ tale che $\Delta^2 - \varepsilon\Delta$ sia una somma di quadrati in $\mathbb{R}[G]$. Poi usa l'@alg:kazh-squares con $\varepsilon = 1.835$ e i denominatori $10^2$, $10^3$ e $10^6$. Quali valori di $\varepsilon'$ ottieni?
:::

::: exercise exr:kazh-lean-gap {level=2 lean=true}
L'ipotesi del @cor:kazh-triangular per il gruppo con sette generatori è $\frac12 < 1 - \frac{\sqrt2}{3}$. Dimostra questa disuguaglianza in Lean.
:::

## Approfondimenti

1. Spiega senza formule perché un gruppo i cui elementi spostano tutti poco un vettore deve lasciare fisso qualche vettore.
2. Un amico calcola il gap di $SL(3, \mathbb{Z}/p)$ per dieci primi $p$ e dice che questo dimostra la proprietà (T) per $SL(3, \mathbb{Z})$. Che cosa gli rispondi?
