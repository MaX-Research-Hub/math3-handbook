---
title: RSA con numeri piccoli
source: content/F1-proofs/09-primes-congruences/07-rsa.md
source_hash: "c61f7ef9"
translator: agent
reviewed_by: ""
---

Alice vuole inviare a Bob un numero segreto via internet, dove chiunque può leggere i messaggi. Alice e Bob non si sono mai incontrati, quindi non hanno nessun codice segreto in comune. Bob può dire a tutto il mondo come cifrare un messaggio per lui, e restare l'unico a poterlo leggere? Nel 1977 Ron Rivest, Adi Shamir e Leonard Adleman trovarono un modo. Usa solo i teoremi di questo capitolo, e protegge gran parte del traffico su internet ancora oggi.

## Lo schema

Bob prepara la sua serratura e il suo segreto in tre passi.

1. Sceglie due primi diversi $p$ e $q$, e calcola $n = pq$ e $\varphi(n) = (p - 1)(q - 1)$.
2. Sceglie un esponente $e$ con $\gcd(e, \varphi(n)) = 1$.
3. Calcola l'inverso $d$ di $e$ modulo $\varphi(n)$ (@prop:inverse-mod-n), con $1 \leq d < \varphi(n)$.

La coppia $(n, e)$ è la **chiave pubblica** di Bob. La fa conoscere a tutti. I numeri $p$, $q$ e $d$ sono il suo segreto. Per inviare un messaggio $m$ con $0 \leq m < n$, Alice calcola
$$ c = m^e \bmod n $$
e invia $c$. Bob calcola $c^d \bmod n$, e la proposizione seguente mostra che questo dà $m$. Questo schema è l'**RSA**, dalle iniziali dei suoi tre inventori.

::: example ex:pc-rsa-small (Una piccola chiave RSA)
Bob sceglie $p = 61$ e $q = 53$. Allora $n = 3233$ e $\varphi(n) = 60 \cdot 52 = 3120$. Sceglie $e = 17$, che è primo e non divide 3120. Per trovare $d$, esegue l'algoritmo di Euclide: $3120 = 183 \cdot 17 + 9$, $17 = 1 \cdot 9 + 8$ e $9 = 1 \cdot 8 + 1$. Risalendo, $1 = 2 \cdot 3120 - 367 \cdot 17$, quindi $d \equiv -367 \equiv 2753 \pmod{3120}$. Verifica: $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$.

Alice vuole inviare $m = 65$. Calcola $65^{17} \bmod 3233 = 2790$ con i quadrati ripetuti (@alg:modpow), e invia 2790. Bob calcola $2790^{2753} \bmod 3233 = 65$. La @fig:rsa-flow mostra chi sa che cosa.
:::

::: figure fig:rsa-flow {fig=f1-rsa-flow width=0.95}
L'esempio RSA. Bob pubblica $(3233, 17)$. Alice cifra $m = 65$ come $c = 65^{17} \bmod 3233 = 2790$, e lo invia attraverso il canale aperto, nel riquadro tratteggiato, dove chiunque può leggerlo. Bob lo decifra con $d = 2753$. Solo Bob conosce il segreto scritto sotto il suo riquadro: $p = 61$, $q = 53$ e $d$.
:::

## Perché funziona

::: proposition prop:pc-rsa-correct (RSA decifra correttamente)
Siano $p \neq q$ primi, $n = pq$, ed $ed \equiv 1 \pmod{(p - 1)(q - 1)}$ con $e, d \geq 1$. Allora $m^{ed} \equiv m \pmod{n}$ per ogni intero $m$.
:::

::: proof
Scriviamo $ed = 1 + k(p - 1)(q - 1)$ con $k \geq 0$. Mostriamo prima che $m^{ed} \equiv m \pmod{p}$, in due casi.

Se $p \mid m$, entrambi i membri sono $\equiv 0 \pmod{p}$.

