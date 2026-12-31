---
title: Soluzioni
source: content/D11-olympiad-combinatorics/07-bijections/solutions.md
source_hash: "107c33c7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bij-same-size
1. Ce ne sono $\binom{4}{2} = 6$. Le composizioni $3 + 1 + 1$, $1 + 3 + 1$, $1 + 1 + 3$, $2 + 2 + 1$, $2 + 1 + 2$ e $1 + 2 + 2$ danno gli insiemi di spazi $\{3, 4\}$, $\{1, 4\}$, $\{1, 2\}$, $\{2, 4\}$, $\{2, 3\}$ e $\{1, 3\}$.
2. Con le lampade 1 e 2, le sequenze contate da $N$ cambiano stato alla lampada 1 un numero dispari di volte e alla lampada 2 un numero pari di volte: $1, 1, 1$ e $1, 2, 2$ e $2, 1, 2$ e $2, 2, 1$. L'unica sequenza contata da $M$ è $1, 1, 1$. Quindi $N = 4 = 2^{3-1} M$.
3. Nella sequenza $1, 1, 1, 2$, la lampada 2 cambia stato una volta, al passo 4. Una controimmagine cambia stato alla lampada 4 al suo posto nei passi di un sottoinsieme pari di $\{4\}$. L'unico sottoinsieme pari è l'insieme vuoto, quindi al passo 4 cambia stato la lampada 2.
:::

::: answer chk:bij-catalan
1. Il cammino $UUDDUD$ si spezza in $U \, UD \, D$ e $UD$, quindi il suo albero ha una radice con un solo nodo come sottoalbero sinistro e uno come sottoalbero destro. Il triangolo sulla base è $0, 2, 4$, con i triangoli $0, 1, 2$ e $2, 3, 4$ sui suoi lati. La diagonale da 0 a 2 stacca i lati $a$ e $b$, quindi porta $(ab)$, e la base porta $((ab)(cd))$.
2. La somma è 2. A partire da 0 le somme parziali sono $1, 2, 1, 2, 1, 2$, e a partire da 5 sono $1, 2, 3, 2, 3, 2$. Ogni altro punto di partenza arriva a 0 o meno: 2 e 4 iniziano con $-1$, 1 dà $1, 0$ e 3 dà $1, 0$. Quindi esattamente 2 punti di partenza sono buoni.
3. Per la @prop:bij-good-words ce ne sono $\frac{2}{6} \binom{6}{4} = 5$. Sono $1, 1, -1, 1, -1, 1$ e $1, 1, -1, 1, 1, -1$ e $1, 1, 1, -1, -1, 1$ e $1, 1, 1, -1, 1, -1$ e $1, 1, 1, 1, -1, -1$.
:::

::: answer chk:bij-involutions
1. Il primo membro è $1 - 5 + 10 = 6$ e il secondo è $\binom{4}{2} = 6$. Gli insiemi senza partner sono i sei sottoinsiemi con due elementi di $\{2, 3, 4, 5\}$.
2. Il punto fisso più piccolo dell'identità è 1, quindi il partner è (l'identità, $\{1, 2, 3\}$). Le coppie fisse sono (una dismutazione, $\varnothing$) e ce ne sono due: i due cicli di lunghezza 3.
3. Il primo tipo, con $n = 4$ in un ciclo di lunghezza 2: $(1 \, 4)(2 \, 3)$, $(2 \, 4)(1 \, 3)$ e $(3 \, 4)(1 \, 2)$. Il secondo tipo, con 4 in un ciclo più lungo: i sei cicli di lunghezza 4. Quindi $9 = 3 \cdot (2 + 1)$, con $D_3 = 2$ dismutazioni del secondo tipo e $D_2 = 1$ del primo tipo per ogni valore di $\sigma(4)$.
:::

