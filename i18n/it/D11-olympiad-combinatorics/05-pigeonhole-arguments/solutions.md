---
title: Soluzioni
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/solutions.md
source_hash: "e8e49f5a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:php-boxes
1. Prendi $0, 1, 2, 3, 4, 5, 15$. La coppia $5, 15$ appartiene al cassetto $\{5\}$, con somma 20 e differenza 10. Nessun'altra coppia funziona: le coppie interne a $0, \dots, 5$ hanno somme e differenze da 1 a 9, e 15 con uno tra $0, \dots, 4$ dà somme da 15 a 19 e differenze da 11 a 15.
2. Un sottoinsieme non vuoto contiene almeno un numero, e ogni numero è almeno 10. I dieci numeri sono distinti, quindi il più grande è al massimo 99, il successivo al massimo 98, e così via. Quindi la somma di tutti e dieci è al massimo $99 + 98 + \dots + 90 = 945$, e ogni sottoinsieme ha somma al massimo pari a quella.
3. $17 = 10001$ in base 2, con i bit 0 e 4, quindi la maschera contiene il primo e il quinto numero, 12 e 45. $32 = 100000$ in base 2, con il bit 5, il sesto numero 57.
:::

::: answer chk:php-averages
1. Riga per riga, $1, 2, 3$ sopra $4, 5, 6$ sopra $7, 8, 9$, la massima differenza tra vicini è 3. Il cammino da 1 a 9 ha al massimo $2 + 2 = 4$ passi, quindi il ragionamento dà una differenza di almeno $8/4 = 2$. Per l'@exr:php-board-n il valore esatto è 3.
2. Le somme parziali sono $P_0, \dots, P_4 = 0, 1, -1, 0, 1$. Il minimo tra $P_0, \dots, P_3$ è $-1$, in posizione 2 soltanto. A partire dalla posizione 2 le somme parziali sono $1, 2, 3, 1$, tutte positive.
3. Sei problemi danno la stima $6 \cdot 2 = 12$ per le caselle di una riga con problemi rari tra i ragazzi. Poiché $12 < 21$, ogni ragazza ha risolto un problema frequente tra i ragazzi, e quindi i problemi rari occupano al massimo 10 caselle. Il numero 21 dà anche $21 - 10 = 11$ caselle, più della metà della riga, quindi $231 + 231 > 441$.
:::

::: answer chk:php-area
1. Quattro punti in un quadratino richiedono più di $3 \cdot 25$ punti, quindi 76 punti.
2. Prendi i sei quadrati aperti $(a + 0.05, a + 0.95) \times (b + 0.05, b + 0.95)$ con $(a, b)$ uguale a $(0, 0)$, $(-1, -1)$, $(1, 0)$, $(-2, -1)$, $(0, 1)$ e $(-1, -2)$. L'applicazione $p \mapsto -p$ manda il quadrato di $(a, b)$ nel quadrato di $(-a - 1, -b - 1)$, quindi l'unione è simmetrica. La sua area è $6 \cdot 0.81 = 4.86$, e non contiene alcun punto a coordinate intere.
3. Il rettangolo di tutti gli $(x, y)$ con $-3 < x < 3$ e $0.1 < y < 0.9$ è convesso con area $4.8$. Nessun intero sta tra $0.1$ e $0.9$, quindi non contiene punti a coordinate intere.
:::

::: answer chk:php-remainders
1. I resti modulo 3 sono $1, 1, 1, 2, 2$. Si presentano solo due resti, e il resto 1 compare tre volte: $1 + 4 + 7 = 12$.
2. Servono 513 coppie. Prima della 513ª coppia servono 513 elementi, dopo che $2 \cdot 512 = 1024$ elementi sono stati messi da parte, quindi $1024 + 513 = 1537$ elementi bastano.
3. Una coppia dà un prodotto $a b = c^2$, un quadrato di due elementi. Il problema richiede quattro elementi con una quarta potenza come prodotto, e un quadrato in generale non è una quarta potenza. Quindi i quadrati stessi devono essere accoppiati, con le loro radici.
:::

