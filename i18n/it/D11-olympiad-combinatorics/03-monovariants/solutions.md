---
title: Soluzioni
source: content/D11-olympiad-combinatorics/03-monovariants/solutions.md
source_hash: "1cefac05"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mono-one-way
1. La riga 2 ha somma $-2$; cambiarla dà le righe $-1, 2$ e $-3, 5$, con totale 3. Ora la colonna 1 ha somma $-4$; cambiarla dà le righe $1, 2$ e $3, 5$, con totale 11. I totali sono $-1$, $3$ e $11$, e il processo si ferma.
2. La somma dei numeri è un invariante, poiché $a + b$ parte e $a + b$ arriva. Il numero di numeri sulla lavagna diminuisce di 1 a ogni mossa, quindi è un monovariante stretto.
3. Un monovariante stretto ha $f(t) \ne f(s)$ per ogni mossa da $s$ a $t$, mentre un invariante ha $f(t) = f(s)$. Le due cose non possono valere per la stessa mossa.
:::

::: answer chk:mono-must-stop
1. Gli stati sono $1, 1, 1, 1, -3$, poi $-2, 1, 1, -2, 3$, poi $2, -1, 1, -2, 1$, poi $1, 1, 0, -2, 1$, poi $1, 1, -2, 2, -1$, poi $1, -1, 2, 0, -1$, poi $0, 1, 1, 0, -1$, poi $-1, 1, 1, -1, 1$, poi $1, 0, 1, -1, 0$, poi $1, 0, 0, 1, -1$, poi $0, 0, 0, 0, 1$. Sono 10 passi. La somma è $S = 1$ e $f$ scende da 32 a 2.
2. Gli stati sono i numeri reali positivi e una mossa porta $x$ a $x/2$. La funzione $f(x) = x$ decresce strettamente a ogni mossa e il processo non si ferma mai.
3. Il numero di mucchi cresce di 1 a ogni mossa ed è al più $n$. Quindi il processo si ferma, per il @thm:mono-stops applicato a $n$ meno il numero di mucchi. Si ferma solo quando ogni mucchio ha un sasso, cioè con $n$ mucchi, quindi servono sempre esattamente $n - 1$ mosse.
:::

::: answer chk:mono-weights
1. Per la riga 1, metti un soldato sotto l'altro e lascia che quello inferiore salti in alto. Per la riga 2, usa le caselle nelle colonne $-1$, $0$, $1$ della riga superiore sotto la linea, e la casella sotto la colonna $-1$. Il soldato sotto salta sopra il suo vicino nella riga 1. Il soldato nella colonna 1 salta a sinistra sopra la colonna 0 nella colonna $-1$ della riga superiore. Quel soldato salta sopra il soldato nella riga 1 e atterra nella riga 2.
2. La riga superiore sotto la linea ora inizia alla distanza 1, quindi il semipiano pesa $x \cdot \frac{1 + x}{(1 - x)^2} = x \cdot x^{-1} \cdot x^{-4} = x^{-4} \approx 6.85$. Questo è più di 1, quindi un esercito finito può pesare più di 1 e la dimostrazione non dà nessuna contraddizione.
3. Il peso $x^2 + x^1$ se ne va e $x^0 = 1$ arriva, e $x^2 + x = 1$. Quindi $W$ non cambia.
:::

::: answer chk:mono-lex
1. $(0, 9, 9) < (1, 4, 9) < (1, 5, 0) < (1, 5, 2)$.
2. Con 5 mosse, sostituisci la pallina con etichetta 3 con quattro palline con etichetta 1 e toglile una alla volta. Con 101 mosse, metti invece 100 palline con etichetta 1.
3. Ogni mossa abbassa la coppia nell'ordine lessicografico, quindi ogni esecuzione termina per il @thm:mono-lex-wellfounded. Non esiste una stima: da $(1, 0)$ si passa a $(0, N)$ e poi sono possibili altre $N$ mosse, per ogni $N$.
:::

