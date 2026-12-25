---
title: Quale sacchetto è meglio?
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/03-chc-compare.md
source_hash: "5e9656f5"
translator: agent
reviewed_by: ""
---

Kim e Ben giocano a un gioco nuovo. Si pesca un gettone da un sacchetto senza guardare, e si vince se è rosso. La @fig:chc-bags mostra due sacchetti. Con quale sacchetto è più facile vincere?

::: figure fig:chc-bags {fig=s8-chc-bags width=0.8}
Due sacchetti di gettoni. (a) Il sacchetto A ha 2 gettoni rossi e 3 gettoni blu. (b) Il sacchetto B ha 3 gettoni rossi e 7 gettoni blu.
:::

Ben sceglie il sacchetto B, perché ha più gettoni rossi. Ma il sacchetto B ha anche molti più gettoni blu. Ogni gettone è un modo, e tutti i modi sono ugualmente probabili. Nel sacchetto A la probabilità del rosso è 2 su 5, e nel sacchetto B è 3 su 10.

Per confrontare $\frac{2}{5}$ e $\frac{3}{10}$, scrivi le due frazioni con lo stesso numero sotto, come nella @sec:common-denominator: $\frac{2}{5} = \frac{4}{10}$. Ora $\frac{4}{10}$ è più di $\frac{3}{10}$, quindi con il sacchetto A è più facile vincere.

::: pitfall pit:chc-more-red (Più rossi non è sempre meglio)
Il numero di gettoni rossi non ti dice la probabilità. Ti serve anche il numero di tutti i gettoni. Un sacchetto con dentro solo 1 gettone rosso dà una vittoria certa. Un sacchetto con 50 gettoni rossi e 50 gettoni blu dà solo una vittoria alla pari.
:::

::: example ex:chc-not-red (La probabilità che non accada)
Nel sacchetto A, qual è la probabilità di pescare un gettone non rosso? I gettoni che non sono rossi sono i 3 blu, quindi la probabilità è 3 su 5. La probabilità del rosso, 2 su 5, e quella del non rosso, 3 su 5, insieme fanno 5 su 5, che è 1. O una cosa succede o non succede, quindi le due probabilità insieme fanno sempre 1.
:::

::: check chk:chc-compare
1. Il sacchetto C ha 1 gettone rosso e 3 gettoni blu. Il sacchetto D ha 2 gettoni rossi e 4 gettoni blu. Quale sacchetto dà al rosso la probabilità più alta?
2. La probabilità di pioggia domani è $\frac{3}{10}$. Qual è la probabilità che non piova?
3. Quanti gettoni blu devi aggiungere a un sacchetto con 4 gettoni rossi perché il rosso sia alla pari?
:::
