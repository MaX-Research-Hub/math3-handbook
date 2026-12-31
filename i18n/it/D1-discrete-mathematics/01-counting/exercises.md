---
title: Esercizi
source: content/D1-discrete-mathematics/01-counting/exercises.md
source_hash: "0b763669"
translator: agent
reviewed_by: ""
---

::: exercise exr:cnt-plates {level=1}
Un paese produce targhe automobilistiche con 3 lettere seguite da 3 cifre. Non usa le lettere I e O, perché si confondono con 1 e 0.

1. Quante targhe ci sono?
2. Quante ce ne sono se la prima cifra non può essere 0?
3. Quante targhe hanno tre lettere uguali?
:::

::: exercise exr:cnt-passwords {level=1}
Una password è una parola formata con i 36 simboli da a a z e da 0 a 9.

1. Quante password di lunghezza 6 ci sono?
2. Quante di esse contengono almeno una cifra?
3. Quante password hanno lunghezza 6, 7 oppure 8?
:::

::: exercise exr:cnt-menu {level=1}
Un ristorante ha 4 antipasti, 6 piatti principali e 3 dessert.

1. Un pasto è un piatto principale, con o senza antipasto, e con o senza dessert. Quante combinazioni di pasto ci sono?
2. Quante combinazioni di pasto hanno esattamente due portate, una delle quali un piatto principale?
3. Quale regola hai usato in ogni passaggio?
:::

::: exercise exr:cnt-functions-small {level=1}
1. Scrivi tutte le funzioni da $[3]$ a $\{a, b\}$ come parole di lunghezza 3.
2. Quante di esse assumono entrambi i valori $a$ e $b$?
3. Quante funzioni da $[2]$ a $[3]$ assumono due valori distinti? Disegnale come nella @fig:function-arrows.
:::

::: exercise exr:cnt-bits {level=1}
Conta le parole binarie di lunghezza 8 che

1. iniziano e terminano con 1;
2. hanno esattamente un 1;
3. si leggono allo stesso modo da sinistra a destra e da destra a sinistra.
:::

::: exercise exr:cnt-divisors {level=2}
Sia $n = p_1^{a_1} p_2^{a_2} \cdots p_k^{a_k}$, con primi distinti $p_i$ ed esponenti $a_i \ge 1$.

1. Dimostra che il numero di divisori positivi di $n$ è $d(n) = (a_1 + 1)(a_2 + 1) \cdots (a_k + 1)$. Indica la biiezione che usi.
2. Calcola $d(360)$.
3. Trova il più piccolo $n$ tale che $d(n) = 12$.
:::

