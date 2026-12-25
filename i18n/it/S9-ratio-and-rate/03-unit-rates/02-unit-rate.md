---
title: Il valore per un'unità
source: content/S9-ratio-and-rate/03-unit-rates/02-unit-rate.md
source_hash: "653cc57d"
translator: agent
reviewed_by: ""
---

Un mercato vende 3 kg di arance per 12. Leo ne vuole 5. Quanto paga? Il rapporto «12 per 3 kg» non glielo dice subito. Ma se conosce il prezzo di 1 kg, la domanda è facile. La @fig:urt-unit-bars mostra come trovarlo.

::: figure fig:urt-unit-bars {fig=s9-urt-unit-bars width=1}
Arance a 12 per 3 kg. (a) Dividi il prezzo di 12 in 3 caselle uguali, una per ogni chilogrammo: $12 \div 3 = 4$ per 1 kg. (b) Poi 5 kg sono 5 caselle da 4: $5 \times 4 = 20$ per 5 kg.
:::

Nel pannello (a), la barra del prezzo è divisa in 3 caselle uguali, una casella per ogni chilogrammo. Ogni casella vale $12 \div 3 = 4$. Quindi 1 kg costa 4. Nel pannello (b), 5 kg sono 5 caselle così, e $5 \times 4 = 20$. Leo paga 20.

## Il valore unitario

::: definition def:urt-unit-rate (Valore unitario) {lean="none: school language for the first quantity of a rate when the second quantity is 1 unit"}
Un **valore unitario** è un rapporto tra grandezze in cui la seconda grandezza vale 1 unità. Dice quanto c'è della prima grandezza per ogni unità della seconda.
:::

Per trovare un valore unitario, dividi il primo numero del rapporto per il secondo numero. Per le arance, $12 \div 3 = 4$, e il valore unitario è 4 al chilogrammo. Per il rubinetto della @sec:rates, $12 \div 3 = 4$ di nuovo, e il valore unitario è 4 litri al minuto.

::: example ex:urt-find-unit-rates (Trovare i valori unitari)
- 150 km in 2 ore: $150 \div 2 = 75$, quindi 75 km all'ora.
- 180 parole in 4 minuti: $180 \div 4 = 45$, quindi 45 parole al minuto.
- 18 battiti cardiaci in 15 secondi: $18 \div 15 = 1.2$, quindi 1.2 battiti al secondo.
- 6 L di carburante per 100 km: $6 \div 100 = 0.06$, quindi 0.06 L per ogni chilometro.
:::

Un valore unitario può essere un decimale, come nelle ultime due righe. Un cuore non batte 1.2 volte, ma il rapporto è comunque corretto: in 5 secondi ci sono $5 \times 1.2 = 6$ battiti.

## Due valori unitari per ogni rapporto

Un rapporto confronta due grandezze, quindi puoi ricavarne un valore unitario in due modi. Le arance costano 12 per 3 kg. Puoi trovare il prezzo di 1 kg. Puoi anche trovare la massa che compri con 1 unità di denaro. La @fig:urt-two-unit-rates mostra entrambi in una tabella dei rapporti.

::: figure fig:urt-two-unit-rates {fig=s9-urt-two-unit-rates width=1}
Due valori unitari da un rapporto. Dividi entrambe le righe per 3 e ottieni 4 per 1 kg. Dividi entrambe le righe per 12 e ottieni $\tfrac{1}{4}$ kg per 1.
:::

- Dividi entrambi i numeri per 3: 1 kg per 4. È il prezzo al chilogrammo.
- Dividi entrambi i numeri per 12: $\tfrac{1}{4}$ kg per 1. È la massa per unità di denaro. In grammi, $\tfrac{1}{4}$ kg è 250 g.