::: answer chk:php-schur
1. Il primo colore contiene $1, 4, 7$ e il secondo contiene $2, 3, 5, 6, 8$. Nel secondo colore $2 + 3 = 5$. Il primo colore non ha terne di questo tipo, poiché due numeri con resto 1 hanno somma con resto 2.
2. L'insieme $S_1$ è stato scelto in modo che, se non ci fermassimo, nessun arco interno ad esso avesse colore 1. Quindi gli archi interni a $S_1$ hanno i cinque colori da 2 a 6.
3. La catena richiede $16$ archi nel primo vertice: $\lceil 16/3 \rceil = 6$, poi $\lceil 5/2 \rceil = 3$, e tre vertici i cui archi evitano due colori. Quindi servono 17 vertici, cioè i membri $1, \dots, 16$.
:::

::: answer chk:php-patterns
1. Le sottosuccessioni crescenti più lunghe hanno lunghezza 5, per esempio $3, 4, 5, 6, 8$. La sottosuccessione decrescente più lunga è $9, 8, 7$, di lunghezza 3. Con $9 = 4 \cdot 2 + 1$ termini, il teorema con $r = 4$ e $s = 2$ promette una sottosuccessione crescente di lunghezza 5 o una decrescente di lunghezza 3, e qui si verificano entrambe.
2. Le pendenze sono $1$, $3$ e $5$, e crescono. I punti sul grafico di $y = -x^2$ hanno pendenze decrescenti, quindi qualunque $n$ di essi formano un $n$-cappuccio.
3. Per il conteggio, $\lvert T \rvert \ge f(k, l - 1) \ge 2$.
:::

## Esercizi

::: solution exr:php-name-boxes
(a) Gli oggetti sono gli interi, i cassetti sono gli $n$ resti modulo $n$. Due interi con lo stesso resto differiscono di un multiplo di $n$.

(b) Gli oggetti sono i cinque punti. Il cassetto di $(a, b)$ è la coppia di parità di $a$ e $b$, e ci sono quattro cassetti. Due punti $(a, b)$ e $(c, d)$ nello stesso cassetto hanno $a + c$ e $b + d$ pari, quindi il punto medio $\bigl(\frac{a+c}2, \frac{b+d}2\bigr)$ è un punto a coordinate intere.

(c) Gli oggetti sono i 51 numeri, e i cassetti sono le 50 coppie $\{1, 2\}, \{3, 4\}, \dots, \{99, 100\}$. Due numeri nello stesso cassetto sono consecutivi. Un divisore comune di $m$ e $m + 1$ divide la loro differenza 1, quindi è 1.
:::

::: solution exr:php-egz-sharp
(a) Tre dei quattro numeri contengono almeno uno 0 e almeno un 1, quindi la loro somma è 1 o 2.

(b) Se $x$ ha resto 0, prendi $0, 0, x$. Se ha resto 1, prendi $1, 1, x$, con somma di resto $3$. Se ha resto 2, prendi $0, 1, x$, con somma di resto $3$.
:::

::: solution exr:php-triangle-area
Come nell'@ex:php-fifty-one, tre dei punti stanno in un quadratino di lato $\frac15$ e area $\frac{1}{25}$. Il loro triangolo è contenuto in quel quadrato, quindi resta da mostrare che un triangolo dentro un quadrato di lato $s$ ha area al massimo $s^2/2$. Traccia la retta orizzontale per il vertice del triangolo la cui altezza è compresa tra le altre due. Divide il triangolo in due triangoli con un lato orizzontale comune di lunghezza $w \le s$, e altezze $h_1$ e $h_2$ relative a quel lato con $h_1 + h_2 \le s$. L'area è $\frac12 w (h_1 + h_2) \le \frac12 s^2$. Con $s = \frac15$ l'area è al massimo $\frac{1}{50}$.
:::

::: solution exr:php-nine-numbers
(a) Nove numeri hanno $2^9 - 1 = 511$ sottoinsiemi non vuoti. Le loro somme sono comprese tra 10 e $91 + 92 + \dots + 99 = 855$, quindi ci sono 846 cassetti, più degli oggetti. Il principio dei cassetti non dice niente.

(b) Con $k$ numeri da 1 a 100, le somme sono comprese tra 1 e $100 + 99 + \dots + (101 - k) = k(201 - k)/2$. Per $k = 10$ ci sono 955 cassetti e 1023 oggetti, e il conteggio funziona. Per $k = 9$ ci sono 864 cassetti e solo 511 oggetti. Quindi $k = 10$ è il minimo.
:::

