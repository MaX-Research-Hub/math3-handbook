---
title: Simmetria e accoppiamento
source: content/D11-olympiad-combinatorics/12-games/02-cgt-pairing.md
source_hash: "b71e3fca"
translator: agent
reviewed_by: ""
---

Il metodo delle etichette del @thm:cgt-zermelo risolve in principio ogni gioco finito, ma un gioco con molte posizioni non si può etichettare a mano. Una strategia che possiamo descrivere in una riga è spesso migliore. La strategia più antica di questo tipo copia l'avversario.

## Copiare l'avversario

Due mucchi di 5 sassi stanno su un tavolo. Una mossa consiste nel prendere un numero qualsiasi positivo di sassi da un mucchio, e il giocatore che prende l'ultimo sasso vince. Vince il secondo giocatore: ogni volta che il primo giocatore prende dei sassi da un mucchio, il secondo giocatore ne prende altrettanti dall'altro mucchio. Dopo ogni risposta i due mucchi sono di nuovo uguali. Così il primo giocatore si trova sempre davanti a due mucchi uguali, e il secondo giocatore ha sempre una mossa disponibile. Il gioco è finito, quindi alla fine è il primo giocatore a non poter più muovere.

Questo ragionamento ha tre parti, e ogni ragionamento di questa sezione ha le stesse tre parti. Esiste una classe di posizioni buone, qui le coppie di mucchi uguali. Da una posizione buona ogni mossa porta a una posizione che non è buona. Da una posizione non buona la strategia ha una mossa per tornare a una posizione buona, e dobbiamo verificare che questa mossa sia legale. Il giocatore che torna sempre a una posizione buona non resta mai senza mosse, quindi in un gioco finito perde l'avversario.

Una **strategia di accoppiamento** è una strategia di questo tipo in cui la risposta a ogni mossa è il suo partner in un accoppiamento fisso. Il partner può essere il mucchio dell'altro lato, la casella opposta sulla scacchiera, o l'altro buco di una coppia. Una **strategia a specchio** accoppia ogni mossa con la sua immagine in una simmetria.

::: proposition prop:cgt-round-table (Monete su un tavolo rotondo)
Due giocatori mettono a turno monete uguali su un tavolo rotondo. Ogni moneta deve stare piatta sul tavolo, entro il bordo, e non deve sovrapporsi a una moneta già presente. Il giocatore che non riesce a posare una moneta perde. Allora il primo giocatore ha una strategia vincente.
:::

::: proof
Il tavolo sia un disco di centro $O$, e le monete abbiano raggio $r$. Il primo giocatore mette la prima moneta con il centro in $O$. Poi, ogni volta che il secondo giocatore mette una moneta con centro in $C$, il primo giocatore ne mette una moneta con centro in $C'$, il punto opposto a $C$ rispetto a $O$. Lo mostra il secondo riquadro della @fig:cgt-mirror.

Mostriamo che dopo ogni mossa del primo giocatore le monete sono simmetriche rispetto a $O$. Questo vale dopo la prima moneta. Supponi che valga, e che il secondo giocatore metta una moneta in $C$. Verifichiamo che la risposta in $C'$ sia lecita.

- La moneta in $C'$ sta sul tavolo, poiché il mezzo giro porta il tavolo in sé stesso.
- Non si sovrappone a una vecchia moneta. Se si sovrapponesse a una vecchia moneta in $D$, il mezzo giro mostrerebbe che la moneta in $C$ si sovrappone alla moneta in $D'$. Per la simmetria, $D'$ è anch'essa il centro di una vecchia moneta, e la mossa in $C$ non era legale.
- Non si sovrappone alla nuova moneta in $C$. Due monete si sovrappongono quando i loro centri distano meno di $2r$. La distanza da $C$ a $C'$ è $2\lvert OC \rvert$, quindi una sovrapposizione significa $\lvert OC \rvert < r$. Allora la moneta in $C$ si sovrapporrebbe alla moneta in $O$.

Dopo la risposta le monete sono di nuovo simmetriche. Quindi il primo giocatore ha sempre una mossa disponibile. Le monete non si sovrappongono e stanno nel disco, quindi il numero di monete è al massimo l'area del tavolo divisa per $\pi r^2$, e il gioco finisce. Il secondo giocatore è quello che non riesce a muovere.
:::

La prima mossa è fondamentale. Una moneta al centro è la propria immagine, e impedisce al secondo giocatore di usare l'unico posto in cui la mossa a specchio fallisce. La stessa idea, una prima mossa che rende la posizione simmetrica, vince a Kayles nella Sezione 6 (@exr:cgt-kayles-first).

