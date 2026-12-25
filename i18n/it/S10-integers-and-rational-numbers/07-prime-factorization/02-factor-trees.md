---
title: Alberi dei fattori
source: content/S10-integers-and-rational-numbers/07-prime-factorization/02-factor-trees.md
source_hash: "327df643"
translator: agent
reviewed_by: ""
---

Scomponi 84 in due fattori: $84 = 4 \times 21$. Nessun fattore è primo, quindi scomponili di nuovo: $4 = 2 \times 2$ e $21 = 3 \times 7$. Ora ogni fattore è primo, e $84 = 2 \times 2 \times 3 \times 7$. Un disegno di queste scomposizioni sembra un albero capovolto, con 84 in cima e i primi alle estremità dei rami.

::: definition def:prm-factor-tree (Albero dei fattori) {lean="none: a school diagram; the Lean layer uses the list of prime factors, Nat.primeFactorsList"}
Un **albero dei fattori** di un numero naturale maggiore di 1 è un diagramma che scompone il numero in due fattori, entrambi maggiori di 1. Ogni fattore che non è primo viene scomposto allo stesso modo, finché all'estremità di ogni ramo c'è un numero primo.
:::

::: definition def:prm-factorization (Scomposizione in fattori primi) {lean="none: the school form of Nat.primeFactorsList, with the primes in order and repeated primes as powers"}
La **scomposizione in fattori primi** di un numero naturale maggiore di 1 è il numero scritto come prodotto di primi. Scriviamo i primi in ordine dal più piccolo, e scriviamo un primo ripetuto come una [[power-of-number>|potenza]]: $2 \times 2 \times 2 = 2^3$.
:::

$2^3$ si legge «2 alla terza» o «2 al cubo». Significa $2 \times 2 \times 2 = 8$. Allo stesso modo, $3^2 = 3 \times 3 = 9$ è «3 al quadrato». Nel Capitolo 10 trovi di più sulle potenze. Con le potenze, i due alberi della @fig:prm-opening danno entrambi
$$360 = 2 \times 2 \times 2 \times 3 \times 3 \times 5 = 2^3 \times 3^2 \times 5.$$
Un numero primo coincide con la sua scomposizione in fattori primi: la scomposizione in fattori primi di 97 è 97.

::: proposition prop:prm-tree-ends (Ogni albero dei fattori finisce)
Ogni numero naturale maggiore di 1 è un prodotto di primi. Ogni albero dei fattori del numero si ferma, e alle estremità dei suoi rami ci sono numeri primi.
:::

::: proof
Quando scomponiamo un numero $m$ come $a \times b$ con $a$ e $b$ maggiori di 1, entrambi i fattori sono più piccoli di $m$. Per esempio $b$ è almeno 2, quindi $a$ è al massimo la metà di $m$. I numeri diventano perciò più piccoli a ogni passo lungo un ramo. I numeri naturali maggiori di 1 non possono diminuire per sempre, quindi ogni ramo si ferma. Un ramo si ferma solo a un numero che non si può scomporre, e quel numero è un primo. Il prodotto dei numeri alle estremità è il numero in cima, perché ogni scomposizione mantiene il prodotto.
:::

## Dividere per il più piccolo primo

Un albero non è l'unico modo. Puoi anche dividere più volte per il più piccolo primo che divide il numero, finché arrivi a 1. La @fig:prm-ladder mostra questo per 360. I primi a sinistra formano la scomposizione in fattori primi, già in ordine.

::: figure fig:prm-ladder {fig=s10-prm-ladder width=0.35}
Dividi più volte per il più piccolo primo possibile: $360 \div 2 = 180$, $180 \div 2 = 90$, $90 \div 2 = 45$, $45 \div 3 = 15$, $15 \div 3 = 5$ e $5 \div 5 = 1$. Quindi $360 = 2^3 \times 3^2 \times 5$.
:::

::: example ex:prm-factorization (Scomposizioni in fattori primi)
1. $60 = 2 \times 30 = 2 \times 2 \times 15 = 2^2 \times 3 \times 5$.
2. $84 = 2^2 \times 3 \times 7$.
3. $500 = 5 \times 100 = 5 \times 4 \times 25 = 2^2 \times 5^3$.
4. $64 = 2^6$.
5. $97 = 97$, perché 97 è primo.
:::

::: example ex:prm-factorization-non (Un controesempio)
Mia scrive $360 = 4 \times 9 \times 10$. È un prodotto che vale 360. Ma 4, 9 e 10 non sono primi, quindi non è la scomposizione in fattori primi. Ogni fattore deve essere scomposto finché non restano solo primi: $4 = 2^2$, $9 = 3^2$ e $10 = 2 \times 5$.
:::

## Un metodo per qualsiasi numero

::: example ex:prm-method-factor (La scomposizione in fattori primi di 756)
Trova la scomposizione in fattori primi di 756.

Passo 1. Dividi per 2 finché puoi: $756 \div 2 = 378$, $378 \div 2 = 189$. Il numero 189 è dispari.

Passo 2. Dividi per 3 finché puoi: $189 \div 3 = 63$, $63 \div 3 = 21$, $21 \div 3 = 7$.

Passo 3. Il numero 7 è primo. Fermati.

Passo 4. Raccogli i primi: due 2, tre 3 e un 7. Quindi $756 = 2^2 \times 3^3 \times 7$.

Passo 5. Controlla con la moltiplicazione: $4 \times 27 = 108$ e $108 \times 7 = 756$.
:::

::: pitfall pit:prm-stop-early (Non fermarti a un numero composto)
Un albero dei fattori che si ferma a 9, o 15, o 51 non è finito. Guarda l'estremità di ogni ramo e chiediti se il numero è primo. Poi moltiplica i primi, per controllare che il loro prodotto sia il numero in cima.
:::

::: check chk:prm-factor-trees
1. Disegna un albero dei fattori di 72, e scrivi la scomposizione in fattori primi di 72 con le potenze.
2. Trova la scomposizione in fattori primi di 210 e di 243.
3. Trova il numero con la scomposizione in fattori primi $2^3 \times 5^2$.
4. L'albero di Ben per 90 finisce con 2, 5 e 9. Che cosa c'è di sbagliato? Correggilo.
:::