::: solution exr:php-schur-three
(a) Costruisci il grafo completo su $0, 1, \dots, 16$, con l'arco $\{i, j\}$ del colore del paese di $\lvert i - j \rvert$. Un vertice ha 16 archi in 3 colori, quindi 6 di essi condividono un colore; sia $S_1$ l'insieme degli altri estremi. Se nessun arco interno a $S_1$ ha quel colore, un vertice di $S_1$ ha 5 archi in 2 colori, e 3 di essi condividono un colore; sia $S_2$ l'insieme dei loro altri estremi. Se nessun arco interno a $S_2$ ha nessuno dei due colori, i suoi tre archi hanno il terzo colore. In ogni caso c'è un triangolo $i < j < k$ di un colore, e $j - i$, $k - j$ e $k - i$ sono membri di uno stesso paese con $(j - i) + (k - j) = k - i$.

(b) Ognuna delle tre classi è priva di somme, come verificato in D1 (@ex:ram-schur-check). Assegna i membri di ogni classe a un paese. Allora nessun numero di un membro è somma di due numeri dello stesso paese, né il doppio di uno. Quindi 13 membri non bastano.
:::

::: solution exr:php-cycle-small
(a) I punti di partenza $0, 1, 2, 3, 4$ danno le somme parziali $1, 2, 1, 2, 1$; poi $1, 0, \dots$; poi $-1, \dots$; poi $1, 0, \dots$; poi $-1, \dots$. Solo il punto di partenza 0 funziona. Le somme parziali $P_0, \dots, P_4$ sono $0, 1, 2, 1, 2$, con valore minimo 0 solo in posizione 0, come afferma il lemma.

(b) Prendi l'ultima posizione $s$ in cui $P_0, \dots, P_{n-1}$ è minima. Come nella dimostrazione del @lem:php-cycle, ora con $P_{k+n} = P_k$, tutti i $P_{s+m} \ge P_s$. Per $1, -1, 1, -1$ le somme parziali $P_0, \dots, P_3$ sono $0, 1, 0, 1$, e i punti di partenza 0 e 2 danno entrambi $1, 0, 1, 0$.
:::

::: solution exr:php-cycle-count
Ci sono $\binom{2n+1}{n}$ sequenze con $n + 1$ termini $+1$ e $n$ termini $-1$, e ciascuna ha somma 1. Supponi che la rotazione di $d$ posizioni, con $0 < d < 2n + 1$, dia la stessa sequenza. Allora anche la rotazione di $g = \gcd(d, 2n + 1)$ posizioni la dà, poiché $g$ è una combinazione intera di $d$ e $2n + 1$. Quindi la sequenza è formata da $(2n + 1)/g$ copie dei suoi primi $g$ termini, e la sua somma 1 è un multiplo di $(2n + 1)/g > 1$. Questo è impossibile. Quindi le $2n + 1$ rotazioni di una sequenza sono tutte diverse, e le sequenze si raggruppano in classi di $2n + 1$. Per il @lem:php-cycle, esattamente una sequenza di ogni classe ha tutte le somme parziali positive. Quindi ce ne sono $\binom{2n+1}{n}/(2n + 1)$. Per $n = 2$ il conteggio è $10/5 = 2$, e le due sequenze sono $+1, +1, +1, -1, -1$ e $+1, +1, -1, +1, -1$.
:::

::: solution exr:php-distinct-sums
Sia $M$ il numero più grande. Le $2^n$ somme sono interi da 0 a $nM$, e sono tutte diverse, quindi $2^n \le nM + 1$, e $M \ge (2^n - 1)/n$. Per dieci numeri questo dà $M \ge 1023/10$, quindi $M \ge 103$. Quindi dieci numeri a due cifre hanno due sottoinsiemi diversi con la stessa somma, e togliendo la parte comune ottieni la @prop:php-equal-sums. Per otto numeri la stima è $255/8 < 32$, e gli otto numeri della Sezione 1 hanno il più grande pari a 99.
:::