::: answer chk:bij-partitions
1. La parte 4 compare $4 = 1 + 1 \cdot 3$ volte, quindi diventa una parte 4 e una parte 12. La parte 1 compare due volte, quindi resta. L'immagine è $12 + 4 + 1 + 1$, con somma 18, e nessuna parte compare tre volte.
2. La base è $b = 3$. La seconda parte è $4 \ne 5$, quindi la pendenza è $s = 1$. Poiché $b > s$, la mossa prende una casella dalla riga superiore e aggiunge una nuova riga di una casella: $5 + 4 + 3 + 1$.
3. Con $j = 3$, $j (3j - 1)/2 = 12$, e la partizione eccezionale è $5 + 4 + 3$, con $b = s = r = 3$. Ha tre parti, quindi il suo segno è $-1$, e $e(12) - o(12) = -1$.
:::

::: answer chk:bij-many-to-one
1. Il partner di $x_1 = 1$ è $3 = x_3$, quindi $f(x) = (2, 1, 3, 4)$. I suoi vicini sono $2, 1$ e $1, 3$ e $3, 4$, e solo $1, 3$ sono partner.
2. Qui $B = \{1, 2\}$ e $t = 2$. L'orbita è $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, $\{4, 5\}$, $\{5, 1\}$, ciascuna con $\{6, 7, 8\}$. Le somme sono $24, 26, 28, 30, 27$, con i resti $4, 1, 3, 0, 2$ modulo 5. Solo $\{4, 5, 6, 7, 8\}$ è buono.
3. $\frac15 \bigl( \binom{10}{5} - 2 \bigr) + 2 = \frac{250}{5} + 2 = 52$.
:::

## Esercizi

::: solution exr:bij-compositions-k
(a) $\binom{6}{2} = 15$. Le barre dopo il secondo e il sesto punto tagliano la fila di 7 punti in blocchi di 2, 4 e 1, quindi la composizione è $2 + 4 + 1$. (b) Sottrarre 1 da ciascuna delle $k$ parti trasforma una composizione di $n$ in parti almeno 2 in una composizione di $n - k$ in $k$ parti positive. Aggiungendo 1 a ogni parte si torna indietro. Quindi il conteggio è il numero di composizioni di $n - k$ in $k$ parti, $\binom{n - k - 1}{k - 1}$.
:::

::: solution exr:bij-ones-twos
(a) La parte $2j + 1$ e il blocco $1, 2, \dots, 2$ con $j$ parti uguali a 2 hanno la stessa somma, quindi l'immagine è una composizione di $n$ in 1 e 2, che inizia con 1. Per tornare indietro, taglia una composizione di 1 e 2 che inizia con 1 subito prima di ogni parte 1. Ogni blocco è un 1 seguito da alcuni 2, e dà una parte dispari. Quindi l'applicazione è una biiezione. Togliere la prima parte 1 è una biiezione con le composizioni di $n - 1$ in 1 e 2, quindi $f_n = g_{n-1}$. (b) Dividi le composizioni di $n$ in 1 e 2 secondo l'ultima parte. Quelle che terminano con 1 danno le composizioni di $n - 1$, e quelle che terminano con 2 danno le composizioni di $n - 2$. Quindi $g_n = g_{n-1} + g_{n-2}$, e $g_0, g_1, \dots, g_4 = 1, 1, 2, 3, 5$. Le composizioni di 5 in parti dispari sono $5$, $3 + 1 + 1$, $1 + 3 + 1$, $1 + 1 + 3$ e $1 + 1 + 1 + 1 + 1$, quindi $f_5 = 5 = g_4$.
:::

