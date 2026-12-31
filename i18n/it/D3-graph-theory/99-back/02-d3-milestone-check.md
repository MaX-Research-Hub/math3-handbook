---
title: Verifica intermedia
source: content/D3-graph-theory/99-back/02-d3-milestone-check.md
source_hash: "d28af3ce"
translator: agent
reviewed_by: ""
---

Questa verifica controlla il traguardo del libro: sai dimostrare il teorema di Kuratowski e sai usare gli strumenti che servono per arrivarci. Contiene 15 domande, una o due per ogni capitolo, nelle cinque parti del libro. Rispondi con carta e matita, e usa i programmi del libro solo per controllare una risposta. La maggior parte delle persone ha bisogno di circa 90 minuti. Le risposte sono nella @sec:d3-milestone-answers e ogni risposta indica le sezioni da rileggere.

## Connettività e accoppiamenti

1. Nel cubo $Q_3$, trova tre cammini da $000$ a $111$ che non abbiano alcun vertice interno in comune. Perché non esistono quattro cammini così? Trova un insieme minimo di vertici che separa $000$ da $111$ e indica quale teorema dice che la sua dimensione è uguale al numero dei cammini.
2. Il grafo $G$ ha i triangoli $abv$ e $cdv$, che condividono il vertice $v$, e un altro arco $ce$. Trova i blocchi e i vertici di taglio di $G$ e disegna il suo albero dei blocchi.
3. Il grafo $G$ ha un vertice $z$ unito a un vertice di ciascuno di tre triangoli disgiunti, quindi ha 10 vertici. Usa la formula di Tutte-Berge per trovare la dimensione massima di un accoppiamento di $G$ e trovane uno di questa dimensione.
4. Costruisci un grafo cubico senza accoppiamento perfetto. Quale ipotesi del teorema di Petersen non è soddisfatta?

## Cicli e colorazioni

5. Sia $m < n$. Dimostra che $K_{m,n}$ non ha ciclo hamiltoniano. Poi calcola la chiusura di $K_{3,3}$ e indica che cosa dice il teorema di Bondy e Chvátal su $K_{3,3}$.
6. Quanti vertici e archi ha il grafo di Mycielski $M(C_5)$? Qual è il suo numero cromatico e la lunghezza del suo ciclo più corto?
7. Trova l'indice cromatico di $K_5$ e di $K_{3,4}$ e indica il teorema che sta dietro ciascuna risposta.
8. Assegna ai vertici di $K_{2,4}$ liste di due colori da cui non si può scegliere nessuna colorazione propria. Ogni grafo planare è 4-selezionabile? Indica che cosa dimostra il libro sui grafi planari e le liste.

## Estremale e orientato

9. Trova il numero massimo di archi di un grafo con 10 vertici e senza $K_4$, e il grafo che lo raggiunge. Poi fai lo stesso per 7 vertici e senza triangolo.
10. $(0, 1, 3, 3, 3)$ è la successione di punteggi di un torneo? Usa il teorema di Landau e costruisci il torneo se esiste.

## Algebra lineare

11. Conta gli alberi ricoprenti di $K_4$ in due modi: con un cofattore della matrice laplaciana e con gli autovalori laplaciani.
12. Il grafo di Petersen è fortemente regolare con parametri $(10, 3, 0, 1)$. Trova i suoi autovalori e le loro molteplicità a partire da questi quattro parametri, senza usare il disegno.

## Planarità

13. Usa la formula di Eulero per dimostrare che $K_{3,3}$ non è planare. Poi usa il calibro 5 del grafo di Petersen per dimostrare che il grafo di Petersen non è planare. Non usare il teorema di Kuratowski.
14. Il grafo di Wagner $V_8$ ha vertici $0, \dots, 7$, gli archi $\{i, i + 1\}$ di un ciclo di lunghezza 8 (modulo 8) e le quattro diagonali lunghe $\{i, i + 4\}$. Trova una suddivisione di $K_{3,3}$ in $V_8$. Perché $V_8$ non può contenere nessuna suddivisione di $K_5$?
15. Disegna $K_4$ con il metodo di Tutte, con il triangolo esterno in $(0, 0)$, $(3, 0)$ e $(0, 3)$. Dove va il quarto vertice? Poi calcola il numero di Heawood $H(2)$ e indica quale grafo mostra che potrebbero servire $H(2)$ colori sulla superficie di genere 2.

## Da dove cominciare

Se hai risposto bene a 12 domande o più, hai raggiunto il traguardo. Passa allora ai libri della @sec:d3-where-next. Se sbagli domande in una parte, rileggi le sezioni indicate nelle relative risposte e rifai le domande di quella parte una settimana dopo.
