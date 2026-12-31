---
title: Disposizioni
source: content/D1-discrete-mathematics/02-permutations-combinations/01-arrangements.md
source_hash: "b5d0bff0"
translator: agent
reviewed_by: ""
---

Una disposizione mette alcuni oggetti in fila, e due file con gli stessi oggetti in ordine diverso contano come file diverse. Il podio dell'inizio del capitolo è una disposizione di 3 corridori su 8. Questa sezione conta le disposizioni con la regola del prodotto del Capitolo 1, e fornisce un programma che le elenca.

## Permutazioni e fattoriali decrescenti

::: definition def:permutation (Permutazione)
Sia $A$ un insieme finito. Una **permutazione** di $A$ è una biiezione da $A$ a $A$. Per $A = [n]$ scriviamo la permutazione $\sigma$ come la parola $\sigma(1)\sigma(2)\cdots\sigma(n)$, che contiene ogni elemento di $[n]$ esattamente una volta. Più in generale, per $0 \le k \le \lvert A \rvert$, una $k$-[disposizione]{.idx} di $A$ è una parola di lunghezza $k$ su $A$ le cui $k$ lettere sono tutte diverse.
:::

::: lean def:permutation
:::

Le permutazioni di $[3]$ sono le sei parole 123, 132, 213, 231, 312 e 321, le foglie della @fig:permutations-tree con $a, b, c$ al posto di $1, 2, 3$. La parola 121 è una parola di lunghezza 3 su $[3]$ ma non una permutazione: la lettera 1 compare due volte e la lettera 3 non compare. Una $k$-disposizione coincide con una funzione iniettiva da $[k]$ ad $A$, per la biiezione del Capitolo 1 tra parole e funzioni.

::: definition def:falling-factorial (Fattoriale decrescente)
Per interi $n$ e $k \ge 0$, il **fattoriale decrescente** è
$$ n^{\underline{k}} = n (n - 1) (n - 2) \cdots (n - k + 1) , $$
il prodotto di $k$ fattori che partono da $n$ e scendono di 1. Per $k = 0$ il prodotto è vuoto e $n^{\underline{0}} = 1$.
:::

::: lean def:falling-factorial
:::

Ad esempio, $8^{\underline{3}} = 8 \cdot 7 \cdot 6 = 336$, $5^{\underline{5}} = 120$ e $3^{\underline{5}} = 3 \cdot 2 \cdot 1 \cdot 0 \cdot (-1) = 0$. In generale $n^{\underline{n}} = n!$, e $n^{\underline{k}} = 0$ quando $0 \le n < k$, poiché allora uno dei fattori è 0. La notazione con la linea sotto l'esponente proviene da [@graham1994]; altri libri scrivono $(n)_k$ oppure $P(n, k)$.

::: theorem thm:count-injections (Conteggio delle iniezioni)
Siano $A$ e $B$ insiemi finiti con $\lvert A \rvert = k$ e $\lvert B \rvert = n$. Il numero delle funzioni iniettive da $A$ a $B$ è $n^{\underline{k}}$. In particolare $B$ ha $n^{\underline{k}}$ disposizioni di lunghezza $k$.
:::

::: proof
Elenca gli elementi di $A$ come $a_1, \dots, a_k$. Come nella dimostrazione del @thm:count-functions, una funzione $f$ è l'elenco $(f(a_1), \dots, f(a_k))$, e $f$ è iniettiva esattamente quando le voci dell'elenco sono tutte diverse. Scegli le voci da sinistra a destra. Dopo $i - 1$ voci diverse, la voce $f(a_i)$ può essere qualunque elemento di $B$ eccetto queste $i - 1$, quindi ha $n - (i - 1)$ possibilità, indipendentemente dalle voci precedenti. Se $k \le n$, tutti questi numeri sono almeno 1, e la regola del prodotto (@thm:product-rule) dà $n (n - 1) \cdots (n - k + 1) = n^{\underline{k}}$ elenchi. Se $k > n$, allora il passo $n + 1$ non ha alcuna possibilità, e il conteggio è 0, che è di nuovo $n^{\underline{k}}$.
:::

::: lean thm:count-injections
:::

Il caso $k > n$ afferma che non esiste una funzione iniettiva da un insieme finito più grande a uno più piccolo. Questo è il principio dei cassetti, oggetto del Capitolo 4, che qui appare come un conteggio nullo.

::: theorem thm:count-permutations (Conteggio delle permutazioni)
Un insieme finito con $n$ elementi ha esattamente $n!$ permutazioni.
:::

::: proof
Sia $\lvert A \rvert = n$. Una biiezione da $A$ ad $A$ è iniettiva, quindi ce ne sono al più $n^{\underline{n}} = n!$ per il @thm:count-injections. Viceversa, sia $f \colon A \to A$ iniettiva. Allora $f$ è una biiezione da $A$ alla sua immagine $f(A)$, quindi $\lvert f(A) \rvert = n$ per la @prop:cnt-same-size. Gli insiemi $f(A)$ e $A \setminus f(A)$ sono disgiunti con unione $A$, quindi la regola della somma dà $\lvert A \setminus f(A) \rvert = n - n = 0$. Quindi $f(A) = A$, e $f$ è suriettiva. Così le permutazioni di $A$ sono esattamente le iniezioni da $A$ ad $A$, e ce ne sono $n!$.
:::