::: solution exr:bij-catalan-read
La parola si spezza in $U \, D$ seguito da $UUDD$, quindi la radice ha un sottoalbero sinistro vuoto. Il suo sottoalbero destro deriva da $UUDD = U \, UD \, D$: un nodo il cui sottoalbero sinistro è un singolo nodo. Con le parentesi si ha $(a((bc)d))$. Il sottoalbero sinistro non ha nodi, quindi il triangolo sulla base ha il terzo vertice 1: è $0, 1, 4$. Il poligono destro $1, 2, 3, 4$ ha il triangolo $1, 3, 4$ sul lato da 1 a 4, e il triangolo $1, 2, 3$. Quindi le diagonali sono $1, 4$ e $1, 3$. Questa è la seconda colonna della @fig:bij-catalan-family.
:::

::: solution exr:bij-cycle-small
La somma è 2. A partire da 0 le somme parziali sono $1, 2, 1, 1, 2, 1, 2$, e a partire da 6 sono $1, 2, 3, 2, 2, 3, 2$. Quindi 0 e 6 sono buoni. Gli altri punti di partenza non funzionano: i punti di partenza 2 e 5 iniziano con $-1$, il punto di partenza 3 inizia con 0, e i punti di partenza 1 e 4 danno $1, 0$. Quindi ci sono esattamente 2 punti di partenza buoni, come afferma il @thm:bij-cycle-lemma. Nella passeggiata $0, 1, 2, 1, 1, 2, 1, 2$, il punto di partenza 6 è l'ultima volta al livello 1 e il punto di partenza 0 è l'ultima volta al livello 0, nel primo giro.
:::

::: solution exr:bij-glaisher-small
(a) La parte 7 compare una volta e resta tale. La parte 3 compare due volte, $2 = 0 + 1 \cdot 2$, quindi diventa una parte 6. La parte 1 compare quattro volte, $4 = 1 \cdot 2^2$, quindi diventa una parte 4. L'immagine è $7 + 6 + 4$. (b) Scrivi ogni parte come un numero dispari moltiplicato per una potenza di 2: $8 = 1 \cdot 8$, $4 = 1 \cdot 4$, $3 = 3 \cdot 1$ e $2 = 1 \cdot 2$. Le parti con fattore dispari 1 danno $8 + 4 + 2 = 14$ parti uguali a 1, e la parte 3 dà una parte 3. Quindi $\lambda = 3 + 1 + 1 + \dots + 1$, con quattordici 1, e la somma è 17 in entrambi i casi.
:::

::: solution exr:bij-franklin-eight
Le partizioni di 8 in parti distinte sono $8$, $7 + 1$, $6 + 2$, $5 + 3$, $5 + 2 + 1$ e $4 + 3 + 1$. La mossa di Franklin accoppia $8$ con $7 + 1$, $6 + 2$ con $5 + 2 + 1$ e $5 + 3$ con $4 + 3 + 1$. Per esempio $6 + 2$ ha $b = 2$ e $s = 1$, quindi la casella superiore scende in una nuova riga, e si ottiene $5 + 2 + 1$. Ogni coppia ha una partizione con un numero pari di parti e una con un numero dispari di parti, quindi $e(8) = o(8) = 3$. Poiché 8 non è della forma $j (3j \mp 1)/2$, nessuna partizione è eccezionale.
:::

::: solution exr:bij-rotation-three
(a) L'orbita di $\{1, 2, 5\}$ è $\{1, 2, 5\}$, $\{2, 3, 5\}$, $\{1, 3, 5\}$, con le somme $8, 10, 9$ e i resti $2, 1, 0$. L'orbita di $\{3, 4, 6\}$ è $\{3, 4, 6\}$, $\{1, 4, 6\}$, $\{2, 4, 6\}$, con le somme $13, 11, 12$ e i resti $1, 2, 0$. (b) Gli insiemi buoni sono $\{1, 2, 3\}$, $\{1, 2, 6\}$, $\{1, 3, 5\}$, $\{1, 5, 6\}$, $\{2, 3, 4\}$, $\{2, 4, 6\}$, $\{3, 4, 5\}$ e $\{4, 5, 6\}$.
:::

