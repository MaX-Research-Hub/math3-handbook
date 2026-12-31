---
title: Contare i buchi
source: content/G5-algebraic-topology/06-singular-homology/01-shom-examples.md
source_hash: "a1df90a2"
translator: agent
reviewed_by: ""
---

Eulero scoprì che ogni poliedro convesso con $V$ vertici, $E$ lati e $F$ facce soddisfa $V - E + F = 2$. Sul toro suddiviso in facce lo stesso conteggio dà $0$. Questa sezione cerca la ragione e la trova nelle curve chiuse della superficie: alcune delimitano una regione, altre no.

## Il conteggio di Eulero

Il cubo ha $8$ vertici, $12$ spigoli e $6$ facce, e $8 - 12 + 6 = 2$. Il tetraedro ha $4 - 6 + 4 = 2$ e l'ottaedro ha $6 - 12 + 8 = 2$. Ognuna di queste superfici è una sfera suddivisa in poligoni.

Il Capitolo 5 ha suddiviso il toro in $14$ triangoli con $7$ vertici e $21$ lati (@fig:cw-triangulation). Qui $7 - 21 + 14 = 0$. Il quadrato con la parola $a b a^{-1} b^{-1}$ dà il toro con un vertice, due lati e una faccia, e di nuovo $1 - 2 + 1 = 0$. Quindi il conteggio non dipende dalla suddivisione. Dipende dalla superficie, e un buco lo cambia di $2$.

Il conteggio cambia anche quando si aggiunge un vertice in mezzo a un lato, ma le variazioni si compensano. Il nuovo vertice aggiunge $1$ a $V$, e il lato diventa due lati, il che aggiunge $1$ a $E$. Un nuovo lato attraverso una faccia aggiunge $1$ a $E$ e divide la faccia in due, il che aggiunge $1$ a $F$. Il conteggio di Eulero resiste a ognuna di queste operazioni. Questo è un controllo, non una dimostrazione: due suddivisioni di una superficie potrebbero non avere un raffinamento comune, ottenuto con queste operazioni, facile da vedere. La Sezione 6.7 dà la ragione in termini di omologia.

## Curve che delimitano

Su una sfera ogni curva chiusa semplice divide la superficie in due pezzi, ed è il bordo di ogni pezzo. Su un toro questo non vale. La curva $z_2$ della @fig:shom-opening compie un giro attorno al tubo. Se tagli il toro lungo questa curva ottieni un tubo, che è connesso. Quindi $z_2$ non è il bordo di nessun pezzo della superficie. La piccola curva $z_1$ della stessa figura è il bordo di un disco.

Riemann usò queste curve per misurare le superfici. Contò i tagli che una superficie ammette prima di cadere in pezzi. Il primo taglio di una superficie chiusa è una curva chiusa, e ogni taglio successivo va da bordo a bordo. La sfera non ammette tagli. Il toro ne ammette due: il taglio attorno al tubo lascia un tubo, e un taglio lungo il tubo da una circonferenza di bordo all'altra lascia un quadrato. Riemann disse che una superficie che ammette $n$ tagli è $(n+1)$ volte connessa, quindi il toro è tre volte connesso.

## Catene e cicli

Poincaré trasformò il conteggio in algebra. Scrivi il toro come il quadrato della @fig:shom-torus-delta, con un vertice $v$, i tre lati $a$, $b$ e $c$, e i due triangoli $\sigma$ e $\tau$. Ogni lato ha una freccia, e ogni triangolo ha un ordine dei suoi vertici. Una $1$-catena è una somma formale $x a + y b + z c$ con coefficienti interi. Il bordo di un lato è il suo arrivo meno la sua partenza, quindi qui ogni lato ha bordo $v - v = 0$.

