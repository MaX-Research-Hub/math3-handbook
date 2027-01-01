---
title: L'algoritmo in base 2
source: content/C1-numerical-analysis/05-trigonometric-fft/03-tgi-fft.md
source_hash: "118f70f0"
translator: agent
reviewed_by: ""
---

Una fotografia ha milioni di pixel. Per $N = 2^{20}$ campioni la somma diretta dell'@eq:tgi-coefficients costa $10^{12}$ moltiplicazioni complesse, mentre la trasformata rapida di Fourier di questa sezione ne richiede circa $10^{7}$: ore contro secondi.

## Separazione in campioni pari e dispari

Sia $N$ pari. Separa la somma per $F_k$ nei termini con $j = 2l$ pari e $j = 2l + 1$ dispari. Poiché $\omega_N^{2} = \omega_{N/2}$,
$$ F_k = \sum_{l = 0}^{N/2 - 1} f_{2l} \, \omega_{N/2}^{-lk} + \omega_N^{-k} \sum_{l = 0}^{N/2 - 1} f_{2l + 1} \, \omega_{N/2}^{-lk} = E_k + \omega_N^{-k} O_k , $$ {#eq:tgi-split}
dove $E$ e $O$ sono le trasformate di lunghezza $N/2$ dei campioni pari e dei campioni dispari. Entrambe hanno periodo $N/2$ in $k$, e $\omega_N^{-(k + N/2)} = -\omega_N^{-k}$. Quindi per $k = 0, \dots, N/2 - 1$,
$$ F_k = E_k + \omega_N^{-k} O_k, \qquad F_{k + N/2} = E_k - \omega_N^{-k} O_k . $$ {#eq:tgi-butterfly}
Un prodotto $\omega_N^{-k} O_k$ serve per due risultati.

::: definition def:tgi-butterfly (Farfalla)
Una **farfalla** con fattore di rotazione $w$ è l'applicazione $(a, b) \mapsto (a + wb, \; a - wb)$ di $\mathbb{C}^{2}$. Costa una moltiplicazione complessa e due addizioni complesse.
:::

::: lean def:tgi-butterfly
:::

Il nome deriva dalla forma del diagramma, due linee che si incrociano. La funzione Go `FFTRecursive` segue l'@eq:tgi-butterfly:

```go file=examples/C1/fourier/fourier.go region=fft-recursive
n := len(f)
if n == 1 {
    return []complex128{f[0]}
}
even := make([]complex128, n/2)
odd := make([]complex128, n/2)
for j := 0; j < n/2; j++ {
    even[j], odd[j] = f[2*j], f[2*j+1]
}
E, O := FFTRecursive(even), FFTRecursive(odd)
F := make([]complex128, n)
for k := 0; k < n/2; k++ {
    t := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(n)) * O[k]
    F[k], F[k+n/2] = E[k]+t, E[k]-t // the butterfly
}
return F
```

::: theorem thm:tgi-fft-count (Costo della FFT in base 2)
Sia $N = 2^{p}$. La ricorsione dell'@eq:tgi-butterfly, applicata fino a trasformate di lunghezza 1, calcola la trasformata $F$ di $f$ con $\frac{N}{2} \log_2 N$ farfalle, cioè $\frac{N}{2} \log_2 N$ moltiplicazioni complesse e $N \log_2 N$ addizioni complesse.
:::

::: proof
La trasformata di lunghezza 1 è $F_0 = f_0$, senza operazioni. Per $N = 2^{p}$ con $p \ge 1$, l'@eq:tgi-butterfly è corretta per l'@eq:tgi-split, e usa due trasformate di lunghezza $N/2$ e $N/2$ farfalle. Quindi il numero $B(N)$ di farfalle soddisfa $B(1) = 0$ e $B(N) = 2B(N/2) + N/2$. Allora $B(N)/N = B(N/2)/(N/2) + \frac{1}{2}$, da cui $B(N)/N = p/2$ e $B(N) = \frac{N}{2} p$.
:::

::: lean thm:tgi-fft-count
:::

Il conteggio include le farfalle con $w = 1$. Ce ne sono $N - 1$, una in ciascuna delle $N - 1$ trasformate di lunghezza almeno 2 nella ricorsione, quindi il numero di moltiplicazioni non banali è $\frac{N}{2} \log_2 N - N + 1$. Una moltiplicazione complessa costa 4 moltiplicazioni reali e 2 addizioni reali, quindi la FFT costa circa $5 N \log_2 N$ operazioni reali. La @fig:tgi-cost confronta i conteggi.

::: figure fig:tgi-cost {fig=c1-tgi-cost width=0.95}
Il numero di moltiplicazioni complesse in funzione di $N = 2, 4, \dots, 2^{21}$, in scala logaritmica sui due assi: $N^{2}$ per la somma diretta (in nero) e $\frac{N}{2} \log_2 N$ per la FFT in base 2 (in colore). Il loro rapporto $2N/\log_2 N$ è 205 per $N = 1024$ e $2 \cdot 10^{5}$ per $N = 2^{21}$.
:::

I tempi misurati confermano i conteggi. Su un solo core di un server le funzioni Go `DFT` e `FFT` hanno richiesto $27.5$ ms e $0.31$ ms per $N = 1024$, e $6.94$ s e $14.7$ ms per $N = 16384$, con rapporti di 89 e 472.

## La forma iterativa

La ricorsione crea nuovi vettori a ogni livello, mentre i programmi usati in pratica lavorano sul posto. Svolgi la ricorsione per $N = 8$. La prima separazione ordina i campioni secondo l'ultimo bit dell'indice: $(f_0, f_2, f_4, f_6)$ e $(f_1, f_3, f_5, f_7)$. La seconda separazione ordina ogni metà secondo il bit successivo, e così via. In fondo i campioni si trovano nell'ordine $f_0, f_4, f_2, f_6, f_1, f_5, f_3, f_7$. Scritti in binario, $4 = 100_2$ occupa la posizione $1 = 001_2$, e $6 = 110_2$ la posizione $3 = 011_2$: ogni indice occupa la posizione data dai suoi bit letti al contrario.

::: definition def:tgi-bit-reversal (Permutazione di inversione dei bit)
Sia $N = 2^{p}$ e scrivi $j = b_{p - 1} 2^{p - 1} + \dots + b_1 2 + b_0$ con bit $b_i \in \{0, 1\}$. La sua inversione dei bit è $r(j) = b_0 2^{p - 1} + b_1 2^{p - 2} + \dots + b_{p - 1}$. La **permutazione di inversione dei bit** di un vettore di lunghezza $N$ sposta l'elemento di indice $j$ nell'indice $r(j)$.
:::

::: lean def:tgi-bit-reversal
:::

Poiché $r(r(j)) = j$, la permutazione è l'inversa di se stessa. Si esegue sul posto scambiando $f_j$ e $f_{r(j)}$ per ogni $j < r(j)$. La @fig:tgi-bit-reversal la mostra per $N = 16$.

::: figure fig:tgi-bit-reversal {fig=c1-tgi-bit-reversal width=0.95}
La permutazione di inversione dei bit per $N = 16$. Ogni indice $j$ nella riga superiore, con i suoi quattro bit, è collegato a $r(j)$ nella riga inferiore. Le coppie $1 \leftrightarrow 8$, $3 \leftrightarrow 12$ e così via vengono scambiate; gli indici $0$, $6$, $9$ e $15$, i cui bit si leggono allo stesso modo in entrambe le direzioni, restano al loro posto (in colore).
:::

Dopo la permutazione l'algoritmo esegue i livelli della ricorsione dal basso verso l'alto. Nello stadio $s = 1, \dots, p$ combina blocchi contigui di lunghezza $m/2$, con $m = 2^{s}$, in trasformate di lunghezza $m$ mediante farfalle con i fattori $\omega_m^{-k}$, $k = 0, \dots, m/2 - 1$. La @fig:tgi-butterfly disegna l'intero calcolo per $N = 8$.

::: figure fig:tgi-butterfly {fig=c1-tgi-butterfly width=0.95}
Il diagramma a farfalla della FFT di lunghezza 8. I campioni entrano a sinistra nell'ordine dei bit invertiti, e la trasformata $F_0, \dots, F_7$ esce a destra in ordine naturale. Lo stadio 1 combina righe vicine, lo stadio 2 righe a distanza due con i fattori $1$ e $w_4^{1} = \omega_4^{-1}$, e lo stadio 3 righe a distanza quattro. La farfalla dello stadio 3 che unisce le righe 1 e 5 con il fattore $w_8^{1} = \omega_8^{-1}$ è in colore.
:::

Le funzioni Go eseguono la permutazione con l'istruzione che inverte i bit di una parola del processore, e poi gli stadi:

```go file=examples/C1/fourier/fourier.go region=bit-reverse
n := len(f)
shift := 64 - bits.Len(uint(n-1))
for j := 0; j < n; j++ {
    r := int(bits.Reverse64(uint64(j)) >> shift)
    if j < r {
        f[j], f[r] = f[r], f[j]
    }
}
```

```go file=examples/C1/fourier/fourier.go region=fft-iterative
n := len(f)
if n <= 1 {
    return
}
BitReverse(f)
for m := 2; m <= n; m *= 2 { // the length of the transforms built in this stage
    for k := 0; k < m/2; k++ {
        w := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(m))
        for s := 0; s < n; s += m {
            t := w * f[s+k+m/2]
            f[s+k], f[s+k+m/2] = f[s+k]+t, f[s+k]-t
        }
    }
}
```

La trasformata inversa è la funzione `IFFT`. Per la @prop:tgi-inverse essa coniuga l'input, chiama `FFT`, coniuga di nuovo e divide per $N$, quindi costa una FFT in più e $O(N)$ operazioni. I test del pacchetto confrontano `FFT` con `DFT` e verificano che `IFFT` annulli `FFT`.

## Altre lunghezze

La separazione dell'@eq:tgi-split funziona per ogni fattore di $N$. Se $N = N_1 N_2$, la somma si spezza in $N_1$ trasformate di lunghezza $N_2$, che vengono poi combinate mediante piccole trasformate di lunghezza $N_1$ con fattori di rotazione. Questo è l'algoritmo generale di Cooley e Tukey [@cooley1965], e l'@exr:tgi-radix-3 sviluppa il caso $N_1 = 3$. Per un $N$ primo altri metodi riducono la trasformata a una convoluzione, quindi le librerie trattano qualsiasi lunghezza in $O(N \log N)$ operazioni, più velocemente quando $N$ ha solo piccoli fattori primi.

Un caso contrario: un algoritmo che divide $N$ in due metà e calcola ciascuna metà dei risultati con la somma diretta costa comunque $2 \cdot N \cdot \frac{N}{2} = N^{2}$ moltiplicazioni. Il risparmio della FFT deriva dall'@eq:tgi-butterfly, dove ogni prodotto $\omega_N^{-k} O_k$ viene usato due volte, e dal fatto che questo si ripete a ogni livello.

::: pitfall pit:tgi-pad-length
Non aggiungere zeri ai campioni per raggiungere una potenza di 2 se vuoi l'interpolante o i coefficienti di Fourier. Il vettore con zeri aggiunti ha una trasformata diversa, con altre frequenze e un salto alla fine dei dati. L'aggiunta di zeri è corretta per le convoluzioni, come mostra la @sec:tgi-convolution.
:::

::: check chk:tgi-fft
1. Scrivi l'inversione dei bit di ogni indice per $N = 8$ ed elenca i punti fissi.
2. Quante farfalle usa la FFT in base 2 di lunghezza 16, e quante di esse hanno $w = 1$?
3. Applica una volta l'@eq:tgi-butterfly per calcolare la trasformata di $(1, 2, 3, 4)$ a partire dalle trasformate di $(1, 3)$ e $(2, 4)$.
:::
