---
title: Il metodo delle priorità
source: content/F5-computability/11-turing-degrees/06-tdeg-friedberg-muchnik.md
source_hash: "2d8cbbe1"
translator: agent
reviewed_by: ""
---

Gli insiemi di Kleene e Post hanno bisogno di $\emptyset'$ a ogni passo. Per rendere $A$ e $B$ r.e., la costruzione deve decidere a ogni fase in base a quanto ha calcolato fino a quel momento, e un numero inserito non può più essere tolto. Friedberg [@friedberg1957] e Muchnik [@muchnik1956] hanno trovato, indipendentemente, come farlo.

::: theorem thm:tdeg-friedberg-muchnik (Friedberg e Muchnik) {lean="none: the proof uses the priority method, and it is long"}
Esistono insiemi r.e. $A$ e $B$ tali che $A \not\le_T B$ e $B \not\le_T A$. Quindi $\mathbf{0} < \deg(A) < \mathbf{0}'$, e questo risponde al problema di Post.
:::

::: definition def:tdeg-requirement (Requisiti e priorità) {lean="none: this library has no constructions by the priority method yet"}
I *requisiti* sono $R_{2e}$: $\chi_A \ne \varphi^B_e$, e $R_{2e + 1}$: $\chi_B \ne \varphi^A_e$, per $e \in \mathbb{N}$. $R_i$ ha *priorità più alta* di $R_j$ se $i < j$. Nella costruzione seguente, $R_i$ mantiene un *testimone* $x_i$, un numero sul quale cerca di rendere $\chi \ne \varphi$. Quando $R_i$ agisce, registra la *restrizione* $r_i$, l'uso della propria esecuzione. Un requisito è *inizializzato* quando perde il suo testimone. È *danneggiato* quando viene inizializzato dopo aver agito.
:::

Un **metodo delle priorità** è una costruzione che risolve i conflitti tra requisiti mediante un ordine di priorità. La @fig:tdeg-requirements elenca i primi requisiti.

::: figure fig:tdeg-requirements {fig=f5-tdeg-requirements width=0.95}
I primi otto requisiti, in ordine di priorità da sinistra a destra. Ognuno legge un insieme come oracolo e può inserire il proprio testimone nell'altro. $R_i$ può danneggiare solo i requisiti alla sua destra.
:::

Sia $\varphi^{Y}_e(x)[s]$ l'esecuzione del programma con oracolo $e$ su $x$ per al massimo $s$ passi, con oracolo $Y$. Per $i = 2e$ pari l'insieme *proprio* di $R_i$ è $A$ e il suo insieme oracolo è $B$; per $i = 2e + 1$ dispari sono $B$ e $A$. Un numero è *nuovo* in una fase se è almeno $1$ e maggiore di ogni numero usato finora: ogni testimone, ogni elemento di $A$ o $B$, e ogni restrizione.

::: algorithm alg:tdeg-friedberg-muchnik (Costruzione di Friedberg-Muchnik)
All'inizio $A_0 = B_0 = \emptyset$, e nessun requisito ha un testimone. Nella fase $s = 1, 2, \dots$:

1. Ogni $R_i$ con $i < s$ e senza testimone riceve un testimone nuovo.
2. $R_i$ *richiede attenzione* se $i < s$, $R_i$ non ha agito da quando ha ricevuto il suo testimone $x_i$, e $\varphi^{Y}_e(x_i)[s]$ termina con uscita $0$, dove $e = \lfloor i / 2 \rfloor$ e $Y$ è l'insieme oracolo di $R_i$ in questa fase.
3. Se qualche $R_i$ richiede attenzione, sia $i$ il più piccolo indice di questo tipo. Inserisci $x_i$ nell'insieme proprio di $R_i$, sia $r_i$ l'uso dell'esecuzione, e inizializza ogni $R_j$ con $j > i$.

$A$ è l'unione degli $A_s$, e $B$ l'unione dei $B_s$.
:::

