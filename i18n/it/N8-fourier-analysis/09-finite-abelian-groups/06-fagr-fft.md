---
title: La trasformata rapida di Fourier
source: content/N8-fourier-analysis/09-finite-abelian-groups/06-fagr-fft.md
source_hash: "1bfa937a"
translator: agent
reviewed_by: ""
---

Scrivi $\omega_N = e^{2\pi i/N}$. Questa sezione calcola le somme senza fattore
$$ A_k = \sum_{j=0}^{N-1} a_j \, \omega_N^{-jk} , \qquad k = 0, \dots, N - 1 , $$ {#eq:fagr-plain}
quindi $\hat a(k) = \frac1N A_k$ nella notazione della Sezione 9.3. L'idea è che gli esponenti si ripetono. Se $N = 2m$, allora $\omega_N^2 = \omega_m$ e $\omega_N^m = -1$. Così gli indici pari $j$ vedono solo le onde di $\mathbb{Z}/m\mathbb{Z}$, e lo stesso vale per gli indici dispari, dopo aver raccolto un fattore $\omega_N^{-k}$. A2 propone questo passaggio come esercizio (@exr:cip-fft), con il fattore $\frac{1}{\sqrt N}$.

::: theorem thm:fagr-fft (La trasformata in base 2) {lean="none: Mathlib has no fast Fourier transform"}
Sia $N = 2m$, e siano $E_k$ e $O_k$ le somme senza fattore di lunghezza $m$ di $(a_0, a_2, \dots, a_{N-2})$ e di $(a_1, a_3, \dots, a_{N-1})$. Allora per $0 \le k < m$
$$ A_k = E_k + \omega_N^{-k} O_k , \qquad A_{k + m} = E_k - \omega_N^{-k} O_k . $$ {#eq:fagr-step}
Per $N = 2^n$ l'uso ripetuto di questo passaggio calcola tutti gli $A_k$ con $\frac N2 \log_2 N$ moltiplicazioni complesse e $N \log_2 N$ addizioni e sottrazioni complesse.
:::

::: proof
Spezza l'@eq:fagr-plain nei termini con $j = 2r$ e $j = 2r + 1$ per $0 \le r < m$. Poiché $\omega_N^{-2rk} = \omega_m^{-rk}$,
$$ A_k = \sum_{r=0}^{m-1} a_{2r} \, \omega_m^{-rk} + \omega_N^{-k} \sum_{r=0}^{m-1} a_{2r+1} \, \omega_m^{-rk} . $$
Per $0 \le k < m$ questa è la prima formula. Per $k + m$ le due somme hanno gli stessi valori, perché $\omega_m^{-rm} = 1$, e il fattore è $\omega_N^{-k-m} = -\omega_N^{-k}$. Questa è la seconda formula.

Sia $M(N)$ il numero di moltiplicazioni per $N = 2^n$. Per $N = 1$ vale $A_0 = a_0$ e $M(1) = 0$. Un passaggio usa due trasformate di lunghezza $m$ e i $m$ prodotti $\omega_N^{-k} O_k$, quindi $M(2m) = 2M(m) + m$. Se $M(m) = \frac m2 \log_2 m$, allora $M(2m) = m \log_2 m + m = m \log_2(2m)$, e la formula segue per induzione su $n$. Il passaggio usa anche $2m$ addizioni e sottrazioni, e la stessa induzione dà $N \log_2 N$ di queste.
:::

Il metodo è l'**algoritmo di Cooley-Tukey** per potenze di $2$. Contiamo una moltiplicazione per ogni coppia nell'@eq:fagr-step, anche quando il fattore è $1$ o $-i$ e nessuna moltiplicazione sarebbe necessaria. Con questa regola $N = 8$ richiede $12$ moltiplicazioni e $N = 1024$ ne richiede $5120$, mentre la somma diretta richiede $1024^2 = 1048576$, circa $205$ volte di più. Per $N = 2^{20}$ il rapporto è circa $10^5$ (@fig:fagr-count).

::: figure fig:fagr-count {fig=n8-fagr-count width=0.85}
Il numero di moltiplicazioni complesse per $N = 2^n$ punti, su scala logaritmica. Punti pieni: la somma diretta. Punti vuoti: la trasformata in base 2. Il segmento tratteggiato è in $N = 1024$.
:::

::: algorithm alg:fagr-fft (Trasformata in base 2)
Per ricorsione:

1. in ingresso $a_0, \dots, a_{N-1}$ con $N = 2^n$. Se $N = 1$, restituisci $a_0$.
2. Calcola le trasformate $E$ e $O$ dei numeri con indice pari e dispari con questo algoritmo.
3. Per $0 \le k < \frac N2$ calcola $t = \omega_N^{-k} O_k$, e poni $A_k = E_k + t$ e $A_{k + N/2} = E_k - t$.
4. Restituisci $A_0, \dots, A_{N-1}$.

Sul posto (in place):

1. in ingresso un array $a$ di lunghezza $N = 2^n$. Scambia $a_j$ e $a_{r(j)}$ per ogni $j$ con $j < r(j)$, dove $r(j)$ ha le $n$ cifre binarie di $j$ in ordine opposto.
2. Per $m = 1, 2, 4, \dots, \frac N2$ taglia $a$ in blocchi di lunghezza $2m$. In ogni blocco, per $0 \le k < m$, siano $u$ e $v$ gli elementi nelle posizioni $k$ e $k + m$, poni $t = \omega_{2m}^{-k} v$, e sostituisci $u, v$ con $u + t, u - t$.
3. Restituisci l'array $a$, che ora contiene $A_0, \dots, A_{N-1}$.
:::

```go file=examples/N8/fft/fft.go region=recursion
if N == 1 {
    return []complex128{a[0]}, 0
}
m := N / 2
even, odd := make([]complex128, m), make([]complex128, m)
for j := range m {
    even[j], odd[j] = a[2*j], a[2*j+1]
}
E, c1 := FFT(even)
O, c2 := FFT(odd)
A := make([]complex128, N)
for k := range m {
    t := root(k, N) * O[k]
    A[k], A[k+m] = E[k]+t, E[k]-t
}
return A, c1 + c2 + m
```

La ricorsione separa prima gli indici per la loro ultima cifra binaria, poi ogni metà per la cifra precedente, e così via. In fondo l'indice con le cifre $j_{n-1} \dots j_1 j_0$ si trova nella posizione $j_0 j_1 \dots j_{n-1}$. Questo è lo scambio del passo 1. Dopo lo scambio, le coppie di vicini sono le trasformate di lunghezza $1$ da unire per prime, come nella @fig:fagr-butterfly.

```go file=examples/N8/fft/fft.go region=inplace
for j := range N {
    r := int(bits.Reverse64(uint64(j)) >> (64 - n))
    if j < r {
        a[j], a[r] = a[r], a[j]
    }
}
for m := 1; m < N; m *= 2 {
    for s := 0; s < N; s += 2 * m {
        for k := range m {
            t := w[k*(N/(2*m))] * a[s+m+k]
            a[s+k], a[s+m+k] = a[s+k]+t, a[s+k]-t
            count++
        }
    }
}
return count
```

::: figure fig:fagr-butterfly {fig=n8-fagr-butterfly width=0.95}
La trasformata sul posto con $8$ punti, da sinistra a destra in tre passaggi con $m = 1, 2, 4$. Ogni incrocio unisce due fili con $(u, v) \mapsto (u + t, u - t)$, dove $t$ è $v$ moltiplicato per il fattore sul filo inferiore. Ci sono $12$ incroci. Quello spesso calcola $A_1$ e $A_5$.
:::

::: example ex:fagr-fft-four (Quattro punti a mano)
Per $a = (1, 2, 3, 4)$ la parte pari $(1, 3)$ ha $E = (4, -2)$, e la parte dispari $(2, 4)$ ha $O = (6, -2)$. Con $\omega_4^{-1} = -i$ il passaggio dà $A_0 = 4 + 6 = 10$, $A_2 = 4 - 6 = -2$, $A_1 = -2 + (-i)(-2) = -2 + 2i$ e $A_3 = -2 - 2i$. Diviso per $\sqrt 4$, questo è il vettore $X$ della Sezione 9.1.
:::

L'inversa non richiede un nuovo programma. Per l'@eq:fagr-inversion, $a_j = \frac1N \sum_k A_k \omega_N^{jk}$. Il coniugato di questa somma è la trasformata senza fattore dei numeri $\overline{A_k}$. Quindi coniuga gli $A_k$, trasforma, coniuga di nuovo e dividi per $N$.

## Altre lunghezze

La stessa scomposizione funziona per $N = pm$ con qualsiasi $p \ge 2$. Scrivi $j = pr + s$ con $0 \le s < p$. Allora
$$ A_k = \sum_{s=0}^{p-1} \omega_N^{-sk} \sum_{r=0}^{m-1} a_{pr+s} \, \omega_m^{-rk} , $$ {#eq:fagr-general-step}
e le somme interne sono $p$ trasformate di lunghezza $m$. I fattori $\omega_N^{-sk}$ stanno tra i due livelli di somme. Quando la lunghezza è un prodotto di due numeri primi tra loro, si possono evitare.

Sia $N = pq$ con $\gcd(p, q) = 1$. Per $u$ modulo $p$ e $v$ modulo $q$ poni $j = qu + pv$ modulo $N$. Coppie diverse danno $j$ diversi: modulo $p$ la classe di $j$ è $qu$, e $q$ ha un inverso modulo $p$, quindi $j$ determina $u$, e nello stesso modo $v$. Così tutte le $N$ classi compaiono una volta. Poiché $\frac{jk}{N} = \frac{uk}{p} + \frac{vk}{q}$,
$$ A_k = \sum_{u=0}^{p-1} \omega_p^{-uk} \sum_{v=0}^{q-1} a_{qu+pv} \, \omega_q^{-vk} . $$ {#eq:fagr-coprime-step}
La somma interna dipende solo da $u$ e da $k$ modulo $q$, e quella esterna usa $k$ modulo $p$. Quindi $p$ trasformate di lunghezza $q$ e poi $q$ trasformate di lunghezza $p$ danno un array indicizzato dalle coppie $(k \bmod p, k \bmod q)$. Per il teorema cinese dei resti (@thm:chinese-remainder) ogni coppia appartiene a uno e un solo $k$ modulo $N$. Nel linguaggio della Sezione 9.2, $\mathbb{Z}/pq\mathbb{Z}$ è isomorfo a $\mathbb{Z}/p\mathbb{Z} \times \mathbb{Z}/q\mathbb{Z}$, e l'@eq:fagr-coprime-step è la trasformata sul prodotto. Se calcoli direttamente le somme interne, servono $pq^2 + qp^2 = N(p + q)$ moltiplicazioni: per $N = 15$ sono $120$ invece di $225$.

D12, *Algoritmi*, studia la trasformata in base 2 come esempio di *divide et impera*.

::: check chk:fagr-fft
1. Quante moltiplicazioni richiede la trasformata in base 2 per $N = 16$?
2. Dove si trova $a_3$ dopo il passo 1 della versione sul posto, per $N = 8$?
3. Perché l'@eq:fagr-coprime-step richiede $\gcd(p, q) = 1$?
:::
