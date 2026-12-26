---
title: Registri a scorrimento e il campo con 256 elementi
source: content/A5-galois-theory/05-finite-fields/07-ffld-lfsr.md
source_hash: "4eaa5d71"
translator: agent
reviewed_by: ""
---

I campi finiti sono dentro i circuiti. Una fila di bit che scorre e rientra in sé stessa, il registro a scorrimento con retroazione lineare, calcola potenze di $x$ in $\mathbb{F}_2[x]/(f)$. Il campo con 256 elementi trasforma i byte in un campo, e il cifrario AES fa i conti proprio lì.

## Registri a scorrimento con retroazione lineare

::: definition def:ffld-lfsr (Registro a scorrimento con retroazione lineare)
Sia $f = x^n + c_{n-1}x^{n-1} + \dots + c_1x + c_0 \in \mathbb{F}_2[x]$. Il **registro a scorrimento con retroazione lineare** con polinomio di retroazione $f$ ha $n$ caselle $s_0, \dots, s_{n-1}$, ciascuna contenente un bit. Un passo sostituisce lo stato $(s_0, \dots, s_{n-1})$ con
$$ (c_0s_{n-1},\ s_0 + c_1s_{n-1},\ s_1 + c_2s_{n-1},\ \dots,\ s_{n-2} + c_{n-1}s_{n-1}) . $$
:::

::: lean def:ffld-lfsr
:::

Ogni bit si sposta di una casella verso l'alto, e il bit che esce dalla casella superiore viene sommato nelle caselle $i$ con $c_i = 1$. In un circuito è una fila di flip-flop con qualche porta XOR.

Dal punto di vista dell'algebra è la moltiplicazione per $x$. Leggiamo lo stato come la classe $s = s_0 + s_1x + \dots + s_{n-1}x^{n-1}$ in $\mathbb{F}_2[x]/(f)$. Allora
$$ xs = s_0x + \dots + s_{n-2}x^{n-1} + s_{n-1}x^n , $$
e $x^n = c_0 + c_1x + \dots + c_{n-1}x^{n-1}$ modulo $f$, poiché $-1 = 1$. Quindi un passo del registro è l'applicazione $s \mapsto xs$, e dopo $k$ passi lo stato è $x^ks$. La @fig:ffld-lfsr mostra il registro di $x^4 + x + 1$, dove il passo è $(s_0, s_1, s_2, s_3) \mapsto (s_3, s_0 + s_3, s_1, s_2)$.

::: figure fig:ffld-lfsr {fig=a5-ffld-lfsr width=0.95}
In alto: il registro di $f = x^4 + x + 1$, con caselle $s_0, \dots, s_3$. Il bit di $s_3$ torna in $s_0$ e viene sommato in $s_1$. In basso: i quindici stati a partire da $1000$, la classe 1, scritti come $s_0s_1s_2s_3$. Lo stato dopo $k$ passi è $x^k$ modulo $f$, il registro attraversa ogni stato non nullo una volta sola, e dopo 15 passi torna a $1000$.
:::

::: proposition prop:ffld-lfsr-period (Il periodo di un registro) {lean="none: the statement needs the order of x in F_2[x]/(f) and the period of a register, and the proof is left to a later pass"}
Sia $f \in \mathbb{F}_2[x]$ di grado $n$ con $f(0) = 1$.

1. La classe di $x$ è un elemento invertibile in $\mathbb{F}_2[x]/(f)$, e il registro che parte dallo stato $1$ ci ritorna per la prima volta dopo $e$ passi, dove $e$ è l'ordine di $x$.
2. Se $f$ è irriducibile, ogni stato non nullo ha periodo $e$, ed $e$ divide $2^n - 1$.
3. Il periodo è $2^n - 1$, e il registro attraversa tutti gli stati non nulli, esattamente quando $f$ è irriducibile e $x$ genera $\mathbb{F}_{2^n}^\times$.
:::

