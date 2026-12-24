---
title: Soluzioni
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/solutions.md
source_hash: "f4e71844"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inx-complement
1. I codici senza 0 e senza 1 hanno 8 scelte per ogni cifra, quindi ce ne sono $8^4 = 4096$. Perciò $10\,000 - 4096 = 5904$ codici hanno uno 0 o un 1.
2. $26^5 - 21^5 = 11\,881\,376 - 4\,084\,101 = 7\,797\,275$.
3. $\binom{22}{5} - \binom{10}{5} = 26\,334 - 252 = 26\,082$.
4. Una squadra di due ragazze e un ragazzo, come Anna, Bea e Cal, compare due volte: una volta con Anna come prima ragazza e una volta con Bea. Una squadra di tre ragazze compare tre volte. La risposta corretta è $\binom{10}{3} - \binom{5}{3} = 120 - 10 = 110$.
:::

::: answer chk:inx-two
1. $32 + 21 - 10 = 43$ persone hanno un gatto o un cane, quindi $50 - 43 = 7$ non hanno nessuno dei due. Le regioni contengono 22 (solo gatto), 10 (tutti e due), 11 (solo cane) e 7 (nessuno dei due).
2. Ci sono 50 multipli di 4 e 33 multipli di 6. Un numero è divisibile sia per 4 sia per 6 esattamente quando è divisibile per 12, e ci sono 16 multipli di 12. Quindi $50 + 33 - 16 = 67$.
3. $|A \cap B| = |A| + |B| - |A \cup B| = 12 + 9 - 17 = 4$.
4. $5 \cdot 26 \cdot 26 = 3380$ stringhe iniziano con una vocale, 3380 finiscono con una vocale e $5 \cdot 26 \cdot 5 = 650$ fanno entrambe le cose. Quindi $3380 + 3380 - 650 = 6110$.
:::

::: answer chk:inx-three
1. Ci sono 60, 40 e 24 multipli di 2, 3 e 5, poi 20, 12 e 8 multipli di 6, 10 e 15, e 4 multipli di 30. Quindi $60 + 40 + 24 - 20 - 12 - 8 + 4 = 88$ numeri sono divisibili per 2, 3 o 5, e $120 - 88 = 32$ non lo sono per nessuno.
2. $30 + 25 + 20 - 10 - 8 - 6 + 3 = 54$ persone parlano almeno una lingua, quindi $60 - 54 = 6$ non ne parlano nessuna.
3. $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 = 81 - 48 + 3 = 36$.
4. $|A \cup B \cup C \cup D| = |A| + |B| + |C| + |D| - |A \cap B| - |A \cap C| - |A \cap D| - |B \cap C| - |B \cap D| - |C \cap D| + |A \cap B \cap C| + |A \cap B \cap D| + |A \cap C \cap D| + |B \cap C \cap D| - |A \cap B \cap C \cap D|$. Ha $4 + 6 + 4 + 1 = 15$ termini.
:::

::: answer chk:inx-derange
1. $D_6 = 720 - 720 + 360 - 120 + 30 - 6 + 1 = 265$.
2. Le permutazioni sono 1 2 3, 1 3 2, 2 1 3, 2 3 1, 3 1 2 e 3 2 1. Solo 2 3 1 e 3 1 2 spostano ogni oggetto.
3. Scegli lo studente, in 6 modi. Le altre 5 verifiche formano una dismutazione, in $D_5 = 44$ modi. Quindi ci sono $6 \cdot 44 = 264$ modi.
4. La somma tra parentesi del @thm:inx-derange è vicina a $\frac{1}{e}$, quindi $D_n$ è vicino a $\frac{n!}{e}$. Qui $\frac{720}{e} \approx 264.87$ e $D_6 = 265$ è il numero intero più vicino.
:::

## Esercizi

::: solution exr:inx-codes
(a) $10^5 - 9^5 = 100\,000 - 59\,049 = 40\,951$. (b) I codici senza cifre pari usano solo 1, 3, 5, 7 e 9, quindi ce ne sono $5^5 = 3125$, e $100\,000 - 3125 = 96\,875$ codici hanno una cifra pari. (c) Solo 10 codici hanno cinque cifre uguali, quindi $100\,000 - 10 = 99\,990$ codici non sono di questo tipo.
:::

::: solution exr:inx-committee
Ci sono $\binom{14}{5} = 2002$ comitati. (a) Solo $\binom{6}{5} = 6$ comitati non hanno nessuna donna, quindi $2002 - 6 = 1996$ hanno almeno una donna. (b) Anche $\binom{8}{5} = 56$ comitati non hanno nessun uomo. Un comitato non può non avere né donne né uomini, quindi i due gruppi da escludere non si sovrappongono, e $2002 - 6 - 56 = 1940$ comitati hanno donne e uomini.
:::

