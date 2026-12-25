---
title: I numeri primi di nuovo
source: content/S10-integers-and-rational-numbers/07-prime-factorization/01-primes-again.md
source_hash: "79faff45"
translator: agent
reviewed_by: ""
---

Quali tra i numeri 51, 91 e 97 sono primi? Tutti e tre sono dispari, e nessuno compare nelle tabelline fino a $10 \times 10$. Ma $51 = 3 \times 17$ e $91 = 7 \times 13$. Solo 97 è primo. Per esserne sicuri, serve un metodo che non si affidi alla fortuna.

Ricorda dai libri precedenti: un numero primo è un numero naturale maggiore di 1 i cui unici divisori sono 1 e il numero stesso. Un numero composto è un numero naturale maggiore di 1 che non è primo. Quindi un numero composto $n$ si può scrivere come $n = a \times b$ con $a$ e $b$ entrambi maggiori di 1. Il numero 1 non è né primo né composto. La @sec:only-one-way dà un buon motivo per questa scelta.

## Il crivello di Eratostene

Per trovare tutti i numeri primi fino a 100, scrivi i numeri da 2 a 100. Cerchia il 2 e cancella tutti i multipli maggiori di 2. Cerchia il primo numero non cancellato, che è 3, e cancella tutti i multipli maggiori di 3. Continua in questo modo con 5 e 7. Tutti i numeri che restano sono primi. La @fig:prm-sieve mostra il risultato: ci sono 25 numeri primi fino a 100.

::: figure fig:prm-sieve {fig=s10-prm-sieve width=0.6}
I numeri primi fino a 100 sono cerchiati. Tutti gli altri numeri da 2 a 100 sono multipli di 2, 3, 5 o 7.
:::

Perché possiamo fermarci a 7? Il prossimo primo è 11, e $11 \times 11 = 121$ è maggiore di 100. Il motivo è nelle due proposizioni seguenti.

::: proposition prop:prm-prime-divisor (Un divisore primo)
Ogni numero naturale maggiore di 1 ha un divisore primo. Il più piccolo dei suoi divisori maggiori di 1 è un numero primo.
:::

::: proof
Sia $n$ maggiore di 1, e sia $d$ il più piccolo divisore di $n$ maggiore di 1. Supponiamo che $d$ non sia primo. Allora $d = u \times v$ con $1 < u < d$. Ma $u$ divide $d$, e $d$ divide $n$, quindi $u$ divide $n$. Allora $u$ è un divisore di $n$ maggiore di 1 e minore di $d$. È impossibile, quindi $d$ è primo.
:::

::: proposition prop:prm-test (Il criterio di primalità)
Sia $n$ un numero naturale maggiore di 1. Supponiamo che nessun numero primo $p$ con $p \times p \le n$ divida $n$. Allora $n$ è primo.
:::

::: proof
Supponiamo che $n$ sia composto. Allora $n = a \times b$ con $a$ e $b$ maggiori di 1. Chiamiamo $a$ il più piccolo dei due fattori, quindi $a \le b$. Allora $a \times a \le a \times b = n$. Per la @prop:prm-prime-divisor, $a$ ha un divisore primo $p$, e $p \le a$. Quindi $p \times p \le a \times a \le n$, e $p$ divide $n$, perché $p$ divide $a$. Quindi, se nessun primo di questo tipo divide $n$, allora $n$ non può essere composto, ed è primo.
:::

La @fig:prm-pairs mostra l'idea per 36. I divisori di 36 vanno a coppie con prodotto 36. In ogni coppia, un divisore è al massimo 6, perché $6 \times 6 = 36$. Quindi per trovare un divisore di un numero, basta cercare finché $p \times p$ non supera il numero.

::: figure fig:prm-pairs {fig=s10-prm-pairs width=0.8}
I divisori di 36 in coppie: $1 \times 36$, $2 \times 18$, $3 \times 12$, $4 \times 9$ e $6 \times 6$. In ogni coppia, il divisore più piccolo è al massimo 6.
:::

::: example ex:prm-test (Usare il criterio)
1. 97: i numeri primi con $p \times p \le 97$ sono 2, 3, 5 e 7. Nessuno di loro divide 97. Quindi 97 è primo.
2. 91: prova con 2, 3, 5 e 7. Allora 7 divide 91, perché $91 = 7 \times 13$. Quindi 91 è composto.
3. 113: i numeri primi con $p \times p \le 113$ sono 2, 3, 5 e 7, perché $11 \times 11 = 121$. Nessuno di loro divide 113. Quindi 113 è primo.
4. 2 è primo. È l'unico primo pari, perché ogni numero pari più grande ha il divisore 2.
:::

::: example ex:prm-test-non (Un controesempio)
Leo dice che 1 è primo, perché i suoi unici divisori sono 1 e il numero stesso. Ma un numero primo deve essere maggiore di 1 e deve avere due divisori diversi. Il numero 1 ha un solo divisore. Quindi 1 non è primo.
:::

## Un metodo: il numero è primo?

::: example ex:prm-method-test (221 è primo?)
Decidi se 221 è primo.

Passo 1. Trova i numeri primi $p$ con $p \times p \le 221$. Poiché $13 \times 13 = 169$ e $17 \times 17 = 289$, sono 2, 3, 5, 7, 11 e 13.

Passo 2. Prova ogni primo. 221 è dispari, quindi 2 non lo divide. La somma delle sue cifre è 5, quindi 3 non lo divide. Non finisce per 0 o 5, quindi 5 non lo divide. Le divisioni per 7 e per 11 danno un resto.

Passo 3. Prova con 13: $221 \div 13 = 17$, senza resto.

Passo 4. Quindi $221 = 13 \times 17$, e 221 è composto.
:::

::: pitfall pit:prm-odd (Dispari non significa primo)
Molti numeri dispari sono composti: 9, 15, 21, 25, 27, 33, 35, 39, 45, 49, 51 e altri. Non dire che un numero è primo solo perché è dispari o perché non compare nelle tabelline. Usa il criterio della @prop:prm-test.
:::

::: check chk:prm-primes-again
1. Quali numeri primi devi provare per il numero 143? 143 è primo?
2. 127 è primo? Spiega perché.
3. Spiega perché puoi fermarti a 7 quando controlli i numeri fino a 100.
4. Trova tre numeri composti dispari tra 50 e 60.
:::
