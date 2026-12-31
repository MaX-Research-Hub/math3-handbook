---
title: Sei pronto?
source: content/D3-graph-theory/00-front/02-d3-are-you-ready.md
source_hash: "a93e690f"
translator: agent
reviewed_by: ""
---

Questo test verifica ciò che questo libro usa di D1 Matematica discreta e A1 Algebra lineare. Sono 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte sono alla fine del libro, nella @sec:d3-answers, e ogni risposta indica la sezione di D1 o A1 che insegna l'argomento.

Se rispondi correttamente a 12 domande o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla sua risposta prima di arrivare al capitolo di questo libro che ne ha bisogno. Le domande da 1 a 5 servono dal Capitolo 1 in poi. Le domande da 6 a 8 servono per i Capitoli 2, 3 e 6. Le domande da 9 a 11 servono per i Capitoli 5, 6, 7 e 12. La domanda 12 serve per le Sezioni 5.4 e 10.4, e le domande da 13 a 15 per i Capitoli 10 e 11.

## Grafi

1. Dimostra che nessun grafo ha 9 vertici tutti di grado 3. Quanti archi ha un grafo con 8 vertici di grado 3?
2. Il grafo del cubo $Q_3$ è bipartito? Il grafo di Petersen è bipartito? Dai una dimostrazione per ciascuna risposta.
3. Il grafo $G$ ha i vertici $1, \dots, 6$ e gli archi $12$, $13$, $23$, $34$, $45$, $46$ e $56$. Quali archi di $G$ sono ponti? Enuncia il criterio di D1 che riconosce un ponte dai cicli.
4. Quanti archi ha un albero con 10 vertici? Un albero ha solo vertici di grado 1 e di grado 3, e quattro dei suoi vertici hanno grado 3. Quante foglie ha?
5. Quali tra i grafi $K_4$, $K_5$ e $K_{2,4}$ hanno un circuito euleriano? Enuncia il teorema che usi.

## Accoppiamenti

6. Enuncia il teorema di Hall. Nel grafo bipartito con lati $\{a, b, c, d\}$ e $\{1, 2, 3, 4\}$, i vertici $a$, $b$ e $c$ sono adiacenti solo a 1 e 2, e $d$ è adiacente a 3 e 4. Esiste un accoppiamento che copre $a$, $b$, $c$ e $d$? Indica l'insieme per cui la condizione di Hall non vale, se esiste.
7. Il cammino $P$ ha i vertici $1, \dots, 6$ in ordine, e $M = \{23, 45\}$ è un accoppiamento di $P$. Trova un cammino aumentante per $M$ e l'accoppiamento più grande che se ne ricava. Enuncia il teorema di Berge.
8. Enuncia il teorema di Kőnig. Trova un accoppiamento massimo e una copertura di vertici minima di $K_{2,3}$.

## Colorazioni e grafi piani

9. Spiega perché l'algoritmo goloso colora ogni grafo con al più $\Delta(G) + 1$ colori. Trova $\chi(C_5)$ e $\chi$ del grafo di Petersen.
10. Un grafo planare connesso ha 10 vertici e 15 archi. Quante facce ha? Dimostra che un grafo planare semplice con $n \ge 3$ vertici ha al più $3n - 6$ archi, e deduci che $K_5$ non è planare.
11. Colora gli archi di $K_4$ con tre colori in modo che archi con un estremo comune ricevano colori diversi. Perché $K_3$ ha bisogno di tre colori per i suoi archi?

## Probabilità

12. Ogni vertice di un grafo con $m$ archi si colora a caso di rosso o di blu, ciascuno con probabilità $1/2$, indipendentemente dagli altri vertici. Qual è il numero atteso di archi i cui estremi ricevono colori diversi? Deduci che ogni grafo ha un taglio con almeno $m/2$ archi.

## Algebra lineare

13. Calcola il determinante di $\begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}$ con uno sviluppo per cofattori lungo la prima riga.
14. Sia $A$ la matrice di adiacenza di $K_3$. Calcola $A^2$ e $A^3$. Quante passeggiate chiuse di lunghezza 3 partono da un dato vertice? Come conta la traccia di $A^3$ i triangoli di un grafo?
15. Scrivi il laplaciano $L = D - A$ del cammino con vertici 1, 2 e 3 e archi $12$ e $23$. Dimostra che $(1, 1, 1)$, $(1, 0, -1)$ e $(1, -2, 1)$ sono autovettori di $L$, e trova gli autovalori. Quanti autovalori sono 0, e cosa conta quel numero?
