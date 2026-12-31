---
title: Risposte alla verifica intermedia
source: content/D3-graph-theory/99-back/03-d3-milestone-answers.md
source_hash: "71a0b0a4"
translator: agent
reviewed_by: ""
---

Queste sono le risposte alla @sec:d3-milestone-check. Dopo ogni risposta, le parentesi indicano le sezioni da rileggere. Anche una dimostrazione o una costruzione corretta diversa è valida.

## Connettività e accoppiamenti

1. I cammini $000, 100, 110, 111$ e $000, 010, 011, 111$ e $000, 001, 101, 111$ condividono solo gli estremi. Un quarto cammino uscirebbe da $000$ con un quarto arco, ma $000$ ha grado 3. I tre vicini $100$, $010$ e $001$ di $000$ lo separano da $111$, e due soli vertici non bastano. Il teorema di Menger dice che la dimensione minima di un insieme separante è uguale al numero massimo di questi cammini, qui 3. (@sec:kcon-separators e @sec:kcon-menger.)
2. I blocchi sono il triangolo $abv$, il triangolo $cdv$ e l'arco $ce$. I vertici di taglio sono $v$ e $c$. L'albero dei blocchi è un cammino: il blocco $abv$, il vertice $v$, il blocco $cdv$, il vertice $c$ e il blocco $ce$. (@sec:kcon-blocks.)
3. Prendi $S = \{z\}$. Allora $G - S$ ha i tre triangoli come componenti dispari, quindi $\operatorname{odd}(G - S) - |S| = 2$, e la formula di Tutte-Berge dà al più $(10 - 2)/2 = 4$ archi in un accoppiamento. L'accoppiamento $\{zx, yy'\}$ nel primo triangolo $xyy'$, con un arco in ciascuno degli altri due triangoli, ha 4 archi. Quindi la dimensione massima è 4. (@sec:gmat-tutte e @sec:gmat-tutte-berge.)
4. Prendi un vertice $v$ e tre copie di $K_4$ con un arco suddiviso. Collega $v$ al vertice di suddivisione di ogni copia. Ogni vertice ha grado 3 e il grafo ha 16 vertici. Ogni copia ha 5 vertici, quindi $G - v$ ha tre componenti dispari, e la condizione di Tutte non è soddisfatta per $S = \{v\}$. I tre archi in $v$ sono ponti, quindi il grafo non soddisfa l'ipotesi «nessun ponte» del teorema di Petersen. (@sec:fctr-petersen.)

## Cicli e colorazioni

5. Togli gli $m$ vertici del lato più piccolo. Restano $n > m$ vertici isolati. Un grafo hamiltoniano ha al più $|S|$ componenti quando si toglie un insieme $S$, quindi $K_{m,n}$ non è hamiltoniano. In $K_{3,3}$ le coppie non adiacenti stanno nello stesso lato, e la somma dei loro gradi è $3 + 3 = 6 = n$. Quindi la chiusura le aggiunge tutte, e la chiusura è $K_6$. Per il teorema di Bondy e Chvátal, $K_{3,3}$ è hamiltoniano, come mostra il ciclo attorno all'esagono. (@sec:ham-closure e @sec:ham-toughness.)
6. $M(G)$ ha $2n + 1$ vertici e $3m + n$ archi, quindi $M(C_5)$ ha 11 vertici e 20 archi. Il suo numero cromatico è $\chi(C_5) + 1 = 4$. Non ha triangoli, poiché la costruzione di Mycielski conserva l'assenza di triangoli, e ha il 4-ciclo $v_1 v_2 v_3 u_2$, poiché la copia $u_2$ di $v_2$ è unita ai vicini $v_1$ e $v_3$ di $v_2$. Quindi il suo ciclo più breve ha lunghezza 4. (@sec:vcol-mycielski.)
7. $K_5$ ha 10 archi, e un accoppiamento in esso ha al più 2 archi. Quindi quattro colori coprono al più 8 archi, e $\chi'(K_5) = 5$: il grafo è sovraccarico, quindi è di classe due. $K_{3,4}$ è bipartito con $\Delta = 4$, quindi $\chi'(K_{3,4}) = 4$ per il teorema di Kőnig. (@sec:ecol-konig e @sec:ecol-classes.)
8. Siano $x$ e $y$ i due vertici di un lato. Assegna a $x$ la lista $\{1, 2\}$, a $y$ la lista $\{3, 4\}$, e agli altri quattro vertici le liste $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$ e $\{2, 4\}$. Ogni scelta di colori per $x$ e $y$ esaurisce tutta la lista di un altro vertice. Non tutti i grafi planari sono 4-selezionabili: Voigt costruì un grafo planare che non lo è. Thomassen dimostrò che ogni grafo planare è 5-selezionabile. (@sec:lcol-two-choosable, @sec:lcol-thomassen e @sec:lcol-voigt.)

