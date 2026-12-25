---
title: Compressione di un'immagine
source: content/A1-linear-algebra/13-svd/07-image-compression.md
source_hash: "ce5f6888"
translator: agent
reviewed_by: ""
---

Un'immagine in scala di grigi di $m \times n$ pixel è una matrice $m \times n$ di numeri da 0 (nero) a 255 (bianco). Questa sezione ne comprime una con la SVD e misura ciò che promette il teorema di Eckart e Young.

L'immagine di prova è un disegno $128 \times 128$ di una casa, un albero e il sole sopra un campo a strisce. È generata da una formula, così puoi ricostruirla senza scaricare nulla. Le righe vanno dall'alto in basso, e $i$ e $j$ contano da 0. Il cielo si scurisce verso il basso, il campo sale in una collina dolce e ogni regola successiva dipinge sopra le precedenti:

```go file=examples/A1/svd/svd_test.go region=pixel
v := 150 + 70*i/90 // sky
if (i-26)*(i-26)+(j-98)*(j-98) <= 13*13 {
    v = 250 // sun
}
if h := 88 - j*(127-j)/512; i >= h { // field
    v = 70 + (i-h)/2
    if (i/3)%2 == 0 {
        v += 18
    }
}
if 60 <= i && i < 100 && 14 <= j && j < 56 {
    v = 205 // wall
}
if 34 <= i && i < 60 && abs(2*j-69) <= 2*(i-34)+4 {
    v = 55 // roof
}
if 76 <= i && i < 100 && 28 <= j && j < 38 {
    v = 35 // door
}
if 68 <= i && i < 80 && 42 <= j && j < 51 {
    v = 120 // window
}
if 74 <= i && i < 104 && 98 <= j && j < 104 {
    v = 45 // trunk
}
if (i-62)*(i-62)+(j-101)*(j-101) <= 17*17 { // crown
    v = 75
    if (i*7+j*3)%5 == 0 {
        v += 30
    }
}
return float64(v)
```

Il pacchetto salva l'immagine nel file `testdata/picture.pgm`, in formato PGM binario. Un file PGM è una breve intestazione di testo `P5`, la larghezza, l'altezza e il valore massimo 255, seguito da un byte per pixel, riga per riga. Le funzioni `ReadPGM` e `WritePGM` di `compress.go` lo leggono e lo scrivono, e molti visualizzatori di immagini lo mostrano.

L'approssimazione di rango $k$ è la somma parziale $A_k$ del @thm:eckart-young. Servono solo le prime $k$ colonne di $U$ e $V$ e i primi $k$ valori singolari:

```go file=examples/A1/svd/compress.go region=compress
m, n := len(u), len(v)
b := zeros(m, n)
for t := 0; t < k && t < len(sigma); t++ {
    for i := 0; i < m; i++ { // add σ_t u_t v_t^T, one row at a time
        c := sigma[t] * u[i][t]
        for j := 0; j < n; j++ {
            b[i][j] += c * v[j][t]
        }
    }
}
return b
```

Il test calcola la SVD dell'immagine, le approssimazioni per $k = 1, 5, 20, 50$ e i loro errori in entrambe le norme. Verifica anche la parte spettrale del @thm:eckart-young: la norma spettrale di $A - A_k$, calcolata con una seconda SVD, deve essere uguale a $\sigma_{k+1}$.

```go file=examples/A1/svd/svd_test.go region=picture
u, sigma, v, sweeps := SVD(a)
rank := 0
for _, s := range sigma {
    if s > 1e-10*sigma[0] {
        rank++
    }
}
total := 0.0 // the squared Frobenius norm of a
for _, s := range sigma {
    total += s * s
}
t.Logf("%d sweeps, rank %d, sigma1 = %.1f", sweeps, rank, sigma[0])
for _, k := range []int{1, 5, 20, 50} {
    b := Compress(u, sigma, v, k)
    e := zeros(128, 128) // the error a - b
    frob := 0.0
    for i := range a {
        for j := range a[i] {
            e[i][j] = a[i][j] - b[i][j]
            frob += e[i][j] * e[i][j]
        }
    }
    _, se, _, _ := SVD(e) // se[0] is the spectral norm of the error
    t.Logf("k = %2d: spectral %.4f, Frobenius %.4f, numbers stored %5d",
        k, se[0]/sigma[0], math.Sqrt(frob/total), k*(128+128+1))
    // Eckart-Young: the spectral error is sigma_{k+1}.
    if !near(se[0], sigma[k], 1e-9*sigma[0]) {
        t.Fatalf("k = %d: error %g, sigma_{k+1} = %g", k, se[0], sigma[k])
    }
}
```

