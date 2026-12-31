---
title: Centro e dispersione
source: content/P2-statistics/01-descriptive-statistics/02-desc-summaries.md
source_hash: "285a70fa"
translator: agent
reviewed_by: ""
---

Un indice di posizione centrale è un numero che rappresenta tutti i dati. S22 ne ha dati due, la media e la mediana, e ha detto che la mediana resiste ai valori estremi e la media no. Questa sezione dice per che cosa è meglio ognuna, aggiunge un indice intermedio tra le due e fa lo stesso per la dispersione. Scrivi i dati ordinati come $x_{(1)} \le x_{(2)} \le \cdots \le x_{(n)}$; la Sezione 3 le studia come variabili aleatorie.

## La media e la mediana

La media dei dati è $\bar{x} = \frac1n \sum_{i=1}^n x_i$. La mediana dei dati è il valore centrale $x_{((n+1)/2)}$ quando $n$ è dispari, e la media $\frac12 (x_{(n/2)} + x_{(n/2+1)})$ dei due valori centrali quando $n$ è pari. Ognuna è il miglior centro per la propria misura di distanza.

::: proposition prop:desc-mean-minimizes (La media minimizza gli scarti quadratici)
Per tutti i numeri reali $x_1, \ldots, x_n$ e $c$,
$$ \sum_{i=1}^n (x_i - c)^2 = \sum_{i=1}^n (x_i - \bar{x})^2 + n (\bar{x} - c)^2 . $$
Quindi la somma degli scarti quadratici da $c$ è minima in $c = \bar{x}$, e solo lì.
:::

::: proof
Scrivi $x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$ ed espandi il quadrato. La somma dei termini misti è $2 (\bar{x} - c) \sum_i (x_i - \bar{x})$, e $\sum_i (x_i - \bar{x}) = n\bar{x} - n\bar{x} = 0$. L'ultimo termine $n (\bar{x} - c)^2$ è positivo tranne che per $c = \bar{x}$.
:::

::: lean prop:desc-mean-minimizes
:::

::: proposition prop:desc-median-minimizes (Una mediana minimizza gli scarti assoluti)
Sia $g(c) = \sum_{i=1}^n \lvert x_i - c \rvert$. Se $n$ è dispari, $g$ raggiunge il suo valore minimo solo nella mediana $x_{((n+1)/2)}$. Se $n$ è pari, $g$ raggiunge il suo valore minimo in ogni punto dell'intervallo $[x_{(n/2)}, x_{(n/2+1)}]$, e quindi anche nella mediana.
:::

::: proof
Ogni termine $\lvert x_i - c \rvert$ è una funzione continua di $c$ con pendenza $-1$ per $c < x_i$ e $+1$ per $c > x_i$. Quindi $g$ è continua e lineare a tratti. In un punto $c$ che non è un valore dei dati, la sua pendenza è $L(c) - R(c)$, dove $L(c)$ è il numero dei valori minori di $c$ e $R(c) = n - L(c)$ quello dei valori maggiori di $c$. La pendenza è negativa finché meno di $\frac{n}{2}$ valori sono minori di $c$, e positiva quando più di $\frac{n}{2}$ lo sono. Per $n$ dispari la pendenza cambia segno in $x_{((n+1)/2)}$, quindi $g$ decresce fino a questo punto e cresce dopo. Per $n$ pari la pendenza è 0 tra $x_{(n/2)}$ e $x_{(n/2+1)}$, quindi $g$ è costante lì. Decresce prima di questo intervallo e cresce dopo.
:::

::: lean prop:desc-median-minimizes
:::

La @fig:desc-mean-median mostra le due funzioni per i dati sul sonno. La somma dei quadrati è una parabola con vertice in $\bar{x} = 1.58$. La somma dei valori assoluti è una spezzata con valore minimo su $[1.3, 1.3]$, cioè l'unico punto 1.3, perché i due valori centrali sono uguali.