::: solution exr:php-egz-six
Tra tre interi qualsiasi, due hanno somma pari. Dagli 11 interi prendi una coppia così, mettila da parte, e ripeti finché restano almeno tre interi. Questo dà coppie da 11, 9, 7, 5 e 3 interi, quindi cinque coppie disgiunte, con somme $2b_1, \dots, 2b_5$. Per il caso $n = 3$, tre dei cinque numeri $b_i$ hanno somma $3c$. I sei interi di quelle tre coppie hanno somma $2 \cdot 3c = 6c$.
:::

::: solution exr:php-chess
Le 11 settimane hanno 77 giorni, e la giocatrice gioca al massimo $11 \cdot 12 = 132$ partite. Sia $a_i$ il numero di partite nei primi $i$ giorni. Allora $1 \le a_1 < a_2 < \dots < a_{77} \le 132$, poiché gioca ogni giorno. Inoltre $22 \le a_1 + 21 < \dots < a_{77} + 21 \le 153$. Questi sono 154 numeri da 1 a 153, quindi due sono uguali. Due numeri dello stesso elenco sono diversi, quindi $a_j = a_i + 21$ per qualche $i$ e $j$, e allora $j > i$. Nei giorni $i + 1, \dots, j$ gioca $a_j - a_i = 21$ partite.
:::

::: solution exr:php-chain-space
Ordina i punti per $x$, e leggi le loro coordinate $y$. Questa è una successione di $n^4 + 1 = n^2 \cdot n^2 + 1$ numeri distinti, quindi per il @thm:erdos-szekeres con $r = s = n^2$ c'è una sottosuccessione monotona di lunghezza $n^2 + 1$. Tieni quei punti, ancora ordinati per $x$, e leggi le loro coordinate $z$. Per il teorema con $r = s = n$, c'è una sottosuccessione monotona di lunghezza $n + 1$. I suoi punti hanno coordinate $z$ monotone, e le loro coordinate $y$ sono monotone, poiché fanno parte di una successione monotona.
:::

::: solution exr:php-subsetsum-run
Sostituisci `randomTwoDigit` con una funzione che restituisce dieci numeri distinti da 1 a 100. Le somme dei sottoinsiemi non vuoti sono comprese tra 1 e $91 + \dots + 100 = 955$, quindi la dimostrazione afferma che il programma si ferma entro $956$ sottoinsiemi. In una serie di 5000 insiemi casuali, il massimo è stato 192 sottoinsiemi, quindi la stima è di nuovo ben lontana dal valore vero. Il motivo è lo stesso della @fig:php-opening: le somme dei sottoinsiemi si affollano nella parte centrale dell'intervallo, e la maggior parte si ripete.
:::

::: solution exr:php-ellipse
L'ellisse ha semiassi $\sqrt c$ e $\sqrt{c/5}$, quindi la sua area è $\pi c/\sqrt5$. È convessa e simmetrica rispetto all'origine, quindi il teorema si applica quando $\pi c/\sqrt5 > 4$, cioè $c > 4\sqrt5/\pi \approx 2.85$. In realtà il punto $(1, 0)$ appartiene all'ellisse quando $c > 1$. Per $c \le 1$ nessun punto a coordinate intere diverso dall'origine le appartiene, poiché un punto così ha $x^2 + 5y^2 \ge 1$. Il teorema dà qui una risposta corretta ma grossolana, perché l'ellisse non è la forma ottimale per i suoi punti a coordinate intere.
:::

::: solution exr:php-imo2001-p4
Somma $S(a)$ su tutte le $n!$ permutazioni. Per una posizione fissata $i$, ogni valore $j$ occupa la posizione $i$ in $(n - 1)!$ permutazioni, quindi la somma di $a_i$ su tutte le permutazioni è $(n - 1)! (1 + 2 + \dots + n) = n! \cdot \frac{n + 1}{2}$. Poiché $n$ è dispari, $\frac{n+1}{2}$ è un intero, e
$$ \sum_a S(a) = \sum_{i=1}^n k_i \cdot n! \cdot \frac{n + 1}{2} \equiv 0 \pmod{n!} . $$
Ora supponi che nessuno degli $n!$ numeri $S(a)$ abbia lo stesso resto modulo $n!$. Allora i loro resti sono $0, 1, \dots, n! - 1$ in qualche ordine, e la loro somma ha resto
$$ 0 + 1 + \dots + (n! - 1) = \frac{n!}{2} (n! - 1) \equiv -\frac{n!}{2} \equiv \frac{n!}{2} \pmod{n!} , $$
poiché $n!$ è pari. Ma $\frac{n!}{2}$ non è divisibile per $n!$: contraddizione. Quindi due permutazioni $b \ne c$ hanno lo stesso resto, e $n!$ divide $S(b) - S(c)$.
:::

