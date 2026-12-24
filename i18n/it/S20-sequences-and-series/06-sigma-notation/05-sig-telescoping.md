---
title: "Somme che si ripiegano"
source: content/S20-sequences-and-series/06-sigma-notation/05-sig-telescoping.md
source_hash: "d79280d8"
translator: agent
reviewed_by: ""
---

Un vecchio cannocchiale è fatto di tubi che scorrono l'uno dentro l'altro. Se lo chiudi, un cannocchiale lungo diventa corto. Alcune somme si comportano allo stesso modo: quasi tutti i termini si semplificano, e resta solo un'espressione breve.

## Le differenze si semplificano

Guarda questa somma, con i termini scritti come differenze:
$$ (2^2 - 1^2) + (3^2 - 2^2) + (4^2 - 3^2) + (5^2 - 4^2). $$
Il $+2^2$ della prima parentesi elimina il $-2^2$ della seconda parentesi. Il $+3^2$ elimina il $-3^2$, e il $+4^2$ elimina il $-4^2$. Resta solo $5^2 - 1^2 = 24$. Verifica: le parentesi danno $3 + 5 + 7 + 9 = 24$.

::: definition def:sig-telescoping (Somma telescopica)
Una **somma telescopica** è una somma della forma
$$ \sum_{k=1}^{n} \left(b_{k+1} - b_k\right), $$
dove ogni termine è la differenza di due termini consecutivi di una successione $(b_k)$.
:::

::: theorem thm:sig-telescope (Una somma telescopica si ripiega)
Per ogni successione $(b_k)$ e ogni numero intero $n \ge 1$,
$$ \sum_{k=1}^{n} \left(b_{k+1} - b_k\right) = b_{n+1} - b_1. $$
:::

::: proof
Per la @prop:sig-add, la somma è $\sum_{k=1}^{n} b_{k+1} - \sum_{k=1}^{n} b_k$. Spostiamo l'indice della prima somma per la @prop:sig-shift: è $\sum_{k=2}^{n+1} b_k$. Ora separiamo l'ultimo termine della prima somma e il primo termine della seconda somma per la @prop:sig-split:
$$ \sum_{k=2}^{n+1} b_k - \sum_{k=1}^{n} b_k = \left(\sum_{k=2}^{n} b_k + b_{n+1}\right) - \left(b_1 + \sum_{k=2}^{n} b_k\right) = b_{n+1} - b_1. $$
Per $n = 1$ le due somme centrali sono vuote e uguali a 0, e il risultato è proprio il termine $b_2 - b_1$.
:::

La @fig:sig-telescope mostra il teorema come salti su una retta dei numeri. Il termine $b_{k+1} - b_k$ è il salto da $b_k$ a $b_{k+1}$. Alcuni salti vanno a destra e altri a sinistra. Tutti i salti insieme ci portano dall'inizio $b_1$ alla fine $b_{n+1}$, quindi la loro somma è $b_{n+1} - b_1$.

::: figure fig:sig-telescope {fig=s20-sig-telescope width=0.75}
I valori $b_1 = 2$, $b_2 = 5$, $b_3 = 4$, $b_4 = 8$, $b_5 = 7$ su una retta dei numeri, e i salti $b_{k+1} - b_k$ tra loro: $3, -1, 4, -1$. I salti hanno somma 5, la distanza dall'inizio $b_1 = 2$ alla fine $b_5 = 7$.
:::

## Trova le differenze

Per usare il teorema, dobbiamo vedere il termine $a_k$ come una differenza $b_{k+1} - b_k$. Spesso un passo algebrico lo mostra.

::: example ex:sig-unit-fractions (Frazioni che si ripiegano)
Calcola $\sum_{k=1}^{n} \frac{1}{k(k + 1)}$. Per ogni $k \ge 1$,
$$ \frac1k - \frac{1}{k + 1} = \frac{(k + 1) - k}{k(k + 1)} = \frac{1}{k(k + 1)}. $$
Quindi il termine è $b_k - b_{k+1}$ con $b_k = \frac1k$. È l'opposto della forma del @thm:sig-telescope, quindi
$$ \sum_{k=1}^{n} \frac{1}{k(k + 1)} = -\left(b_{n+1} - b_1\right) = 1 - \frac{1}{n + 1} = \frac{n}{n + 1}. $$
Per $n = 4$: $\frac12 + \frac16 + \frac{1}{12} + \frac{1}{20} = \frac{30 + 10 + 5 + 3}{60} = \frac{48}{60} = \frac45$.
:::

La @fig:sig-unit mostra i pezzi $\frac12, \frac16, \frac{1}{12}, \dots$ su un segmento di lunghezza 1. I primi $n$ pezzi riempiono il segmento fino a $1 - \frac{1}{n + 1}$, e il vuoto alla fine è $\frac{1}{n + 1}$. Il vuoto diventa più piccolo al crescere di $n$. Il Capitolo 10 si chiede che cosa succede a questa somma quando $n$ cresce senza fine.

