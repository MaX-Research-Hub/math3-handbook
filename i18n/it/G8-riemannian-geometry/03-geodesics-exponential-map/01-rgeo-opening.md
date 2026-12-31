---
title: Moto senza forza
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/01-rgeo-opening.md
source_hash: "dfb01fae"
translator: agent
reviewed_by: ""
---

Sia $S$ una superficie in $\mathbb{R}^3$ e sia una particella di massa $1$ che si muove su $S$ con posizione $\gamma(t)$. Per la legge di Newton l'accelerazione $\gamma''(t)$ è la forza totale. Se non c'è attrito e l'unica forza è quella che trattiene la particella su $S$, allora $\gamma''(t)$ è normale a $S$ in $\gamma(t)$. Questo significa che la parte tangenziale di $\gamma''$ è $0$.

Per la @prop:lcc-submanifold la parte tangenziale di $\gamma''$ è $D_t \gamma'$, rispetto alla connessione di Levi-Civita della metrica che $\mathbb{R}^3$ induce su $S$. Quindi la condizione è
$$ D_t \gamma' = 0 . $$ {#eq:rgeo-no-force}
La superficie e il suo spazio esterno sono scomparsi dall'equazione, e resta solo la metrica.

Si legge subito una conseguenza. Vale $\frac{d}{dt} |\gamma'|^2 = 2 \langle \gamma'', \gamma' \rangle = 0$, perché $\gamma''$ è normale e $\gamma'$ è tangente. Quindi la velocità è costante.

Sulla sfera unitaria $\gamma(t) = (\cos t, \sin t, 0)$ ha $\gamma'' = -\gamma$, che è normale alla sfera. Quindi il punto si muove lungo una circonferenza massima. Il parallelo $c(t) = (\cos t, \sin t, 1)/\sqrt{2}$ ha $c'' = -(\cos t, \sin t, 0)/\sqrt{2}$. Il vettore $(\cos t, \sin t, -1)$ è tangente alla sfera in $c(t)$, e il suo prodotto con $c''$ è $-1/\sqrt{2}$. Quindi $c''$ non è normale, e serve una forza per restare su questo parallelo.

Il cammino del punto è il più breve tra i suoi estremi? Sulla sfera lo è purché non sia più lungo di $\pi$. Dopo, l'altro verso lungo la stessa circonferenza massima è più breve. Quindi la risposta deve essere «per un tempo breve». Tre domande guidano il capitolo.

1. Quali cammini partono da un punto $p$, e da che cosa dipendono?
2. Quando un cammino di questo tipo è la curva più breve tra i suoi estremi?
3. Come si trova un cammino da $p$ a $q$?

::: check chk:rgeo-opening
1. Una particella si muove su un cilindro circolare senza forza lungo la superficie. Quanto vale $\gamma''$ su un cammino che sale dritto?
2. La curva $c(t) = \gamma(2t)$ è un cammino della stessa particella alla doppia velocità. $c$ soddisfa l'@eq:rgeo-no-force? E $\gamma(t^2)$?
3. Perché nessuna forza agisce lungo l'equatore, mentre una forza agisce lungo ogni altro parallelo?
:::