::: solution exr:php-egz-product
Prendi $2mn - 1$ interi. Finché ne restano almeno $2n - 1$, prendine $n$ con somma divisibile per $n$, e mettili da parte. Prima del $k$-esimo gruppo, restano $2mn - 1 - (k - 1)n$ interi, e questo è almeno $2n - 1$ per $k \le 2m - 1$. Quindi si ottengono $2m - 1$ gruppi disgiunti con somme $n b_1, \dots, n b_{2m-1}$. Per il teorema con $m$, ci sono $m$ dei numeri $b_i$ la cui somma è $mc$. Gli $mn$ interi di quei $m$ gruppi hanno somma $n \cdot mc$, divisibile per $mn$.
:::

::: solution exr:php-blichfeldt-k
Taglia $R$ lungo le caselle unitarie e sposta i pezzi nella casella $[0, 1) \times [0, 1)$, come nella dimostrazione del @thm:php-blichfeldt. Per un punto $z$ della casella, sia $c(z)$ il numero di pezzi spostati che contengono $z$. Se $c(z) \le k$ per ogni $z$, allora i pezzi hanno area totale al massimo $k$ volte l'area della casella, cioè al massimo $k$. La loro area totale è l'area di $R$, che è maggiore di $k$. Quindi qualche $z$ appartiene a $k + 1$ pezzi spostati, provenienti dalle caselle con vertici in basso a sinistra $u_0, \dots, u_k$, tutti diversi. I punti $z + u_0, \dots, z + u_k$ appartengono a $R$, sono tutti diversi, e due qualsiasi differiscono di un punto a coordinate intere $u_i - u_j$.
:::

::: solution exr:php-tangent
Scrivi i sette numeri come $\tan t_1, \dots, \tan t_7$ con $t_i$ nell'intervallo aperto $\bigl(-\frac\pi2, \frac\pi2\bigr)$. Dividi questo intervallo in sei intervalli di lunghezza $\frac\pi6$. Due dei sette angoli stanno in uno di essi, diciamo $0 \le t_i - t_j \le \frac\pi6$. Poni $x = \tan t_i$ e $y = \tan t_j$. Allora
$$ \tan(t_i - t_j) = \frac{x - y}{1 + xy} , $$
e il denominatore è positivo: $1 + xy = \cos(t_i - t_j)/(\cos t_i \cos t_j)$, e tutti e tre i coseni sono positivi. Poiché $\tan$ cresce su $\bigl[0, \frac\pi6\bigr]$, il valore è compreso tra $\tan 0 = 0$ e $\tan \frac\pi6 = \frac{1}{\sqrt3}$.
:::

::: solution exr:php-board-n
Riempi le caselle nell'ordine dei loro numeri, e sia $m$ il primo numero tale che dopo aver riempito la casella di $m$ qualche riga sia piena. Diciamo che è una riga; per una colonna, scambia le parole riga e colonna.

Se nessuna colonna è piena dopo il passo $m$, allora ogni colonna ha una casella piena, nella riga piena, e una casella vuota. Quindi ogni colonna ha una casella piena accanto a una casella vuota, sopra o sotto di essa. Questo dà $n$ coppie di vicini in $n$ colonne diverse. Le loro caselle piene contengono $n$ numeri distinti al massimo $m$, quindi il più piccolo di essi è al massimo $m - n + 1$. Il suo vicino vuoto contiene un numero almeno $m + 1$, e la differenza è almeno $n$.

Se anche una colonna è piena dopo il passo $m$, la casella di $m$ ha completato entrambe, poiché nessuna riga era piena prima. Considera invece il passo $m - 1$. Nessuna riga è piena. Ogni colonna diversa dalla colonna di $m$ ha una casella piena nella riga di $m$, e la colonna di $m$ ha $n - 1 \ge 1$ caselle piene. Quindi ogni colonna ha una casella piena e una vuota, e lo stesso ragionamento con $m - 1$ al posto di $m$ dà una differenza di almeno $m - (m - n) = n$.

