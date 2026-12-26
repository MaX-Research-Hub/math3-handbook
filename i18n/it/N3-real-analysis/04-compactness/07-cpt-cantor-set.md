---
title: L'insieme di Cantor
source: content/N3-real-analysis/04-compactness/07-cpt-cantor-set.md
source_hash: "c875869a"
translator: agent
reviewed_by: ""
---

Rimuovi il terzo aperto centrale $(\tfrac13, \tfrac23)$ da $[0, 1]$. Da ciascuno dei due intervalli chiusi che restano, rimuovi di nuovo il terzo aperto centrale, e continua all'infinito. Ciò che resta è un insieme compatto con proprietà sorprendenti. Non ha lunghezza, non contiene alcun intervallo, eppure ha tanti punti quanti ne ha $[0, 1]$. L'hai già incontrato nel Capitolo 2 (@exr:mtop-cantor-set). Questa sezione ne dimostra le proprietà con gli strumenti di questo capitolo.

Sia $C_0 = [0, 1]$, e per $n \ge 0$ sia
$$ C_{n+1} = \tfrac13 C_n \cup \big(\tfrac23 + \tfrac13 C_n\big) , $$ {#eq:cpt-cantor-step}
dove $\tfrac13 C_n$ è l'insieme dei numeri $x/3$ con $x \in C_n$, e $\tfrac23 + \tfrac13 C_n$ è l'insieme dei numeri $\tfrac23 + x/3$. La prima copia sta in $[0, \tfrac13]$ e la seconda in $[\tfrac23, 1]$. Quindi $C_1 = [0, \tfrac13] \cup [\tfrac23, 1]$, e $C_2$ è formato da quattro intervalli di lunghezza $\tfrac19$ (@fig:cpt-cantor-steps). Il passo dell'@eq:cpt-cantor-step rimuove il terzo aperto centrale di ogni intervallo di $C_n$, quindi coincide con la descrizione qui sopra.

::: definition def:cpt-cantor-set (Insieme di Cantor)
L'**insieme di Cantor** è l'insieme $C = \bigcap_{n \ge 0} C_n$.
:::

::: lean def:cpt-cantor-set
:::

::: figure fig:cpt-cantor-steps {fig=n3-cpt-cantor-steps width=0.8}
I primi cinque stadi $C_0, \dots, C_4$ dell'insieme di Cantor. Ogni stadio conserva i due terzi esterni di ogni intervallo dello stadio precedente. Lo stadio $C_n$ è formato da $2^n$ intervalli chiusi di lunghezza $3^{-n}$, e l'insieme di Cantor è ciò che tutti gli stadi hanno in comune.
:::

Gli estremi degli intervalli non vengono mai rimossi, quindi $0$, $1$, $\tfrac13$, $\tfrac23$, $\tfrac19$, $\tfrac29$ e gli altri estremi appartengono a $C$. L'insieme contiene anche molti altri punti. Per vederli, scriviamo i numeri in base 3.

## Cifre ternarie

Ogni $x \in [0, 1]$ si può scrivere come
$$ x = \sum_{k \ge 1} a_k 3^{-k} = 0.a_1 a_2 a_3 \dots_3 , \qquad a_k \in \{0, 1, 2\} , $$
con il metodo delle cifre decimali con 3 al posto di 10. Alcuni numeri hanno due forme di questo tipo, come $\tfrac13 = 0.1000\dots_3 = 0.0222\dots_3$. Per una parola finita $w = a_1 \dots a_n$ di cifre 0 e 2, sia $s_w = \sum_{k=1}^n a_k 3^{-k}$ e
$$ I_w = [s_w, \, s_w + 3^{-n}] . $$
Per la parola vuota, $I_w = [0, 1]$. L'intervallo $I_{w0}$ è il terzo sinistro di $I_w$ e $I_{w2}$ è il suo terzo destro.

::: proposition prop:cpt-cantor-digits (L'insieme di Cantor tramite le cifre)
1. Per ogni $n$, l'insieme $C_n$ è l'unione dei $2^n$ intervalli $I_w$ con $w$ parola di lunghezza $n$ nelle cifre 0 e 2, e questi intervalli sono disgiunti.
2. Un numero $x$ appartiene a $C$ esattamente quando $x = \sum_k a_k 3^{-k}$ con ogni $a_k \in \{0, 2\}$. Per $x \in C$ questa successione di cifre è unica.
:::

::: proof
Per il punto 1 procediamo per induzione su $n$. Per $n = 0$, $C_0 = [0, 1] = I_w$ per la parola vuota. Se l'affermazione vale per $n$, allora $\tfrac13 I_w = I_{0w}$ e $\tfrac23 + \tfrac13 I_w = I_{2w}$, poiché dividere per 3 sposta ogni cifra di una posizione verso destra. Per l'@eq:cpt-cantor-step, $C_{n+1}$ è l'unione degli intervalli $I_{w'}$ per le parole $w'$ di lunghezza $n + 1$. Siano $w \ne w'$ due parole di lunghezza $n$ che differiscono per la prima volta alla posizione $j$, con $a_j = 0$ in $w$ e $a_j = 2$ in $w'$. Allora
$$ s_{w'} - s_w \ge 2 \cdot 3^{-j} - \sum_{k = j+1}^{n} 2 \cdot 3^{-k} = 3^{-j} + 3^{-n} > 3^{-n} , $$
quindi gli intervalli $I_w$ e $I_{w'}$ non si intersecano.

Per il punto 2, sia $x = \sum_k a_k 3^{-k}$ con ogni $a_k \in \{0, 2\}$. Per ogni $n$, la coda $\sum_{k > n} a_k 3^{-k}$ sta tra $0$ e $3^{-n}$, quindi $x$ appartiene a $I_{a_1 \dots a_n} \subseteq C_n$. Dunque $x \in C$. Viceversa, sia $x \in C$. Per ogni $n$, $x$ appartiene a esattamente un intervallo $I_{w_n}$ di $C_n$, con $w_n$ di lunghezza $n$, per il punto 1. L'intervallo $I_{w_{n+1}}$ sta nell'intervallo di $C_n$ indicato dalle prime $n$ lettere di $w_{n+1}$, quindi quella parola è $w_n$. Così le parole $w_n$ si estendono l'una nell'altra, e sono le prime $n$ lettere di una successione $(a_k)$. Poiché $x$ e $s_{w_n}$ appartengono entrambi a $I_{w_n}$, si ha $|x - s_{w_n}| \le 3^{-n}$, e quindi $x = \sum_k a_k 3^{-k}$. Due successioni diverse di cifre 0 e 2 differiscono per la prima volta a qualche posizione $j$, e allora indicano due intervalli disgiunti di $C_j$. Quindi danno numeri diversi.
:::

::: lean prop:cpt-cantor-digits
:::

Perciò i punti di $C$ sono i numeri le cui cifre ternarie evitano la cifra $1$, dove per un estremo come $\tfrac13$ si prende la forma $0.0222\dots_3$. Per esempio $\tfrac{1}{10} = 0.\overline{0022}_3$, con il blocco $0022$ ripetuto, quindi $\tfrac{1}{10} \in C$. Il numero $\tfrac12 = 0.111\dots_3$ ha solo questa forma e non appartiene a $C$, poiché si trova nel primo terzo centrale. La @fig:cpt-cantor-tree mostra le cifre come un albero: ogni punto di $C$ è un cammino infinito a partire dalla radice.

::: figure fig:cpt-cantor-tree {fig=n3-cpt-cantor-tree width=0.55}
Gli intervalli dei primi stadi dell'insieme di Cantor come albero. Ogni intervallo $I_w$ ha due figli, il suo terzo sinistro $I_{w0}$ e il suo terzo destro $I_{w2}$, e gli archi portano la nuova cifra. Un punto dell'insieme di Cantor è un cammino che scende nell'albero senza fine, e le sue cifre sono le etichette sul cammino.
:::

Il punto 2 dà una biiezione $\varphi$ dall'insieme $\{0, 1\}^{\mathbb{N}}$ delle successioni di 0 e 1 su $C$:
$$ \varphi(\sigma) = \sum_{k \ge 1} 2 \sigma_k 3^{-k} . $$ {#eq:cpt-cantor-map}
Se $\sigma$ e $\tau$ concordano nei primi $n$ termini, allora $\varphi(\sigma)$ e $\varphi(\tau)$ appartengono allo stesso intervallo di $C_n$, e $|\varphi(\sigma) - \varphi(\tau)| \le 3^{-n}$. Se differiscono per la prima volta alla posizione $n$, i due punti appartengono ai due terzi $I_{w0}$ e $I_{w2}$ di un intervallo, e sono a distanza almeno $3^{-n}$. Quindi una successione di punti di $C$ converge esattamente quando le successioni delle loro cifre concordano su parole iniziali sempre più lunghe. Questa è la convergenza nello spazio compatto $\{0, 1\}^{\mathbb{N}}$ dell'@ex:cpt-products.

## Le proprietà dell'insieme di Cantor

::: theorem thm:cpt-cantor-set (L'insieme di Cantor)
L'insieme di Cantor $C$ è compatto, non ha punti isolati, non contiene alcun intervallo di lunghezza positiva, ed è non numerabile.
:::

::: proof
Ogni $C_n$ è un'unione finita di intervalli chiusi, quindi è chiuso. L'intersezione $C$ è chiusa, e sta in $[0, 1]$, quindi è compatto per il @thm:cpt-heine-borel.

Sia $J$ un intervallo di lunghezza positiva contenuto in $C$. Per ogni $n$, $J$ sta in $C_n$. Non può intersecare due intervalli di $C_n$, perché allora conterrebbe il vuoto tra loro, che non appartiene a $C_n$. Quindi $J$ sta in un solo intervallo di $C_n$, e la sua lunghezza è al più $3^{-n}$. Questo vale per ogni $n$, il che contraddice la lunghezza positiva di $J$.

Sia $x \in C$, con cifre $a_k \in \{0, 2\}$. Per ogni $k$, sia $x_k$ il numero con le stesse cifre tranne in posizione $k$, dove $0$ e $2$ vengono scambiati. Allora $x_k \in C$ per la @prop:cpt-cantor-digits, $x_k \ne x$ e $|x_k - x| = 2 \cdot 3^{-k}$. Quindi ogni palla centrata in $x$ contiene punti di $C$ diversi da $x$, e $x$ non è un punto isolato di $C$.

L'insieme $C$ è chiuso nello spazio completo $\mathbb{R}$, quindi è completo per il @thm:cmpl-closed-subspace. È non vuoto e non ha punti isolati. Per il ragionamento della @sec:cmpl-nested, nessuna successione elenca tutti i punti di $C$. Quindi $C$ è non numerabile.
:::

Un insieme chiuso senza punti isolati è detto [insieme perfetto]{.idx}, quindi l'insieme di Cantor è un insieme compatto perfetto. Poiché non contiene alcun intervallo, il suo interno è vuoto (@def:mtop-interior). L'@exr:cpt-cantor-uncountable dà una seconda dimostrazione che $C$ è non numerabile, tramite le cifre e il ragionamento diagonale.

L'insieme $C$ è piccolo in un senso e grande in un altro. I $2^n$ intervalli di $C_n$ hanno lunghezza totale $(2/3)^n$, che tende a $0$. Quindi $C$ è contenuto in unioni finite di intervalli di lunghezza totale piccola quanto si vuole, e il Capitolo 13 dice che $C$ ha misura nulla. D'altra parte, l'applicazione che manda $\sum_k a_k 3^{-k}$, con cifre $a_k \in \{0, 2\}$, in $\sum_k (a_k / 2) 2^{-k}$ porta $C$ su tutto $[0, 1]$, poiché ogni numero di $[0, 1]$ ha una forma binaria. Quindi $C$ ha almeno tanti punti quanti ne ha $[0, 1]$. Il Capitolo 12 estende questa applicazione a una funzione continua crescente su $[0, 1]$, la funzione di Cantor.

## Contare le scatole

Quanto è grande $C$ a una scala fine? Sia $N(s)$ il minor numero di intervalli di lunghezza $s$ che coprono $C$. I $2^n$ intervalli di $C_n$ danno $N(3^{-n}) \le 2^n$. I vuoti tra gli intervalli di $C_n$ hanno lunghezza almeno $3^{-n}$, quindi un intervallo di lunghezza $3^{-n}$ interseca al più due di essi. Ogni intervallo di $C_n$ contiene punti di $C$, quindi un ricoprimento di $C$ con intervalli di lunghezza $3^{-n}$ richiede almeno $2^{n-1}$ intervalli. Quindi
$$ 2^{n-1} \le N(3^{-n}) \le 2^n , \qquad \frac{\log N(3^{-n})}{\log 3^n} \to \frac{\log 2}{\log 3} \approx 0.6309 . $$ {#eq:cpt-cantor-boxes}
Per un intervallo lo stesso rapporto tende a $1$, e per un quadrato nel piano, coperto da quadrati di lato $s$, tende a $2$. Il limite del rapporto $\log N(s) / \log(1/s)$ per $s \to 0$ è la dimensione di conteggio (box-counting) di un insieme, e l'@exr:cpt-box-dimension dimostra che è $\log 2 / \log 3$ per $C$. L'insieme di Cantor ha una dimensione tra quella di un punto e quella di una retta.

Il pacchetto Go stima la dimensione dai dati. Prende i $2^{14}$ estremi sinistri degli intervalli di $C_{14}$, e per $n = 4, \dots, 20$ conta le scatole $[j s, (j + 1) s)$ di lato $s = 2^{-n}$ che ne contengono uno. Il conteggio è una riga per punto:

```go file=examples/N3/cover/cover.go region=boxes
seen[int64(math.Floor(x/s))] = true
```

I conteggi crescono da $10$ scatole di lato $\tfrac{1}{16}$ a $11281$ scatole di lato $2^{-20}$. Una retta dei minimi quadrati per i punti $(n \log 2, \log N_n)$ ha pendenza $0.6295$, vicina a $\log 2 / \log 3$. Le scatole di lato $2^{-n}$ non combaciano con i terzi della costruzione, quindi i conteggi non sono potenze esatte di 2, ma la pendenza trova comunque la dimensione.

## Ogni spazio metrico compatto deriva dall'insieme di Cantor

Lo spazio $\{0, 1\}^{\mathbb{N}}$, e quindi l'insieme di Cantor, ha un ruolo universale tra gli spazi metrici compatti. Un teorema di Alexandroff e Hausdorff dice che ogni spazio metrico compatto non vuoto $K$ è l'immagine di $C$ tramite un'applicazione continua da $C$ su $K$ [@kechris1995]. L'intervallo $[0, 1]$ è un esempio, tramite l'applicazione con le cifre binarie vista sopra. Il Capitolo 5 studia le applicazioni continue tra spazi metrici, e l'@exr:cpt-cantor-image traccia la dimostrazione.

::: check chk:cpt-cantor-set
1. Quali tra i numeri $\tfrac14$, $\tfrac{3}{10}$, $\tfrac{5}{9}$ e $\tfrac{7}{9}$ appartengono a $C$?
2. Dimostra che $C$ è simmetrico: $x \in C$ esattamente quando $1 - x \in C$.
3. Quanti intervalli ha $C_{10}$, e qual è la loro lunghezza totale?
:::
