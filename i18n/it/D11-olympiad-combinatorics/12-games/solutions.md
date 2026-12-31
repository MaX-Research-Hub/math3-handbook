---
title: Soluzioni
source: content/D11-olympiad-combinatorics/12-games/solutions.md
source_hash: "3f6e3084"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cgt-positions
1. Il numero 15 è un multiplo di 3, quindi il mucchio di 15 è una posizione P e nessuna mossa vince.
2. Le posizioni P sono i mucchi con resto 0 o 2 nella divisione per 7. Da 20, con resto 6, togli 4 e lascia 16. Da 26, con resto 5, togli 3 e lascia 23.
3. Il giocatore che deve muovere da una posizione terminale non ha mosse, quindi con la vittoria normale perde. Il giocatore che ha fatto l'ultima mossa vince, ed è questo il significato di posizione P.
4. Qui $n = 5! + 4 = 124$. Una mossa a un mucchio di al più 3 toglie 121, 122, 123 o 124 sassi, quindi il primo, cioè il numero tolto più 1, sarebbe 122, 123, 124 o 125. Questi sono $2 \cdot 61$, $3 \cdot 41$, $4 \cdot 31$ e $5^3$, e nessuno è primo.
:::

::: answer chk:cgt-pairing
1. I mucchi sono diversi, quindi il primo giocatore vince togliendo 3 sassi dal mucchio di 8. Questo lascia due mucchi di 5.
2. La risposta in $C'$ fallisce solo quando la nuova moneta si sovrappone alla moneta in $C$. Le due monete si sovrappongono quando $|CC'| < 2r$, cioè quando $|OC| < r$, e allora la moneta in $C$ copre il centro. La prima moneta al centro rende questo impossibile, poiché una moneta successiva non può sovrapporsi ad essa.
3. Sia $n$ sia $k$ sono dispari. I blocchi sono le coppie $\{1, 2\}$, $\{3, 4\}$, $\{5, 6\}$ e il buco singolo 7. Alice sposta il piolo dal buco 3 al buco 7, e i pioli sono allora nei buchi 1, 2 e 7.
4. Se ogni faccia ha tre spigoli, il conteggio nella dimostrazione dà $f = 4$, in contrasto con la condizione $f \ge 5$. La doppia minaccia richiede anche $m \ge 4$: con $m = 3$ le facce $B_{j+1}$, $B_{j+2}$, $B_{j+3}$ includerebbero $B_j$.
:::

::: answer chk:cgt-stealing
1. Sulla casella singola la casella d'angolo $c$ è la casella avvelenata, e il primo giocatore non può sceglierla. Il primo giocatore non ha mosse e perde.
2. Mangia la casella accanto a quella avvelenata. Così sparisce tutta la riga tranne la casella avvelenata, e il secondo giocatore non ha mosse.
3. Una casella che $\sigma$ chiede deve essere libera nel gioco fittizio. Le caselle del secondo giocatore fittizio sono quelle che il primo giocatore ha preso seguendo $\sigma$, quindi $\sigma$ non le chiede più. La casella extra è l'unica libera nel gioco fittizio ma già presa nel gioco reale.
4. All'inizio della dimostrazione, per escludere un pareggio: una scacchiera piena contiene sempre una catena per uno dei giocatori, quindi ogni partita ha un vincitore. Allora il teorema di Zermelo dà una strategia vincente a uno dei giocatori. Il furto della strategia usa solo il fatto che un sasso extra non nuoce mai.
:::

::: answer chk:cgt-nim
1. $5 \oplus 6 = 101 \oplus 110 = 011 = 3$. $12 \oplus 10 = 1100 \oplus 1010 = 0110 = 6$. $1 \oplus 2 \oplus 3 = 0$.
2. $3 \oplus 4 \oplus 5 = 2 \ne 0$, quindi è una posizione N. Solo il mucchio di 3 ha la cifra 1 nella posizione 2, quindi l'unica mossa vincente lo riduce a $3 \oplus 2 = 1$.
3. Sopra la cifra 1 più significativa di $s$, i numeri $a_i$ e $a_i \oplus s$ coincidono. In quella posizione $a_i$ ha la cifra 1 e $a_i \oplus s$ ha 0. La prima posizione in cui due numeri differiscono decide quale è più grande.
4. La nim-somma è $a \oplus b \oplus (a \oplus b) = 0$, quindi la posizione è una posizione P per il @thm:cgt-bouton.
:::

