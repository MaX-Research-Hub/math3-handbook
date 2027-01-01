---
title: Un club che si spacca in due
source: content/C5-data-analysis/09-spectral-clustering/01-spc-opening.md
source_hash: "2248b1bd"
translator: agent
reviewed_by: ""
---

Dal 1970 al 1972 W. Zachary osservò un club di karate in un'università. Registrò quali coppie di membri si incontravano fuori dalle lezioni e durante le riunioni del club. Nel corso dello studio l'istruttore e il responsabile del club non si trovarono d'accordo sul prezzo delle lezioni. Il club si spaccò in due e Zachary registrò a quale club si unì ogni membro [@zachary1977]. Il file `karate-edges.csv` contiene i 78 legami tra i 34 membri, e `karate-members.csv` contiene il club di ogni membro.

## I dati come grafo

Numera i membri da 1 a 34, come nell'articolo. Il membro 1 è l'istruttore, con 16 legami, e il membro 34 è il responsabile, con 17 legami. Dopo la spaccatura 17 membri erano nel club dell'istruttore e 17 nel club del responsabile. Il grafo ha un vertice per ogni membro e un arco per ogni legame. È connesso.

Il laplaciano di A1 è $L = D - A$, dove $A$ è la matrice di adiacenza e $D$ la matrice diagonale dei gradi (@def:graph-laplacian). I suoi autovalori sono $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_{34}$. Un autovettore unitario associato a $\lambda_2$ è un vettore di Fiedler, e $\lambda_2$ è la connettività algebrica di D3 (@def:gmx-algebraic-connectivity). Per il club si ha $\lambda_2 = 0.4685$, $\lambda_3 = 0.9092$ e $\lambda_{34} = 18.1367$.

La @fig:spc-fiedler mostra le 34 componenti del vettore di Fiedler in ordine crescente. Fissa il suo segno in modo che il membro 1 abbia una componente negativa. La tabella conta i membri per il segno della loro componente e per il club a cui si sono uniti.

::: figure fig:spc-fiedler {fig=c5-spc-fiedler width=0.95}
Le 34 componenti del vettore di Fiedler del club di karate, in ordine crescente, con dischi per il club dell'istruttore e quadrati per il club del responsabile. Quindici componenti sono negative e 19 positive. Le due componenti segnate con un anello, quelle dei membri 3 e 9, sono positive ma appartengono al club dell'istruttore. La componente più piccola, $-0.4228$, appartiene al membro 17.
:::

| segno della componente | club dell'istruttore | club del responsabile |
| --- | --- | --- |
| negativa | 15 | 0 |
| positiva | 2 | 17 |

Il segno sbaglia due membri, 3 e 9, ed entrambi hanno componenti vicine a 0. Il membro 3 ha la componente 0.0232 e ha legami con sei membri del club dell'istruttore e quattro del club del responsabile, tra cui il membro 9. Il membro 9 ha la componente 0.0516 e ha legami con due membri del club dell'istruttore e tre del club del responsabile. Un membro con un valore vicino a 0 sta tra i due gruppi, e il grafo non può collocarlo con sicurezza.

## Perché il segno di un autovettore

La forma quadratica del laplaciano è $f^{\mathsf T} L f = \sum_{\{i, j\} \in E} (f_i - f_j)^2$ (@prop:laplacian-form). I vettori costanti danno 0, e il vettore di Fiedler dà il valore più piccolo tra i vettori unitari ortogonali a quelli costanti (@eq:gmx-fiedler-min). Quindi assegna valori vicini alle due estremità di ogni arco, eppure deve variare, perché ha media 0 e lunghezza 1. In un grafo con due gruppi densi e pochi archi tra loro il modo migliore di riuscirci è questo: un valore per ogni gruppo, e un salto attraverso i pochi archi che li collegano. Il segno permette così di leggere i gruppi.

La @sec:spc-cuts precisa questa idea. La migliore partizione equilibrata in due gruppi è un problema combinatorio difficile, e il vettore di Fiedler ne risolve un rilassamento. La partizione per il segno taglia 10 legami, mentre la partizione scelta dai membri ne taglia 11.

## Da punti a grafi

La maggior parte dei dati arriva come punti, non come grafi. Il Capitolo 7 ha raggruppato punti secondo le loro distanze dai centri, e la @fig:kmc-rings ha mostrato due anelli che il k-means non riesce a separare. Ogni punto di un anello è vicino ad altri punti dello stesso anello, e gli anelli sono distanti tra loro. Un grafo che collega ogni punto ai suoi vicini ha i due anelli come componenti connesse. Il laplaciano vede queste componenti nel suo nucleo (@thm:laplacian-components).

::: check chk:spc-opening
1. Il grafo del club ha 34 vertici e 78 archi. Calcola la somma dei gradi e la traccia di $L$.
2. Perché il vettore di Fiedler di un grafo connesso ha componenti di entrambi i segni?
3. Cambia il segno del vettore di Fiedler del club. Quali membri il segno sbaglia allora?
:::
