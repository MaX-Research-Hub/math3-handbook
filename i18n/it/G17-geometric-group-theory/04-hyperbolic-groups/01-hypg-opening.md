---
title: Due tipi di triangolo
source: content/G17-geometric-group-theory/04-hyperbolic-groups/01-hypg-opening.md
source_hash: "bcc6f0d2"
translator: agent
reviewed_by: ""
---

Nel piano prendi il triangolo con vertici $(0, 0)$, $(n, 0)$ e $(0, n)$. Il punto medio $(\frac n2, \frac n2)$ del lato lungo ha distanza $\frac n2$ dagli altri due lati. Questa distanza cresce con $n$.

In un albero due punti sono uniti da esattamente una geodetica. I tre lati di un triangolo formano un treppiede, e ogni lato è contenuto nell'unione degli altri due. La distanza è sempre $0$. Nel piano iperbolico non è $0$, ma esiste una maggiorazione per tutti i triangoli.

## Triangoli ideali

Sia $\mathbb{H}^2$ il semipiano superiore. Una retta di $\mathbb{H}^2$ è una semiretta verticale oppure una semicirconferenza con centro sull'asse reale. Due punti distinti qualsiasi di $\mathbb{R} \cup \{\infty\}$ sono gli estremi di esattamente una retta. Un triangolo ideale è formato da tre punti distinti di $\mathbb{R} \cup \{\infty\}$, i suoi vertici, e dalle tre rette che li collegano, i suoi lati. I vertici non sono punti di $\mathbb{H}^2$.

::: lemma lem:hypg-vertical (Distanza da una retta verticale)
La distanza $s$ del punto $x + iy$ dalla retta $\operatorname{Re} z = x_0$ soddisfa $\sinh s = \frac{\lvert x - x_0 \rvert}{y}$.
:::

::: proof
Sia $h = \lvert x - x_0 \rvert$. Per l'@eq:qiso-half-plane la distanza $d$ da $x_0 + it$ soddisfa
$$ \cosh d = 1 + \frac{h^2 + (t - y)^2}{2ty} = \frac{h^2 + y^2}{2ty} + \frac{t}{2y} \geq \frac{\sqrt{h^2 + y^2}}{y} , $$
con uguaglianza per $t = \sqrt{h^2 + y^2}$. Quindi $\cosh^2 s = 1 + \frac{h^2}{y^2}$.
:::

::: proposition prop:hypg-plane (Triangoli nel piano iperbolico)
Un triangolo in $\mathbb{H}^2$ abbia i vertici in $\mathbb{H}^2$, oppure sia ideale. Ogni punto di un lato ha distanza al più $\log(1 + \sqrt2) = 0.8814$ dall'unione degli altri due lati. Per i triangoli ideali nessuna costante minore è possibile.
:::

::: proof
*Triangoli ideali.* Le applicazioni $z \mapsto -\frac{1}{z - a}$ e $z \mapsto \lambda z + t$ con $\lambda > 0$ sono isometrie. La prima porta il vertice $a$ in $\infty$, e la seconda porta due punti reali in $-1$ e $1$. Quindi i vertici siano $-1, 1, \infty$, e sia $p$ un punto del lato tra $-1$ e $1$. È la semicirconferenza $\lvert z \rvert = 1$, e $p = e^{i\theta}$ con $0 < \theta < \pi$. Per il @lem:hypg-vertical le sue distanze $s_1$ e $s_2$ dalle due rette verticali soddisfano
$$ \sinh s_1 \sinh s_2 = \frac{1 - \cos\theta}{\sin\theta} \cdot \frac{1 + \cos\theta}{\sin\theta} = 1 . $$
Quindi la più piccola è al più il numero $s$ con $\sinh s = 1$, cioè $\log(1 + \sqrt2)$. Per $p = i$ tutte e due sono uguali a questo valore.

*Vertici in $\mathbb{H}^2$.* Se i tre vertici stanno su una retta, allora ogni lato sta nell'unione degli altri due. Supponi quindi che $x, y, z$ non stiano su una retta, e sia $p$ un punto interno al lato $[x, y]$. Usiamo il modello del disco con $p$ nel centro $0$. I raggi per $x$, $y$ e $z$ terminano nei punti $x', y', z'$ della circonferenza unitaria, e $x' = -y'$. Per la prima parte, qualche punto $q$ sulla retta da $x'$ a $z'$ soddisfa $d(p, q) \leq \log(1 + \sqrt2)$, oppure vale lo stesso con $y'$ al posto di $x'$. I due casi sono analoghi. La retta da $x'$ a $z'$ divide il disco in due parti, e $x$ e $z$ stanno nella parte di $0$. La retta per $x$ e $z$ la incontra in al più un punto, quindi $[x, z]$ resta nella parte di $0$. Incontra i diametri per $x$ e per $z$ solo ai suoi estremi, quindi resta nel settore compreso tra i raggi per $x'$ e $z'$. Così attraversa il raggio per $q$ in un punto $q'$ compreso tra $0$ e $q$, e $d(p, q') \leq d(p, q)$.
:::

::: example ex:hypg-ideal (La circonferenza inscritta in un triangolo ideale)
I vertici siano $-1, 1, \infty$ (@fig:hypg-ideal). La circonferenza euclidea di centro $2i$ e raggio $1$ tocca i tre lati in $i$ e in $\pm 1 + 2i$. Incontra l'asse immaginario in $i$ e $3i$, quindi il suo centro iperbolico è $i\sqrt3$ e il suo raggio iperbolico è $\frac12 \log 3 = 0.5493$. I tre punti di contatto hanno distanza $\operatorname{arcosh} \frac32 = 0.9624$ l'uno dall'altro. Il punto del lato $\operatorname{Re} z = 1$ più vicino a $i$ è un altro, $1 + i\sqrt2$, alla distanza $0.8814$.
:::

::: figure fig:hypg-ideal {fig=g17-hypg-ideal width=1.0}
Un triangolo ideale con la sua circonferenza inscritta. (a) Nel semipiano, con vertici $-1$, $1$ e $\infty$. I segmenti colorati uniscono $i$ ai punti più vicini $\pm 1 + i\sqrt2$ degli altri due lati, alla distanza $0.8814$. (b) Lo stesso nel disco.
:::

::: check chk:hypg-opening
1. Qual è la distanza del punto $e^{i\theta}$ con $\cos\theta = \frac35$ dalla retta $\operatorname{Re} z = 1$?
2. Un triangolo nel piano ha i vertici $(0, 0)$, $(0.1, 0)$, $(0, 0.1)$. Di quanto al più un lato dista dagli altri due? Perché questo non dice niente sui triangoli grandi?
:::
