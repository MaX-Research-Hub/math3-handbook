---
title: "Nessuno pesca il proprio nome"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/04-inx-derange.md
source_hash: "fe9d71f9"
translator: agent
reviewed_by: ""
---

Torniamo al Babbo Natale segreto. Numera i cinque amici da 1 a 5 e i loro nomi sui biglietti nello stesso modo. Un sorteggio è una permutazione dei 5 biglietti: l'amico 1 prende un biglietto, l'amico 2 un altro, e così via. Il sorteggio fallisce quando un amico $i$ prende il biglietto $i$.

::: definition def:inx-derangement (Dismutazione)
Una **dismutazione** degli oggetti $1, 2, \dots, n$ è una loro permutazione nelle posizioni $1, 2, \dots, n$ in cui nessun oggetto si trova nella propria posizione. Indichiamo con $D_n$ il numero di dismutazioni di $n$ oggetti.
:::

I sorteggi di Babbo Natale segreto che non falliscono sono le dismutazioni di 5 oggetti. I casi piccoli si possono elencare. Un solo oggetto non ha dismutazioni, perché deve andare nella propria posizione, quindi $D_1 = 0$. Due oggetti hanno una dismutazione, 2 1, quindi $D_2 = 1$. Per tre oggetti, scrivi la permutazione come l'elenco degli oggetti nelle posizioni 1, 2 e 3. Delle $3! = 6$ permutazioni, solo 2 3 1 e 3 1 2 spostano ogni oggetto, quindi $D_3 = 2$. Per $n$ più grande l'elenco è lungo, e conviene usare il principio di inclusione-esclusione.

## Il conteggio delle dismutazioni

::: theorem thm:inx-derange (Il numero delle dismutazioni)
Per ogni $n \ge 1$,
$$ D_n = n!\left(1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + (-1)^n \frac{1}{n!}\right). $$
:::

::: proof
Sia $U$ l'insieme di tutte le $n!$ permutazioni e sia $A_i$ l'insieme delle permutazioni con l'oggetto $i$ nella propria posizione. Una permutazione è una dismutazione esattamente quando non appartiene a nessuno degli insiemi $A_1, \dots, A_n$. Quindi per la @prop:inx-complement, $D_n = n! - |A_1 \cup \dots \cup A_n|$.

Prendiamo $k$ degli insiemi, diciamo quelli degli oggetti $i_1, \dots, i_k$. Una permutazione che appartiene a tutti e $k$ gli insiemi ha questi $k$ oggetti nelle loro posizioni e gli altri $n - k$ oggetti in qualsiasi ordine negli altri $n - k$ posti. Quindi l'intersezione ha $(n - k)!$ elementi, lo stesso per ogni scelta di $k$ insiemi. Ci sono $\binom{n}{k}$ scelte, quindi
$$ S_k = \binom{n}{k}(n - k)! = \frac{n!}{k!\,(n - k)!}\,(n - k)! = \frac{n!}{k!}. $$
Per il @thm:inx-principle, $|A_1 \cup \dots \cup A_n| = \frac{n!}{1!} - \frac{n!}{2!} + \dots + (-1)^{n-1}\frac{n!}{n!}.$ Sottraiamo questo da $n! = \frac{n!}{0!}$ e raccogliamo il fattore $n!$.
:::

Per i cinque amici,
$$ D_5 = 120 - 120 + 60 - 20 + 5 - 1 = 44. $$
Quindi 44 dei 120 sorteggi non falliscono, come abbiamo detto all'inizio del capitolo. Gli altri 76 sorteggi falliscono, quindi un sorteggio fallisce più spesso di quanto riesca.

::: example ex:inx-d4 (Quattro lettere in quattro buste)
Una persona mette a caso 4 lettere in 4 buste già indirizzate. In quanti modi nessuna lettera finisce nella propria busta?

Per il @thm:inx-derange, $D_4 = 24 - 24 + 12 - 4 + 1 = 9$. Un elenco lo conferma. Le dismutazioni di 1 2 3 4 che iniziano con 2 sono 2 1 4 3, 2 3 4 1 e 2 4 1 3. Quelle che iniziano con 3 sono 3 1 4 2, 3 4 1 2 e 3 4 2 1. Quelle che iniziano con 4 sono 4 1 2 3, 4 3 1 2 e 4 3 2 1.
:::

## Un numero che si stabilizza

