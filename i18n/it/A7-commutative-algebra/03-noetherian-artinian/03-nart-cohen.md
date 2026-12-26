---
title: Teorema di Cohen
source: content/A7-commutative-algebra/03-noetherian-artinian/03-nart-cohen.md
source_hash: "f23ee8b7"
translator: agent
reviewed_by: ""
---

Per dimostrare che un anello è noetheriano dobbiamo trovare un numero finito di generatori per ogni ideale. Cohen dimostrò che bastano i primi [@cohen1950]. L'idea è prendere un ideale più grande possibile tra quelli cattivi, e dimostrare che deve essere primo.

::: theorem thm:nart-cohen (Teorema di Cohen)
Un anello $A$ è noetheriano esattamente quando ogni ideale primo di $A$ è finitamente generato.
:::

::: proof
Un'implicazione vale per definizione. Per l'altra, supponiamo che $A$ non sia noetheriano, quindi l'insieme $\Sigma$ degli ideali che non sono finitamente generati non è vuoto. Troviamo un primo in $\Sigma$, in due passaggi; i dettagli sono nell'@exr:nart-cohen.

Primo, $\Sigma$ ha un elemento massimale. Sia $(I_j)$ una catena in $\Sigma$ e $I = \bigcup_j I_j$. Se $I$ avesse generatori $c_1, \dots, c_m$, starebbero tutti in un solo $I_j$, e allora $I_j = I$ sarebbe finitamente generato. Quindi $I \in \Sigma$, e per il lemma di Zorn esiste un elemento massimale $P$ di $\Sigma$.

Secondo, $P$ è primo. È proprio, poiché $A = (1)$ è finitamente generato e quindi non appartiene a $\Sigma$. Supponiamo $a, b \notin P$ e $ab \in P$. L'ideale $P + (a)$ è più grande di $P$, quindi ha un numero finito di generatori, diciamo $p_1, \dots, p_n \in P$ e $a$. L'ideale $(P : a) = \{ x \in A : xa \in P \}$ contiene $P$ e $b$, quindi ha anch'esso un numero finito di generatori. Allora
$$ P = (p_1, \dots, p_n) + a \, (P : a) , $$ {#eq:nart-cohen}
e il membro di destra ha un numero finito di generatori, una contraddizione.
:::

::: lean thm:nart-cohen
:::

La @fig:nart-cohen mostra il primo passaggio in $k[x_1, x_2, \dots]$. L'ideale $J_1$ delle variabili pari non è finitamente generato, e aggiungendo le variabili dispari una alla volta si ottiene una catena crescente di tali ideali. La sua unione è $\mathfrak{m} = (x_1, x_2, \dots)$, e nemmeno questo ha un insieme finito di generatori. Qui $\mathfrak{m}$ è massimale fra tutti gli ideali propri, ed è un primo che non è finitamente generato, come prevede il teorema.

::: figure fig:nart-cohen {fig=a7-nart-cohen width=0.95}
Una catena crescente di ideali di $k[x_1, x_2, \dots]$ che non sono finitamente generati. Un punto pieno indica che la variabile appartiene all'ideale della sua riga. La riga $J_1$ contiene le variabili pari, e ogni riga aggiunge una variabile dispari. L'unione $\mathfrak{m}$ della catena contiene ogni variabile.
:::

Gli stessi due passaggi funzionano per gli ideali principali. L'unione di una catena di ideali che non sono principali non è principale, per il ragionamento di sopra con $m = 1$. Nel secondo passaggio c'è una piccola variante.

::: proposition prop:nart-principal-primes (Primi principali)
Se ogni ideale primo di $A$ è principale, allora ogni ideale di $A$ è principale.
:::

::: proof
Supponiamo il contrario e sia $P$ massimale fra gli ideali che non sono principali, per il lemma di Zorn come sopra. Allora $P \neq A$. Dimostriamo che $P$ è primo e principale, il che è una contraddizione. Supponiamo $a, b \notin P$ e $ab \in P$. L'ideale $P + (a)$ è più grande di $P$, quindi $P + (a) = (c)$. Sia $J = (P : c)$. Scriviamo $c = p + ra$ con $p \in P$; allora $bc = bp + rab \in P$, quindi $J$ contiene $P$ e $b$. Dunque $J$ è più grande di $P$ e $J = (d)$. Affermiamo che $P = cJ$. Qui $cJ \subseteq P$ per definizione di $J$. Se $x \in P \subseteq (c)$, allora $x = yc$ con $yc \in P$, quindi $y \in J$ e $x \in cJ$. Dunque $P = (cd)$ è principale, una contraddizione. Perciò $P$ è primo, e quindi principale per ipotesi, di nuovo una contraddizione.
:::

::: lean prop:nart-principal-primes
:::

Quindi un dominio d'integrità in cui ogni primo è principale è un dominio a ideali principali. In $k[x, y]$ la condizione non vale per il primo $(x, y)$. Se $(x, y) = (f)$, allora $f$ divide $x$ e $y$, quindi $f$ è invertibile, mentre $(x, y)$ è proprio.

::: check chk:nart-cohen
1. Nella dimostrazione del @thm:nart-cohen, perché $(P : a)$ contiene $P$?
2. Dimostra che l'ideale $J_1 = (x_2, x_4, x_6, \dots)$ di $k[x_1, x_2, \dots]$ non è finitamente generato.
3. Trova un primo di $\mathbb{Z}[x]$ che non è principale.
:::
