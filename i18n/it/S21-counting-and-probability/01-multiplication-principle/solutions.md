---
title: Soluzioni
source: content/S21-counting-and-probability/01-multiplication-principle/solutions.md
source_hash: "f8abf5e7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mpr-lists
1. 56, 57, 58, 65, 67, 68, 75, 76, 78, 85, 86, 87. Ci sono 12 numeri, 4 gruppi di 3.
2. TTT, TTC, TCT, TCC, CTT, CTC, CCT, CCC.
3. Due sfide, AAA e BBB.
:::

::: answer chk:mpr-product
1. $5 \cdot 4 \cdot 3 = 60$.
2. $10^4 = 10\,000$ codici, e $10 \cdot 9 \cdot 8 \cdot 7 = 5040$ con quattro cifre diverse.
3. Il capitano ha 25 opzioni, e per ogni capitano il vicecapitano ne ha 24. Quindi ci sono $25 \cdot 24 = 600$ modi.
4. Dopo AA e BB l'albero si ferma, e dopo AB e BA ha altri due rami. Il numero di opzioni alla terza partita dipende dalle prime due.
:::

::: answer chk:mpr-addition
1. Ogni libro è di esattamente un tipo, quindi ci sono $6 + 4 + 5 = 15$ modi.
2. Passando per $B$ ci sono ora $3 \cdot 3 = 9$ percorsi, e con i 2 percorsi diretti ce ne sono 11.
3. La prima cifra ha 9 opzioni, da 1 a 9, e la seconda cifra ha 9 opzioni, una qualsiasi tranne la prima. Quindi ci sono 81 numeri. Inoltre ci sono 90 numeri da 10 a 99, e 9 di essi hanno cifre uguali, quindi $90 - 9 = 81$.
4. L'ultima cifra è 1, 3, 5, 7 o 9: 5 opzioni. La prima cifra non è 0 e non è l'ultima cifra: 8 opzioni. La cifra centrale: 8 opzioni. Quindi ci sono $5 \cdot 8 \cdot 8 = 320$. Qui non servono casi, perché l'ultima cifra non è mai 0.
:::

::: answer chk:mpr-words
1. $3^5 = 243$.
2. $10^6 = 1\,000\,000$ e $26^6 = 308\,915\,776$.
3. $\{\ \}$ dà NN, $\{1\}$ dà SN, $\{2\}$ dà NS, e $\{1, 2\}$ dà SS.
4. $1024 = 2^{10}$, quindi ha 10 elementi.
:::

## Esercizi

::: solution exr:mpr-list-coins
Ci sono $6 \cdot 6 = 36$ esiti. Con il dado rosso per primo: $(1, 4)$, $(2, 3)$, $(3, 2)$, $(4, 1)$.
:::

::: solution exr:mpr-menu
Il passo della salsa ha $3 + 1 = 4$ opzioni, quindi ci sono $4 \cdot 6 \cdot 4 = 96$ panini.
:::

::: solution exr:mpr-quiz
Ogni domanda ha 2 opzioni, quindi ci sono $2^{10} = 1024$ modi. Se si può lasciare in bianco, ogni domanda ha 3 opzioni, e ci sono $3^{10} = 59\,049$ modi.
:::

::: solution exr:mpr-officers
$12 \cdot 11 \cdot 10 = 1320$.
:::

::: solution exr:mpr-strings-count
(a) $5^4 = 625$. (b) $5 \cdot 4 \cdot 3 \cdot 2 = 120$. (c) La prima e l'ultima lettera hanno 2 opzioni ciascuna, e le due lettere centrali 5 opzioni ciascuna: $2 \cdot 5 \cdot 5 \cdot 2 = 100$.
:::

::: solution exr:mpr-subsets-count
$2^6 = 64$ sottoinsiemi. Un sottoinsieme che contiene 1 è determinato dalla scelta degli elementi tra 2 e 6, quindi ce ne sono $2^5 = 32$. Un sottoinsieme che non contiene né 1 né 2 è un sottoinsieme di $\{3, 4, 5, 6\}$, quindi ce ne sono $2^4 = 16$.
:::

::: solution exr:mpr-odd-even
Con quattro cifre diverse: $9 \cdot 9 \cdot 8 \cdot 7 = 4536$. Pari, con ultima cifra 0: $9 \cdot 8 \cdot 7 = 504$. Pari, con ultima cifra 2, 4, 6 o 8: l'ultima cifra ha 4 opzioni, la prima 8, poi la seconda 8 e la terza 7, quindi $4 \cdot 8 \cdot 8 \cdot 7 = 1792$. In totale $504 + 1792 = 2296$.
:::