La tabella dà $D_n$ e la frazione $\frac{D_n}{n!}$ delle permutazioni che sono dismutazioni.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 0 | 1 | 2 | 9 | 44 | 265 | 1854 | 14 833 |
| $\frac{D_n}{n!}$ | 0 | 0.5 | 0.3333 | 0.375 | 0.3667 | 0.3681 | 0.3679 | 0.3679 |

Le frazioni salgono e scendono, e si stabilizzano presto vicino a 0.3679, come mostra la @fig:inx-ratio. Ogni nuovo termine della somma nel @thm:inx-derange è più piccolo del termine precedente e i segni si alternano, quindi le somme oscillano attorno a un limite con passi sempre più piccoli. Il limite è $\frac{1}{e} = 0.367879\ldots$, dove $e$ è il [[number-e|numero $e$]] di S18. N1, *Analisi*, lo dimostra con la serie di $e^x$. Quindi che siano 5 amici o 500 amici a giocare al Babbo Natale segreto, il sorteggio riesce circa 37 volte su 100.

::: figure fig:inx-ratio {fig=s21-inx-ratio width=0.8}
La frazione $\frac{D_n}{n!}$ delle permutazioni di $n$ oggetti che spostano ogni oggetto, per $n$ da 1 a 10. I punti saltano sopra e sotto la linea tratteggiata a $\frac{1}{e} \approx 0.3679$, e da $n = 6$ in poi ne distano meno di 0.0002.
:::

## Alcuni oggetti nelle loro posizioni

In quanti sorteggi di Babbo Natale segreto esattamente un amico pesca il proprio nome? Scegli l'amico, in 5 modi. Gli altri 4 amici devono allora evitare tutti il proprio nome: è una dismutazione di 4 oggetti, in $D_4 = 9$ modi. Quindi ci sono $5 \cdot 9 = 45$ sorteggi di questo tipo. Lo stesso ragionamento dimostra la regola seguente.

::: proposition prop:inx-fixed (Esattamente $k$ nelle loro posizioni)
Sia $0 \le k \le n$. Il numero di permutazioni di $n$ oggetti con esattamente $k$ oggetti nelle loro posizioni è $\binom{n}{k} D_{n-k}$, dove $D_0 = 1$.
:::

::: proof
Scegliamo i $k$ oggetti che restano nelle loro posizioni, in $\binom{n}{k}$ modi. Gli altri $n - k$ oggetti devono tutti lasciare le loro posizioni, in $D_{n-k}$ modi. Ogni permutazione con esattamente $k$ oggetti nelle loro posizioni viene da una sola scelta di questo tipo, quindi il [[multiplication-principle|principio di moltiplicazione]] dà il conteggio. Per $k = n$ la permutazione che non sposta niente è contata una volta: per questo poniamo $D_0 = 1$.
:::

Per 5 amici, i numeri di sorteggi in cui esattamente 0, 1, 2, 3, 4 e 5 amici pescano il proprio nome sono 44, 45, 20, 10, 0 e 1. La loro somma è 120, come deve essere. Non è possibile che esattamente 4 amici peschino il proprio nome: se succede a 4 amici, sull'ultimo biglietto c'è il nome del quinto.

::: pitfall pit:inx-each-avoids (Ogni amico evita un biglietto)
Ben dice: «Ognuno dei 5 amici deve evitare un biglietto, quindi ognuno ha 4 scelte, e ci sono $4^5 = 1024$ sorteggi validi.» Ma i sorteggi in tutto sono 120. Le scelte non sono libere: gli amici pescano dagli stessi cinque biglietti e ogni biglietto va a un solo amico. Il principio di moltiplicazione richiede lo stesso numero di scelte a ogni passo qualunque siano le scelte precedenti, e qui le scelte rimanenti dipendono dai sorteggi precedenti.
:::

::: check chk:inx-derange
1. Usa il @thm:inx-derange per trovare $D_6$.
2. Scrivi tutte le 6 permutazioni di 1 2 3 e segna le dismutazioni. Verifica che $D_3 = 2$.
3. Sei studenti si scambiano le verifiche in modo casuale per la correzione. In quanti modi esattamente uno studente riceve la propria verifica?
4. Perché $D_n$ è vicino a $\frac{n!}{e}$ per $n$ grande? Calcola $\frac{6!}{e}$ e confrontalo con $D_6$.
:::
