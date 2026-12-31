---
title: Soluzioni
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/solutions.md
source_hash: "4dee8fd0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ggb-triangulations
1. Tutti e due sì. Il disco è compatto e il suo bordo nel piano è la circonferenza unitaria, una singola curva chiusa semplice senza vertici. Il quadrato è compatto e il suo bordo è una singola curva chiusa semplice con quattro lati lisci e quattro vertici, ognuno con angolo esterno $\frac{\pi}{2}$.
2. Per ogni scelta dei segni, la faccia con i vertici $\pm\mathbf{e}_1$, $\pm\mathbf{e}_2$, $\pm\mathbf{e}_3$ va nella parte di $S^2$ in un ottante, per esempio $x, y, z \ge 0$. I suoi lati sono quarti di circonferenze massime, ogni angolo è $\frac{\pi}{2}$ e la sua area è $\frac{4\pi}{8} = \frac{\pi}{2}$.
3. Con $m = 2$ i due spigoli inferiori dei rettangoli in una riga sono spigoli diversi che uniscono gli stessi due vertici. Due triangoli che contengono questi spigoli si incontrano in tutti e due i vertici, e l'@exr:ggb-torus-grid mostra che allora la condizione 2 non è soddisfatta.
:::

::: answer chk:ggb-euler-characteristic
1. $V = 5$, $E = 8$ e $F = 5$, quindi $V - E + F = 2$.
2. Ognuno dei $4$ triangoli ottiene un nuovo vertice e tre nuovi spigoli, e diventa tre triangoli. Quindi $V = 4 + 4 = 8$, $E = 6 + 12 = 18$ e $F = 12$, e di nuovo $V - E + F = 2$.
3. Ogni faccia ha $3$ spigoli e ogni spigolo appartiene a $2$ facce, quindi contando le coppie (faccia, spigolo) otteniamo $3F = 2E$. Sostituendo $F = \frac{2E}{3}$ in $V - E + F = 2$ otteniamo $V - \frac{E}{3} = 2$, quindi $E = 3V - 6$ e $F = 2V - 4$.
:::

::: answer chk:ggb-theorem
1. I vertici sono il polo nord e i quattro punti sull'equatore, quindi $V = 5$. Gli spigoli sono quattro quarti di meridiano e quattro archi dell'equatore, quindi $E = 8$ e $F = 4$. Quindi $\chi = 1$. L'area è $2\pi$, l'equatore è una geodetica e non ha angoli, quindi il primo membro dell'@eq:ggb-gauss-bonnet-region è $0 + 2\pi + 0 = 2\pi = 2\pi\chi$.
2. $V - E + F = 0$, quindi $\iint_S K\,dA = 0$.
3. Tutti e tre i termini del primo membro dell'@eq:ggb-gauss-bonnet-region sono $0$, quindi $\chi(\mathcal{T}) = 0$. Un esempio è una fascia di cilindro tra due circonferenze parallele.
:::

::: answer chk:ggb-consequences
1. $2\pi\chi(S) = 4\pi$, quindi $\chi(S) = 2$.
2. Sulla sfera unitaria $K = 1$, quindi il teorema dà $-\pi + A = 2\pi \cdot 0$ e l'area $A$ è $\pi$.
3. Quando $\chi(S) = 2$ la curvatura totale è $4\pi > 0$, e un totale positivo non richiede valori negativi di $K$. Il ragionamento usa il fatto che un totale $\le 0$ e un punto con $K > 0$ danno insieme un punto con $K < 0$. La sfera rotonda ha $K > 0$ in tutti i punti.
:::

::: answer chk:ggb-genus
1. $2\pi\chi = -12\pi$, quindi $\chi = -6 = 2 - 2g$ e $g = 4$.
2. La sfera è l'unione della regione $P_3$ e di tre calotte. Si incontrano lungo tre circonferenze di bordo lisce, e ogni calotta è una regione semplice con $\chi = 1$. Quindi il @lem:ggb-gluing dà $2 = \chi(P_3) + 3$, e $\chi(P_3) = -1$.
3. La proposizione suppone $K > 0$ in tutti i punti. Il toro ha punti dove $K < 0$, e per la @prop:ggb-torus-total non è diffeomorfo a una sfera.
:::

