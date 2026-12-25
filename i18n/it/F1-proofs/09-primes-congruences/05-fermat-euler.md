---
title: Inversi, Fermat ed Eulero
source: content/F1-proofs/09-primes-congruences/05-fermat-euler.md
source_hash: "8fbcd8cc"
translator: agent
reviewed_by: ""
---

Modulo 10, il numero 3 ha un compagno: $3 \cdot 7 = 21 \equiv 1$. Moltiplicare per 7 annulla la moltiplicazione per 3, quindi 7 agisce come $1/3$. Il numero 2 non ha compagni, perché $2x$ è pari e $2x - 1$ è dispari, quindi 10 non divide mai $2x - 1$. Questa sezione scopre quali numeri hanno un compagno, e poi usa i compagni per dimostrare due teoremi classici sulle potenze.

## Inversi modulo n

::: definition def:pc-inverse (Inverso modulo n)
Sia $n \geq 2$. Un intero $x$ è un inverso di $a$ modulo $n$ se $ax \equiv 1 \pmod{n}$. Chiamiamo tale $x$ un **inverso modulare** di $a$.
:::

::: proposition prop:inverse-mod-n (Inversi modulo n)
Sia $n \geq 2$. Un intero $a$ ha un inverso modulo $n$ se e solo se $\gcd(a, n) = 1$. L'inverso è unico modulo $n$: se $ax \equiv 1$ e $ay \equiv 1$, allora $x \equiv y \pmod{n}$.
:::

::: proof
Sia $\gcd(a, n) = 1$. Per l'identità di Bézout (@thm:bezout) esistono interi $x$ e $y$ tali che $ax + ny = 1$. Allora $ax - 1 = -ny$, quindi $ax \equiv 1 \pmod{n}$.

Viceversa, sia $ax \equiv 1 \pmod{n}$, quindi $ax - 1 = nk$ per un certo $k$. Sia $d = \gcd(a, n)$. Allora $d$ divide $a$ e $n$, quindi $d$ divide $ax - nk = 1$. Quindi $d = 1$.

Per l'unicità, moltiplichiamo $ay \equiv 1$ per $x$. Allora $x \equiv x(ay) = (ax)y \equiv y \pmod{n}$ per la @prop:pc-congruence-arithmetic.
:::

::: lean prop:inverse-mod-n
:::

La dimostrazione è una ricetta: l'algoritmo di Euclide, eseguito al contrario, fornisce l'inverso. Per esempio, trova l'inverso di 17 modulo 60. L'algoritmo di Euclide dà $60 = 3 \cdot 17 + 9$, $17 = 1 \cdot 9 + 8$ e $9 = 1 \cdot 8 + 1$. Tornando indietro, $1 = 9 - 8 = 9 - (17 - 9) = 2 \cdot 9 - 17 = 2(60 - 3 \cdot 17) - 17 = 2 \cdot 60 - 7 \cdot 17$. Quindi $17 \cdot (-7) \equiv 1$, e l'inverso è $-7 \equiv 53 \pmod{60}$. Verifica: $17 \cdot 53 = 901 = 15 \cdot 60 + 1$.

La @fig:units-mod-10 mostra le classi modulo 10 che hanno inversi. Sono 1, 3, 7 e 9, le classi coprime con 10. Qui 3 e 7 sono inversi l'uno dell'altro, e 1 e 9 sono inversi di sé stessi, poiché $9 \cdot 9 = 81 \equiv 1$.

::: figure fig:units-mod-10 {fig=f1-units-mod-10 width=0.4}
Le dieci classi modulo 10. Solo 1, 3, 7 e 9, in colore, hanno inversi. La corda unisce 3 e 7, inversi l'uno dell'altro, e gli archi indicano che 1 e 9 sono inversi di sé stessi. Le classi vuote hanno in comune con 10 un fattore 2 o 5.
:::

Con un inverso puoi semplificare. Questo risolve il problema del @pit:pc-no-division nel caso in cui il fattore sia coprimo con $n$.

::: corollary cor:pc-cancel (Semplificazione di un fattore coprimo)
Se $\gcd(a, n) = 1$ e $ab \equiv ac \pmod{n}$, allora $b \equiv c \pmod{n}$.
:::

::: proof
Sia $x$ un inverso di $a$ (@prop:inverse-mod-n). Moltiplichiamo entrambi i membri per $x$: $b \equiv (xa)b = x(ab) \equiv x(ac) = (xa)c \equiv c \pmod{n}$.
:::

## Il piccolo teorema di Fermat

