---
title: Pensa a un numero
source: content/S11-expressions-and-equations/01-letters/01-think-of-a-number.md
source_hash: "18c2006d"
translator: agent
reviewed_by: ""
---

Prova il trucco della @fig:let-opening con alcuni numeri tuoi. Parti da 7: raddoppialo e ottieni 14, aggiungi 6 e ottieni 20, dimezzalo e ottieni 10, sottrai 7 e ottieni 3. Parti da 100: ottieni 200, poi 206, poi 103, poi 3. La @fig:let-trick-table mostra sei numeri di partenza, e tutti arrivano a 3.

::: figure fig:let-trick-table {fig=s11-let-trick-table width=0.85}
Le righe sono diverse, ma l'ultima riga è 3 in ogni colonna.
:::

La tabella ci fa credere che la risposta sia sempre 3. Ma non lo dimostra. I numeri sono più di quanti una tabella possa contenere, e una tabella non può dirci che cosa succede a un numero che non c'è. Abbiamo bisogno di un modo per parlare di tutti i numeri insieme.

## Un nome per un numero qualsiasi

Il modo è dare un nome al numero segreto. Nella @fig:let-opening il nome è la lettera $n$. La lettera è come una scatola chiusa con un numero dentro: non vediamo il numero, ma possiamo comunque dire che cosa gli succede.

::: definition def:let-variable (Variabile) {lean="none: a word for a use of letters in school algebra, not a statement"}
Una **variabile** è una lettera che rappresenta un numero. Il numero può essere uno che non conosciamo ancora, oppure un numero qualsiasi di un insieme che scegliamo.
:::

La stessa lettera può contenere numeri diversi in momenti diversi, come la scatola nella @fig:let-box. Nel trucco, $n$ è il numero segreto del tuo amico. Domani un altro amico ha un altro numero segreto, e $n$ rappresenta quello.

::: figure fig:let-box {fig=s11-let-box width=0.6}
La scatola oggi può contenere 2, domani 5 e dopodomani 13. Il nome resta lo stesso.
:::

::: example ex:let-variables (Lettere nelle regole)
Ecco alcune regole con lettere.

- Una scatola contiene 6 uova. Allora $b$ scatole contengono $6 \times b$ uova. La lettera $b$ è il numero di scatole.
- Un taxi costa 3 euro per la partenza e 2 euro per ogni chilometro. Una corsa di $k$ chilometri costa $3 + 2 \times k$ euro. La lettera $k$ è il numero di chilometri.
- Oggi hai $a$ anni. Tra 5 anni avrai $a + 5$ anni.
:::

In matematica non tutte le lettere sono variabili. In «la corda è lunga $5$ m» la lettera m sta per «metri». È il nome di un'unità di misura e non rappresenta un numero. In «$a$ è un lato del triangolo» la lettera nomina un lato, e la lunghezza del lato è un numero che possiamo chiamare anch'esso $a$. Quando incontri una lettera, chiediti: quale numero rappresenta?

## Perché il trucco funziona

Ora possiamo dimostrare che il trucco dà sempre 3. Seguiamo la scatola nella @fig:let-opening e non guardiamo mai dentro.

::: proposition prop:let-trick (Il trucco dà 3)
Pensa a un numero, raddoppialo, aggiungi 6, dimezza il risultato e sottrai il numero che avevi pensato. La risposta è 3 per ogni numero di partenza.
:::

::: proof
Chiamiamo il numero di partenza $n$. Raddoppiarlo dà due scatole, $2n$. Aggiungere 6 dà due scatole e sei unità, $2n + 6$. Dimezzando, delle due scatole ne resta una e delle sei unità ne restano tre, quindi abbiamo $n + 3$. Se togliamo la scatola, cioè il numero di partenza, restano le tre unità. In nessun passo abbiamo usato il numero che c'è nella scatola, quindi la risposta è 3 per ogni numero.
:::

::: lean prop:let-trick
:::

La dimostrazione fa ciò che la tabella non poteva fare. La tabella controlla sei numeri. La dimostrazione usa una lettera per un numero qualsiasi, così controlla tutti i numeri insieme.

::: pitfall pit:let-fruit (Una lettera è un numero, non una cosa)
Alcuni studenti leggono $3a + 2b$ come «3 mele e 2 banane». Questa lettura porta presto a errori. Nella regola «una penna costa $a$ centesimi e un libro costa $b$ centesimi», la lettera $a$ è il prezzo di una penna in centesimi, che è un numero. Allora $3a + 2b$ è il prezzo di 3 penne e 2 libri. Di' sempre «$a$ è il numero di ...» oppure «$a$ è il prezzo di ...».
:::

::: check chk:let-variable
1. Fai il trucco con il numero di partenza 12. Ottieni 3?
2. Un biglietto dell'autobus costa 2 euro. Scrivi il costo di $t$ biglietti.
3. In «la scatola pesa $4$ kg», kg è una variabile?
4. Cambia il trucco in modo che la risposta sia sempre 5. Quale passo cambi?
:::