::: answer chk:mono-how-long
1. Da THH: THH, TTH, HTH, HHH, HHT, HTT, TTT, che è di 6 passi. Con $C' = \mathrm{TH}$, la fila $\overline{C'}$ è di nuovo TH e $L(\mathrm{TH}) = 3$ dalla successione TH, HH, HT, TT, quindi la formula dà $3 + 3 = 6$. Da HTHT: HTHT, HHHT, HHTT, HTTT, TTTT, che è di 4 passi.
2. $\operatorname{inv}(p) = 6 = \binom42$ significa che ogni coppia di posizioni è un'inversione, quindi i numeri decrescono da sinistra a destra e la riga è $4, 3, 2, 1$.
3. $E_1 = \frac12$ e $E_2 = E_1 + 1 = \frac32$. Le partenze TT, TH, HT, HH richiedono 0, 3, 1 e 2 passi, con media $\frac64 = \frac32$.
:::

::: answer chk:mono-where-it-ends
1. ABABBABA, BBABAABA, AABBABBA, AAABBBBA, BBBBAAAA, con 7, 6, 5, 3 e 2 blocchi.
2. AABBAABB diventa BBAABBAA e poi di nuovo AABBAABB. Con $n = 5$ e $k = 9$: AAABBBAABB, BBAAABBBAA, AABBAAABBB, BBBAABBAAA, e poi di nuovo AAABBBAABB.
3. Il blocco $X$ parte e i suoi due vicini si uniscono, quindi $c$ scende di 2. All'inizio, $X$ o si unisce al primo blocco o resta come nuovo blocco, quindi $c$ scende di 0 oppure sale di 1. In tutto, $c$ scende di 2 oppure di 1. Un blocco può unirsi all'inizio a un solo altro blocco, quindi $c$ non scende mai di 3.
:::

## Esercizi

::: solution exr:mono-ht
Conta le coppie di posizioni $i < j$ con una H in $i$ e una T in $j$. Una mossa nelle posizioni $i$ e $i + 1$ elimina la coppia $(i, i + 1)$. Per qualsiasi altra posizione $k$, le coppie che uniscono $k$ a $i$ e a $i + 1$ scambiano le loro monete, quindi il loro conteggio non cambia. Quindi ogni mossa abbassa il conteggio di esattamente 1. Il processo si ferma quando nessuna H sta direttamente prima di una T, cioè quando la riga è tutta T seguita da tutta H, e allora il conteggio è 0. Quindi ogni sequenza richiede esattamente un numero di mosse pari al conteggio iniziale.
:::

::: solution exr:mono-signs-run
La riga 2 ha somma $-1$; cambiarla dà totale 1. Poi la colonna 2 ha somma $-2$; cambiarla dà le righe $2, 3, 1$ e $1, -1, -1$, con totale 5. Poi la riga 2 ha somma $-1$; cambiarla dà le righe $2, 3, 1$ e $-1, 1, 1$, con totale 7, somme di riga 6 e 1 e somme di colonna 1, 4 e 2. I totali sono $-1, 1, 5, 7$. Qui $A = 9$ e $T_0 = -1$, quindi la stima è di 5 mosse e il processo ne richiede 3.
:::

::: solution exr:mono-pentagon-run
Gli stati sono $-1, 0, 0, 2, 0$, poi $1, -1, 0, 2, -1$, poi $0, 1, -1, 2, -1$, poi $0, 0, 1, 1, -1$, poi $-1, 0, 1, 0, 1$, poi $1, -1, 1, 0, 0$, poi $0, 1, 0, 0, 0$. I valori di $f$ sono 14, 12, 10, 8, 6, 4 e 2. Qui $S = 1$ e ogni passo agisce in $y = -1$, quindi ogni passo abbassa $f$ di $2 \cdot 1 \cdot 1 = 2$, come mostrano i valori.
:::

::: solution exr:mono-bag-which
Il numero di palline può crescere: una pallina con etichetta 3 può diventare dieci palline con etichetta 2. Lo stesso vale per la somma delle etichette. Il conteggio $c_3$ non cresce mai, ma non cambia quando esce una pallina con etichetta 2 o 1, quindi non diminuisce a ogni mossa. La terna $(c_3, c_2, c_1)$ diminuisce a ogni mossa nell'ordine lessicografico, come mostra la Sezione 4.
:::

