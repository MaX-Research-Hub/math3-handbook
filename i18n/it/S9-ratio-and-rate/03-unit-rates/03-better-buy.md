---
title: Qual è l'acquisto più conveniente?
source: content/S9-ratio-and-rate/03-unit-rates/03-better-buy.md
source_hash: "5729c759"
translator: agent
reviewed_by: ""
---

Torniamo al negozio dell'inizio del capitolo. Una confezione di 6 vasetti di yogurt costa 54 e una confezione di 8 vasetti costa 64. Leo vuole pagare meno per ogni vasetto. La confezione piccola costa meno, ma contiene meno vasetti. Per confrontare le confezioni nel modo giusto, Leo deve confrontare lo stesso numero di vasetti. La @fig:urt-common-amount porta entrambe le confezioni a 24 vasetti.

::: figure fig:urt-common-amount {fig=s9-urt-common-amount width=1}
Le due confezioni portate allo stesso numero di vasetti. Quattro confezioni da 6 vasetti formano 24 vasetti e costano 216. Tre confezioni da 8 vasetti formano 24 vasetti e costano 192.
:::

Per 24 vasetti, le confezioni piccole costano 216 e le confezioni grandi costano 192. La confezione grande è l'acquisto più conveniente. Questo metodo funziona, ma prima devi trovare un numero comune di vasetti. C'è un modo più breve: confronta il prezzo di 1 vasetto.

## Il prezzo unitario

::: definition def:urt-unit-price (Prezzo unitario) {lean="none: school language for the price of one unit of a thing that is sold"}
Il **prezzo unitario** di una cosa in vendita è il prezzo di 1 unità: il prezzo di 1 vasetto, 1 kg, 1 litro o 1 metro.
:::

Un prezzo unitario è un valore unitario: è il prezzo per 1 unità della quantità. Lo trovi con una divisione, prezzo diviso quantità. Per le due confezioni, $54 \div 6 = 9$ a vasetto e $64 \div 8 = 8$ a vasetto. La confezione grande ha il prezzo unitario più basso, quindi è l'acquisto più conveniente. È quello che diceva la @fig:urt-common-amount.

Nei negozi il prezzo unitario si trova spesso sull'etichetta dello scaffale, sotto il prezzo della confezione. Per quello che si vende a peso, l'etichetta mostra il prezzo al chilogrammo o all'etto, cioè per 100 g. Per le bevande mostra il prezzo al litro.

## Perché il prezzo unitario decide

Se due confezioni hanno lo stesso prezzo unitario, a parità di quantità costano uguale. Se i prezzi unitari sono diversi, la confezione con il prezzo unitario più basso dà il prezzo più basso per ogni quantità.

::: proposition prop:urt-lower-unit-price (Conviene il prezzo unitario più basso)
La confezione A ha il prezzo unitario $a$ e la confezione B ha il prezzo unitario $b$, con $a < b$. Allora, per qualsiasi quantità $n$, $n$ unità costano meno al prezzo della confezione A che al prezzo della confezione B.
:::

::: proof
Per la @prop:urt-times-amount, $n$ unità al prezzo della confezione A costano $n \times a$, e $n$ unità al prezzo della confezione B costano $n \times b$. Ciascuna delle $n$ unità costa $a$ nel primo caso e $b$ nel secondo, e $a$ è minore di $b$. Quindi $n$ gruppi di $a$ fanno meno di $n$ gruppi di $b$, e $n \times a < n \times b$.
:::

Nell'introduzione, $n = 24$ dà $24 \times 9 = 216$ e $24 \times 8 = 192$. Questi sono i numeri della @fig:urt-common-amount.

::: example ex:urt-cheap-not-best (Una confezione che costa meno ma non conviene)
La confezione di 6 vasetti costa 54 e la confezione di 8 vasetti costa 64. La confezione da 6 costa meno: 54 è meno di 64. Ma non è l'acquisto più conveniente, perché ogni vasetto costa 9 in quella confezione e solo 8 nell'altra. Se una confezione costa meno, non è detto che costi meno ogni vasetto. Per trovare l'acquisto più conveniente, confronta sempre i prezzi unitari, non i prezzi delle confezioni.
:::

## Masse decimali

In questo libro, i prezzi sono numeri interi. Ma una massa è spesso un decimale, come 2.5 kg, e allora il prezzo unitario può essere un decimale. La @fig:urt-rice mostra tre sacchi di riso.

::: figure fig:urt-rice {fig=s9-urt-rice width=1}
Tre sacchi di riso: 1 kg per 18, 2.5 kg per 40 e 4 kg per 60. L'altezza di ogni barra è il prezzo di 1 kg: 18, 16 e 15.
:::

::: example ex:urt-rice (Tre sacchi di riso)
Trova il prezzo unitario di ogni sacco di riso nella @fig:urt-rice.

Passo 1. Il sacco da 1 kg costa 18, quindi il prezzo unitario è 18 al chilogrammo.

Passo 2. Il sacco da 2.5 kg costa 40. Dividi: $40 \div 2.5$. Moltiplica entrambi i numeri per 10, così il quoziente non cambia: $400 \div 25 = 16$. Il prezzo unitario è 16 al chilogrammo.