::: answer chk:cgt-sprague-grundy
1. $\operatorname{mex} \{0, 2, 3\} = 1$, $\operatorname{mex} \{0, 1, 2\} = 3$ e $\operatorname{mex} \{4\} = 0$.
2. I valori dei mucchi da 0 a 9 sono $0, 1, 0, 1, 2, 3, 2, 0, 1, 0$. Il valore 0 compare in 0, 2, 7 e 9, le posizioni P dell'@ex:cgt-one-three-four.
3. Una mossa vincente porta a un vertice di valore 0. Il vertice in alto ha una sola freccia di questo tipo, verso il vertice di valore 0 nel livello centrale.
4. Il valore è $(4 \bmod 3) \oplus (6 \bmod 4) = 1 \oplus 2 = 3$. In $G$, $1 \oplus 3 = 2 > 1$, quindi lì non c'è nessuna mossa vincente. In $H$, $2 \oplus 3 = 1 < 2$, quindi muovi da 6 a 5, di valore 1. La nuova posizione $(4, 5)$ ha valore $1 \oplus 1 = 0$.
:::

::: answer chk:cgt-computing
1. I valori sono $0, 1, 2, 3, 0, 1, 2, 3, 0$. Le finestre $w_0$ e $w_4$ sono entrambe $(0, 1, 2)$, quindi il periodo è 4 dall'inizio.
2. Qui $K(4) \oplus K(7) = 1 \oplus 2 = 3$. Nella fila di 7, abbatti il terzo e il quarto birillo. Questo lascia file di 2 e 3, con $K(2) \oplus K(3) = 1$, e tutta la posizione ha valore $1 \oplus 1 = 0$.
3. $a_6 = \lfloor 9.70\dots \rfloor = 9$ e $b_6 = 15$; $a_7 = \lfloor 11.32\dots \rfloor = 11$ e $b_7 = 18$. Le differenze sono 6 e 7.
4. Qui $4 = a_3$ e $6 < b_3 = 7$. Quindi $d = 2$, e la mossa toglie 1 sasso da ogni mucchio e raggiunge $(3, 5) = (a_2, b_2)$.
:::

## Esercizi

::: solution exr:cgt-take-three
Sia $P$ l'insieme dei multipli di 4. Una mossa da $4q$ toglie 1, 2 o 3 sassi e lascia un numero che non è un multiplo di 4. Da $4q + r$ con $r \in \{1, 2, 3\}$, la mossa che toglie $r$ sassi raggiunge $4q$. Il mucchio terminale 0 appartiene a $P$. Per il ragionamento della Sezione 1, $P$ è l'insieme delle posizioni P. Il mucchio di 21 è una posizione N, e il primo giocatore toglie 1 sasso. Il mucchio di 40 è una posizione P, e il secondo giocatore vince.
:::

::: solution exr:cgt-powers-two
Una potenza di 2 lascia resto 1 o 2 nella divisione per 3, mai 0. Quindi una mossa da un multiplo di 3 non raggiunge mai un multiplo di 3. Da $3q + 1$ togli 1 sasso, e da $3q + 2$ togli 2 sassi. Il mucchio terminale 0 è un multiplo di 3, quindi i multipli di 3 sono le posizioni P.
:::

