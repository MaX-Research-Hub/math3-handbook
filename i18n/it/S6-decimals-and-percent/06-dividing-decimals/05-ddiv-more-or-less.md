---
title: Più o meno? Stima e verifica
source: content/S6-decimals-and-percent/06-dividing-decimals/05-ddiv-more-or-less.md
source_hash: "efd73dc2"
translator: agent
reviewed_by: ""
---

Una calcolatrice divide in fretta. Ma se premi un tasto sbagliato, dà una risposta sbagliata altrettanto in fretta. In questa sezione impari a dire quanto è grande la risposta prima di dividere.

## La risposta è più grande o più piccola?

Guarda la @fig:ddiv-shrink. Mostra 3 diviso cinque numeri.

::: figure fig:ddiv-shrink {fig=s6-ddiv-shrink width=0.85}
I risultati di $3 \div 3$, $3 \div 1.5$, $3 \div 1$, $3 \div 0.5$ e $3 \div 0.25$ come barre. La linea tratteggiata è a 3. Le ultime due barre sono più lunghe di 3.
:::

Quando dividiamo 3 per 1, la risposta è 3. Quando dividiamo per un numero più grande di 1, la risposta è più piccola di 3. Quando dividiamo per un numero più piccolo di 1, la risposta è più grande di 3.

::: proposition prop:ddiv-more-or-less (Più o meno)
Siano $a$ e $b$ numeri più grandi di 0.

- Se $b$ è più grande di 1, allora $a \div b$ è più piccolo di $a$.
- Se $b$ è 1, allora $a \div b$ è $a$.
- Se $b$ è più piccolo di 1, allora $a \div b$ è più grande di $a$.
:::

::: proof (Perché funziona)
Sia $q = a \div b$, quindi $q \times b = a$. Se $q$ non fosse più piccolo di $a$ e $b$ fosse più grande di 1, allora $q \times b$ sarebbe più grande di $a \times 1 = a$. Ma $q \times b$ è uguale ad $a$, quindi $q$ è più piccolo di $a$. Il caso in cui $b$ è più piccolo di 1 è analogo, con le parole «più» e «meno» invertite. Nella @fig:ddiv-shrink, un salto di lunghezza $b$ più corto di 1 sta più di 3 volte in 3.
:::

## Stima prima

Per stimare una divisione, arrotonda i numeri in modo che siano facili da dividere. Poi confronta la tua risposta con la stima.

::: example ex:ddiv-estimate (Stima un quoziente)
Stima $38.4 \div 7.8$. Arrotonda a $40 \div 8 = 5$. La risposta esatta è $384 \div 78 = 4.923\ldots$, vicina a 5. Se ottieni 0.49 o 49, la virgola è nel posto sbagliato.
:::

::: example ex:ddiv-estimate-small (Un divisore piccolo)
Stima $6.3 \div 0.29$. Arrotonda 0.29 a 0.3. Allora $6.3 \div 0.3 = 63 \div 3 = 21$. Il divisore è più piccolo di 1, quindi la risposta è più grande di 6.3. La risposta esatta è $630 \div 29$, circa 21.7.
:::

Verifica sempre una divisione anche con una moltiplicazione. Se $a \div b = q$, allora $q \times b$ deve essere $a$.

::: pitfall pit:ddiv-wrong-question (Quale divisione?)
Una storia può chiedere $a \div b$ oppure $b \div a$. «1.5 L di succo in tazze da 0.25 L» chiede quante volte 0.25 sta in 1.5, quindi è $1.5 \div 0.25 = 6$. Alcuni calcolano $0.25 \div 1.5$ perché confondono i due numeri. Chiediti: che cos'è un gruppo, e che cosa mettiamo nei gruppi?
:::

## Gioco: Più o meno?

Un gioco per due giocatori. Prepara 12 carte. Su ogni carta scrivi una divisione con un decimale, come $8 \div 0.5$ oppure $0.9 \div 3$. La @fig:ddiv-game-cards mostra sei carte.

::: figure fig:ddiv-game-cards {fig=s6-ddiv-game-cards width=1}
Sei carte per il gioco. Sulle carte colorate la risposta è più grande del primo numero. Sulle carte bianche la risposta è più piccola del primo numero oppure è uguale.
:::

1. Metti le carte coperte in un mucchio.
2. Al tuo turno, prendi una carta. Di' «più» se la risposta è più grande del primo numero, oppure «meno» se è più piccola o uguale. Spiega perché: «0.5 è più piccolo di 1, quindi la risposta è più grande».
3. Poi trova la risposta. Il compagno la verifica con una moltiplicazione.
4. Guadagni 1 punto per «più» o «meno» con la spiegazione giusta, e 1 punto per la risposta giusta.
5. Dopo 6 turni ciascuno, vince chi ha più punti.

Per rendere il gioco più difficile, usa divisori con due cifre decimali, come $1.2 \div 0.04$.

::: check chk:ddiv-more-or-less
1. Di' «più grande di 12» o «più piccolo di 12» per ogni risultato, poi calcolalo: $12 \div 0.4$, $12 \div 1.5$, $12 \div 0.75$.
2. Stima $47.6 \div 6.8$. Poi trova la risposta esatta.
3. Con 2.4 kg di farina si riempiono sacchetti da 0.3 kg. Scrivi la divisione e trova quanti sacchetti si riempiono.
:::