```go file=examples/F5/priority/priority.go region=act
own, oracle := sets[i%2], sets[1-i%2]
r := hier.Run(opp[i/2], func(y int) bool { return oracle[y] }, s, wit[i])
if !r.Halted || r.Out != 0 {
    continue // R_i does not require attention
}
own[wit[i]] = true // now χ(x) = 1 ≠ 0 = φ(x) for x = wit[i]
ev := Event{Stage: s, Req: i, X: wit[i], Use: Use(r)}
fresh = max(fresh, ev.Use) // later witnesses lie above the use
// initialize the lower requirements
for j := i + 1; j < n; j++ {
    if run.Acted[j] {
        ev.Injured = append(ev.Injured, j) // R_j is injured
    }
    wit[j], run.Acted[j] = 0, false
}
```

Un'azione di $R_i$ conserva il calcolo $\varphi^Y_e(x_i) = 0$: tutti i testimoni successivi dei requisiti inferiori sono nuovi, quindi sono maggiori di $r_i$, e solo un requisito di priorità più alta può inserire un numero minore di $r_i$ in $Y$. Un numero che entra in $A$ o $B$ vi resta, anche quando il suo requisito viene danneggiato. Una costruzione con priorità in cui ogni requisito è danneggiato solo un numero finito di volte si dice a **danneggiamento finito**, e il risultato seguente mostra che questa lo è.

::: proposition prop:tdeg-finite-injury (Danneggiamento finito) {lean="none: this library has no constructions by the priority method yet"}
Per ogni $i$, $R_i$ agisce solo in un numero finito di fasi, è inizializzato solo in un numero finito di fasi, ed è soddisfatto.
:::

::: proof
Per induzione su $i$ mostriamo che per ogni $i$: $R_i$ agisce solo in un numero finito di fasi. Sia $i \ge 0$ e supponiamo che la tesi valga per ogni $j < i$; per $i = 0$ non esiste alcun tale $j$. Consideriamo una fase $s_0 > i$ dopo la quale nessun $R_j$ con $j < i$ agisce. $R_i$ viene inizializzato solo quando qualche $R_j$ con $j < i$ agisce, quindi non viene più inizializzato dopo $s_0$. Quindi conserva un testimone $x$ dalla fase $s_0 + 1$ in poi, agisce al massimo un'altra volta e agisce un numero finito di volte. Anche il suo numero di inizializzazioni è finito.

Ora sia $i = 2e$, con testimone finale $x$; il caso dispari è identico. Poiché $x$ è finale, nessun $R_j$ con $j < i$ agisce dopo che $R_i$ ha ricevuto $x$. Ogni numero è il testimone di un solo requisito, poiché i testimoni sono nuovi.

*Caso 1: $R_i$ agisce con $x$*, nella fase $s_1$, con uso $r$. Allora $x \in A$, e $\varphi^{B_{s_1}}_e(x) = 0$. Dopo $s_1$, i numeri inseriti in $B$ sono testimoni di requisiti $R_j$ con $j > i$, scelti dopo $s_1$, quindi sono nuovi e maggiori di $r$. Quindi $B$ e $B_{s_1}$ coincidono sotto $r$, e $\varphi^B_e(x) = 0 \ne 1 = \chi_A(x)$ per la @prop:ahier-use.

*Caso 2: $R_i$ non agisce mai con $x$.* Allora $x \notin A$, quindi $\chi_A(x) = 0$. Supponiamo che $\varphi^B_e(x) = 0$. La sua esecuzione pone un numero finito di domande, e $B_s$ coincide con $B$ su di esse per ogni $s$ abbastanza grande. Quindi per ogni $s$ abbastanza grande, $\varphi^{B_s}_e(x)[s]$ termina con uscita $0$, e $R_i$ richiede attenzione. Per $s$ abbastanza grande nessun $R_j$ con $j < i$ richiede attenzione. Altrimenti il requisito più piccolo che richiede attenzione, l'unico che agisce nella fase $s$, sarebbe qualche $R_k$ con $k < i$. Quindi $R_i$ agisce con $x$, una contraddizione. Perciò $\varphi^B_e(x)$ è indefinito oppure diverso da $0$, e in entrambi i casi $\varphi^B_e(x) \ne \chi_A(x)$.
:::

