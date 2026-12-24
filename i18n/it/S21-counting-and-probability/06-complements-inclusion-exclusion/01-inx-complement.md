---
title: "Tutti meno quelli che non vuoi"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/01-inx-complement.md
source_hash: "23737946"
translator: agent
reviewed_by: ""
---

Un telefono è bloccato con un codice di 4 cifre, da 0000 a 9999. Quanti codici contengono almeno una cifra 7? Un conteggio diretto si divide in molti casi: i codici con un 7, con due 7, con tre 7 e con quattro 7, e in ogni caso i 7 sono in posizioni diverse. Il metodo inverso è rapido. Un codice senza 7 ha 9 scelte per ogni cifra, quindi per il [[multiplication-principle|principio di moltiplicazione]] ci sono $9^4 = 6561$ codici così. I codici in totale sono $10^4 = 10\,000$. Ogni codice o ha un 7 o non ne ha, quindi i codici con almeno un 7 sono
$$ 10\,000 - 6561 = 3439. $$

## Il complementare di un insieme

Scriviamo $|A|$ per il numero di elementi di un insieme finito $A$. Per esempio, se $A = \{2, 4, 6, 8\}$, allora $|A| = 4$. In un problema di conteggio, tutti gli oggetti del problema formano un insieme finito $U$, come l'insieme di tutti i codici. Gli oggetti che vogliamo formano un sottoinsieme $A$ di $U$. Gli oggetti di $U$ che non stanno in $A$ formano il complementare di $A$, che scriviamo $A^c$. La @fig:inx-complement mostra un insieme e il suo complementare.

::: figure fig:inx-complement {fig=s21-inx-complement width=0.8}
Il rettangolo è l'insieme $U$ di tutti i 10 000 codici. Il disco colorato è l'insieme $A$ dei codici con almeno un 7. Il resto del rettangolo è il complementare $A^c$, i 6561 codici senza 7.
:::

::: proposition prop:inx-complement (Il conteggio di un complementare)
Sia $A$ un sottoinsieme di un insieme finito $U$. Allora
$$ |A| = |U| - |A^c|. $$
:::

::: proof
Ogni elemento di $U$ sta in $A$ oppure in $A^c$, e nessun elemento sta in tutti e due. Quindi per il [[addition-principle|principio di addizione]], $|U| = |A| + |A^c|$. Sottraiamo $|A^c|$ da entrambi i membri.
:::

::: definition def:inx-complementary (Conteggio con il complementare)
Contare un insieme $A$ contando il suo complementare $A^c$ e calcolando $|U| - |A^c|$ è il **conteggio con il complementare**.
:::

Il conteggio con il complementare aiuta quando il complementare è più facile da contare dell'insieme. Parole come «almeno uno», «non tutti» e «alcuni» sono un segnale. L'insieme «almeno un 7» ha molti casi, ma il suo complementare «nessun 7» ne ha solo uno.

::: example ex:inx-repeat (Una cifra ripetuta)
Quanti numeri da 100 a 999 hanno almeno una cifra ripetuta, come 717 o 335?

Ci sono $999 - 100 + 1 = 900$ numeri così. Contiamo il complementare, cioè i numeri con tre cifre diverse. La prima cifra ha 9 scelte, da 1 a 9. La seconda cifra ha 9 scelte: le 10 cifre tranne la prima. La terza cifra ha 8 scelte. Quindi $9 \cdot 9 \cdot 8 = 648$ numeri hanno tre cifre diverse, e $900 - 648 = 252$ numeri hanno una cifra ripetuta.
:::

::: example ex:inx-committee (Un comitato con un uomo)
Un club ha 6 donne e 4 uomini. Quanti comitati di 4 membri hanno almeno un uomo?

In totale i comitati sono $\binom{10}{4} = 210$. I comitati senza uomini hanno 4 donne, e ce ne sono $\binom{6}{4} = 15$. Quindi $210 - 15 = 195$ comitati hanno almeno un uomo.
:::

## Contare lo stesso caso due volte