::: figure fig:desc-mean-median {fig=p2-desc-mean-median width=1}
I dati sul sonno. (a) La somma degli scarti quadratici $\sum_i (x_i - c)^2$, una parabola con valore minimo nella media $1.58$. (b) La somma degli scarti assoluti $\sum_i \lvert x_i - c \rvert$, una spezzata con un angolo in ogni valore dei dati e valore minimo nella mediana $1.3$.
:::

## La media troncata

La media usa tutti i valori con lo stesso peso, e la mediana usa solo uno o due valori centrali. Una media troncata elimina una quota fissa di valori a ogni estremo e prende la media dei restanti.

::: definition def:desc-trimmed-mean (Media troncata)
Sia $0 \le \alpha < \frac12$ e $g = \lfloor \alpha n \rfloor$. La **media troncata** dei dati al livello $\alpha$ è
$$ \bar{x}_\alpha = \frac{1}{n - 2g} \sum_{i = g + 1}^{n - g} x_{(i)} , $$
cioè la media dei valori che restano dopo aver eliminato i $g$ valori minori e i $g$ valori maggiori.
:::

::: lean def:desc-trimmed-mean
:::

Per $\alpha = 0$ la media troncata è la media. Quando $\alpha$ è vicino a $\frac12$, conserva solo uno o due valori centrali, quindi coincide con la mediana. I livelli $\alpha = 0.1$ e $\alpha = 0.2$ sono comuni. I giudici di tuffi e di pattinaggio artistico usano la stessa idea quando scartano il punteggio più alto e quello più basso. Il codice ordina i dati e somma la parte centrale:

```go file=examples/P2/describe/describe.go region=trimmed
g := int(math.Floor(alpha * float64(len(s)))) // removed at each end
sum := 0.0
for _, x := range s[g : len(s)-g] {
    sum += x
}
return sum / float64(len(s)-2*g)
```

Una sintesi resiste ai valori estremi quando alcuni valori molto lontani non riescono a spostarlo molto. Il nome usato in S22 è statistica resistente. Un modo di misurarlo è la quota minima di valori che bisogna cambiare per spostare la sintesi quanto si vuole. Per la media la quota è $\frac1n$: un valore portato a $10^9$ sposta la media di circa $\frac{10^9}{n}$. Per la media troncata al livello $\alpha$ è $\frac{g + 1}{n}$, cioè circa $\alpha$. Per la mediana è circa $\frac12$. La @fig:desc-trimmed porta la maggiore differenza nel sonno da 4.6 a 20 e segue le tre sintesi.

::: figure fig:desc-trimmed {fig=p2-desc-trimmed width=1}
I dati sul sonno con il valore massimo $x_{(10)}$ portato da 4.6 a 20. La media cresce lungo una retta di pendenza $\frac{1}{10}$, da 1.58 a 3.12. La media troncata con $\alpha = 0.1$ resta a 1.4, e la mediana resta a 1.3.
:::

## La varianza campionaria

La dispersione dei dati attorno alla media si misura con la media degli scarti quadratici. Per un campione ci sono due versioni, con divisore $n$ e con divisore $n - 1$.

::: definition def:desc-sample-variance (Varianza campionaria)
Siano $X_1, \ldots, X_n$ un campione con $n \ge 2$. La **varianza campionaria** è
$$ S_n^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X}_n)^2 , $$
e la sua radice quadrata $S_n$ è la deviazione standard campionaria. La stessa somma divisa per $n$ si scrive $\hat{\sigma}_n^2$, quindi $\hat{\sigma}_n^2 = \frac{n - 1}{n} S_n^2$.
:::

::: lean def:desc-sample-variance
:::

Sui dati, $s^2$ e $s$ sono i valori di $S_n^2$ e $S_n$; $s$ è la deviazione standard campionaria di S22. Il divisore $n - 1$ ha una ragione, e la proposizione seguente la dà.

