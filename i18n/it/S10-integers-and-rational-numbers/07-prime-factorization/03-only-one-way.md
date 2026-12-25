---
title: Un solo modo
source: content/S10-integers-and-rational-numbers/07-prime-factorization/03-only-one-way.md
source_hash: "3eceadfd"
translator: agent
reviewed_by: ""
---

L'albero di Ana e l'albero di Ben per 360 nella @fig:prm-opening scompongono il numero in modi diversi. Ma entrambi finiscono con gli stessi numeri primi. Prova un terzo modo: $360 = 2 \times 180 = 2 \times 12 \times 15 = 2 \times (2 \times 2 \times 3) \times (3 \times 5)$. I primi sono ancora 2, 2, 2, 3, 3 e 5. È sempre così? La dimostrazione usa un fatto sui numeri primi. Lo enunciamo qui e lo verifiamo con degli esempi. La dimostrazione completa arriva in un libro successivo.

::: proposition prop:prm-euclid (Un primo che divide un prodotto)
Se un numero primo $p$ divide un prodotto $a \times b$ di numeri naturali, allora $p$ divide $a$ oppure $p$ divide $b$.
:::

Per esempio, 3 divide $4 \times 15 = 60$, e 3 divide 15. Anche 7 divide $6 \times 14 = 84$, e 7 divide 14. Per un numero che non è primo, questo può non valere: 6 divide $4 \times 9 = 36$, ma 6 non divide 4 e non divide 9.

::: theorem thm:prm-fundamental (Il teorema fondamentale dell'aritmetica)
Ogni numero naturale maggiore di 1 è un prodotto di numeri primi in un solo modo, a parte l'ordine dei fattori.
:::

La @prop:prm-tree-ends mostra che esiste almeno un modo. La parte difficile è «un solo modo», ed è qui che serve la @prop:prm-euclid.

::: proof
Supponiamo che per un numero ci siano due elenchi di numeri primi, ciascuno con quel numero come prodotto. Prendiamo un numero primo $p$ dal primo elenco. Divide il numero, quindi divide il prodotto del secondo elenco. Usiamo la @prop:prm-euclid più volte: $p$ divide uno dei numeri primi del secondo elenco. Un numero primo non ha divisori tranne 1 e sé stesso, quindi quel numero primo è $p$. Cancelliamo $p$ una volta in ciascun elenco. I due elenchi più corti hanno ancora prodotti uguali. Ripetiamo finché il primo elenco è vuoto. Allora il prodotto del secondo elenco è 1, quindi è vuoto anche il secondo. I due elenchi avevano dunque gli stessi numeri primi, ciascuno lo stesso numero di volte.
:::

## Un mondo dove non funziona

Il teorema è ovvio? Guarda un mondo con meno numeri. Prendi solo i numeri 1, 4, 7, 10, 13, 16, ..., cioè i numeri che superano di uno un multiplo di 3. Il prodotto di due di questi numeri è di nuovo un numero di questo tipo: per esempio, $4 \times 7 = 28$. Chiama un numero di questo mondo un «primo del mondo» se è maggiore di 1 e non è il prodotto di due numeri più piccoli del mondo. Allora 4, 10 e 25 sono primi del mondo. Nessuna coppia di numeri del mondo, entrambi maggiori di 1, ha come prodotto 4, 10 o 25. La @fig:prm-world mostra l'inizio del mondo.

::: figure fig:prm-world {fig=s10-prm-world width=0.85}
Nel mondo 1, 4, 7, 10, 13, ..., i numeri cerchiati non si possono scomporre. Il numero 100 si scompone come $4 \times 25$ e come $10 \times 10$: due prodotti diversi di primi del mondo.
:::

Ora guarda 100. È nel mondo, perché $100 = 3 \times 33 + 1$. E $100 = 4 \times 25 = 10 \times 10$. Questi sono due modi diversi di scrivere 100 come prodotto di primi del mondo, come nella @fig:prm-world. Quindi in questo mondo il teorema non vale. Il primo del mondo 10 divide $4 \times 25$ nel mondo, ma 10 non divide né 4 né 25. Quindi in questo mondo non vale nemmeno la @prop:prm-euclid. Il teorema è vero per i numeri naturali grazie a una proprietà che questo mondo non ha.

::: example ex:prm-one-way (Usare l'unicità)
1. $2^4 \times 3$ e $3^2 \times 5$ sono numeri diversi, perché hanno scomposizioni in fattori primi diverse. Verifica: 48 e 45.
2. Nessuna potenza di 3 è pari. Se 2 dividesse $3^5$, allora la scomposizione in fattori primi di $3^5$ conterrebbe un 2. Ma la sua unica scomposizione in fattori primi è $3 \times 3 \times 3 \times 3 \times 3$.
3. 7 non divide $2^{10}$, perché 7 non compare nella scomposizione in fattori primi $2^{10}$.
4. $15$ divide $2 \times 3^2 \times 5$, perché $3 \times 5$ è parte della scomposizione. Il quoziente è $2 \times 3 = 6$.
:::

::: example ex:prm-one-way-non (Un controesempio: perché 1 non è un numero primo)
Supponiamo di chiamare primo anche 1. Allora $6 = 2 \times 3 = 1 \times 2 \times 3 = 1 \times 1 \times 2 \times 3$, e 6 avrebbe molte scomposizioni in fattori primi. Il teorema non varrebbe. Questo è un buon motivo per non considerare 1 un numero primo.
:::

## Un metodo: un numero divide un altro?

::: example ex:prm-method-divide (30 divide questo numero?)
Decidi se 30 divide $n = 2^3 \times 3^2 \times 7$.

Passo 1. Trova la scomposizione in fattori primi di 30: $30 = 2 \times 3 \times 5$.

Passo 2. Cerca ciascun fattore primo di 30 nella scomposizione di $n$. I primi 2 e 3 ci sono, ma 5 non c'è.

Passo 3. Se 30 dividesse $n$, allora $n = 30 \times m$, e la scomposizione di $n$ conterrebbe un 5. Per il @thm:prm-fundamental, non lo contiene.

Passo 4. Quindi 30 non divide $n$. Verifica: $n = 504$, e $504 \div 30 = 16.8$, che non è un numero naturale.
:::

::: pitfall pit:prm-order (L'ordine non crea una nuova scomposizione)
$2 \times 3 \times 2$ e $2^2 \times 3$ sono la stessa scomposizione di 12, in ordine diverso. «Un solo modo» vuol dire gli stessi numeri primi, ciascuno lo stesso numero di volte. Non vuol dire lo stesso ordine o lo stesso albero.
:::

::: check chk:prm-only-one-way
1. Scrivi 180 come prodotto di numeri primi con due alberi diversi. Verifica che i numeri primi siano gli stessi.
2. Può $2^5 \times 3$ essere uguale a $2^3 \times 7$? Spiega senza moltiplicare.
3. 14 divide $2^2 \times 5 \times 7$? E 21?
4. Nel mondo 1, 4, 7, 10, ..., 16 è un primo del mondo? E 28?
:::