::: lean thm:count-permutations
:::

::: example ex:sel-podium (Podi e file)
Il podio dell'inizio del capitolo è un'iniezione dall'insieme {oro, argento, bronzo} agli 8 corridori, quindi ci sono $8^{\underline{3}} = 336$ podi. I corridori possono attraversare il traguardo in $8! = 40\,320$ ordini, se non ci sono parità. Una fila di 5 bambini per una foto è una permutazione dei 5 bambini, quindi ci sono $5! = 120$ file.
:::

::: example ex:sel-distinct-letters (Parole con lettere diverse)
La parola MATHS ha 5 lettere diverse, quindi ha $5! = 120$ anagrammi, inclusa se stessa. Le parole di lunghezza 3 sulle 26 lettere con tre lettere diverse sono $26^{\underline{3}} = 15\,600$, il conteggio dell'@ex:cnt-plates senza le cifre.
:::

I numeri $n!$ crescono in fretta: $10! = 3\,628\,800$, e $20!$ è circa $2.4 \cdot 10^{18}$. Un programma che prova tutti gli ordini di 20 oggetti, a un miliardo di ordini al secondo, richiede circa 77 anni. Un conteggio ci dice in anticipo se una ricerca su tutti i casi è possibile.

::: pitfall pit:sel-repetition (Con o senza ripetizione)
«Parole di lunghezza $k$ su $n$ lettere» e «disposizioni di $k$ su $n$» sembrano simili ma sono cose diverse. Nelle prime le lettere ripetute sono ammesse, e il conteggio è $n^k$. Nelle seconde no, e il conteggio è $n^{\underline{k}}$. Per $n = 26$ e $k = 3$ i conteggi sono 17 576 e 15 600. Prima di moltiplicare, chiediti se un'opzione usata una volta possa essere usata di nuovo.
:::

## Elencare le permutazioni

L'ordine lessicografico confronta due parole come fa un dizionario: nella prima posizione in cui differiscono, la parola con la lettera minore viene prima. Le foglie della @fig:permutations-tree sono in quest'ordine. Per elencare tutte le permutazioni di $[n]$ in quest'ordine, parti da $12 \cdots n$ e passa da ogni permutazione alla successiva con la regola seguente.

::: algorithm alg:next-permutation (La permutazione successiva in ordine lessicografico)
In ingresso: una permutazione $a_1 a_2 \cdots a_n$.

1. Trova il più grande $i$ con $a_i < a_{i+1}$. Se non ce n'è nessuno, la permutazione è $n \cdots 21$, l'ultima: fermati.
2. Trova il più grande $j$ con $a_j > a_i$.
3. Scambia $a_i$ e $a_j$.
4. Inverti l'ordine di $a_{i+1}, \dots, a_n$.
:::

::: lean alg:next-permutation
:::

Per 2431 il passo 1 trova $i = 1$, poiché $2 < 4$ e la coda 431 decresce. Il passo 2 trova $a_3 = 3$, l'ultima voce maggiore di 2. Lo scambio dà 3421, e l'inversione della coda dà 3124. Nessuna permutazione si trova tra 2431 e 3124 in ordine lessicografico: le permutazioni che iniziano con 2 terminano in 2431, la più grande tra loro, e 3124 è la più piccola che inizia con 3.

Il ragionamento di questo esempio mostra che la regola è corretta per ogni permutazione. La coda $a_{i+1} \cdots a_n$ decresce, quindi è la disposizione più grande delle sue lettere, e l'inizio $a_1 \cdots a_i$ deve cambiare. Il cambiamento più piccolo mette alla posizione $i$ la lettera della coda subito maggiore, e poi dispone il resto in ordine crescente, la disposizione più piccola. Scambiare $a_i$ con $a_j$ mantiene la coda decrescente, quindi invertendola la rende crescente.

```go file=examples/D1/permutations/permutations.go region=next
n := len(a)
i := n - 2
for i >= 0 && a[i] >= a[i+1] { // find the last ascent a[i] < a[i+1]
    i--
}
if i < 0 {
    return false // a is decreasing: the last permutation
}
j := n - 1
for a[j] <= a[i] { // the rightmost entry larger than a[i]
    j--
}
a[i], a[j] = a[j], a[i]
for l, r := i+1, n-1; l < r; l, r = l+1, r-1 { // reverse the tail
    a[l], a[r] = a[r], a[l]
}
return true
```

I test di `examples/D1/permutations` verificano che l'elenco per ogni $n \le 7$ abbia $n!$ voci, tutte diverse e in ordine crescente. Lo stesso pacchetto contiene il metodo di Heap [@heap1963], che elenca le permutazioni in modo che ciascuna si ottenga dalla precedente con un singolo scambio di due voci. Elenca anche i sottoinsiemi di dimensione $k$ di $[n]$ in ordine lessicografico. [@knuth2011, Sezione 7.2.1.2] studia questi e molti altri metodi.

::: check chk:sel-arrangements
1. In quanti modi un club di 10 membri può scegliere un presidente e un segretario, che devono essere persone diverse?
2. Calcola $6^{\underline{3}}$ e $7!/4!$. Che cosa conta ciascuno?
3. Quale permutazione segue 1432 in ordine lessicografico?
:::
