---
title: Soluzioni
source: content/F5-computability/03-primitive-recursion/solutions.md
source_hash: "b87e470c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:prec-initial
1. $(x, y, z) \mapsto y$ è $\operatorname{proj}^3_2$. La costante $2$ di due argomenti è $\operatorname{succ} \circ \operatorname{succ} \circ \operatorname{zero} \circ \operatorname{proj}^2_1$.
2. $h(5, 7) = \operatorname{succ}(\operatorname{succ}(7)) = 9$.
3. Ogni composizione di funzioni iniziali è una costante $c$ oppure ha la forma $x_i + c$, e $x + y$ non è nessuno dei due: non è costante, e $x + y = x_1 + c$ non vale per $y = c + 1$, così come $x + y = x_2 + c$ non vale per $x = c + 1$.
:::

::: answer chk:prec-recursion
1. $\operatorname{pow} = \operatorname{Rec}(\operatorname{succ} \circ \operatorname{zero}, \operatorname{mult} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$.
2. $h(x, 0) = x$ e $h(x, y + 1) = h(x, y)^2$, quindi $h(2, \cdot) = 2, 4, 16, 256$ e $h(x, y) = x^{2^y}$.
3. $3y + 2$ chiamate: $14$ per $\operatorname{add}(5, 4)$ e $17$ per $\operatorname{add}(4, 5)$. Il conteggio dipende solo dal secondo argomento.
:::

::: answer chk:prec-predicates
1. $\mu y \le 10 \, [\, y^2 > 30 \,] = 6$, poiché $5^2 = 25 \le 30 < 36$. Con il limite $4$ nessun $y$ soddisfa la condizione, e il valore è $4 + 1 = 5$.
2. I prodotti per $w = 0, 1, 2, 3$ sono $1$, $1 \cdot 1 = 1$, $1 \cdot 1 \cdot 0 = 0$ e $0$, quindi la somma è $2$.
3. $7 = T(3) + 1$, quindi $m + n = 3$ e $n = 1$: $\pi_1(7) = 2$ e $\pi_2(7) = 1$. Allora $\operatorname{code}(1, 0) = \operatorname{cons}(1, \operatorname{cons}(0, 0)) = \operatorname{cons}(1, 1) = 1 + \pi(1, 1) = 1 + T(2) + 1 = 5$, e $\operatorname{lh}(5) = 2$, poiché $\operatorname{tl}(5) = 1$, $\operatorname{tl}(1) = 0$.
:::

::: answer chk:prec-loop
1. Calcola $2x$: $R_0$ parte da $x$ e il ciclo gli aggiunge $1$ per $x$ volte. Con $R_1 \leftarrow R_1 + 1$ nel corpo calcola comunque $2x$, poiché il ciclo legge $R_1$ una sola volta, all'avvio.
2. $R_0 \leftarrow 0$; $R_2 \leftarrow 0$; $\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow R_2;\ R_2 \leftarrow R_2 + 1\ \mathrm{END}$. Dopo il passo $i$, si ha $R_2 = i$ e $R_0 = i - 1$, quindi il programma termina con $R_0 = x - 1$ per $x \ge 1$ e con $R_0 = 0$ per $x = 0$.
3. Le istruzioni prima del ciclo esterno contano $4$, e il passo $y$ ne conta $4 + y(1 + (y - 1)!)$. Quindi FactL esegue $4$ istruzioni su $0$, $4 + 6 = 10$ su $1$ e $10 + 8 = 18$ su $2$.
:::

::: answer chk:prec-course-of-values
1. $\overline{h}(3) = \operatorname{code}(F_2, F_1, F_0) = \operatorname{code}(1, 1, 0) = \operatorname{cons}(1, \operatorname{cons}(1, \operatorname{cons}(0, 0)))$.
2. $g(y, z) = 1$ se $y = 0$, e $g(y, z) = \sum_{1 \le i \le y} \operatorname{entry}(z, i)$ se $y \ge 1$. I valori sono $1, 1, 2, 4, 8$, quindi $h(4) = 8$.
3. La storia $\overline{h}(x, y)$ ha lunghezza $y$, quindi le voci da $1$ a $y$ sono i valori $h(x, y - 1)$ fino a $h(x, 0)$. Per $i > y$, $\operatorname{entry}$ vale $0$ per la sua definizione nella @prop:prec-coding.
:::

::: answer chk:prec-ackermann
1. $A(1, 2) = A(0, A(1, 1)) = A(1, 1) + 1$, $A(1, 1) = A(1, 0) + 1$ e $A(1, 0) = A(0, 1) = 2$, quindi $A(1, 2) = 4 = 2 + 2$. Inoltre $A(2, 0) = A(1, 1) = 3$, $A(2, 1) = A(1, 3) = 5$, $A(2, 2) = A(1, 5) = 7 = 2 \cdot 2 + 3$.
2. Gli stack sono $1, 2$; $0, 1, 1$; $0, 0, 1, 0$; $0, 0, 0, 1$; $0, 0, 2$; $0, 3$; e $4$. L'esecuzione richiede $6$ passi, che è $N(1, 2) = 2 \cdot 2 + 2$.
3. $\operatorname{proj}^1_1$ ha il limite $0$. $\operatorname{succ}$ ha $1$ e $\operatorname{proj}^3_3$ ha $0$, quindi la composizione ha $K + 2 = 3$. Per la ricorsione $M = 3$ e $K = \max(4, 2) = 4$, quindi la dimostrazione dà il limite $6$. Il limite $2$ è anch'esso valido: $x + y \le 2t < 2t + 3 = A(2, t)$ con $t = \max(x, y)$. Il limite $1$ non lo è: $A(1, 2) = 4 = 2 + 2$.
:::

::: answer chk:prec-diagonal
1. $\operatorname{cons}(1, 0) = 1 + \pi(1, 0) = 1 + T(1) = 2$. $\operatorname{cons}(1, 2) = 1 + T(3) + 2 = 9$. $\operatorname{cons}(2, 9) = 1 + T(11) + 9 = 1 + 66 + 9 = 76$.
2. $f_7(7) = \operatorname{proj}^1_1(\operatorname{zero}(7)) = 0$, quindi $d(7) = 1$.
3. Il ragionamento diagonalizza rispetto alla lista $f_0, f_1, \dots$ di funzioni ricorsive primitive soltanto, e mostra che $d$ differisce da ciascuna di esse. Per mostrare che una funzione differisce da ogni funzione totale calcolabile, servirebbe una lista calcolabile di tutte loro, e il punto 1 della @sec:prec-diagonal mostra che non esiste nessuna. Inoltre $A(n, n)$ è essa stessa totale e calcolabile, quindi non differisce da sé stessa.
:::

## Esercizi

::: solution exr:prec-pred
1. Una composizione di funzioni iniziali è una costante oppure una funzione della forma $x_1 + c$, come mostra la @sec:prec-initial. $\operatorname{pred}$ non è costante, poiché $\operatorname{pred}(0) = 0 \ne 1 = \operatorname{pred}(2)$, e non è della forma $x_1 + c$, poiché $\operatorname{pred}(0) = \operatorname{pred}(1)$.
2. $h(0) = 0$, $h(1) = \operatorname{proj}^2_1(0, 0) = 0$, $h(2) = \operatorname{proj}^2_1(1, 0) = 1$ e $h(3) = \operatorname{proj}^2_1(2, 1) = 2$. La valutazione richiede una chiamata per la ricorsione e una per ciascuno dei tre passi, in tutto $4$.
:::

::: solution exr:prec-ackermann-hand
$A(1, 0) = A(0, 1) = 2$, $A(1, 1) = A(0, A(1, 0)) = 3$, $A(1, 2) = A(0, A(1, 1)) = 4$ e $A(1, 3) = A(0, A(1, 2)) = 5 = 3 + 2$. Allora $A(2, 0) = A(1, 1) = 3$, $A(2, 1) = A(1, A(2, 0)) = A(1, 3) = 5$ e $A(2, 2) = A(1, A(2, 1)) = A(1, 5)$. Svolgendo come prima, $A(1, 5) = 7 = 2 \cdot 2 + 3$.
:::

::: solution exr:prec-loop-monus
Per $\operatorname{sg}$: $R_0 \leftarrow 0$; $\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow 0;\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$. Per $x \mathbin{\dot -} y$, inserisci il programma per $\operatorname{pred}$ del @chk:prec-loop in un ciclo su $R_2$, con registri nuovi che vengono azzerati a ogni passo:
$$ R_0 \leftarrow R_1;\ \mathrm{LOOP}\ R_2\ \mathrm{DO}\ R_3 \leftarrow 0;\ R_4 \leftarrow 0;\ \mathrm{LOOP}\ R_0\ \mathrm{DO}\ R_3 \leftarrow R_4;\ R_4 \leftarrow R_4 + 1\ \mathrm{END};\ R_0 \leftarrow R_3\ \mathrm{END}. $$
Su $5, 2$ il registro $R_0$ passa per $5, 4, 3$ e il risultato è $3$. Su $2, 5$ passa per $2, 1, 0, 0, 0, 0$ e il risultato è $0$.
:::

::: solution exr:prec-divides
Con un quantificatore: $x \mid y$ esattamente quando $\exists q \le y \, [\, q \cdot x = y \,]$. Se $x \ge 1$ divide $y$, il quoziente $q = y / x$ è al massimo $y$, quindi il limite non fa perdere nulla. Per $x = 0$ la formula dice $y = 0$. Per i punti 2 e 3 del @thm:prec-closure il predicato è ricorsivo primitivo.

Con il resto: $\chi(x, y) = \overline{\operatorname{sg}}(\operatorname{rem}(y, x))$. Per $x \ge 1$, $\operatorname{rem}(y, x) = 0$ esattamente quando $x \mid y$. Per $x = 0$ le formule della @sec:prec-predicates danno $\operatorname{rem}(y, 0) = y \mathbin{\dot -} 0 = y$, che è $0$ esattamente quando $y = 0$. Quindi i due modi coincidono per ogni $x$ e $y$.
:::

::: solution exr:prec-prime-bound
1. Il numero $N = p_0 \cdots p_n + 1 \ge 2$ ha un fattore primo $q$. Ciascun $p_i$ lascia resto $1$ in $N$, quindi $q$ non è nessuno di essi e $q > p_n$. Quindi $p_{n + 1} \le q \le N$. Ora $p_0 = 2 = 2^{2^0}$ e se $p_i \le 2^{2^i}$ per ogni $i \le n$, allora
$$ p_{n + 1} \le 2^{2^0 + 2^1 + \cdots + 2^n} + 1 = 2^{2^{n + 1} - 1} + 1 \le 2^{2^{n + 1}}. $$
2. $p_n$ è l'unico primo $y$ con esattamente $n$ primi inferiori ad esso, e $p_n \le 2^{2^n}$. Quindi
$$ p_n = \mu y \le 2^{2^n} \, \Bigl[\, y \text{ primo} \wedge \sum_{z < y} \chi_{\mathrm{prime}}(z) = n \,\Bigr], $$
una minimizzazione limitata con il limite ricorsivo primitivo $n \mapsto 2^{2^n}$, di un predicato costruito mediante il @thm:prec-closure.
:::

::: solution exr:prec-row-three
Per induzione su $n$. $A(3, 0) = A(2, 1) = 5 = 2^3 - 3$. Se $A(3, n) = 2^{n + 3} - 3$, allora $A(3, n + 1) = A(2, A(3, n)) = 2(2^{n + 3} - 3) + 3 = 2^{n + 4} - 3$.
:::

::: solution exr:prec-ackermann-rows
1. Per induzione su $n$. $A(4, 0) = A(3, 1) = 2^4 - 3 = 13$, e $2 \uparrow\uparrow 3 = 2^{2^2} = 16$. Se $A(4, n) = 2 \uparrow\uparrow (n + 3) - 3$, allora per l'@exr:prec-row-three
$$ A(4, n + 1) = A(3, A(4, n)) = 2^{A(4, n) + 3} - 3 = 2^{2 \uparrow\uparrow (n + 3)} - 3 = 2 \uparrow\uparrow (n + 4) - 3. $$
2. $A(4, 2) = 2^{65\,536} - 3$. Poiché $65\,536 \log_{10} 2 \approx 19\,728{,}3$, la potenza $2^{65\,536}$ è circa $2{,}0 \cdot 10^{19\,728}$, e sottrarre $3$ non ne cambia il numero di cifre: $19\,729$.
:::

::: solution exr:prec-fibonacci
$g(y, z) = y$ per $y \le 1$, e $g(y, z) = \operatorname{entry}(z, 1) + \operatorname{entry}(z, 2)$ per $y \ge 2$, una definizione a casi. Allora $\overline{F}(4)$ è il codice di $(F_3, F_2, F_1, F_0) = (2, 1, 1, 0)$. La storia trasporta tutti i valori precedenti da un passo al successivo, mentre la coppia $a, b$ conserva solo gli ultimi due. Entrambe sono ricorsive primitive, ma la coppia è più economica: i suoi codici restano piccoli, mentre la storia cresce a ogni passo.
:::

::: solution exr:prec-rows-pr
1. La riga $0$ è $\operatorname{succ}$. Se la riga $A_m$ ha un termine $t_m$, allora la riga $m + 1$ è $t_{m + 1} = \operatorname{Rec}(A(m, 1), t_m \circ \operatorname{proj}^2_2)$: parte da $A(m + 1, 0) = A(m, 1)$, un numero fisso, e il suo passo è $h(n + 1) = A_m(h(n))$, che è l'@eq:prec-ackermann.
2. Ogni riga ha il proprio termine e $t_{m + 1}$ contiene $t_m$, quindi i termini crescono con $m$. Una funzione ricorsiva primitiva di due argomenti deve essere data da un unico termine, in cui $m$ è un argomento, non una parte del termine. Il @thm:prec-ackermann-not-pr mostra che nessun termine singolo basta.
:::

::: solution exr:prec-ackermann-steps
$N(1, 0) = 1 + N(0, 1) = 2$, e $N(1, n + 1) = 1 + N(1, n) + N(0, A(1, n)) = N(1, n) + 2$, quindi $N(1, n) = 2n + 2$. Poi $N(2, 0) = 1 + N(1, 1) = 5$ e
$$ N(2, n + 1) = 1 + N(2, n) + N(1, 2n + 3) = N(2, n) + 4n + 9. $$
La formula $2n^2 + 7n + 5$ dà $5$ in $n = 0$ e cresce di $2(2n + 1) + 7 = 4n + 9$ passando da $n$ a $n + 1$. I suoi valori $5, 14, 27, 44, 65, 90$ per $n \le 5$ sono quelli della tabella.
:::

::: solution exr:prec-diagonal-max
1. Per calcolare $D(x)$, trova i codici di $f_0, \dots, f_x$ come nella dimostrazione del @thm:prec-diagonal, valutale ciascuna in $x$ e prendi il valore massimo più $1$. Ogni funzione $f$ unaria ricorsiva primitiva è qualche $f_e$, e per $x \ge e$ il massimo comprende $f_e(x)$, quindi $D(x) > f(x)$.
2. Se $D = f_e$, allora $D(e) > f_e(e) = D(e)$ per la parte 1, il che è falso. Il ragionamento è diagonale, ma la sua conclusione riguarda la crescita, come nel @thm:prec-ackermann-dominates: $D$ alla fine supera ogni funzione ricorsiva primitiva, come fa $n \mapsto A(n, n)$.
:::

::: solution exr:prec-loop-depth-one
Mostriamo che ogni programma $P$ di profondità al massimo $1$ ammette una costante $c_P \ge 1$ con la seguente proprietà. Se ogni registro è al massimo $B \ge 1$ all'inizio, ogni registro è al massimo $c_P B$ alla fine. Per $R_i \leftarrow 0$ e $R_i \leftarrow R_j$, $c = 1$. Per $R_i \leftarrow R_i + 1$, $B + 1 \le 2B$, quindi $c = 2$. Per una lista di istruzioni, si moltiplicano le costanti. Per un ciclo $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$ con $Q$ di profondità $0$ e $q$ istruzioni: un passo aumenta il registro più grande di al massimo $q$, poiché solo incrementi lo aumentano e una copia non lo supera. Il ciclo esegue al massimo $B$ passi, quindi alla fine ogni registro è al massimo $B + qB$, e $c = 1 + q$.

All'inizio i registri contengono $x_1, \dots, x_k$ e zeri, tutti al massimo $B = \max x + 1$. Quindi $f(x) \le c_P (\max x + 1)$. Se un programma di profondità $1$ calcolasse $x \cdot y$, allora $n^2 \le c_P (n + 1)$ per ogni $n$, il che è falso per $n = c_P + 1$, dove $n^2 = c_P n + n > c_P n + c_P$.
:::

::: solution exr:prec-loop-while
1. Con registri nuovi $T$ e $U$, l'istruzione $R_i \leftarrow R_i \mathbin{\dot -} 1$ diventa $T \leftarrow 0;\ U \leftarrow 0;\ \mathrm{LOOP}\ R_i\ \mathrm{DO}\ T \leftarrow U;\ U \leftarrow U + 1\ \mathrm{END};\ R_i \leftarrow T$, e $\mathrm{IF}\ R_i = 0\ \mathrm{THEN}\ Q\ \mathrm{END}$ diventa $T \leftarrow 0;\ T \leftarrow T + 1;\ \mathrm{LOOP}\ R_i\ \mathrm{DO}\ T \leftarrow 0\ \mathrm{END};\ \mathrm{LOOP}\ T\ \mathrm{DO}\ Q\ \mathrm{END}$. L'ultimo ciclo esegue $Q$ una volta se $R_i = 0$ e non lo esegue mai negli altri casi. Ogni traduzione azzera prima i propri registri nuovi, così funziona anche all'interno di cicli. Sostituendo ogni nuova istruzione si ottiene un programma LOOP per la stessa funzione.
2. Si conserva lo stack dell'@alg:prec-ackermann in un registro $Z$ come codice, testina in cima. Il passo sui codici è una funzione ricorsiva primitiva $\operatorname{step}(z)$, per casi su $\operatorname{hd}(\operatorname{tl}(z)) = 0$ e $\operatorname{hd}(z) = 0$ con $\operatorname{cons}$, come nell'@exr:prec-ackermann-graph, e allo stesso modo $\operatorname{sg}(\operatorname{lh}(z) \mathbin{\dot -} 1)$. Per il @thm:prec-loop ciascuna ha un programma LOOP, che viene eseguito come sottoprocedura come nella dimostrazione lì. Il programma imposta $Z \leftarrow \operatorname{code}(R_2, R_1)$ e $F \leftarrow \operatorname{sg}(\operatorname{lh}(Z) \mathbin{\dot -} 1)$, poi esegue $\mathrm{WHILE}\ F \ne 0\ \mathrm{DO}\ Z \leftarrow \operatorname{step}(Z);\ F \leftarrow \operatorname{sg}(\operatorname{lh}(Z) \mathbin{\dot -} 1)\ \mathrm{END}$, e termina con $R_0 \leftarrow \operatorname{hd}(Z)$. Per la @prop:prec-ackermann-computable si ferma con $A(x_1, x_2)$. Il programma $R_0 \leftarrow 0;\ R_0 \leftarrow R_0 + 1;\ \mathrm{WHILE}\ R_0 \ne 0\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$ non si ferma mai. Quindi i programmi WHILE calcolano più funzioni dei programmi LOOP, e alcune delle loro esecuzioni non terminano.
:::

::: solution exr:prec-ackermann-graph
1. Un passo modifica solo l'applicazione più interna $A(a_j, b)$. Se $a_j = 0$ la sostituisce con $b + 1 = A(0, b)$. Se $a_j > 0$ e $b = 0$, la sostituisce con $A(a_j - 1, 1) = A(a_j, 0)$. Altrimenti la sostituisce con $A(a_j - 1, A(a_j, b - 1)) = A(a_j, b)$. Ciascuna è un'equazione dell'@eq:prec-ackermann, quindi il valore non cambia. Per la parte 1 della @prop:prec-ackermann-monotone ciascuna delle $j$ applicazioni aggiunge almeno $1$, quindi il valore è almeno $b + j$.
2. Il primo stack $m, n$ ha valore $A(m, n) = v$, e lo ha anche ogni stack successivo. Quindi $b + j \le v$: lo stack ha $j + 1 \le v + 1$ numeri, e $b \le v$. I numeri $a_i$ sotto la cima sono al massimo $m$, poiché un passo inserisce sotto la cima solo $m' - 1$ e $m'$, dove $m'$ era già presente. Uno stack con $j$ numeri sotto la cima può essere scelto in al massimo $(m + 1)^j (v + 1)$ modi, e $\sum_{j \le v} (m + 1)^j (v + 1) \le (v + 1)^2 (m + 1)^v$. L'esecuzione si ferma, quindi nessuno stack compare due volte: uno stack ripetuta ripeterebbe l'intera esecuzione dopo di essa. Quindi l'esecuzione richiede meno di $K(m, v)$ passi.
3. Codifica lo stack $a_1, \dots, a_j, b$ come $z = \operatorname{code}(b, a_j, \dots, a_1)$. Con $b = \operatorname{hd}(z)$, $a = \operatorname{hd}(\operatorname{tl}(z))$ e $r = \operatorname{tl}(\operatorname{tl}(z))$, sia $\operatorname{step}(z)$ uguale a $z$ se $\operatorname{lh}(z) < 2$, e altrimenti $\operatorname{cons}(b + 1, r)$ se $a = 0$, $\operatorname{cons}(1, \operatorname{cons}(a - 1, r))$ se $a > 0 = b$, $\operatorname{cons}(b - 1, \operatorname{cons}(a, \operatorname{cons}(a - 1, r)))$ se $a, b > 0$. Questa è una definizione a casi, quindi è ricorsiva primitiva, e così pure $\operatorname{run}(z, t)$, il passo applicato $t$ volte, per una ricorsione primitiva in $t$. Ora
$$ A(m, n) = v \iff \operatorname{run}\bigl(\operatorname{code}(n, m), K(m, v)\bigr) = \operatorname{code}(v). $$
Se vale il membro di sinistra, l'esecuzione termina con $v$ entro $K(m, v)$ passi per la parte 2, e poi resta ferma. Se vale il membro di destra, l'esecuzione è terminata con $v$, quindi $A(m, n) = v$. Il membro di destra è un predicato ricorsivo primitivo di $m, n, v$.
4. Una ricerca $\mu v \le b(m, n) \, [A(m, n) = v]$ richiede un limite ricorsivo primitivo $b(m, n) \ge A(m, n)$. Con un tale limite, $n \mapsto A(n, n)$ sarebbe ricorsiva primitiva, contro il @thm:prec-ackermann-not-pr. Quindi nessuna funzione ricorsiva primitiva limita $A$, e il grafo è facile mentre la funzione non lo è.
:::

::: solution exr:prec-ackermann1928
1. L'articolo definisce $\varphi(a, b, 0) = a + b$, $\varphi(a, 0, 1) = 0$, $\varphi(a, 0, 2) = 1$, $\varphi(a, 0, n) = a$ per $n \ge 3$, e $\varphi(a, b + 1, n + 1) = \varphi(a, \varphi(a, b, n + 1), n)$. Il livello $1$ aggiunge $a$ al valore precedente, partendo da $0$, quindi $\varphi(a, b, 1) = a \cdot b$. Il livello $2$ moltiplica per $a$, partendo da $1$, quindi $\varphi(a, b, 2) = a^b$. Il livello $3$ eleva $a$ al valore precedente, partendo da $a$, quindi $\varphi(a, b, 3)$ è una torre di $b + 1$ copie di $a$.
2. In sintesi, Ackermann mostra che ogni funzione costruita tramite le ricorsioni di questo capitolo è limitata da un livello fissato di $\varphi$, per induzione sulla sua definizione. La funzione $\varphi$ stessa non lo è, dato che il suo livello è un argomento. Questo è lo schema del @thm:prec-ackermann-dominates, con i livelli di $\varphi$ al posto delle righe di $A$.
:::

::: solution exr:prec-peter1935
1. Péter scrive le righe come funzioni $\varphi_m$ e parte da $\varphi_0(n) = 2n + 1$, con $\varphi_{m + 1}(0) = \varphi_m(1)$ e $\varphi_{m + 1}(n + 1) = \varphi_m(\varphi_{m + 1}(n))$ [@peter1935, p. 56]. Robinson mantiene le ultime due equazioni, scrive le righe come un'unica funzione di due argomenti e sostituisce la prima riga con $A(0, n) = n + 1$ [@robinson1948]. Con queste scelte ogni riga è l'iterata della precedente, partendo da $1$, come nell'@eq:prec-ackermann-iterate. Le righe $1$ e $2$ risultano essere $n + 2$ e $2n + 3$, e le dimostrazioni della @sec:prec-ackermann necessitano soltanto delle tre equazioni.
2. Un ragionamento diagonale richiede un elenco delle funzioni ricorsive primitive e un modo per valutare l'$e$-esima in $x$. Il @thm:prec-diagonal prende l'elenco dai codici dei termini e valuta mediante un programma con uno stack. Péter scrisse prima delle definizioni di calcolabilità del 1936, quindi non poteva appellarsi a un programma. Dovette mostrare che la sua funzione diagonale è data da equazioni di una ricorsione, di un tipo più generale della ricorsione primitiva. L'idea, cambiare l'$e$-esimo valore dell'$e$-esima funzione, è la stessa.
:::

::: solution exr:prec-compute
1. Il test `TestAckermann` confronta `AckStack` con `Ack`, le righe dell'@eq:prec-ackermann-iterate e `AckSteps` per $m \le 3$ e $n \le 6$, e `TestStackTrace` stampa i passi e le altezze per $n \le 5$. Per $m \ge 1$ l'altezza è $A(m, n)$; per $m = 0$ lo stack non cresce mai oltre i suoi primi due numeri, quindi l'altezza è $2$.
2. Senza `-short`, `TestAckermann` esegue `AckStack(4, 1, nil)`: $2\,862\,984\,010$ passi per $65\,533$, con uno stack massimo di $65\,533$ numeri. Il test ha richiesto circa un minuto su un server carico. Un passo aggiunge al massimo un numero maggiore di quelli che rimuove, cioè $n' + 1$, quindi il numero più grande sullo stack cresce al massimo di $1$ per passo. Parte da $4$ e finisce in $A(4, 2) = 2^{65\,536} - 3$, quindi l'esecuzione richiede almeno $2^{65\,536} - 7$ passi, molto più di quanti un computer possa eseguirne.
3. Il test `TestCalls` controlla $58$ chiamate per $\operatorname{mult}(3, 4) = 12$, il conteggio $2 + y(3x + 5)$ per piccoli $x$ e $y$, e $178$ chiamate per $4! = 24$.
:::

::: solution exr:prec-lean
`exists_lt_ack_of_nat_primrec` afferma: se `Nat.Primrec f` per `f : ℕ → ℕ`, allora `∃ m, ∀ n, f n < ack m n`. Questo è il @thm:prec-ackermann-dominates per $k = 1$. `Nat.Primrec` in Mathlib lavora con funzioni di un solo argomento e codifica più argomenti tramite un accoppiamento, ed è per questo che un solo argomento basta. `ack_three` afferma che `ack 3 n = 2 ^ (n + 3) - 3`, e `norm_num` riscrive con essa e conclude l'aritmetica. (`ack_three` è un lemma di `simp`, quindi anche `simp` da solo chiude l'obiettivo.)

```lean
import Mathlib

example : ack 3 2 = 29 := by
  norm_num [ack_three]

#check @exists_lt_ack_of_nat_primrec
#check @not_primrec₂_ack
```
:::
