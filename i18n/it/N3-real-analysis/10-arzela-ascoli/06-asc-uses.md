---
title: Altre applicazioni
source: content/N3-real-analysis/10-arzela-ascoli/06-asc-uses.md
source_hash: "3d5974bc"
translator: agent
reviewed_by: ""
---

Questa sezione applica il teorema di Arzelà-Ascoli in altri tre contesti.

## Insiemi compatti di spazi di successioni

Uno spazio di successioni può essere uno spazio di funzioni continue su un compatto. Sia
$$ K = \{ 0 \} \cup \{ 1/n : n \ge 1 \} , $$
un sottoinsieme compatto di $\mathbb{R}$. A una successione $x \in c_0$ associa la funzione $f_x$ su $K$ definita da $f_x(1/n) = x_n$ e $f_x(0) = 0$. La funzione $f_x$ è continua nei punti isolati $1/n$ ed è continua in $0$ perché $x_n \to 0$. Viceversa, ogni $f \in C(K)$ con $f(0) = 0$ proviene dalla successione $x_n = f(1/n)$ in $c_0$. L'applicazione $x \mapsto f_x$ è lineare e conserva la norma del sup. Quindi identifica $c_0$ con il sottospazio $\{ f \in C(K) : f(0) = 0 \}$, che è chiuso in $C(K)$.

::: proposition prop:asc-c0-compact (Insiemi compatti di $c_0$)
Un insieme $A \subseteq c_0$ è relativamente compatto esattamente quando è limitato e ha code uniformemente piccole: per ogni $\varepsilon > 0$ esiste un $N$ tale che $|x_n| < \varepsilon$ per ogni $n > N$ e per ogni $x \in A$.
:::

::: proof
Il sottospazio di $C(K)$ che corrisponde a $c_0$ è chiuso, quindi un insieme di $c_0$ è relativamente compatto in $c_0$ esattamente quando la sua immagine è relativamente compatta in $C(K)$. Per il @thm:asc-arzela-ascoli ciò vale esattamente quando l'immagine è limitata ed equicontinua. Un punto $1/n$ ha un intorno in $K$ che non contiene altri punti di $K$, quindi ogni famiglia è equicontinua in $1/n$. Nel punto $0$, l'equicontinuità richiede che per ogni $\varepsilon > 0$ esista un $\delta > 0$ tale che $|f_x(t)| < \varepsilon$ per ogni $x \in A$ e per ogni $t \in K$ con $t < \delta$. Con $N \ge 1/\delta$, ciò significa che $|x_n| < \varepsilon$ per ogni $n > N$ e per ogni $x \in A$.
:::

Sia $c_n \ge 0$ con $c_n \to 0$. L'insieme degli $x \in c_0$ con $|x_n| \le c_n$ per ogni $n$ è chiuso, limitato da $\max c_n$, e le sue code sono al più $\sup_{n > N} c_n$. È quindi compatto. In $\ell^2$ lo stesso insieme è compatto solo quando $\sum c_n^2$ converge (@exr:cpt-l2-tails). I versori $e_k$ di $c_0$ formano un insieme limitato le cui code non sono piccole, poiché $e_k$ ha il termine $1$ al posto $k$. Ciò è coerente con il @cor:nsp-compact-ball.

In $\ell^p$ con $1 \le p < \infty$ lo stesso criterio vale con le code misurate da $\sum_{n > N} |x_n|^p$. Un insieme $A \subseteq \ell^p$ è relativamente compatto esattamente quando è limitato e per ogni $\varepsilon > 0$ esiste un $N$ tale che $\sum_{n > N} |x_n|^p < \varepsilon^p$ per ogni $x \in A$. La dimostrazione, con la totale limitatezza, è nell'@exr:asc-lp-compact. Lo spazio $\ell^p$ non è uno spazio $C(K)$, quindi questo criterio non segue dal teorema di Arzelà-Ascoli.

## Una curva di minima lunghezza

