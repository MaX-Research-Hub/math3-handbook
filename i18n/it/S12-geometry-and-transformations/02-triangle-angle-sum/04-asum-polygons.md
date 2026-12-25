---
title: Gli angoli di un poligono
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/04-asum-polygons.md
source_hash: "27372dec"
translator: agent
reviewed_by: ""
---

In S7 una diagonale divide una figura a quattro lati in due triangoli, quindi i suoi angoli hanno per somma $360^\circ$ (@prop:prot-four-sides). In questa sezione facciamo lo stesso per un poligono con un numero qualsiasi di lati.

## Angoli interni e poligoni convessi

::: definition def:asum-interior (Angolo interno di un poligono)
L'**angolo interno** di un poligono in un vertice è l'angolo formato dai due lati che si incontrano in quel vertice, all'interno del poligono. La **somma degli angoli di un poligono** è la somma dei suoi angoli interni.
:::

Un poligono è convesso se ciascuno dei suoi angoli interni è minore di $180^\circ$. In S7 abbiamo detto che nessun vertice di un poligono convesso punta verso l'interno. Per un poligono convesso, ogni diagonale sta dentro il poligono. In questa sezione tutti i poligoni sono convessi, tranne nell'ultima parte.

## Divisione in triangoli

La @fig:asum-diagonals mostra un quadrilatero, un pentagono e un esagono. In ciascuno disegniamo tutte le diagonali uscenti da un vertice.

::: figure fig:asum-diagonals {fig=s12-asum-diagonals width=0.95}
Le diagonali uscenti da un vertice dividono un poligono con 4, 5 o 6 lati in 2, 3 o 4 triangoli.
:::

Un poligono con $n$ lati ha $n$ vertici. Dal vertice $A_1$ non ci sono diagonali verso $A_1$ stesso né verso i suoi due vicini $A_2$ e $A_n$. Quindi partono $n - 3$ diagonali da $A_1$. Dividono il poligono in $n - 2$ triangoli.

::: theorem thm:asum-polygon-sum (Somma degli angoli di un poligono)
La somma degli angoli interni di un poligono convesso con $n$ lati è
$$(n - 2) \times 180^\circ.$$
:::

::: proof
Sia il poligono $A_1 A_2 \ldots A_n$. Disegna le diagonali da $A_1$ ad $A_3$, $A_4$, e così via fino ad $A_{n-1}$. Dividono il poligono negli $n - 2$ triangoli $A_1 A_2 A_3$, $A_1 A_3 A_4$, fino ad $A_1 A_{n-1} A_n$.

Ogni angolo di un triangolo è un angolo interno del poligono oppure una sua parte. In $A_1$ gli angoli di tutti i triangoli sono affiancati e riempiono l'angolo interno in $A_1$. In ogni altro vertice, gli angoli di uno o due triangoli riempiono l'angolo interno. Quindi gli angoli degli $n - 2$ triangoli formano insieme gli angoli interni del poligono, senza avanzi. Ogni triangolo dà $180^\circ$ per il @thm:asum-triangle-sum. Quindi la somma è $(n - 2) \times 180^\circ$.
:::

| Lati $n$ | Triangoli $n - 2$ | Somma degli angoli | Ciascun angolo, se regolare |
| --- | --- | --- | --- |
| 3 | 1 | $180^\circ$ | $60^\circ$ |
| 4 | 2 | $360^\circ$ | $90^\circ$ |
| 5 | 3 | $540^\circ$ | $108^\circ$ |
| 6 | 4 | $720^\circ$ | $120^\circ$ |
| 8 | 6 | $1080^\circ$ | $135^\circ$ |
| 10 | 8 | $1440^\circ$ | $144^\circ$ |
| 12 | 10 | $1800^\circ$ | $150^\circ$ |

## Poligoni regolari

Un [[regular-polygon|poligono regolare]] ha lati uguali e angoli uguali. I suoi $n$ angoli uguali ripartiscono la somma degli angoli, come nella @fig:asum-regular.

::: corollary cor:asum-regular-angle (L'angolo di un poligono regolare)
Ciascun angolo interno di un poligono regolare con $n$ lati è
$$\frac{(n - 2) \times 180^\circ}{n}.$$
:::

::: figure fig:asum-regular {fig=s12-asum-regular width=0.95}
Un pentagono, un esagono e un ottagono regolari. Ciascun angolo interno è $540^\circ \div 5 = 108^\circ$, $720^\circ \div 6 = 120^\circ$ e $1080^\circ \div 8 = 135^\circ$.
:::

::: example ex:asum-which-polygon (Dall'angolo al poligono)
(a) Ciascun angolo interno di un poligono regolare è $140^\circ$. Quanti lati ha?

La somma degli $n$ angoli è $140n$ gradi, ma è anche $(n - 2) \times 180$ gradi. Quindi $180n - 360 = 140n$. Allora $40n = 360$ e $n = 9$. È un poligono regolare con 9 lati.

(b) Esiste un poligono regolare con angoli interni di $100^\circ$?

La stessa equazione dà $180n - 360 = 100n$, quindi $80n = 360$ e $n = 4.5$. Un poligono ha un numero intero di lati. Quindi nessun poligono regolare ha angoli di $100^\circ$.
:::

::: pitfall pit:asum-n-triangles (Troppi triangoli)
Ben dice che un esagono ha 6 vertici, quindi si divide in 6 triangoli. Allora la somma dei suoi angoli sarebbe $6 \times 180^\circ = 1080^\circ$. Questo è sbagliato. Le diagonali uscenti da un vertice formano solo $6 - 2 = 4$ triangoli, perché nessuna diagonale va al vertice stesso o ai suoi due vicini. Se dividi da un punto interno, ottieni effettivamente 6 triangoli. Ma gli angoli attorno a quel punto hanno per somma $360^\circ$, e non sono angoli dell'esagono. In entrambi i modi la somma è $720^\circ$.
:::

## Un vertice che punta verso l'interno

Un poligono con un vertice che punta verso l'interno non è convesso. Il suo angolo interno in quel vertice è maggiore di $180^\circ$. La @fig:asum-dart mostra un quadrilatero di questo tipo, una freccia, con un angolo concavo di $230^\circ$ in $C$. La diagonale da $A$ a $C$ sta dentro la freccia e la divide in due triangoli. Quindi anche i suoi angoli hanno per somma $360^\circ$: $40^\circ + 45^\circ + 230^\circ + 45^\circ = 360^\circ$.

::: figure fig:asum-dart {fig=s12-asum-dart width=0.4}
Una freccia: un quadrilatero con un vertice che punta verso l'interno. La diagonale $AC$ la divide in due triangoli, quindi la somma dei suoi angoli è comunque $360^\circ$.
:::

In effetti $(n - 2) \times 180^\circ$ vale per ogni poligono, convesso o no. Ma la dimostrazione per ogni poligono richiede più attenzione, perché una diagonale può stare fuori. Non la diamo in questo libro.

::: check chk:asum-polygons
1. Calcola la somma degli angoli di un poligono con 7 lati.
2. Quattro angoli di un pentagono sono $100^\circ$, $110^\circ$, $95^\circ$ e $125^\circ$. Calcola il quinto angolo.
3. Calcola ciascun angolo interno di un poligono regolare con 15 lati.
4. Esiste un poligono regolare con angoli interni di $165^\circ$? Se sì, quanti lati ha?
:::
