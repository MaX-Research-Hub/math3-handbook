---
title: La dimensione di box-counting
source: content/N6-measure/13-hausdorff/06-haus-box.md
source_hash: "bb3af129"
translator: agent
reviewed_by: ""
---

La dimensione di Hausdorff prende l'estremo inferiore su tutti i ricoprimenti, quindi un computer non può ricavarla dai dati. Un conteggio più semplice, il **box-counting** o conteggio delle scatole, usa una sola griglia. Per $\delta > 0$, i cubi di griglia di lato $\delta$ in $\mathbb{R}^n$ sono gli insiemi $[k_1 \delta, (k_1 + 1)\delta) \times \dots \times [k_n \delta, (k_n + 1)\delta)$ con $k_1, \dots, k_n \in \mathbb{Z}$.

::: definition def:haus-box-dimension (Dimensione di box-counting)
Sia $E \subseteq \mathbb{R}^n$ non vuoto e limitato, e sia $N_\delta(E)$ il numero di cubi della griglia di lato $\delta$ che incontrano $E$. Le **dimensioni di box-counting inferiore e superiore** di $E$ sono
$$ \underline{\dim}_B E = \liminf_{\delta \to 0} \frac{\log N_\delta(E)}{\log(1/\delta)} , \qquad \overline{\dim}_B E = \limsup_{\delta \to 0} \frac{\log N_\delta(E)}{\log(1/\delta)} . $$
Se coincidono, il loro valore comune è la dimensione di box-counting $\dim_B E$.
:::

Quindi $N_\delta(E)$ cresce all'incirca come $\delta^{-\dim_B E}$. Basta prendere $\delta = \rho^k$ per un fissato $\rho \in (0, 1)$. Infatti, se $\delta' \le \delta$, un cubo di lato $\delta'$ incontra al più $2^n$ cubi di lato $\delta$, quindi $N_\delta(E) \le 2^n N_{\delta'}(E)$. Per $\rho^{k+1} \le \delta < \rho^k$ si ottiene $2^{-n} N_{\rho^k}(E) \le N_\delta(E) \le 2^n N_{\rho^{k+1}}(E)$. Poiché $\log(1/\delta)/\log(\rho^{-k}) \to 1$, i fattori $2^{\pm n}$ non alterano i limiti.

::: theorem thm:haus-box-compare (Dimensione di Hausdorff e dimensione di box-counting)
Per ogni $E \subseteq \mathbb{R}^n$ non vuoto e limitato,
$$ \dim_H E \le \underline{\dim}_B E \le \overline{\dim}_B E \le n . $$
:::

::: proof
I $N_\delta(E)$ cubi ricoprono $E$ e ciascuno ha diametro $\sqrt n \, \delta$. Quindi $\mathcal{H}^s_{\sqrt n \delta}(E) \le N_\delta(E) (\sqrt n \, \delta)^s$. Sia $s > t > \underline{\dim}_B E$. Esistono $\delta_k \to 0$ tali che $N_{\delta_k}(E) \le \delta_k^{-t}$, e allora $\mathcal{H}^s_{\sqrt n \delta_k}(E) \le n^{s/2} \delta_k^{s - t} \to 0$. Dunque $\mathcal{H}^s(E) = 0$ e $\dim_H E \le s$. Per la disuguaglianza finale, se $E$ è contenuto in un cubo di lato $R$, allora $N_\delta(E) \le (R/\delta + 2)^n$.
:::

La prima disuguaglianza può essere stretta. Ogni intervallo della griglia che incontra $[0, 1]$ contiene un numero razionale di $[0, 1]$, quindi $N_\delta(\mathbb{Q} \cap [0, 1]) = N_\delta([0, 1]) \ge 1/\delta$. L'insieme $\mathbb{Q} \cap [0, 1]$ ha dimensione di box-counting $1$, ma dimensione di Hausdorff $0$, poiché è numerabile. Quindi la dimensione di box-counting non è stabile per unioni numerabili: $\mathbb{Q} \cap [0, 1]$ è un'unione numerabile di punti, ciascuno di dimensione di box-counting $0$.