Scrivere i numeri riga per riga dà una massima differenza esattamente $n$, quindi $n$ non può essere sostituito con $n + 1$.
:::

::: solution exr:php-dirichlet-minkowski
La regione è la parte tra le rette $x = \pm(N + \frac12)$ della striscia tra le rette $y = \alpha x \pm \frac1N$. È limitata, convessa come parte comune di due strisce, e simmetrica rispetto all'origine. Per ogni $x$ i punti della regione formano un segmento di lunghezza $\frac2N$, quindi l'area è $(2N + 1) \cdot \frac2N = 4 + \frac2N > 4$. Per il @thm:php-minkowski contiene un punto a coordinate intere $(q, p) \ne (0, 0)$, con $\lvert q \rvert \le N$ e $\lvert q\alpha - p \rvert < \frac1N$. Se $q = 0$, allora $\lvert p \rvert < \frac1N \le 1$ dà $p = 0$, che è escluso. Se $q < 0$, sostituisci $(q, p)$ con $(-q, -p)$. Allora $1 \le q \le N$.
:::

::: solution exr:php-schur-factorial
Da $m_r - 1 = r(m_{r-1} - 1) + 1$ ottieni $u_r = r u_{r-1} + 1$, con $u_1 = 2$. Poni $v_r = r! \sum_{k=0}^{r} \frac{1}{k!}$. Allora $v_1 = 2$, e
$$ v_r = r \cdot (r - 1)! \sum_{k=0}^{r-1} \frac{1}{k!} + \frac{r!}{r!} = r v_{r-1} + 1 , $$
quindi $u_r = v_r$ per ogni $r$. Il numero $v_r$ è un intero, e
$$ e \cdot r! - v_r = \sum_{k > r} \frac{r!}{k!} = \frac{1}{r + 1} + \frac{1}{(r + 1)(r + 2)} + \dots < \frac1{r+1} + \frac{1}{(r+1)^2} + \dots = \frac1r \le 1 . $$
La differenza è positiva, quindi $v_r = \lfloor e \cdot r! \rfloor$ e $m_r = \lfloor e \cdot r! \rfloor + 1$. Per $r = 6$ questo è $\lfloor 1957.2 \rfloor + 1 = 1958$.
:::

::: solution exr:php-egz-prime
Prendi i resti modulo $p$ dei $2p - 1$ interi, e ordinali, $0 \le a_1 \le a_2 \le \dots \le a_{2p-1} < p$. Se $a_i = a_{i+p-1}$ per qualche $i$, allora $p$ resti sono uguali, e la loro somma è divisibile per $p$. Altrimenti le differenze $d_i = a_{i+p-1} - a_i$ per $i = 1, \dots, p - 1$ non sono divisibili per $p$. Scegli un intero da ogni coppia $(a_i, a_{i+p-1})$, insieme a $a_{2p-1}$: sono $p$ interi, e le loro somme sono $a_1 + \dots + a_{p-1} + a_{2p-1}$ più la somma di alcuni dei $d_i$. Resta da mostrare che le somme dei sottoinsiemi di $d_1, \dots, d_{p-1}$ assumono tutti i $p$ resti.

Sia $A$ un insieme di resti modulo $p$, e $d \not\equiv 0$. Se $A + d = A$, allora $A$ contiene $a, a + d, a + 2d, \dots$ per ciascuno dei suoi elementi $a$, e questi sono tutti i $p$ resti, poiché $d$ ha un inverso modulo $p$. Quindi per $\lvert A \rvert < p$ l'insieme $A \cup (A + d)$ ha più elementi di $A$. Parti da $A_0 = \{0\}$ e poni $A_i = A_{i-1} \cup (A_{i-1} + d_i)$, l'insieme delle somme dei sottoinsiemi di $d_1, \dots, d_i$. Ogni passo aggiunge almeno un resto finché non sono stati raggiunti tutti, quindi $A_{p-1}$ contiene tutti i $p$ resti. Scegli il sottoinsieme la cui somma ha il resto di $-(a_1 + \dots + a_{p-1} + a_{2p-1})$. Prendendo $a_{i+p-1}$ per gli $i$ nel sottoinsieme e $a_i$ per gli altri, insieme a $a_{2p-1}$, si ottengono $p$ interi con somma divisibile per $p$.
:::