Guarda di nuovo le potenze di 3 modulo 7: $3^6 \equiv 1$. Prova con 2: $2^6 = 64 = 9 \cdot 7 + 1$, quindi anche $2^6 \equiv 1$. Prova con 5: $5^2 = 25 \equiv 4$, $5^3 \equiv 20 \equiv 6$, e $5^6 \equiv 6^2 = 36 \equiv 1$. Nel 1640 Pierre de Fermat si accorse che è una regola generale.

::: theorem thm:fermat-little (Piccolo teorema di Fermat)
Sia $p$ un primo, e sia $a$ un intero con $p \nmid a$. Allora $a^{p-1} \equiv 1 \pmod{p}$.
:::

La dimostrazione si basa su un'osservazione, che la @fig:multiplication-mod-7 mostra per $p = 7$. Ogni riga della tavola di moltiplicazione modulo 7 contiene i numeri $1, 2, \dots, 6$, ciascuno una volta, in un nuovo ordine.

::: figure fig:multiplication-mod-7 {fig=f1-multiplication-mod-7 width=0.42}
La tavola di moltiplicazione modulo 7 sulle classi da 1 a 6. Il colore indica il valore. Ogni riga è una permutazione di $1, \dots, 6$. La riga del 3, in evidenza, è 3, 6, 2, 5, 1, 4.
:::

::: proof
Poiché $p$ è primo e $p \nmid a$, $\gcd(a, p) = 1$. Consideriamo i $p - 1$ numeri
$$ a \cdot 1, \; a \cdot 2, \; \dots, \; a \cdot (p - 1) . $$
Nessuno di essi è $\equiv 0$, poiché $p \nmid a$ e $p \nmid k$ per $1 \leq k \leq p - 1$ (@thm:euclid-lemma). Due di essi non sono mai congrui: se $ak \equiv al$, allora $k \equiv l$ per il @cor:pc-cancel, e quindi $k = l$. Quindi i loro resti sono $p - 1$ numeri distinti tra $1, \dots, p - 1$, il che significa che sono tutti, in un certo ordine. Moltiplichiamo le due liste:
$$ a^{p-1} \cdot (p - 1)! \equiv (p - 1)! \pmod{p} . $$
Il fattore $(p - 1)!$ è un prodotto di numeri che $p$ non divide, quindi $p \nmid (p-1)!$ per il lemma di Euclide. Semplifichiamo con il @cor:pc-cancel, e rimane $a^{p-1} \equiv 1$.
:::

Questo è il **piccolo teorema di Fermat**. Moltiplica entrambi i membri per $a$ per ottenere una forma che vale per ogni intero $a$, anche quando $p \mid a$:
$$ a^p \equiv a \pmod{p} . $$
Questa forma ha una seconda dimostrazione, fatta contando. Infila $p$ perline su un filo, ognuna di uno fra $a$ colori. Ci sono $a^p$ file possibili, e esattamente $a$ usano un solo colore. Unisci gli estremi di ogni altra fila per farne una collana, e falla ruotare. Quando $p$ è primo, una collana con due o più colori appare diversa in ciascuna delle sue $p$ posizioni, quindi le altre file si dividono in gruppi di $p$. Quindi $p \mid a^p - a$. La @fig:necklaces mostra i gruppi per $a = 2$ e $p = 3$ o $p = 5$. L'@exr:pc-necklace-proof ti chiede di scrivere la dimostrazione completa.

::: figure fig:necklaces {fig=f1-necklaces width=0.95}
File di perline in due colori, $a = 2$. (a) Le $2^3 = 8$ file di tre perline. Una è tutta vuota e una è tutta colorata. Le altre sei si dividono in due gruppi di tre rotazioni. (b) Con cinque perline, $2^5 - 2 = 30$ file formano sei gruppi di cinque. Ogni collana rappresenta il suo gruppo.
:::

## Il teorema di Eulero

Il teorema di Fermat richiede un modulo primo. Leonhard Eulero trovò la forma per un qualsiasi $n$. In essa, $p - 1$ diventa il numero di classi che hanno inversi.

::: definition def:euler-phi (Funzione phi di Eulero)
Per $n \geq 1$, sia $\varphi(n)$ il numero di interi $k$ con $1 \leq k \leq n$ e $\gcd(k, n) = 1$. Questa è la **funzione phi di Eulero**.
:::

Per esempio $\varphi(10) = 4$, contando 1, 3, 7 e 9, e $\varphi(12) = 4$, contando 1, 5, 7 e 11. Per un primo $p$, ciascuno tra $1, \dots, p - 1$ è coprimo con $p$, quindi $\varphi(p) = p - 1$. Per la @prop:inverse-mod-n, $\varphi(n)$ è il numero di classi modulo $n$ che hanno un inverso.

::: proposition prop:euler-theorem (Teorema di Eulero)
Sia $n \geq 2$ e $\gcd(a, n) = 1$. Allora $a^{\varphi(n)} \equiv 1 \pmod{n}$.
:::