L'esecuzione richiede 13 passate e trova il rango 66: l'immagine ha molte righe e colonne ripetute, nel cielo e nelle strisce, e quindi ha rango minore del massimo. Il valore singolare massimo è $\sigma_1 = 18710.6$, vicino a $\lVert A \rVert_F = 19429.1$, perché il primo pezzo contiene la luminosità media: $\sigma_1^2$ è il 93% di $\lVert A \rVert_F^2$. Ecco il risultato; per memorizzare $A_k$ servono $k(m + n + 1)$ numeri:

| $k$ | errore spettrale $\sigma_{k+1}/\sigma_1$ | errore di Frobenius | numeri memorizzati | frazione di $128^2$ |
|---|---|---|---|---|
| 1 | 0.1628 | 0.2694 | 257 | 1.6% |
| 5 | 0.0534 | 0.1053 | 1285 | 7.8% |
| 20 | 0.0129 | 0.0421 | 5140 | 31.4% |
| 50 | 0.0034 | 0.0069 | 12850 | 78.4% |

La @fig:compression-ranks mostra le immagini. Con $k = 1$ resta solo l'andamento della luminosità lungo le righe e le colonne, il singolo prodotto $\mathbf{u}_1\mathbf{v}_1^{\mathsf T}$. Con $k = 5$ appaiono la casa e il sole, con strisce di errore lungo i bordi. Con $k = 20$ l'immagine è vicina all'originale. L'errore residuo si trova sui bordi arrotondati del sole e dell'albero, che poche righe e poche colonne non descrivono bene. Tutti gli elementi vengono riportati nell'intervallo da 0 a 255 prima del disegno, come richiede il @pit:low-rank-entries.

::: figure fig:compression-ranks {fig=a1-compression-ranks width=1.0}
L'immagine di prova (a sinistra) e le sue migliori approssimazioni $A_k$ di rango $k = 1, 5, 20, 50$. Gli errori spettrali relativi sono $0.163$, $0.053$, $0.013$ e $0.003$. Un'immagine di rango 20 memorizza 5140 numeri invece di 16384.
:::

Perché le immagini si comprimono bene? La @fig:singular-value-decay confronta i valori singolari dell'immagine con quelli di una matrice $128 \times 128$ di valori di grigio casuali. I valori singolari dell'immagine continuano a calare: $\sigma_{21}$ è l'1.3% di $\sigma_1$, perché le righe vicine di un'immagine sono simili. Per il rumore, $\sigma_2$ è circa il 10% di $\sigma_1$, che contiene il grigio medio, e poi i valori calano lentamente: $\sigma_{51}$ è ancora la metà di $\sigma_2$. Pochi pezzi non bastano a descrivere il rumore, quindi per il rumore nessuna approssimazione di rango basso è buona.

::: figure fig:singular-value-decay {fig=a1-singular-value-decay width=0.7}
I valori singolari $\sigma_k/\sigma_1$ su scala logaritmica, per l'immagine di prova e per una matrice $128 \times 128$ di valori casuali da 0 a 255, etichettata rumore. L'immagine ha rango 66, quindi la sua curva si interrompe lì. Il rumore ha rango pieno e i suoi valori diminuiscono lentamente.
:::

::: remark rem:jpeg
Il formato JPEG non usa la SVD. Divide l'immagine in blocchi di $8 \times 8$ pixel e scrive ogni blocco in una base fissa di coseni, oggetto del volume sull'analisi di Fourier. Una base fissa non va memorizzata, mentre i vettori $\mathbf{u}_i$ e $\mathbf{v}_i$ della SVD devono essere memorizzati con l'immagine. La SVD fornisce la base migliore per una data matrice; è lo strumento da scegliere quando i dati non hanno una struttura fissa, come nel capitolo successivo.
:::

Per matrici grandi anche una sola SVD è costosa, circa $mn^2$ operazioni. I metodi randomizzati trovano i primi $k$ valori e vettori singolari con circa $mnk$ operazioni. Moltiplicano $A$ per alcuni vettori casuali, e i prodotti stanno principalmente nel sottospazio generato dai primi vettori singolari sinistri [@halko2011]. L'@exr:svd-randomized lo prova con la funzione `Randomized` del pacchetto.

::: check chk:svd-picture
1. Un'immagine $128 \times 128$ ha rango pieno 128. Quanti numeri memorizza $A_{10}$, e quale frazione dell'immagine è?
2. Un'immagine è identica in ogni riga. Qual è il suo rango, e quanto è buona $A_1$?
3. Perché $\sigma_1$ contiene la maggior parte di $\lVert A \rVert_F$ per un'immagine i cui valori di grigio sono tutti compresi tra 35 e 250?
:::
