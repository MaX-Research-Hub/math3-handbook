---
title: Che cosa la diagonalizzazione non può fare
source: content/F5-computability/14-time/06-pnp-relativize.md
source_hash: "3dd5f780"
translator: agent
reviewed_by: ""
---

Il ragionamento diagonale ha separato gli insiemi decidibili dagli insiemi r.e., e P da $\mathrm{BH}_2$, ma non può separare P da NP.

Una *macchina con oracolo* è una macchina di Turing con un secondo nastro, il nastro di interrogazione, e tre stati in più $q_?$, $q_{\mathrm{yes}}$ e $q_{\mathrm{no}}$. Un'esecuzione ha un oracolo $A \subseteq \{ 0, 1 \}^*$. Da $q_?$ la macchina passa in un passo a $q_{\mathrm{yes}}$ se la parola sul nastro di interrogazione appartiene ad $A$, e a $q_{\mathrm{no}}$ se non vi appartiene. Questa è la macchina con oracolo della @def:ahier-oracle con un nastro di interrogazione al posto di $\mathrm{ask}$. $\mathrm{P}^A$ e $\mathrm{NP}^A$ sono P e NP per le macchine con oracolo $A$.

::: theorem thm:pnp-baker-gill-solovay (Baker, Gill e Solovay, enunciato) {lean="none: the book states this result without a proof"}
Esistono insiemi $A$ e $B$ tali che $\mathrm{P}^A = \mathrm{NP}^A$ e $\mathrm{P}^B \ne \mathrm{NP}^B$ [@baker1975].
:::

Descriviamo gli oracoli (@fig:pnp-oracles). Per $A$ prendiamo $\mathrm{BH}_2$. Una macchina che decide un insieme può fermarsi invece di rispondere $1$ e girare per sempre invece di rispondere $0$. Poiché $\mathrm{bin}(2^{n^k})$ ha $n^k + 1$ cifre, una singola interrogazione risolve un'esecuzione di $2^{n^k}$ passi, quindi $\mathrm{P}^A$ contiene ogni insieme deciso in tempo $2^{n^k}$. Un verificatore con l'oracolo $A$ effettua un numero polinomiale di interrogazioni, ciascuna risposta in tempo esponenziale, e provare tutti i certificati richiede anch'esso tempo esponenziale. Quindi $\mathrm{NP}^A \subseteq \mathrm{P}^A$.

Per $B$ sia $L_B = \{ 1^n : B \text{ contiene una parola di lunghezza } n \}$, che appartiene a $\mathrm{NP}^B$ con una singola interrogazione. $B$ si costruisce per fasi contro le macchine con oracolo $M_i$ con orologio $n^i$. Nella fase $i$ scegliamo $n$ maggiore di ogni parola interrogata fino a quel momento, con $n^i < 2^n$, ed eseguiamo $M_i$ su $1^n$. Se risponde $1$, non mettiamo in $B$ nessuna parola di lunghezza $n$. Se risponde $0$, mettiamo in $B$ una parola di lunghezza $n$ che non ha interrogato. In entrambi i casi $M_i$ sbaglia su $1^n$, quindi $L_B \notin \mathrm{P}^B$ (@exr:pnp-baker1975).

::: figure fig:pnp-oracles {fig=f5-pnp-oracles width=1.0}
Una macchina con oracolo con i due oracoli del @thm:pnp-baker-gill-solovay. Con $A = \mathrm{BH}_2$ una singola interrogazione risolve un'esecuzione esponenziale, e $\mathrm{P}^A = \mathrm{NP}^A$. Con $B$, il testimone per $1^n \in L_B$ è nascosto tra $2^n$ parole, e $\mathrm{P}^B \ne \mathrm{NP}^B$.
:::

Una dimostrazione *relativizza* se resta corretta quando tutte le macchine che vi compaiono ricevono lo stesso oracolo. La simulazione e la diagonalizzazione relativizzano, poiché la macchina universale inoltra le interrogazioni. Una dimostrazione di $\mathrm{P} \ne \mathrm{NP}$ dimostrerebbe $\mathrm{P}^A \ne \mathrm{NP}^A$, e una di $\mathrm{P} = \mathrm{NP}$ dimostrerebbe $\mathrm{P}^B = \mathrm{NP}^B$. Quindi la simulazione e la diagonalizzazione non possono decidere P contro NP.

::: check chk:pnp-relativize
1. Perché $\mathrm{P}^{\mathrm{BH}_2}$ contiene $\mathrm{BH}_2$, mentre P non lo contiene?
2. Nella costruzione di $B$, perché $n$ deve essere maggiore di ogni parola interrogata nelle fasi precedenti?
:::
