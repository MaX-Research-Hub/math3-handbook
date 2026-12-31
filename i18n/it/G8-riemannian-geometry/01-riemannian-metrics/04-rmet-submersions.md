---
title: Submersioni riemanniane
source: content/G8-riemannian-geometry/01-riemannian-metrics/04-rmet-submersions.md
source_hash: "d055356d"
translator: agent
reviewed_by: ""
---

Ruota $\mathbb{R}^3$ attorno all'asse $z$ e manda ogni circonferenza a un singolo punto. I punti fuori dall'asse vanno al semipiano delle coppie $(r, z)$ con $r > 0$. La metrica piatta $dr^2 + r^2 d\theta^2 + dz^2$ perde il termine in $d\theta$ e rimane $dr^2 + dz^2$.

Sia $\pi \colon M \to N$ una submersione tra varietà e sia $M$ munita di una metrica. La fibra per $p$ è una sottovarietà con spazio tangente $V_p = \ker d\pi_p$, lo spazio verticale. Lo spazio orizzontale è $H_p = V_p^\perp$. Quindi $T_pM = V_p \oplus H_p$ e $d\pi_p$ manda $H_p$ isomorficamente su $T_{\pi(p)}N$.

::: definition def:rmet-submersion (Submersione riemanniana)
Siano $(M, g)$ e $(N, h)$ varietà riemanniane. Una submersione $\pi \colon M \to N$ è una **submersione riemanniana** se per ogni $p \in M$
$$ \langle d\pi_p v, d\pi_p w \rangle_h = \langle v, w \rangle_g \qquad \text{per ogni } v, w \in H_p . $$ {#eq:rmet-submersion}
Per $w \in T_qN$ e $p \in \pi^{-1}(q)$, il **sollevamento orizzontale del vettore** $w$ in $p$ è il vettore $\bar{w} \in H_p$ tale che $d\pi_p \bar{w} = w$.
:::

La @fig:rmet-submersion mostra il primo esempio. Una proiezione $B \times F \to B$ è una submersione riemanniana per ogni prodotto distorto $B \times_f F$, poiché lo spazio orizzontale è $T_bB$.

::: figure fig:rmet-submersion {fig=g8-rmet-submersion width=0.95}
La submersione riemanniana $(x, y, z) \mapsto (r, z)$. (a) Una fibra, una circonferenza attorno all'asse e i piani orizzontali in due suoi punti. In ogni piano c'è il sollevamento orizzontale del vettore $w$. (b) L'immagine della fibra è un singolo punto $q$, con $w$ e la sua circonferenza di raggio $|w|$.
:::

## Sollevamenti e distanze

Un campo vettoriale liscio $X$ su $N$ ha il sollevamento orizzontale $\bar{X}$, con $\bar{X}(p)$ sollevamento orizzontale di $X(\pi(p))$. È liscio. Per vederlo, usa una carta in cui $\pi$ è $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$ (@cor:sie-local-forms). Il campo con componenti $X^1, \dots, X^n, 0, \dots, 0$ è liscio e viene mandato a $X$. Applica la @prop:rmet-frames a $\partial_{n+1}, \dots, \partial_m, \partial_1, \dots, \partial_n$. I primi $m - n$ campi del riferimento generano $V$. Sottrai la parte del campo lungo di essi.

Sia $v = v^V + v^H$ la decomposizione di $v \in T_pM$ nelle parti in $V_p$ e $H_p$. Allora $|d\pi_p v| = |v^H| \le |v|$. Quindi $\pi$ non allunga una curva e $d(\pi(p), \pi(q)) \le d(p, q)$. Una curva $\gamma$ e la sua immagine hanno la stessa lunghezza esattamente quando la velocità di $\gamma$ è orizzontale a ogni istante.

## Una metrica sulla base

Ora solo $M$ ha una metrica. Una metrica su $N$ rende $\pi$ una submersione riemanniana solo se i sollevamenti di $w$ in tutti i punti della sua fibra hanno la stessa lunghezza. Un gruppo che si muove lungo le fibre lo garantisce.

::: theorem thm:rmet-quotient-metric (La metrica sulla base)
Sia $\pi \colon M \to N$ una submersione suriettiva tra varietà lisce, connesse o meno, e sia $M$ munita di una metrica riemanniana $g$. Sia $G$ un gruppo di isometrie di $(M, g)$ che manda ogni fibra di $\pi$ in se stessa ed è transitivo su ogni fibra. Allora $N$ ha esattamente una metrica riemanniana $h$ per cui $\pi$ è una submersione riemanniana.
:::

::: proof
Per $q \in N$ e $w_1, w_2 \in T_qN$, l'@eq:rmet-submersion impone
$$ h_q(w_1, w_2) = \langle \bar{w}_1, \bar{w}_2 \rangle_g , $$ {#eq:rmet-quotient-metric}
dove i sollevamenti sono presi in un punto $p$ della fibra su $q$, che non è vuota. Quindi $h$ è unica. Definiamo $h$ con l'@eq:rmet-quotient-metric e dimostriamo che la scelta di $p$ non conta.

Siano $p, p' \in \pi^{-1}(q)$. Esiste $\varphi \in G$ con $\varphi(p) = p'$. Poiché $\varphi$ manda ogni fibra in se stessa, $\pi \circ \varphi = \pi$, e quindi $d\pi_{p'} \circ d\varphi_p = d\pi_p$. Quindi $d\varphi_p$ manda $V_p$ in $V_{p'}$ e su di essa, perché le dimensioni sono uguali. È un'isometria tra spazi con prodotto scalare, quindi manda $H_p = V_p^\perp$ su $H_{p'}$. Se $\bar{w}$ è il sollevamento orizzontale di $w$ in $p$, allora $d\varphi_p \bar{w}$ è orizzontale e viene mandato a $w$, quindi è il sollevamento orizzontale di $w$ in $p'$. Poiché $d\varphi_p$ conserva i prodotti scalari, i sollevamenti in $p$ e in $p'$ danno lo stesso numero nell'@eq:rmet-quotient-metric.

La forma $h_q$ è bilineare, simmetrica e definita positiva, poiché l'applicazione $w \mapsto \bar{w}$ è lineare e iniettiva. Resta da dimostrare che $h$ è liscia. Siano $X, Y$ campi lisci su un aperto di $N$ e sia $\sigma \colon U \to M$ una sezione locale liscia di $\pi$ su questo insieme. Questi insiemi $U$ coprono $N$ (@thm:sie-submersion-sections). Su $U$ si ha $h(X, Y) = \langle \bar{X}, \bar{Y} \rangle_g \circ \sigma$. I sollevamenti $\bar{X}, \bar{Y}$ sono lisci, quindi $h(X, Y)$ è liscia.
:::

La dimostrazione non usa alcuna topologia su $G$ e l'azione non deve essere libera. Il Capitolo 11 applica il teorema a $\pi \colon G \to G/K$ con un gruppo compatto $K$ che agisce per traslazioni a destra. Le sue orbite sono le fibre $gK$, quindi basta che queste traslazioni siano isometrie di $G$.

## La metrica di Fubini-Study

Scrivi $\langle z, w \rangle = \sum_j \bar{z}_j w_j$ per il prodotto scalare complesso di $\mathbb{C}^{n+1}$. La sua parte reale è il prodotto scalare di $\mathbb{R}^{2n+2}$. L'applicazione $\pi \colon S^{2n+1} \to \mathbb{C}P^n$, $\pi(z) = [z]$, è una submersione suriettiva le cui fibre sono le circonferenze $\{ \lambda z : |\lambda| = 1 \}$ (@exr:sie-hopf-cpn). Le applicazioni $z \mapsto \lambda z$ con $|\lambda| = 1$ sono isometrie della sfera, quindi soddisfano l'ipotesi del @thm:rmet-quotient-metric.

::: definition def:rmet-fubini-study (Metrica di Fubini-Study)
La **metrica di Fubini-Study** su $\mathbb{C}P^n$ è la metrica che rende $\pi \colon S^{2n+1} \to \mathbb{C}P^n$ una submersione riemanniana, dove $S^{2n+1}$ è la sfera unitaria in $\mathbb{C}^{n+1}$.
:::

In $z \in S^{2n+1}$ lo spazio verticale è $\mathbb{R} \, iz$ e lo spazio orizzontale è $\{ v \in \mathbb{C}^{n+1} : \langle z, v \rangle = 0 \}$. La stessa formula definisce $\pi$ per ogni $z \ne 0$ in $\mathbb{C}^{n+1}$. Un vettore $u$ in $z$ viene moltiplicato per $\frac{1}{|z|}$ nel passaggio alla sfera, e la sua parte lungo $\mathbb{C}z$ va a $0$. Quindi la sua immagine ha lunghezza
$$ |d\pi_z u|^2 = \frac{|u|^2 |z|^2 - |\langle z, u \rangle|^2}{|z|^4} . $$ {#eq:rmet-fubini-study}

::: example ex:rmet-fs-chart (La metrica in una carta affine)
Nella carta $w \mapsto [1 : w_1 : \dots : w_n]$ prendi $z = (1, w)$ e $u = (0, v)$ con $v \in \mathbb{C}^n$. Allora l'@eq:rmet-fubini-study dà
$$ |v|_{w}^2 = \frac{(1 + |w|^2) |v|^2 - |\langle w, v \rangle|^2}{(1 + |w|^2)^2} . $$ {#eq:rmet-fs-chart}
Per $n = 1$, $|\langle w, v \rangle|^2 = |w|^2 |v|^2$, quindi la metrica è $\frac{|dw|^2}{(1 + |w|^2)^2}$. Questa è $\frac14$ della metrica rotonda @eq:tlie-round-metric. Quindi $\mathbb{C}P^1$ è isometrica alla sfera $S^2(\frac12)$ di raggio $\frac12$ e la sua curvatura è $4$.
:::

Per l'@eq:sie-hopf-chart l'applicazione di Hopf $H \colon S^3 \to S^2$, $H(z_1, z_2) = (2z_1\bar{z}_2, |z_1|^2 - |z_2|^2)$, è $z_1/z_2$ nella carta stereografica. Quindi $\frac12 H$ è una submersione riemanniana da $S^3$ su $S^2(\frac12)$. La @fig:rmet-hopf mostra alcune fibre e una curva orizzontale.

::: figure fig:rmet-hopf {fig=g8-rmet-hopf width=1.0}
La submersione riemanniana $\frac12 H \colon S^3 \to S^2(\frac12)$. (a) Il parallelo di latitudine $30$ gradi sulla base, con otto punti. (b) Le fibre sopra questi punti, in $\mathbb{R}^3$ con la proiezione stereografica. La circonferenza sottile scura è la fibra sopra il punto scuro. La curva spessa da punto a punto è un sollevamento orizzontale della circonferenza. Incontra ogni fibra ad angolo retto e non si chiude.
:::

::: example ex:rmet-hopf-lift (Un sollevamento che non si chiude)
Sia $c = \frac{\sqrt3}{2}$, $s = \frac12$ e $z(t) = (c \, e^{i s^2 t}, s \, e^{-i c^2 t})$ per $0 \le t \le 2\pi$. Allora $H(z(t)) = (2cs \, e^{it}, \frac12)$ percorre una volta la circonferenza di latitudine $30$ gradi. Poiché $\langle z, z' \rangle = i(s^2c^2 - c^2s^2) = 0$, la curva $z$ è un sollevamento orizzontale. Ma $z(2\pi) = i \, z(0)$, un quarto di giro in più sulla stessa fibra. Il Capitolo 2 chiama olonomia questo fenomeno.
:::

::: check chk:rmet-submersions
1. Sia $\pi \colon \mathbb{R}^2 \to \mathbb{R}$ definita da $\pi(x, y) = x + y$. Quale metrica $c \, dt^2$ su $\mathbb{R}$ rende $\pi$ una submersione riemanniana?
2. Qual è la lunghezza delle fibre di $S^{2n+1} \to \mathbb{C}P^n$?
3. La proiezione $(x, y) \mapsto x$ dal semipiano con $\frac{dx^2 + dy^2}{y^2}$ a $\mathbb{R}$ è una submersione. Esiste una metrica su $\mathbb{R}$ che la rende una submersione riemanniana?
:::