Passo 3. Il sacco da 4 kg costa 60. Dividi: $60 \div 4 = 15$. Il prezzo unitario è 15 al chilogrammo.

Passo 4. Confronta: $15 < 16 < 18$. Il sacco da 4 kg ha il prezzo unitario più basso, quindi è l'acquisto più conveniente.
:::

Il quoziente può essere anche un decimale. La farina costa 25 per un sacco da 2 kg e 60 per un sacco da 5 kg. I prezzi unitari sono $25 \div 2 = 12.5$ e $60 \div 5 = 12$ al chilogrammo. Con le nostre monete non si può pagare 12.5, ma il prezzo unitario è un numero che serve a confrontare, non un prezzo da pagare. Il sacco da 5 kg è l'acquisto più conveniente: si risparmia 0.5 per ogni chilogrammo.

## I prezzi all'etto

Per le confezioni piccole, il prezzo al chilogrammo può essere un numero grande, e il prezzo di 1 g è un decimale piccolo con molti zeri. Quindi le etichette dello scaffale indicano spesso il prezzo per 100 g, cioè all'etto. La @fig:urt-per-100g mostra due barattoli di miele divisi in pezzi da 100 g.

::: figure fig:urt-per-100g {fig=s9-urt-per-100g width=1}
Due barattoli di miele: il barattolo A ha 250 g per 30 e il barattolo B ha 400 g per 44. Nel barattolo A ogni pezzo da 100 g costa 12, e gli ultimi 50 g costano 6. Nel barattolo B ogni pezzo da 100 g costa 11.
:::

Il barattolo A ha 250 g, che sono 2.5 pezzi da 100 g. Quindi 100 g costano $30 \div 2.5 = 12$. Il barattolo B ha 400 g, che sono 4 pezzi da 100 g. Quindi 100 g costano $44 \div 4 = 11$. Il barattolo B ha il prezzo per 100 g più basso, quindi è l'acquisto più conveniente. Puoi confrontare i prezzi per 100 g o i prezzi al chilogrammo: la risposta è la stessa, perché per ogni barattolo il prezzo al chilogrammo è 10 volte il prezzo per 100 g.

## Quanto compri con un'unità di denaro

In ogni prezzo c'è un secondo valore unitario: la quantità che compri con 1 unità di denaro. Per lo yogurt, 6 vasetti per 54 danno $\tfrac{6}{54} = \tfrac{1}{9}$ di vasetto per 1, e 8 vasetti per 64 danno $\tfrac{8}{64} = \tfrac{1}{8}$ di vasetto per 1. Ora conviene il numero più grande, perché $\tfrac{1}{8}$ di vasetto è più di $\tfrac{1}{9}$ di vasetto.

::: example ex:urt-juice (Succo per un'unità di denaro)
Una bottiglia da 1.5 L di succo costa 30 e una bottiglia da 2 L costa 36. Qual è l'acquisto più conveniente?

Passo 1. Trova la quantità per 1 unità di denaro. Per la bottiglia piccola, $1.5 \div 30 = 0.05$ L, cioè 50 mL. Per la bottiglia grande, $2 \div 36 = \tfrac{1}{18}$ L, che è circa 56 mL.

Passo 2. Confronta: circa 56 mL è più di 50 mL. La bottiglia grande dà più succo per ogni unità di denaro.

Passo 3. Verifica con i prezzi unitari: $30 \div 1.5 = 20$ al litro e $36 \div 2 = 18$ al litro. La bottiglia grande ha il prezzo unitario più basso. I due metodi danno la stessa risposta.
:::

Quindi ci sono due regole. Con il prezzo per unità, vince il numero più basso. Con la quantità per unità di denaro, vince il numero più alto. Prima di confrontare, di' a parole quale valore unitario hai.

## Oltre il prezzo unitario

Il prezzo unitario ti dice quale confezione costa meno per ogni unità. Non ti dice tutto. Una confezione grande non è un buon acquisto se non puoi usarla tutta.

::: pitfall pit:urt-waste (Un prezzo unitario basso, ma con spreco)
Una bottiglia da 2 L di latte costa 30 e una bottiglia da 1 L costa 16. I prezzi unitari sono 15 e 16 al litro, quindi la bottiglia grande sembra migliore. Ma Mai usa solo 1 L di latte prima che vada a male. Se butta via l'altro litro, paga 30 per l'unico litro che usa. Allora la bottiglia piccola, a 16 per lo stesso litro, è l'acquisto più conveniente per lei. Il prezzo unitario confronta cose della stessa qualità che userai per intero.
:::

La qualità è un'altra questione dello stesso tipo. Due sacchi di mele con prezzi unitari diversi possono contenere mele di grandezza o di freschezza diversa. La matematica confronta i numeri. Decidi tu se le cose sono uguali.

::: check chk:urt-better-buy
1. La confezione A ha 4 saponette per 20. La confezione B ha 6 saponette per 24. Trova i due prezzi unitari e l'acquisto più conveniente.
2. Un sacco da 1.5 kg di zucchero costa 24. Trova il prezzo al chilogrammo.
3. Una scatola da 300 g di tè costa 45 e una scatola da 500 g costa 70. Trova il prezzo per 100 g di ogni scatola.
4. Una confezione con un prezzo più alto può essere l'acquisto più conveniente? Fai un esempio preso da questa sezione.
:::
