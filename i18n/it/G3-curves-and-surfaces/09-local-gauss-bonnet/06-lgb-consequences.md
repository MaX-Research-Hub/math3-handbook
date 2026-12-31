---
title: Conseguenze
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/06-lgb-consequences.md
source_hash: "7057c9ed"
translator: agent
reviewed_by: ""
---

Su una superficie con $K \le 0$ l'integrale di $K$ nel teorema di Gauss-Bonnet locale non aiuta il bordo a chiudersi. Questa sezione ricava da qui due fatti sulle geodetiche, e poi legge al contrario il teorema dell'olonomia per trovare $K$ in un punto dalla rotazione lungo piccoli lacci.

## Geodetiche che si incontrano due volte

Sulla sfera unitaria due meridiani partono dal polo nord e si incontrano di nuovo al polo sud. Insieme delimitano un fuso con due vertici, e il @thm:lgb-angle-sum con $n = 2$ ne dà l'area: i due angoli sono uguali, diciamo $\alpha$, e $2\alpha = 0 + \iint K\,dA$, quindi l'area è $2\alpha$, come nella @sec:lgb-triangles. Dove $K \le 0$ questo non può accadere.

::: proposition prop:lgb-no-digon (Nessun digono geodetico dove $K \le 0$)
Sia $S$ una superficie orientata con $K \le 0$ in ogni punto. Allora su $S$ non esiste un poligono geodetico con due vertici. Quindi due archi di geodetiche da un punto $\mathbf{p}$ a un punto $\mathbf{q} \ne \mathbf{p}$ non sono mai insieme il bordo di una regione semplice.
:::

::: proof
Sia $P$ un poligono geodetico con due vertici e angoli esterni $\theta_1$ e $\theta_2$, tutti e due in $(-\pi, \pi)$. Per il @thm:lgb-gauss-bonnet con $\kappa_g = 0$ sui lati,
$$ \iint_P K\,dA = 2\pi - \theta_1 - \theta_2 > 0 , $$
ma $K \le 0$ su $P$, quindi l'integrale è al più $0$.
:::

::: lean prop:lgb-no-digon
:::

La @fig:lgb-digon mostra la differenza. La proposizione non dice che due geodetiche da un punto non si incontrano mai di nuovo dove $K \le 0$. Su un cilindro la linea verticale e un'elica per un punto si incontrano di nuovo dopo che l'elica ha fatto un giro completo (@exr:lgb-cylinder-geodesics). Ma i due archi non delimitano una regione semplice: la curva che formano gira attorno al cilindro.

::: figure fig:lgb-digon {fig=g3-lgb-digon width=1.0}
(a) Sulla sfera, due geodetiche dal polo nord si incontrano di nuovo al polo sud e delimitano un fuso; qui $K > 0$. (b) Sulla sella $z = \frac12(x^2 - y^2)$, dove $K < 0$, le geodetiche da un punto si allontanano e due di loro non si incontrano di nuovo lì vicino.
:::

Lo stesso ragionamento vale per una geodetica chiusa, senza vertici o con un vertice.

::: corollary cor:lgb-no-closed-geodesic (Geodetiche chiuse dove $K \le 0$)
Sia $S$ una superficie orientata con $K \le 0$ in ogni punto. Allora il bordo di una regione semplice di $S$ non è né una geodetica chiusa né una geodetica con un vertice.
:::

::: proof
Senza vertici, il @thm:lgb-gauss-bonnet dà $\iint_R K\,dA = 2\pi$. Con un vertice e angolo esterno $\theta \in (-\pi, \pi)$, dà $\iint_R K\,dA = 2\pi - \theta > \pi$. I due valori sono positivi, ma $K \le 0$: contraddizione.
:::

Dove $K < 0$ ci sono geodetiche chiuse. Il collo del catenoide e la circonferenza più stretta dell'iperboloide $x^2 + y^2 - z^2 = 1$ sono geodetiche chiuse, e tutte e due le superfici hanno $K < 0$. Il corollario dice che una curva così non delimita una regione semplice: gira attorno al collo, e la superficie non contiene un disco con questo bordo. Il Capitolo 10 ne ricava un enunciato sulla forma di tutta la superficie.

Su una superficie con $K \le 0$, il @thm:lgb-angle-sum dice anche che gli angoli di un triangolo geodetico hanno somma al più $\pi$. Quindi dentro una regione semplice di una superficie di questo tipo i triangoli sono più sottili che nel piano o uguali, e le geodetiche da un punto non si ricongiungono.