::: solution exr:mono-conway-rows
Per un bersaglio nella riga $r$, la casella della riga superiore sotto la linea nella colonna di $T$ ha distanza $r$, e il calcolo della Sezione 3 dà il peso $x^r (1 + x)/(1 - x)^2 = x^r \cdot x^{-1} \cdot x^{-4} = x^{r - 5}$. Per le righe 4, 3, 2 e 1 ottieni $x^{-1} \approx 1.618$, $x^{-2} \approx 2.618$, $x^{-3} \approx 4.236$ e $x^{-4} \approx 6.854$. Ciascuno è maggiore di 1, quindi un esercito finito e sufficientemente grande può pesare almeno 1, e il monovariante non dà nessuna contraddizione. Infatti eserciti di 20, 8, 4 e 2 soldati raggiungono queste righe.
:::

::: solution exr:mono-parliament
Dividi i membri in due camere in qualsiasi modo e sia $E$ il numero di coppie di nemici nella stessa camera. Se qualche membro ha almeno due nemici nella stessa camera, quel membro ha al più un nemico nell'altra camera. Sposta il membro nell'altra camera. Le coppie di nemici che contengono questo membro passano da almeno 2 nella stessa camera ad al più 1, e nessuna altra coppia cambia. Quindi $E$ scende di almeno 1. Poiché $E$ è un numero naturale, per il @thm:mono-stops questo può accadere solo un numero finito di volte. Quando si ferma, ogni membro ha al più un nemico nella stessa camera.
:::

::: solution exr:mono-sort-any
Sia $a$ nella posizione $i$ e $b$ nella posizione $j$, con $i < j$ e $a > b$. La coppia $(i, j)$ è un'inversione prima dello scambio e non lo è dopo. Per una posizione $k$ esterna all'intervallo da $i$ a $j$, le coppie che uniscono $k$ a $i$ e a $j$ scambiano i loro valori, quindi danno lo stesso conteggio. Per una posizione $k$ tra $i$ e $j$ con valore $v$: se $v > a$ o $v < b$, le coppie $(i, k)$ e $(k, j)$ danno un'inversione prima e una dopo. Se $b < v < a$, danno due inversioni prima e nessuna dopo. Quindi il numero di inversioni scende di 1 più il doppio del numero di valori tra $b$ e $a$ in mezzo, almeno 1. Per il @thm:mono-stops il processo si ferma.
:::

::: solution exr:mono-gcd-lcm
Sia $g = \gcd(a, b)$ e $l = \operatorname{lcm}(a, b)$, quindi $gl = ab$. Nessun numero divide l'altro, quindi $g < a$ e $g < b$. Allora
$$ (a - g)(b - g) = ab - g(a + b) + g^2 = g(l + g - a - b) > 0 , $$
quindi $g + l > a + b$ e la somma dei numeri sulla lavagna cresce di almeno 1 a ogni mossa. Sia $M$ il minimo comune multiplo dei numeri iniziali. Ogni numero iniziale divide $M$, e se $a$ e $b$ dividono $M$, allora lo dividono anche il loro massimo comun divisore e il loro minimo comune multiplo. Quindi ogni numero sulla lavagna divide sempre $M$. Il conteggio $N$ dei numeri sulla lavagna non cambia, quindi la somma è al più $NM$. Un intero che cresce a ogni passo e resta al più $NM$ può crescere solo un numero finito di volte, quindi il processo si ferma.
:::

::: solution exr:mono-lex-words
In una catena decrescente le lunghezze non crescono mai, quindi tutte le parole della catena hanno al più la lunghezza $\ell$ della prima parola. Ci sono solo $2 + 4 + \dots + 2^\ell$ parole di lunghezza da 1 a $\ell$, e le parole di una catena decrescente sono tutte diverse, quindi la catena è finita. La mossa «sostituisci qualche ba con ab» mantiene la lunghezza, e la prima posizione in cui le due parole differiscono è la posizione del vecchio b, che diventa a. Quindi la parola decresce nell'ordine e il processo si ferma.
:::