::: proof (del @thm:tdeg-friedberg-muchnik)
Ogni fase è un calcolo finito, poiché tutte le esecuzioni si fermano dopo $s$ passi. Quindi $A$ e $B$ sono r.e. Per la @prop:tdeg-finite-injury ogni requisito è soddisfatto, quindi $\chi_A \ne \varphi^B_e$ e $\chi_B \ne \varphi^A_e$ per ogni $e$. Quindi $A \not\le_T B$ e $B \not\le_T A$. Se $A$ fosse decidibile, allora $A \le_T B$. Se $K \le_T A$, allora $B \le_T K \le_T A$, poiché $B$ è r.e. Entrambi sono falsi, quindi $\mathbf{0} < \deg(A) < \mathbf{0}'$.
:::

## Un'esecuzione

`FriedbergMuchnik` esegue la costruzione con i quattro programmi di `Opponents` al posto di $\varphi_0, \dots, \varphi_3$, quindi con i requisiti $R_0, \dots, R_7$. La @fig:tdeg-run mostra $12$ fasi, e la @fig:tdeg-injury mostra la vita di ogni testimone.

- Fasi $1$ e $2$: $R_0$ riceve il testimone $1$ e $R_1$ riceve $2$, i numeri nuovi più piccoli, poiché i numeri nuovi sono almeno $1$. `Wait` non trova alcun elemento dell'oracolo vuoto e non termina.
- Fasi $3$ e $4$: `Zero` termina subito, quindi $R_2$ inserisce il suo testimone $3$ in $A$ e $R_3$ inserisce $4$ in $B$, con uso $0$.
- Fase $5$: `Wait` su $2$ con l'oracolo $A = \{ 3 \}$ interroga $2$ e $3$ e termina. $R_1$ inserisce $2$ in $B$ con restrizione $4$, e danneggia $R_2$ e $R_3$. I numeri $3$ e $4$ restano in $A$ e $B$.
- Fase $6$: `Wait` su $1$ con $B = \{ 2, 4 \}$ termina con uso $3$. $R_0$ inserisce $1$ in $A$, sotto la restrizione $4$, e danneggia $R_1$.
- Fasi da $7$ a $10$: $R_2$ agisce con il testimone $11$, $R_1$ con $10$ e uso $12$, il che danneggia di nuovo $R_2$, poi $R_2$ con $21$ e $R_3$ con $27$.

`NextIn` restituisce un numero $y \ge x \ge 1$, mai $0$, quindi $R_4$ e $R_5$ non agiscono mai. Sono soddisfatti con il testimone fuori dall'insieme. `Loop` non termina mai, quindi nemmeno $R_6$ e $R_7$ agiscono mai. Alla fine $A = \{ 1, 3, 11, 21 \}$ e $B = \{ 2, 4, 10, 27 \}$. $R_1$ è danneggiato una volta, $R_2$ due volte e $R_3$ una volta.

::: figure fig:tdeg-run {fig=f5-tdeg-run width=1.0}
L'esecuzione di `FriedbergMuchnik` contro `Opponents` per $12$ fasi. Ogni riga è una fase con un'azione: il requisito che agisce, il numero che inserisce in $A$ o $B$, e l'uso della sua esecuzione. L'ultima colonna elenca i requisiti che vengono danneggiati.
:::

::: figure fig:tdeg-injury {fig=f5-tdeg-injury width=1.0}
La stessa esecuzione come linea del tempo, con una riga per ciascuno dei requisiti $R_0, \dots, R_3$. Una barra mostra per quanto tempo un testimone è mantenuto, un punto segna un'azione, e una croce segna un danneggiamento. Il testimone che $R_2$ mantiene alla fine è il suo quarto.
:::

::: check chk:tdeg-friedberg-muchnik
1. Nella fase $6$ l'esecuzione di `Wait` su $2$ dà ancora $0$ con il nuovo $A = \{ 1, 3 \}$. Perché $R_1$ viene inizializzato comunque?
2. Perché il testimone di $R_i$ deve essere nuovo, e non un qualsiasi numero fuori da $A$?
3. Quale requisito non è mai danneggiato?
:::