::: solution exr:bij-imo1989-small
Le 8 permutazioni senza P e le loro immagini sono: $(1, 2, 3, 4) \mapsto (2, 1, 3, 4)$, $(1, 4, 3, 2) \mapsto (4, 1, 3, 2)$, $(2, 1, 4, 3) \mapsto (1, 2, 4, 3)$, $(2, 3, 4, 1) \mapsto (3, 2, 4, 1)$, $(3, 2, 1, 4) \mapsto (2, 3, 1, 4)$, $(3, 4, 1, 2) \mapsto (4, 3, 1, 2)$, $(4, 1, 2, 3) \mapsto (1, 4, 2, 3)$ e $(4, 3, 2, 1) \mapsto (3, 4, 2, 1)$. Le immagini sono diverse. In ciascuna, la coppia nelle posizioni 2 e 3 è formata da partner, mentre le coppie nelle posizioni 1, 2 e 3, 4 non lo sono.
:::

::: solution exr:bij-ballot
(a) Scrivi $+1$ per un voto per A e $-1$ per un voto per B. Ogni parola con $a$ lettere $+1$ e $b$ lettere $-1$ proviene dallo stesso numero $a! \, b!$ di ordini dei voti, quindi le $\binom{a+b}{a}$ parole sono ugualmente probabili. A è sempre in testa durante lo spoglio esattamente quando tutte le somme parziali della parola sono positive. Per la @prop:bij-good-words la probabilità è $\frac{a - b}{a + b} \binom{a+b}{a} / \binom{a+b}{a} = \frac{a - b}{a + b}$. (b) Dei 10 ordini di $AAABB$, solo $AAABB$ e $AABAB$ mantengono A in vantaggio, e $2/10 = 1/5$. (c) La dimostrazione per riflessione conta le parole non buone e le sottrae da tutte le parole. La dimostrazione con il lemma del ciclo conta direttamente le parole buone: ogni classe di rotazioni di una parola contiene la stessa frazione di parole buone.
:::

::: solution exr:bij-ternary
(a) Ogni nodo tranne la radice è uno dei tre figli di un nodo interno, quindi l'albero ha $3n + 1$ nodi e $3n + 1 - n = 2n + 1$ di essi sono foglie. (b) Sia $x(T)$ la parola in preorder di $T$. La sua somma è $(2n + 1) - 2n = 1$. Dimostriamo per induzione che ogni prefisso proprio non vuoto di $x(T)$ ha somma al più 0. Per una foglia non ci sono prefissi così. Per un nodo interno, $x(T) = -2 \, x(L) \, x(M) \, x(R)$, e un prefisso proprio è $-2$, seguito da $i \le 2$ parole intere di sottoalberi, ciascuna con somma 1. Poi segue un prefisso proprio della parola del sottoalbero successivo, con somma al più 0. La sua somma è al più $-2 + 2 = 0$. Le somme parziali della parola invertita sono le somme delle parti finali di $x(T)$, cioè $1$ meno le somme dei prefissi propri, quindi sono tutte almeno 1. Viceversa, sia $x$ una parola con somma 1 i cui prefissi propri hanno somma al più 0. Se $x$ inizia con 1, allora $x = 1$, una foglia. Se inizia con $-2$, taglia il resto dopo il primo prefisso con somma 1, poi dopo il pezzo successivo con la stessa proprietà, e il resto è il terzo pezzo. Ogni pezzo ha la stessa proprietà, quindi per induzione è la parola di esattamente un albero, e $x$ è la parola di esattamente un albero. (c) Una parola con $2n + 1$ lettere 1 e $n$ lettere $-2$ ha somma 1, e ogni lettera è al più 1, quindi per il @thm:bij-cycle-lemma ha esattamente un punto di partenza buono. Le coppie (parola, punto di partenza buono) sono $\binom{3n+1}{n}$. L'applicazione che manda una coppia nella rotazione della parola che inizia nel punto di partenza buono è $(3n + 1)$ a 1 sulle parole buone, come nella dimostrazione della @prop:bij-good-words. Quindi ci sono
$$ \frac{1}{3n + 1} \binom{3n + 1}{n} = \frac{(3n)!}{n! \, (2n + 1)!} = \frac{1}{2n + 1} \binom{3n}{n} $$
alberi. Per $n = 1$ è 1, la radice con tre foglie. Per $n = 2$ è $\frac15 \binom{6}{2} = 3$: il secondo nodo interno è il figlio sinistro, centrale o destro della radice.
:::