::: solution exr:inx-venn-fill
Tutte e due: 15. Solo biologia: $45 - 15 = 30$. Solo fisica: $38 - 15 = 23$. Almeno una materia: $45 + 38 - 15 = 68$, quindi $100 - 68 = 32$ non studiano nessuna delle due. Perciò 23 studenti studiano fisica e non biologia.
:::

::: solution exr:inx-divisible
Ci sono 166 multipli di 3, 71 multipli di 7 e 23 multipli di 21. Quindi $166 + 71 - 23 = 214$ numeri sono divisibili per 3 o per 7, e $500 - 214 = 286$ non lo sono per nessuno dei due.
:::

::: solution exr:inx-three-sets
$|A \cup B \cup C| = 20 + 15 + 12 - 6 - 5 - 4 + 2 = 34$.
:::

::: solution exr:inx-d7
$D_7 = 5040 - 5040 + 2520 - 840 + 210 - 42 + 7 - 1 = 1854$. La frazione è $\frac{1854}{5040} \approx 0.367857$, mentre $\frac{1}{e} \approx 0.367879$. Differiscono di circa 0.00002.
:::

::: solution exr:inx-lan
Prendi una mano con esattamente $k$ assi. Il primo passo di Lan sceglie un asso, e le altre 4 carte sono il resto della mano. Ciascuno dei $k$ assi della mano può essere il primo asso scelto, e ogni scelta produce la mano una volta, quindi il metodo conta la mano $k$ volte. Perciò il conteggio di Lan è
$$ 1 \cdot 778\,320 + 2 \cdot 103\,776 + 3 \cdot 4512 + 4 \cdot 48 = 999\,600. $$
Il conteggio corretto conta ogni mano una volta. La differenza è $1 \cdot 103\,776 + 2 \cdot 4512 + 3 \cdot 48 = 112\,944$, cioè le ripetizioni delle mani con 2, 3 e 4 assi.
:::

::: solution exr:inx-dice
(a) $216 - 5^3 = 216 - 125 = 91$. (b) Sia $A$ l'insieme degli esiti senza 6 e $B$ quello degli esiti senza 1. Allora $|A| = |B| = 125$ e $|A \cap B| = 4^3 = 64$, quindi $|A \cup B| = 125 + 125 - 64 = 186$. Gli esiti con un 6 e un 1 sono il complementare: $216 - 186 = 30$.
:::

::: solution exr:inx-row
Ci sono $6! = 720$ modi in totale. (a) Se Anna e Bao sono seduti insieme, consideriamoli come un unico blocco. Il blocco e le altre 4 persone possono essere disposti in $5! = 120$ modi, e il blocco ha 2 ordini interni, quindi ci sono 240 modi così. Perciò $720 - 240 = 480$ modi li tengono separati. (b) Anna è per prima in $5! = 120$ modi, Bao è ultimo in 120 modi, e le due cose succedono insieme in $4! = 24$ modi. Quindi $120 + 120 - 24 = 216$ modi sono da escludere, e ne restano $720 - 216 = 504$.
:::

::: solution exr:inx-bits
Ci sono $2^8 = 256$ stringhe. Una stringa non ha cifre 1, e 8 stringhe hanno esattamente una cifra 1. Quindi $256 - 1 - 8 = 247$ stringhe ne hanno almeno due.
:::

::: solution exr:inx-coprime
Siano $A_2$, $A_3$, $A_5$ e $A_7$ i multipli di 2, 3, 5 e 7 da 1 a 210. Allora $S_1 = 105 + 70 + 42 + 30 = 247$. Le intersezioni di due insiemi sono i multipli di 6, 10, 14, 15, 21 e 35, quindi $S_2 = 35 + 21 + 15 + 14 + 10 + 6 = 101$. Le intersezioni di tre insiemi sono i multipli di 30, 42, 70 e 105, quindi $S_3 = 7 + 5 + 3 + 2 = 17$. Infine, $S_4 = 1$, per 210. Perciò l'unione ha $247 - 101 + 17 - 1 = 162$ elementi, e $210 - 162 = 48$ numeri non sono divisibili per nessuno dei quattro primi.
:::

::: solution exr:inx-toys
Sia $A_i$ l'insieme dei modi in cui il bambino $i$ non riceve nessun giocattolo. Ogni giocattolo ha 3 scelte in totale, 2 scelte se un dato bambino non riceve niente, e 1 scelta se due dati bambini non ricevono niente. Quindi la risposta è $3^6 - 3 \cdot 2^6 + 3 \cdot 1^6 - 0 = 729 - 192 + 3 = 540$.
:::

::: solution exr:inx-six-friends
Per la @prop:inx-fixed, esattamente 2 amici pescano il proprio nome in $\binom{6}{2} D_4 = 15 \cdot 9 = 135$ sorteggi. Almeno un amico pesca il proprio nome in $6! - D_6 = 720 - 265 = 455$ sorteggi.
:::

::: hint exr:inx-recurrence
In una dismutazione, l'oggetto 1 va in una posizione $j \ne 1$. Separa le dismutazioni in cui l'oggetto $j$ va nella posizione 1 dalle altre.
:::