::: solution exr:cgt-sub-25
I mucchi 0 e 1 non hanno mosse. Allora ogni valore è il mex dei valori 2 e 5 posizioni prima, dove esistono. I valori dei mucchi da 0 a 13 sono
$$ 0, 0, 1, 1, 0, 2, 1, 0, 0, 1, 1, 0, 2, 1 . $$
Le finestre di lunghezza 5 in posizione 0 e in posizione 7 sono entrambe $(0, 0, 1, 1, 0)$, quindi per il test i valori hanno periodo 7 dall'inizio. Le posizioni P sono i mucchi con resto 0, 1 o 4 nella divisione per 7. Il mucchio di 100 ha resto 2. Togliere 2 sassi lascia 98, con resto 0, e togliere 5 sassi lascia 95, con resto 4. Entrambe le mosse vincono.
:::

::: solution exr:cgt-nim-small
$3 \oplus 5 \oplus 6 = 011 \oplus 101 \oplus 110 = 000$, quindi i mucchi 3, 5 e 6 formano una posizione P. Per i mucchi 2, 5 e 6 la nim-somma è $010 \oplus 101 \oplus 110 = 001 = 1$. Solo il mucchio di 5 ha la cifra 1 nella posizione 1, quindi l'unica mossa vincente toglie 1 sasso da esso e lascia 2, 4 e 6.
:::

::: solution exr:cgt-mex-small
Il mucchio $n$ ha le opzioni $n - 1, \dots, n - \lfloor n/2 \rfloor$. I valori dei mucchi da 0 a 15 sono
$$ 0, 0, 1, 0, 2, 1, 3, 0, 4, 2, 5, 1, 6, 3, 7, 0 . $$
Le posizioni P tra essi sono 0, 1, 3, 7 e 15. L'ipotesi è che le posizioni P siano i numeri $2^j - 1$. L'elenco suggerisce anche di più: $\mathcal{G}(2k) = k$ e $\mathcal{G}(2k + 1) = \mathcal{G}(k)$, e una dimostrazione per induzione su $n$ conferma entrambe le regole.
:::

::: solution exr:cgt-tetrahedron
Ogni vertice di un tetraedro appartiene a tre facce, le facce diverse da quella opposta. Ci sono quattro facce, e i giocatori le firmano a turno, quindi ogni giocatore firma esattamente due facce. Tre facce in un vertice richiedono tre firme di uno stesso giocatore, quindi nessuno vince. Il gioco finisce quando tutte e quattro le facce sono firmate.
:::

::: solution exr:cgt-wythoff-small
Le coppie con $b_k \le 20$ sono $(0, 0)$, $(1, 2)$, $(3, 5)$, $(4, 7)$, $(6, 10)$, $(8, 13)$, $(9, 15)$, $(11, 18)$ e $(12, 20)$, per $k$ da $0$ a $8$. Da $(5, 9)$: poiché $5 = b_2$, la mossa che toglie 6 sassi dal secondo mucchio raggiunge $(5, 3)$, una posizione P. Nessuna altra mossa vince. L'unica coppia di $W$ con 9 è $(9, 15)$ a meno dell'ordine, e 15 non è minore di 5. Una mossa da entrambi i mucchi lascia la differenza 4, e l'unica coppia di $W$ con differenza 4 è $(6, 10)$, che non è minore di $(5, 9)$.
:::

::: solution exr:cgt-chomp-square
Il primo giocatore mangia $(1, 1)$. Questo toglie ogni casella tranne la riga in basso e la colonna a sinistra, una L con due bracci di $n - 1$ caselle ciascuno accanto alla casella avvelenata. Ora ogni mossa è in una casella $(j, 0)$ o $(0, j)$ con $j \ge 1$, e taglia un braccio fino a $j - 1$ caselle. Il primo giocatore risponde a una mossa in $(j, 0)$ con la mossa in $(0, j)$, e a una mossa in $(0, j)$ con la mossa in $(j, 0)$. La risposta è legale, poiché l'altro braccio ha ancora $j$ caselle o più. Dopo ogni risposta i due bracci hanno di nuovo lunghezza uguale. Il gioco è finito, quindi alla fine è il secondo giocatore a trovare due bracci vuoti e solo la casella avvelenata, e perde.
:::

::: solution exr:cgt-chomp-two-rows
Una mossa in $(a, 1)$ con $a < t$ dà $(a, b)$. Una mossa in $(a, 0)$ con $1 \le a < b$ dà $(\min(t, a), a)$. La posizione terminale è $(0, 1)$, con $b = t + 1$.