::: solution exr:bij-handshakes
Ogni coppia dà una $U$, alla persona che arriva per prima, e una $D$, così la parola ha $n$ lettere di ciascun tipo. Ogni $D$ segue la $U$ del proprio partner, quindi nessuna parte iniziale della parola ha più lettere $D$ che $U$, e la parola è una parola di Dyck. Ora siano $i < j$ due partner. Le braccia da $i$ a $j$ dividono il tavolo in due parti, e le persone strettamente comprese tra $i$ e $j$ non possono stringersi la mano attraverso quelle braccia, quindi si accoppiano tra loro. Così le lettere comprese tra $i$ e $j$ formano una parola di Dyck, e $j$ è la lettera $D$ che chiude la parentesi aperta in $i$. Quindi le coppie si possono leggere dalla parola come parentesi corrispondenti, e l'applicazione è iniettiva. Viceversa, le parentesi corrispondenti di una parola di Dyck danno coppie che sono annidate o disgiunte, e queste non si intersecano mai. Quindi l'applicazione è una biiezione, e ci sono $C_n$ modi. Per $n = 3$ le cinque parole di Dyck danno gli accoppiamenti $\{12, 34, 56\}$, $\{12, 36, 45\}$, $\{14, 23, 56\}$, $\{16, 23, 45\}$ e $\{16, 25, 34\}$.
:::

::: solution exr:bij-staircase
(a) Sia $\lambda_1 > \lambda_2 > \dots > \lambda_k \ge 1$ e sia $\mu_i = \lambda_i - (k - i)$. Allora $\mu_i - \mu_{i+1} = \lambda_i - \lambda_{i+1} - 1 \ge 0$ e $\mu_k = \lambda_k \ge 1$, quindi $\mu$ è una partizione in esattamente $k$ parti. La sua somma è $n - (0 + 1 + \dots + (k - 1)) = n - \binom{k}{2}$. Riaggiungendo $k - i$ alla parte $\mu_i$ si ottengono di nuovo parti distinte, quindi l'applicazione è una biiezione. (b) Le partizioni di 10 in 3 parti distinte sono $7 + 2 + 1$, $6 + 3 + 1$, $5 + 4 + 1$ e $5 + 3 + 2$. Corrispondono a $5 + 1 + 1$, $4 + 2 + 1$, $3 + 3 + 1$ e $3 + 2 + 2$, le quattro partizioni di 7 in 3 parti.
:::

::: solution exr:bij-surjection-zero
(a) Per un $S$ fissato con $k$ elementi ci sono $(n - k)^m$ applicazioni $h$, e ci sono $\binom{n}{k}$ insiemi $S$ di questo tipo. (b) L'applicazione $\varphi$ non cambia $h$, quindi l'elemento minimo $x$ che non è un valore di $h$ resta lo stesso, e $\varphi$ applicata due volte restituisce la coppia iniziale. La nuova coppia appartiene a $X$: se $x$ viene mandato in $S$, l'applicazione $h$ evita ancora $S \cup \{x\}$, poiché $x$ non è un valore di $h$. La cardinalità di $S$ cambia di uno, quindi il segno cambia. L'applicazione non è definita, e allora poniamo che fissi la coppia, quando ogni elemento di $[n]$ è un valore di $h$. Allora $S = \varnothing$, e $h$ manda $[m]$ su $[n]$. Quindi i punti fissi sono le coppie $(\varnothing, h)$ con $h$ suriettiva su $[n]$, tutte con segno $+1$. (c) Per il @lem:bij-involution la somma è il numero delle applicazioni da $[m]$ su $[n]$. Per $m < n$ non ce ne sono. Per $m = n$ sono le $n!$ biiezioni.
:::

