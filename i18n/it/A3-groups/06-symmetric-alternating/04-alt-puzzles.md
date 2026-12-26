---
title: Rompicapo e parità
source: content/A3-groups/06-symmetric-alternating/04-alt-puzzles.md
source_hash: "0bb518de"
translator: agent
reviewed_by: ""
---

Due rompicapo mostrano il segno al lavoro. In ciascuno, un insieme di mosse genera un gruppo di permutazioni, e la questione di quali posizioni siano raggiungibili è la questione di quali permutazioni appartengono al gruppo. Il segno dimostra in fretta che alcune posizioni non sono raggiungibili.

## Il quindici

Il quindici ha 15 tessere numerate in una scatola 4 per 4, con una casella vuota. Una mossa fa scivolare nella casella vuota una tessera vicina. La @fig:alt-opening mostra due disposizioni con la casella vuota in basso a destra. La domanda è quali disposizioni delle tessere si possono raggiungere con le mosse a partire da quella in ordine.

Trattiamo la casella vuota come una sedicesima tessera, il vuoto. Numeriamo le caselle da 1 a 16 riga per riga, e registriamo una posizione con la permutazione delle 16 caselle che porta ogni tessera dal suo posto alla casella attuale. Una mossa scambia il vuoto con una tessera vicina, quindi è una trasposizione di due caselle. Un cammino di $m$ mosse è un prodotto di $m$ trasposizioni e ha segno $(-1)^m$ (@prop:alt-sign-hom).

Ora coloriamo le caselle come una scacchiera, come nel pannello sinistro della @fig:alt-fifteen-parity. Ogni mossa porta il vuoto in una casella dell'altro colore. Se il vuoto finisce al suo posto, ha cambiato colore un numero pari di volte, quindi $m$ è pari.

::: figure fig:alt-fifteen-parity {fig=a3-alt-fifteen-parity width=0.85}
A sinistra: le caselle colorate come una scacchiera, e un cammino del vuoto che torna al suo posto dopo 8 mosse. Ogni mossa cambia il colore della casella del vuoto. A destra: il vuoto compie un giro attorno a un blocco 2 per 2, con le mosse su, sinistra, giù e destra. Le tessere $a$, $b$, $c$ diventano $c$, $a$, $b$: il giro è un 3-ciclo delle tessere.
:::

::: proposition prop:alt-fifteen-puzzle (Parità nel quindici)
Sia data una sequenza di mosse che parte con il vuoto in basso a destra e lo riporta lì. Allora la permutazione delle 15 tessere che ne risulta è pari. Più in generale, il segno della permutazione delle 16 caselle è $(-1)^d$, dove $d$ è il numero di righe più il numero di colonne tra la casella iniziale e quella finale del vuoto.
:::

::: proof
Sia il cammino composto da $m$ mosse. La permutazione delle 16 caselle ha segno $(-1)^m$. Ogni mossa cambia il colore della casella del vuoto, e due caselle hanno lo stesso colore esattamente quando $d$ è pari. Quindi $m$ e $d$ hanno la stessa parità, e il segno è $(-1)^d$. Quando il vuoto torna al suo posto, $d = 0$. La permutazione fissa il posto del vuoto, quindi è una permutazione pari delle altre 15 caselle.
:::

La disposizione di destra nella @fig:alt-opening ha le tessere in ordine, tranne che 14 e 15 sono scambiate, e il vuoto è al suo posto. La sua permutazione è la trasposizione $(14\ 15)$, che è dispari. Quindi nessuna sequenza di mosse la raggiunge. Questa posizione divenne famosa intorno al 1880, e le note di questo capitolo ne raccontano la storia.

Che cosa possono fare le mosse? Il pannello destro della @fig:alt-fifteen-parity porta il vuoto una volta attorno a un blocco 2 per 2, e le tre tessere del blocco ruotano come un 3-ciclo. Per ruotare tre tessere in qualunque punto della scatola, porta il vuoto lungo un cammino $w$ fino a un blocco, fallo ruotare attorno al blocco, e torna indietro lungo lo stesso cammino in senso inverso. Se $c$ è il giro, il risultato è il coniugato $w^{-1} c\, w$ nella notazione della composizione, e per l'@eq:alt-relabel è di nuovo un 3-ciclo. La sezione successiva mostra che i 3-cicli generano le permutazioni pari. L'@exr:alt-fifteen-story ti chiede di ottenere ogni 3-ciclo di tessere in questo modo, il che dimostra che ogni disposizione pari è raggiungibile. La dimostrazione è dovuta a Johnson e Story [@johnson1879], e la @sec:alt-schreier-sims la verifica con un computer.

## Il cubo di Rubik

