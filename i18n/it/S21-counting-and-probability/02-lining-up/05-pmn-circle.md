---
title: "Tavoli rotondi"
source: content/S21-counting-and-probability/02-lining-up/05-pmn-circle.md
source_hash: "5d0ed266"
translator: agent
reviewed_by: ""
---

Quattro amici, $A$, $B$, $C$ e $D$, si siedono a un tavolo rotondo con 4 posti. A loro interessa solo l'ordine intorno al tavolo: chi sta alla sinistra e chi alla destra di ogni persona. Se tutti si spostano di un posto nella stessa direzione, la sistemazione non cambia.

Quindi due sistemazioni sono uguali se una è una rotazione dell'altra. In quanti modi diversi possono sedersi i quattro amici?

## Fissiamo una persona

Ruota ogni sistemazione in modo che $A$ stia nel posto in alto. Per ogni sistemazione c'è una sola rotazione di questo tipo. Poi $B$, $C$ e $D$ occupano gli altri tre posti, in senso orario da $A$, in qualsiasi ordine. Ci sono quindi $3! = 6$ sistemazioni, come mostra la @fig:pmn-circle.

::: figure fig:pmn-circle {fig=s21-pmn-circle width=1}
Le 6 sistemazioni diverse di quattro amici a un tavolo rotondo. In ogni sistemazione, $A$ è in alto e gli altri tre amici sono seduti in senso orario da $A$ in uno dei $3! = 6$ ordini.
:::

::: theorem thm:pmn-circle (Sistemazioni a un tavolo rotondo)
Sia $n \ge 1$. Ci sono $n$ persone e un tavolo rotondo con $n$ posti, e due sistemazioni che differiscono per una rotazione del tavolo sono considerate uguali. Allora ci sono $(n - 1)!$ sistemazioni diverse.
:::

::: proof
Scegliamo una persona $P$. Per ogni sistemazione c'è una sola rotazione che porta $P$ nel posto in alto, quindi possiamo contare le sistemazioni con $P$ in alto. Leggiamo le altre $n - 1$ persone in senso orario da $P$. Otteniamo una permutazione delle $n - 1$ persone, e ogni permutazione dà una sola sistemazione al tavolo. Per il @thm:pmn-orders ci sono $(n - 1)!$ permutazioni.
:::

C'è un secondo modo di vedere il conteggio. Numera i posti da 1 a $n$. Allora ci sono $n!$ sistemazioni sui posti numerati. Ogni sistemazione rotonda ne dà esattamente $n$, una per ogni rotazione del tavolo. Ci sono quindi $\frac{n!}{n} = (n - 1)!$ sistemazioni rotonde. È di nuovo l'idea della @sec:pmn-repeats: conta ogni oggetto più volte, poi dividi.

::: example ex:pmn-round-ten (Dieci ospiti a un tavolo rotondo)
I dieci ospiti dell'inizio del capitolo ora si siedono a un tavolo rotondo con dieci posti. Per il @thm:pmn-circle ci sono $9! = 362\,880$ sistemazioni diverse. È $\frac{1}{10}$ dei 3 628 800 ordini in fila.
:::

::: example ex:pmn-couples (Coppie vicine)
Tre coppie si siedono a un tavolo rotondo con 6 posti, e le due persone di ogni coppia stanno vicine. In quanti modi possono sedersi?

Unisci ogni coppia in un unico blocco. I 3 blocchi si siedono attorno al tavolo in $(3 - 1)! = 2$ ordini. Per ciascuno di questi ordini, ogni coppia può sedersi in 2 ordini dentro il proprio blocco. Ci sono quindi $2 \cdot 2 \cdot 2 \cdot 2 = 16$ sistemazioni.
:::

::: pitfall pit:pmn-necklace (Una collana si può girare)
Cinque perle diverse sono infilate in una collana. Kai conta $(5 - 1)! = 24$ collane. Ma una collana si può anche girare, e questo scambia il senso orario con quello antiorario. Una sistemazione a un tavolo non si può girare. Con 3 o più perle, ogni collana compare due volte tra i 24 ordini, quindi ci sono $\frac{24}{2} = 12$ collane. Chiediti sempre quali movimenti danno lo stesso oggetto.
:::

::: check chk:pmn-circle
1. In quanti modi 6 persone possono sedersi a un tavolo rotondo con 6 posti?
2. Cinque persone si siedono a un tavolo rotondo con 5 posti, e Anna si siede accanto a Ben. Quante sistemazioni ci sono?
3. Quante collane diverse puoi fare con 6 perle diverse?
4. I posti di un tavolo rotondo sono numerati da 1 a $n$, e il numero del posto conta. Perché ora ci sono $n!$ sistemazioni?
:::