::: solution exr:bij-subset-sums-p
Sia $g$ l'applicazione che aggiunge 1 a ogni elemento di un sottoinsieme $A$ di $\{1, \dots, p\}$, con $p + 1$ letto come 1. Come nella dimostrazione della @prop:bij-imo1995, $g$ modifica la somma di $\lvert A \rvert$ modulo $p$. L'insieme vuoto e l'insieme completo sono fissi. Le loro somme sono $0$ e $p (p + 1)/2$, ed entrambe sono divisibili per $p$ poiché $p$ è dispari. Ogni altro insieme ha $0 < t < p$ elementi, quindi la sua orbita è formata da $p$ insiemi con le somme $\sigma, \sigma + t, \dots, \sigma + (p - 1) t$, tutte diverse modulo $p$, e esattamente uno di essi è buono. Quindi il numero degli insiemi buoni è $(2^p - 2)/p + 2$. Per $p = 3$ sono $\varnothing$, $\{3\}$, $\{1, 2\}$ e $\{1, 2, 3\}$. Per $p = 5$ sono $\varnothing$, $\{5\}$, $\{1, 4\}$, $\{2, 3\}$, $\{1, 4, 5\}$, $\{2, 3, 5\}$, $\{1, 2, 3, 4\}$ e $\{1, 2, 3, 4, 5\}$.
:::

::: solution exr:bij-binary-partitions
(a) Una partizione di un numero dispari in potenze di 2 ha una parte uguale a 1, poiché le altre parti sono pari. Togliendo una parte uguale a 1 si ottiene una partizione di $2m$, e aggiungendo una parte uguale a 1 si torna indietro. (b) Le partizioni di $2m$ con una parte uguale a 1 corrispondono alle partizioni di $2m - 1$, togliendo una parte uguale a 1. In una partizione di $2m$ senza parti uguali a 1, tutte le parti sono pari e dimezzandole si ottiene una partizione di $m$ in potenze di 2. Raddoppiando si torna indietro. (c) Per $n = 0, 1, \dots, 10$ i valori sono $1, 1, 2, 2, 4, 4, 6, 6, 10, 10, 14$. Le partizioni di 6 sono $4 + 2$, $4 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$ e $1 + 1 + 1 + 1 + 1 + 1$.
:::

::: solution exr:bij-compute
(a) Per $n = 2$ il programma trova $(N, M) = (2, 2)$, $(32, 8)$ e $(512, 32)$ per $k = 2, 4, 6$. Per $n = 3$ trova $(6, 6)$, $(240, 60)$ e $(8736, 546)$ per $k = 3, 5, 7$. Ogni rapporto è $2^{k-n}$. (b) I conteggi sono 8, 52 e 492, i valori della formula della @prop:bij-imo1995. (c) I conteggi sono $1, 2, 5, 14, 42, 132, 429, 1430, 4862, 16796$ per $n = 1, \dots, 10$, i numeri di Catalan.
:::

::: hint exr:bij-chung-feller
Aggiungi una lettera $U$ in fondo alla parola e leggi il risultato lungo una circonferenza. Le $2n + 1$ rotazioni della circonferenza sono tutte diverse, poiché la loro somma è 1, e $n + 1$ di esse terminano con $U$. Togliendo quella $U$ si ottengono $n + 1$ parole con $n$ lettere di ciascun tipo, una delle quali è la parola di partenza. Dimostra che queste $n + 1$ parole hanno rispettivamente $0, 2, 4, \dots, 2n$ passi sotto l'asse, una parola per ogni numero. Così ogni classe di rotazioni contiene esattamente una parola con $2j$ passi sotto l'asse, e ci sono $\binom{2n+1}{n}/(2n + 1) = C_n$ classi. Verifica l'enunciato sulla circonferenza di $UDDU$ seguita da $U$ prima di dare la dimostrazione.
:::