Entrambi i valori unitari derivano dallo stesso rapporto, quindi entrambi sono corretti. Quale usare dipende dalla domanda. Per trovare il prezzo di 5 kg, usa il prezzo al chilogrammo. Per trovare la massa che compri con 10, usa la massa per unità di denaro: $10 \times \tfrac{1}{4} = 2.5$ kg.

::: example ex:urt-two-ways (Una stampante in due modi)
Una stampante stampa 90 pagine in 3 minuti. Il valore unitario in pagine al minuto è $90 \div 3 = 30$ pagine al minuto. Il valore unitario in minuti per pagina è $3 \div 90 = \tfrac{1}{30}$ di minuto per pagina. Un minuto ha 60 secondi, quindi sono $60 \div 30 = 2$ secondi per pagina.
:::

I due valori unitari di un rapporto sono l'uno il reciproco dell'altro: $4$ e $\tfrac{1}{4}$, oppure $30$ e $\tfrac{1}{30}$. Quando uno è grande, l'altro è piccolo.

## Perché il valore unitario dà il totale

Il valore unitario è utile perché una sola moltiplicazione dà il totale per qualsiasi quantità. È di nuovo un fatto sui gruppi che si ripetono.

::: proposition prop:urt-times-amount (valore unitario per quantità)
Un rapporto costante ha un valore unitario di $r$ unità della prima grandezza per 1 unità della seconda. Allora $n$ unità della seconda grandezza corrispondono a $n \times r$ unità della prima grandezza.
:::

::: proof
Dividiamo le $n$ unità della seconda grandezza in $n$ gruppi di 1 unità. Il rapporto è costante, quindi ogni gruppo di 1 unità corrisponde alla stessa quantità della prima grandezza, che è il valore unitario $r$. Ci sono $n$ gruppi così, quindi il totale è $n$ gruppi di $r$. Per il significato della moltiplicazione, $n$ gruppi di $r$ sono $n \times r$.
:::

La dimostrazione funziona quando $n$ è un numero intero. In S6 hai imparato che un prodotto come $2.5 \times 4$ significa 2 gruppi di 4 e mezzo gruppo di 4. Con questo significato, la regola funziona anche per una quantità decimale: 2.5 kg di arance costano $2.5 \times 4 = 10$.

::: example ex:urt-typing (Una lettera al computer)
Mai scrive al computer 45 parole al minuto. La sua lettera ha 360 parole. Quanto tempo le serve?

Passo 1. Scrivi il valore unitario: 45 parole per 1 minuto.

Passo 2. Per la @prop:urt-times-amount, $n$ minuti danno $n \times 45$ parole. Vogliamo che $n \times 45 = 360$.

Passo 3. Trova $n$ con la divisione: $360 \div 45 = 8$.

Passo 4. Controlla: $8 \times 45 = 360$. A Mai servono 8 minuti.
:::

::: pitfall pit:urt-wrong-order (Dividere nell'ordine sbagliato)
Un negozio vende 4 kg di riso per 60. Leo calcola $4 \div 60$ e ottiene circa 0.07. Dice che il prezzo di 1 kg è 0.07. Questo non è possibile: 1 kg è un quarto di 4 kg, quindi il suo prezzo è un quarto di 60, che è molto più di 0.07. Il numero $4 \div 60$ è un valore unitario, ma è la massa per unità di denaro, circa 0.07 kg per 1. Il prezzo al chilogrammo è $60 \div 4 = 15$. Prima di dividere, di' il valore unitario a parole: «prezzo al chilogrammo» significa «prezzo diviso per la massa».
:::

::: check chk:urt-unit-rate
1. Un autobus usa 30 L di carburante per 120 km. Trova il consumo al chilometro e la distanza al litro.
2. Un rubinetto dà 45 L in 9 minuti. Quanti litri dà in 7 minuti?
3. Leo legge 24 pagine in 40 minuti. Il valore unitario in pagine al minuto è più di 1 o meno di 1?
4. 2 kg di fagioli costano 20. Trova il prezzo di 3.5 kg.
:::
