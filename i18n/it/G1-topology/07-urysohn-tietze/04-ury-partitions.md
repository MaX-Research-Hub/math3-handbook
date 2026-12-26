---
title: Partizioni di unità
source: content/G1-topology/07-urysohn-tietze/04-ury-partitions.md
source_hash: "52da4f96"
translator: agent
reviewed_by: ""
---

Molte costruzioni sono facili su un insieme aperto piccolo e difficili su tutto lo spazio. Una partizione dell'unità incolla i pezzi locali: scrive la funzione costante $1$ come somma di funzioni, ognuna nulla fuori da un insieme di un ricoprimento dato.

::: definition def:ury-support (Supporto)
Il **supporto** di una funzione $f \colon X \to \mathbb{R}$ è l'insieme chiuso
$$ \operatorname{supp} f = \overline{\{ x \in X : f(x) \ne 0 \}} . $$
:::

::: lean def:ury-support
:::

Il supporto è la chiusura, quindi può essere più grande dell'insieme dove $f \ne 0$. Per $f(x) = x$ su $\mathbb{R}$ il supporto è $\mathbb{R}$, anche se $f(0) = 0$. Una funzione è nulla sull'insieme aperto $X \setminus \operatorname{supp} f$.

::: definition def:ury-partition-of-unity (Partizione dell'unità)
Una **partizione dell'unità** su uno spazio $X$ è una famiglia finita di funzioni continue $\varphi_1, \dots, \varphi_n \colon X \to [0, 1]$ con
$$ \varphi_1(x) + \dots + \varphi_n(x) = 1 \qquad \text{per ogni } x \in X . $$
È **subordinata** a un ricoprimento aperto $U_1, \dots, U_n$ di $X$ quando $\operatorname{supp} \varphi_i \subseteq U_i$ per ogni $i$.
:::

::: lean def:ury-partition-of-unity
:::

Si usano anche famiglie infinite: serve una condizione di finitezza locale, e le incontrerai nel Capitolo 10. Qui ci limitiamo ai ricoprimenti finiti. Il primo passo restringe un ricoprimento.

::: lemma lem:ury-shrinking (Lemma di restringimento)
Siano $U_1, \dots, U_n$ un ricoprimento aperto di uno spazio normale $X$. Esiste allora un ricoprimento aperto $V_1, \dots, V_n$ di $X$ con $\overline{V_i} \subseteq U_i$ per ogni $i$.
:::

::: proof
Sostituiamo gli insiemi uno alla volta. Supponi che $V_1, \dots, V_{k-1}$ siano scelti, con $\overline{V_i} \subseteq U_i$, tali che gli insiemi $V_1, \dots, V_{k-1}, U_k, \dots, U_n$ ricoprano $X$. L'insieme
$$ C = X \setminus (V_1 \cup \dots \cup V_{k-1} \cup U_{k+1} \cup \dots \cup U_n) $$
è chiuso, e $C \subseteq U_k$ poiché gli insiemi ricoprono $X$. Per la parte 2 della @prop:sax-regular-nbhd esiste un aperto $V_k$ con $C \subseteq V_k \subseteq \overline{V_k} \subseteq U_k$. Allora $V_1, \dots, V_k, U_{k+1}, \dots, U_n$ ricoprono $X$: un punto esterno agli altri insiemi appartiene a $C$, quindi appartiene a $V_k$. Dopo $n$ passi il ricoprimento è $V_1, \dots, V_n$.
:::

::: lean lem:ury-shrinking
:::

::: theorem thm:ury-partition (Esistenza delle partizioni dell'unità)
Siano $U_1, \dots, U_n$ un ricoprimento aperto di uno spazio normale $X$. Esiste allora una partizione dell'unità su $X$ subordinata a questo ricoprimento.
:::

::: proof
Usa due volte il @lem:ury-shrinking per trovare ricoprimenti aperti $(V_i)$ e $(W_i)$ con $\overline{W_i} \subseteq V_i$ e $\overline{V_i} \subseteq U_i$. Gli insiemi chiusi $\overline{W_i}$ e $X \setminus V_i$ sono disgiunti, quindi il @thm:ury-urysohn dà una funzione continua $\psi_i \colon X \to [0, 1]$ con $\psi_i = 1$ su $\overline{W_i}$ e $\psi_i = 0$ su $X \setminus V_i$. Allora $\{ \psi_i \ne 0 \} \subseteq V_i$, quindi $\operatorname{supp} \psi_i \subseteq \overline{V_i} \subseteq U_i$. Ogni punto appartiene a qualche $W_i$, quindi $\psi = \psi_1 + \dots + \psi_n \ge 1$ su $X$. Le funzioni $\varphi_i = \psi_i / \psi$ sono continue, assumono valori in $[0, 1]$ e hanno somma $1$, e $\varphi_i$ ha lo stesso supporto di $\psi_i$.
:::

::: lean thm:ury-partition
:::

La dimostrazione usa tre ricoprimenti, uno dentro l'altro: le funzioni $\psi_i$ valgono $1$ su $\overline{W_i}$, si annullano fuori da $V_i$, e i loro supporti restano dentro $U_i$. La @fig:ury-partition mostra le funzioni per un ricoprimento di un intervallo.

::: figure fig:ury-partition {fig=g1-ury-partition width=0.95}
Una partizione dell'unità su $[0, 4]$ per il ricoprimento formato da quattro intervalli aperti $U_i$, disegnata sotto l'asse. (a) Le funzioni $\psi_i$, ognuna con supporto contenuto in $U_i$. (b) I quozienti $\varphi_i = \psi_i / (\psi_1 + \dots + \psi_4)$, che hanno somma $1$ in ogni punto.
:::

## Varietà

L'uso principale delle partizioni dell'unità è sulle varietà, gli spazi che assomigliano a $\mathbb{R}^n$ vicino a ogni punto.

::: definition def:ury-manifold (Varietà topologica)
Una **varietà topologica** di dimensione $n$ è uno spazio di Hausdorff con base numerabile in cui ogni punto ha un intorno aperto $U$ con un omeomorfismo $h \colon U \to h(U)$ su un insieme aperto di $\mathbb{R}^n$. La coppia $(U, h)$ è una carta.
:::

::: lean def:ury-manifold
:::

Un insieme aperto di $\mathbb{R}^n$ è una varietà con una carta. La sfera $S^n$ è una varietà di dimensione $n$: le due proiezioni stereografiche, dal polo nord e dal polo sud, sono carte che la ricoprono. Il toro è una varietà di dimensione $2$. Le altre due condizioni non sono automatiche. La retta con due origini, quoziente di due copie di $\mathbb{R}$ incollate nei punti $x \ne 0$, ha carte vicino a ogni punto ma non è di Hausdorff. Un insieme non numerabile con la topologia discreta ha carte di dimensione $0$ ma non ha base numerabile.

Una varietà è definita con le carte, e può non essere data dentro uno spazio $\mathbb{R}^N$. Per una varietà compatta, una partizione dell'unità la colloca in qualche $\mathbb{R}^N$.

::: theorem thm:ury-manifold-embedding (Varietà compatte nello spazio euclideo)
Sia $X$ una varietà compatta di dimensione $n$. Esiste allora un'immersione di $X$ in $\mathbb{R}^N$ per qualche $N$.
:::

Ecco l'applicazione; l'@exr:ury-manifold-proof chiede i dettagli. Un numero finito di carte $(U_1, h_1), \dots, (U_k, h_k)$ ricopre $X$. Lo spazio $X$ è normale per il @thm:sax-compact-normal, quindi il @thm:ury-partition dà una partizione dell'unità $(\varphi_i)$ subordinata a $(U_i)$. La funzione $\varphi_i h_i$, posta uguale a $0$ fuori da $U_i$, è continua su $X$, e
$$ F = (\varphi_1, \dots, \varphi_k, \varphi_1 h_1, \dots, \varphi_k h_k) \colon X \to \mathbb{R}^{k(n+1)} $$
è l'immersione. In ogni punto qualche $\varphi_i$ è positiva, e lì la carta $h_i$ si può leggere da $F$. La @fig:ury-circle-chart mostra l'applicazione per la circonferenza con due carte.

::: figure fig:ury-circle-chart {fig=g1-ury-circle-chart width=0.95}
La circonferenza con due carte. (a) Gli archi $U_1$ e $U_2$, ognuno omeomorfo a un intervallo aperto. (b) La partizione dell'unità $\varphi_1$, $\varphi_2$ come funzioni dell'angolo $t$. (c) L'immagine della circonferenza tramite $(\varphi_1 h_1, \varphi_2 h_2, \varphi_1)$ in $\mathbb{R}^3$. Poiché $\varphi_2 = 1 - \varphi_1$, qui bastano tre delle quattro coordinate di $F$. L'immagine è una curva chiusa che non incontra se stessa.
:::

::: check chk:ury-partitions
1. Determina il supporto della funzione uguale a $\sin x$ su $[0, \pi]$ e a $0$ altrove su $\mathbb{R}$.
2. Nella dimostrazione del @thm:ury-partition, perché è $\psi \ge 1$ in ogni punto?
3. Perché la retta con due origini è localmente omeomorfa a $\mathbb{R}$?
:::
