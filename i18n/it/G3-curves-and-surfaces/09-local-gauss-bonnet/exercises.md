---
title: Esercizi
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/exercises.md
source_hash: "19c9ca06"
translator: agent
reviewed_by: ""
---

::: exercise exr:lgb-three-right-angles {level=1}
1. Trova un triangolo geodetico sulla sfera unitaria con tre angoli retti, e verifica su questo triangolo il @thm:lgb-girard.
2. Dimostra che sulla sfera di raggio $r$ ogni triangolo geodetico con tre angoli retti ha area $\pi r^2/2$, un ottavo della sfera.
3. Un triangolo geodetico nel piano, o su una superficie con $K \le 0$, può avere tre angoli retti?
:::

::: exercise exr:lgb-disc {level=1}
Verifica il @thm:lgb-gauss-bonnet nel piano per le seguenti regioni semplici, con il bordo percorso in senso antiorario.

1. Un quadrato di lato $c$.
2. Il semidisco $x^2 + y^2 \le r^2$, $y \ge 0$.
:::

::: exercise exr:lgb-cap-holonomy {level=1}
Sulla sfera di raggio $r$, sia $C_\rho$ la circonferenza dei punti alla distanza $\rho$ dal polo nord lungo la sfera, con $0 < \rho < \pi r$.

1. Usa il @thm:lgb-holonomy per trovare l'angolo di olonomia di $C_\rho$, percorso in modo che la calotta attorno al polo nord stia alla sua sinistra.
2. Trova l'angolo di olonomia diviso per l'area della calotta, e confrontalo con la @prop:lgb-small-loop.
3. Per quali $\rho$ l'angolo di olonomia è un multiplo di $2\pi$?
:::

::: exercise exr:lgb-spherical-area {level=2}
1. I punti $(1, 1, 1)/\sqrt3$, $(1, -1, -1)/\sqrt3$, $(-1, 1, -1)/\sqrt3$ e $(-1, -1, 1)/\sqrt3$ sono i vertici di un tetraedro regolare. Le circonferenze massime per coppie di questi vertici tagliano la sfera unitaria in quattro triangoli geodetici congruenti. Usa il @thm:lgb-girard per trovare gli angoli di questi triangoli.
2. Verifica il risultato della parte 1 calcolando l'angolo in un vertice con le tangenti ai due lati, come nella dimostrazione del @thm:lgb-girard.
3. Le circonferenze massime per coppie di vertici vicini di un cubo tagliano la sfera unitaria in sei quadrilateri geodetici congruenti. Usa il @thm:lgb-angle-sum per trovare i loro angoli, e verifica il risultato in un vertice del cubo.
:::

::: exercise exr:lgb-pseudosphere-triangle {level=2}
Questo esercizio verifica i numeri dell'@ex:lgb-pseudosphere-triangle, con $A = (0, 1.5)$, $B = (0, 4)$ e $C = (1.5, 2.5)$ nel semipiano.

1. Trova i centri e i raggi delle semicirconferenze per $A$ e $C$ e per $B$ e $C$ che hanno il centro sull'asse $u$.
2. Dimostra che gli angoli del triangolo sono $\arctan\frac{18}{25}$ in $A$, $\arctan\frac85$ in $B$, e l'angolo tra i raggi delle due semicirconferenze in $C$. Trovali in gradi.
3. Trova in forma chiusa l'area $\iint dv\,du/v^2$ del triangolo, usando $\int du/\sqrt{R^2 - (u - c)^2} = \arcsin\big((u - c)/R\big)$. Verifica che è $\pi$ meno la somma degli angoli.
:::

::: exercise exr:lgb-latitude-region {level=2}
Sia $-\pi/2 < v_0 < \pi/2$, e usa la carta e i risultati dell'@ex:lgb-latitude sulla sfera unitaria con la normale esterna.

1. Dimostra che il parallelo $v = v_0$, percorsa verso est, è il bordo orientato positivamente della calotta $z \ge \sin v_0$. Verifica il @thm:lgb-gauss-bonnet per la calotta.
2. Percorri il parallelo verso ovest. Dimostra che la sua curvatura geodetica è $-\tan v_0$, e verifica il @thm:lgb-gauss-bonnet per la calotta $z \le \sin v_0$.
3. La calotta $z \ge \sin v_0$ contiene il polo nord, che la carta non copre. Trova una carta in cui la calotta è una regione semplice.
:::

::: exercise exr:lgb-paris {level=2}
Usa il modello della @sec:lgb-holonomy, con il giorno siderale di $23.93$ ore.

