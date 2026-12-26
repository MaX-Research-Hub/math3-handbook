---
title: Dimensioni degli attrattori
source: content/N10-dynamical-systems/10-chaos/07-chao-dimension.md
source_hash: "e1a94299"
translator: agent
reviewed_by: ""
---

L'attrattore di Hénon ha area $0$, eppure è più di una curva. Una dimensione compresa tra $1$ e $2$ lo descrive. L'idea è contare quanti quadretti di lato $\varepsilon$ servono per coprire l'insieme (in inglese *box counting*). Per un segmento ne servono circa $\varepsilon^{-1}$, per un quadrato circa $\varepsilon^{-2}$, e per un insieme di dimensione $D$ circa $\varepsilon^{-D}$.

::: definition def:chao-box-dimension (Dimensione di box-counting)
Sia $X \subseteq \mathbb{R}^d$ limitato e non vuoto, e sia $N(\varepsilon)$ il numero minimo di cubi di lato $\varepsilon$ che coprono $X$. Se il limite
$$ \dim_B X = \lim_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{\log (1/\varepsilon)} $$
esiste, si chiama **dimensione di box-counting** di $X$.
:::

Due osservazioni rendono la definizione utilizzabile. Prima osservazione: $N$ decresce al crescere di $\varepsilon$, quindi basta far variare $\varepsilon$ lungo una successione $r^k$ con $0 < r < 1$. Per $r^{k+1} < \varepsilon \le r^k$ il rapporto è compreso tra i suoi valori ai due estremi, a meno dei fattori $k/(k+1)$ e $(k+1)/k$. Seconda osservazione: un cubo di lato $\varepsilon$ incontra al più $2^d$ cubi della griglia $\varepsilon \mathbb{Z}^d$. Quindi il numero di cubi della griglia che incontrano $X$ è compreso tra $N(\varepsilon)$ e $2^d N(\varepsilon)$, e dà lo stesso limite.