Sia $\gamma \colon [0, 1] \to \mathbb{R}^n$ continua. La sua [lunghezza]{.idx} è
$$ \ell(\gamma) = \sup \Big\{ \sum_{i = 1}^{m} |\gamma(t_i) - \gamma(t_{i-1})| : 0 = t_0 < t_1 < \dots < t_m = 1 \Big\} , $$ {#eq:asc-length}
con valori in $[0, \infty]$. Una curva con $|\gamma(s) - \gamma(t)| \le L |s - t|$ ha $\ell(\gamma) \le L$, poiché ogni somma è al più $L \sum (t_i - t_{i-1})$. La lunghezza non è continua rispetto alla convergenza uniforme. La scala da $(0, 0)$ a $(1, 1)$ con $m$ gradini di lato $1/m$ ha lunghezza $2$, e le scale convergono uniformemente alla diagonale di lunghezza $\sqrt2$ per $m \to \infty$. La lunghezza può diminuire in un limite uniforme, ma non può crescere.

::: lemma lem:asc-length-lsc (La lunghezza è semicontinua inferiore)
Siano $\gamma_j$ e $\gamma$ curve continue $[0, 1] \to \mathbb{R}^n$ con $\gamma_j \to \gamma$ uniformemente. Allora $\ell(\gamma) \le \liminf_j \ell(\gamma_j)$.
:::

::: proof
Fissiamo una partizione $0 = t_0 < \dots < t_m = 1$. Ogni somma nell'@eq:asc-length dipende con continuità dagli $m + 1$ punti $\gamma(t_i)$, quindi
$$ \sum_{i = 1}^m |\gamma(t_i) - \gamma(t_{i-1})| = \lim_{j \to \infty} \sum_{i = 1}^m |\gamma_j(t_i) - \gamma_j(t_{i-1})| \le \liminf_{j \to \infty} \ell(\gamma_j) . $$
L'estremo superiore su tutte le partizioni dà la tesi.
:::

::: theorem thm:asc-shortest-curve (Una curva di minima lunghezza)
Sia $K \subseteq \mathbb{R}^n$ un compatto, siano $p, q \in K$ e $L > 0$. Sia $\Gamma$ l'insieme delle curve $\gamma \colon [0, 1] \to K$ con $\gamma(0) = p$, $\gamma(1) = q$ e $|\gamma(s) - \gamma(t)| \le L |s - t|$ per ogni $s, t$. Se $\Gamma$ non è vuoto, allora qualche curva in $\Gamma$ ha la minima lunghezza tra tutte le curve in $\Gamma$.
:::

::: proof
Consideriamo $\Gamma$ come sottoinsieme di $C([0, 1], \mathbb{R}^n)$ con la norma del sup. È limitato, poiché tutti i valori appartengono all'insieme limitato $K$. È equicontinuo, con $\delta = \varepsilon/L$ per tutte le sue curve. È chiuso: un limite uniforme $\gamma$ di curve in $\Gamma$ ha valori nell'insieme chiuso $K$, ha gli stessi estremi e soddisfa la condizione di Lipschitz, poiché $|\gamma_j(s) - \gamma_j(t)| \le L|s - t|$ passa al limite. Per il @thm:asc-arzela-ascoli con valori in $\mathbb{R}^n$, l'insieme $\Gamma$ è compatto.

Sia $\lambda = \inf_{\gamma \in \Gamma} \ell(\gamma)$, un numero in $[0, L]$. Scegliamo $\gamma_j \in \Gamma$ con $\ell(\gamma_j) \to \lambda$. Una sottosuccessione converge uniformemente a qualche $\gamma \in \Gamma$, e il @lem:asc-length-lsc dà $\ell(\gamma) \le \lambda$. Quindi $\ell(\gamma) = \lambda$.
:::

La costante $L$ non restringe molto la risposta. Una curva di lunghezza finita $\ell$ si può ripercorrere a velocità costante, con il parametro proporzionale alla lunghezza dell'arco. Questo dà una curva con la stessa immagine e costante di Lipschitz $\ell$, un fatto che qui non dimostriamo. Sia $L$ almeno la lunghezza di una curva da $p$ a $q$ in $K$. Allora il teorema trova una curva di minima lunghezza tra tutte le curve di lunghezza finita da $p$ a $q$ in $K$.

::: example ex:asc-shortest-curve (Attorno a un ostacolo)
Sia $K$ il quadrato $[-1, 1]^2$ privato del disco aperto di raggio $\tfrac12$ centrato nell'origine, e siano $p = (-1, -1)$ e $q = (1, 1)$. Il segmento da $p$ a $q$ attraversa il disco, quindi non appartiene a $K$. Per il @thm:asc-shortest-curve esiste una curva di minima lunghezza. Si può dimostrare che una curva di minima lunghezza è formata da un segmento tangente alla circonferenza, poi un arco della circonferenza, poi un secondo segmento tangente. Esistono due curve di questo tipo, una su ciascun lato del disco, e la riflessione $(x, y) \mapsto (y, x)$ le scambia tra loro. Quindi una curva di minima lunghezza non è sempre unica.
:::

La dimostrazione non indica come trovare la curva di minima lunghezza. Mostra solo che una successione minimizzante ammette una sottosuccessione convergente. Questo è il [metodo diretto]{.idx} del calcolo delle variazioni: la compattezza fornita da Arzelà-Ascoli e la semicontinuità inferiore della quantità da minimizzare.

## Famiglie normali

Nell'analisi complessa, una famiglia di funzioni olomorfe su un aperto $U \subseteq \mathbb{C}$ è una [famiglia normale]{.idx} quando ogni successione della famiglia ammette una sottosuccessione che converge uniformemente su ogni sottoinsieme compatto di $U$. Il teorema di Montel, in N5, afferma che una famiglia limitata su ogni sottoinsieme compatto di $U$ è normale. La formula integrale di Cauchy dà una maggiorazione delle derivate delle funzioni su un compatto più piccolo, quindi lì la famiglia è equicontinua. Allora il teorema di Arzelà-Ascoli e un ragionamento diagonale lungo una successione crescente di compatti forniscono la sottosuccessione. Il teorema di Riemann sulla rappresentazione conforme, in N5, trova un'applicazione conforme come limite di una sottosuccessione di questo tipo, nello stesso modo della dimostrazione del @thm:asc-shortest-curve.

::: check chk:asc-uses
1. L'insieme delle successioni $(1, \tfrac12, \dots, \tfrac1k, 0, 0, \dots)$ per $k \ge 1$ è relativamente compatto in $c_0$? E l'insieme delle successioni $(0, \dots, 0, 1, 1, 0, \dots)$ con i due elementi $1$ nelle posizioni $k$ e $k + 1$?
2. Calcola la lunghezza della scala con $m$ gradini da $(0, 0)$ a $(1, 1)$, e la massima distanza da un punto della scala alla diagonale.
3. Nel @thm:asc-shortest-curve, dove la dimostrazione usa che $K$ è chiuso?
:::