::: figure fig:cgt-mirror {fig=d11-cgt-mirror}
Primo riquadro: dieci buchi in coppie $(1, 2), (3, 4), \dots, (9, 10)$ e quattro pioli. In ogni riga i dischi sono i pioli. In alto: la situazione iniziale, dove ogni coppia è piena o vuota. Al centro: il primo giocatore sposta il piolo del buco 2 nel buco 7. In basso: il secondo giocatore sposta il piolo del buco 1 nell'8, e ogni coppia è di nuovo piena o vuota. Secondo riquadro: le monete su un tavolo rotondo. La prima moneta sta al centro, e ogni moneta successiva del secondo giocatore, con un numero, ha la sua risposta opposta rispetto al centro.
:::

## Coppie di buchi

::: proposition prop:cgt-pegs (Putnam 2020, Problema B2)
Siano $k$ e $n$ interi con $1 \le k < n$. Alice e Bob giocano con $k$ pioli su una fila di $n$ buchi. All'inizio del gioco, i pioli occupano i $k$ buchi più a sinistra. Una mossa legale consiste nello spostare un singolo piolo in un buco libero qualsiasi più a destra. I giocatori si alternano, con Alice che muove per prima. Il gioco finisce quando i pioli si trovano nei $k$ buchi più a destra, quindi chi deve muovere non può farlo e perde. Per quali valori di $n$ e $k$ Alice ha una strategia vincente?

È il Problema B2 della gara Putnam del 2020 [@putnam2020]. La risposta è: Alice vince esattamente quando $n$ o $k$ è dispari.
:::

Cominciamo dai casi semplici. Per $n = 4$ e $k = 2$, Alice ha quattro mosse dai pioli nei buchi 1 e 2, e una breve ricerca mostra che tutte perdono. Il programma examples/D11/grundy gioca tutte le partite con $n \le 12$ e conferma la risposta. La ricerca suggerisce le coppie di buchi della @fig:cgt-mirror.

::: proof
Numera i buchi da 1 a $n$, da sinistra a destra. Una mossa prende un piolo da un buco $p$ e lo porta in un buco libero $q > p$, e il gioco è finito, poiché la somma dei numeri dei buchi che contengono pioli cresce a ogni mossa.

Dividi i buchi in blocchi. Ogni blocco è una coppia $\{h, h + 1\}$ di buchi contigui oppure un singolo buco, e gli unici buchi singoli ammessi sono il buco 1 e il buco $n$. Diciamo che una posizione è **bilanciata** se ogni coppia è piena o vuota, il buco 1 è vuoto se è singolo, e il buco $n$ contiene un piolo se è singolo.

Mostriamo che il giocatore che deve muovere da una posizione bilanciata perde. La mossa vada da $p$ a $q$. Un piolo nel buco $n$ non può muoversi, e nessun piolo può raggiungere il buco 1, quindi $p$ e $q$ appartengono a coppie, diciamo $p$ nella coppia $A$ e $q$ nella coppia $B$. La coppia $A$ contiene un piolo, quindi è piena, e $B$ ha il buco libero $q$, quindi $B$ è vuota. In particolare $B \ne A$, e poiché $q > p$ la coppia $B$ si trova a destra di $A$. La risposta sposta l'altro piolo di $A$ nell'altro buco di $B$. Questo buco è libero e si trova a destra di ogni buco di $A$, quindi la risposta è legale. Dopo di essa, $A$ è vuota, $B$ è piena, e la posizione è di nuovo bilanciata. Quindi il giocatore che risponde ha sempre una mossa disponibile, e il giocatore che muove da posizioni bilanciate perde alla fine.

Resta da scegliere i blocchi. I pioli iniziano nei buchi $1, \dots, k$.

- Se $n$ e $k$ sono entrambi pari, prendi le coppie $\{1, 2\}, \{3, 4\}, \dots, \{n - 1, n\}$. La situazione iniziale riempie le prime $k/2$ coppie, quindi è bilanciata, e da lì deve muovere Alice. Bob vince.
- Se $n$ e $k$ sono entrambi dispari, prendi le coppie $\{1, 2\}, \dots, \{n - 2, n - 1\}$ e il buco singolo $n$. Alice sposta il piolo del buco $k$ nel buco $n$. I pioli riempiono allora le prime $(k - 1)/2$ coppie e il buco $n$, una posizione bilanciata.
- Se $n$ è dispari e $k$ è pari, prendi il buco singolo 1 e le coppie $\{2, 3\}, \dots, \{n - 1, n\}$. Alice sposta il piolo del buco 1 nel buco $k + 1 \le n$. I pioli riempiono allora i buchi da 2 a $k + 1$, che sono le prime $k/2$ coppie.
- Se $n$ è pari e $k$ è dispari, prendi i buchi singoli 1 e $n$ e le coppie $\{2, 3\}, \dots, \{n - 2, n - 1\}$. Alice sposta il piolo del buco 1 nel buco $n$. I pioli riempiono allora i buchi da 2 a $k$, che sono le prime $(k - 1)/2$ coppie, e il buco $n$.

