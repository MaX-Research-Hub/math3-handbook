---
title: Tipo di ciclo e coniugio
source: content/A3-groups/06-symmetric-alternating/02-alt-conjugacy.md
source_hash: "68e19657"
translator: agent
reviewed_by: ""
---

La scomposizione del @thm:alt-cycle-decomposition assegna a ogni permutazione una forma: quanti cicli ha di ciascuna lunghezza. Il coniugio conserva la forma e cambia soltanto i nomi dei punti. Questa sezione mostra che la forma è l'unica cosa che il coniugio conserva, e conta le permutazioni di ciascuna forma.

## Tipo di ciclo

::: definition def:alt-cycle-type (Tipo di ciclo)
Sia $\sigma \in S_n$. Scrivi le lunghezze dei cicli di $\sigma$ in ordine decrescente, considerando ogni punto fisso come un ciclo di lunghezza 1. Questo elenco di interi positivi, con somma $n$, è il **tipo di ciclo** di $\sigma$. Lo scriviamo come una somma, per esempio $4 + 3 + 2$.
:::

La permutazione della @fig:alt-cycle-arrows ha tipo di ciclo $4 + 3 + 2$, e una trasposizione in $S_5$ ha tipo di ciclo $2 + 1 + 1 + 1$. Un elenco di interi positivi in ordine decrescente con somma $n$ è una partizione del numero $n$. Ogni partizione di $n$ è il tipo di ciclo di qualche permutazione: dividi $1, 2, \dots, n$ in blocchi consecutivi delle lunghezze date, e considera ogni blocco come un ciclo. Il numero 5 ha sette partizioni, e sono le sette caselle della @fig:alt-classes-s5. Il tipo di ciclo determina l'ordine, per la @prop:grp-permutation-order: è il mcm delle parti.

## Il coniugio cambia i nomi dei punti