::: figure fig:sig-unit {fig=s20-sig-unit width=0.8}
Un segmento da 0 a 1. I pezzi $\frac{1}{1 \cdot 2}, \frac{1}{2 \cdot 3}, \frac{1}{3 \cdot 4}, \dots$ sono disposti uno dopo l'altro. Dopo 5 pezzi la fine è a $\frac56$, e il vuoto fino a 1 è $\frac16$.
:::

::: example ex:sig-again-gauss (Gauss per la quarta volta)
Per ogni $k$, $(k + 1)^2 - k^2 = 2k + 1$. Quindi per il @thm:sig-telescope con $b_k = k^2$,
$$ \sum_{k=1}^{n} (2k + 1) = (n + 1)^2 - 1 = n^2 + 2n. $$
Con le regole, il primo membro è $2\sum_{k=1}^{n} k + n$. Quindi $2\sum_{k=1}^{n} k = n^2 + n$, e $\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$ ancora una volta. Il Capitolo 9 usa la stessa idea con $(k + 1)^3 - k^3$ per trovare la somma dei quadrati.
:::

::: example ex:sig-powers-fold (La somma di potenze che si ripiega)
Sia $r \ne 1$. Allora $r^{k+1} - r^k = r^k(r - 1)$. Per il @thm:sig-telescope con $b_k = r^k$ e l'indice da 0,
$$ (r - 1)\sum_{k=0}^{n-1} r^k = \sum_{k=0}^{n-1} \left(r^{k+1} - r^k\right) = r^n - 1. $$
Dividendo per $r - 1$ si ritrova la @prop:cmpd-sum. La dimostrazione di S18, «moltiplica per $r$ e sottrai», è la stessa semplificazione.
:::

::: pitfall pit:sig-gap-two (Guarda entrambi gli estremi)
Ana calcola $\sum_{k=1}^{n} \left(\frac1k - \frac{1}{k + 2}\right)$ e scrive $1 - \frac{1}{n + 2}$. Ma i termini si semplificano a distanza di due posti. Scrivili per esteso: $\left(1 - \frac13\right) + \left(\frac12 - \frac14\right) + \left(\frac13 - \frac15\right) + \dots$. Due termini restano all'inizio, $1 + \frac12$, e due termini restano alla fine, $-\frac{1}{n + 1} - \frac{1}{n + 2}$. Prima di semplificare, scrivi per esteso i primi tre termini e gli ultimi tre termini.
:::

## Le somme disfano le differenze

Ogni somma è una somma telescopica. Sia $S_n = \sum_{k=1}^{n} a_k$ la somma dei termini di una successione, con $S_0 = 0$. Nel Capitolo 3 abbiamo visto che $a_k = S_k - S_{k-1}$. Quindi il termine $a_k$ è una differenza di due somme consecutive, e il @thm:sig-telescope restituisce $S_n - S_0 = S_n$.

È un fatto utile. Se riusciamo a intuire una formula $F(n)$ per le somme, possiamo verificarla con le differenze.

::: proposition prop:sig-guess (Verificare una formula per una somma)
Sia $F(0) = 0$, e sia $F(k) - F(k - 1) = a_k$ per ogni $k \ge 1$. Allora $\sum_{k=1}^{n} a_k = F(n)$ per ogni $n \ge 1$.
:::

::: proof
Per il @thm:sig-telescope con $b_k = F(k - 1)$,
$$ \sum_{k=1}^{n} a_k = \sum_{k=1}^{n} \left(F(k) - F(k - 1)\right) = F(n) - F(0) = F(n). $$
:::

::: example ex:sig-test-guess (Verificare un'intuizione)
Minh intuisce che $\sum_{k=1}^{n} (3k^2 - 3k + 1) = n^3$. Sia $F(n) = n^3$. Allora $F(0) = 0$, e
$$ F(k) - F(k - 1) = k^3 - (k^3 - 3k^2 + 3k - 1) = 3k^2 - 3k + 1. $$
Quindi l'intuizione è vera per ogni $n$. Per $n = 3$: $1 + 7 + 19 = 27$.
:::

Nel Capitolo 1 abbiamo preso la successione delle differenze di una successione. Qui abbiamo sommato i termini di una successione per ottenere le sue somme. Le due operazioni sono una l'inversa dell'altra, come la sottrazione è l'inversa dell'addizione: le differenze delle somme restituiscono i termini, e la somma delle differenze restituisce la variazione dall'inizio alla fine.

::: check chk:sig-telescoping
1. Calcola $\sum_{k=1}^{20} \left(\sqrt{k + 1} - \sqrt{k}\right)$.
2. Calcola $\sum_{k=1}^{9} \frac{1}{k(k + 1)}$.
3. Scrivi $\frac{1}{(k + 1)(k + 2)}$ come differenza di due frazioni, e calcola $\sum_{k=1}^{n} \frac{1}{(k + 1)(k + 2)}$.
4. Usa la @prop:sig-guess per dimostrare che $\sum_{k=1}^{n} 2k = n^2 + n$.
:::