Per gli insiemi autosimili le due dimensioni coincidono. Sia $F$ l'attrattore di $q$ similitudini di rapporto $r$. La dimostrazione del @thm:haus-self-similar ricopre $F$ con $q^k$ insiemi di diametro $\delta = r^k \operatorname{diam} F$, e un insieme di diametro al più $\delta$ incontra al più $2^n$ cubi della griglia di lato $\delta$. Quindi $N_\delta(F) \le 2^n q^k$, e $\overline{\dim}_B F \le \log q/\log(1/r) = s$. Con la condizione dell'insieme aperto, il @thm:haus-self-similar e il @thm:haus-box-compare danno $\dim_H F = \dim_B F = s$. Lo stesso vale per rapporti disuguali [@falconer2014, Capitolo 9].

## Il conteggio delle scatole a partire dai punti

Il gioco del caos (@alg:cmap-chaos-game) produce molti punti di un attrattore. Contiamo i quadrati della griglia che contengono un punto, per diversi valori di $\delta$, e adattiamo una retta a $\log N_\delta$ in funzione di $\log(1/\delta)$.

::: algorithm alg:haus-box-count (Dimensione di box-counting a partire dai punti)
1. dati i punti $(x_1, y_1), \dots, (x_N, y_N)$ del gioco del caos, una base $\beta > 1$ e un elenco di livelli $k$
2. per ogni livello $k$
3. | poni $\delta = \beta^{-k}$ e sia $N_\delta$ il numero di coppie distinte $(\lfloor x_i/\delta \rfloor, \lfloor y_i/\delta \rfloor)$
4. restituisci la pendenza della retta dei minimi quadrati per i punti $(\log(1/\delta), \log N_\delta)$
:::

```go file=examples/N6/hausdorff/hausdorff.go region=count
seen := make(map[[2]int64]bool)
for _, p := range pts {
    i := int64(math.Floor(p.X / delta))
    j := int64(math.Floor(p.Y / delta))
    seen[[2]int64{i, j}] = true
}
return len(seen)
```

Un insieme di $P$ punti soddisfa $N_\delta \le P$, quindi i livelli devono fermarsi finché ogni scatola dell'attrattore contiene ancora molti punti. I test Go usano da $2 \times 10^5$ a $10^6$ punti. Trovano le pendenze $0.6309$ per l'insieme di Cantor ($\delta = 3^{-k}$, $k = 2, \dots, 7$) e $1.6091$ per il triangolo di Sierpiński ($\delta = 2^{-k}$, $k = 3, \dots, 8$). La pendenza è $1.2956$ per la curva di Koch e $1.8928$ per il tappeto di Sierpiński dell'@exr:haus-carpet. Ciascuna dista meno di $0.05$ dalla dimensione di similitudine. La @fig:haus-box-loglog mostra le rette trovate.

::: figure fig:haus-box-loglog {fig=n6-haus-box-loglog width=0.8}
$\log N_\delta$ in funzione di $\log(1/\delta)$ per $2 \times 10^5$ punti del gioco del caos, con $\delta = 3^{-k}$ per l'insieme di Cantor e la curva di Koch e $\delta = 2^{-k}$ per il triangolo di Sierpiński. Questa esecuzione usa un generatore casuale diverso da quello dei test Go. Le rette escludono i primi livelli e usano $k \ge 2$ per l'insieme di Cantor e la curva di Koch e $k \ge 3$ per il triangolo di Sierpiński. Le pendenze trovate sono $0.63$, $1.29$ e $1.60$, contro le dimensioni $0.6309$, $1.2619$ e $1.5850$.
:::

La @fig:haus-dimensions raccoglie le dimensioni del capitolo.

::: figure fig:haus-dimensions {fig=n6-haus-dimensions width=0.8}
Le dimensioni di Hausdorff degli insiemi del capitolo (barre, oppure un punto pieno a $0$ per i tre insiemi numerabili). I cerchietti indicano la dimensione di box-counting dove differisce: $\{1/n : n \ge 1\}$ ha dimensione di box-counting $\frac12$ (@exr:haus-one-over-n) e $\mathbb{Q} \cap [0, 1]$ ha $1$.
:::

::: check chk:haus-box
1. Calcola $N_{1/4}$ del segmento $[0, 1] \times \{0\}$ in $\mathbb{R}^2$.
2. Qual è la dimensione di box-counting di un insieme finito?
3. Perché il gioco del caos non si può usare per $\delta$ troppo piccoli?
:::