Se $p \nmid m$, allora $m^{p-1} \equiv 1 \pmod{p}$ per il piccolo teorema di Fermat (@thm:fermat-little). Quindi
$$ m^{ed} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1 = m \pmod{p} . $$
 Allo stesso modo $m^{ed} \equiv m \pmod{q}$. Quindi $m^{ed}$ e $m$ soddisfano entrambi la coppia $x \equiv m \pmod{p}$, $x \equiv m \pmod{q}$. I primi $p$ e $q$ sono coprimi, quindi l'unicità del @thm:chinese-remainder dà $m^{ed} \equiv m \pmod{pq}$.
:::

::: lean prop:pc-rsa-correct
:::

Quindi Bob ottiene $c^d = (m^e)^d = m^{ed} \equiv m \pmod{n}$, e poiché $0 \leq m < n$, il resto è proprio $m$. I tre passi di Bob e i calcoli di Alice e Bob sono programmi brevi. La potenza usa il pacchetto della @sec:fermat-euler.

```go file=examples/F1/rsa/rsa.go region=keygen
// NewKey makes a key from two different primes p and q and an exponent e. The
// secret exponent d is the inverse of e modulo (p-1)(q-1), so e must be
// coprime to (p-1)(q-1). NewKey does not check that p and q are prime.
func NewKey(p, q, e uint64) (Key, error) {
    phi := (p - 1) * (q - 1)
    d, ok := inverse(e, phi)
    if !ok {
        return Key{}, errors.New("rsa: e has no inverse modulo (p-1)(q-1)")
    }
    return Key{N: p * q, E: e, D: d}, nil
}
```

```go file=examples/F1/rsa/rsa.go region=crypt
// Encrypt turns a message 0 <= m < N into m^E mod N. Anyone can do this.
func (k Key) Encrypt(m uint64) uint64 { return modpow.Pow(m, k.E, k.N) }

// Decrypt turns c back into c^D mod N. Only the owner of D can do this.
func (k Key) Decrypt(c uint64) uint64 { return modpow.Pow(c, k.D, k.N) }
```

## Perché lo si crede sicuro

Tutti conoscono $n$ ed $e$. Per trovare $d$, un attaccante ha bisogno di $\varphi(n)$. Se l'attaccante conosce $\varphi(n) = n - p - q + 1$, allora conosce $p + q$ e $pq$, e $p$ e $q$ sono le radici di un'equazione di secondo grado. Quindi trovare $\varphi(n)$ è altrettanto difficile che scomporre $n$. Per $n = 3233$ la divisione per tentativi della @prop:pc-trial-division trova subito $61$. Per primi di 300 cifre ciascuno, $n$ ha circa 600 cifre, e nessun metodo noto può scomporlo nell'arco di una vita umana. Nessuno ha però dimostrato che la scomposizione sia difficile. La sicurezza di RSA è una convinzione, nata dal fatto che molti hanno cercato un metodo veloce senza trovarlo. Non è un teorema.

::: pitfall pit:pc-rsa-toy
Non usare lo schema di questa sezione, né il pacchetto Go, per proteggere dati reali. I primi piccoli si trovano con la divisione per tentativi in un istante. I primi grandi non bastano nemmeno. Se Alice invia due volte lo stesso messaggio breve, ottiene lo stesso $c$. Se $m$ è piccolo, allora $m^e$ può essere minore di $n$, e una normale radice $e$-esima fa ritrovare $m$. I sistemi reali aggiungono un riempimento casuale a ogni messaggio e seguono standard pubblicati. Il commento all'inizio del pacchetto Go dice lo stesso.
:::

::: check chk:pc-rsa
1. Bob sceglie $p = 5$, $q = 11$ ed $e = 3$. Trova $n$, $\varphi(n)$ e $d$. Cifra $m = 2$, e decifra il risultato.
2. Perché $e$ deve essere coprimo con $\varphi(n)$?
3. Perché la dimostrazione della @prop:pc-rsa-correct richiede il caso $p \mid m$ a parte? Dai un messaggio $m$ con $0 < m < 3233$ divisibile per 61.
:::
