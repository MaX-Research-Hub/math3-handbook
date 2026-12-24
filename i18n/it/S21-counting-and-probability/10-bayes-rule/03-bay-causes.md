---
title: "Diverse cause"
source: content/S21-counting-and-probability/10-bayes-rule/03-bay-causes.md
source_hash: "97b32513"
translator: agent
reviewed_by: ""
---

Nel test medico c'erano due cause per un risultato positivo: la malattia, oppure un errore del test su una persona sana. Spesso le cause sono più di due. Un telefono difettoso può provenire da una di tre fabbriche, e un'automobile può trovarsi dietro una di tre porte. Il teorema di Bayes funziona allo stesso modo per qualsiasi partizione.

## La regola per una partizione

::: theorem thm:bay-general (Teorema di Bayes per una partizione)
Sia $A_1, A_2, \dots, A_k$ una partizione dello spazio campionario con $P(A_i) > 0$ per ogni $i$, e sia $B$ un evento con $P(B) > 0$. Allora per ogni $j$,
$$ P(A_j \mid B) = \frac{P(B \mid A_j) \cdot P(A_j)}{P(B \mid A_1) \cdot P(A_1) + P(B \mid A_2) \cdot P(A_2) + \dots + P(B \mid A_k) \cdot P(A_k)}. $$
:::

::: proof
Per il @thm:cnd-swap, $P(A_j \mid B) \cdot P(B) = P(B \mid A_j) \cdot P(A_j)$. Per la formula della probabilità totale (@thm:cnd-total), $P(B)$ è la somma al denominatore. Dividiamo per $P(B)$.
:::

La regola del @thm:bay-rule è il caso $k = 2$, con la partizione $A$ e $A^{c}$. In un diagramma ad albero, ogni $A_i$ è un ramo della prima fase. Il numeratore è il cammino che passa per $A_j$ e arriva a $B$, e il denominatore è la somma di tutti i cammini che terminano in $B$. Le risposte per $j = 1, \dots, k$ hanno lo stesso denominatore, e la loro somma è 1.

::: example ex:bay-phones (Tre fabbriche)
Un negozio vende telefoni provenienti da tre fabbriche. La fabbrica 1 produce il 50% dei telefoni, la fabbrica 2 il 30% e la fabbrica 3 il 20%. La percentuale di telefoni difettosi è dell'1% per la fabbrica 1, del 2% per la fabbrica 2 e del 5% per la fabbrica 3. Un cliente riporta un telefono difettoso. Da quale fabbrica viene più probabilmente?

I cammini verso «difettoso» hanno probabilità
$$ 0.5 \cdot 0.01 = 0.005, \qquad 0.3 \cdot 0.02 = 0.006, \qquad 0.2 \cdot 0.05 = 0.010, $$
con somma $P(\text{difettoso}) = 0.021$. Quindi
$$ P(\text{fabbrica } 1 \mid \text{difettoso}) = \frac{5}{21}, \qquad P(\text{fabbrica } 2 \mid \text{difettoso}) = \frac{6}{21} = \frac{2}{7}, \qquad P(\text{fabbrica } 3 \mid \text{difettoso}) = \frac{10}{21}. $$
La fabbrica 3 produce meno telefoni, ma un telefono difettoso viene più probabilmente da lì.
:::

## Le tre porte

Un gioco televisivo ha tre porte chiuse. Un'automobile è dietro una porta, e una capra è dietro ciascuna delle altre due. Tu scegli la porta 1. Il conduttore sa dove si trova l'automobile. Apre sempre una delle altre due porte, una dietro cui c'è una capra, e sceglie a caso quando le due porte nascondono tutte e due una capra. Supponiamo che apra la porta 3. Poi ti offre di cambiare e di scegliere la porta 2. Ti conviene?

Molti dicono che le due porte chiuse siano ora equiprobabili. Il teorema di Bayes dice il contrario.

::: example ex:bay-doors (Cambiare porta)
Sia $C_i$ l'evento «l'automobile è dietro la porta $i$», con $P(C_i) = \frac{1}{3}$ per ogni $i$. Sia $H$ l'evento «il conduttore apre la porta 3». La regola del conduttore dà il diagramma ad albero della @fig:bay-doors:

- se l'automobile è dietro la porta 1, sceglie la porta 2 o la porta 3 a caso, quindi $P(H \mid C_1) = \frac{1}{2}$;
- se l'automobile è dietro la porta 2, deve aprire la porta 3, quindi $P(H \mid C_2) = 1$;
- se l'automobile è dietro la porta 3, non può aprirla, quindi $P(H \mid C_3) = 0$.

Il denominatore del @thm:bay-general è $\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + 0 \cdot \frac{1}{3} = \frac{1}{2}$. Quindi
$$ P(C_1 \mid H) = \frac{\frac{1}{6}}{\frac{1}{2}} = \frac{1}{3}, \qquad P(C_2 \mid H) = \frac{\frac{1}{3}}{\frac{1}{2}} = \frac{2}{3}. $$
Se cambi e scegli la porta 2, vinci l'automobile con probabilità $\frac{2}{3}$. Se mantieni la porta 1, vinci con probabilità $\frac{1}{3}$.
:::

::: figure fig:bay-doors {fig=s21-bay-doors width=0.8}
Il diagramma ad albero delle tre porte, dopo che hai scelto la porta 1. La prima fase mette l'automobile dietro la porta 1, 2 o 3, ciascuna con probabilità un terzo. La seconda fase è la porta che il conduttore apre. I due cammini che terminano in «il conduttore apre la porta 3» hanno probabilità un sesto e un terzo, quindi l'automobile è dietro la porta 2 con probabilità doppia rispetto alla porta 1.
:::

Un conteggio diretto dà la stessa risposta. Gioca 600 volte. L'automobile è dietro la porta 1 circa 200 volte, e il conduttore apre la porta 3 in circa 100 di queste. L'automobile è dietro la porta 2 circa 200 volte, e il conduttore apre la porta 3 in tutte queste partite. Quindi tra le circa 300 partite in cui il conduttore apre la porta 3, l'automobile è dietro la porta 2 in circa 200.

::: pitfall pit:bay-host (La regola del conduttore conta)
La risposta $\frac{2}{3}$ usa la regola del conduttore: sa dove si trova l'automobile e mostra sempre una capra. Supponi invece che il conduttore non lo sappia, apra a caso la porta 2 o la porta 3, e per caso dietro ci sia una capra. Allora $P(H \mid C_1) = \frac{1}{2}$ e $P(H \mid C_2) = \frac{1}{2}$, e quindi $P(C_1 \mid H) = P(C_2 \mid H) = \frac{1}{2}$. La stessa scena sul palco può significare cose diverse. Prima di applicare il teorema di Bayes, scrivi come è stata prodotta l'informazione.
:::

::: check chk:bay-causes
1. Nell'@ex:bay-phones, un telefono non è difettoso. Calcola la probabilità che provenga dalla fabbrica 3.
2. Tre scatole contengono monete. La scatola 1 ha due monete d'oro, la scatola 2 ha una moneta d'oro e una d'argento, e la scatola 3 ha due monete d'argento. Scegli una scatola a caso ed estrai a caso una delle sue monete. La moneta è d'oro. Calcola la probabilità che anche l'altra moneta nella scatola sia d'oro.
3. Nel gioco delle tre porte con quattro porte, scegli la porta 1 e il conduttore, che sa dov'è l'automobile, apre a caso una delle porte 2, 3 e 4 dietro cui c'è una capra. Supponiamo che apra la porta 4. Calcola $P(C_1 \mid H)$ e $P(C_2 \mid H)$.
:::
