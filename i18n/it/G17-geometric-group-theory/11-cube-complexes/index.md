---
title: "Complessi cubici e gruppi di Artin ad angoli retti"
source: content/G17-geometric-group-theory/11-cube-complexes/index.md
source_hash: "1c9c4ebd"
translator: agent
reviewed_by: ""
---

Disegna un grafo con una lettera su ogni vertice e fai commutare due lettere esattamente quando un lato unisce i loro vertici. Questo determina un gruppo. Determina anche uno spazio: una circonferenza per ogni lettera e un toro per ogni lato (@fig:spcc-opening).

::: figure fig:spcc-opening {fig=g17-spcc-opening width=1.0}
(a) Un grafo con quattro vertici in fila. (b) I tre quadrati del suo complesso. I lati con la stessa lettera sono incollati lungo le frecce, così ogni quadrato diventa un toro. Le linee colorate uniscono i punti medi di lati opposti. (c) Uno schema del risultato: tori contigui condividono una circonferenza.
:::

Lo spazio è fatto di cubi ed è a curvatura non positiva. La sua geometria risolve il problema della parola del gruppo e mostra che i quozienti finiti separano i suoi elementi. La sorpresa è il numero di altri gruppi che sono sottogruppi di un gruppo di questo tipo. I gruppi fondamentali di molti complessi cubici lo sono. Per un teorema di Agol, il gruppo di ogni $3$-varietà iperbolica chiusa ha un sottogruppo di indice finito dello stesso tipo.

## Obiettivi

Dopo questo capitolo potrai:

- decidere con una condizione combinatoria se un complesso cubico è a curvatura non positiva;
- trovare gli iperpiani di un complesso cubico e usarli per studiare i cammini di lati;
- decidere se due parole sono uguali in un gruppo di Artin ad angoli retti;
- decidere se un complesso di quadrati è speciale e mandare il suo gruppo in un gruppo di Artin ad angoli retti;
- completare un complesso finito a un rivestimento finito e usarlo per separare un elemento da un sottogruppo;
- seguire la catena di teoremi dai complessi cubici alle $3$-varietà.

## Prerequisiti

Dal Capitolo 9 servono i complessi di poligoni e i loro link (@def:catz-link), la curvatura non positiva (@def:catz-nonpositive), il teorema di Cartan e Hadamard (@thm:catz-cartan-hadamard) e il teorema del toro piatto (@thm:catz-flat-torus). Dal Capitolo 1 servono il complesso di Cayley (@thm:wmet-cayley-complex) e i gruppi residualmente finiti (@def:wmet-residually-finite). Usiamo le presentazioni (@thm:pres-dyck), i rivestimenti (@thm:covr-classification) e il gruppo fondamentale di un complesso di celle (@prop:cw-presentation).

I gruppi agiscono a sinistra se non si dice altrimenti, e $[x, y] = xyx^{-1}y^{-1}$. Un *cammino di lati* è una successione di lati orientati in cui ognuno inizia dove finisce il precedente. La sua lunghezza è il numero dei lati. L'inverso di un lato orientato $e$ è $\bar e$. Nel grafo di Cayley il cammino da $g$ con la parola $w$ termina in $gw$.