## Estremale e orientato

9. Per il teorema di Turán, il più grande grafo con 10 vertici e senza $K_4$ è il grafo di Turán $T(10, 3)$, con parti di dimensioni 4, 3 e 3. Ha $45 - 6 - 3 - 3 = 33$ archi. Per il teorema di Mantel, un grafo con 7 vertici e senza triangoli ha al più $\lfloor 49/4 \rfloor = 12$ archi, e $K_{3,4}$ raggiunge questo valore. (@sec:tur-mantel e @sec:tur-turan.)
10. Sì. La somma è $10 = \binom{5}{2}$, e le somme dei primi $k$ termini sono $0, 1, 4, 7, 10$, che sono almeno $\binom{k}{2} = 0, 1, 3, 6, 10$. Quindi la condizione di Landau è soddisfatta. In un torneo che la realizza, $v_1$ perde ogni partita, $v_2$ batte solo $v_1$, e $v_3$, $v_4$, $v_5$ battono $v_1$ e $v_2$ e formano un 3-ciclo orientato. (@sec:dig-kings-scores.)

## Algebra lineare

11. Togli una riga e la colonna corrispondente dalla matrice laplaciana $L = 4I - J$ di $K_4$. Il cofattore è $\det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 3 & -1 \\ -1 & -1 & 3 \end{bmatrix} = 16$. Gli autovalori di $L$ sono 0 e tre volte 4, quindi il conteggio è $(4 \cdot 4 \cdot 4)/4 = 16$. Entrambi concordano con la formula di Cayley $4^{4 - 2}$. (@sec:gmx-matrix-tree.)
12. L'autovalore $k = 3$ ha molteplicità 1. Gli altri due sono le radici di $x^2 - (a - c)x - (k - c) = x^2 + x - 2$, cioè $r = 1$ e $s = -2$. Le loro molteplicità $f$ e $g$ soddisfano $f + g = 9$ e $3 + f - 2g = 0$, poiché la traccia di $A$ è 0. Quindi $f = 5$ e $g = 4$. (@sec:srg-eigenvalues.)

## Planarità

13. Supponi che $K_{3,3}$ sia disegnato nel piano. Non ha triangoli, quindi ogni faccia ha almeno 4 archi sul proprio bordo, e $4f \le 2m = 18$. La formula di Eulero dà $f = 2 - 6 + 9 = 5$, ma $4 \cdot 5 > 18$. Per il grafo di Petersen ogni faccia ha almeno 5 archi, quindi $5f \le 2m = 30$ e $f \le 6$. La formula di Eulero dà $f = 2 - 10 + 15 = 7$, una contraddizione. (@sec:kur-plane-graphs.)
14. Togli la diagonale $\{0, 4\}$. Prendi i lati $\{1, 3, 6\}$ e $\{2, 5, 7\}$. Gli archi $12$, $15$, $32$, $37$, $62$, $65$ e $67$ li collegano direttamente, e i cammini $1, 0, 7$ e $3, 4, 5$ collegano le ultime due coppie. Una suddivisione di $K_5$ richiede cinque vertici di grado 4, ma $V_8$ è cubico. Quindi $V_8$ non è planare, e i suoi sottografi di Kuratowski sono suddivisioni di $K_{3,3}$. (@sec:kur-minors e @sec:kur-kuratowski.)
15. Il quarto vertice è la media dei suoi tre vicini, $(1, 1)$. Il numero di Heawood è $H(2) = \lfloor (7 + \sqrt{97})/2 \rfloor = 8$. Il grafo $K_8$ ha genere $\lceil 4 \cdot 5 / 12 \rceil = 2$ per il teorema di Ringel e Youngs, e richiede 8 colori. (@sec:kur-tutte-embedding e @sec:kur-heawood.)
