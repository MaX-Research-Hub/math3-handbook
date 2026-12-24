---
title: "Soldi che crescono da soli: interesse composto"
source: content/S18-exponentials-and-logarithms/05-compound-interest/index.md
source_hash: "7e9e3698"
translator: agent
reviewed_by: ""
---

Due banche vogliono i tuoi 1000 di risparmio. La banca A paga il 12% all'anno e aggiunge gli interessi alla fine dell'anno. La banca B paga l'1% al mese e aggiunge gli interessi alla fine di ogni mese. Dodici mesi all'1% fanno 12%, quindi le due offerte sembrano uguali. Lo sono davvero? Quale banca ti dà di più dopo un anno, e di quanto?

::: figure fig:cmpd-opening {fig=s18-cmpd-opening width=1}
Le due offerte per 1000 durante un anno. (a) La banca A aggiunge 120 alla fine dell'anno. La banca B aggiunge l'1% alla fine di ogni mese, quindi il suo importo sale in 12 piccoli passi crescenti. (b) Gli interessi di un anno: 120 con la banca A e 126.83 con la banca B.
:::

La banca B dà 6.83 in più. Ogni mese paga l'1% anche sugli interessi dei mesi precedenti, quindi i soldi crescono da soli più spesso. Hai incontrato questa idea in S9 come interesse composto, con gli interessi aggiunti una volta all'anno. In questo capitolo aggiungiamo gli interessi più spesso, confrontiamo offerte con regole diverse e studiamo risparmi e prestiti con rate regolari. La stessa regola con un fattore inferiore a 1 descrive un'automobile che perde valore ogni anno.

::: note {for=teachers}
La @sec:cmpd-yearly riprende l'interesse composto da S9 e lo scrive come crescita per un fattore, con valori attuali e tassi trovati tramite radici. La @sec:cmpd-periods aggiunge gli interessi $n$ volte all'anno e dimostra, con la disuguaglianza di Bernoulli, che periodi più brevi rendono di più. La @sec:cmpd-effective definisce il tasso annuo effettivo e lo usa per confrontare le offerte. La @sec:cmpd-saving dimostra la somma $1 + m + \dots + m^{n-1} = \frac{m^n - 1}{m - 1}$ e la usa per piani di risparmio e prestiti. La @sec:cmpd-depreciation applica il fattore di decadimento alla svalutazione e all'inflazione, e si chiude con una domanda a cui risponde il Capitolo 6. In tutto questo capitolo il denaro non ha un nome di valuta. L'arrotondamento a due cifre decimali si fa solo alla fine di un calcolo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare l'importo dopo $t$ anni con interessi aggiunti una volta all'anno, oppure $n$ volte all'anno;
2. trovare il valore attuale di un importo futuro, e il tasso che trasforma un importo in un altro;
3. calcolare il tasso annuo effettivo di un'offerta e usarlo per confrontare offerte;
4. trovare il valore di un piano di risparmio con versamenti uguali, e la rata costante di un prestito;
5. descrivere svalutazione e inflazione con un fattore di decadimento.

## Che cosa ti serve

Da S9, Capitolo 8, ti servono l'[[simple-interest|interesse semplice]] e l'[[compound-interest|interesse composto]]. Dal Capitolo 1 ti servono il [[growth-factor|fattore di crescita]] e il [[decay-factor|fattore di decadimento]], la somma dei raddoppi (@prop:dbl-sum) e la disuguaglianza di Bernoulli (@prop:dbl-bernoulli). Dai Capitoli 2 e 3 ti servono le potenze con [[rational-exponent|esponenti razionali]] e [[real-exponent|esponenti reali]], come $2^{1/10}$.
