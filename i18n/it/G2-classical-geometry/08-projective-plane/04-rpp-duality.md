---
title: Dualità
source: content/G2-classical-geometry/08-projective-plane/04-rpp-duality.md
source_hash: "5cdc181a"
translator: agent
reviewed_by: ""
---

Gli assiomi P1 e P2 differiscono solo per le parole «punto» e «retta». Questa simmetria trasforma ogni teorema sui piani proiettivi in un secondo teorema.

::: definition def:rpp-dual-plane (Piano duale)
Il duale di un piano proiettivo $\Pi$ è la struttura $\Pi^*$ i cui punti sono le rette di $\Pi$ e le cui rette sono i punti di $\Pi$. Un punto $\ell$ di $\Pi^*$ appartiene a una retta $P$ di $\Pi^*$ quando il punto $P$ appartiene alla retta $\ell$ in $\Pi$.
:::

::: lean def:rpp-dual-plane
:::

::: theorem thm:rpp-duality (Principio di dualità)
Il duale di un piano proiettivo è un piano proiettivo. Quindi, se un enunciato su punti, rette e incidenza segue da P1, P2 e P3, allora anche il suo enunciato duale segue da essi. L'enunciato duale scambia le parole punto e retta, «appartiene a» e «passa per», «allineati» e «concorrenti».
:::

::: proof
In $\Pi^*$, l'assioma P1 dice che due rette distinte di $\Pi$ si incontrano in esattamente un punto, il che è P2 per $\Pi$. Allo stesso modo P2 per $\Pi^*$ è P1 per $\Pi$. Per P3 servono quattro rette di $\Pi$, a tre a tre non concorrenti. Siano $A$, $B$, $C$, $D$ i quattro punti di P3 per $\Pi$, e prendiamo le rette $AB$, $BC$, $CD$, $DA$. Tre qualsiasi di queste includono due che si incontrano in uno dei quattro punti, e la terza retta non passa per quel punto. Per esempio $AB$ e $BC$ si incontrano in $B$, e $B$ non appartiene a $CD$ né a $DA$, perché tre qualsiasi dei quattro punti non sono allineati.

Ora sia $S$ un enunciato dimostrato a partire dagli assiomi. La sua dimostrazione è valida in ogni piano proiettivo, in particolare in $\Pi^*$. Letto in $\Pi^*$ con le parole di $\Pi$, l'enunciato $S$ per $\Pi^*$ è l'enunciato duale per $\Pi$.
:::

::: lean thm:rpp-duality
:::

Questa è la **dualità proiettiva**. Chi dimostra un teorema ha dimostrato, gratis, anche il suo duale.

::: example ex:rpp-dual-statements (Enunciati duali)
1. Il duale di P3 è: esistono quattro rette, a tre a tre non concorrenti.
2. Nel @thm:rpp-counts, il punto 1 è il duale dell'enunciato «ogni retta ha $n + 1$ punti». Il punto 3 è il duale del punto 2.
3. Un quadrangolo completo è formato da quattro punti, a tre a tre non allineati, con le sei rette che li uniscono a coppie. Il suo duale è un quadrilatero completo: quattro rette, a tre a tre non concorrenti, con i sei punti in cui si incontrano a coppie.
4. Il duale di «i punti $P$, $Q$, $R$ appartengono a una retta» è «le rette $p$, $q$, $r$ passano per un punto».
:::

## Il duale di $\mathbf{P}^2(F)$

Per il piano su un campo, il duale è di nuovo il piano. Il punto $[x : y : z]$ appartiene alla retta $[a : b : c]$ quando $ax + by + cz = 0$. Questa condizione non cambia quando le due terne scambiano i ruoli. Quindi l'applicazione che manda il punto $[a : b : c]$ nella retta $[a : b : c]$, e la retta $[a : b : c]$ nel punto $[a : b : c]$, è un isomorfismo da $\mathbf{P}^2(F)^*$ a $\mathbf{P}^2(F)$. Nel linguaggio dell'algebra lineare, una retta è un sottospazio $W$ di dimensione $2$ di $F^3$. È il nucleo di un elemento non nullo dello [[dual-space|spazio duale]] di $F^3$, unico a meno di un fattore scalare. Quindi le rette di $\mathbf{P}^2(F)$ sono i punti dello spazio proiettivo dello spazio duale.

Quindi in $\mathbf{P}^2(F)$ il duale di ogni enunciato vero su punti e rette è vero, anche quando l'enunciato usa più degli assiomi. Il @cor:rpp-dual-desargues è il primo caso in cui lo usiamo.

::: example ex:rpp-dual-fano (Duale del piano di Fano)
In $\mathbf{P}^2(\mathbb{F}_2)$ la retta $[a : b : c]$ è l'insieme degli $x$ con $a \cdot x = 0$. La retta $[1 : 1 : 1]$ contiene $110$, $101$ e $011$, la circonferenza della @fig:rpp-fano. Dualmente, il punto $111$ appartiene alle tre rette $[1 : 1 : 0]$, $[1 : 0 : 1]$ e $[0 : 1 : 1]$, le tre mediane.
:::

::: check chk:rpp-duality
1. Enuncia il duale di: «due punti qualsiasi distinti appartengono a esattamente una retta».
2. Un quadrilatero completo ha $4$ rette e $6$ punti, con $3$ punti su ogni retta. Quanti punti e quante rette ha il suo duale, e quante rette passano per ciascuno dei suoi punti?
3. Quali tre punti appartengono alla retta $[1 : 0 : 1]$ di $\mathbf{P}^2(\mathbb{F}_2)$?
:::
