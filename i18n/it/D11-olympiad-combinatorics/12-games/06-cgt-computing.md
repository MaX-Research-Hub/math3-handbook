---
title: Calcolare i valori di Grundy
source: content/D11-olympiad-combinatorics/12-games/06-cgt-computing.md
source_hash: "bc85d60f"
translator: agent
reviewed_by: ""
---

Il teorema di Sprague-Grundy trasforma un gioco in un elenco di numeri. Per usarlo dobbiamo trovare questi valori e, per la maggior parte dei giochi, non si conosce alcuna formula. Questa sezione mostra tre casi tipici. I valori di un gioco di sottrazione alla fine si ripetono sempre. I valori di Kayles si ripetono dopo un lungo inizio irregolare. Le posizioni P del gioco di Wythoff seguono una formula con il rapporto aureo, anche se i valori non hanno una formula.

## I giochi di sottrazione sono periodici

Nella Sezione 1 le posizioni P del gioco di sottrazione con $S = \{1, 3, 4\}$ si ripetevano con periodo 7. Anche i valori si ripetono: sono $0, 1, 0, 1, 2, 3, 2$ e poi di nuovo gli stessi. Il lemma seguente mostra che ogni insieme finito $S$ dà valori che si ripetono da un certo punto in poi.

::: lemma lem:cgt-subtraction-period (I giochi di sottrazione sono periodici)
Sia $S$ un insieme finito non vuoto di interi positivi e sia $m$ il suo elemento massimo. I valori di Grundy del gioco di sottrazione con $S$ sono alla fine periodici: esistono $n_0 \ge 0$ e $p \ge 1$ tali che $\mathcal{G}(n + p) = \mathcal{G}(n)$ per ogni $n \ge n_0$.
:::

::: proof
Un mucchio ha al massimo $|S|$ opzioni, quindi il mex nell'@eq:cgt-grundy è al massimo $|S|$. Perciò ogni valore appartiene a $\{0, 1, \dots, |S|\}$.

Per $n \ge 0$ sia $w_n$ la finestra, cioè l'elenco $(\mathcal{G}(n), \mathcal{G}(n + 1), \dots, \mathcal{G}(n + m - 1))$. Le opzioni del mucchio $n + m$ sono i mucchi $n + m - s$ per $s \in S$, e sono tutte nella finestra $w_n$. Quindi $\mathcal{G}(n + m)$ è una funzione di $w_n$, la stessa funzione per ogni $n$. Perciò anche la finestra $w_{n + 1}$ è una funzione di $w_n$.

Esistono al massimo $(|S| + 1)^m$ finestre, quindi per il principio dei cassetti $w_i = w_j$ per qualche $i < j$. Sia $p = j - i$. Per induzione su $t$, $w_{i + t} = w_{j + t}$ per ogni $t \ge 0$, poiché ogni finestra è la stessa funzione della precedente. Confrontando i primi elementi si ottiene $\mathcal{G}(n + p) = \mathcal{G}(n)$ per ogni $n \ge i$.
:::

La dimostrazione dà una stima grande del periodo, ma dà anche un test. Quando due finestre di lunghezza $m$ coincidono, i valori si ripetono da lì in poi. Per $S = \{1, 3, 4\}$ le finestre $w_0$ e $w_7$ sono entrambe $(0, 1, 0, 1)$, quindi il periodo 7 vale per tutti i mucchi, e la verifica nella Sezione 1 era completa. L'@exr:cgt-sub-25 e l'@exr:cgt-grundy-code usano lo stesso test, e l'@exr:cgt-two-moves trova le posizioni P di ogni gioco con due mosse.

## Kayles

In Kayles c'è una fila di $n$ birilli. Una mossa abbatte un birillo, oppure due birilli vicini. Il giocatore che abbatte l'ultimo birillo vince. Una mossa può dividere la fila in due file più corte, quindi una posizione è una somma di file e il teorema di Sprague-Grundy si applica.