Da $(t, t + 1)$ una mossa dà $(a, t + 1)$ con $a < t$, dove $b - t \ge 2$, oppure $(a, a)$ con $a \le t$, dove $b - t = 0$. Nessuna delle due ha $b = t + 1$.

Da $(t, b)$ con $b \ne t + 1$, o $b \ge t + 2$ oppure $b = t \ge 1$. Nel primo caso la mossa in $(t + 1, 0)$ dà $(t, t + 1)$. Nel secondo caso la mossa in $(t - 1, 1)$ dà $(t - 1, t)$. Quindi le posizioni con $b = t + 1$ sono le posizioni P. La scacchiera piena è $(n, n)$, e la mossa iniziale vincente mangia la casella in alto a destra $(n - 1, 1)$.
:::

::: solution exr:cgt-kayles-first
Se $n$ è dispari, il primo giocatore abbatte il birillo centrale. Se $n$ è pari, il primo giocatore abbatte i due birilli centrali. In entrambi i casi restano due file uguali, una su ogni lato. Accoppia ogni birillo della fila sinistra con il birillo nella stessa posizione della fila destra. Quando il secondo giocatore abbatte uno o due birilli in una fila, il primo giocatore abbatte i loro corrispondenti nell'altra fila. I corrispondenti sono ancora in piedi, poiché le due file erano uguali prima della mossa, e i corrispondenti di due birilli vicini sono vicini. Quindi la risposta è legale, e dopo di essa le file sono di nuovo uguali. Il primo giocatore non resta mai senza mosse, quindi il secondo giocatore perde.
:::

::: solution exr:cgt-nim-sum-props
1. Siano $a_i$ e $b_i$ le cifre di $a$ e $b$ nella posizione $2^i$. Allora $a_i + b_i = (a_i \oplus b_i) + 2 a_i b_i$: si verifica per le quattro coppie di cifre. Moltiplica per $2^i$ e somma su tutte le posizioni.
2. Poiché $d \ge 0$, $a \oplus b \le a + b$. La differenza $2d$ è pari.
3. Se $a \oplus b \oplus c = 0$, allora $c = a \oplus b \le a + b$. Allo stesso modo $a \le b + c$ e $b \le a + c$.
:::

::: solution exr:cgt-dominoes
Sia $O$ il centro della scacchiera, e chiama immagine di una casella quella in cui la porta il mezzo giro attorno a $O$. L'immagine di un domino $D$ è allora un domino $D'$.

Entrambi pari: il secondo giocatore risponde a ogni domino $D$ con $D'$. Allora le caselle coperte formano un insieme che dopo ogni risposta il mezzo giro porta in sé. Prima della mossa $D$ questo vale, quindi le caselle di $D'$ sono libere, poiché quelle di $D$ erano libere. Dobbiamo verificare che $D$ e $D'$ non condividano una casella. Una casella non è mai la propria immagine, perché $O$ è un vertice comune a quattro caselle e non il centro di una casella. Se $D$ contenesse una casella $c$ e la sua immagine, allora $D$ sarebbe formato da queste due caselle, e $O$ sarebbe il punto medio del lato tra loro. Ma $O$ è un vertice delle caselle. Quindi la risposta è legale, e il secondo giocatore non resta mai senza mosse.

$m$ pari e $n$ dispari: ora $O$ è il punto medio del lato tra le due caselle centrali della colonna centrale. Il primo giocatore copre queste due caselle con un domino, che è la propria immagine, e poi risponde a ogni domino $D$ con $D'$. Come prima, le caselle di $D'$ sono libere. Se $D$ e $D'$ condividessero una casella, allora $D$ sarebbe il domino centrale, che è già sulla scacchiera. Quindi il primo giocatore vince.
:::

