---
title: "Sistemi di componenti"
source: content/S21-counting-and-probability/09-independent-events/04-idp-systems.md
source_hash: "5c4c0d04"
translator: agent
reviewed_by: ""
---

Una macchina è fatta di componenti, e ogni componente può guastarsi. Gli ingegneri si chiedono: se sappiamo quanto è affidabile ogni componente, quanto è affidabile la macchina? Quando i componenti si guastano in modo indipendente, la regola del prodotto risponde alla domanda. Questa sezione tratta i due modi più semplici di collegare componenti.

## Serie e parallelo

In un sistema in serie i componenti formano una catena, e il sistema funziona solo quando ogni componente funziona. In un sistema in parallelo i componenti sono uno la riserva dell'altro, e il sistema funziona quando almeno un componente funziona.

La @fig:idp-systems mostra i due modi. Una fila di lampadine in cui una sola lampadina rotta interrompe il circuito è in serie. I due motori di un aereo che può volare con un solo motore sono in parallelo.

::: figure fig:idp-systems {fig=s21-idp-systems width=0.9}
A sinistra: tre componenti in serie. Un segnale passa da sinistra a destra solo quando tutti e tre i componenti funzionano. A destra: tre componenti in parallelo. Un segnale passa quando almeno un componente funziona.
:::

::: theorem thm:idp-systems (Serie e parallelo)
Supponiamo che i componenti di un sistema funzionino in modo indipendente, e che il componente $i$ funzioni con probabilità $p_i$, per $i = 1, \ldots, n$.

1. Un sistema in serie funziona con probabilità $p_1 p_2 \cdots p_n$.
2. Un sistema in parallelo funziona con probabilità $1 - (1 - p_1)(1 - p_2) \cdots (1 - p_n)$.
:::

::: proof
1. Il sistema in serie funziona esattamente quando tutti i componenti funzionano. Per l'indipendenza, questo ha probabilità $p_1 p_2 \cdots p_n$.
2. Il sistema in parallelo si guasta esattamente quando si guastano tutti i componenti. Anche i guasti sono indipendenti (@thm:idp-complement per due componenti, @exr:idp-mutual-n per $n$ componenti), quindi si guastano tutti con probabilità $(1 - p_1) \cdots (1 - p_n)$. Prendiamo il complementare.
:::

Un sistema in serie è più debole del suo componente più debole, e un sistema in parallelo è più forte del suo componente più forte.

::: example ex:idp-chain (Una lunga catena)
Una macchina ha 10 componenti in serie, e ognuno funziona con probabilità 0.99. La macchina funziona con probabilità $0.99^{10} \approx 0.904$. Circa una macchina su dieci si guasta, benché ogni componente si guasti solo una volta su cento. Con 100 componenti di questo tipo la macchina funziona con probabilità $0.99^{100} \approx 0.366$.
:::

::: example ex:idp-pumps (Una pompa di riserva)
Una pompa funziona con probabilità 0.9. Una seconda pompa in parallelo dà
$$ 1 - 0.1 \cdot 0.1 = 0.99. $$
La probabilità di guasto scende da 0.1 a 0.01. Una terza pompa dà $1 - 0.001 = 0.999$. Ogni componente di riserva divide la probabilità di guasto per 10.
:::

## Sistemi misti

Sistemi più grandi collegano blocchi in serie e in parallelo. Trova prima la probabilità di ogni blocco, poi collega i blocchi.

::: example ex:idp-mixed (Una pompa e due valvole)
L'acqua scorre attraverso una pompa, che funziona con probabilità 0.9, e poi attraverso due valvole in parallelo, ognuna delle quali funziona con probabilità 0.8. Il blocco delle valvole funziona con probabilità $1 - 0.2^2 = 0.96$. La pompa e il blocco delle valvole sono in serie, quindi il sistema funziona con probabilità
$$ 0.9 \cdot 0.96 = 0.864. $$
Una pompa di riserva servirebbe più di una terza valvola: due pompe e due valvole danno $0.99 \cdot 0.96 \approx 0.950$, mentre una pompa e tre valvole danno $0.9 \cdot 0.992 \approx 0.893$.
:::

::: pitfall pit:idp-common-cause (Una causa comune)
Le formule richiedono guasti indipendenti. Due pompe che condividono una stessa linea di alimentazione, o due motori che prendono carburante da un unico serbatoio, possono fermarsi insieme. Allora il prodotto $0.1 \cdot 0.1$ è un valore troppo piccolo, e di molto. Gli ingegneri parlano di guasto per causa comune. Prima di moltiplicare, chiediti se un singolo evento può far guastare più componenti contemporaneamente.
:::

::: check chk:idp-systems
1. Quattro componenti in serie funzionano ciascuno con probabilità 0.95. Trova la probabilità che il sistema funzioni.
2. Due componenti in parallelo funzionano con probabilità 0.7 e 0.6. Trova la probabilità che il sistema funzioni.
3. Quanti componenti con probabilità 0.5 bisogna mettere in parallelo per ottenere un sistema che funziona con probabilità almeno 0.99?
:::
