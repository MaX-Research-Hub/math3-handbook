---
title: Esercizi
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/exercises.md
source_hash: "5bc449df"
translator: agent
reviewed_by: ""
---

::: exercise exr:ggb-polyhedra-chi {level=1}
Conta $V$, $E$ e $F$, e calcola $V - E + F$, per:

1. un cubo;
2. un ottaedro regolare;
3. un prisma su un triangolo, e un prisma su un poligono di $n$ lati.

Poi taglia ogni faccia del cubo in due triangoli con una diagonale, e calcola di nuovo $V - E + F$.
:::

::: exercise exr:ggb-ellipsoid {level=1}
Sia $S$ l'ellissoide $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$.

1. Calcola $\iint_S K\,dA$.
2. Sia $\boldsymbol{\gamma}$ una curva in cui $S$ incontra uno dei piani coordinati, per esempio $z = 0$. Dimostra che la normale di $S$ lungo $\boldsymbol{\gamma}$ sta in quel piano, e concludi che $\boldsymbol{\gamma}$ è una geodetica.
3. Calcola $\iint K\,dA$ sull'emisfero $z \ge 0$ di $S$, e sulla parte di $S$ nell'ottante $x, y, z \ge 0$.
:::

::: exercise exr:ggb-saddle-index {level=1}
1. Calcola l'indice in $\mathbf{0}$ del campo piano $(x, -y)$ direttamente dalla @def:winding-number.
2. Calcola l'indice in $\mathbf{0}$ del gradiente di $h(x, y) = x^2 - y^2$, e quello del gradiente di $h(x, y) = xy$.
3. Calcola l'indice in $\mathbf{0}$ del gradiente di $h(x, y) = x^2 + y^2$, e di $h(x, y) = -x^2 - y^2$.
:::

::: exercise exr:ggb-torus-grid {level=2}
Dividi il quadrato $[0, 2\pi]^2$ in $m \times n$ quadratini, e portali sul toro di rotazione con la carta della @sec:ggb-triangulations.

1. Conta i vertici, gli spigoli e i quadrati sul toro, e calcola $V - E + F$.
2. Taglia ogni quadrato in due triangoli con una diagonale. Calcola di nuovo $V$, $E$ e $F$.
3. Dimostra che per $m = n = 2$ i triangoli non formano una triangolazione nel senso della @def:ggb-triangulation, mentre per $m, n \ge 3$ sì.
:::

::: exercise exr:ggb-genus-two-total {level=2}
Sia $S$ una superficie compatta di genere $2$.

1. Calcola $\iint_S K\,dA$.
2. Sia $A$ l'integrale di $K$ sull'insieme dove $K > 0$, e $B$ l'integrale sull'insieme dove $K < 0$. Dimostra che $A > 0$ e $B = -4\pi - A$.
3. Ammetti che $A \ge 4\pi$ per ogni superficie compatta, un fatto dimostrato come nell'@exr:gcv-total-at-least. Dimostra che $B \le -8\pi$. Che cosa ottieni per una superficie di genere $g \ge 1$?
:::

::: exercise exr:ggb-hemisphere-geodesic {level=2}
Usa il @thm:ggb-gauss-bonnet-region sulla sfera unitaria.

1. Verifica il teorema per l'emisfero superiore, il cui bordo è l'equatore.
2. Tre quarti di circonferenza massima delimitano la parte della sfera nell'ottante $x, y, z \ge 0$. Calcola i suoi angoli e la sua area.
3. Due meridiani che si incontrano con angolo $\varphi$ ai poli delimitano un fuso. Calcola la sua area.
4. Un triangolo geodetico sulla sfera ha angoli $\frac{\pi}{2}$, $\frac{\pi}{3}$ e $\frac{\pi}{3}$. Calcola la sua area.
:::

::: exercise exr:ggb-euler-from-descartes {level=2}
Supponi di conoscere il teorema di Cartesio (@thm:ggb-descartes) per un poliedro convesso $P$, ma non la formula di Eulero.

1. Dimostra che la somma di tutti gli angoli delle facce di $P$ è $2\pi(E - F)$.
2. Concludi che $V - E + F = 2$.
3. Verifica il teorema di Cartesio per il cubo e per l'ottaedro regolare calcolando ogni difetto angolare.
:::

