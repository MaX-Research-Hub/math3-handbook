---
title: Dividere per un numero con due cifre
source: content/S4-big-numbers/06-long-division/05-ldiv-two-digit.md
source_hash: "025fb22e"
translator: agent
reviewed_by: ""
---

I quattro passaggi restano gli stessi quando il divisore ha due cifre. Solo il primo passaggio è più difficile: la tabellina del 12 o del 36 non la sai a memoria. Ci sono due modi per trovare ogni cifra. Puoi scrivere una tabellina del divisore, oppure puoi stimare e poi provare.

## Scrivere una tabellina del divisore

Una scuola ha 936 sedie e le mette in righe da 12. Quante righe ci sono? Dobbiamo calcolare $936 \div 12$. Per prima cosa Kim scrive la tabellina del 12 nella @fig:s4-ldiv-936x12 (a). Aggiunge 12 ogni volta: 12, 24, 36, e così via fino a 108.

::: figure fig:s4-ldiv-936x12 {fig=s4-ldiv-936x12 width=0.85}
$936 \div 12$. (a) La tabellina del 12 fino a $9 \times 12 = 108$. I due prodotti che servono nella divisione sono segnati. (b) La divisione in colonna: $936 \div 12 = 78$.
:::

Ora divide, come nella @fig:s4-ldiv-936x12 (b).

1. Le 9 centinaia sono poche per 12, quindi nessuna cifra va sopra il 9. Comincia con 93 decine.
2. Nella tabellina, 84 non è più di 93, ma 96 è più di 93. Quindi la cifra è 7. Scrivi 7 sopra il 3. Moltiplica: $7 \times 12 = 84$. Sottrai: $93 - 84 = 9$.
3. Abbassa il 6: 96 unità. La tabellina dice che $8 \times 12 = 96$. Scrivi 8 sopra il 6. Sottrai: 0.

Quindi $936 \div 12 = 78$, e la scuola ha 78 righe di sedie. Controlla: $78 \times 12 = 156 + 780 = 936$.

## Stima, poi prova

Scrivere una tabellina richiede tempo. Un altro modo è stimare ogni cifra e poi provarla. Per 93 decine da dividere per 12, pensa a 12 come circa 10: 93 diviso 10 è circa 9. Poi prova l'ipotesi, come nella @fig:s4-ldiv-tries.

::: figure fig:s4-ldiv-tries {fig=s4-ldiv-tries width=1}
Tre tentativi per la prima cifra di $936 \div 12$. 9 e 8 danno prodotti più grandi di 93. 7 dà 84, e il resto 9 è più piccolo di 12, quindi 7 è la cifra giusta.
:::

L'ipotesi 9 dà $9 \times 12 = 108$, che è più di 93, quindi 9 è troppo grande. L'ipotesi 8 dà 96, ancora troppo grande. L'ipotesi 7 dà 84, e $93 - 84 = 9$. Il resto 9 è più piccolo di 12, quindi 7 va bene.

::: proposition prop:ldiv-digit (La cifra giusta)
Una cifra del quoziente è giusta quando due cose sono vere. Il suo prodotto per il divisore non è più grande del numero che hai, e il resto dopo la sottrazione è più piccolo del divisore.
:::

::: proof (Perché funziona)
Il prodotto è il numero di blocchi che distribuiamo, e non possiamo distribuire più blocchi di quanti ne abbiamo. Quindi il prodotto non è più grande del numero. Il resto è quello che avanza. Se il resto fosse grande come il divisore, ogni vassoio potrebbe riceverne uno in più, e la cifra sarebbe troppo piccola. Quindi solo una cifra supera tutte e due le prove, come nella @fig:s4-ldiv-tries.
:::

## Quattro cifre diviso due cifre

::: example ex:ldiv-9072 (Tre passaggi con una tabellina)
Calcola $9072 \div 36$. Guarda la @fig:s4-ldiv-9072.

- Le 9 migliaia sono poche per 36. Comincia con 90 centinaia. Nella tabellina del 36, 72 va bene e 108 è troppo grande, quindi scrivi 2. $90 - 72 = 18$.
- Abbassa il 7: 187 decine. 180 va bene e 216 è troppo grande, quindi scrivi 5. $187 - 180 = 7$.
- Abbassa il 2: 72 unità. $72 = 2 \times 36$, quindi scrivi 2. Il resto è 0.

Quindi $9072 \div 36 = 252$. Controlla: $252 \times 36 = 1512 + 7560 = 9072$.
:::

::: figure fig:s4-ldiv-9072 {fig=s4-ldiv-9072 width=0.85}
$9072 \div 36$. (a) La tabellina del 36 fino a $9 \times 36 = 324$, con i prodotti che servono segnati. (b) La divisione in colonna: $9072 \div 36 = 252$.
:::

::: pitfall pit:ldiv-guess-low (Una stima può essere troppo piccola)
Ben divide 187 decine per 36. Pensa a 36 come circa 40, e 187 diviso 40 è circa 4. Scrive 4: $4 \times 36 = 144$, e $187 - 144 = 43$. Ma 43 è più grande di 36, quindi ci sta un altro 36. La cifra è 5, non 4. Dopo un'ipotesi, guarda sempre il resto.
:::

Una stima dà una prima ipotesi, e il resto ti dice se andare su o giù. Se il prodotto è troppo grande, prova con uno in meno. Se il resto è grande come il divisore, prova con uno in più.

::: check chk:ldiv-two-digit
1. Calcola $768 \div 12$. Scrivi prima la tabellina del 12.
2. Calcola $925 \div 25$. Stima ogni cifra, poi provala.
3. Calcola $2604 \div 21$, e controlla la risposta moltiplicando.
:::
