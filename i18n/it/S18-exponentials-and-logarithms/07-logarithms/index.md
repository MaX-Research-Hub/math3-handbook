---
title: "Quale potenza? Logaritmi"
source: content/S18-exponentials-and-logarithms/07-logarithms/index.md
source_hash: "3e3227cb"
translator: agent
reviewed_by: ""
---

Una coltura di batteri raddoppia ogni ora. Dopo quante ore è 10 volte più grande? Dopo 3 ore è 8 volte più grande, e dopo 4 ore è 16 volte più grande. Quindi la risposta sta tra 3 e 4. In simboli, cerchiamo il numero $x$ tale che $2^x = 10$. La @fig:logd-opening mostra la domanda sul grafico di $y = 2^x$: dove la curva raggiunge l'altezza 10?

::: figure fig:logd-opening {fig=s18-logd-opening width=0.85}
Quale potenza di 2 dà 10? La curva $y = 2^x$ incontra la retta $y = 10$ in un punto. La sua ascissa sta tra 3 e 4, circa $3.32$. Questo numero è il logaritmo $\log_2 10$.
:::

I capitoli precedenti hanno risposto alla domanda «quanto vale $2^x$?» per un esponente $x$ dato. Questo capitolo pone la domanda al contrario: dato un risultato, quale esponente lo produce? La risposta ha un nome, il logaritmo, e la notazione $\log_2 10$. Dimostriamo che la risposta esiste ed è unica. Poi incontriamo i due logaritmi presenti su ogni calcolatrice, disegniamo i grafici dei logaritmi e stimiamo logaritmi senza calcolatrice.

::: note {for=teachers}
La Sezione 1 richiama dal Capitolo 4 che $b^x = y$ ha esattamente una soluzione per $y > 0$. Trova le cifre decimali della soluzione con una ricerca, e trasforma ogni passo della ricerca in un confronto tra numeri interi. La Sezione 2 definisce $\log_b y$ come un esponente. Insisti sulla frase «un logaritmo è un esponente»: rende facili tutte le regole successive. La Sezione 3 presenta il logaritmo decimale e quello naturale, e dimostra la regola per il numero di cifre. La Sezione 4 tratta il logaritmo come funzione inversa, come in S17, Capitolo 6. La Sezione 5 stima logaritmi a mano e dimostra che $\log_2 3$ è irrazionale. Le proprietà dei logaritmi arrivano nel Capitolo 8, quindi questo capitolo le evita di proposito.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare perché l'equazione $b^x = y$ ha esattamente una soluzione per $b > 0$, $b \ne 1$ e $y > 0$, e nessuna per $y \le 0$;
2. calcolare logaritmi come $\log_2 32$, $\log_3 \frac{1}{9}$ e $\log_{10} 0.001$ dalla definizione;
3. usare le regole $b^{\log_b y} = y$ e $\log_b b^x = x$;
4. usare il logaritmo decimale e quello naturale su una calcolatrice, e trovare il numero di cifre di una potenza grande;
5. tracciare a mano il grafico di una funzione logaritmica, con il suo dominio, la sua immagine e il suo asintoto;
6. catturare un logaritmo tra due frazioni senza calcolatrice, e dimostrare che $\log_2 3$ non è una frazione.

## Che cosa ti serve

Dal Capitolo 3 ti servono gli [[real-exponent|esponenti reali]], la regola d'ordine (@prop:rexp-order-real) e le proprietà delle potenze (@thm:rexp-laws). Dal Capitolo 4 ti serve la [[exp-function|funzione esponenziale]] e la sua immagine (@thm:expf-range). Dal Capitolo 6 ti servono il [[number-e|numero $e$]] e la [[natural-exponential|funzione esponenziale naturale]]. Da S17, Capitolo 6, ti serve l'[[inverse-of-function|inversa]] di una [[one-to-one-function|funzione iniettiva]] e la simmetria rispetto alla retta $y = x$ (@thm:finv-mirror). Da S15, Capitolo 1, ti serve la [[scientific-notation|notazione scientifica]].