::: solution exr:bij-imo2002
Sia $c_h$ il numero di punti blu con prima coordinata $h$, e $r_k$ il numero di punti blu con seconda coordinata $k$, per $h, k = 0, \dots, n - 1$. Un insieme di tipo 1 ha $n$ prime coordinate distinte su $n$ possibili, quindi prende esattamente un punto blu da ogni colonna, e ci sono $c_0 c_1 \cdots c_{n-1}$ insiemi di tipo 1. Allo stesso modo ci sono $r_0 r_1 \cdots r_{n-1}$ insiemi di tipo 2. Mostriamo che gli elenchi $c_0, \dots, c_{n-1}$ e $r_0, \dots, r_{n-1}$ sono gli stessi a meno dell'ordine, per induzione sul numero di punti rossi.

Se non c'è alcun punto rosso, $c_h = n - h$ e $r_k = n - k$, ed entrambi gli elenchi sono $n, n - 1, \dots, 1$. Altrimenti scegli un punto rosso $(h, k)$ con $h + k$ il più grande possibile. Nessun punto rosso si trova alla sua destra nella stessa riga né sopra di lui nella stessa colonna, perché quel punto avrebbe una somma maggiore. Così renderlo blu dà una colorazione con la stessa proprietà, e con un punto rosso in meno. In quella colorazione i punti rossi della colonna $h$ sono $(h, 0), \dots, (h, k - 1)$, e i punti rossi della riga $k$ sono $(0, k), \dots, (h - 1, k)$. La colonna $h$ ha $n - h$ punti, quindi $c_h = n - h - k$. La riga $k$ ha $n - k$ punti, quindi $r_k = n - k - h$. Per induzione i due elenchi coincidono a meno dell'ordine. Rendere di nuovo rosso $(h, k)$ diminuisce $c_h$ e $r_k$ ciascuno di 1, a partire dallo stesso valore $n - h - k$, così gli elenchi continuano a coincidere. Quindi i due prodotti sono uguali [@imo2002].
:::

::: solution exr:bij-even-derangements
(a) Nel primo caso, $\sigma$ è $\tau$ insieme al ciclo $(j \, n)$, dove $\tau$ è una dismutazione degli altri $n - 2$ elementi. Un ciclo di lunghezza 2 è dispari, quindi $\sigma$ e $\tau$ hanno segni opposti. Nel secondo caso, $\sigma$ si ottiene da $\tau$ inserendo $n$ in un ciclo, che diventa più lungo di uno. Un ciclo di lunghezza $\ell$ ha segno $(-1)^{\ell - 1}$, quindi anche in questo caso $\sigma$ e $\tau$ hanno segni opposti. Ogni valore $j$ di $\sigma(n)$ dà le due biiezioni, quindi $d_n = -(n - 1)(d_{n-1} + d_{n-2})$. (b) Vale $d_1 = 0$ e $d_2 = -(0 + 1) = -1$, poiché l'unica dismutazione di $[2]$ è dispari. Se $d_{n-1} = (-1)^{n-2}(n - 2)$ e $d_{n-2} = (-1)^{n-3}(n - 3)$ per $n \ge 3$, allora
$$ d_n = -(n - 1)(-1)^n \bigl( (n - 2) - (n - 3) \bigr) = (-1)^{n-1} (n - 1) . $$
(c) I tre prodotti di due cicli di lunghezza 2 sono pari e i sei cicli di lunghezza 4 sono dispari, quindi $d_4 = 3 - 6 = -3 = (-1)^3 \cdot 3$.
:::

