---
title: Resti e somme
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/04-php-remainders.md
source_hash: "510cdf42"
translator: agent
reviewed_by: ""
---

I resti sono i cassetti più comuni nei problemi olimpici. Esistono esattamente $n$ resti modulo $n$, e due interi nello stesso cassetto differiscono di un multiplo di $n$. D1 li ha usati per trovare un blocco di termini consecutivi la cui somma sia divisibile per $n$, in qualsiasi elenco di $n$ interi (la @prop:pig-block-sum). Gli oggetti in gioco erano le $n + 1$ somme $0, a_1, a_1 + a_2, \dots, a_1 + \dots + a_n$, in $n$ cassetti. Due somme con lo stesso resto differiscono di una somma di blocco divisibile per $n$.

Quindi, tra $n$ interi qualsiasi, qualche sottoinsieme non vuoto ha somma divisibile per $n$. Il numero di termini del sottoinsieme non è controllato. Questa sezione chiede esattamente $n$ termini.

## Il teorema di Erdős, Ginzburg e Ziv

::: theorem thm:php-egz (Teorema di Erdős-Ginzburg-Ziv)
Sia $n \ge 1$. Tra $2n - 1$ interi qualsiasi, ce ne sono $n$ la cui somma è divisibile per $n$ [@egz1961].
:::

Il numero $2n - 1$ non si può abbassare. Prendi $n - 1$ volte 0 e $n - 1$ volte 1. Una scelta di $n$ tra questi $2n - 2$ numeri contiene $k$ volte 1, con $1 \le k \le n - 1$, e la loro somma $k$ non è divisibile per $n$.

Dimostriamo il teorema per $n = 2$, $3$ e $4$. Il caso $n = 2$ è un passo del principio dei cassetti: tra tre interi, due hanno la stessa parità, e la loro somma è pari.

Per $n = 3$, prendi cinque interi e guarda i loro resti modulo 3. Se compaiono tutti e tre i resti 0, 1 e 2, prendi un intero per ogni resto. La loro somma ha resto $0 + 1 + 2 = 3$, cioè 0. Altrimenti tra cinque interi compaiono al massimo due resti diversi, quindi un resto $r$ compare almeno $\lceil 5/2 \rceil = 3$ volte. Tre interi con resto $r$ hanno somma di resto $3r$, cioè 0.

Il caso $n = 4$ non richiede nuove idee. Usa il caso $n = 2$ tre volte e poi ancora una volta.

::: proof
Prendi sette interi. Tra tre qualsiasi di essi, due hanno somma pari, per il caso $n = 2$. Prendi una coppia così dai primi tre e mettila da parte. Restano cinque interi, quindi puoi prendere una seconda coppia con somma pari tra tre di essi, e poi una terza coppia tra i restanti tre. Ottieni così tre coppie disgiunte, con somme pari $2b_1$, $2b_2$ e $2b_3$. Ancora per il caso $n = 2$, due dei numeri $b_1$, $b_2$, $b_3$ hanno somma pari, diciamo $b_i + b_j = 2c$. Allora i quattro interi delle coppie $i$ e $j$ hanno somma $2b_i + 2b_j = 4c$, divisibile per 4.
:::

::: lean thm:php-egz
:::

Gli stessi passi dimostrano che il teorema per $m$ e per $n$ dà il teorema per $mn$, nell'@exr:php-egz-product. Prendi gruppi di $n$ elementi con somma divisibile per $n$, finché restano almeno $2n - 1$ interi, e poi scegli $m$ gruppi. Quindi il teorema richiede una dimostrazione solo per i primi, ed è quella la parte difficile, nell'@exr:php-egz-prime. Erdős, Ginzburg e Ziv dimostrarono il caso primo con un lemma che conta i resti delle somme dei sottoinsiemi modulo un primo. Da allora sono state trovate molte dimostrazioni, e una usa il teorema di Chevalley e Warning sui polinomi su un campo finito.

## Quadrati e quarte potenze

L'accoppiamento del caso $n = 4$ risolve anche un problema del 1985, in cui i resti sono sostituiti dalle parità degli esponenti.

::: proposition prop:php-fourth-power (IMO 1985, Problema 4)
Sia $M$ un insieme di 1985 interi positivi distinti, nessuno dei quali ha un divisore primo maggiore di 26. Allora $M$ contiene quattro elementi distinti il cui prodotto è la quarta potenza di un intero [@imo1985].
:::

I primi non maggiori di 26 sono $2, 3, 5, 7, 11, 13, 17, 19, 23$, nove primi. Quindi ogni elemento di $M$ è $2^{e_1} 3^{e_2} \cdots 23^{e_9}$ per numeri naturali $e_1, \dots, e_9$. Il suo vettore di parità è l'elenco delle parità di $e_1, \dots, e_9$, cioè nove cifre 0 o 1. Esistono $2^9 = 512$ vettori di parità. Due numeri con lo stesso vettore di parità hanno prodotto con esponenti pari, cioè un quadrato.

::: proof
Tra 513 elementi qualsiasi di $M$, due hanno lo stesso vettore di parità, e il loro prodotto è un quadrato. Prendi una coppia così e mettila da parte. Ripeti finché restano almeno 513 elementi. Prima della $k$-esima coppia abbiamo $1985 - 2(k - 1)$ elementi, e questo è almeno 513 per $k \le 737$. Otteniamo così 737 coppie disgiunte, e il prodotto della coppia $i$ è $c_i^2$ per un intero positivo $c_i$.

Ogni $c_i$ non ha divisore primo maggiore di 26, quindi ha un vettore di parità. Ci sono 737 numeri $c_i$ e solo 512 vettori, quindi due di essi, $c_i$ e $c_j$ con $i \ne j$, hanno lo stesso vettore. Allora $c_i c_j = d^2$ per un intero $d$. I quattro elementi delle coppie $i$ e $j$ sono distinti, e il loro prodotto è $c_i^2 c_j^2 = d^4$.
:::

La dimostrazione è il caso $n = 4$ del @thm:php-egz ancora una volta, ora per vettori di parità invece che per interi. Un quadrato è un prodotto con tutte le parità pari a 0, e le coppie con lo stesso vettore fanno la parte delle coppie con somma pari. Il numero 1985 era l'anno di quelle Olimpiadi, ed è molto più di quanto la dimostrazione richieda, @chk:php-remainders.

::: check chk:php-remainders
1. Verifica l'enunciato del caso $n = 3$ sugli interi $1, 4, 7, 2, 5$, e trova tre di essi la cui somma sia divisibile per 3.
2. Di quanti elementi di $M$ ha bisogno la dimostrazione della @prop:php-fourth-power?
3. Perché la dimostrazione non può fermarsi dopo il primo passo, con 737 coppie il cui prodotto è un quadrato?
:::
