---
title: Di nuovo RSA
source: content/T1-elementary-number-theory/11-primality-factoring/07-prt-rsa.md
source_hash: "76e49a53"
translator: agent
reviewed_by: ""
---

F1 costruì RSA a partire dal teorema di Fermat (@prop:pc-rsa-correct). Una chiave è $n = pq$ con primi $p \neq q$, un esponente pubblico $e$ e un valore segreto $d$ con $ed \equiv 1 \pmod{(p - 1)(q - 1)}$. Un messaggio $m$ viene inviato come $c = m^e \bmod n$, e $m = c^d \bmod n$. Questo capitolo dà ciò che F1 ha dato per scontato: un metodo per trovare primi grandi, una decifrazione veloce e una spiegazione di come il sistema può cedere.

## La costruzione delle chiavi

Un modulo di 2048 bit richiede due primi di 1024 bit. Per il teorema dei numeri primi del Capitolo 10, un numero casuale vicino a $2^{1024}$ è primo con probabilità circa $1/(1024 \log 2) \approx 1/710$, quindi un numero dispari casuale è primo con probabilità circa $1/355$. Un programma estrae numeri dispari casuali di 1024 bit, scarta quelli con un fattore primo piccolo ed esegue l'@alg:prt-miller-rabin su quelli rimasti. Con $t$ giri, il @thm:prt-miller-rabin limita a $4^{-t}$ la probabilità che un numero composto passi il test. Il pacchetto `rsa` prende $e = 65537$ e i primi con $p \not\equiv 1 \pmod e$, così che $\gcd(e, (p - 1)(q - 1)) = 1$.

## La decifrazione con il teorema cinese dei resti

Il proprietario della chiave conosce $p$ e $q$ e può calcolare separatamente modulo $p$ e modulo $q$.

::: proposition prop:prt-rsa-crt (Decifrazione con il teorema cinese dei resti)
Sia $n = pq$ con primi $p \neq q$, sia $d_p = d \bmod (p - 1)$ e $d_q = d \bmod (q - 1)$, e sia $q' = q^{-1} \bmod p$. Dato $c$, calcola
$$
m_1 = c^{d_p} \bmod p, \qquad m_2 = c^{d_q} \bmod q, \qquad h = q'(m_1 - m_2) \bmod p .
$$
Allora $m = m_2 + hq$ è $c^d \bmod n$.
:::

::: proof
Se $p \nmid c$, allora $c^{p-1} \equiv 1 \pmod p$, e da $d \equiv d_p \pmod{p - 1}$ segue $c^d \equiv c^{d_p} \pmod p$. Se $p \mid c$, tutti e due i membri sono 0. Quindi $c^d \equiv m_1 \pmod p$, e analogamente $c^d \equiv m_2 \pmod q$. Ora $m \equiv m_2 \pmod q$, e $m \equiv m_2 + q q'(m_1 - m_2) \equiv m_1 \pmod p$. Inoltre $0 \leq m \leq (q - 1) + (p - 1)q = n - 1$. Per il @thm:zn-crt-map, $m = c^d \bmod n$.
:::

::: algorithm alg:prt-rsa-crt (Decifrazione RSA con il teorema cinese dei resti)
1. dati $c$ e i valori segreti $p$, $q$, $d_p$, $d_q$ e $q'$
2. calcola $m_1 = c^{d_p} \bmod p$ e $m_2 = c^{d_q} \bmod q$
3. calcola $h = q'(m_1 - m_2) \bmod p$
4. restituisci $m_2 + hq$
:::

```go file=examples/T1/rsa/rsa.go region=crt
// DecryptCRT returns c^D mod N with two powers of half the size:
// m1 = c^DP mod P and m2 = c^DQ mod Q. Garner's form of the Chinese
// remainder theorem joins them: m = m2 + Q h with h = QInv (m1 - m2) mod P.
func (k *Key) DecryptCRT(c *big.Int) *big.Int {
    m1 := new(big.Int).Exp(c, k.DP, k.P)
    m2 := new(big.Int).Exp(c, k.DQ, k.Q)
    h := new(big.Int).Sub(m1, m2)
    h.Mul(h, k.QInv).Mod(h, k.P)
    return h.Mul(h, k.Q).Add(h, m2)
}
```

Per la chiave dell'@ex:pc-rsa-small, con $p = 61$, $q = 53$, $d = 2753$ e $c = 2790$, ottieni $d_p = 53$, $d_q = 49$ e $q' = 38$. Allora $m_1 = 2790^{53} \bmod 61 = 4$, $m_2 = 2790^{49} \bmod 53 = 12$, $h = 38 \cdot (4 - 12) \bmod 61 = 1$, e $m = 12 + 53 = 65$, il messaggio di F1.

Per la @prop:prt-power-cost, una potenza costa circa il cubo del numero di cifre. Ognuna delle due potenze ha metà delle cifre e un esponente di metà lunghezza, quindi costa circa $1/8$ della potenza completa, e le due insieme costano $1/4$. La @fig:prt-rsa-crt confronta i due metodi. In Go a 2048 bit, una decifrazione richiede 9.1 ms con il metodo diretto e 3.1 ms con il teorema cinese dei resti. Il guadagno è circa 3, un po' meno di quanto previsto dal conteggio.

::: figure fig:prt-rsa-crt {fig=t1-prt-rsa-crt width=0.95}
Due metodi di decifrazione. In alto: una potenza $c^d \bmod n$, con un modulo e un esponente di $2k$ bit, a costo 1. In basso: due potenze $c^{d_p} \bmod p$ e $c^{d_q} \bmod q$ con $k$ bit ognuna, a costo $1/8 + 1/8$, combinate con il teorema cinese dei resti.
:::

## Che cosa compromette RSA

Chiunque fattorizzi $n$ può calcolare $d$, come fece Bob in F1. Le sezioni precedenti indicano diversi punti deboli.

- Primi vicini. Se $|p - q| < 2n^{1/4}$, il metodo di Fermat fattorizza $n$ subito (@prop:prt-fermat-factor).
- $p - 1$ liscio. Il metodo di Pollard trova $p$ (@prop:prt-pollard-p-1). I primi casuali di 1024 bit ne sono protetti con alta probabilità.
- Primi condivisi. Se due chiavi $n_1$ e $n_2$ condividono un primo, allora $\gcd(n_1, n_2)$ lo rivela in un istante. Dispositivi con numeri casuali scadenti hanno prodotto chiavi di questo tipo.
- Messaggi piccoli. Con $e = 3$ e $m < n^{1/3}$, $c = m^3$ come intero, e la sua radice cubica è $m$. I sistemi reali aggiungono bit casuali a ogni messaggio (@pit:pc-rsa-toy).

La minaccia maggiore è una macchina di un nuovo tipo. Nel 1994 Shor trovò un algoritmo che fattorizza $n$ in un tempo polinomiale nel numero di cifre su un computer quantistico [@shor1997]. Trova l'ordine di un elemento invertibile modulo $n$, e l'ordine dà un fattore, come nell'@exr:prt-order-factor. Nessun computer quantistico si avvicina ancora alla grandezza necessaria. Tuttavia, nell'agosto 2024 il NIST ha pubblicato FIPS 203, uno standard per lo scambio di chiavi basato sui reticoli invece che sulla fattorizzazione [@fips203].

::: check chk:prt-rsa
1. Verifica $d_p$, $d_q$ e $q'$ nell'esempio precedente.
2. Le chiavi $3233$ e $4087$ condividono un primo. Trovalo e fattorizza le due chiavi.
3. Perché solo il proprietario della chiave può decifrare con l'@alg:prt-rsa-crt?
:::