::: solution exr:cgt-pegs-small
Per $n = 4$ e $k = 2$ i blocchi sono le coppie $\{1, 2\}$ e $\{3, 4\}$. Le mosse di Alice $1 \to 3$, $1 \to 4$, $2 \to 3$, $2 \to 4$ hanno le risposte $2 \to 4$, $2 \to 3$, $1 \to 4$, $1 \to 3$. Ogni risposta mette i pioli nei buchi 3 e 4, e Alice non può muovere.

Per $n = 5$ e $k = 2$, la ricerca trova una mossa vincente, $1 \to 3$, come nella dimostrazione. Ognuna delle altre cinque mosse ha una risposta che vince per Bob. Contro $1 \to 4$ Bob gioca $2 \to 5$, contro $1 \to 5$ Bob gioca $2 \to 4$, contro $2 \to 4$ Bob gioca $1 \to 5$, e contro $2 \to 5$ Bob gioca $1 \to 4$. Ciascuna di queste quattro risposte termina il gioco. Contro $2 \to 3$ Bob gioca $1 \to 2$, che lascia Alice nella posizione bilanciata della dimostrazione con i pioli nei buchi 2 e 3.
:::

::: solution exr:cgt-sum-values
Il mucchio di 11 ha valore $11 \bmod 3 = 2$. Il mucchio di 12 ha resto 5 nella divisione per 7, quindi il suo valore è 3, dai valori $0, 1, 0, 1, 2, 3, 2$. La somma ha valore $2 \oplus 3 = 1$, quindi è una posizione N. Nella prima parte, $2 \oplus 1 = 3 > 2$, quindi lì non c'è nessuna mossa vincente. Nella seconda parte, $3 \oplus 1 = 2 < 3$, e serve un'opzione di valore 2. Le opzioni di 12 sono 11, 9 e 8, con valori 2, 0 e 1. Quindi l'unica mossa vincente toglie 1 sasso dal mucchio di 12.
:::

::: solution exr:cgt-hex-small
1. Il primo giocatore mette un sasso su $(0, 1)$. Si trova nella riga superiore e tocca $(1, 0)$ e $(1, 1)$, che formano la riga inferiore. Il secondo giocatore può prendere solo una di esse, e il primo giocatore prende l'altra e ha una catena. Il primo sasso su $(1, 0)$ vince nello stesso modo.
2. Il centro $(1, 1)$ tocca $(0, 1)$ e $(0, 2)$ nella riga superiore, e $(2, 0)$ e $(2, 1)$ nella riga inferiore. Accoppia $(0, 1)$ con $(0, 2)$, e $(2, 0)$ con $(2, 1)$. Quando il secondo giocatore prende una casella di una coppia, il primo giocatore prende l'altra casella della coppia, e altrimenti una qualsiasi casella libera. Alla fine il primo giocatore possiede una casella superiore e una casella inferiore accanto al centro, e questi tre sassi formano una catena. Una ricerca sulla scacchiera mostra che le mosse iniziali vincenti sono $(0, 2)$, $(1, 0)$, $(1, 1)$, $(1, 2)$ e $(2, 0)$.
:::

::: solution exr:cgt-rook-queen
1. Una mossa abbassa uno dei numeri $a$ e $b$ di una quantità positiva, come nel Nim con i mucchi $a$ e $b$. Le posizioni P sono le caselle con $a = b$, la diagonale per $(0, 0)$.
2. Una mossa diagonale abbassa entrambi i numeri della stessa quantità. Queste sono le mosse del gioco di Wythoff. Da $(9, 14)$: qui $9 = a_6$ e $14 < b_6 = 15$. Quindi $d = 5$, e la regina si muove di una casella in diagonale a $(8, 13) = (a_5, b_5)$.
:::

::: solution exr:cgt-grundy-code
La chiamata `Values(41, Subtraction([]int{2, 5, 6}))` dà i valori
$$ 0, 0, 1, 1, 0, 2, 1, 3, 0, 2, 1 $$
per i mucchi da 0 a 10, e poi lo stesso blocco più volte. La mossa più grande è 6, e le finestre di lunghezza 6 in posizione 0 e in posizione 11 sono entrambe $(0, 0, 1, 1, 0, 2)$. Per il test il periodo è 11 dall'inizio. Le posizioni P sono i mucchi con resto 0, 1, 4 o 8 nella divisione per 11.
:::