::: answer chk:ggb-poincare-hopf
1. Lungo $(\cos t, \sin t)$ il campo $(y, x)$ è $(\sin t, \cos t) = \big( \cos(\frac{\pi}{2} - t), \sin(\frac{\pi}{2} - t) \big)$. Il suo angolo $\frac{\pi}{2} - t$ diminuisce di $2\pi$, quindi l'indice è $-1$. Il campo $(-y, -x)$ ha angolo $\frac{3\pi}{2} - t$, e anche il suo indice è $-1$.
2. La somma degli indici è $\chi = 2 - 2 \cdot 2 = -2$, quindi ci sono due zeri.
3. La dimostrazione mostra che un campo senza zeri ha $\chi(S) = 0$. Il toro ha $\chi = 0$, quindi non c'è contraddizione, e l'@ex:ggb-torus-field dà un campo sul toro senza zeri.
:::

::: answer chk:ggb-discrete
1. In un vertice dell'ottaedro si incontrano quattro angoli di $\frac{\pi}{3}$, quindi il difetto è $2\pi - \frac{4\pi}{3} = \frac{2\pi}{3}$, e $6 \cdot \frac{2\pi}{3} = 4\pi$. In un vertice del dodecaedro si incontrano tre angoli di $\frac{3\pi}{5}$, quindi il difetto è $2\pi - \frac{9\pi}{5} = \frac{\pi}{5}$, e $20 \cdot \frac{\pi}{5} = 4\pi$.
2. Ogni difetto è $2\pi - 6 \cdot \frac{\pi}{3} = 0$, quindi $2\pi\chi = 0$ e $\chi = 0$.
3. Il solido è il parallelepipedo $[0, 3] \times [0, 2g + 1] \times [0, 1]$ senza $g$ colonne unitarie, e il suo spessore è $1$. Quindi ogni punto a coordinate intere del parallelepipedo sta sulla faccia superiore o su quella inferiore, ed è un vertice di un quadrato unitario di quella faccia. Questi punti sono $4 \cdot (2g + 2) \cdot 2 = 16(g + 1)$.
:::

## Esercizi

::: solution exr:ggb-polyhedra-chi
1. Il cubo ha $V = 8$, $E = 12$, $F = 6$, quindi $V - E + F = 2$.
2. L'ottaedro ha $V = 6$, $E = 12$, $F = 8$, quindi $V - E + F = 2$.
3. Il prisma su un triangolo ha $V = 6$, $E = 9$, $F = 5$. Il prisma su un $n$-gono ha $2n$ vertici, $n$ spigoli in alto, $n$ in basso e $n$ verticali, e $n$ facce laterali insieme alla faccia superiore e a quella inferiore. Quindi $V - E + F = 2n - 3n + (n + 2) = 2$.

Le diagonali aggiungono $6$ spigoli, e ognuna divide una faccia in due, quindi $V = 8$, $E = 18$, $F = 12$, e di nuovo $V - E + F = 2$.
:::

