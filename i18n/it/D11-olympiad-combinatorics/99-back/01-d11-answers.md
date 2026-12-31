---
title: Risposte alla verifica
source: content/D11-olympiad-combinatorics/99-back/01-d11-answers.md
source_hash: "634b62ff"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:d11-are-you-ready all'inizio del libro. Dopo ogni risposta, tra parentesi c'è la sezione di F1 o D1 che insegna l'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. Per $n = 1$ entrambi i membri valgono 1. Se $1 + 3 + \dots + (2n - 1) = n^2$, aggiungendo $2n + 1$ si ottiene $n^2 + 2n + 1 = (n + 1)^2$, che è l'enunciato per $n + 1$. (F1, Sezioni 7.1 e 7.2.)
2. I casi $12 = 4 + 4 + 4$, $13 = 4 + 4 + 5$, $14 = 4 + 5 + 5$ e $15 = 5 + 5 + 5$ valgono. Sia $n \ge 16$ e supponi che l'enunciato valga per tutti gli interi da 12 a $n - 1$. Allora $n - 4 \ge 12$ è una somma di quattro e cinque, e un quattro in più dà $n$. (F1, Sezione 7.3.)
3. Supponi che $x^2 - y^2 = 1$ con $x, y \ge 1$. Allora $(x - y)(x + y) = 1$. Il fattore $x + y$ è un intero positivo, quindi anche $x - y$ è positivo, ed entrambi i fattori sono interi positivi con prodotto 1. Quindi $x + y = 1$. Ma $x + y \ge 2$, contraddizione. (F1, Sezione 3.4.)
4. L'insieme dei divisori di $n$ maggiori di 1 contiene $n$, quindi non è vuoto, e per il principio del buon ordinamento ha un elemento minimo $d$. Se $d$ non fosse primo, allora $d = ab$ con $1 < a < d$. Allora $a$ divide $n$ e $a < d$, il che contraddice la scelta di $d$. Quindi $d$ è un divisore primo di $n$. (F1, Sezioni 7.4 e 9.1.)
5. $2^3 = 8 \equiv 1 \pmod 7$, quindi $2^{99} = (2^3)^{33} \equiv 1$ e $2^{100} \equiv 2$. Il resto è 2. (F1, Sezione 9.4.)
6. Scrivi $n = a_k 10^k + \dots + a_1 10 + a_0$ con cifre $a_i$. Poiché $10 \equiv 1 \pmod 9$, ogni $10^i \equiv 1$, quindi $n \equiv a_k + \dots + a_1 + a_0 \pmod 9$. (F1, Sezioni 8.6 e 9.4.)
7. Ci sono cinque resti possibili nella divisione per 5, e sei interi. Per il principio dei cassetti due degli interi hanno lo stesso resto, e la loro differenza è divisibile per 5. (F1, Sezione 10.2; D1, Sezione 4.1.)
8. $\binom{10}{3} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 120$. Un insieme con $n$ elementi ha $2^n$ sottoinsiemi, poiché ogni elemento appartiene al sottoinsieme oppure no. Contando per dimensione, ci sono $\binom{n}{k}$ sottoinsiemi con $k$ elementi, per $k = 0, 1, \dots, n$. I due conteggi sono uguali. (D1, Sezioni 1.5, 3.1 e 3.2.)
9. Con 20 persone, sì. La somma dei gradi è $20 \cdot 3 = 60$, che è pari, e un grafo così esiste. Metti 10 persone su ciascuno di due cerchi. Ogni persona stringe la mano ai due vicini sullo stesso cerchio e alla persona nella stessa posizione sull'altro cerchio. Con 21 persone, no. La somma dei gradi sarebbe $63$, ma per il lemma delle strette di mano è il doppio del numero di strette di mano, quindi è pari. (D1, Sezioni 1.6 e 9.3.)
10. L'ultima tessera copre una casella o due, quindi $a_n = a_{n-1} + a_{n-2}$ per $n \ge 3$, con $a_1 = 1$ e $a_2 = 2$. I valori sono $1, 2, 3, 5, 8, 13, 21, 34, 55, 89$, quindi $a_{10} = 89$. Sono i numeri di Fibonacci, spostati di una posizione. (D1, Sezione 6.1; F1, Sezione 7.5.)
11. Un cammino ha 8 passi, di cui 4 verso destra, quindi ci sono $\binom{8}{4} = 70$ cammini. I cammini che non superano mai la retta sono contati dal numero di Catalan $C_4 = \frac{1}{5} \binom{8}{4} = 14$. (D1, Sezioni 3.5 e 7.4.)
12. Un albero con $n$ vertici ha $n - 1$ archi, quindi questo albero ha 9 archi, e la somma dei suoi gradi è 18. Ogni vertice ha grado almeno 1, poiché l'albero è connesso e ha più di un vertice. Se al massimo un vertice avesse grado 1, la somma dei gradi sarebbe almeno $1 + 2 \cdot 9 = 19$. Quindi almeno due vertici sono foglie. (D1, Sezioni 11.1 e 11.2.)
13. Il grafo del cubo è bipartito: metti da una parte le stringhe con un numero pari di 1, dall'altra tutte le altre. Un arco cambia un bit, quindi cambia di uno il numero di 1 e unisce le due parti. $K_4$ non è bipartito, poiché contiene un triangolo, e un grafo bipartito non ha cicli di lunghezza dispari. (D1, Sezioni 9.4 e 10.7.)
14. No. I tre studenti A, B e C possono svolgere tra loro solo i due lavori 1 e 2. La condizione di Hall richiede che ogni insieme di studenti possa svolgere almeno tanti lavori quanti sono i suoi membri, e questo insieme la viola. (D1, Sezione 12.2.)
15. Prendi una persona $p$. Tra le altre cinque, almeno tre conoscono $p$ oppure almeno tre non conoscono $p$, per il principio dei cassetti. Diciamo che $a$, $b$ e $c$ conoscono $p$; l'altro caso è analogo, a ruoli scambiati. Se due tra $a$, $b$ e $c$ si conoscono a vicenda, formano con $p$ tre persone che si conoscono tutte tra loro. Altrimenti, $a$, $b$ e $c$ non si conoscono tra loro. (D1, Sezione 14.1.)