Il bordo di un triangolo è la somma dei suoi tre lati, ognuno con segno $+1$ se la sua freccia coincide con l'ordine del triangolo e $-1$ altrimenti. La Sezione 6.3 calcola
$$ \partial \sigma = a + b - c , \qquad \partial \tau = a + b - c . $$
Quindi la catena $\sigma - \tau$ ha bordo $0$. I suoi due triangoli costituiscono l'intero toro, e le due copie di ogni lato si cancellano. Una $1$-catena con bordo $0$ si chiama ciclo, e una $1$-catena che è il bordo di una $2$-catena si chiama bordo. Il lato $a$ è un ciclo, poiché i suoi due estremi sono il vertice $v$. Non è un bordo, poiché ogni bordo $m \, \partial \sigma + n \, \partial \tau$ ha coefficienti uguali in $a$ e $b$.

Il quoziente dei cicli rispetto ai bordi è
$$ \frac{\mathbb{Z} a \oplus \mathbb{Z} b \oplus \mathbb{Z} c}{\mathbb{Z} (a + b - c)} \cong \mathbb{Z}^2 , $$
con le classi di $a$ e $b$ come base. Questo è il gruppo $H_1(T^2)$. Il suo rango $2$ conta le due curve indipendenti che non delimitano niente: la curva attorno al tubo e la curva attraverso il buco. In dimensione $2$ i cicli sono i multipli di $\sigma - \tau$, e non ci sono bordi, quindi $H_2(T^2) \cong \mathbb{Z}$. In dimensione $0$ ogni vertice è un ciclo e niente è un bordo, quindi $H_0(T^2) \cong \mathbb{Z}$.

Ora $V - E + F = 1 - 3 + 2 = 0$ e $1 - 2 + 1 = 0$, dove la seconda somma è $\operatorname{rank} H_0 - \operatorname{rank} H_1 + \operatorname{rank} H_2$. La Sezione 6.7 dimostra che le due somme coincidono sempre. Questo spiega il conteggio di Eulero: è una somma alternata di ranghi di gruppi di omologia, e questi dipendono dallo spazio, non dalla suddivisione.

## Grafi

Per un grafo l'omologia è un conteggio di cicli indipendenti. Prendi il grafo theta, con due vertici $u$ e $w$ e tre lati $e_1$, $e_2$, $e_3$, ognuno da $u$ a $w$. La $1$-catena $x_1 e_1 + x_2 e_2 + x_3 e_3$ ha bordo $(x_1 + x_2 + x_3)(w - u)$. Quindi i cicli sono le catene con $x_1 + x_2 + x_3 = 0$, un gruppo libero con base $e_1 - e_2$ e $e_2 - e_3$. Un grafo non ha $2$-celle, quindi non ci sono bordi in dimensione $1$, e $H_1 \cong \mathbb{Z}^2$. I due cicli di base sono i due lacci del grafo theta, che è omotopicamente equivalente alla figura a otto.

Per ogni grafo finito connesso, i cicli formano un gruppo libero di rango $E - V + 1$. Questo è il numero di lati fuori da un albero massimale, e il rango del gruppo libero $\pi_1$ del grafo (@thm:svk-graph-free). Il gruppo $H_1$ è l'abelianizzazione $\mathbb{Z}^{E - V + 1}$ di questo gruppo libero. La Sezione 6.6 dimostra questa relazione per ogni spazio connesso per archi.

## Il programma

L'omologia conta i buchi in ogni dimensione. Il gruppo $H_0$ conta i pezzi dello spazio, $H_1$ conta le curve chiuse che non delimitano niente, e $H_2$ conta le superfici chiuse dentro lo spazio che non delimitano niente. Il resto del capitolo rende questo preciso in due modi. L'omologia simpliciale lavora con una suddivisione fissata dello spazio in simplessi, e dà un calcolo finito. L'omologia singolare lavora con tutte le applicazioni di simplessi nello spazio. È un invariante dello spazio per definizione, ma le sue catene sono infinite. Il Capitolo 7 dimostra che le due coincidono.

::: check chk:shom-examples
1. Calcola $V - E + F$ per l'icosaedro, con $12$ vertici, $30$ lati e $20$ facce.
2. Sul toro di questa sezione, $a + b$ è un bordo? $a + b - c$ è un bordo?
3. Un grafo connesso ha $10$ vertici e $14$ lati. Qual è il rango del suo gruppo di $1$-cicli?
:::