::: solution exr:ggb-ellipsoid
1. L'applicazione lineare $(x, y, z) \mapsto (x/a, y/b, z/c)$ è un diffeomorfismo di $\mathbb{R}^3$ che manda $S$ sulla sfera unitaria. Quindi $\chi(S) = 2$ per il @thm:ggb-chi-invariant, e il @thm:ggb-gauss-bonnet dà $\iint_S K\,dA = 4\pi$.
2. La normale a $S$ in $(x, y, z)$ è parallela al gradiente $(2x/a^2, 2y/b^2, 2z/c^2)$. Su $z = 0$ la sua terza componente è $0$, quindi $\mathbf{N}$ sta nel piano $z = 0$. Sia $\boldsymbol{\gamma}$ di velocità unitaria. Allora $\boldsymbol{\gamma}'$ e $\boldsymbol{\gamma}''$ stanno nel piano, e $\boldsymbol{\gamma}'' \perp \boldsymbol{\gamma}'$. Nel piano i vettori perpendicolari a $\boldsymbol{\gamma}'$ formano una retta, e $\mathbf{N}$ sta su questa retta. Quindi $\boldsymbol{\gamma}''$ è parallelo a $\mathbf{N}$, la sua parte tangente è $\mathbf{0}$, e $\boldsymbol{\gamma}$ è una geodetica (@def:geo-geodesic).
3. La riflessione $z \mapsto -z$ manda $S$ in sé ed è un'isometria, quindi conserva $K$ e l'area. Scambia le due metà, quindi ogni metà ha curvatura totale $\frac{4\pi}{2} = 2\pi$. Nello stesso modo le riflessioni nei tre piani coordinati mandano le otto parti l'una nell'altra, quindi ognuna ha curvatura totale $\frac{4\pi}{8} = \frac{\pi}{2}$.

Il teorema di Gauss-Bonnet dà gli stessi valori. La metà è una regione semplice con una curva di bordo geodetica e nessun vertice, quindi $\iint K\,dA = 2\pi$. La parte nell'ottante è un triangolo, e i suoi lati sono geodetiche per la parte 2. In $(a, 0, 0)$ il piano tangente è $x = a$, e i due lati hanno tangenti $\mathbf{e}_2$ e $\mathbf{e}_3$, quindi l'angolo è $\frac{\pi}{2}$. Lo stesso vale negli altri due vertici. Quindi $\iint K\,dA = 2\pi - 3 \cdot \frac{\pi}{2} = \frac{\pi}{2}$.
:::

::: solution exr:ggb-saddle-index
1. Lungo $\boldsymbol{\beta}(t) = (\cos t, \sin t)$ il campo è $(\cos t, -\sin t) = (\cos(-t), \sin(-t))$. L'angolo $-t$ diminuisce di $2\pi$, quindi l'indice è $-1$.
2. Il gradiente di $x^2 - y^2$ è $(2x, -2y) = 2(x, -y)$. Un fattore positivo non cambia l'angolo, quindi l'indice è $-1$ per la parte 1. Il gradiente di $xy$ è $(y, x)$. Lungo $\boldsymbol{\beta}$ è $(\sin t, \cos t)$, con angolo $\frac{\pi}{2} - t$, quindi l'indice è $-1$.
3. Il gradiente di $x^2 + y^2$ è $2(x, y)$, con angolo $t$, quindi l'indice è $1$. Il gradiente di $-x^2 - y^2$ è $-2(x, y)$, con angolo $t + \pi$, quindi anche il suo indice è $1$. Un massimo e un minimo hanno lo stesso indice.
:::

::: solution exr:ggb-torus-grid
1. I punti della griglia del quadrato danno $mn$ vertici sul toro, poiché i punti sul lato destro sono quelli sul lato sinistro, e quelli in alto sono quelli in basso. Ogni quadratino dà il suo spigolo inferiore e il suo spigolo sinistro, quindi $E = 2mn$ e $F = mn$. Quindi $V - E + F = 0$.
2. Le diagonali aggiungono $mn$ spigoli e dividono ogni quadrato in due, quindi $V = mn$, $E = 3mn$, $F = 2mn$, e di nuovo $V - E + F = 0$.
3. Prima di tutto, la condizione 2 non permette due spigoli diversi $e \ne e'$ che uniscano gli stessi due vertici $\mathbf{p}$ e $\mathbf{q}$. Supponiamo che ce ne siano due. Sia $T$ un triangolo che contiene $e$ e $T'$ un triangolo che contiene $e'$. Un triangolo ha uno spigolo per ogni coppia dei suoi vertici, quindi $T \ne T'$. L'insieme $T \cap T'$ contiene $\mathbf{p}$ e $\mathbf{q}$, quindi per la condizione 2 è uno spigolo di ognuno, con estremi $\mathbf{p}$ e $\mathbf{q}$. In $T$ questo spigolo è $e$, e in $T'$ è $e'$, quindi $e = e'$: contraddizione.