1. Parigi è alla latitudine $48.85^\circ$ nord. Trova l'angolo di rotazione del piano di un pendolo di Foucault a Parigi in un giorno siderale e in un'ora, e il tempo per un giro completo.
2. Un pendolo con un filo di lunghezza $L = 67$ m oscilla con periodo $2\pi\sqrt{L/g}$, dove $g = 9.81\ \mathrm{m/s^2}$. Trova il periodo e la rotazione del piano durante un'oscillazione a Parigi.
3. Trova le latitudini alle quali il piano ruota di $90^\circ$ in un giorno siderale.
:::

::: exercise exr:lgb-angle-derivative {level=3}
Dimostra il @thm:lgb-angle-derivative senza usare una carta. Poni $\mathbf{u} = \mathbf{N} \times \mathbf{v}$, in modo che $\mathbf{w} = \cos\varphi\,\mathbf{v} + \sin\varphi\,\mathbf{u}$ e $\mathbf{N} \times \mathbf{w} = \cos\varphi\,\mathbf{u} - \sin\varphi\,\mathbf{v}$. Calcola $\mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w})$, e usa le relazioni tra $\mathbf{u}$, $\mathbf{v}$ e le loro derivate.
:::

::: exercise exr:lgb-cylinder-geodesics {level=3}
Sul cilindro $\mathbf{x}(u, v) = (\cos u, \sin u, v)$, siano $\boldsymbol{\gamma}_1(t) = \mathbf{x}(0, t)$ e $\boldsymbol{\gamma}_2(t) = \mathbf{x}(t, ct)$ con $c > 0$.

1. Dimostra che $\boldsymbol{\gamma}_1$ e $\boldsymbol{\gamma}_2$ sono geodetiche per $\mathbf{x}(0, 0)$ che si incontrano di nuovo in $\mathbf{x}(0, 2\pi c)$, e trova gli angoli tra loro nei due punti.
2. Supponi che i due archi tra questi punti siano il bordo di una regione semplice. Che cosa direbbe il @thm:lgb-gauss-bonnet? Dimostra che questo è falso.
3. Spiega perché non c'è contraddizione con la @prop:lgb-no-digon.
:::

::: exercise exr:lgb-annulus {level=3}
1. Sia $-\pi/2 < v_1 < v_2 < \pi/2$, e sia $Z$ la zona $\sin v_1 \le z \le \sin v_2$ della sfera unitaria. Percorri la circonferenza inferiore verso est e quella superiore verso ovest, in modo che $Z$ stia alla sinistra di tutte e due. Dimostra che
$$ \oint_{\partial Z} \kappa_g\,ds + \iint_Z K\,dA = 0 . $$
2. Sia $Z$ una regione di una superficie che due archi dividono in due regioni semplici $R_1$ e $R_2$, in modo che ogni arco congiunga il bordo esterno di $Z$ a quello interno. Applica il @thm:lgb-gauss-bonnet a $R_1$ e $R_2$ e somma i risultati. Dimostra che la somma di $\oint \kappa_g\,ds$ su tutte e due le curve di bordo di $Z$ e di $\iint_Z K\,dA$ è $0$, se le curve di bordo sono lisce.
:::