::: solution exr:bij-imo1989-bonferroni
(a) Una permutazione che appartiene esattamente a $t$ degli insiemi viene contata $t - \binom{t}{2}$ volte a destra. Per $t = 0$ questo vale 0. Per $t \ge 1$ è al più 1, poiché $1 - t + \binom{t}{2} = (t - 1)(t - 2)/2 \ge 0$. Una permutazione nell'unione viene contata una volta a sinistra, quindi il secondo membro è al più il primo. (b) Incolla $i$ e $i + n$ in un unico blocco, in uno dei 2 ordini possibili, e disponi il blocco con gli altri $2n - 2$ numeri: $\lvert A_i \rvert = 2 (2n - 1)!$. Allo stesso modo $\lvert A_i \cap A_j \rvert = 4 (2n - 2)!$. Quindi il numero di permutazioni con P è almeno
$$ 2n (2n - 1)! - \binom{n}{2} 4 (2n - 2)! = (2n - 2)! \bigl( 2n (2n - 1) - 2n (n - 1) \bigr) = 2n^2 (2n - 2)! . $$
La metà di tutte le permutazioni è $(2n)!/2 = n (2n - 1) (2n - 2)! = (2n^2 - n)(2n - 2)!$, che è minore.
:::

::: solution exr:bij-k-subsets-shift
(a) Sia $g$ l'applicazione che aggiunge 1 modulo $n$ a ogni elemento di un insieme di $k$ elementi. Allora $g$ è una biiezione di questi insiemi, e modifica la somma di $k$ modulo $n$. Se $g^m(A) = A$ con $m \ge 1$, allora $mk \equiv 0$ modulo $n$, e poiché $\gcd(k, n) = 1$, $n$ divide $m$. Quindi ogni orbita contiene esattamente $n$ insiemi, con le somme $\sigma, \sigma + k, \dots, \sigma + (n - 1) k$. Queste sono tutte diverse modulo $n$, poiché $k$ ha un inverso modulo $n$, e quindi danno ogni resto una sola volta. Ci sono $\binom{n}{k}/n$ orbite, e ciascuna dà un insieme per ogni resto. (b) I sei sottoinsiemi a 2 elementi di $\{0, 1, 2, 3\}$ hanno le somme $1, 2, 3, 3, 4, 5$, con i resti $1, 2, 3, 3, 0, 1$ modulo 4. I resti 0 e 2 compaiono una volta, mentre 1 e 3 compaiono due volte. Qui $\gcd(2, 4) = 2$, e l'orbita di $\{0, 2\}$ contiene solo 2 insiemi.
:::

::: solution exr:bij-lamps-count
Per una successione $s = (s_1, \dots, s_k)$ di lampade in $[n]$, sia $c_i$ il numero di cambi di stato della lampada $i$. Il prodotto $\prod_{i=1}^{n} \bigl( 1 - (-1)^{c_i} \bigr)$ vale $2^n$ quando ogni $c_i$ è dispari, e 0 altrimenti. Quindi $2^n M$ è la somma di questo prodotto su tutte le $n^k$ successioni. Sviluppa il prodotto: è $\sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \prod_{i \in J} (-1)^{c_i}$. Per un $J$ fissato, poni $\varepsilon(i) = -1$ per $i \in J$ e $\varepsilon(i) = 1$ altrimenti. Allora $\prod_{i \in J} (-1)^{c_i} = \varepsilon(s_1) \cdots \varepsilon(s_k)$, e la somma di questo prodotto su tutte le successioni è $\bigl( \sum_{i=1}^{n} \varepsilon(i) \bigr)^k = (n - 2 \lvert J \rvert)^k$. Raggruppa gli insiemi $J$ secondo la loro cardinalità $j$ e ottieni la formula. Per $n = 2$, $k = 4$ dà $\frac14 (16 - 0 + 16) = 8$, e per $n = 3$, $k = 5$ dà $\frac18 (243 - 3 - 3 + 243) = 60$.
:::