Negli ultimi tre casi Bob deve muovere da una posizione bilanciata, e Alice vince.
:::

## Due minacce insieme

Un accoppiamento risponde a una minaccia con una mossa. Un giocatore che crea due minacce con una mossa vince, perché l'avversario può rispondere a una sola di esse. Il problema seguente usa questo fatto.

::: proposition prop:cgt-polyhedron (Putnam 2002, Problema B2)
Considera un poliedro con almeno cinque facce tale che esattamente tre spigoli escono da ciascun suo vertice. Due giocatori giocano così: ogni giocatore, a turno, firma il proprio nome su una faccia non ancora firmata. Vince il giocatore che riesce per primo a firmare tre facce che condividono un vertice comune. Dimostra che il giocatore che firma per primo vince sempre giocando nel modo migliore.

È il Problema B2 della gara Putnam del 2002 [@putnam2002].
:::

Usiamo due fatti su un poliedro. I vertici e gli spigoli formano un grafo piano connesso, quindi vale la formula di Eulero $v - e + f = 2$ del @thm:euler-formula. Inoltre due facce si incontrano al più in uno spigolo, quindi le facce oltre gli spigoli di una faccia sono tutte diverse.

::: proof
Troviamo prima una faccia con almeno quattro spigoli. Supponi che ogni faccia sia un triangolo. Ogni spigolo appartiene a due facce, quindi $3f = 2e$. Ogni spigolo ha due estremi e ogni vertice appartiene a tre spigoli, quindi $3v = 2e$. La formula di Eulero dà $\frac{2e}{3} - e + \frac{2e}{3} = 2$, quindi $e = 6$ e $f = 4$. Questo contraddice $f \ge 5$.

Quindi qualche faccia $A$ ha $m \ge 4$ spigoli. Siano $B_1, \dots, B_m$ le facce oltre questi spigoli, in ordine attorno ad $A$, con gli indici presi modulo $m$. Sono facce diverse. Gli spigoli di $A$ adiacenti a $B_i$ e $B_{i+1}$ si incontrano in un vertice di $A$, e le tre facce in questo vertice sono $A$, $B_i$ e $B_{i+1}$.

Il primo giocatore firma $A$. Il secondo giocatore firma una faccia. Scegli $i$ in modo che $B_{i-1}$, $B_i$ e $B_{i+1}$ siano tutte non firmate. Questo è possibile: se il secondo giocatore ha firmato $B_j$, prendi $i = j + 2$, e allora $B_{i-1}$, $B_i$, $B_{i+1}$ sono $B_{j+1}$, $B_{j+2}$, $B_{j+3}$, tutte diverse da $B_j$ perché $m \ge 4$. Il primo giocatore firma $B_i$.

Ora il primo giocatore minaccia di firmare $B_{i-1}$, che completa il vertice di $A$, $B_{i-1}$ e $B_i$, e di firmare $B_{i+1}$, che completa il vertice di $A$, $B_i$ e $B_{i+1}$. Il secondo giocatore ha firmato una faccia, quindi la mossa successiva dà al secondo giocatore al massimo due facce e nessuna vittoria. Quella mossa può bloccare al massimo una delle due minacce. Il primo giocatore firma allora l'altra faccia e vince.
:::

La condizione sulle cinque facce è necessaria. Su un tetraedro il gioco finisce senza un vincitore (@exr:cgt-tetrahedron).

::: check chk:cgt-pairing
1. Nel gioco dei due mucchi, i mucchi contengono 5 e 8 sassi. Chi vince, e con quale prima mossa?
2. Nella dimostrazione della @prop:cgt-round-table, perché il primo giocatore pone la prima moneta al centro?
3. Per $n = 7$ e $k = 3$ nella @prop:cgt-pegs, qual è la prima mossa di Alice e quali sono i blocchi?
4. Nella dimostrazione della @prop:cgt-polyhedron, perché la faccia $A$ deve avere almeno quattro spigoli e non tre?
:::