::: exercise exr:cnt-even-subsets {level=2}
1. Dimostra di nuovo la @prop:cnt-even-odd, questa volta per induzione su $n$.
2. Dimostra che esattamente metà dei sottoinsiemi di $[n]$, per $n \ge 1$, hanno somma degli elementi pari. (L'insieme vuoto ha somma 0.)
:::

::: exercise exr:cnt-distinct-digits-four {level=2}
Conta i numeri di quattro cifre (da 1000 a 9999) che

1. hanno quattro cifre diverse;
2. hanno quattro cifre diverse e sono pari;
3. hanno quattro cifre diverse, una delle quali è 7.
:::

::: exercise exr:cnt-handshake-parity {level=2}
1. Fai sedere 10 persone ai posti $0, 1, \dots, 9$ di un tavolo rotondo. La persona $i$ stringe la mano alle persone nei posti $i + 1$, $i - 1$ e $i + 5$, con gli indici presi modulo 10. Dimostra che ogni persona stringe esattamente 3 mani.
2. Per quali $n \ge 1$ possono $n$ persone stringersi le mani in modo che ciascuna ne stringa esattamente 3? Dimostra la tua risposta.
:::

::: exercise exr:cnt-divisor-sum {level=2}
Sia $\sigma(k)$ la somma dei divisori positivi di $k$. Dimostra con il doppio conteggio che
$$ \sigma(1) + \sigma(2) + \dots + \sigma(n) = \sum_{j=1}^{n} j \Bigl\lfloor \frac{n}{j} \Bigr\rfloor , $$
e verifica la formula per $n = 6$.
:::

::: exercise exr:cnt-committee-pairs {level=2}
Un club di 9 membri ha 12 commissioni di 3 membri ciascuna, e ogni coppia di membri sta insieme in esattamente una commissione.

1. Dimostra che ogni membro sta nello stesso numero $r$ di commissioni, e trova $r$. (Suggerimento: fissa un membro e conta le coppie di quel membro con un altro membro.)
2. Verifica il conteggio delle coppie di membri in due modi: ce ne sono $9 \cdot 8 / 2 = 36$, e ogni commissione ne contiene 3.
:::

::: exercise exr:cnt-sum-k-subsets {level=3}
Sia $s(n, k)$ il numero dei sottoinsiemi di cardinalità $k$ di $[n]$. Dimostra che
$$ \sum_{k=0}^{n} k \, s(n, k) = n \, 2^{n-1} $$
per doppio conteggio delle coppie $(x, S)$ con $x \in S \subseteq [n]$.
:::

::: exercise exr:cnt-onto-two {level=3}
1. Dimostra che ci sono $2^m - 2$ funzioni suriettive da $[m]$ su $\{a, b\}$, per $m \ge 1$.
2. Quante funzioni da $[m]$ a $\{a, b, c\}$ assumono esattamente due valori?
3. Usa la regola della somma e le parti 1 e 2 per trovare il numero di funzioni suriettive da $[m]$ su $\{a, b, c\}$.
:::

::: exercise exr:cnt-subset-pairs {level=3}
Dimostra che il numero di coppie $(A, B)$ con $A \subseteq B \subseteq [n]$ è $3^n$. (Suggerimento: assegna a ogni elemento una tra tre etichette.) Quante coppie $(A, B)$ di sottoinsiemi di $[n]$ soddisfano $A \cap B = \varnothing$?
:::

::: exercise exr:cnt-brute-force {level=3 compute=true}
Scrivi un programma che elenchi tutte le funzioni da $[m]$ a $[n]$ con il metodo dell'@alg:cnt-enumerate-words. Per ogni $m, n \le 6$, conta le funzioni, le funzioni che assumono $n$ valori distinti e le funzioni che assumono $m$ valori distinti. Confronta il primo conteggio con il @thm:count-functions e il secondo con la tua risposta all'@exr:cnt-onto-two per $n = 2$ e $n = 3$. Il pacchetto `examples/D1/enumerate` contiene la funzione `Functions(m, n)` da cui partire.
:::

::: exercise exr:cnt-product-rule-lean {level=3 lean=true}
In Lean con Mathlib, `Fintype.card α` è il numero di elementi di un tipo finito `α`, e `α × β` è il tipo delle coppie. Il teorema `Fintype.card_prod` afferma che `Fintype.card (α × β) = Fintype.card α * Fintype.card β`.

1. Enuncia la regola del prodotto per tre tipi finiti `α`, `β`, `γ` e dimostrala con `Fintype.card_prod` due volte.
2. Il teorema `Fintype.card_fun` afferma che il tipo `α → β` delle funzioni ha `Fintype.card β ^ Fintype.card α` elementi. Usalo per enunciare il @thm:count-functions per `Fin m → Fin n`, e dimostralo con `simp`.
:::

::: lean exr:cnt-product-rule-lean
:::

::: exercise exr:cnt-permutation-matrices {level=4 source=anand1966}
Sia $a_r(n)$ il numero delle tabelle $n \times n$ di 0 e 1 in cui ogni riga e ogni colonna contiene esattamente $r$ volte 1.

1. Dimostra che $a_1(n) = n!$, il numero di biiezioni di $[n]$.
2. Dimostra che $a_2(1) = 0$, $a_2(2) = 1$ e $a_2(3) = 6$.
3. Dimostra che, ponendo $a_2(0) = 1$,
$$ a_2(n) = \frac{n(n-1)}{2} \bigl( 2 a_2(n-1) + (n-1) a_2(n-2) \bigr) \qquad (n \ge 2) . $$
(Suggerimento: elimina la prima riga e fondi in una colonna le due colonne in cui essa aveva i suoi 1. Osserva gli elementi di quella nuova colonna.)
4. Calcola $a_2(4)$, $a_2(5)$ e $a_2(6)$.
:::

## Parliamone

- Spiega a un amico perché $2^3 = 8$ conta sia i sottoinsiemi di un insieme di tre elementi sia le parole binarie di lunghezza 3. Usa la @fig:subsets-bits.
- Trova un conteggio nella vita quotidiana, come numeri di telefono, codici postali o codici di un lucchetto, e discuti quale regola utilizza e cosa trascura.
- All'inizio del capitolo si chiedeva quanti completi ci sono. Discuti con un compagno che cosa cambia se alcune camicie non stanno bene con alcuni pantaloni.
- Una dimostrazione per biiezione è migliore di una dimostrazione per calcolo? Discuti usando i sottoinsiemi pari e dispari della @sec:double-counting come esempio.
- Esamina l'@ex:cnt-soccer-ball e prova lo stesso conteggio su un dado, una piramide e un prisma con un esagono a ogni estremità.