Per $m = 2$ lo spigolo inferiore del rettangolo $[0, \pi] \times [v_j, v_{j+1}]$ e lo spigolo inferiore di $[\pi, 2\pi] \times [v_j, v_{j+1}]$ uniscono tutti e due le immagini di $(0, v_j)$ e $(\pi, v_j)$. Sono spigoli diversi, quindi la condizione 2 non è soddisfatta. Il caso $n = 2$ è uguale, con gli spigoli sinistri.

Ora siano $m, n \ge 3$. Numeriamo le colonne di rettangoli con $i \in \mathbb{Z}_m$. La colonna $i$ ha le rette verticali $i$ e $i + 1$, e poiché $m \ge 3$, due colonne diverse hanno al massimo una retta verticale in comune. Lo stesso vale per le righe. Quindi due rettangoli che si incontrano stanno in un blocco di $2 \times 2$ rettangoli, con $3 \times 3$ punti della griglia. Poiché $m, n \ge 3$, questi $9$ punti della griglia danno $9$ punti distinti del toro, e la carta manda il blocco in modo biunivoco sulla sua immagine. Nel piano i triangoli del blocco soddisfano la condizione 2, quindi la soddisfano anche le loro immagini. Ogni spigolo appartiene a due triangoli, uno da ogni parte, e questa è la condizione 3.
:::

::: solution exr:ggb-genus-two-total
1. Per la @prop:ggb-genus-chi, $\chi(S) = 2 - 2 \cdot 2 = -2$, quindi $\iint_S K\,dA = -4\pi$.
2. Per il @thm:gcv-compact-elliptic, $S$ ha un punto in cui $K > 0$. Poiché $K$ è continua, $K > 0$ su un piccolo disco attorno a quel punto, quindi $A > 0$. L'insieme dove $K = 0$ non contribuisce all'integrale, quindi $A + B = -4\pi$ e $B = -4\pi - A$.
3. Con $A \ge 4\pi$ otteniamo $B \le -4\pi - 4\pi = -8\pi$. Per genere $g$, $A + B = 4\pi(1 - g)$, quindi $B = 4\pi(1 - g) - A \le -4\pi g$. Il toro di rotazione ha $B = -4\pi$ (@exr:ggb-negative-genus), quindi il limite è ottimale per $g = 1$.
:::

::: solution exr:ggb-hemisphere-geodesic
Sulla sfera unitaria $K = 1$, quindi $\iint_R K\,dA$ è l'area di $R$. Ogni regione qui sotto è una regione semplice, quindi $\chi = 1$, e i suoi lati sono archi di circonferenza massima, con $\kappa_g = 0$.

1. L'area è $2\pi$, e l'equatore non ha vertici, quindi il primo membro dell'@eq:ggb-gauss-bonnet-region è $2\pi = 2\pi \cdot 1$.
2. In ogni vertice i due lati si incontrano ad angolo retto, quindi ogni angolo esterno è $\frac{\pi}{2}$, e l'area è $2\pi - \frac{3\pi}{2} = \frac{\pi}{2}$.
3. Il fuso ha due vertici, i poli, ognuno con angolo $\varphi$ e angolo esterno $\pi - \varphi$. Quindi l'area è $2\pi - 2(\pi - \varphi) = 2\varphi$. Per $\varphi = \pi$ questo dà l'emisfero.
4. Gli angoli esterni sono $\frac{\pi}{2}$, $\frac{2\pi}{3}$ e $\frac{2\pi}{3}$, quindi l'area è $2\pi - \frac{11\pi}{6} = \frac{\pi}{6}$. Questa è la somma degli angoli meno $\pi$, come dice il @thm:lgb-girard.
:::

