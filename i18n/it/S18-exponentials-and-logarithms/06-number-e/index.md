---
title: Il numero e
source: content/S18-exponentials-and-logarithms/06-number-e/index.md
source_hash: "a33c6779"
translator: agent
reviewed_by: ""
---

Una banca paga interessi al 100% all'anno. Depositi 1 moneta e dopo un anno ne ottieni 2. Ora chiedi alla banca di aggiungere metà degli interessi dopo sei mesi, così che anche questa metà produca interessi. Ottieni $1.5^2 = 2.25$. Chiedi gli interessi quattro volte l'anno, poi ogni mese, ogni giorno, ogni secondo. Il denaro cresce oltre ogni limite?

::: figure fig:enum-opening {fig=s18-enum-opening width=1}
Una moneta al 100% all'anno. (a) L'importo alla fine dell'anno quando l'interesse viene accreditato $n$ volte, per $n = 1, 2, 4, 12$ e 365. (b) I punti $(n, (1 + \frac1n)^n)$ per $n = 1, \dots, 40$. Crescono, ma restano sotto la linea tratteggiata all'altezza $2.718\ldots$
:::

La risposta è no. Gli importi crescono, ma sempre più lentamente, e non superano mai $2.72$. Si avvicinano sempre di più a un numero, $2.718\,281\,828\ldots$, che porta il nome di $e$. In questo capitolo dimostriamo che gli importi crescono e restano sotto 3, e catturiamo $e$ tra due successioni di numeri. Poi usiamo $e$ per gli interessi accreditati a ogni istante e tracciamo la funzione $y = e^x$. Il suo grafico incontra l'asse $y$ con pendenza 1, e questo rende $e$ la base naturale per tutta l'analisi.

::: note {for=teachers}
La @sec:enum-more-often calcola $(1 + \frac1n)^n$ e dimostra con la disuguaglianza di Bernoulli del Capitolo 1 che cresce. La @sec:enum-limit dimostra che $(1 + \frac1n)^{n+1}$ decresce, individua $e$ tra le due successioni e definisce $e$ con la completezza dei numeri reali del Capitolo 3. La parola «limite» compare solo nelle note. La @sec:enum-continuous deriva la formula $P e^{rt}$ per la capitalizzazione continua. La @sec:enum-natural-exp dimostra $e^x \ge 1 + x$ e confronta le pendenze delle corde per mostrare che $y = e^x$ ha pendenza 1 in $(0, 1)$. La @sec:enum-series sviluppa $(1 + \frac1n)^n$ contando i termini e dà la serie di $e$. L'errore «$1^{\text{grande}} = 1$» nella @sec:enum-more-often merita una discussione in classe.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare $(1 + \frac1n)^n$ e $(1 + \frac1n)^{n+1}$ e dimostrare che la prima successione cresce e la seconda decresce;
2. spiegare che cos'è il numero $e$ e darne il valore con tre cifre decimali;
3. calcolare un importo con interessi a capitalizzazione continua, $P e^{rt}$, e confrontarlo con altri regimi di capitalizzazione;
4. tracciare $y = e^x$ tra $y = 2^x$ e $y = 3^x$ e spiegare perché la sua pendenza in $(0, 1)$ è 1;
5. calcolare $e$ dalla serie $1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots$ con diverse cifre decimali.

## Che cosa ti serve

Da S9, Capitolo 8, ti serve l'[[compound-interest|interesse composto]]. Dal Capitolo 1 di questo libro ti servono il [[growth-factor|fattore di crescita]] e la disuguaglianza di Bernoulli (@prop:dbl-bernoulli). Dal Capitolo 3 ti servono gli [[real-exponent|esponenti reali]], la regola d'ordine (@prop:rexp-order-real) e la completezza dei numeri reali (@rem:rexp-complete). Da S14 ti serve la pendenza di una retta.