## La curvatura dai piccoli lacci

Il teorema dell'olonomia misura la curvatura totale di una regione con la rotazione di un vettore lungo il suo bordo. Per regioni piccole questo dà la curvatura in un punto.

::: proposition prop:lgb-small-loop (La curvatura come olonomia per unità di area)
Sia $\mathbf{p}$ un punto di una superficie orientata, e siano $R_1, R_2, \dots$ regioni semplici che contengono $\mathbf{p}$, tali che la massima distanza nello spazio da $\mathbf{p}$ a un punto di $R_n$ tenda a $0$. Sia $\Delta_n \in (-\pi, \pi]$ l'angolo di olonomia del bordo orientato positivamente di $R_n$. Allora
$$ K(\mathbf{p}) = \lim_{n \to \infty} \frac{\Delta_n}{A(R_n)} . $$ {#eq:lgb-small-loop}
:::

::: proof
Siano $m_n$ e $M_n$ il valore minimo e il valore massimo di $K$ su $R_n$, che è compatta. Allora $m_n A(R_n) \le \iint_{R_n} K\,dA \le M_n A(R_n)$, e $m_n$ e $M_n$ tendono a $K(\mathbf{p})$, poiché $K$ è continua. Le aree tendono a $0$, poiché le regioni stanno in pezzi sempre più piccoli di una carta intorno a $\mathbf{p}$. Quindi per $n$ grande l'integrale appartiene a $(-\pi, \pi)$. Per il @thm:lgb-holonomy differisce da $\Delta_n$ di un multiplo di $2\pi$, e tutti e due appartengono a $(-\pi, \pi]$, quindi sono uguali. Allora $m_n \le \Delta_n/A(R_n) \le M_n$, e otteniamo il limite.
:::

Il trasporto parallelo dipende solo dalla prima forma fondamentale, quindi abbiamo un altro modo di vedere che $K$ è intrinseca. È anche il modo in cui si definisce la curvatura in dimensioni superiori. In geometria riemanniana (G8) la curvatura in un punto è la rotazione del trasporto parallelo lungo lacci piccoli, per unità di area, per ogni piano di direzioni.

La @fig:lgb-small-loop mostra il limite sul toro della @sec:lgb-holonomy. Per circonferenze di raggio $\rho$ attorno a tre punti nel piano $(u, v)$, il programma calcola la rotazione di un campo parallelo attorno all'immagine della circonferenza e la divide per l'area. Qui $E = (2 + \cos v)^2$, $F = 0$ e $G = 1$, quindi l'@eq:lgb-ab dà $a = \sin v$ e $b = 0$. Per l'@eq:lgb-frame-derivative un campo parallelo ha $\psi' = -u'\sin v$, e il programma risolve questa equazione lungo la circonferenza. I valori coincidono con quelli dell'@alg:lgb-holonomy. per $\rho \to 0$ i quozienti tendono ai valori $K = \cos v/(2 + \cos v)$ nei tre centri. Sulla sfera unitaria il quoziente è subito $1$ per ogni calotta, poiché lì $\iint K\,dA$ è l'area.

::: figure fig:lgb-small-loop {fig=g3-lgb-small-loop width=0.8}
L'angolo di olonomia diviso per l'area, per circonferenze di raggio $\rho$ nel piano $(u, v)$ del toro $((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$, attorno ai punti con $v = 0.6$, $v = 1.8$ e $v = \pi$. Le linee tratteggiate sono i valori di $K$ nei centri. I quozienti ci arrivano per $\rho \to 0$, con un errore dell'ordine di $\rho^2$.
:::

::: check chk:lgb-consequences
1. Un triangolo geodetico su una superficie con $K < 0$ può avere somma degli angoli uguale a $\pi$?
2. La circonferenza più stretta dell'iperboloide $x^2 + y^2 - z^2 = 1$ è una geodetica chiusa, e l'iperboloide ha $K < 0$. Perché questo non contraddice il @cor:lgb-no-closed-geodesic?
3. Un piccolo laccio attorno a un punto $\mathbf{p}$ racchiude l'area $0.01$ e un vettore trasportato lungo il laccio ruota di $-0.003$. Stima $K(\mathbf{p})$.
:::