::: solution exr:mono-oslo-small
Le file sono AABB, ABAB, ABBA, BAAB, BABA e BBAA, e l'obiettivo è AABB o BBAA. Per $k = 1$, la fila ABAB non cambia mai, poiché la sua prima moneta è un blocco da sola; quindi $k = 1$ non funziona. Per $k = 2$ ogni fila funziona: ABAB va in BAAB e poi AABB, ABBA va in BBAA, BAAB va in AABB, e BABA va in ABBA e poi BBAA. Per $k = 3$ ogni fila funziona in una mossa. Per $k = 4$, ABAB va in BABA e viceversa all'infinito, quindi $k = 4$ non funziona. Quindi i valori buoni sono $k = 2$ e $k = 3$, che sono i valori con $n \le k \le \lceil 3n/2 \rceil = 3$ nella @prop:mono-oslo.
:::

::: solution exr:mono-process-code
Per ogni $n$, scorri le $2^n$ partenze come fa `Total` e conserva il valore massimo di `Steps` e le partenze che lo raggiungono. Il programma trova il valore massimo $n(n + 1)/2$, raggiunto da una partenza: H, TH, THH, TTHH, TTHHH, TTTHHH, e così via, con $\lfloor n/2 \rfloor$ croci seguite da $\lceil n/2 \rceil$ teste. Per il pentagono, la successione più lunga con valori da $-4$ a $4$, agendo sempre sul primo numero negativo, richiede 36 passi. Venti partenze la danno, tra cui $4, 4, 1, -4, -4$, che ha $S = 1$ e $f = 226$, quindi la stima della @prop:mono-pentagon è di 113 passi.
:::

::: solution exr:mono-lean
Prendi la relazione `fun t s => step s t`, che dice che $t$ viene dopo $s$. È contenuta nella relazione `fun t s => f t < f s`, che è ben fondata come controimmagine dell'ordine di ℕ con `f`; Mathlib lo dà come `InvImage.wf f wellFounded_lt`, e `Subrelation.wf` la passa alla relazione più piccola. Una sequenza infinita `s` dà una successione con ogni termine in relazione con quello precedente, e `WellFounded.not_rel_apply_succ` dice che una relazione ben fondata non ha una successione di questo tipo. Per le coppie, l'istanza `Prod.Lex.instWellFounded` in `Mathlib/Order/RelClasses.lean` dice che l'ordine lessicografico di due relazioni ben fondate è ben fondato.
:::

::: solution exr:mono-ngon
Numera i vertici modulo $m$ e fai agire il passo nel vertice 0, con $x_0 = y$. Aggiunge $y$ nei vertici $-1$ e $1$ e sostituisce $y$ con $-y$. Ordina gli archi.

- Un arco che non contiene nessuno dei vertici $-1$, $0$, $1$, o li contiene tutti e tre, mantiene la sua somma, poiché $y - 2y + y = 0$.
- L'arco $\{0\}$ ha somma $y$ prima e $-y$ dopo, con lo stesso valore assoluto.
- Per $1 \le j \le m - 2$, l'arco da 0 a $j$ e l'arco da 1 a $j$ scambiano le loro somme. Prima sono $y + R$ e $R$, dove $R$ è la somma dei vertici da 1 a $j$; dopo sono $-y + (R + y) = R$ e $R + y$.
- Allo stesso modo, gli archi che terminano in 0 e contengono $-1$ scambiano le loro somme con gli archi corrispondenti senza il vertice 0.
- L'arco di tutti i vertici tranne 0 contiene sia $-1$ sia $1$ e non 0, quindi la sua somma passa da $S - y$ a $S - y + 2y = S + y$.

Ogni arco appartiene esattamente a uno di questi gruppi, quindi i valori assoluti sono gli stessi prima e dopo, tranne che $\lvert S - y \rvert = S - y$ diventa $\lvert S + y \rvert$. Quindi $g$ scende di $(S - y) - \lvert S + y \rvert$. Se $S + y \ge 0$ questo è $-2y \ge 2$, e se $S + y < 0$ è $2S \ge 2$. Poiché $g$ è un numero naturale, il processo si ferma per il @thm:mono-stops.
:::