::: solution exr:cgt-nim-player
Il programma tiene i mucchi in un elenco. Al suo turno chiama `NimMove`. Se trova una mossa, porta il mucchio $i$ alla nuova dimensione. Se non la trova, trova il mucchio più grande e gli toglie un sasso. Poi stampa i mucchi e legge la mossa della persona, e controlla che la mossa tolga almeno un sasso da un mucchio. Dai mucchi 3, 4 e 5 la nim-somma è 2. Come primo giocatore il programma riduce il mucchio di 3 a 1 e vince. Come secondo giocatore vince a meno che la persona non trovi questa mossa.
:::

::: hint exr:cgt-misere
Chiama buona una posizione se ha un sasso ed è di uno dei due tipi nell'enunciato. Verifica le due condizioni della Sezione 1 con una modifica: una mossa che prende l'ultimo sasso perde, quindi non conta mai come mossa verso una posizione buona. Se qualche mucchio ha almeno 2 sassi e la nim-somma è 0, allora almeno due mucchi hanno almeno 2 sassi. Quindi dopo qualsiasi mossa qualche mucchio ha ancora almeno 2 sassi, e la nim-somma non è 0. Da una posizione cattiva dove esattamente un mucchio ha almeno 2 sassi, riduci quel mucchio a 0 o 1 in modo che resti un numero dispari di mucchi di 1 sasso. Dalle altre posizioni cattive, gioca la mossa di Nim.
:::

::: hint exr:cgt-staircase
Sia $s = g_1 \oplus g_3 \oplus g_5 \oplus \dots$, e chiama buona una posizione se $s = 0$. Una mossa della moneta $i$ di $t$ caselle abbassa $g_i$ di $t$ e, per $i \ge 2$, alza $g_{i-1}$ di $t$. Esattamente uno tra $i$ e $i - 1$ è dispari, quindi la mossa cambia esattamente uno spazio dispari, e $s$ cambia. Da una posizione con $s \ne 0$, scegli un $j$ dispari come nella dimostrazione del @thm:cgt-bouton con $g_j \oplus s < g_j$, e sposta la moneta $j$ a sinistra di $g_j - (g_j \oplus s)$ caselle. Questo è legale, poiché la moneta $j$ ha $g_j$ caselle libere alla sua sinistra. La posizione terminale ha tutti gli spazi uguali a 0.
:::

::: solution exr:cgt-two-moves
Chiama $n$ buono se $r < b$ e $r \bmod 2a < a$. Il mucchio 0 è buono. Scrivi $r = 2aq + u$ con $0 \le u < 2a$.

*Da un $n$ buono, ogni mossa porta a un mucchio che non è buono.* Qui $u < a$. Prendi $a$ sassi. Se $r \ge a$, il nuovo resto è $r - a$, e $q \ge 1$, quindi $r - a = 2a(q - 1) + (a + u)$ ha $(r - a) \bmod 2a = a + u \ge a$. Se $r < a$, il nuovo resto è $r - a + (a + b) = r + b \ge b$. Prendi $b$ sassi. Poiché $r < b$, il nuovo resto è $r + a$. Se $r + a \ge b$ non è buono; altrimenti $r + a = 2aq + (a + u)$ ha $(r + a) \bmod 2a = a + u \ge a$.

*Da un mucchio che non è buono, qualche mossa porta a un mucchio buono.* Se $r \ge b$, prendi $b$ sassi. La mossa legale lascia il resto $r - b < a$, che è minore di $b$ e minore di $a$ nella divisione per $2a$. Se $r < b$ e $u \ge a$, allora $r \ge a$, e prendiamo $a$ sassi. Il resto $r - a$ è minore di $b$, e $(r - a) \bmod 2a = u - a < a$.

Per il ragionamento della Sezione 1, i mucchi buoni sono le posizioni P. Per $S = \{2, 5\}$ la regola richiede $r < 5$ e $r \bmod 4 < 2$ con $r = n \bmod 7$, e questo dà $r \in \{0, 1, 4\}$, come nell'@exr:cgt-sub-25.
:::