::: exercise exr:ggb-negative-genus {level=2}
1. Dimostra che una superficie compatta di genere $g \ge 1$ ha un punto in cui $K < 0$.
2. Dimostra che una superficie compatta e connessa con $K \ge 0$ in tutti i punti è diffeomorfa a una sfera.
3. Sul toro di rotazione con raggi $a > r > 0$, determina l'insieme dove $K < 0$ e la sua area.
:::

::: exercise exr:ggb-refinement {level=3}
Sia $\mathcal{T}$ una triangolazione di una regione regolare con $V$ vertici, $E$ spigoli e $F$ triangoli.

1. La suddivisione baricentrica di $\mathcal{T}$ aggiunge un vertice dentro ogni spigolo e dentro ogni triangolo, e divide ogni triangolo in sei. Calcola $V'$, $E'$ e $F'$, e dimostra che $\chi$ non cambia.
2. La suddivisione nei punti medi aggiunge un vertice dentro ogni spigolo, e divide ogni triangolo in quattro unendo i nuovi vertici sui suoi lati. Fai lo stesso.
3. Dimostra che la suddivisione baricentrica è il risultato di mosse del @thm:ggb-refinement. Vale anche per la suddivisione nei punti medi?
:::

::: exercise exr:ggb-closed-geodesics-sharp {level=3}
La @prop:ggb-closed-geodesics-meet suppone $K > 0$. Questo esercizio mostra che l'ipotesi è necessaria, e che la proposizione dice qualcosa.

1. Sia $S$ una superficie di rotazione con un profilo che ha un segmento verticale nella parte centrale ed è convesso altrove, in modo che $K \ge 0$ in tutti i punti. Dimostra che due paralleli nella parte generata dal segmento sono geodetiche chiuse che non si incontrano.
2. Sull'ellissoide con tre semiassi diversi, le tre curve dell'@exr:ggb-ellipsoid sono geodetiche chiuse. Dimostra che due qualsiasi di queste curve si incontrano, come dice la proposizione.
3. Trova due geodetiche chiuse sul toro di rotazione che non si incontrano, e spiega quale passaggio della dimostrazione non funziona in quel caso.
:::

::: exercise exr:ggb-index-power {level=3}
Identifica il piano con i numeri complessi, $z = x + iy$, e un campo con una funzione complessa.

1. Dimostra che il campo $z^n$ ha indice $n$ in $0$, e che $\bar{z}^n$ ha indice $-n$, per $n \ge 1$.
2. Sia $f$ un polinomio di grado $n$ con radici distinte. Dimostra che il campo $f(z)$ ha indice $1$ in ogni radice, e che il suo numero di avvolgimento lungo una circonferenza grande è $n$.
3. Concludi che un polinomio di grado $n \ge 1$ ha una radice, e confronta con il @thm:ggb-poincare-hopf.
:::

::: exercise exr:ggb-genus-from-gb {level=3}
Usa il @lem:ggb-gluing.

1. Sia $T_k$ il toro di rotazione privato dell'interno di $k$ piccole calotte disgiunte. Dimostra che $\chi(T_k) = -k$.
2. Una superficie di genere $g \ge 2$ è l'unione di due copie di $T_1$ e $g - 2$ copie di $T_2$, incollate in fila lungo le loro circonferenze di bordo. Concludi che $\chi = 2 - 2g$ senza usare la @def:ggb-genus.
3. Ricava la curvatura totale di questa superficie.
:::

::: exercise exr:ggb-bonnet1848 {level=4 source=bonnet1848}
Nella sua memoria del 1848 sulla teoria generale delle superfici [@bonnet1848], Bonnet estende il teorema di Gauss sui triangoli geodetici a una regione con per bordo una curva chiusa qualsiasi su una superficie. Usa la curvatura geodetica del bordo, cioè la curvatura della curva vista nel piano tangente. Trova che il suo integrale lungo il bordo più la curvatura totale della regione è $2\pi$ per una regione del tipo di un disco.

1. Scrivi l'enunciato di Bonnet nella notazione del @thm:lgb-gauss-bonnet. Che ruolo hanno gli angoli nei vertici?
2. Ricava da qui il teorema di Gauss: la somma degli angoli di un triangolo geodetico è $\pi$ più la curvatura totale.
3. Bonnet tratta regioni del tipo di un disco. Quale termine va aggiunto per una fascia tra due curve chiuse, e per una superficie compatta? Confronta con il @thm:ggb-gauss-bonnet-region.
:::

