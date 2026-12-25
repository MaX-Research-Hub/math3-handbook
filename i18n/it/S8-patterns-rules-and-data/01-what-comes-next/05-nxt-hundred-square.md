---
title: Regolarità sulla tabella del cento e sul calendario
source: content/S8-patterns-rules-and-data/01-what-comes-next/05-nxt-hundred-square.md
source_hash: "6e0582f4"
translator: agent
reviewed_by: ""
---

Una tabella del cento ha 10 numeri in ogni riga. Quindi il numero sotto un numero è 10 in più, e il numero alla sua destra è 1 in più. Lan colora i numeri 2, 5, 8, 11 e così via su una tabella del cento. L'elenco sale a salti di 3. La @fig:nxt-square mostra il risultato.

::: figure fig:nxt-square {fig=s8-nxt-square width=0.62}
L'elenco 2, 5, 8, 11 e così via, colorato su una tabella del cento. Le caselle colorate formano linee inclinate che scendono verso sinistra.
:::

Le caselle colorate formano linee inclinate. Perché? Guarda 5 e 14. Il numero 14 è 9 in più di 5, e 9 è 3 salti di 3. Sulla tabella, 9 in più vuol dire una riga sotto e un posto a sinistra. Quindi le caselle colorate scendono e vanno a sinistra.

Un calendario funziona nello stesso modo, ma con 7 numeri in ogni riga. La @fig:nxt-calendar mostra i giorni di un mese.

::: figure fig:nxt-calendar {fig=s8-nxt-calendar width=0.75}
I giorni di un mese su un calendario, con una cornice intorno a quattro date: 9, 10, 16 e 17.
:::

::: proposition prop:nxt-calendar (Una settimana dopo)
Su un calendario, la data sotto un'altra data è 7 in più. La data alla sua destra è 1 in più.
:::

::: proof (Perché funziona)
Ogni riga del calendario è una settimana, e una settimana ha 7 giorni. La data sotto è lo stesso giorno della settimana successiva, quindi è 7 giorni dopo. La data alla destra è il giorno successivo.
:::

::: example ex:nxt-box-sums (Una cornice di quattro date)
Guarda la cornice nella @fig:nxt-calendar. Le date su una diagonale danno $9 + 17 = 26$. Le date sull'altra diagonale danno anche loro $10 + 16 = 26$. Questo vale per ogni cornice di quattro date. Chiama la data in alto a sinistra «la prima data». Le altre date sono 1 in più, 7 in più e 8 in più della prima. Una diagonale ha la prima data e 8 in più. L'altra diagonale ha 1 in più e 7 in più, e $1 + 7 = 8$. Quindi entrambe le somme sono 2 volte la prima data più 8.
:::

::: pitfall pit:nxt-ten-not-seven (Un calendario non è una tabella del cento)
Ben dice: «La data sotto 12 è 22.» Questo è vero su una tabella del cento, con 10 numeri in ogni riga. Un calendario ha 7 numeri in ogni riga, quindi la data sotto 12 è 19.
:::

::: check chk:nxt-hundred-square
1. Nella tabella del cento della @fig:nxt-square, è colorato 50? È colorato 52? Spiega con i salti.
2. Nel calendario della @fig:nxt-calendar, quale data sta sotto 20? Quale data sta due righe sopra 25?
3. Disegna una cornice intorno a 4, 5, 11 e 12. Controlla che le somme sulle due diagonali siano uguali.
:::