::: proposition prop:desc-variance-identity (Identità della varianza)
Per tutti i numeri reali $x_1, \ldots, x_n$,
$$ \sum_{i=1}^n (x_i - \bar{x})^2 = \sum_{i=1}^n x_i^2 - n \bar{x}^2 . $$
Se $X_1, \ldots, X_n$ è un campione i.i.d. da una legge con varianza $\sigma^2 < \infty$, allora $\mathbb{E}[S_n^2] = \sigma^2$ e $\mathbb{E}[\hat{\sigma}_n^2] = \frac{n - 1}{n} \sigma^2$.
:::

::: proof
La prima affermazione è la @prop:desc-mean-minimizes con $c = 0$. Per la seconda, sia $\mu$ la media della legge e usa la @prop:desc-mean-minimizes con $c = \mu$:
$$ \sum_{i=1}^n (X_i - \mu)^2 = \sum_{i=1}^n (X_i - \overline{X}_n)^2 + n (\overline{X}_n - \mu)^2 . $$
Prendi i valori attesi. Il primo membro ha valore atteso $n \sigma^2$. Per il @thm:variance-of-sum la media $\overline{X}_n$ ha varianza $\frac{\sigma^2}{n}$, quindi l'ultimo termine ha valore atteso $\sigma^2$. Così la somma centrale ha valore atteso $(n - 1) \sigma^2$, e dividendo per $n - 1$ ottieni $\mathbb{E}[S_n^2] = \sigma^2$.
:::

::: lean prop:desc-variance-identity
:::

## Calcolare la varianza

L'identità $\sum (x_i - \bar{x})^2 = \sum x_i^2 - n\bar{x}^2$ suggerisce un programma che legge i dati una sola volta e somma i valori e i loro quadrati. È la formula di molte vecchie calcolatrici:

```go file=examples/P2/describe/describe.go region=onepass
for _, x := range xs {
    s += x
    s2 += x * x
}
mean = s / n
variance = (s2 - n*mean*mean) / (n - 1)
```

In aritmetica esatta è corretta. In virgola mobile può fallire. Prendi i quattro valori $10^9 + 4$, $10^9 + 7$, $10^9 + 13$ e $10^9 + 16$, con varianza campionaria $\frac{36 + 9 + 9 + 36}{3} = 30$. La somma dei quadrati è vicina a $4 \cdot 10^{18}$, e un float64 vicino a $4 \cdot 10^{18}$ ha un passo di 512. La differenza dei due numeri grandi non conserva nessuna cifra corretta, e il programma stampa $-170.67$, una varianza negativa.

Il metodo a due passaggi calcola prima $\bar{x}$ e poi $\sum (x_i - \bar{x})^2$. È accurato, ma legge i dati due volte e non può funzionare su un flusso di valori non memorizzato. B. P. Welford diede un aggiornamento che conserva la media e la somma degli scarti quadratici man mano che i valori arrivano [@welford1962].

::: algorithm alg:desc-welford (Metodo di Welford)
In ingresso: i valori $x_1, x_2, \ldots$ uno alla volta. In uscita: dopo $k$ valori, la loro media $m_k$ e $M_k = \sum_{i \le k} (x_i - m_k)^2$.

1. Parti con $k = 0$, $m_0 = 0$ e $M_0 = 0$.
2. Per ogni nuovo valore $x$, aumenta $k$ di 1 e poni $d = x - m_{k-1}$.
3. Poni $m_k = m_{k-1} + \frac{d}{k}$.
4. Poni $M_k = M_{k-1} + d \, (x - m_k)$.
5. La varianza campionaria dei primi $k$ valori è $\frac{M_k}{k - 1}$ per $k \ge 2$.
:::

```go file=examples/P2/describe/describe.go region=welford
w.n++
d := x - w.mean            // the distance to the old mean
w.mean += d / float64(w.n) // the new mean
w.m2 += d * (x - w.mean)   // old distance times new distance
```

