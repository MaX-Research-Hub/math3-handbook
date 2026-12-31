---
title: Nim
source: content/D11-olympiad-combinatorics/12-games/04-cgt-nim.md
source_hash: "b9240356"
translator: agent
reviewed_by: ""
---

In **Nim** ci sono diversi mucchi di sassi. Con una mossa si sceglie un mucchio e se ne prende un numero qualsiasi di sassi, almeno uno, fino a tutto il mucchio. Il giocatore che prende l'ultimo sasso vince. Nim è un gioco imparziale con vittoria normale, e una posizione è l'elenco delle dimensioni dei mucchi. Con un solo mucchio il primo giocatore prende tutto. Con due mucchi il secondo giocatore vince esattamente quando i mucchi sono uguali, con la strategia di copiare della Sezione 2. Con tre mucchi non si vede alcuno schema di questo tipo, e la risposta richiede le cifre binarie dei mucchi.

## La nim-somma

::: definition def:cgt-nim-sum (Nim-somma)
Siano $a$ e $b$ numeri naturali, scritti in binario. La loro **nim-somma** $a \oplus b$ è il numero la cui cifra binaria in ogni posizione è 1 quando esattamente uno tra $a$ e $b$ ha la cifra 1 in quella posizione, e 0 altrimenti.
:::

La nim-somma somma modulo 2 le cifre in ogni posizione, senza riporti. Per esempio, $7 = 0111$ e $9 = 1001$ in binario, quindi $7 \oplus 9 = 1110 = 14$. In ogni posizione la cifra di $a \oplus b$ è la somma delle due cifre modulo 2. Così le regole della somma modulo 2 si estendono, posizione per posizione:

- $a \oplus b = b \oplus a$ e $(a \oplus b) \oplus c = a \oplus (b \oplus c)$;
- $a \oplus 0 = a$ e $a \oplus a = 0$;
- se $a \oplus b = c$, allora $b = a \oplus c$.

L'ultima regola segue dalle altre: fai la nim-somma con $a$ in entrambi i membri. Per la prima regola possiamo scrivere $a_1 \oplus a_2 \oplus \dots \oplus a_k$ senza parentesi, e la sua cifra in una posizione è 1 esattamente quando un numero dispari di $a_i$ ha la cifra 1 in quella posizione. I programmi scrivono $a \oplus b$ come `a ^ b`, l'«or esclusivo».

## Il teorema di Bouton

::: theorem thm:cgt-bouton (Teorema di Bouton)
Una posizione di Nim con mucchi di dimensioni $a_1, \dots, a_k$ è una posizione P esattamente quando
$$ a_1 \oplus a_2 \oplus \dots \oplus a_k = 0 . $$
:::

::: proof
Sia $P$ l'insieme delle posizioni con nim-somma 0. Verifichiamo le due condizioni della Sezione 1.

*Nessuna mossa porta da $P$ a $P$.* Una mossa cambia un mucchio, diciamo da $a_i$ a $a_i' < a_i$. La nuova nim-somma è $s' = s \oplus a_i \oplus a_i'$, dove $s$ è quella vecchia. Se $s = 0$ e $s' = 0$, allora $a_i \oplus a_i' = 0$, quindi $a_i = a_i'$, e la mossa non ha preso niente. Quindi una mossa da $P$ lascia $P$.

*Da ogni posizione fuori da $P$, qualche mossa porta dentro $P$.* Sia $s \ne 0$, e sia $2^d$ la posizione della cifra 1 più significativa di $s$. Un numero dispari di mucchi ha la cifra 1 nella posizione $2^d$, quindi almeno un mucchio $a_i$ ce l'ha. Poni $a_i' = a_i \oplus s$. Nelle posizioni sopra $2^d$ il numero $s$ ha cifra 0, quindi lì $a_i'$ coincide con $a_i$. Nella posizione $2^d$ la cifra 1 di $a_i$ diventa 0. Quindi $a_i' < a_i$, e la mossa da $a_i$ ad $a_i'$ è legale. La nuova nim-somma è $s \oplus a_i \oplus a_i' = s \oplus s = 0$.

La posizione terminale, con tutti i mucchi vuoti, ha nim-somma 0, e appartiene a $P$. Per il ragionamento della Sezione 1, $P$ è l'insieme delle posizioni P.
:::

::: lean thm:cgt-bouton
:::

C. L. Bouton dimostrò questo teorema e diede il nome al gioco nel 1901 [@bouton1901]. La dimostrazione è anche un algoritmo. Da una posizione N, trova la cifra più significativa della nim-somma $s$, scegli un mucchio con la cifra 1 in quella posizione e riducilo a $a_i \oplus s$.

