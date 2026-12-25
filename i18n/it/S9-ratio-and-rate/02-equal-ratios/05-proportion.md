---
title: Proporzioni
source: content/S9-ratio-and-rate/02-equal-ratios/05-proportion.md
source_hash: "c4f94345"
translator: agent
reviewed_by: ""
---

La bibita di Mai di solito ha 3 tazze di sciroppo per ogni 5 tazze d'acqua. Per una festa della scuola ha una ciotola grande e vuole usare 40 tazze d'acqua. Quante tazze di sciroppo deve metterci? Le serve un rapporto ? : 40 che dia la stessa miscela di $3 : 5$. Un'uguaglianza tra due rapporti ha un nome tutto suo.

## Due rapporti uguali

::: definition def:eqr-proportion (Proporzione) {lean="none: school language for the statement that two ratios are equivalent; the proposition below gives the test"}
Una **proporzione** è un'uguaglianza tra due rapporti, $a : b = c : d$. Si legge «$a$ sta a $b$ come $c$ sta a $d$».
:::

La scrittura $2 : 3 = 4 : 6$ è una proporzione, ed è vera. Anche $2 : 3 = 4 : 5$ è una proporzione, ma è falsa, perché i rapporti non sono equivalenti. La ciotola di Mai dà la proporzione $3 : 5 = ? : 40$, con un termine mancante. Mai deve trovare il numero che la rende vera.

I quattro numeri di una proporzione hanno posizioni fisse. In $a : b = c : d$, i numeri $a$ e $c$ sono quantità della prima grandezza, e $b$ e $d$ sono quantità della seconda. Se $a$ è lo sciroppo, allora anche $c$ deve essere sciroppo.

## Un criterio con i prodotti

C'è un modo veloce per controllare una proporzione. Guarda $2 : 3 = 4 : 6$. Moltiplica il primo termine del primo rapporto per il secondo termine del secondo rapporto: $2 \times 6 = 12$. Moltiplica gli altri due termini: $3 \times 4 = 12$. I due prodotti sono uguali. La @fig:eqr-cross li mostra come due rettangoli di 12 quadratini.

::: figure fig:eqr-cross {fig=s9-eqr-cross width=0.85}
I due prodotti della proporzione $2 : 3 = 4 : 6$. (a) Un rettangolo 2 per 6 ha 12 quadratini. (b) Anche un rettangolo 3 per 4 ha 12 quadratini.
:::

::: proposition prop:eqr-products (Il criterio dei prodotti)
Siano $a$, $b$, $c$ e $d$ numeri maggiori di 0. Allora $a : b = c : d$ è una proporzione vera esattamente quando $a \times d = b \times c$.
:::

::: proof
Per la @prop:eqr-values, la proporzione è vera esattamente quando i valori sono uguali, $\tfrac{a}{b} = \tfrac{c}{d}$. Scriviamo entrambe le frazioni con denominatore comune $b \times d$. Moltiplicando il numeratore e il denominatore di $\tfrac{a}{b}$ per $d$ otteniamo $\tfrac{a \times d}{b \times d}$. Moltiplicando il numeratore e il denominatore di $\tfrac{c}{d}$ per $b$ otteniamo $\tfrac{b \times c}{b \times d}$. Due frazioni con lo stesso denominatore sono uguali esattamente quando i loro numeratori sono uguali. Quindi i valori sono uguali esattamente quando $a \times d = b \times c$.
:::

I due prodotti sono il prodotto dei termini esterni, $a$ e $d$, che si chiamano estremi, e il prodotto dei termini interni, $b$ e $c$, che si chiamano medi. In una proporzione vera il prodotto dei medi è uguale al prodotto degli estremi. In S11 questo criterio torna come [[cross-multiplication>|moltiplicazione in croce]].

::: example ex:eqr-product-test (Verificare una proporzione)
È vera la proporzione $6 : 8 = 9 : 12$?

Passo 1. Moltiplica gli estremi. $6 \times 12 = 72$.

Passo 2. Moltiplica i medi. $8 \times 9 = 72$.

Passo 3. Confronta. I prodotti sono uguali, quindi la proporzione è vera.
:::

Per $3 : 4 = 5 : 6$, il prodotto degli estremi è $3 \times 6 = 18$ e quello dei medi è $4 \times 5 = 20$. I prodotti non sono uguali, quindi questa proporzione è falsa. È di nuovo il controesempio della @sec:same-mix.

## Trovare un termine mancante

Ora hai tre modi per trovare il termine mancante di una proporzione: una tabella dei rapporti, il valore di un rapporto e il criterio dei prodotti. Proviamoli sulla ciotola di Mai, $3 : 5 = ? : 40$.

Con una tabella dei rapporti: metti 3 e 5 nella prima colonna e 40 sotto la casella vuota, come nella @fig:eqr-missing. Da 5 a 40 è $\times 8$. Lo stesso salto nella riga superiore dà $3 \times 8 = 24$. Quindi a Mai servono 24 tazze di sciroppo.

::: figure fig:eqr-missing {fig=s9-eqr-missing width=0.7}
Trovare un termine mancante con una tabella dei rapporti. Da 5 tazze d'acqua a 40 tazze è $\times 8$, quindi lo sciroppo passa da 3 tazze a $3 \times 8 = 24$ tazze.
:::

Con il valore: il valore di $3 : 5$ è 0.6, quindi ci sono 0.6 tazze di sciroppo per ogni tazza d'acqua. Per 40 tazze d'acqua servono $40 \times 0.6 = 24$ tazze di sciroppo.

Con i prodotti: il prodotto degli estremi, $3 \times 40 = 120$, deve essere uguale al prodotto dei medi, 5 volte il termine mancante. Quindi il termine mancante è $120 \div 5 = 24$.

::: example ex:eqr-missing (La pianta di una stanza)
Su una pianta, 4 cm corrispondono a 6 m. Un muro è lungo 10 cm sulla pianta. Quanto è lungo il muro vero?

Passo 1. Scrivi la proporzione nell'ordine centimetri, metri. $4 : 6 = 10 : ?$.

Passo 2. Trova il fattore nel primo rapporto. Il secondo termine è $6 \div 4 = 1.5$ volte il primo termine.

Passo 3. Usa lo stesso fattore nel secondo rapporto. $10 \times 1.5 = 15$, quindi il muro vero è lungo 15 m.

Passo 4. Controlla con i prodotti. $4 \times 15 = 60$ e $6 \times 10 = 60$.
:::

L'esempio usa un fattore dentro un rapporto, 1.5, e la tabella dei rapporti usa un fattore tra i due rapporti, 8. Entrambi funzionano. Scegli il fattore che è un numero intero o un decimale facile.

::: pitfall pit:eqr-places (Mantieni le quantità nelle loro posizioni)
Leo scrive la ciotola di Mai come $3 : 5 = 40 : ?$. Così l'acqua finisce al posto dello sciroppo, e la sua risposta di circa 66.7 tazze è sbagliata. Prima di scrivere una proporzione, di' i nomi delle quantità in ordine, «sciroppo sta ad acqua come sciroppo sta ad acqua», e metti ogni numero nella sua posizione.
:::

::: check chk:eqr-proportion
1. È vera la proporzione $5 : 7 = 15 : 21$? Usa il criterio dei prodotti.
2. È vera la proporzione $4 : 9 = 6 : 13$?
3. Trova il termine mancante: $2 : 5 = ? : 35$.
4. Una ricetta usa 250 g di farina per ogni 2 uova. Quanta farina serve per 7 uova?
:::