::: exercise exr:ggb-poincare1885 {level=4 source=poincare1885}
Nella terza parte della sua memoria sulle curve definite da equazioni differenziali [@poincare1885], Poincaré studia le linee di flusso di un campo vettoriale su una superficie chiusa di genere $p$. Chiama uno zero nodo (nœud), fuoco (foyer) o sella (col), e dimostra che $N + F - C = 2 - 2p$, dove $N$, $F$ e $C$ sono i numeri di nodi, fuochi e selle.

1. Dimostra che i campi piani $(x, y)$, $(-x, -y)$ e $(x - y, x + y)$ hanno indice $1$, e che $(x, -y)$ ha indice $-1$. Quali sono nodi, fuochi e selle?
2. Ricava la formula di Poincaré dal @thm:ggb-poincare-hopf e dalla @prop:ggb-genus-chi, per i campi con zeri di queste tre specie.
3. Metti il toro di rotazione in piedi, come una ruota, e sia $\mathbf{w}$ il gradiente dell'altezza. Trova i suoi zeri, la loro specie, e verifica la formula.
:::

::: exercise exr:ggb-hopf1927 {level=4 source=hopf1927}
In «Vektorfelder in n-dimensionalen Mannigfaltigkeiten» [@hopf1927], Hopf dimostra che la somma degli indici di un campo vettoriale con zeri isolati su una varietà chiusa di qualsiasi dimensione è la sua caratteristica di Eulero. Questo numero si definisce con una decomposizione in celle, come $V - E + F$.

1. Sulla sfera $x_1^2 + x_2^2 + x_3^2 + x_4^2 = 1$ in $\mathbb{R}^4$, dimostra che $\mathbf{w}(\mathbf{x}) = (-x_2, x_1, -x_4, x_3)$ è tangente e non ha zeri. Che cosa dice il teorema di Hopf sulla caratteristica di Eulero di questa sfera?
2. Trova un campo senza zeri sulla circonferenza $x_1^2 + x_2^2 = 1$, e spiega perché la stessa idea non funziona su $S^2$.
3. Spiega perché il teorema della palla pelosa vale per le sfere di dimensione pari e non vale per quelle di dimensione dispari, sapendo che la caratteristica di Eulero della sfera di dimensione $n$ è $1 + (-1)^n$.
:::

::: exercise exr:ggb-rado1925 {level=4 source=rado1925}
Radó dimostrò nel 1925 che ogni superficie ha una triangolazione [@rado1925]. Questo esercizio chiede quanti vertici ha almeno una triangolazione di una superficie compatta.

1. In una triangolazione ogni coppia di vertici è unita da al più uno spigolo. Dimostra che $E \le V(V - 1)/2$.
2. Per una superficie compatta, $3F = 2E$. Dimostra che $E = 3(V - \chi)$.
3. Concludi che una triangolazione della sfera ha $V \ge 4$, e che una triangolazione del toro ha $V \ge 7$. Quali triangolazioni della @sec:ggb-triangulations raggiungono questi limiti?
:::

::: exercise exr:ggb-mesh-compute {level=2 compute=true}
Usa `Slab`, `EulerCharacteristic` e `DefectSum` del pacchetto `examples/G3/mesh`.

1. Riproduci la tabella della @sec:ggb-discrete.
2. Sposta ogni vertice di `Slab(2)` con un vettore casuale di lunghezza al più $0.1$. Dimostra che ogni difetto angolare cambia, ma la somma resta $-4\pi$ a meno degli arrotondamenti.
3. Rimuovi un triangolo da `Slab(0)`. Trova $V - E + F$ e la somma dei difetti della nuova maglia, e spiega la differenza da $2\pi\chi$.
:::

::: exercise exr:ggb-lean {level=2 lean=true}
Una triangolazione del toro soddisfa $3F = 2E$ e $V - E + F = 0$, e ogni coppia di vertici è unita da al più uno spigolo. Completa la dimostrazione che $E = 3V$ e $V \ge 7$. Le tattiche `omega` e `nlinarith` aiutano.

```lean
example (V E F : ℤ) (hV : 0 < V) (hF : 3 * F = 2 * E) (hχ : V - E + F = 0)
    (hK : 2 * E ≤ V * (V - 1)) : E = 3 * V ∧ 7 ≤ V := by
  sorry
```
:::

::: lean exr:ggb-lean
:::
