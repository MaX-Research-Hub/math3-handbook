---
title: "Scelte in più passi"
source: content/S21-counting-and-probability/03-choosing-subsets/04-cmb-mixed.md
source_hash: "627ab9c6"
translator: agent
reviewed_by: ""
---

Molti conteggi richiedono le combinazioni insieme al principio di moltiplicazione e al principio di addizione del Capitolo 1. Spezza la scelta in passi. In ogni passo, applica il criterio della @sec:cmb-order.

## Scelte da due gruppi

::: example ex:cmb-women-men (Un comitato da due gruppi)
Un club ha 6 donne e 4 uomini. Un comitato di 4 membri ha esattamente 2 donne e 2 uomini. Quanti sono questi comitati?

Scegli prima le donne: $\binom{6}{2} = 15$ modi. Per ogni scelta delle donne, scegli gli uomini: $\binom{4}{2} = 6$ modi. Per il @thm:mpr-product ci sono $15 \cdot 6 = 90$ comitati.
:::

::: example ex:cmb-full-house (Un full)
Un full è una mano di 5 carte con tre carte di un valore e due carte di un altro valore, per esempio tre re e due sette. Un mazzo ha 13 valori con 4 carte per ogni valore. Quante mani sono un full?

Scegli il valore delle tre carte: 13 modi. Scegli tre delle sue 4 carte: $\binom{4}{3} = 4$ modi. Scegli il valore delle due carte tra gli altri 12 valori: 12 modi. Scegli due delle sue 4 carte: $\binom{4}{2} = 6$ modi. Quindi ci sono $13 \cdot 4 \cdot 12 \cdot 6 = 3744$ full. Qui i due valori sono scelti in ordine, perché hanno ruoli diversi: tre re e due sette non è la stessa mano di tre sette e due re.
:::

## Un comitato con un presidente

::: example ex:cmb-chair (Contare in due ordini)
Un club di 10 membri sceglie un comitato di 4 membri, e uno dei 4 è il presidente. In quanti modi può farlo?

Primo modo: scegli il comitato, $\binom{10}{4} = 210$ modi, e poi il presidente tra i suoi 4 membri. Questo dà $210 \cdot 4 = 840$. Secondo modo: scegli il presidente tra tutti i 10 membri, e poi i 3 altri membri tra le 9 persone rimanenti, $\binom{9}{3} = 84$ modi. Questo dà $10 \cdot 84 = 840$. I due modi contano gli stessi oggetti, quindi devono coincidere.
:::

I due modi dell'@ex:cmb-chair danno un'identità per ogni $n$ e $k$.

::: proposition prop:cmb-chair (Comitati con un presidente)
Sia $1 \le k \le n$. Allora
$$ k \binom{n}{k} = n \binom{n - 1}{k - 1}. $$
:::

::: proof
Contiamo i comitati di $k$ persone, scelte tra $n$, in cui un membro è il presidente. Se scegliamo prima il comitato e poi il suo presidente, ci sono $\binom{n}{k} \cdot k$ modi. Se scegliamo prima il presidente e poi i $k - 1$ altri membri tra le $n - 1$ persone rimanenti, ci sono $n \cdot \binom{n - 1}{k - 1}$ modi. Entrambi i numeri contano lo stesso insieme, quindi sono uguali.
:::

Una dimostrazione di questo tipo si chiama doppio conteggio. Il Capitolo 4 la usa di nuovo per la regola di Tartaglia.

## Casi

::: example ex:cmb-at-least (Almeno una donna)
Nel club dell'@ex:cmb-women-men, quanti comitati di 4 membri hanno almeno una donna?

Dividi per il numero di donne: 1, 2, 3 o 4. Questi casi non si sovrappongono. Per i due principi del Capitolo 1 il conteggio è
$$ \binom{6}{1}\binom{4}{3} + \binom{6}{2}\binom{4}{2} + \binom{6}{3}\binom{4}{1} + \binom{6}{4}\binom{4}{0} = 24 + 90 + 80 + 15 = 209. $$
C'è un modo più breve. In tutto i comitati sono $\binom{10}{4} = 210$, e uno solo non ha donne: quello dei 4 uomini. Quindi $210 - 1 = 209$. Il Capitolo 6 sviluppa questo modo di contare (@sec:inx-complement).
:::

::: pitfall pit:cmb-double-count (Scegline una, poi le altre)
Per l'@ex:cmb-at-least, Rui dice: «Scegli una donna, 6 modi, per garantire che ci sia una donna. Poi scegli gli altri 3 membri tra le 9 persone rimaste, $\binom{9}{3} = 84$ modi. Quindi ci sono $6 \cdot 84 = 504$ comitati.» Considera il comitato con le due donne Anna e Bea e i due uomini Cy e Dan. Rui lo conta due volte: una volta con Anna come donna scelta per prima, e una volta con Bea. La risposta deve essere 209, che è meno del totale di 210 comitati. Controlla che ogni oggetto si costruisca in un solo modo.
:::

::: check chk:cmb-mixed
1. Una squadra di 5 è formata da 3 ragazze, scelte tra 8, e da 2 ragazzi, scelti tra 7. Quante squadre si possono formare?
2. Dieci punti stanno su una circonferenza. Quanti segmenti uniscono due di essi? Quanti triangoli hanno tre di essi come vertici?
3. Quante diagonali ha un poligono di 12 lati? Una diagonale unisce due vertici che non sono adiacenti.
4. Verifica la @prop:cmb-chair per $n = 6$ e $k = 2$.
:::