::: solution exr:inx-recurrence
In una dismutazione di $1, \dots, n$, l'oggetto 1 va in una posizione $j \ne 1$, in $n - 1$ modi. Fissato $j$, ci sono due tipi di dismutazioni.

Se l'oggetto $j$ va nella posizione 1, allora 1 e $j$ scambiano le loro posizioni. Gli altri $n - 2$ oggetti riempiono le altre $n - 2$ posizioni, nessuno nella propria posizione. Queste dismutazioni sono $D_{n-2}$.

Se l'oggetto $j$ non va nella posizione 1, allora gli $n - 1$ oggetti diversi da 1 riempiono le $n - 1$ posizioni diverse da $j$. Ogni oggetto $i \ne j$ deve evitare la posizione $i$, e l'oggetto $j$ deve evitare la posizione 1. Considera la posizione 1 come la posizione propria di $j$. Allora si tratta di dismutazioni di $n - 1$ oggetti, e ce ne sono $D_{n-1}$.

Perciò per ogni $j$ ci sono $D_{n-1} + D_{n-2}$ dismutazioni, e in totale $(n - 1)(D_{n-1} + D_{n-2})$. Verifica: $D_5 = 4(9 + 2) = 44$ e $D_6 = 5(44 + 9) = 265$.
:::

::: hint exr:inx-exactly-one
Conta quante volte l'espressione conta un elemento che appartiene a esattamente uno, due o tre degli insiemi.
:::

::: solution exr:inx-exactly-one
Un elemento che appartiene a un solo insieme è contato una volta in $|A| + |B| + |C|$ e non compare in nessuna intersezione, quindi è contato 1 volta. Un elemento che appartiene a esattamente due insiemi è contato 2 volte nella prima somma e compare in una intersezione di due insiemi, quindi è contato $2 - 2 \cdot 1 = 0$ volte. Un elemento che appartiene a tutti e tre gli insiemi è contato $3 - 2 \cdot 3 + 3 \cdot 1 = 0$ volte. Quindi l'espressione conta esattamente gli elementi che appartengono a un solo insieme.
:::

::: hint exr:inx-squares-cubes
Un numero che è sia un quadrato sia un cubo è una sesta potenza.
:::

::: solution exr:inx-squares-cubes
I quadrati sono $1^2, \dots, 31^2$, poiché $31^2 = 961$ e $32^2 = 1024$: 31 numeri. I cubi sono $1^3, \dots, 10^3$: 10 numeri. Un numero che è un quadrato e un cubo è una sesta potenza, e le potenze seste fino a 1000 sono 1, 64 e 729. Quindi $31 + 10 - 3 = 38$ numeri sono un quadrato o un cubo, e $1000 - 38 = 962$ non lo sono.
:::

::: hint exr:inx-couples
Sia $A_i$ l'insieme dei modi di sedersi in cui la coppia $i$ è seduta vicina. Unisci ogni coppia in un unico blocco e ricorda i due ordini interni di un blocco.
:::

::: solution exr:inx-couples
Fissiamo $k$ coppie sedute vicine e uniamo ciascuna in un blocco. Allora $8 - k$ blocchi e persone sono in fila in $(8 - k)!$ modi, e ogni blocco ha 2 ordini. Quindi $N_k = 2^k (8 - k)!$. Per il principio di inclusione-esclusione, i modi di sedersi con almeno una coppia vicina sono
$$ 4 \cdot 2 \cdot 5040 - 6 \cdot 4 \cdot 720 + 4 \cdot 8 \cdot 120 - 1 \cdot 16 \cdot 24 = 40\,320 - 17\,280 + 3840 - 384 = 26\,496. $$
In tutto i modi di sedersi sono $8! = 40\,320$, quindi in $40\,320 - 26\,496 = 13\,824$ modi tutte le coppie sono separate.
:::

::: hint exr:inx-parity
Per (a), la somma del @thm:inx-derange per $n$ è la somma per $n - 1$ più un termine in più. Per (b), usa (a) e l'induzione su $n$.
:::

::: solution exr:inx-parity
(a) Per il @thm:inx-derange,
$$ D_n = n \cdot (n - 1)!\left(1 - \frac{1}{1!} + \dots + (-1)^{n-1}\frac{1}{(n-1)!}\right) + n!\,(-1)^n\frac{1}{n!} = n D_{n-1} + (-1)^n. $$

(b) Per $n = 1$, $D_1 = 0$ è pari. Supponiamo che l'enunciato sia vero per $n - 1$. Se $n$ è pari, allora $n D_{n-1}$ è pari, quindi $D_n = n D_{n-1} + 1$ è dispari. Se $n$ è dispari, allora $n - 1$ è pari, quindi $D_{n-1}$ è dispari, $n D_{n-1}$ è dispari, e $D_n = n D_{n-1} - 1$ è pari. Per induzione l'enunciato è vero per ogni $n \ge 1$.
:::