::: proof
1. Poiché $c_0 = 1$, si ha $x(x^{n-1} + c_{n-1}x^{n-2} + \dots + c_1) = f - 1 \equiv 1$ nel quoziente, quindi $x$ è un elemento invertibile. L'anello è finito, dunque $x$ ha un ordine finito $e$. Dopo $k$ passi lo stato $1$ diventa $x^k$, che è $1$ esattamente quando $e$ divide $k$.
2. Se $f$ è irriducibile, il quoziente è il campo $\mathbb{F}_{2^n}$. Per $s \neq 0$, si ha $x^ks = s$ esattamente quando $x^k = 1$, quindi il periodo di $s$ è $e$. Per il teorema di Lagrange, l'ordine $e$ divide $\lvert\mathbb{F}_{2^n}^\times\rvert = 2^n - 1$.
3. Gli stati formano un insieme di $2^n$ elementi e $0$ resta $0$, quindi un periodo di $2^n - 1$ implica che l'orbita di 1 contiene ogni stato non nullo. Allora ogni classe non nulla è una potenza di $x$, dunque è un elemento invertibile, e il quoziente è un campo. Quindi $f$ è irriducibile e $x$ genera il gruppo degli elementi invertibili. Il viceversa è il punto 2 con $e = 2^n - 1$.
:::

::: algorithm alg:ffld-lfsr (Un passo di un registro)
1. $t \gets s_{n-1}$, il bit che esce dal registro
2. per $i = 0, \dots, n - 1$: $s'_i \gets s_{i-1} - t\,f_i$, con $s_{-1} = 0$, dove $f_i$ è il coefficiente di $x^i$ in $f$
3. restituisci $s'$
:::

```go file=examples/A5/gf/gf.go region=lfsr
top := s[n-1] // the cell that leaves the register
next := make([]int, n)
for i := range n {
    prev := 0
    if i > 0 {
        prev = s[i-1] // each cell moves up by one
    }
    next[i] = ((prev-top*f.Coeff(i))%p + p) % p // x^n = -(f_0 + ... ) feeds back
}
return next
```

Il pacchetto funziona su qualsiasi $\mathbb{F}_p$, quindi sottrae $t f_i$, dove $f_i$ è il coefficiente di $x^i$ in $f$. Su $\mathbb{F}_2$ la sottrazione coincide con l'addizione, e $-f_i = c_i$.

::: example ex:ffld-lfsr-four (Tutti i registri di lunghezza quattro)
I polinomi di retroazione di grado 4 con $f(0) = 1$ sono gli otto polinomi $x^4 + ax^3 + bx^2 + cx + 1$. I loro periodi a partire dallo stato 1 sono gli ordini di $x$ (@fig:ffld-lfsr-period). Solo $x^4 + x + 1$ e $x^4 + x^3 + 1$ raggiungono il periodo massimo 15. Il polinomio irriducibile $x^4 + x^3 + x^2 + x + 1$ ha periodo 5, poiché divide $x^5 - 1$, come nel @pit:ffld-generator-words. Gli altri sono riducibili. Per esempio $x^4 + x^2 + 1 = (x^2 + x + 1)^2$ ha periodo 6.
:::

::: figure fig:ffld-lfsr-period {fig=a5-ffld-lfsr-period width=0.95}
Il periodo, cioè l'ordine di $x$ modulo $f$, per gli otto polinomi di retroazione $f = x^4 + ax^3 + bx^2 + cx + 1$, con i loro fattori su $\mathbb{F}_2$. I polinomi irriducibili $x^4 + x + 1$ e $x^4 + x^3 + 1$ hanno periodo 15. Il prodotto $(x + 1)(x^3 + x^2 + 1)$ e il prodotto $(x + 1)(x^3 + x + 1)$ hanno periodo 7. I prodotti $(x^2 + x + 1)^2$ e $(x + 1)^2(x^2 + x + 1)$ hanno periodo 6. Il polinomio irriducibile $x^4 + x^3 + x^2 + x + 1$ ha periodo 5, e $(x + 1)^4$ ha periodo 4.
:::

