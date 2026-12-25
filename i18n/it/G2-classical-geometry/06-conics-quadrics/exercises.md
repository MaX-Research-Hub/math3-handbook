---
title: Esercizi
source: content/G2-classical-geometry/06-conics-quadrics/exercises.md
source_hash: "06c291b3"
translator: agent
reviewed_by: ""
---

::: exercise exr:cnq-type-ellipse {level=1}
Dimostra che $3x^2 + 2xy + 3y^2 = 1$ è un'ellisse. Trova i suoi assi e le lunghezze dei suoi semiassi.
:::

::: exercise exr:cnq-ecc-axes {level=1}
Un'ellisse ha semiassi $a = 13$ e $b = 5$. Trova la sua eccentricità e la distanza tra i fuochi. Quali ellissi hanno $e = 1/2$?
:::

::: exercise exr:cnq-parabola-matrix {level=1}
Scrivi le matrici $A$ e $\hat A$ della parabola $y = x^2 + 2x$. Calcola $\det A$ e $\det \hat A$ e verifica il tipo con la tabella del @thm:cnq-affine-classification.
:::

::: exercise exr:cnq-degenerate-family {level=1}
Per quali valori di $t$ la conica $x^2 - y^2 + 2x + t$ è degenere? Trova le sue rette per quei valori di $t$.
:::

::: exercise exr:cnq-normal-form {level=2}
Trova il centro, gli assi e la forma normale euclidea della conica $x^2 + 4xy + y^2 - 6x - 6y + 8$. Verifica la risposta con gli invarianti della @prop:cnq-invariants.
:::

::: exercise exr:cnq-five-concrete {level=2}
Trova la conica per $(0, 0)$, $(1, 0)$, $(0, 1)$, $(2, 1)$, $(1, 2)$ e il suo tipo.
:::

::: exercise exr:cnq-hyperboloid-lines {level=2}
Trova le due rette dell'iperboloide $x^2 + y^2 - z^2 = 1$ per il punto $(1, 1, 1)$, usando la formula per $u_\pm$ nella dimostrazione del @thm:cnq-rulings. Verifica che ciascuna stia sulla superficie.
:::

::: exercise exr:cnq-hyperbola-reflect {level=2}
Sia $P$ un punto di un'iperbole con fuochi $F_1$ e $F_2$. Dimostra che la tangente in $P$ divide a metà l'angolo $F_1 P F_2$. Segui la dimostrazione della parte 1 della @prop:cnq-reflective.
:::

::: exercise exr:cnq-two-spheres {level=3}
Sia $\Pi$ un piano che interseca una delle metà del cono $K$ secondo un'ellisse, come nel @thm:cnq-dandelin. Dimostra che esistono due sfere di Dandelin, una da ciascuna parte di $\Pi$, tangenti a $\Pi$ in $F_1$ e $F_2$. Dimostra che $|PF_1| + |PF_2|$ è lo stesso per ogni punto $P$ dell'ellisse ed è la lunghezza del segmento di generatrice compreso tra le due circonferenze di contatto.
:::

::: exercise exr:cnq-invariant-shape {level=3}
Dimostra che l'area dell'ellisse $q = 0$ è
$$ \frac{\pi \, |\det \hat A|}{(\det A)^{3/2}} . $$
Mostra prima che il secondo membro non cambia né con $q \mapsto \lambda q$ né con un'isometria. Verifica la formula nell'@ex:cnq-euclidean.
:::

::: exercise exr:cnq-ruling-meet {level=3}
Dimostra che due rette distinte della stessa schiera dell'iperboloide $x^2 + y^2 - z^2 = 1$ sono sghembe, e che due rette di schiere diverse si incontrano o sono parallele. Quali coppie sono parallele?
:::

::: exercise exr:cnq-no-lines {level=3}
Dimostra che l'iperboloide a due falde $x^2 + y^2 - z^2 + 1 = 0$ e il paraboloide ellittico $z = x^2 + y^2$ non contengono alcuna retta.
:::

::: exercise exr:cnq-compute-five {level=3 compute=true}
Scegli cinque punti con coordinate intere casuali in $[-10, 10]$, diecimila volte. Usa il pacchetto examples/G2/conic per trovare la conica per essi e il suo tipo. Quale frazione delle coniche è un'ellisse, quale un'iperbole, quale una parabola? Per ciascuna conica non degenere, verifica con `Meets` che la retta tangente in $P_1$ la incontri in un solo punto.
:::

::: exercise exr:cnq-cylinder {level=4 source=dandelin1822}
Il metodo di Dandelin funziona anche per un cilindro. Sia un piano che forma l'angolo $\beta \in (0, \pi/2)$ con l'asse del cilindro $x^2 + y^2 = r^2$. Dimostra con due sfere di raggio $r$ che la sezione è un'ellisse con fuochi nei punti di contatto, semiassi $r$ e $r / \sin\beta$ ed eccentricità $\cos\beta$. Confronta con l'eccentricità $\cos\beta / \cos\alpha$ del cono.
:::

::: exercise exr:cnq-apollonius {level=4 source=heath1896}
Metti l'origine in un vertice di una conica, con l'asse $x$ lungo l'asse della conica. Dimostra che la parabola $y^2 = 2px$ ha la forma $y^2 = \ell x$, e che l'ellisse e l'iperbole della @sec:cnq-conics hanno le forme $y^2 = \ell x - (\ell / d) x^2$ e $y^2 = \ell x + (\ell / d) x^2$, con $\ell = 2b^2/a$ e $d = 2a$. Quindi $y^2$ è uguale all'area $\ell x$ del rettangolo di lati $\ell$ e $x$ per la parabola, le è inferiore per l'ellisse e le è superiore per l'iperbole. Leggi nell'edizione di Heath come Apollonio ricava da qui i nomi delle tre curve.
:::

::: exercise exr:cnq-sylvester {level=4 source=sylvester1852}
Il titolo di Sylvester riguarda le sostituzioni ortogonali reali. Dimostra che una sostituzione ortogonale diagonalizza una forma quadratica, ma che solo i segni degli elementi diagonali sono determinati. Dimostra che due forme diagonali $\sum_i d_i y_i^2$ e $\sum_i e_i z_i^2$, collegate da una sostituzione lineare invertibile, hanno lo stesso numero di coefficienti positivi e di coefficienti negativi. Confronta la tua dimostrazione con quella di Sylvester.
:::

## Parliamone

- I Greci definivano le coniche come sezioni di un cono, la scuola le definisce tramite i fuochi, questo capitolo tramite equazioni di secondo grado. Che cosa rende facile ciascuna definizione e che cosa nasconde?
- Perché cinque punti determinano una conica ma nove punti determinano una cubica? Conta i coefficienti.
- Progetto: scrivi un programma che disegni una conica a partire dai suoi sei coefficienti. Che cosa va storto vicino a una conica degenere?
