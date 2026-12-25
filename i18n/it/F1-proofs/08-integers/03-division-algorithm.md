---
title: L'algoritmo della divisione
source: content/F1-proofs/08-integers/03-division-algorithm.md
source_hash: "6a82e075"
translator: agent
reviewed_by: ""
---

Non ogni intero divide ogni altro, quindi non si può sempre dividere. Ma si può sempre dividere con un resto. Segna i multipli di 5 sulla retta dei numeri: $\dots, -10, -5, 0, 5, 10, 15, 20, 25, \dots$. I multipli dividono la retta in tratti di lunghezza 5. Ogni intero $a$ appartiene a uno di questi tratti: è un multiplo $5q$ più un passo $r$ pari a 0, 1, 2, 3 o 4. Per $a = 23$ il tratto inizia in 20, e $23 = 4 \cdot 5 + 3$. Per $a = -7$ il tratto inizia in $-10$, e $-7 = (-2) \cdot 5 + 3$. La @fig:division-line, all'inizio del capitolo, mostra entrambi i casi.

## Il teorema

::: theorem thm:division-algorithm (L'algoritmo della divisione)
Siano $a$ e $b$ interi con $b > 0$. Esistono, e sono unici, due interi $q$ e $r$ tali che
$$ a = qb + r \quad \text{e} \quad 0 \leq r < b . $$
:::

::: lean thm:division-algorithm
:::

L'intero $q$ è il **quoziente** e $r$ è il **resto** della divisione di $a$ per $b$. Scriviamo $a \bmod b$ per il resto. Quindi $23 \bmod 5 = 3$, $-7 \bmod 5 = 3$ e $20 \bmod 5 = 0$. Il nome «algoritmo» è una tradizione: il teorema afferma che $q$ e $r$ esistono, e la dimostrazione mostra come trovarli.

Il teorema ha due parti, esistenza e unicità, e anche la dimostrazione ha due parti. Per l'esistenza usiamo la figura: $r$ è la distanza di $a$ dal multiplo di $b$ più vicino alla sua sinistra, cioè il più piccolo dei numeri $a - qb$ non negativi. Il principio del buon ordinamento afferma che questo minimo esiste.

::: proof
Esistenza. Sia
$$ S = \{ a - qb \mid q \in \mathbb{Z} \text{ e } a - qb \geq 0 \} , $$
un insieme di numeri naturali. Non è vuoto: prendi $q = -\lvert a \rvert$. Allora $a - qb = a + \lvert a \rvert b \geq a + \lvert a \rvert \geq 0$, poiché $b \geq 1$. Per il principio del buon ordinamento (@thm:well-ordering), $S$ ha un elemento minimo $r$, e $r = a - qb$ per un certo intero $q$. Allora $a = qb + r$ e $r \geq 0$. Supponiamo che $r \geq b$. Allora $r - b = a - (q + 1) b$ non è negativo, quindi è un elemento di $S$ ed è minore di $r$. Questo contraddice la scelta di $r$ come elemento minimo. Perciò $r < b$.

Unicità. Supponiamo $a = qb + r = q'b + r'$ con $0 \leq r < b$ e $0 \leq r' < b$. Allora $(q - q') b = r' - r$. Il membro di destra è strettamente compreso tra $-b$ e $b$, quindi $\lvert q - q' \rvert b < b$, e $\lvert q - q' \rvert < 1$. L'unico intero con valore assoluto minore di 1 è 0. Quindi $q = q'$, e allora $r = a - qb = r'$.
:::

Entrambe le parti sono importanti. L'esistenza afferma che ogni intero ha un resto. L'unicità afferma che il resto è ben definito: due persone che dividono correttamente $a$ per $b$ ottengono lo stesso $q$ e lo stesso $r$. Senza la condizione $0 \leq r < b$, l'unicità non vale: $23 = 4 \cdot 5 + 3 = 3 \cdot 5 + 8 = 5 \cdot 5 + (-2)$.

::: example ex:div-quotients (Alcune divisioni)
1. $a = 47$, $b = 6$: $47 = 7 \cdot 6 + 5$, quindi $q = 7$ e $r = 5$.
2. $a = -47$, $b = 6$: i multipli di 6 minori o uguali a $-47$ sono $-48, -54, \dots$, e il maggiore è $-48 = (-8) \cdot 6$. Quindi $-47 = (-8) \cdot 6 + 1$, con $q = -8$ e $r = 1$.
3. $a = 6$, $b = 47$: $6 = 0 \cdot 47 + 6$. Quando $0 \leq a < b$, il quoziente è 0 e il resto è $a$.
4. $a = 0$: $0 = 0 \cdot b + 0$ per ogni $b > 0$.
:::