::: proposition prop:chao-box-cantor (L'insieme di Cantor)
L'insieme di Cantor $C$ dei terzi centrali della @def:cpt-cantor-set ha $\dim_B C = \log 2 / \log 3 = 0.6309$.
:::

::: proof
L'insieme $C$ è contenuto nei $2^k$ intervalli di lunghezza $3^{-k}$ del $k$-esimo stadio della costruzione, quindi $N(3^{-k}) \le 2^k$. Due di questi intervalli sono separati da una lacuna di lunghezza almeno $3^{-k}$. Quindi un intervallo di lunghezza $3^{-k-1}$ ne incontra al più uno, e ognuno di questi contiene punti di $C$. Quindi $N(3^{-k-1}) \ge 2^k$, e
$$ \frac{k \log 2}{(k + 1) \log 3} \le \frac{\log N(3^{-k-1})}{\log 3^{k+1}} \le \frac{(k + 1) \log 2}{(k + 1) \log 3} . $$
Il primo e l'ultimo membro tendono a $\log 2 / \log 3$, e la prima osservazione conclude la dimostrazione.
:::

Per un insieme calcolato, al posto del limite c'è una retta di regressione, su un intervallo di scale.

::: algorithm alg:chao-box (Dimensione di box-counting di un insieme di punti)
1. In ingresso: un insieme finito $P$ di punti nel piano e lati $\varepsilon_1 > \cdots > \varepsilon_m$.
2. Per ogni $j$ poni $N_j \leftarrow$ il numero di coppie distinte $(\lfloor x/\varepsilon_j \rfloor, \lfloor y/\varepsilon_j \rfloor)$ per $(x, y) \in P$.
3. In uscita: la pendenza della retta dei minimi quadrati per i punti $(\log(1/\varepsilon_j), \log N_j)$.
:::

La funzione `BoxDimension` del pacchetto `chaos` segue l'algoritmo, con `BoxCount` per il passo 2.

```go file=examples/N10/chaos/chaos.go region=box
var sx, sy, sxx, sxy float64
for _, eps := range sizes {
    x := math.Log(1 / eps)
    y := math.Log(float64(BoxCount(pts, eps)))
    sx, sy, sxx, sxy = sx+x, sy+y, sxx+x*x, sxy+x*y
}
m := float64(len(sizes))
return (m*sxy - sx*sy) / (m*sxx - sx*sx)
```

La @fig:chao-box-counting mostra la regressione per i due insiemi. Per l'attrattore di Hénon, $10^6$ punti e i quadretti di lato da $2^{-3}$ a $2^{-10}$ danno i conteggi $63, 148, 349, 833, 1930, 4548, 10551, 25457$ e la pendenza $1.23$.

::: figure fig:chao-box-counting {fig=n10-chao-box-counting panels=1 width=0.8}
$\log N(\varepsilon)$ in funzione di $\log(1/\varepsilon)$. Retta in basso: l'insieme di Cantor, dagli estremi sinistri dei $2^{14}$ intervalli del suo $14$º stadio, con intervalli di lato $3^{-k}$ per $k = 1, \ldots, 8$. I conteggi sono $2^k$, su una retta di pendenza $0.6309$. Retta in alto: l'attrattore di Hénon, da $10^6$ punti, con quadretti di lato $2^{-k}$ per $k = 3, \ldots, 10$; la pendenza della regressione è $1.23$.
:::

::: pitfall pit:chao-box-range
Un insieme finito di punti ha dimensione di box-counting $0$. La regressione ha senso solo su un intervallo di scale in cui i quadretti sono grandi rispetto alla distanza tra i punti e piccole rispetto all'insieme. Con $10^6$ punti, i conteggi crescono dei fattori $2.1$ e $1.7$ dal lato $2^{-12}$ a $2^{-13}$ e poi a $2^{-14}$, non del fattore $2^{1.23} = 2.3$. L'orbita non ha ancora visitato molti dei quadretti che l'attrattore incontra, e la pendenza cala.
:::

Kaplan e Yorke proposero una dimensione calcolata dagli esponenti di Ljapunov [@kaplan1979]. Siano $\lambda_1 \ge \cdots \ge \lambda_d$, e sia $j$ il più grande indice tale che $\lambda_1 + \cdots + \lambda_j \ge 0$. Se $j = d$, allora $D_{KY} = d$. Altrimenti
$$ D_{KY} = j + \frac{\lambda_1 + \cdots + \lambda_j}{|\lambda_{j+1}|} . $$ {#eq:chao-kaplan-yorke}
Il ragionamento nel piano è il seguente. Un piccolo quadrato di lato $\varepsilon$ sull'attrattore diventa dopo $n$ passi una striscia sottile di lunghezza $e^{n\lambda_1} \varepsilon$ e larghezza $e^{n\lambda_2} \varepsilon$. L'attrattore è invariante, quindi il suo ricoprimento con $N(\varepsilon)$ quadrati diventa un ricoprimento con strisce, e poi con $N(\varepsilon) e^{n(\lambda_1 - \lambda_2)}$ quadrati di lato $e^{n\lambda_2} \varepsilon$. Se $N(\varepsilon) \approx \varepsilon^{-D}$, il confronto dei conteggi dà $D = 1 + \lambda_1/|\lambda_2|$. Per l'attrattore di Hénon $D_{KY} = 1 + 0.4195/1.6235 = 1.258$, vicino al valore trovato con i quadretti. Per l'attrattore di Lorenz $D_{KY} = 2 + 0.908/14.57 = 2.06$: l'attrattore è quasi una superficie. La funzione `KaplanYorke` calcola l'@eq:chao-kaplan-yorke.

Gli attrattori di N3 seguono lo stesso schema. Siano $f_1, \ldots, f_m$ un sistema di funzioni iterate con operatore di Hutchinson $H$ (@def:cmap-ifs). Per il @thm:cmap-hutchinson, $H$ è una contrazione dello spazio degli insiemi compatti non vuoti con la distanza di Hausdorff, e il suo attrattore $F$ attira ogni insieme compatto: $H^n(B) \to F$. Quindi $F$ è un punto fisso attrattivo dell'applicazione $H$, un livello sopra i punti. L'insieme di Cantor è l'attrattore per $f_1(x) = x/3$ e $f_2(x) = x/3 + \frac23$. Nello stesso modo, l'attrattore di $m$ similitudini di rapporto $r$ con immagini disgiunte ha dimensione di box-counting $\log m / \log(1/r)$.

::: check chk:chao-dimension
1. Calcola $\dim_B$ di un segmento, di un quadrato, e stima $N(\varepsilon)$ per l'insieme $\{ 0, 1, \frac12, \frac13, \ldots \}$ e $\varepsilon = 1/(k(k+1))$.
2. Calcola $D_{KY}$ per gli esponenti $(0.5, 0, -2)$ e per gli esponenti dell'applicazione del gatto.
3. Quale dimensione ha l'attrattore delle quattro applicazioni $f_i(x) = x/4 + i/4$, $i = 0, 1, 2, 3$, di $[0, 1]$?
:::