Scrivi $K(n)$ per il valore di una fila di $n$ birilli. Una mossa che abbatte $t$ birilli, con $t \in \{1, 2\}$, lascia una fila di $a$ birilli e una fila di $n - t - a$ birilli, dove $0 \le a \le n - t$. Quindi
$$ K(n) = \operatorname{mex} \{ K(a) \oplus K(n - t - a) : t \in \{1, 2\}, \ 0 \le a \le n - t \} . $$ {#eq:cgt-kayles}
È la regola che la funzione `Kayles` del programma dà all'@alg:cgt-grundy. I primi valori sono
$$ 0, 1, 2, 3, 1, 4, 3, 2, 1, 4, 2, 6, 4, 1, 2, 7, 1, 4, 3, 2, 1, 4, 6, 7 , $$
per $n = 0, 1, \dots, 23$. Ogni $K(n)$ con $n \ge 1$ è positivo, quindi il primo giocatore vince su ogni fila. Questo si dimostra anche in breve con una strategia di accoppiamento (@exr:cgt-kayles-first). I valori dicono di più: ci dicono come vincere una posizione con più file e mostrano mosse vincenti che la strategia di accoppiamento non coglie.

La @fig:cgt-kayles mostra una fila di 11 birilli. Qui $K(11) = 6$. La mossa simmetrica abbatte il birillo centrale e lascia due file di 5. La figura mostra un'altra mossa vincente: abbatte i birilli 4 e 5 e lascia file di 3 e 6, con $K(3) \oplus K(6) = 3 \oplus 3 = 0$.

::: figure fig:cgt-kayles {fig=d11-cgt-kayles}
In alto: una fila di 11 birilli. La mossa abbatte i birilli 4 e 5, che sono vicini tra loro, e lascia file di 3 e 6 birilli. In basso: i valori $K(n)$ per $n = 0$ a $83$, scritti in righe di 12, così che $K(n)$ e $K(n + 12)$ stiano uno sopra l'altro. Una casella è colorata quando il suo valore differisce dal valore dell'ultima casella della sua colonna. Ci sono 14 caselle colorate e l'ultima di esse è $n = 70$.
:::

R. K. Guy e C. A. B. Smith calcolarono questi valori nel 1956 [@guy1956]. Nella figura i valori prendono alla fine periodo 12, e i due autori dimostrarono che questo continua per sempre: $K(n + 12) = K(n)$ per ogni $n \ge 71$. Un calcolo finito può dimostrare un enunciato di questo tipo. Il motivo è che una fila lunga si divide in due file e almeno una di esse resta lunga. Quindi una volta che il periodo vale su un tratto abbastanza lungo, si estende alla fila successiva. L'@exr:cgt-kayles-period enuncia il test e ne chiede la dimostrazione. Il programma in examples/D11/grundy calcola i valori fino a 2000 e verifica il periodo in quell'intervallo.

Non si sa se tutti i giochi di questo tipo siano periodici. Per molti giochi dello stesso tipo si sono calcolati milioni di valori senza trovare un periodo, e nessuno ha dimostrato che i valori non sono periodici.

## Il gioco di Wythoff

Nel gioco di Wythoff ci sono due mucchi. Una mossa toglie un numero qualsiasi positivo di sassi da un mucchio, oppure lo stesso numero positivo da entrambi i mucchi. Il giocatore che prende l'ultimo sasso vince. Scriviamo una posizione come una coppia $(a, b)$ e la disegniamo come un punto della griglia. Una mossa va verso sinistra, verso il basso, o in diagonale verso il basso e verso sinistra, come nel secondo riquadro della @fig:cgt-wythoff.

Calcolate a mano, le prime posizioni P sono $(0, 0)$, $(1, 2)$, $(3, 5)$, $(4, 7)$, $(6, 10)$ e $(8, 13)$, e le loro immagini speculari. In ogni coppia i due numeri differiscono di $k$, il numero della coppia, e il minore è il numero più piccolo non ancora usato. W. A. Wythoff trovò una formula per queste coppie nel 1907 [@wythoff1907]. Usa il [[golden-ratio|rapporto aureo]] $\phi = (1 + \sqrt{5})/2$ della @def:golden-ratio, con $\phi^2 = \phi + 1$.

::: lemma lem:cgt-beatty (Due successioni che riempiono gli interi positivi)
Siano $a_k = \lfloor k \phi \rfloor$ e $b_k = \lfloor k \phi^2 \rfloor$. Allora $b_k = a_k + k$, e ogni intero positivo è uguale a esattamente uno tra i numeri $a_k$ e $b_k$ con $k \ge 1$.
:::

::: proof
Poiché $\phi^2 = \phi + 1$ e $k$ è un intero, $\lfloor k \phi^2 \rfloor = \lfloor k \phi \rfloor + k$.

Per la seconda affermazione contiamo. Sia $N \ge 1$. Poiché $\phi$ è irrazionale, $k \phi \ne N$ per $k \ge 1$, quindi $\lfloor k \phi \rfloor < N$ esattamente quando $k \phi < N$, cioè quando $k < N / \phi$. Questi $k \ge 1$ sono $\lfloor N / \phi \rfloor$. Allo stesso modo, $\lfloor N / \phi^2 \rfloor$ numeri $b_k$ con $k \ge 1$ sono minori di $N$. Ora $1/\phi + 1/\phi^2 = (\phi + 1)/\phi^2 = 1$. I numeri $N/\phi$ e $N/\phi^2$ sono irrazionali e hanno somma $N$, quindi le loro parti frazionarie hanno somma 1. Perciò il numero di termini minori di $N$ è
$$ \lfloor N / \phi \rfloor + \lfloor N / \phi^2 \rfloor = N - 1 . $$
Questo vale per ogni $N \ge 1$. Confrontando $N$ e $N + 1$ si vede che esattamente un termine, contando anche le ripetizioni, è uguale a $N$.
:::

::: proposition prop:cgt-wythoff (Le posizioni P del gioco di Wythoff)
Le posizioni P del gioco di Wythoff sono le coppie $(a_k, b_k)$ e $(b_k, a_k)$ per $k \ge 0$.
:::

::: proof
Sia $W$ l'insieme di queste coppie. Verifichiamo le due condizioni della Sezione 1. Usiamo tre fatti. La coppia numero $k$ ha differenza $b_k - a_k = k$, quindi coppie diverse hanno differenze diverse. Ogni intero positivo compare in esattamente una coppia di $W$ a meno dell'ordine, per il @lem:cgt-beatty. E 0 compare solo in $(0, 0)$.

*Nessuna mossa porta da $W$ a $W$.* Una mossa da $(a_k, b_k)$ che toglie da un mucchio non cambia l'altro numero. Se questo numero è positivo, l'unica coppia di $W$ che lo ha in quel posto è $(a_k, b_k)$ stessa. Una mossa che toglie da entrambi i mucchi non cambia la differenza $k$, e l'unica coppia di $W$ con differenza $b - a = k$ è di nuovo $(a_k, b_k)$. Se $k = 0$ non c'è nessuna mossa. Le coppie $(b_k, a_k)$ sono le stesse con i mucchi scambiati.

*Da ogni posizione fuori da $W$ qualche mossa porta dentro $W$.* Sia $(x, y) \notin W$. Poiché $W$ è simmetrico, possiamo supporre $x \le y$. Se $x = 0$, allora $y > 0$, e prendiamo tutto $y$. Altrimenti $x$ è uguale a $a_k$ o a $b_k$ per un $k \ge 1$.

- Se $x = b_k$, riduci $y$ ad $a_k$. È una mossa, perché $a_k < b_k \le y$, e raggiunge $(b_k, a_k)$.
- Se $x = a_k$ e $y > b_k$, riduci $y$ a $b_k$.
- Se $x = a_k$ e $y < b_k$, sia $d = y - x$. Allora $0 \le d < k$, quindi $a_d < a_k$. Togli $a_k - a_d$ da entrambi i mucchi. Così arrivi a $(a_d, a_d + d) = (a_d, b_d)$.

Il caso $x = a_k$ e $y = b_k$ non può verificarsi, poiché $(x, y) \notin W$.
:::

::: figure fig:cgt-wythoff {fig=d11-cgt-wythoff}
Primo riquadro: le posizioni P del gioco di Wythoff con entrambi i mucchi al massimo di 20. Si trovano vicino alle due rette tratteggiate di pendenza $\phi$ e $1/\phi$ per l'origine. Secondo riquadro: la posizione $(6, 5)$ e le sue tre direzioni di mossa. I punti vuoti sono posizioni P. La mossa a sinistra raggiunge $(3, 5)$ e vince, così come la mossa diagonale verso $(2, 1)$.
:::

La proposizione dà le posizioni P ma non gli altri valori. Una posizione del gioco di Wythoff non è un mucchio di Nim, e i valori di Grundy della griglia non hanno una formula nota. L'@exr:cgt-wythoff-mex calcola un angolo della tabella.

::: check chk:cgt-computing
1. Nel gioco di sottrazione con $S = \{1, 2, 3\}$, trova i valori dei mucchi da 0 a 8 e due finestre uguali di lunghezza 3.
2. Usa i valori di Kayles per trovare una mossa vincente in una posizione con due file, di 4 e 7 birilli.
3. Calcola $a_k$ e $b_k$ per $k = 6$ e $k = 7$, e verifica che $b_k - a_k = k$.
4. Nel gioco di Wythoff, trova una mossa vincente da $(4, 6)$.
:::