::: solution exr:mpr-routes
L'andata ha $4 \cdot 3 + 2 = 14$ percorsi, quindi ci sono $14 \cdot 14 = 196$ viaggi di andata e ritorno. Senza usare due volte la stessa strada: se il tragitto di andata passa per $Q$ (12 percorsi), quello di ritorno ha $3 \cdot 2 + 2 = 8$ percorsi. Se il tragitto di andata è diretto (2 percorsi), quello di ritorno ha $4 \cdot 3 + 1 = 13$ percorsi. Quindi ci sono $12 \cdot 8 + 2 \cdot 13 = 122$ viaggi.
:::

::: solution exr:mpr-divisors-count
(a) $4 \cdot 3 \cdot 2 = 24$. (b) $10^6 = 2^6 \cdot 5^6$ ha $7 \cdot 7 = 49$ divisori. Un divisore dispari di 360 non ha fattore 2, quindi è della forma $3^b \cdot 5^c$, e ce ne sono $3 \cdot 2 = 6$.
:::

::: solution exr:mpr-flags
La prima striscia ha 4 opzioni, la seconda 3 (non il colore della prima), e la terza 3 (non il colore della seconda). Quindi ci sono $4 \cdot 3 \cdot 3 = 36$ bandiere. Con tre colori diversi ce ne sono $4 \cdot 3 \cdot 2 = 24$.
:::

::: solution exr:mpr-plates-safe
$26^3 \cdot 10^3 = 17\,576\,000$, quindi è sufficiente. Con 3 lettere e 2 cifre ci sono solo $1\,757\,600$ targhe, quindi 3 lettere richiedono 3 cifre. Con 3 cifre e 2 lettere ci sono $676\,000$ targhe, e con 3 lettere $17\,576\,000$, quindi 3 cifre richiedono 3 lettere.
:::

::: solution exr:mpr-at-least-one
Ci sono $10^5$ stringhe, e $9^5 = 59\,049$ di esse non hanno il 7. Ogni stringa o non ha il 7 o ha almeno un 7, quindi $100\,000 - 59\,049 = 40\,951$ stringhe hanno almeno un 7.
:::

::: hint exr:mpr-palindromes
Un palindromo di cinque cifre è determinato dalle sue prime tre cifre.
:::

::: solution exr:mpr-palindromes
Un palindromo $abcba$ è determinato da $a$, $b$ e $c$, dove $a$ non è 0. Quindi ci sono $9 \cdot 10 \cdot 10 = 900$. Anche un palindromo $abccba$ di sei cifre è determinato da $a$, $b$ e $c$, quindi ci sono di nuovo 900.
:::

::: hint exr:mpr-dominoes
Scrivi ogni domino con il numero minore per primo. Conta i domino per ogni valore del numero minore.
:::

::: solution exr:mpr-dominoes
Scrivi un domino come $(a, b)$ con $a \le b$. Per $a = 0$, $b$ ha 7 opzioni, per $a = 1$ ne ha 6, e così via, fino a 1 opzione per $a = 6$. Ogni domino rientra esattamente in uno di questi casi, quindi ci sono $7 + 6 + 5 + 4 + 3 + 2 + 1 = 28$ domino.
:::

::: hint exr:mpr-rectangles
Un rettangolo è determinato dalle sue linee superiore e inferiore e dalle sue linee sinistra e destra.
:::

::: solution exr:mpr-rectangles
Scegli due delle 6 linee orizzontali. Come coppia ordinata di linee diverse questo dà $6 \cdot 5 = 30$ opzioni, e ogni coppia di linee compare due volte, una in ogni ordine. Quindi ci sono 15 coppie di linee orizzontali, e allo stesso modo 15 coppie di linee verticali. Ogni scelta delle due coppie dà esattamente un rettangolo, quindi ci sono $15 \cdot 15 = 225$ rettangoli.
:::

::: hint exr:mpr-pairs-of-subsets
Guarda un elemento di $A$. Dove può trovarsi?
:::

::: solution exr:mpr-pairs-of-subsets
Ogni elemento $x$ di $A$ ha esattamente 3 opzioni: $x$ è in $B$ (e quindi anche in $C$), oppure $x$ è in $C$ e non in $B$, oppure $x$ non è in $C$. Le scelte per gli $n$ elementi fissano $B$ e $C$, e ogni elenco di scelte dà una coppia. Quindi ci sono $3^n$ coppie. Per $n = 1$ le coppie sono $(\{\ \}, \{\ \})$, $(\{\ \}, \{1\})$ e $(\{1\}, \{1\})$: ce ne sono 3. Per $n = 2$ l'elenco ha 9 coppie.
:::
