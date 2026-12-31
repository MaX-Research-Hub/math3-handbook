---
title: Rette che incontrano quattro rette
source: content/G7-algebraic-varieties/10-grassmannians/01-grsm-opening.md
source_hash: "49634b08"
translator: agent
reviewed_by: ""
---

## Quattro rette in coordinate

Tre rette nello spazio che non si incontrano tra loro hanno molte trasversali comuni, cioè rette che incontrano tutte e tre. Quante di queste incontrano anche una quarta retta?

Calcoliamo un esempio. Scriviamo i punti di $\mathbb{P}^3$ come $[u_0 : u_1 : v_0 : v_1]$, oppure come $[u : v]$ con due vettori $u, v \in k^2$ non nulli tutti e due. Sia $A$ una matrice $2 \times 2$ su $k$. Le quattro rette sono
$$ L_1 : u = 0 , \qquad L_2 : v = 0 , \qquad L_3 : u = v , \qquad L_4 : u = Av . $$ {#eq:grsm-model}
Ognuna di queste è data da due equazioni lineari.

::: example ex:grsm-golden (Due trasversali e il rapporto aureo)
Sia $L$ una retta che incontra $L_1$, $L_2$ e $L_3$. Ha un punto $[0 : b]$ su $L_1$ e un punto $[a : 0]$ su $L_2$, con $a, b \ne 0$. Questi due punti sono distinti, quindi $L$ è formata dai punti $[sa : tb]$. Uno di questi sta su $L_3$, quindi $sa = tb$ per qualche $(s, t) \ne (0, 0)$. Quindi $a$ e $b$ sono proporzionali, e possiamo prendere $b = a$. Così
$$ L = T_a = \{ [sa : ta] : [s : t] \in \mathbb{P}^1 \} , \qquad a \in k^2 , \ a \ne 0 . $$ {#eq:grsm-transversal}
Viceversa, ogni $T_a$ incontra $L_1$, $L_2$ e $L_3$, nei punti con $s = 0$, con $t = 0$ e con $s = t$.

La retta $T_a$ incontra $L_4$ esattamente quando $sa = tAa$ per qualche $(s, t) \ne (0, 0)$. Per $t = 0$ si ottiene anche $s = 0$, quindi $t \ne 0$. La condizione dice allora che $a$ è un [[eigenvector|autovettore]] di $A$, con autovalore $s/t$. Quindi le trasversali delle quattro rette corrispondono alle rette di autovettori di $A$.

Prendi
$$ A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} . $$
Il suo polinomio caratteristico è $x^2 - x - 1$. Su $\mathbb{R}$ ha le due radici $\varphi = (1 + \sqrt 5)/2$, il rapporto aureo, e $1 - \varphi = -1/\varphi$. Gli autovettori sono $(\varphi, 1)$ e $(1 - \varphi, 1)$. Quindi esattamente due rette incontrano le quattro rette (@fig:grsm-opening), e le loro coordinate richiedono $\sqrt 5$, benché le equazioni delle quattro rette abbiano solo coefficienti $0$, $1$ e $-1$.
:::

Altre matrici danno altre risposte. Per
$$ A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} $$
il polinomio caratteristico è $x^2 + 1$. Su $\mathbb{R}$ non esiste nessuna trasversale. Su $\mathbb{C}$ ce ne sono due, con autovalori $i$ e $-i$. Quindi un disegno nello spazio reale può non mostrare nessuna retta dove ce ne sono due. Per una matrice scalare $A$ ogni vettore non nullo è un autovettore, e ci sono infinite trasversali.

## Uno spazio di rette

Perché il numero dovrebbe essere finito, e perché due? Una retta nello spazio ha quattro parametri: in generale è data dai punti in cui incontra due piani fissi, e ognuno di questi ha due coordinate. Incontrare una retta data è una condizione. Quindi quattro condizioni dovrebbero lasciare un numero finito di rette. Questo è solo un sospetto, e può fallire, come mostrano le matrici scalari.

Per farne una dimostrazione abbiamo bisogno di una varietà i cui punti siano le rette di $\mathbb{P}^3$. Questa è la grassmanniana delle due sezioni successive, un'ipersuperficie di grado $2$ in $\mathbb{P}^5$. Incontrare una retta data è un'equazione lineare su questa ipersuperficie. Quattro equazioni lineari in $\mathbb{P}^5$ lasciano in generale una retta, e una retta incontra di solito un'ipersuperficie di grado $2$ in due punti. La @sec:grsm-four-lines ne fa un teorema.

::: check chk:grsm-opening
1. Sia $A$ la matrice diagonale con elementi $2$ e $3$, e sia $\operatorname{char} k = 0$. Trova le due trasversali delle rette dell'@eq:grsm-model e i punti in cui incontrano $L_4$.
2. Per quali $A$ le rette $L_3$ e $L_4$ si incontrano? Per quali $A$ si incontrano $L_1$ e $L_4$?
3. Sia $\operatorname{char} k = 5$ e sia $A$ la matrice dell'@ex:grsm-golden. Quante rette incontrano tutte e quattro le rette?
:::