Un registro di lunghezza 64 con un $f$ ben scelto ha periodo $2^{64} - 1$, e i bit che produce superano molti test di casualità. Il libro di Golomb [@golomb1967] studia queste sequenze. Un registro da solo è un cifrario debole, poiché $2n$ bit in uscita determinano $f$ con l'algebra lineare. Ma i registri sono economici, e compaiono nelle somme di controllo e nei rimescolatori di bit di molti protocolli.

## Il campo dell'AES

Il cifrario AES, progettato da Daemen e Rijmen [@daemen2002], lavora su byte. Un byte $b_7b_6\dots b_0$ rappresenta la classe $b_7x^7 + \dots + b_1x + b_0$ in
$$ \mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1) . $$
L'addizione di byte è lo XOR bit per bit. Per moltiplicare per $x$, si sposta il byte di un bit a sinistra. Se un bit cade dalla posizione superiore, si aggiunge $x^4 + x^3 + x + 1$, il byte $\texttt{1B}$ in esadecimale. Un prodotto $ab$ è quindi la somma degli spostamenti $x^ka$ sui bit $k$ di $b$ che valgono 1.

::: algorithm alg:ffld-arith (Moltiplicazione di byte nel campo dell'AES)
1. $r \gets 0$
2. finché $b \neq 0$:
3. | se l'ultimo bit di $b$ è 1: $r \gets r + a$
4. | $a \gets xa$, con uno spostamento e, se un bit è caduto, uno XOR con $\texttt{1B}$
5. | $b \gets$ $b$ spostato di un bit a destra
6. restituisci $r$
:::

```go file=examples/A5/gf/gf.go region=aesmul
for b != 0 {
    if b&1 == 1 {
        r ^= a // add a x^k when the bit k of b is 1
    }
    hi := a & 0x80
    a <<= 1 // a times x
    if hi != 0 {
        a ^= AESPoly & 0xFF // x^8 = x^4 + x^3 + x + 1
    }
    b >>= 1
}
```

Lo standard AES dà come verifica $\texttt{57} \cdot \texttt{83} = \texttt{C1}$. L'inverso di un byte non nullo è $a^{254}$, poiché $a^{255} = 1$ per la @prop:ffld-roots-xq. Per esempio $\texttt{53}^{-1} = \texttt{CA}$. Il passo di sostituzione dell'AES prende questo inverso e poi gli applica una funzione affine su $\mathbb{F}_2$. L'inversione è ben lontana dall'essere lineare, ed è proprio questo il suo scopo (@fig:ffld-aes).

::: figure fig:ffld-aes {fig=a5-ffld-aes width=0.65}
La tabella degli inversi di $\mathbb{F}_{256}$ come griglia 16 per 16. La casella nella riga $h$ e colonna $l$ è colorata con l'inverso del byte che ha come prima cifra esadecimale $h$ e come seconda $l$, e 0 va in 0. La casella contornata è $\texttt{53}$, con inverso $\texttt{CA}$. Le tonalità non mostrano alcuno schema.
:::

Il polinomio $x^8 + x^4 + x^3 + x + 1$ è irriducibile, come conferma il criterio di Rabin, ma $x$ non genera $\mathbb{F}_{256}^\times$: il suo ordine è 51. L'elemento $x + 1$, il byte $\texttt{03}$, è un generatore, e il software spesso moltiplica usando tabelle di logaritmi in base $\texttt{03}$.

::: check chk:ffld-lfsr
1. Fai avanzare il registro di $x^4 + x + 1$ a partire da $1000$ per cinque passi, e verifica che lo stato sia $x^5 = x^2 + x$.
2. Qual è il periodo del registro di $x^3 + x + 1$? Di $x^3 + x^2 + x + 1$?
3. Nel campo dell'AES, calcola $\texttt{02} \cdot \texttt{80}$ e $\texttt{03} \cdot \texttt{03}$.
:::