::: exercise exr:lgb-holonomy-per-area {level=3}
Usa il toro $\mathbf{x}(u, v) = ((2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v)$ e il rettangolo $Q = [u_0, u_1] \times [v_0, v_1]$ della sua carta, con $v_1 - v_0 < 2\pi$.

1. Integra l'@eq:lgb-parallel lungo i quattro lati del bordo di $Q$, e dimostra che l'angolo di olonomia è $(u_1 - u_0)(\sin v_1 - \sin v_0)$, il valore nella tabella della @sec:lgb-holonomy.
2. Dividi per l'area dell'immagine di $Q$, e trova il limite per $u_1 \to u_0$ e $v_1 \to v_0$. Confrontalo con $K$.
3. Trova un rettangolo con $v_0 < v_1$ con bordo di angolo di olonomia $0$, anche se $K \ne 0$ in quasi tutti i suoi punti.
:::

::: exercise exr:lgb-gauss1827 {level=4 source=gauss1827}
Nell'Articolo 20 delle sue *Disquisitiones* del 1827 [@gauss1827], Gauss studia un triangolo formato da linee più brevi su una superficie curva. Dimostra che la differenza tra la somma degli angoli e due angoli retti è uguale alla curvatura integrale del triangolo. Per Gauss la curvatura integrale di una regione è l'area della sua immagine sulla sfera ausiliaria con l'applicazione di Gauss, con un segno.

1. Dimostra che la sua curvatura integrale è $\iint K\,dA$, per il @thm:gcv-area-ratio.
2. Enuncia il suo teorema con le parole del @thm:lgb-angle-sum.
3. Negli Articoli da 26 a 29 Gauss confronta un piccolo triangolo geodetico con il triangolo piano che ha gli stessi lati, come nel @thm:lgb-legendre. Sulla sfera di raggio $r$, dimostra che l'eccesso di un triangolo con lati di lunghezza circa $\ell$ è dell'ordine di $\ell^2/r^2$. Trova l'eccesso di un triangolo con tre lati di $100$ km su una sfera di raggio $6371$ km.
:::

::: exercise exr:lgb-bonnet1848 {level=4 source=bonnet1848}
Nella sua memoria del 1848 [@bonnet1848], Bonnet definisce la curvatura geodetica di una curva su una superficie. Prendi una parte di superficie con la geometria di un disco, con per bordo una curva chiusa senza punti angolosi. Bonnet dimostra che l'integrale della curvatura geodetica lungo il bordo e la curvatura integrale della parte hanno somma $2\pi$.

1. Dimostra che questo è il @thm:lgb-gauss-bonnet per una regione semplice con bordo liscio.
2. Dimostra che il teorema per un triangolo geodetico (@thm:lgb-angle-sum) segue dall'enunciato di Bonnet. Arrotonda i vertici del triangolo con piccoli archi di circonferenza in una carta, e fai tendere gli archi ai vertici.
3. Spiega perché nell'enunciato di Bonnet serve la condizione sulla geometria della parte, con l'esempio di una zona della sfera dell'@exr:lgb-annulus.
:::

::: exercise exr:lgb-foucault1851 {level=4 source=foucault1851}
Nella sua nota del 1851 [@foucault1851], Foucault descrive un pendolo con un filo lungo e una palla pesante. Osserva che a un polo il piano dell'oscillazione resta fisso nello spazio mentre la Terra gli ruota sotto, e quindi rispetto al suolo fa un giro ogni giorno siderale. A una latitudine $v_0$ dice che la rotazione rispetto al suolo è la rotazione della Terra moltiplicata per il seno della latitudine.

1. Dimostra che il suo enunciato a un polo è la @prop:lgb-foucault con $v_0 = \pi/2$.
2. Ricava dalla @prop:lgb-foucault il suo enunciato alla latitudine $v_0$.
3. Un altro ragionamento scompone la velocità angolare della Terra in una parte verticale e una parte orizzontale nel luogo del pendolo. Trova la parte verticale, e spiega perché solo questa parte fa ruotare il piano dell'oscillazione rispetto al suolo.
:::

::: exercise exr:lgb-torus-holonomy-compute {level=2 compute=true}
Usa `Holonomy`, `Rectangle` e `Circle` del pacchetto `examples/G3/holonomy` con il toro della @sec:lgb-holonomy.

1. Trova l'angolo di olonomia del parallelo $v = v_0$ per $v_0 = 0.5$, $1$, $2$ e $3$. Scrivi il parallelo come un unico `Piece`, $t \mapsto (2\pi t, v_0)$. Confronta con $-2\pi\sin v_0$, e spiega il valore con il calcolo dell'@exr:lgb-holonomy-per-area per il rettangolo $[0, 2\pi] \times [v_0, \pi]$.
2. Trova l'angolo di olonomia del meridiano $u = 0$ e degli equatori esterno e interno $v = 0$ e $v = \pi$.
3. Per le circonferenze di raggio $\rho = 0.4$, $0.2$, $0.1$ attorno a $(0, 0.6)$ nel piano $(u, v)$, trova l'angolo di olonomia diviso per l'area dell'immagine, e l'errore rispetto a $K = \cos 0.6/(2 + \cos 0.6)$.
:::

::: exercise exr:lgb-lean {level=2 lean=true}
Nel piano, gli angoli esterni di un triangolo hanno somma $2\pi$, che è l'@eq:lgb-turning per un triangolo. Completa la dimostrazione. Il lemma `EuclideanGeometry.angle_add_angle_add_angle_eq_pi` aiuta.

```lean
open EuclideanGeometry in
example (A B C : EuclideanSpace ℝ (Fin 2)) (hAB : A ≠ B) (hBC : B ≠ C) (hCA : C ≠ A) :
    (Real.pi - ∠ C A B) + (Real.pi - ∠ A B C) + (Real.pi - ∠ B C A) = 2 * Real.pi := by
  sorry
```
:::

::: lean exr:lgb-lean
:::