::: example ex:cgt-nim-move (Mucchi di 7, 9 e 12)
In binario i mucchi sono $0111$, $1001$ e $1100$. Le cifre nella posizione 8 sono $0, 1, 1$, nella posizione 4 sono $1, 0, 1$, nella posizione 2 sono $1, 0, 0$, e nella posizione 1 sono $1, 1, 0$. Quindi la nim-somma è $0010 = 2$, e la posizione è una posizione N. La cifra più significativa di 2 è nella posizione 2, e solo il mucchio di 7 ha la cifra 1 lì. La mossa vincente lo riduce a $7 \oplus 2 = 5$, quindi prende 2 sassi. Allora $5 \oplus 9 \oplus 12 = 0$. La @fig:cgt-nim mostra i mucchi e la tabella delle cifre.
:::

::: figure fig:cgt-nim {fig=d11-cgt-nim}
Primo riquadro: Nim con mucchi di 7, 9 e 12 sassi. I due sassi vuoti del primo mucchio sono quelli che la mossa vincente prende. Secondo riquadro: i mucchi in binario, nelle colonne 8, 4, 2 e 1, e la loro nim-somma nell'ultima riga. La colonna ombreggiata contiene la cifra più significativa della nim-somma. Il primo mucchio è l'unico mucchio con la cifra 1 in quella colonna.
:::

Una posizione può avere diverse mosse vincenti: una per ogni mucchio con la cifra 1 nella posizione più significativa di $s$. Con mucchi di 1, 2 e 4 la nim-somma è 7, e solo il mucchio di 4 ha la cifra nella posizione 4. Quindi l'unica mossa vincente prende 1 sasso da esso, portandolo a 3, e lascia $1 \oplus 2 \oplus 3 = 0$.

Il programma examples/D11/grundy trova la mossa in poche righe. Il ciclo verifica $h \oplus s < h$, che vale esattamente quando $h$ ha la cifra 1 nella posizione più significativa di $s$.

::: algorithm alg:cgt-nim-move (Una mossa vincente in Nim)
1. Calcola la nim-somma $s$ dei mucchi
2. Se $s = 0$, rispondi che nessuna mossa vince
3. Trova un mucchio $h$ con $h \oplus s < h$
4. Riduci questo mucchio a $h \oplus s$
:::

```go file=examples/D11/grundy/grundy.go region=nimmove
s := NimSum(heaps)
if s == 0 {
    return 0, 0, false // a P-position: every move loses
}
for i, h := range heaps {
    if h^s < h { // h has a 1 in the leading digit of s
        return i, h ^ s, true
    }
}
panic("unreachable: some heap has the leading digit of s")
```

I test confrontano il teorema con una ricerca nell'albero del gioco per tutte le posizioni con tre mucchi di al massimo 12 sassi, e verificano che ogni mossa del programma lasci la nim-somma uguale a 0.

## Giochi che sono Nim travestito

Molti giochi si riducono a Nim quando si trovano i giusti mucchi. Ecco un esempio. Una fila di caselle contiene alcune monete, al massimo una per casella. Una mossa prende una moneta e la fa scorrere a sinistra, verso una casella libera, senza scavalcare un'altra moneta. Il giocatore che non può muovere perde. Numera le monete da destra a sinistra, e sia $g_i$ il numero di caselle libere tra la moneta $i$ e la moneta, o il bordo, alla sua sinistra. Una mossa della moneta $i$ di $t$ caselle diminuisce $g_i$ di $t$, e per $i \ge 2$ aumenta $g_{i-1}$ di $t$. I mucchi sono gli spazi $g_1, g_3, g_5, \dots$ nelle posizioni dispari. Una mossa di una moneta con numero dispari è una mossa di Nim su un mucchio. Una mossa di una moneta $i$ con numero pari aumenta lo spazio dispari $g_{i-1}$, e l'altro giocatore può allora muovere la moneta $i - 1$ delle stesse $t$ caselle e ripristinare tutti gli spazi dispari. Questo gioco è una forma di Nim a scala, e l'@exr:cgt-staircase chiede i dettagli.

::: check chk:cgt-nim
1. Calcola $5 \oplus 6$, $12 \oplus 10$ e $1 \oplus 2 \oplus 3$.
2. Nim con mucchi di 3, 4 e 5 è una posizione P? Trova tutte le mosse vincenti.
3. Perché $a_i \oplus s < a_i$ quando $a_i$ ha la cifra 1 nella posizione della cifra più significativa di $s$?
4. Dimostra che il secondo giocatore vince Nim con mucchi di $a$, $b$ e $a \oplus b$, per ogni $a$ e $b$.
:::