::: proof
Ripetiamo la dimostrazione del teorema di Fermat con meno numeri. Siano $r_1, \dots, r_m$, con $m = \varphi(n)$, i numeri da 1 a $n$ che sono coprimi con $n$. I numeri $ar_1, \dots, ar_m$ sono anch'essi coprimi con $n$ (@thm:euclid-lemma). Due di essi non sono mai congrui, per il @cor:pc-cancel. Quindi i loro resti sono $r_1, \dots, r_m$ in un certo ordine, e
$$ a^m \cdot r_1 \cdots r_m \equiv r_1 \cdots r_m \pmod{n} . $$
Il prodotto $r_1 \cdots r_m$ è coprimo con $n$, quindi possiamo semplificarlo, e rimane $a^m \equiv 1$.
:::

Questo è il **teorema di Eulero**. Per $n = p$ primo è il teorema di Fermat. Per $n = 10$ afferma che $a^4 \equiv 1 \pmod{10}$ quando $a$ è dispari e non multiplo di 5. Ecco perché la cifra delle unità di $7^{100}$ nell'@ex:pc-last-digit è 1. Ora si capisce il @pit:pc-no-division: quando $\gcd(a, n) = 1$, gli esponenti di $a$ si possono ridurre modulo $\varphi(n)$, non modulo $n$.

## Calcolo di potenze grandi

Il teorema di Eulero non aiuta quando l'esponente è minore di $\varphi(n)$, o quando $\gcd(a, n) > 1$. Un computer usa allora i quadrati ripetuti. Per trovare $3^{100} \bmod 7$, eleva al quadrato ripetutamente: $3^2 \equiv 2$, $3^4 \equiv 4$, $3^8 \equiv 2$, $3^{16} \equiv 4$, $3^{32} \equiv 2$, $3^{64} \equiv 4$. Poiché $100 = 64 + 32 + 4$, si ottiene $3^{100} = 3^{64} \cdot 3^{32} \cdot 3^4 \equiv 4 \cdot 2 \cdot 4 = 32 \equiv 4 \pmod{7}$, come nell'@ex:pc-powers-of-three. Le cifre binarie dell'esponente indicano quali quadrati moltiplicare.

::: algorithm alg:modpow (Quadrati e prodotti)
1. dati gli interi $a \geq 0$, $k \geq 0$ e $n \geq 2$
2. sia $r = 1$ e $s = a \bmod n$
3. finché $k > 0$
4. | se $k$ è dispari, sostituisci $r$ con $rs \bmod n$
5. | sostituisci $s$ con $s^2 \bmod n$, e $k$ con $\lfloor k/2 \rfloor$
6. restituisci $r$, che è $a^k \bmod n$
:::

A ogni passo $r \cdot s^k \bmod n$ rimane invariato, e alla fine $k = 0$, quindi $r$ è la risposta. Il ciclo viene eseguito una volta per ogni cifra binaria di $k$, quindi un esponente di 600 cifre richiede circa 2000 passi, non $10^{600}$. In Go i prodotti possono superare i 64 bit, quindi il programma usa un prodotto a 128 bit per ogni passo.

```go file=examples/F1/modpow/modpow.go region=modpow
// Pow returns a^k mod n for n >= 1. It reads the bits of k from the right:
// each step squares the power a^(2^i), and multiplies it into the result
// when bit i of k is 1. So it makes about 2 log2(k) multiplications.
func Pow(a, k, n uint64) uint64 {
    result := 1 % n
    a %= n
    for k > 0 {
        if k&1 == 1 {
            result = mulMod(result, a, n)
        }
        a = mulMod(a, a, n)
        k >>= 1
    }
    return result
}
```

::: pitfall pit:pc-fermat-converse
Il viceversa del teorema di Fermat è falso. Se $a^{n-1} \equiv 1 \pmod{n}$, non necessariamente $n$ è primo. Il più piccolo caso con $a = 2$ è $n = 341 = 11 \cdot 31$, dove $2^{340} \equiv 1 \pmod{341}$. Peggio ancora, $561 = 3 \cdot 11 \cdot 17$ soddisfa $a^{560} \equiv 1 \pmod{561}$ per ogni $a$ coprimo con 561. Questi numeri sono chiamati numeri di Carmichael. Un test basato sul teorema di Fermat può dimostrare che un numero è composto, ma non può dimostrare che un numero è primo.
:::

::: check chk:pc-fermat
1. Trova l'inverso di 4 modulo 9.
2. Quali classi modulo 12 hanno inversi? Qual è l'inverso di ciascuna?
3. Trova $5^{100} \bmod 13$.
4. Calcola $\varphi(15)$.
:::