L'@ex:hom-conjugate-permutations ha trovato la regola per i coniugati in $S_n$. Se $\tau(i) = j$, allora $\sigma\tau\sigma^{-1}$ manda $\sigma(i)$ in $\sigma(j)$. Quindi la figura a frecce di $\sigma\tau\sigma^{-1}$ è la figura di $\tau$ con ogni etichetta $i$ sostituita da $\sigma(i)$:
$$ \sigma\,(a_1\ a_2\ \dots\ a_k)\,\sigma^{-1} = (\sigma(a_1)\ \sigma(a_2)\ \dots\ \sigma(a_k)) . $$ {#eq:alt-relabel}
Per un prodotto di cicli disgiunti applichiamo l'@eq:alt-relabel a ogni fattore, poiché $\sigma(c_1 c_2)\sigma^{-1} = (\sigma c_1 \sigma^{-1})(\sigma c_2 \sigma^{-1})$. La @fig:alt-conjugate-relabel mostra la regola per $\tau = (1\ 2\ 3)(4\ 5)$ e $\sigma = (1\ 4)(2\ 5)$.

::: figure fig:alt-conjugate-relabel {fig=a3-alt-conjugate-relabel width=0.85}
Il coniugio come cambio di nomi. A sinistra: $\tau = (1\ 2\ 3)(4\ 5)$ come due anelli. A destra: gli stessi anelli con ogni etichetta $i$ sostituita da $\sigma(i)$, per $\sigma = (1\ 4)(2\ 5)$. Il risultato è $\sigma\tau\sigma^{-1} = (4\ 5\ 3)(1\ 2)$, con lo stesso tipo di ciclo $3 + 2$.
:::

::: theorem thm:alt-conjugacy (Coniugio in $S_n$)
Due permutazioni di $S_n$ sono coniugate esattamente quando hanno lo stesso tipo di ciclo. Quindi le classi di coniugio di $S_n$ corrispondono alle partizioni di $n$.
:::

::: proof
Se $\rho = \sigma\tau\sigma^{-1}$, allora per l'@eq:alt-relabel i cicli di $\rho$ sono i cicli di $\tau$ con nuove etichette, e hanno le stesse lunghezze. I punti fissi di $\rho$ sono le immagini tramite $\sigma$ dei punti fissi di $\tau$. Quindi $\rho$ e $\tau$ hanno lo stesso tipo di ciclo.

Viceversa, siano $\tau$ e $\rho$ dello stesso tipo di ciclo. Scriviamo i cicli di $\tau$, punti fissi inclusi, uno dopo l'altro in una riga, dal più lungo al più corto. Scriviamo i cicli di $\rho$ sotto di essi nello stesso modo, in modo che ogni ciclo di $\rho$ stia sotto un ciclo di $\tau$ della stessa lunghezza. Ciascuno dei numeri $1, \dots, n$ compare una volta in ogni riga. Sia $\sigma$ la permutazione che manda ogni numero della riga superiore nel numero che gli sta sotto. Allora $\sigma$ manda ogni ciclo $(a_1\ \dots\ a_k)$ di $\tau$ nel ciclo $(\sigma(a_1)\ \dots\ \sigma(a_k))$ di $\rho$ che gli sta sotto, quindi $\sigma\tau\sigma^{-1} = \rho$ per l'@eq:alt-relabel.
:::

Per esempio, siano $\tau = (1\ 2\ 3)(4\ 5)$ e $\rho = (2\ 5\ 4)(1\ 3)$ in $S_5$. Scrivi
$$ \begin{matrix} (1 & 2 & 3) & (4 & 5) \\ (2 & 5 & 4) & (1 & 3) \end{matrix} $$
e leggi $\sigma$: $1 \mapsto 2$, $2 \mapsto 5$, $3 \mapsto 4$, $4 \mapsto 1$, $5 \mapsto 3$. Quindi $\sigma = (1\ 2\ 5\ 3\ 4)$ e $\sigma\tau\sigma^{-1} = \rho$. Altri modi di scrivere $\rho$ danno altre $\sigma$. Partendo dal 3-ciclo in 5, cioè come $(5\ 4\ 2)$, se ne ottiene una seconda. L'@exr:alt-conjugators le conta tutte.

## La dimensione di una classe

Per contare le permutazioni di un dato tipo di ciclo, riempi un modello. Per il tipo $3 + 2$ in $S_5$, il modello è $(\cdot\ \cdot\ \cdot)(\cdot\ \cdot)$. Ci sono $5! = 120$ modi di scrivere i numeri $1, \dots, 5$ nei cinque posti. Ogni permutazione del tipo si ottiene da $3 \cdot 2 = 6$ riempimenti, poiché il 3-ciclo può iniziare in uno qualsiasi dei suoi 3 punti e la trasposizione in uno qualsiasi dei suoi 2 punti. Quindi ci sono $120/6 = 20$ permutazioni del tipo $3 + 2$. Quando più cicli hanno la stessa lunghezza, i riempimenti possono anche scambiare cicli interi.

::: proposition prop:alt-class-size (La dimensione di una classe)
Sia data una partizione di $n$ con $m_k$ parti uguali a $k$, per $k = 1, \dots, n$. Il numero di permutazioni di $S_n$ con questo tipo di ciclo è
$$ \frac{n!}{\prod_{k} k^{m_k}\, m_k!} . $$ {#eq:alt-class-size}
Il centralizzatore di ciascuna di queste permutazioni ha $\prod_k k^{m_k} m_k!$ elementi.
:::

::: proof
Costruisci un modello con $m_k$ cicli vuoti di lunghezza $k$ per ogni $k$, punti fissi inclusi come cicli di lunghezza 1. Riempire gli $n$ posti con $1, \dots, n$ in tutti i $n!$ modi possibili dà ogni permutazione del tipo. Per l'unicità del @thm:alt-cycle-decomposition, due riempimenti danno la stessa permutazione esattamente quando differiscono per il punto iniziale di alcuni cicli e per l'ordine dei cicli di uguale lunghezza. Ciascun ciclo di lunghezza $k$ ha $k$ punti iniziali, e gli $m_k$ cicli di lunghezza $k$ possono essere posti in $m_k!$ ordini. Quindi ogni permutazione deriva da esattamente $\prod_k k^{m_k} m_k!$ riempimenti, il che dà l'@eq:alt-class-size. Per il @thm:alt-conjugacy le permutazioni del tipo formano una sola classe di coniugio, e per la @prop:act-class-size la sua dimensione è $[S_n : C_{S_n}(\sigma)]$. Quindi $|C_{S_n}(\sigma)| = \prod_k k^{m_k} m_k!$.
:::

Per $S_5$, le sette partizioni danno le classi della @fig:alt-classes-s5. Le loro dimensioni sono
$$ 1 + 10 + 15 + 20 + 20 + 30 + 24 = 120 . $$
Per esempio, il tipo $2 + 2 + 1$ ha $m_2 = 2$ e $m_1 = 1$, quindi la sua classe ha $120/(2^2 \cdot 2! \cdot 1) = 15$ elementi. La classe dei 5-cicli ha $120/5 = 24$ elementi. Le classi di $S_4$ nella @fig:act-classes-s4 si ottengono dalla stessa formula.

::: figure fig:alt-classes-s5 {fig=a3-alt-classes-s5 width=1.0}
Le sette classi di coniugio di $S_5$, una per ogni partizione di 5. Ciascuna casella mostra la forma dei cicli, la dimensione della classe e l'ordine dei suoi elementi. Le quattro classi colorate sono formate da permutazioni pari (@sec:alt-sign); insieme contengono 60 elementi.
:::

::: example ex:alt-centralizer (Un centralizzatore)
La classe di $(1\ 2\ 3)$ in $S_5$ ha tipo $3 + 1 + 1$ e $120/(3 \cdot 1 \cdot 2!) = 20$ elementi. Quindi il suo centralizzatore ha $120/20 = 6$ elementi. Se ne trovano facilmente sei: le potenze di $(1\ 2\ 3)$ commutano con lui, e così $(4\ 5)$, che è disgiunto da lui. Quindi il centralizzatore è $\{ (1\ 2\ 3)^i (4\ 5)^j : 0 \leq i \leq 2,\ 0 \leq j \leq 1 \}$, un gruppo ciclico di ordine 6 generato da $(1\ 2\ 3)(4\ 5)$.
:::

::: check chk:alt-conjugacy
1. Le permutazioni $(1\ 2)(3\ 4\ 5)$ e $(1\ 4\ 2)(3\ 5)$ sono coniugate in $S_5$? Trova una $\sigma$ che coniughi la prima nella seconda.
2. Quanti 4-cicli ha $S_6$?
3. Quanti elementi ha il centralizzatore di $(1\ 2)(3\ 4)$ in $S_4$? Elencali.
:::