::: solution exr:ggb-euler-from-descartes
1. Un poligono piano convesso con $k$ lati ha somma degli angoli $(k - 2)\pi$. Sia $f$ una faccia con $k_f$ lati. Ogni spigolo appartiene a due facce, quindi $\sum_f k_f = 2E$, e la somma di tutti gli angoli delle facce è $\sum_f (k_f - 2)\pi = 2\pi E - 2\pi F$.
2. La somma degli angoli delle facce è anche la somma, sui vertici, degli angoli in ogni vertice. Quindi la somma dei difetti è $\sum_v (2\pi - \text{angoli in } v) = 2\pi V - 2\pi(E - F)$. Il teorema di Cartesio dice che questa somma vale $4\pi$, quindi $V - E + F = 2$.
3. In un vertice del cubo si incontrano tre angoli retti, quindi il difetto è $2\pi - \frac{3\pi}{2} = \frac{\pi}{2}$, e $8 \cdot \frac{\pi}{2} = 4\pi$. In un vertice dell'ottaedro si incontrano quattro angoli di $\frac{\pi}{3}$, quindi il difetto è $\frac{2\pi}{3}$, e $6 \cdot \frac{2\pi}{3} = 4\pi$.
:::

::: solution exr:ggb-negative-genus
1. Per la @prop:ggb-genus-chi, $\iint_S K\,dA = 4\pi(1 - g) \le 0$. Per il @thm:gcv-compact-elliptic, $K > 0$ in qualche punto, e quindi su un piccolo disco attorno a quel punto. Se fosse $K \ge 0$ in tutti i punti, l'integrale sarebbe $> 0$. Quindi $K < 0$ in qualche punto.
2. Per la parte 1 il genere è $0$, e per il @thm:ggb-classification la superficie è diffeomorfa alla sfera.
3. Per $\mathbf{x}(u, v) = \big( (a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v \big)$ la curvatura è $K = \dfrac{\cos v}{r(a + r\cos v)}$ e $dA = r(a + r\cos v)\,du\,dv$. Poiché $a + r\cos v > 0$, $K < 0$ esattamente dove $\cos v < 0$, cioè $\frac{\pi}{2} < v < \frac{3\pi}{2}$, la metà del toro rivolta verso l'asse. La sua area è
$$ \int_0^{2\pi} \int_{\pi/2}^{3\pi/2} r(a + r\cos v)\,dv\,du = 2\pi r(\pi a - 2r) . $$
Su questo insieme $K\,dA = \cos v\,du\,dv$, quindi $\iint_{K < 0} K\,dA = 2\pi \cdot (-2) = -4\pi$.
:::

::: solution exr:ggb-refinement
Suggerimento. Nella suddivisione baricentrica ogni spigolo vecchio diventa $2$ spigoli, e ogni triangolo ottiene $6$ nuovi spigoli al suo interno, quindi $V' = V + E + F$, $E' = 2E + 6F$, $F' = 6F$. Nella suddivisione nei punti medi $V' = V + E$, $E' = 2E + 3F$, $F' = 4F$. Per la parte 3, esegui la mossa 1 in ogni triangolo e poi la mossa 2 o la mossa 3 nel punto medio di ogni spigolo vecchio. Le mosse non tolgono mai un pezzo di uno spigolo, e la prima mossa dentro un triangolo $T$ aggiunge uno spigolo che va dall'interno di $T$ a un vertice di $T$. Vicino a quel vertice la suddivisione nei punti medi non ha uno spigolo di questo tipo.
:::

::: solution exr:ggb-closed-geodesics-sharp
Suggerimento. Nella parte 1 il pezzo generato dal segmento verticale è un cilindro, e i suoi paralleli sono geodetiche, come sul cilindro; lì $K = 0$, quindi l'ipotesi $K > 0$ non è soddisfatta. Nella parte 2 le ellissi nei piani $z = 0$ e $y = 0$ si incontrano in $(\pm a, 0, 0)$, e così via. Nella parte 3 prendi gli equatori esterno e interno $v = 0$ e $v = \pi$, che sono geodetiche per il ragionamento dell'@exr:ggb-ellipsoid. La dimostrazione usa il fatto che una geodetica chiusa divide $S$ in due regioni semplici, ognuna con $\iint K\,dA = 2\pi$; sul toro nessuno dei due equatori, da solo, lo divide in due parti.
:::

::: solution exr:ggb-index-power
Suggerimento. Sulla circonferenza $z = \rho e^{it}$ il campo $z^n$ è $\rho^n e^{int}$, con angolo $nt$. Vicino a una radice semplice $a$, $f(z) = f'(a)(z - a) + O(\lvert z - a \rvert^2)$ con $f'(a) \ne 0$, e su una piccola circonferenza il campo è $f'(a)(z - a)$ a meno di un piccolo errore (@prop:li-winding-rules). Su una circonferenza grande $f(z) = c z^n (1 + o(1))$. Se $f$ non ha radici, allora per il teorema di Green, come nel @lem:ggb-index-region con $K = 0$, il numero di avvolgimento su ogni circonferenza è quello su una piccola circonferenza, che è $0$.
:::

::: solution exr:ggb-genus-from-gb
Suggerimento. Il toro è $T_k$ incollato a $k$ calotte lungo $k$ circonferenze lisce, e ogni calotta ha $\chi = 1$, quindi $0 = \chi(T_k) + k$. Un diffeomorfismo manda una triangolazione in una triangolazione con gli stessi numeri, quindi i pezzi nella parte 2 hanno $\chi = -1$ e $\chi = -2$. Incollali uno alla volta: $2(-1) + (g - 2)(-2) = 2 - 2g$. Allora $\iint K\,dA = 2\pi(2 - 2g)$.
:::

::: solution exr:ggb-bonnet1848
Fonte: [@bonnet1848]. Per una regione semplice l'@eq:lgb-gauss-bonnet è $\int_C \kappa_g\,ds + \iint_R K\,dA + \sum \theta_l = 2\pi$, e ogni vertice aggiunge il suo angolo esterno. Per un triangolo geodetico $\kappa_g = 0$ e $\theta_l = \pi - \alpha_l$, e otteniamo $\alpha_1 + \alpha_2 + \alpha_3 = \pi + \iint_R K\,dA$. Per una fascia e per una superficie compatta il secondo membro diventa $2\pi\chi$, cioè $0$ e $2\pi\chi(S)$, come nel @thm:ggb-gauss-bonnet-region.
:::

::: solution exr:ggb-poincare1885
Fonte: [@poincare1885]. I campi $(x, y)$ e $(-x, -y)$ sono nodi, con gli angoli $t$ e $t + \pi$. Il campo $(x - y, x + y)$ è $\sqrt{2}\big( \cos(t + \frac{\pi}{4}), \sin(t + \frac{\pi}{4}) \big)$ lungo la circonferenza unitaria, un fuoco con indice $1$. Il campo $(x, -y)$ è una sella con indice $-1$ (@exr:ggb-saddle-index). Quindi il @thm:ggb-poincare-hopf e la @prop:ggb-genus-chi danno $N + F - C = \chi(S) = 2 - 2p$. Sul toro in piedi l'altezza ha un massimo, un minimo e due selle sull'equatore interno, e $2 - 2 = 0$.
:::

::: solution exr:ggb-hopf1927
Fonte: [@hopf1927]. Qui $\mathbf{w}(\mathbf{x}) \cdot \mathbf{x} = -x_2 x_1 + x_1 x_2 - x_4 x_3 + x_3 x_4 = 0$ e $\lvert \mathbf{w}(\mathbf{x}) \rvert = \lvert \mathbf{x} \rvert = 1$, quindi $\mathbf{w}$ è tangente e non ha zeri, e il teorema di Hopf dà caratteristica di Eulero $0$. Sulla circonferenza prendiamo $(-x_2, x_1)$. Per questa idea servono le coordinate a coppie, e $S^2$ ne ha tre. Sulla sfera di dimensione dispari $n$ ci sono $n + 1$ coordinate, un numero pari, quindi lo stesso campo funziona e il risultato concorda con $1 + (-1)^n = 0$. Per $n$ pari la caratteristica di Eulero è $2 \ne 0$, quindi ogni campo tangente ha uno zero.
:::

::: solution exr:ggb-rado1925
Fonte: [@rado1925]. Per il ragionamento dell'@exr:ggb-torus-grid due vertici sono uniti da al massimo uno spigolo, quindi $E \le V(V - 1)/2$. Da $3F = 2E$ e $V - E + F = \chi$ otteniamo $V - \frac{E}{3} = \chi$, quindi $E = 3(V - \chi)$. Allora $6(V - \chi) \le V(V - 1)$, cioè $V^2 - 7V + 6\chi \ge 0$. Per la sfera questo è $(V - 3)(V - 4) \ge 0$, e $V = 3$ non è possibile, poiché gli $F = 2$ triangoli avrebbero gli stessi tre vertici e non potrebbero incontrarsi come richiede la condizione 2. Quindi $V \ge 4$, e il tetraedro ne ha $4$. Per il toro $V(V - 7) \ge 0$, quindi $V \ge 7$, e il toro a sette vertici della @fig:ggb-seven-vertex ne ha $7$.
:::

::: solution exr:ggb-mesh-compute
1. Il programma stampa la tabella della @sec:ggb-discrete, con le somme $12.566370614359$, $0.000000000000$, $-12.566370614359$ e $-25.132741228718$.
2. Con i vertici di `Slab(2)` spostati da vettori casuali di lunghezza al massimo $0.1$, alcuni difetti cambiano fino a circa $0.46$. I numeri $V$, $E$ e $F$ non cambiano, e la somma è $-12.566370614359 = -4\pi$ con tutte le cifre stampate, poiché la dimostrazione del @thm:ggb-discrete-gauss-bonnet usa solo i numeri e le somme degli angoli dei triangoli.
3. Senza un triangolo, `Slab(0)` ha $V = 16$, $E = 42$, $F = 27$, quindi $V - E + F = 1$, e la somma dei difetti è $5\pi$. La somma degli angoli del triangolo tolto è $\pi$, e questi angoli non contano più nei suoi tre vertici, quindi la somma dei difetti passa da $4\pi$ a $5\pi$. La maglia non è più chiusa, e il @thm:ggb-discrete-gauss-bonnet non si applica. In ognuno dei tre vertici sul bordo, la quantità giusta è $\pi$ meno gli angoli, come l'angolo esterno nell'@eq:ggb-gauss-bonnet-region. Con questi tre termini la somma è $5\pi - 3\pi = 2\pi = 2\pi \cdot 1$.
:::

::: solution exr:ggb-lean
Da $3F = 2E$ e $V - E + F = 0$ otteniamo $3V - 3E + 2E = 0$, quindi $E = 3V$, e `omega` lo trova. Allora $6V \le V(V - 1)$, quindi $V(V - 7) \ge 0$, e poiché $V > 0$ questo dà $V \ge 7$. La tattica `nlinarith` lo trova.

```lean
example (V E F : ℤ) (hV : 0 < V) (hF : 3 * F = 2 * E) (hχ : V - E + F = 0)
    (hK : 2 * E ≤ V * (V - 1)) : E = 3 * V ∧ 7 ≤ V := by
  have hE : E = 3 * V := by omega
  refine ⟨hE, ?_⟩
  subst hE
  nlinarith
```
:::