::: solution exr:cgt-wythoff-mex
Le righe con $a$ da $0$ a $5$, per $b$ da $0$ a $5$, sono

| $a$ | $b = 0$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 2 | 3 | 4 | 5 |
| 1 | 1 | 2 | 0 | 4 | 5 | 3 |
| 2 | 2 | 0 | 1 | 5 | 3 | 4 |
| 3 | 3 | 4 | 5 | 6 | 2 | 0 |
| 4 | 4 | 5 | 3 | 2 | 7 | 6 |
| 5 | 5 | 3 | 4 | 0 | 6 | 8 |

Gli zeri sono le posizioni P $(0, 0)$, $(1, 2)$, $(2, 1)$, $(3, 5)$ e $(5, 3)$.

*Al massimo una volta.* Tra due posizioni $(a, b)$ e $(a, b')$ con $b' < b$, la seconda è una mossa disponibile dalla prima, quindi i loro valori differiscono. Lo stesso vale per due posizioni con la stessa seconda coordinata e per due posizioni sulla stessa diagonale $b - a = \text{costante}$.

*Almeno una volta.* Supponi che il valore $v$ non compaia nella riga $a$. I valori nella riga sono tutti diversi, quindi al più $v$ di essi sono minori di $v$. Per ciascuno degli altri $b$, $\mathcal{G}(a, b) > v$, e per il fatto 1 della Sezione 5 qualche opzione di $(a, b)$ ha valore $v$. Questa opzione non è nella riga $a$, quindi ha la forma $(i, b)$ con $i < a$ oppure $(a - e, b - e)$ con $e \ge 1$. In entrambi i casi il suo primo numero è minore di $a$. Per la prima parte, ciascuna delle righe $0, \dots, a - 1$ contiene il valore $v$ al massimo una volta, quindi al più $a$ posizioni con il primo numero minore di $a$ hanno valore $v$. Una posizione $(i, j)$ è un'opzione di $(a, b)$ di queste forme solo per $b = j$ o $b = j + a - i$. Quindi queste $a$ posizioni servono al massimo $2a$ valori di $b$. Ma tutti tranne al più $v$ valori di $b$ ne richiedono uno, contraddizione.
:::

::: hint exr:cgt-kayles-period
Usa l'induzione forte su $n$, per $n \ge 2 n_0 + p + 2$. Scrivi ogni opzione di una fila come coppia di file $(x, y)$ con $x \le y$. Per un'opzione $(x, y)$ della fila $n + p$, mostra che $y \ge n_0 + p$, quindi $(x, y - p)$ è un'opzione della fila $n$ con lo stesso valore. Per un'opzione $(x, y)$ della fila $n$, mostra che $y \ge n_0$, quindi $(x, y + p)$ è un'opzione della fila $n + p$ con lo stesso valore. I due insiemi di valori delle opzioni coincidono, quindi il loro mex coincide. Per $n_0 = 71$ e $p = 12$ la condizione richiede i valori fino a $K(167)$.
:::

::: hint exr:cgt-hex-theorem
Aggiungi una riga di caselle scure sopra e sotto la scacchiera, e una colonna di caselle chiare su ogni lato. Disegna i lati degli esagoni che hanno una casella scura da un lato e una casella chiara dall'altro. In ogni vertice della griglia si incontrano tre caselle, quindi se due di questi lati si incontrano in un vertice, lì non ne arriva un terzo. Inizia una passeggiata da un angolo della scacchiera dove i bordi si incontrano, e segui questi lati. Mostra che la passeggiata non può fermarsi dentro la scacchiera e deve uscire in un altro angolo della scacchiera. Le caselle scure lungo un lato della passeggiata, o le caselle chiare lungo l'altro lato, formano allora una catena tra i lati giusti. Per «al massimo una», mostra che una catena scura dall'alto in basso divide la scacchiera in una parte sinistra e una parte destra.
:::