Per un divisore negativo $b$ esiste una versione con $0 \leq r < \lvert b \rvert$: applica il teorema a $-b$ e cambia il segno del quoziente. L'@exr:div-division-practice lo usa.

## Conseguenze

La prima conseguenza mette in relazione il resto con la divisibilità.

::: corollary cor:div-remainder-zero (Divisibilità e resto)
Sia $b > 0$. Allora $b \mid a$ se e solo se $a \bmod b = 0$.
:::

::: proof
Se $a \bmod b = 0$, allora $a = qb$, quindi $b \mid a$. Viceversa, se $a = kb$, allora $a = kb + 0$ con $0 \leq 0 < b$. Per l'unicità nel @thm:division-algorithm, il resto è 0.
:::

La seconda conseguenza classifica gli interi secondo i loro resti. Per $b = 2$ i resti sono 0 e 1, quindi ogni intero è $2k$ oppure $2k + 1$, cioè pari o dispari, e non entrambi. Il Capitolo 3 ha usato questo fatto, la @prop:even-or-odd, senza dimostrazione; ora è dimostrato. Per $b = 3$, ogni intero è esattamente di una delle forme $3k$, $3k + 1$ e $3k + 2$. Una dimostrazione per casi su queste forme è un metodo comune.

::: example ex:div-square-mod-three (Quadrati e 3)
Dimostriamo che $n^2 \bmod 3$ è 0 o 1 per ogni intero $n$, mai 2. Dividi $n$ per 3: $n = 3k + r$ con $r \in \{0, 1, 2\}$.

- Se $r = 0$, allora $n^2 = 9k^2 = 3(3k^2)$, con resto 0.
- Se $r = 1$, allora $n^2 = 9k^2 + 6k + 1 = 3(3k^2 + 2k) + 1$, con resto 1.
- Se $r = 2$, allora $n^2 = 9k^2 + 12k + 4 = 3(3k^2 + 4k + 1) + 1$, con resto 1.

Quindi nessun quadrato lascia resto 2 nella divisione per 3. Per esempio, $n^2 = 3m + 2$ non ha soluzioni intere, e quindi il numero $3 \cdot 10^{100} + 2$ non è un quadrato.
:::

I quadrati nella divisione per 4 si comportano allo stesso modo: i loro resti sono 0 e 1 (@ex:pf-squares-mod-four).

## La divisione in un programma

I linguaggi di programmazione hanno operatori per il quoziente e il resto. In Go, `a / b` e `a % b` forniscono un quoziente e un resto con `a == (a/b)*b + a%b`. Ma Go arrotonda il quoziente verso 0, quindi per $a = -7$ e $b = 5$ ottiene `-7 / 5 == -1` e `-7 % 5 == -2`. Questo resto è negativo, quindi non è il resto del @thm:division-algorithm. La funzione `DivMod` lo corregge: quando il resto di Go è negativo, diminuisce il quoziente di un'unità e aggiunge $\lvert b \rvert$ al resto.

```go file=examples/F1/euclid/euclid.go region=divmod
q, r = a/b, a%b // Go: a = q*b + r, but r < 0 when a < 0
if r < 0 {
    if b > 0 {
        q, r = q-1, r+b
    } else {
        q, r = q+1, r-b
    }
}
return q, r
```

Il file di test verifica `DivMod` su tutte le coppie con $-50 \leq a \leq 50$ e $-9 \leq b \leq 9$, $b \neq 0$: in ogni caso $a = qb + r$ e $0 \leq r < \lvert b \rvert$.

::: pitfall pit:div-negative-remainder
Linguaggi e calcolatori diversi danno risposte diverse per il resto di un numero negativo. Go, C e Java danno `-7 % 5 == -2`; Python dà `-7 % 5 == 3`. In questo libro, come nel @thm:division-algorithm, il resto di $a$ nella divisione per $b > 0$ è sempre in $\{0, 1, \dots, b - 1\}$. Un programma che controlla se un numero è dispari con `n % 2 == 1` sbaglia per i numeri dispari negativi in Go, poiché `-3 % 2 == -1`. Scrivi invece `n % 2 != 0`.
:::

::: check chk:div-division
1. Trova $q$ e $r$ per $a = 100$, $b = 7$ e per $a = -100$, $b = 7$.
2. Nella dimostrazione dell'esistenza, perché l'insieme $S$ non è vuoto quando $a$ è negativo? Verificalo per $a = -7$ e $b = 5$.
3. Dimostra che il prodotto di due interi consecutivi lascia resto 0 nella divisione per 2, per casi su $n \bmod 2$.
:::
