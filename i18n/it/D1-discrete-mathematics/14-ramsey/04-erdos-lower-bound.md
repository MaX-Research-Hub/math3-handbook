---
title: Una stima dal basso per conteggio
source: content/D1-discrete-mathematics/14-ramsey/04-erdos-lower-bound.md
source_hash: "4e0bc333"
translator: agent
reviewed_by: ""
---

La Sezione 2 ha dato la stima dall'alto $R(k, k) < 4^{k-1}$. Una stima dal basso richiede una colorazione di un grafo completo grande senza un $K_k$ rosso e senza un $K_k$ blu. Un modo è costruirla a mano.

::: example ex:ram-blocks (Una colorazione a blocchi)
Sia $k \ge 2$ e $n = (k - 1)^2$. Dividi i vertici di $K_n$ in $k - 1$ blocchi di $k - 1$ vertici ciascuno. Colora un arco di rosso se i suoi estremi stanno nello stesso blocco, e di blu altrimenti. Un $K_k$ rosso starebbe dentro un singolo blocco, che ha solo $k - 1$ vertici. Un $K_k$ blu avrebbe i suoi $k$ vertici in blocchi diversi, e i blocchi sono solo $k - 1$. Quindi $R(k, k) > (k - 1)^2$.
:::

Questa stima cresce come $k^2$, mentre quella dall'alto cresce come $4^k$. Per decenni nessuno è riuscito a costruire colorazioni molto migliori. Nel 1947 P. Erdős dimostrò che esistono buone colorazioni di dimensione esponenziale, con un ragionamento che non ne costruisce nessuna [@erdos1947].

## La maggior parte delle colorazioni è buona

::: theorem thm:erdos-lower-bound (Stima dal basso di Erdős)
Per ogni $k \ge 3$, $R(k, k) > 2^{k/2}$.
:::

::: proof
Sia $n = \lfloor 2^{k/2} \rfloor$. Contiamo le colorazioni degli archi di $K_n$ in rosso e blu, con i vertici $1, \dots, n$. Ci sono $\binom{n}{2}$ archi, quindi per la regola del prodotto (@thm:product-rule) ci sono $2^{\binom{n}{2}}$ colorazioni. Chiamiamo una colorazione brutta se ha un $K_k$ rosso o un $K_k$ blu.

Fissa un insieme $S$ di $k$ vertici. Le colorazioni in cui $S$ è monocromatico danno ai $\binom{k}{2}$ archi interni a $S$ un colore comune, rosso o blu, e agli altri archi qualsiasi colore. Quindi ce ne sono $2 \cdot 2^{\binom{n}{2} - \binom{k}{2}}$. Ogni colorazione brutta rende monocromatico almeno uno dei $\binom{n}{k}$ insiemi $S$. Quindi il numero di colorazioni brutte è al più
$$ \binom{n}{k} \cdot 2 \cdot 2^{\binom{n}{2} - \binom{k}{2}} = 2^{\binom{n}{2}} \cdot \binom{n}{k} \, 2^{1 - \binom{k}{2}} . $$
Mostriamo che il fattore $\binom{n}{k} 2^{1 - \binom{k}{2}}$ è minore di 1. Poiché $\binom{n}{k} \le n^k / k!$ e $n \le 2^{k/2}$,
$$ \binom{n}{k} \, 2^{1 - \binom{k}{2}} \le \frac{2^{k^2/2}}{k!} \cdot 2^{1 - k^2/2 + k/2} = \frac{2^{1 + k/2}}{k!} . $$ {#eq:ram-erdos-factor}
Per $k = 3$ il secondo membro è $2^{2.5}/6 < 5.7/6 < 1$. Quando $k$ cresce di 1, il numeratore cresce del fattore $\sqrt{2}$ e il denominatore del fattore $k + 1 \ge 4$. Quindi il secondo membro è minore di 1 per ogni $k \ge 3$.

Quindi meno di $2^{\binom{n}{2}}$ colorazioni sono brutte, e qualche colorazione di $K_n$ è buona. Allora $R(k, k) > n$. Poiché $R(k, k)$ è un intero e $n = \lfloor 2^{k/2} \rfloor$, questo dà $R(k, k) \ge n + 1 > 2^{k/2}$.
:::

::: lean thm:erdos-lower-bound
:::

Insieme con l'@eq:ram-four-k,
$$ \sqrt{2}^{\,k} < R(k, k) < 4^{k} \quad \text{per } k \ge 3 . $$ {#eq:ram-diagonal}
Entrambe le stime sono esponenziali in $k$, ma con basi diverse. Per $k = 10$ danno $32 < R(10, 10) < 4^9 = 262\,144$. Ridurre questo divario è uno dei principali problemi aperti della combinatoria. Nel 2023 M. Campos, S. Griffiths, R. Morris e J. Sahasrabudhe abbassarono la base 4 della stima dall'alto a $4 - \varepsilon$ per un piccolo $\varepsilon > 0$ fissato [@campos2026]. Nessuno ha alzato la base $\sqrt{2}$ della stima dal basso dal 1947.

## La prospettiva probabilistica

La dimostrazione mostra più della sola esistenza. Per $k = 20$ e $n = 1024$, il fattore dell'@eq:ram-erdos-factor è al più $2^{11}/20! < 10^{-15}$. Quindi meno di una colorazione su $10^{15}$ è brutta: quasi ogni colorazione di $K_{1024}$ non ha un $K_{20}$ monocromatico. Eppure nessuno sa scrivere esplicitamente una colorazione così. Ogni costruzione esplicita nota oggi è molto più debole.

::: remark rem:ram-random (Il conteggio come probabilità)
Scegli il colore di ogni arco con una moneta equilibrata, in modo indipendente. Allora ogni colorazione ha probabilità $2^{-\binom{n}{2}}$, e la dimostrazione dice che una colorazione casuale è brutta con probabilità minore di 1. Questo è l'inizio del metodo probabilistico, che il Capitolo 15 sviluppa: la @prop:dp-random-graph dà la stessa dimostrazione nel linguaggio dei valori attesi.
:::

La dimostrazione dà una stima esponenziale perché non chiede mai come sia fatta una buona colorazione. Confronta due numeri. Le colorazioni brutte sono meno del totale, quindi ne esiste una buona.

::: pitfall pit:ram-not-a-construction (Una dimostrazione di esistenza non è un algoritmo)
La dimostrazione per conteggio non ti dice come trovare una buona colorazione. Puoi scegliere una colorazione a caso, ed è buona con alta probabilità. Ma per verificare che sia buona, devi controllare tutti i $\binom{n}{k}$ insiemi di $k$ vertici. Per $n = 1024$ e $k = 20$, quel numero ha più di 40 cifre.
:::

::: check chk:ram-erdos
1. Calcola la stima dell'@ex:ram-blocks e quella del @thm:erdos-lower-bound per $k = 4, 10, 20$. Da quale $k$ in poi la stima per conteggio è maggiore?
2. Nella dimostrazione con $k = 4$, $n = 4$: quante colorazioni ha $K_4$, e quante rendono monocromatico l'insieme di tutti e quattro i vertici?
3. Perché la dimostrazione richiede $n \le 2^{k/2}$ e non $n \le 2^{k}$?
:::