Il metodo non forma mai un quadrato grande. Lavora con le distanze $d$ dalla media corrente, che hanno la grandezza della dispersione. Sui quattro valori vicini a $10^9$ restituisce 30. I test del pacchetto estraggono anche $10^5$ valori $10^9 + Z$ con $Z$ normale standard. Lì il metodo di Welford coincide con la varianza esatta a 6 cifre, mentre la formula a passaggio unico sbaglia per un fattore superiore a $10^4$.

## La deviazione assoluta mediana

La deviazione standard campionaria usa i quadrati, quindi un solo valore estremo può renderla grande quanto si vuole. L'[[interquartile-range|scarto interquartile]] $Q_3 - Q_1$ di S13 resiste a questi valori. Una seconda misura resistente usa la mediana due volte.

::: definition def:desc-mad (Deviazione assoluta mediana)
Sia $m$ la mediana dei dati $x_1, \ldots, x_n$. La **deviazione assoluta mediana** è la mediana delle distanze $\lvert x_1 - m \rvert, \ldots, \lvert x_n - m \rvert$. La scriviamo $\operatorname{MAD}$.
:::

::: lean def:desc-mad
:::

Per dati normali la MAD è più piccola della deviazione standard. Se $X$ è normale con media $\mu$ e deviazione standard $\sigma$, allora la mediana di $\lvert X - \mu \rvert$ è $\sigma \, \Phi^{-1}(\frac34) \approx 0.6745 \, \sigma$. Quindi $1.4826 \cdot \operatorname{MAD}$ stima $\sigma$ per dati normali, e il pacchetto ha questo fattore come costante `MADNormal`.

::: example ex:desc-sleep-summaries (Le sintesi dei dati sul sonno)
Le differenze ordinate sono 0.0, 0.8, 1.0, 1.2, 1.3, 1.3, 1.4, 1.8, 2.4, 4.6. La loro somma è 15.8, quindi $\bar{x} = 1.58$, e i due valori centrali danno la mediana $1.3$. Per la media troncata con $\alpha = 0.1$, $g = 1$: eliminiamo 0.0 e 4.6 e otteniamo $\frac{11.2}{8} = 1.4$.

Gli scarti quadratici da 1.58 danno 13.616, quindi $s^2 = \frac{13.616}{9} = 1.513$ e $s = 1.230$. Le distanze dalla mediana 1.3 sono, ordinate, 0, 0, 0.1, 0.1, 0.3, 0.5, 0.5, 1.1, 1.3, 3.3. La loro mediana è $\operatorname{MAD} = 0.4$, e $1.4826 \cdot 0.4 = 0.59$. I quartili di S13 sono $Q_1 = 1.0$ e $Q_3 = 1.8$, quindi lo scarto interquartile è 0.8.

Le misure resistenti della dispersione, 0.59 e $\frac{0.8}{1.349} = 0.59$, concordano tra loro e sono la metà di $s = 1.23$. Il valore 4.6 contribuisce 9.1 ai 13.616 della somma dei quadrati.
:::

Il fattore $1.349$ è $2 \, \Phi^{-1}(\frac34)$, lo scarto interquartile della legge normale standard.

::: pitfall pit:desc-two-mads (Due indici chiamati MAD)
S13 definisce la deviazione assoluta media, cioè la media delle distanze dalla media. Questa sezione definisce la deviazione assoluta mediana, cioè la mediana delle distanze dalla mediana. Tutte e due si chiamano MAD in alcuni libri e programmi. Per i dati sul sonno la prima vale 0.81 e la seconda 0.4. Di' sempre quale usi.
:::

::: check chk:desc-summaries
1. Trova la media, la mediana e la media troncata con $\alpha = 0.2$ dei dati 2, 3, 3, 4, 5, 6, 30.
2. Per gli stessi dati, trova $s^2$ e la MAD.
3. Dimostra che aggiungere lo stesso numero $b$ a ogni valore sposta la media, la mediana e la media troncata di $b$, e lascia invariati $s^2$ e la MAD.
:::
