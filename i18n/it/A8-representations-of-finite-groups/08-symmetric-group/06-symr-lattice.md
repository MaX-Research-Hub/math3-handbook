---
title: Il reticolo di Young
source: content/A8-representations-of-finite-groups/08-symmetric-group/06-symr-lattice.md
source_hash: "7453ea6a"
translator: agent
reviewed_by: ""
---

I gradi delle tabelle finora presentate seguono uno schema che i diagrammi spiegano. Mettiamo insieme le partizioni di tutti gli $n \ge 0$, inclusa la partizione vuota $\emptyset$ per $n = 0$. Ordiniamole secondo l'inclusione dei rispettivi diagrammi. Una partizione $\lambda$ di $n$ copre una partizione $\mu$ di $n - 1$ quando il diagramma di $\lambda$ è quello di $\mu$ più una casella. Questo insieme ordinato è il **reticolo di Young**, e la @fig:symr-young-lattice lo mostra fino a $n = 5$.

::: figure fig:symr-young-lattice {fig=a8-symr-young-lattice width=0.95}
Il reticolo di Young dal diagramma vuoto fino alle sette partizioni di $5$, un livello per ogni $n$. Un arco unisce due diagrammi che differiscono per una casella. Il numero accanto a ogni diagramma è $f^\lambda$, il numero di cammini che lo raggiungono dal diagramma vuoto. È la somma dei numeri dei diagrammi di un livello inferiore che copre.
:::

Sia $f^\lambda$ il numero di cammini $\emptyset = \lambda^{(0)}, \lambda^{(1)}, \dots, \lambda^{(n)} = \lambda$ in cui ogni diagramma copre quello precedente. L'ultimo passo di un cammino aggiunge una casella che termina sia la sua riga sia la sua colonna in $\lambda$. Quindi $f^\emptyset = 1$ e
$$ f^\lambda = \sum_{\mu} f^\mu , $$
dove la somma è estesa alle $\mu$ che $\lambda$ copre. Un cammino equivale a un riempimento di $\lambda$ con $1, \dots, n$ le cui righe crescono da sinistra a destra e le cui colonne crescono dall'alto in basso. Per ottenere il riempimento scriviamo $k$ nella casella aggiunta al passo $k$. Riflettendo ogni diagramma di un cammino rispetto alla diagonale si ottiene un cammino verso $\lambda'$, quindi $f^{\lambda'} = f^\lambda$.

La ricorrenza fornisce, per $n = 4$, i numeri $f^\lambda = 1, 3, 2, 3, 1$ per $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$. Per $n = 5$ essa dà $1, 4, 5, 6, 5, 4, 1$ per $(5), (4, 1), \dots, (1^5)$. Questi sono i gradi delle tabelle di $S_4$ e $S_5$. Per $n = 6$ i gradi che l'@alg:symr-gram-schmidt determina sono di nuovo gli $f^\lambda$, per esempio $\chi^{(3, 2, 1)}(1) = f^{(3, 2, 1)} = 16$. Il Capitolo 9 dimostra che $\chi^\lambda(1) = f^\lambda$ per ogni $\lambda$, e costruisce una base di un modulo per $\chi^\lambda$ indicizzata dai cammini verso $\lambda$.

Per esempio, il cammino $\emptyset, (1), (2), (2, 1), (3, 1), (3, 2)$ aggiunge le sue caselle nella prima riga, nella prima riga, nella seconda riga, nella prima riga e nella seconda riga. Dà il riempimento con le righe $1, 2, 4$ e $3, 5$. Ogni riga e ogni colonna di questo riempimento è crescente, e ogni riempimento di questo tipo di $(3, 2)$ proviene da un cammino.

Gli archi del reticolo compaiono anche nelle tabelle. Restringiamo i caratteri di $S_4$ al sottogruppo $S_3$ delle permutazioni che fissano $4$. Le classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$ di $S_3$ sono contenute nelle classi omonime di $S_4$. Quindi $\chi^{(3, 1)} = 3, 1, -1, 0, -1$ si restringe a $3, 1, 0$, che è $\chi^{(3)} + \chi^{(2, 1)}$. Allo stesso modo, $\chi^{(2, 2)}$ si restringe a $\chi^{(2, 1)}$, e $\chi^{(2, 1, 1)}$ si restringe a $\chi^{(2, 1)} + \chi^{(1^3)}$. In ogni caso, le componenti irriducibili sono le partizioni che $\lambda$ copre, ciascuna una volta. Il Capitolo 9 dimostra questa regola per ogni $n$ nella Sezione 9.5, e la ricorrenza per $f^\lambda$ dà allora $\chi^\lambda(1) = f^\lambda$ per induzione su $n$.

Due somme sul livello $n$ del reticolo anticipano risultati futuri. Prima,
$$ \sum_\lambda (f^\lambda)^2 = n! . $$
Per $n = 5$, questa è $1 + 16 + 25 + 36 + 25 + 16 + 1 = 120$. Una volta noto che $\chi^\lambda(1) = f^\lambda$, questo è il @cor:chor-sum-squares, e il Capitolo 9 lo dimostra nella Sezione 9.5 anche a partire dal reticolo. Seconda, le somme $\sum_\lambda f^\lambda$ valgono $1, 2, 4, 10, 26$ per $n = 1, \dots, 5$. Questi sono i numeri delle permutazioni $\sigma \in S_n$ con $\sigma^2 = 1$. Per $n = 4$, ci sono l'identità, $6$ trasposizioni e $3$ prodotti di due trasposizioni disgiunte, $10$ in tutto. Il Capitolo 10 dimostra ciò nella Sezione 10.4, usando il fatto del Capitolo 9 che ogni rappresentazione irriducibile di $S_n$ si può realizzare con matrici a coefficienti razionali.

::: check chk:symr-lattice
1. Calcola $f^{(3, 2, 1)}$ dalla ricorrenza e dai numeri per $n = 5$.
2. Elenca i cinque riempimenti di $(3, 2)$ con righe e colonne crescenti.
3. Verifica $\sum_\lambda f^\lambda = 26$ per $n = 5$ contando le permutazioni di $\{1, \dots, 5\}$ con quadrato $1$.
:::