Una mano è un insieme di 5 carte da un mazzo di 52 carte. Quante mani contengono almeno un asso? Il conteggio con il complementare dà la risposta subito. In totale le mani sono $\binom{52}{5} = 2\,598\,960$. Una mano senza assi ha le sue 5 carte tra le 48 carte che non sono assi, quindi ci sono $\binom{48}{5} = 1\,712\,304$ mani di questo tipo. Quindi
$$ \binom{52}{5} - \binom{48}{5} = 2\,598\,960 - 1\,712\,304 = 886\,656 $$
mani hanno almeno un asso.

::: pitfall pit:inx-double (Prima un asso)
Lan conta le mani con almeno un asso in un altro modo. «Prima scelgo un asso, in 4 modi. Poi scelgo le altre 4 carte tra le 51 carte rimaste, in $\binom{51}{4} = 249\,900$ modi. Quindi ci sono $4 \cdot 249\,900 = 999\,600$ mani.» La sua risposta è troppo grande. Guarda la mano con l'asso di picche, l'asso di cuori, e il 2, il 3 e il 4 di quadri. Il metodo di Lan la conta due volte: una volta con l'asso di picche come primo asso, e una volta con l'asso di cuori come primo asso. La @fig:inx-aces mostra i due modi. Una mano con tre assi viene contata tre volte, e una mano con quattro assi viene contata quattro volte.
:::

::: figure fig:inx-aces {fig=s21-inx-aces width=0.9}
Il metodo di Lan conta la stessa mano in due modi. Sopra, il primo asso è l'asso di picche, e l'asso di cuori sta tra le altre 4 carte. Sotto, il primo asso è l'asso di cuori. Le due scelte danno una stessa mano.
:::

L'errore suggerisce come mettere alla prova un metodo di conteggio: cerca un oggetto che il metodo conta in due modi. Se ne esiste uno, il metodo conta troppo. Ci sono due rimedi. Il primo rimedio è il conteggio con il complementare, come sopra. Il secondo rimedio è dividere gli oggetti in gruppi, in modo che ogni oggetto stia in un solo gruppo, e sommare i conteggi dei gruppi. Per gli assi, i gruppi sono le mani con esattamente 1, 2, 3 e 4 assi. Una mano con esattamente $k$ assi ha $k$ assi, scelti tra 4, e $5 - k$ altre carte, scelte tra 48, quindi per il [[multiplication-principle|principio di moltiplicazione]] queste mani sono $\binom{4}{k}\binom{48}{5-k}$.

| Assi | Mani |
| --- | --- |
| 1 | $\binom{4}{1}\binom{48}{4} = 4 \cdot 194\,580 = 778\,320$ |
| 2 | $\binom{4}{2}\binom{48}{3} = 6 \cdot 17\,296 = 103\,776$ |
| 3 | $\binom{4}{3}\binom{48}{2} = 4 \cdot 1128 = 4512$ |
| 4 | $\binom{4}{4}\binom{48}{1} = 1 \cdot 48 = 48$ |
| Somma | $886\,656$ |

I due rimedi danno lo stesso numero, come deve essere. Il conteggio di Lan è troppo grande: la differenza è $999\,600 - 886\,656 = 112\,944$. L'@exr:inx-lan spiega questa differenza.

::: check chk:inx-complement
1. Quanti codici di 4 cifre, da 0000 a 9999, hanno almeno una cifra che è 0 o 1?
2. Quante stringhe di 5 lettere, tra le 26 lettere dalla A alla Z, hanno almeno una vocale? Le vocali sono A, E, I, O e U.
3. Una classe ha 12 ragazze e 10 ragazzi. Quante squadre di 5 alunni hanno almeno una ragazza?
4. Tom dice: «Per contare le squadre di 3 tra 5 ragazze e 5 ragazzi con almeno una ragazza, prima scelgo una ragazza in 5 modi, poi altri 2 alunni tra 9 in 36 modi. Quindi ci sono 180 squadre.» Trova una squadra che Tom conta due volte, e trova la risposta giusta.
:::