Il cubo di Rubik ha sei facce, ciascuna divisa in 3 per 3 quadratini. Una mossa ruota una faccia di un quarto di giro. I centri delle facce non si muovono, quindi le mosse permutano gli altri $6 \cdot 8 = 48$ quadratini colorati, le faccette. Le numeriamo come nella @fig:alt-rubik-net, secondo la numerazione del sistema GAP [@gap-rubik]. Il quarto di giro della faccia superiore è
$$ U = (1\ 3\ 8\ 6)(2\ 5\ 7\ 4)(9\ 33\ 25\ 17)(10\ 34\ 26\ 18)(11\ 35\ 27\ 19) . $$
I primi due cicli ruotano la faccia superiore. Gli ultimi tre spostano le righe superiori delle quattro facce laterali: dalla sinistra al retro, dal retro alla destra, dalla destra al fronte e dal fronte alla sinistra. Le altre cinque rotazioni di facce hanno la stessa forma. Il gruppo $G$ del cubo è il sottogruppo di $S_{48}$ generato dalle sei rotazioni di faccia.

::: figure fig:alt-rubik-net {fig=a3-alt-rubik-net width=0.85}
Lo sviluppo del cubo, con la numerazione delle 48 faccette mobili. Le facce sono numerate riga per riga: sopra da 1 a 8, sinistra da 9 a 16, fronte da 17 a 24, destra da 25 a 32, retro da 33 a 40 e sotto da 41 a 48. I centri non si muovono.
:::

La rotazione di faccia $U$ è un prodotto di cinque 4-cicli, quindi è dispari come permutazione delle faccette. Quindi il segno di $S_{48}$ non vincola $G$ da solo. Un conteggio più fine lavora con i cubetti. Un cubetto d'angolo ha tre faccette e un cubetto di spigolo ne ha due, e una mossa porta cubetti d'angolo in cubetti d'angolo e cubetti di spigolo in cubetti di spigolo. Quindi $G$ agisce sugli 8 cubetti d'angolo e sui 12 cubetti di spigolo. Indichiamo con $\operatorname{sgn}_c g$ e $\operatorname{sgn}_e g$ i segni di queste due permutazioni. Entrambi sono omomorfismi su $G$, come composizioni di omomorfismi.

::: proposition prop:alt-rubik-parity (Parità di angoli e spigoli)
Per ogni $g \in G$, $\operatorname{sgn}_c g = \operatorname{sgn}_e g$. Quindi nessuna posizione del cubo ha due cubetti d'angolo scambiati e tutti gli altri al loro posto.
:::

::: proof
L'applicazione $g \mapsto \operatorname{sgn}_c g \operatorname{sgn}_e g$ è un omomorfismo da $G$ a $\{1, -1\}$. Un quarto di giro di una faccia sposta i quattro cubetti d'angolo della faccia con un 4-ciclo e i quattro cubetti di spigolo con un 4-ciclo, quindi entrambi i segni sono $-1$ e il prodotto è $1$. Le sei rotazioni generano $G$, quindi l'omomorfismo è $1$ su tutto $G$. La posizione nell'enunciato avrebbe $\operatorname{sgn}_c g = -1$ e $\operatorname{sgn}_e g = 1$.
:::

Altri due invarianti riguardano le rotazioni dei cubetti nelle loro posizioni. Assegniamo a ogni cubetto d'angolo una torsione di $0$, $1$ o $2$ terzi di giro, misurata rispetto alla sua posizione iniziale, e a ogni cubetto di spigolo un ribaltamento di $0$ o $1$. Sui sei generatori si può verificare che ogni mossa mantiene la somma delle torsioni divisibile per 3 e la somma dei ribaltamenti pari. Enunciamo questi due fatti senza dimostrarli. Ne segue che un singolo angolo ruotato sul posto, come il 3-ciclo $(1\ 9\ 35)$ delle faccette di un angolo, e un singolo spigolo ribaltato, come $(2\ 34)$, non sono raggiungibili.

Le posizioni dei cubetti danno $8! \cdot 12!$ disposizioni, e le torsioni e i ribaltamenti moltiplicano questo numero per $3^8 \cdot 2^{12}$. I tre invarianti dividono il risultato per $2 \cdot 3 \cdot 2 = 12$, quindi
$$ |G| \leq \frac{8! \cdot 3^8 \cdot 12! \cdot 2^{12}}{12} = 43\,252\,003\,274\,489\,856\,000 . $$
In realtà vale l'uguaglianza: ogni posizione che i tre invarianti permettono è raggiungibile. Non lo dimostriamo a mano. La @sec:alt-schreier-sims calcola $|G|$ dai sei generatori e trova questo numero.

::: check chk:alt-puzzles
1. Nel quindici, il vuoto si muove dalla casella in basso a destra a quella in alto a sinistra. La permutazione delle 16 caselle è pari o dispari?
2. La permutazione delle faccette di un quarto di giro ha cinque 4-cicli. Un mezzo giro di una faccia è pari o dispari come permutazione delle 48 faccette?
3. Una posizione del cubo può avere esattamente tre cubetti d'angolo mossi in un 3-ciclo, con tutti gli altri nella loro posizione iniziale e nessuna torsione?
:::