::: solution exr:mono-ducci
Dopo il primo passo tutti e quattro i numeri sono almeno 0. Per $a, b \ge 0$ si ha $\lvert a - b \rvert \le \max(a, b)$, quindi da lì in poi il numero massimo $M$ non cresce mai.

Modulo 2, $\lvert a - b \rvert \equiv a + b$. Quindi, modulo 2, un passo porta $(a, b, c, d)$ a $(a + b, b + c, c + d, d + a)$. Due passi danno $(a + c, b + d, a + c, b + d)$, tre passi danno quattro copie di $a + b + c + d$, e quattro passi danno quattro copie di $2(a + b + c + d) \equiv 0$. Quindi dopo quattro passi tutti i numeri sono pari.

Se tutti e quattro i numeri sono pari, diciamo $2a', 2b', 2c', 2d'$, i passi che si ottengono da essi sono il doppio dei passi che si ottengono da $a', b', c', d'$. Applicando il paragrafo precedente alle metà, dopo altri quattro passi tutti i numeri sono divisibili per 4, e dopo $4j$ passi sono tutti divisibili per $2^j$. Quando $2^j > M$, i numeri compresi tra 0 e $M$ divisibili per $2^j$ sono tutti 0.
:::

::: solution exr:mono-bath-max
Sia $M_n$ il valore massimo di $L$ per $n$ monete. Per la @prop:mono-bath, una partenza che termina con T ha $L(C'\mathrm{T}) = L(C') \le M_{n-1}$, e una partenza che termina con H ha $L(C'\mathrm{H}) = L(\overline{C'}) + n \le M_{n-1} + n$. Poiché $C'$ percorre tutte le file, anche $\overline{C'}$ percorre tutte le file, quindi l'uguaglianza vale per un certo $C'$. Quindi $M_n = M_{n-1} + n$, e con $M_1 = 1$ ottieni $M_n = n(n + 1)/2$.

Supponi che una partenza $U_{n-1}$ raggiunga $M_{n-1}$. Una partenza che termina con T dà al più $M_{n-1} < M_n$. Una partenza $C'\mathrm{H}$ raggiunge $M_n$ esattamente quando $\overline{C'} = U_{n-1}$, cioè quando $C' = \overline{U_{n-1}}$. Quindi $U_n = \overline{U_{n-1}}\,\mathrm{H}$ è l'unica partenza che raggiunge $M_n$. Da $U_1 = \mathrm{H}$ si ottiene TH, THH, TTHH, poi $U_5 = \mathrm{TTHHH}$ e $U_6 = \mathrm{TTTHHH}$.
:::

::: solution exr:mono-signs-real
Il totale continua a crescere a ogni mossa, ma di una quantità che può essere minima, quindi ragioniamo in modo diverso. Una mossa cambia solo i segni, quindi ogni voce è sempre $\pm$ il suo valore iniziale. Una tabella di $mn$ voci ha quindi al più $2^{mn}$ stati. Il totale $T$ cresce strettamente a ogni mossa, quindi nessuno stato si ripete e il processo si ferma dopo meno di $2^{mn}$ mosse. Quando si ferma, nessuna riga e nessuna colonna ha somma negativa. La tabella finale è quella iniziale con i segni di alcune righe e colonne cambiati, e questo dimostra la seconda affermazione.
:::

::: hint exr:mono-bulgarian
Ordina i mucchi dal più grande al più piccolo e disegna il mucchio $i$ come una colonna di carte alle altezze $1, 2, \dots$. Dai a una carta del mucchio $i$ e altezza $j$ l'energia $i + j$. Prima dell'ordinamento, una mossa mette il nuovo mucchio per primo e sposta gli altri mucchi di una posizione verso destra; dimostra che ogni carta mantiene la sua energia. L'ordinamento può solo abbassare l'energia totale, quindi l'energia è un monovariante che decresce. Quando non cambia più, nessun ordinamento sposta carte, e le carte con lo stesso $i + j$ ruotano lungo la loro diagonale come una ruota panoramica. Dimostra che con $n = 1 + 2 + \dots + k$ le diagonali piene devono essere riempite, e questo dà la partizione $k, k - 1, \dots, 1$.
:::
