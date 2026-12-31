---
title: Funzioni sulle catene
source: content/G5-algebraic-topology/09-cohomology/01-coh-examples.md
source_hash: "bdac137a"
translator: agent
reviewed_by: ""
---

Questa sezione risolve il problema posto all'inizio del capitolo e trasforma la soluzione in cocatene e cobordo.

## Un problema su un grafo

Sia $\mathcal{K}$ il complesso simpliciale con vertici $0, 1, \ldots, 5$ e i sei triangoli
$$ \{0, 1, 3\}, \quad \{1, 3, 4\}, \quad \{1, 2, 4\}, \quad \{2, 4, 5\}, \quad \{0, 2, 5\}, \quad \{0, 3, 5\} , $$ {#eq:coh-annulus}
con tutti i loro lati e vertici (@fig:coh-opening). Il triangolo esterno $0, 1, 2$ e il triangolo interno $3, 4, 5$ non sono riempiti, quindi lo spazio $|\mathcal{K}|$ è una corona circolare. Orienta ogni lato dal vertice minore al vertice maggiore e scrivi $[u, v]$ per il lato con $u < v$.

Assegna un numero $f([u, v])$ a ogni lato. Percorri un cammino chiuso di lati, somma $f$ di ogni lato che il cammino percorre nel verso della freccia e sottrai $f$ di ogni lato che percorre nel verso contrario. Chiama il risultato la somma di $f$ lungo il cammino. Nella @fig:coh-opening i valori sono
$$ f([0,1]) = 2, \ f([1,2]) = -1, \ f([0,2]) = 2, \ f([3,4]) = 2, \ f([4,5]) = -3, \ f([3,5]) = 0 , $$
sui due triangoli del bordo, e sui sei lati tra i due
$$ f([0,3]) = 1, \ f([1,3]) = -1, \ f([1,4]) = 1, \ f([2,4]) = 2, \ f([2,5]) = -1, \ f([0,5]) = 1 . $$
Attorno al triangolo $\{0, 1, 3\}$ la somma è $f([0,1]) + f([1,3]) - f([0,3]) = 2 - 1 - 1 = 0$, e anche gli altri cinque triangoli danno $0$.

La funzione $f$ è una differenza di valori nei vertici? Cioè, esiste una funzione $g$ sui vertici tale che $f([u, v]) = g(v) - g(u)$ per ogni lato? Se esiste, $f$ ha somma $0$ lungo ogni cammino chiuso, poiché i valori di $g$ si cancellano a coppie. Ma attorno al triangolo interno,
$$ f([3,4]) + f([4,5]) - f([3,5]) = 2 - 3 - 0 = -1 \ne 0 . $$
Quindi una $g$ così non esiste. Il motivo è il buco: il triangolo interno è un ciclo che non è bordo di nessuna catena di triangoli.

## Cocatene e cobordo

Le catene simpliciali di $\mathcal{K}$ sono i gruppi abeliani liberi $C_n$ generati dagli $n$-simplessi, con bordo $\partial$ del Capitolo 6 (@def:shom-chain-complex). Una funzione $f$ sui lati si estende linearmente a un omomorfismo $f \colon C_1 \to \mathbb{Z}$. La somma di $f$ lungo un cammino chiuso è $f(z)$ per l'$1$-ciclo $z$ del cammino. La condizione sui triangoli dice che $f(\partial \sigma) = 0$ per ogni triangolo $\sigma$.

In generale, una *$n$-cocatena* di un complesso di catene $C$ a valori in un gruppo abeliano $G$ è un omomorfismo $\varphi \colon C_n \to G$. Su un complesso con una base di simplessi coincide con una funzione dagli $n$-simplessi a $G$. Il *cobordo* di $\varphi$ è la $(n + 1)$-cocatena
$$ \delta \varphi = \varphi \circ \partial_{n+1} , \qquad (\delta \varphi)(\sigma) = \varphi(\partial \sigma) . $$ {#eq:coh-coboundary}
Per una $0$-cocatena $g$, una funzione sui vertici, questo dà $(\delta g)([u, v]) = g(v) - g(u)$. Per una $1$-cocatena $f$ e un triangolo $[u, v, w]$ con $u < v < w$, dà
$$ (\delta f)([u, v, w]) = f([v, w]) - f([u, w]) + f([u, v]) , $$
la somma di $f$ attorno al triangolo. La @fig:coh-coboundary mostra tutti e due i passaggi su un triangolo.

::: figure fig:coh-coboundary {fig=g5-coh-coboundary width=0.85}
Il cobordo su un triangolo. (a) Una funzione $g$ sui vertici. (b) Il suo cobordo $\delta g$ sui lati, il valore alla testa meno il valore alla coda. (c) Il valore di $\delta \delta g$ sul triangolo, la somma di $\delta g$ attorno al triangolo, che è $0$.
:::

Poiché $\partial \partial = 0$, ottieni $\delta \delta \varphi = \varphi \circ \partial \circ \partial = 0$. Una cocatena $\varphi$ con $\delta \varphi = 0$ è un *cociclo*, e una cocatena della forma $\delta \psi$ è un *cobordo*. In questo linguaggio il problema iniziale diventa: $f$ è un $1$-cociclo di $\mathcal{K}$ e non è un cobordo. La Sezione 9.4 definisce il quoziente, il gruppo di coomologia.

Il valore di un cociclo su un ciclo dipende solo dalle classi dei due. Se $z = z' + \partial c$, allora $f(z) = f(z') + (\delta f)(c) = f(z')$. Se $f = f' + \delta g$, allora $f(z) = f'(z) + g(\partial z) = f'(z)$.

## La legge delle maglie di Kirchhoff

Una rete elettrica è un grafo con una caduta di tensione $v(e)$ su ogni lato $e$, misurata lungo la sua freccia. La legge delle maglie di Kirchhoff dice che la somma delle cadute è $0$ lungo ogni cammino chiuso. Allora la somma $g(x)$ delle cadute lungo un cammino da un vertice fissato a $x$ non dipende dal cammino, quindi $v = \delta g$ è il cobordo del potenziale $g$.

La condizione di cociclo $\delta v = 0$ è più debole: sul complesso dell'@eq:coh-annulus è la legge solo per i triangoli. Una tensione che la soddisfa può comunque dare una caduta $-1$ attorno al buco.

::: check chk:coh-examples
1. Sia $g$ la funzione sui vertici di $\mathcal{K}$ con $g(0) = 0$, $g(1) = 2$, $g(2) = g(3) = 1$, $g(4) = 3$ e $g(5) = 0$. Calcola $\delta g$ sui sei lati dei due triangoli di bordo.
2. Sia $f$ un $1$-cociclo di un grafo senza triangoli. Che cosa dice la condizione $\delta f = 0$?
3. Dimostra che ogni $1$-cociclo del bordo di un tetraedro, con i suoi quattro triangoli, è un cobordo.
:::
