---
title: La proprietà dell'intersezione finita e i prodotti
source: content/N3-real-analysis/04-compactness/06-cpt-products.md
source_hash: "b3328193"
translator: agent
reviewed_by: ""
---

Un ricoprimento aperto di uno spazio $K$ è una famiglia di insiemi aperti la cui unione è $K$. I loro complementari sono insiemi chiusi la cui intersezione è vuota. Quindi la compattezza, un enunciato sugli insiemi aperti e le unioni, si può riformulare con insiemi chiusi e intersezioni. La riformulazione dà la forma compatta degli intervalli incapsulati che il Capitolo 3 aveva promesso.

::: definition def:cpt-fip (Proprietà dell'intersezione finita)
Una famiglia $(F_i)_{i \in I}$ di insiemi ha la **proprietà dell'intersezione finita** quando ogni sottofamiglia finita ha intersezione non vuota: $F_{i_1} \cap \dots \cap F_{i_n} \ne \emptyset$ per ogni $i_1, \dots, i_n \in I$.
:::

::: lean def:cpt-fip
:::

Gli insiemi chiusi $[n, \infty)$ di $\mathbb{R}$, con $n \ge 1$, hanno la proprietà dell'intersezione finita, poiché un'intersezione finita di essi è l'insieme con il valore di $n$ più grande. La loro intersezione è vuota. In $(0, 1]$ gli insiemi chiusi $(0, 1/n]$ si comportano allo stesso modo. Entrambi gli spazi non sono compatti, e la proposizione seguente dice che questa è la ragione.

::: proposition prop:cpt-fip (Compattezza tramite insiemi chiusi)
Uno spazio metrico $K$ è compatto esattamente quando ogni famiglia di insiemi chiusi di $K$ con la proprietà dell'intersezione finita ha intersezione non vuota.
:::

::: proof
Sia $K$ compatto e sia $(F_i)$ una famiglia di insiemi chiusi di $K$ con la proprietà dell'intersezione finita. Supponiamo che $\bigcap_i F_i$ sia vuoto. Gli insiemi $U_i = K \setminus F_i$ sono aperti e la loro unione è $K \setminus \bigcap_i F_i = K$. Un sottoricoprimento finito $U_{i_1}, \dots, U_{i_n}$ dà $F_{i_1} \cap \dots \cap F_{i_n} = K \setminus (U_{i_1} \cup \dots \cup U_{i_n}) = \emptyset$. Ciò contraddice la proprietà dell'intersezione finita.

Viceversa, sia $(U_i)$ un ricoprimento aperto di $K$ privo di sottoricoprimenti finiti. Gli insiemi $F_i = K \setminus U_i$ sono chiusi. Un'intersezione finita $F_{i_1} \cap \dots \cap F_{i_n}$ è il complementare di $U_{i_1} \cup \dots \cup U_{i_n}$, che non è tutto $K$, quindi è non vuota. Ma $\bigcap_i F_i = K \setminus \bigcup_i U_i$ è vuoto. Quindi la condizione non vale.
:::

::: lean prop:cpt-fip
:::

Una successione incapsulata di insiemi non vuoti ha la proprietà dell'intersezione finita, poiché un'intersezione finita di essi è il più piccolo tra essi. Ciò dà la forma compatta degli intervalli incapsulati.

::: corollary cor:cpt-nested-compact (Insiemi compatti incapsulati)
Siano $K_1 \supseteq K_2 \supseteq K_3 \supseteq \cdots$ insiemi compatti non vuoti di uno spazio metrico $X$. Allora $\bigcap_n K_n$ è non vuoto e compatto.
:::

::: proof
Ogni $K_n$ è chiuso in $X$ per la @prop:cpt-closed-bounded, quindi è un insieme chiuso dello spazio compatto $K_1$. Gli insiemi sono incapsulati e non vuoti, quindi hanno la proprietà dell'intersezione finita. Per la @prop:cpt-fip, applicata allo spazio $K_1$, la loro intersezione è non vuota. L'intersezione è chiusa e contenuta in $K_1$, quindi è compatta per la @prop:cpt-closed-subset.
:::

::: lean cor:cpt-nested-compact
:::

Confrontiamo con il teorema dell'intersezione di Cantor (@thm:cmpl-cantor-intersection). Quel teorema richiede uno spazio completo e diametri che tendono a $0$, e dà esattamente un punto comune. Qui la compattezza degli insiemi sostituisce entrambe le condizioni, e l'intersezione può essere grande, come nella @fig:cpt-fip. Per intervalli chiusi e limitati $K_n = [a_n, b_n]$ il corollario dà la proprietà degli intervalli incapsulati di N1 (@prop:reals-nested-intervals) nella sua forma completa, senza una condizione sulle lunghezze.

::: figure fig:cpt-fip {fig=n3-cpt-fip width=1}
Insiemi compatti incapsulati $K_1 \supseteq K_2 \supseteq K_3 \supseteq \cdots$ nel piano, ciascuno un disco ellittico chiuso, di colore sempre più scuro al crescere di $n$. I loro diametri non tendono a $0$. L'intersezione, disegnata in colore, è un disco ellittico intero e non un singolo punto.
:::

## Prodotti di due spazi

Siano $X$ e $Y$ spazi metrici e diamo a $X \times Y$ una delle metriche prodotto $d_1$, $d_2$ o $d_\infty$ della @def:ms-product-metric. Per l'@eq:ms-product-comparison le tre metriche hanno le stesse successioni convergenti. Per $d_\infty$, la successione $(x_n, y_n)$ converge a $(x, y)$ esattamente quando $x_n \to x$ in $X$ e $y_n \to y$ in $Y$, poiché $d_\infty$ è la maggiore delle due distanze.

::: proposition prop:cpt-product-two (Prodotti di due spazi compatti)
Se $X$ e $Y$ sono spazi metrici compatti, allora $X \times Y$ è compatto per ciascuna delle tre metriche prodotto.
:::

::: proof
Mostriamo che $X \times Y$ è sequenzialmente compatto e usiamo il @thm:cpt-sequential-equivalence. Sia $(x_n, y_n)$ una successione in $X \times Y$. Poiché $X$ è sequenzialmente compatto, una sottosuccessione $(x_{n_k})$ converge in $X$. Poiché $Y$ è sequenzialmente compatto, la successione $(y_{n_k})$ ha una sottosuccessione $(y_{n_{k_j}})$ che converge in $Y$. La successione $(x_{n_{k_j}})$ è una sottosuccessione di una successione convergente, quindi converge ancora. Dunque $(x_{n_{k_j}}, y_{n_{k_j}})$ converge in $X \times Y$.
:::

::: lean prop:cpt-product-two
:::

Per induzione, un prodotto di un numero finito di spazi compatti è compatto. Ciò dà una terza dimostrazione del fatto che i cubi $[-R, R]^m$ di $\mathbb{R}^m$ sono compatti, come prodotti di $m$ intervalli compatti.

## Prodotti numerabili

Per un numero infinito di fattori, le metriche prodotto $d_1$, $d_2$ e $d_\infty$ possono assumere valori infiniti. Una somma con pesi che decrescono rapidamente evita questo problema.

::: theorem thm:cpt-countable-product (Prodotti numerabili di spazi compatti)
Per ogni $n \ge 1$ sia $(X_n, d_n)$ uno spazio metrico e sia $X$ l'insieme delle successioni $x = (x_1, x_2, \dots)$ con $x_n \in X_n$ per ogni $n$. Poniamo
$$ d(x, y) = \sum_{n=1}^{\infty} 2^{-n} \min\big(d_n(x_n, y_n), 1\big) . $$ {#eq:cpt-product-metric}

1. La funzione $d$ è una metrica su $X$. Una successione $(x^{(k)})$ di $X$ converge a $x$ rispetto a $d$ esattamente quando $x^{(k)}_n \to x_n$ in $X_n$ per ogni $n$.
2. Se ogni $X_n$ è compatto, allora $X$ è compatto.
:::

::: proof
*Punto 1.* I termini della serie sono al più $2^{-n}$, quindi la serie converge e $d(x, y) \le 1$. Ogni funzione $\min(d_n, 1)$ è una metrica su $X_n$ per l'@exr:ms-truncated-metric. Quindi i termini della serie sono simmetrici e soddisfano la disuguaglianza triangolare, e lo stesso vale per la somma. La somma è $0$ solo quando ogni termine è $0$, cioè quando $x = y$.

Se $d(x^{(k)}, x) \to 0$, allora $\min(d_n(x^{(k)}_n, x_n), 1) \le 2^n d(x^{(k)}, x) \to 0$, quindi $x^{(k)}_n \to x_n$ per ogni $n$. Viceversa, supponiamo che ogni termine converga e sia $\varepsilon > 0$. Scegliamo $N$ tale che $2^{-N} < \varepsilon/2$, così che i termini con $n > N$ diano somma minore di $\varepsilon/2$. Per ogni $n \le N$ esiste un $k_n$ con $d_n(x^{(k)}_n, x_n) < \varepsilon/2$ per $k \ge k_n$. Per $k \ge \max(k_1, \dots, k_N)$ i primi $N$ termini danno somma minore di $\tfrac{\varepsilon}{2} \sum_{n \le N} 2^{-n} < \varepsilon/2$. Quindi $d(x^{(k)}, x) < \varepsilon$.

*Punto 2.* Sia $(x^{(k)})$ una successione in $X$. Troviamo una sottosuccessione lungo la quale ogni coordinata converge. Poiché $X_1$ è sequenzialmente compatto, esiste un insieme infinito $N_1$ di indici lungo il quale le prime coordinate $x^{(k)}_1$ convergono. Poiché $X_2$ è sequenzialmente compatto, esiste un insieme infinito $N_2 \subseteq N_1$ lungo il quale anche le seconde coordinate convergono. Procedendo così, si ottengono insiemi infiniti $N_1 \supseteq N_2 \supseteq \cdots$, dove lungo $N_n$ le coordinate $1, \dots, n$ convergono.

Ora prendiamo la diagonale. Scegliamo $k_1 \in N_1$ e $k_{j+1} \in N_{j+1}$ con $k_{j+1} > k_j$. Per un $n$ fissato, gli indici $k_j$ con $j \ge n$ appartengono a $N_n$ e sono crescenti. Quindi la successione $(x^{(k_j)}_n)_{j \ge n}$ è una sottosuccessione della successione convergente delle $n$-esime coordinate lungo $N_n$, e converge. Per il punto 1, $(x^{(k_j)})$ converge in $X$. Quindi $X$ è sequenzialmente compatto, e compatto per il @thm:cpt-sequential-equivalence.
:::

La dimostrazione del punto 2 è il ragionamento diagonale di Cantor usato in un modo nuovo. In F1 costruiva una successione di cifre che differisce da ogni successione di un elenco (@thm:cantor-diagonal). Qui costruisce una sola sottosuccessione che va bene per tutte le coordinate insieme. La dimostrazione in dimensione finita della @prop:cpt-rm-sequential passava a una nuova sottosuccessione per ogni coordinata e si fermava dopo $m$ passi. La diagonale fa tutti gli infiniti passi con una sola successione.

::: example ex:cpt-products (Prodotti compatti)
1. L'insieme $\{0, 1\}^{\mathbb{N}}$ delle successioni infinite di 0 e 1, con $d(\sigma, \tau) = \sum_n 2^{-n} |\sigma_n - \tau_n|$, è compatto. Ciascun fattore $\{0, 1\}$ è finito, quindi compatto. Due successioni che concordano nei primi $n$ termini sono a distanza al più $2^{-n}$. La @sec:cpt-cantor-set trova una copia di questo spazio dentro $[0, 1]$.
2. L'insieme $[0, 1]^{\mathbb{N}}$ di tutte le successioni con termini in $[0, 1]$ è compatto rispetto alla metrica dell'@eq:cpt-product-metric. Non è contenuto in $\ell^2$, e in esso i versori $e^{(n)}$ convergono a $0$, poiché ogni coordinata converge.
3. Il cubo di Hilbert è il prodotto degli intervalli $[0, 1/n]$. Su di esso, la metrica dell'@eq:cpt-product-metric e la metrica $d_2$ di $\ell^2$ hanno le stesse successioni convergenti (@exr:cpt-hilbert-diagonal). Ciò dà una seconda dimostrazione della @prop:cpt-hilbert-cube.
:::

Il teorema di Tychonoff, in G1, dice che qualsiasi prodotto di spazi compatti è compatto, per un'opportuna nozione di insiemi aperti sul prodotto. Con una quantità non numerabile di fattori non esiste una metrica, e la dimostrazione richiede l'assioma di scelta al posto della diagonale.

::: check chk:cpt-products
1. Dimostra che gli insiemi chiusi $F_n = \{ x \in \ell^2 : d_2(x, 0) \le 1, \ x_1 = \dots = x_n = 0 \}$ sono incapsulati e non vuoti. Qual è la loro intersezione?
2. In $\ell^2$, sia $G_n = \{ e^{(k)} : k \ge n \}$. Dimostra che gli insiemi $G_n$ sono chiusi, limitati, incapsulati e non vuoti, e che la loro intersezione è vuota. Perché ciò non contraddice il @cor:cpt-nested-compact?
3. In $\{0, 1\}^{\mathbb{N}}$, qual è la distanza tra le successioni $0, 0, 0, \dots$ e $1, 1, 1, \dots$? Tra $\sigma$ e la successione che differisce da $\sigma$ solo nella posizione $n$?
:::
