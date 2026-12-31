---
title: Il teorema
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/03-hori-theorem.md
source_hash: "3f889d1a"
translator: agent
reviewed_by: ""
---

In questa sezione $M$ è una varietà riemanniana connessa, quindi è definita la distanza $d$ della @def:tlie-riemannian-distance. Cerchiamo una curva minima da $p$ a $q$. Troviamo prima la direzione in cui parte.

::: lemma lem:hori-small-sphere (Il primo passo verso $q$)
Siano $p \ne q$ punti della varietà connessa $M$. Sia $0 < \delta < d(p, q)$ abbastanza piccolo che $\exp_p$ sia un diffeomorfismo da una palla aperta di raggio maggiore di $\delta$ su una palla normale. Allora esiste un punto $p'$ tale che
$$ d(p, p') = \delta \qquad \text{e} \qquad d(p', q) = d(p, q) - \delta . $$ {#eq:hori-first-step}
:::

::: proof
Sia $S = \{\exp_p v : |v| = \delta\}$. Per il @thm:rgeo-locally-shortest $S$ è l'insieme di tutti i punti a distanza $\delta$ da $p$. È compatto e l'applicazione $x \mapsto d(x, q)$ è continua. Sia $p'$ un punto di $S$ in cui questa funzione è minima.

Sia $c$ una curva da $p$ a $q$. La funzione $d(p, c(t))$ è continua e passa da $0$ a $d(p, q) > \delta$. Quindi $c$ incontra $S$ in un punto $x$. La parte di $c$ prima di $x$ ha lunghezza almeno $\delta$, e la parte dopo $x$ ha lunghezza almeno $d(x, q) \ge d(p', q)$. L'estremo inferiore su tutte le $c$ dà $d(p, q) \ge \delta + d(p', q)$. La disuguaglianza triangolare dà la disuguaglianza opposta.
:::

La @fig:hori-proof(a) mostra il punto $p'$. La dimostrazione del teorema segue la geodetica da $p$ per $p'$.

::: figure fig:hori-proof {fig=g8-hori-proof width=1.0}
La dimostrazione del @thm:hori-hopf-rinow. (a) Il punto $p'$ della piccola sfera attorno a $p$ più vicino a $q$, e la geodetica $\gamma$ per esso. (b) Il passo in $x = \gamma(s)$. Se il punto più vicino $x'$ della piccola sfera attorno a $x$ non fosse su $\gamma$, il cammino minimo da $p$ per $x$ a $x'$ avrebbe un angolo.
:::

::: theorem thm:hori-hopf-rinow (Hopf-Rinow)
Sia $M$ una varietà riemanniana connessa con la distanza $d$.

1. Sia $p \in M$ un punto tale che $\exp_p$ sia definita su tutto $T_pM$. Allora per ogni $q \in M$ esiste una geodetica da $p$ a $q$ di lunghezza $d(p, q)$.
2. Le condizioni seguenti sono equivalenti.
   - (a) Esiste un punto $p \in M$ tale che $\exp_p$ sia definita su tutto $T_pM$.
   - (b) Ogni sottoinsieme chiuso e limitato di $M$ è compatto.
   - (c) $M$ con $d$ è uno spazio metrico completo.
   - (d) $M$ è geodeticamente completa.
:::

Questo è il **teorema di Hopf-Rinow**. Se valgono da (a) a (d), allora la parte 1 vale per ogni punto $p$. Quindi su una varietà connessa completa una geodetica minima unisce due punti qualsiasi.

::: proof
*Piano per 1: parti nella direzione di $p'$ e mostra che ad ogni istante $t$ la distanza da $q$ è diminuita di $t$.*

Sia $q \ne p$ e $r = d(p, q)$. Prendi $\delta < r$ e $p'$ dal @lem:hori-small-sphere. Allora $p' = \exp_p(\delta v)$ con $|v| = 1$. Per ipotesi la geodetica $\gamma(t) = \exp_p(tv)$ è definita per ogni $t \ge 0$. Sia
$$ A = \{ t \in [\delta, r] : d(\gamma(t), q) = r - t \} . $$ {#eq:hori-good-times}
Mostriamo che $r \in A$. Allora $d(\gamma(r), q) = 0$ e $\gamma$ su $[0, r]$ è una geodetica di lunghezza $r$ da $p$ a $q$.

L'insieme $A$ contiene $\delta$ per l'@eq:hori-first-step, quindi non è vuoto. È chiuso, poiché tutti e due i membri dell'equazione sono continui in $t$. Sia $s$ il suo elemento massimo e supponi che $s < r$. Poni $x = \gamma(s)$. Allora $d(x, q) = r - s > 0$.

*Il passo in $x$.* Applica il @lem:hori-small-sphere a $x$ e $q$. Dà un $\delta' > 0$ con $\delta' < r - s$ e un punto $x'$ con $d(x, x') = \delta'$ e $d(x', q) = r - s - \delta'$. La disuguaglianza triangolare dà
$$ d(p, x') \ge d(p, q) - d(x', q) = s + \delta' . $$ {#eq:hori-no-corner}
Sia $c$ la curva che segue $\gamma$ da $p$ a $x$ e poi la geodetica radiale di velocità unitaria da $x$ a $x'$. È liscia a tratti, ha velocità unitaria e la sua lunghezza è $s + \delta'$. Per l'@eq:hori-no-corner è una curva minima da $p$ a $x'$. Quindi è una geodetica per il @cor:rgeo-shortest-is-geodesic, e non ha un angolo in $x$. Parte come $\gamma$, quindi $c = \gamma$ su $[0, s + \delta']$, e $x' = \gamma(s + \delta')$. Quindi $d(\gamma(s + \delta'), q) = r - (s + \delta')$, e $s + \delta' \in A$. Questo contraddice la scelta di $s$. Quindi $s = r$, e 1 è dimostrata.

*(a) implica (b).* Sia $K$ chiuso e limitato, con $d(p, x) \le R$ per ogni $x \in K$. Per 1 ogni $x \in K$ è $\exp_p v$ con $|v| = d(p, x) \le R$. Quindi $K$ è un sottoinsieme chiuso di $\exp_p(\{|v| \le R\})$. Questo insieme è compatto come immagine continua di un insieme compatto. Quindi $K$ è compatto.

*(b) implica (c).* Una successione di Cauchy è limitata. La sua chiusura è chiusa e limitata, quindi è compatta per (b). Quindi la successione ha una sottosuccessione convergente, e una successione di Cauchy con una sottosuccessione di questo tipo converge.

*(c) implica (d).* Sia $\gamma$ una geodetica di velocità unitaria sul suo intervallo massimale, e sia $b$ l'estremo destro. Supponi che $b < \infty$, e sia $t_k \to b$ con $t_k < b$. Allora $d(\gamma(t_k), \gamma(t_l)) \le |t_k - t_l|$, quindi $(\gamma(t_k))$ è una successione di Cauchy. Per (c) ha un limite $x$. Prendi $W \ni x$ e $\varepsilon$ dal @lem:rgeo-uniformly-normal. Per $k$ sufficientemente grande si ha $y = \gamma(t_k) \in W$ e $b - t_k < \varepsilon$. Poiché $\exp_y$ è definita sulla palla di raggio $\varepsilon$ in $T_yM$, la geodetica $\gamma$ esiste almeno fino all'istante $t_k + \varepsilon > b$. Questo contraddice la scelta di $b$. Per l'estremo sinistro usa $\gamma(-t)$. Una geodetica di velocità diversa è un cambio di parametro, e le geodetiche costanti esistono per ogni istante.

*(d) implica (a).* Questo è chiaro, poiché $M$ non è vuota.
:::

La dimostrazione di 1 usa solo geodetiche da $p$, e non la completezza di $d$. Per le superfici il teorema è il @thm:ccs-hopf-rinow, che G3 enuncia senza dimostrazione.

## Palle

Per $r > 0$ la palla aperta è $B_r(p) = \{x : d(p, x) < r\}$, e la palla chiusa è $\bar{B}_r(p) = \{x : d(p, x) \le r\}$. In uno spazio metrico generale $\bar{B}_r(p)$ può essere più grande della chiusura di $B_r(p)$. Sulla varietà connessa $M$ coincidono. Sia $d(p, x) = r$ e $0 < \varepsilon < r$. Una curva da $p$ a $x$ di lunghezza minore di $r + \varepsilon$ ha un punto $y$ con $d(p, y) = r - \varepsilon$. Il resto della curva è più corto di $2\varepsilon$, quindi $d(x, y) < 2\varepsilon$ e $y \in B_r(p)$.

La condizione (b) vale esattamente quando tutte le palle chiuse sono compatte. Se $M$ non è completa, le palle chiuse piccole sono comunque compatte, ma alcune grandi non lo sono (@fig:hori-balls).

::: figure fig:hori-balls {fig=g8-hori-balls width=1.0}
Palle chiuse attorno a $p$ di raggi $0.5$, $1$ e $1.5$. (a) Nel piano ogni palla chiusa è compatta. (b) Nel piano privato di un punto $o$ alla distanza $1$ da $p$, la palla di raggio $0.5$ è compatta. Le due più grandi non lo sono, poiché manca $o$. Nessuna curva minima da $p$ raggiunge i punti sulla linea tratteggiata.
:::

::: pitfall pit:hori-converse (Che cosa il teorema non dice)
Una geodetica minima può non essere l'unica: due punti antipodali di $S^2$ ne hanno infinite. Una geodetica che esiste per ogni istante non è necessariamente minima per lunghezze grandi. Il viceversa della parte 1 non vale per il disco aperto.
:::

::: check chk:hori-theorem
1. Dove nella dimostrazione della parte 1 si usa che $\gamma$ esiste fino all'istante $r$?
2. Nel piano forato prendi $p = (-1, 0)$ e $q = (1, 0)$. Quali istanti $t \ge 0$ soddisfano $d(\gamma(t), q) = 2 - t$ per $\gamma(t) = (-1 + t, 0)$?
3. Una varietà completa con due componenti è un controesempio alla parte 1?
:::
