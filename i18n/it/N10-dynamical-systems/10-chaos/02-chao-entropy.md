---
title: Entropia topologica
source: content/N10-dynamical-systems/10-chaos/02-chao-entropy.md
source_hash: "3f983c6d"
translator: agent
reviewed_by: ""
---

Supponi di osservare un'orbita di $f$ per $n$ passi con uno strumento che non distingue due punti più vicini di $\varepsilon$. Quante orbite possiamo distinguere? Per l'applicazione di raddoppio $D$, la @fig:chao-separated mostra che i $16$ punti $j/16$ si distinguono tutti in $3$ passi con risoluzione $\frac14$, anche se alcuni sono più vicini di $\frac14$. Ogni passo raddoppia una piccola distanza, quindi il numero di orbite distinguibili raddoppia a ogni passo in più. L'entropia topologica è il tasso di questa crescita.

::: figure fig:chao-separated {fig=n10-chao-separated panels=1 width=0.8}
I punti $j/16$, $0 \le j \le 15$, e le loro immagini con l'applicazione di raddoppio, sulla circonferenza aperta in $0$. La riga $i$ mostra $D^i(j/16)$ per $i = 0, 1, 2$. Due punti qualsiasi sono distanti almeno $\frac14$ in qualche riga, quindi formano un insieme $(3, \frac14)$-separato; due righe non bastano. La coppia $0$, $\frac1{16}$, in colore, arriva alla distanza $\frac14$, segnata dalla parentesi, nella riga $2$.
:::

Sia $f \colon X \to X$ un'applicazione continua di uno spazio metrico compatto. Per $n \ge 1$ poni
$$ d_n(x, y) = \max_{0 \le i < n} d(f^i(x), f^i(y)) , $$ {#eq:chao-bowen-metric}
la massima distanza delle due orbite durante i primi $n$ passi. Questa è una metrica su $X$ e induce la stessa topologia di $d$, poiché ogni $f^i$ è continua.

::: definition def:chao-separated (Insiemi separati e insiemi ricoprenti)
Siano $n \ge 1$ e $\varepsilon > 0$. Un insieme $E \subseteq X$ è un insieme **$(n, \varepsilon)$-separato** se $d_n(x, y) \ge \varepsilon$ per ogni $x \ne y$ in $E$. Un insieme $F \subseteq X$ è un insieme **$(n, \varepsilon)$-ricoprente** se per ogni $x \in X$ esiste $y \in F$ con $d_n(x, y) < \varepsilon$. Sia $s(n, \varepsilon)$ il massimo numero di punti di un insieme $(n, \varepsilon)$-separato, e $r(n, \varepsilon)$ il minimo numero di punti di un insieme $(n, \varepsilon)$-ricoprente.
:::

I due numeri sono finiti, poiché $X$ è compatto rispetto a $d_n$. Se a un insieme separato non puoi aggiungere altri punti, l'insieme è ricoprente, e due punti di un insieme separato non possono distare tutti e due meno di $\frac\varepsilon2$ dallo stesso punto. Quindi
$$ r(n, \varepsilon) \le s(n, \varepsilon) \le r(n, \tfrac\varepsilon2) . $$ {#eq:chao-r-s}

::: definition def:chao-entropy (Entropia topologica)
Sia
$$ h(f, \varepsilon) = \limsup_{n \to \infty} \frac1n \log s(n, \varepsilon) . $$
Questo numero non decresce quando $\varepsilon$ diminuisce. L'**entropia topologica** di $f$ è $h(f) = \lim_{\varepsilon \to 0} h(f, \varepsilon) = \sup_{\varepsilon > 0} h(f, \varepsilon)$, un numero in $[0, \infty]$.
:::

Per l'@eq:chao-r-s, il limite è lo stesso con $r(n, \varepsilon)$ al posto di $s(n, \varepsilon)$. Di solito le maggiorazioni si dimostrano con insiemi ricoprenti e le minorazioni con insiemi separati, come nell'esempio che segue.

::: example ex:chao-doubling-entropy (L'applicazione di raddoppio)
Sulla circonferenza con $d(x, y) = \min(|x - y|, 1 - |x - y|)$, l'applicazione di raddoppio raddoppia ogni distanza minore di $\frac14$. Due punti $j 2^{-n-1} \ne k 2^{-n-1}$ sono distanti almeno $2^{-n-1}$, e con al più $n - 1$ raddoppi la distanza arriva a $\frac14$ o più. Quindi questi $2^{n+1}$ punti formano un insieme $(n, \frac14)$-separato, come nella @fig:chao-separated per $n = 3$, e $h(D) \ge \log 2$. Viceversa, sia $\varepsilon \le \frac14$. Se $d(x, y) < \varepsilon 2^{1-n}$, allora $d(D^i x, D^i y) = 2^i d(x, y) < \varepsilon$ per $i < n$. Quindi i punti $k \varepsilon 2^{1-n}$ formano un insieme $(n, \varepsilon)$-ricoprente, $r(n, \varepsilon) \le 2^{n-1}/\varepsilon + 1$, e $h(D) = \log 2$.
:::

L'entropia dipende solo dalla topologia. Il motivo è che non cresce per una semiconiugazione, e una metrica diversa con la stessa topologia induce una coniugazione, l'applicazione identità.

::: theorem thm:chao-entropy-conjugacy (Entropia e semiconiugazione)
Siano $f \colon X \to X$ e $g \colon Y \to Y$ applicazioni continue di spazi metrici compatti, e sia $\varphi$ una semiconiugazione da $f$ a $g$. Allora $h(g) \le h(f)$. Se $\varphi$ è una coniugazione, allora $h(g) = h(f)$.
:::

::: proof
Sia $\varepsilon > 0$. L'applicazione $\varphi$ è uniformemente continua, quindi esiste $\eta > 0$ tale che $d(\varphi(x), \varphi(x')) < \varepsilon$ ogni volta che $d(x, x') < \eta$. Sia $F$ un insieme $(n, \eta)$-ricoprente per $f$. Ogni $y \in Y$ è della forma $\varphi(x)$ per un certo $x$, ed esiste $x' \in F$ con $d(f^i x, f^i x') < \eta$ per $i < n$. Allora
$$ d(g^i(\varphi(x)), g^i(\varphi(x'))) = d(\varphi(f^i x), \varphi(f^i x')) < \varepsilon \qquad (0 \le i < n) . $$
Quindi $\varphi(F)$ è $(n, \varepsilon)$-ricoprente per $g$, e $r_g(n, \varepsilon) \le r_f(n, \eta)$. L'@eq:chao-r-s dà $s_g(n, 2\varepsilon) \le r_g(n, \varepsilon) \le r_f(n, \eta) \le s_f(n, \eta)$, quindi $h(g, 2\varepsilon) \le h(f, \eta) \le h(f)$ per ogni $\varepsilon$. Nel caso di una coniugazione, ripeti lo stesso ragionamento per $\varphi^{-1}$.
:::

Quindi l'applicazione logistica $L$ ha la stessa entropia dell'applicazione a tenda, per la @prop:orb-tent-logistic. Le isometrie sono all'altro estremo.

::: proposition prop:chao-rotation (Le rotazioni hanno entropia nulla)
Ogni isometria di uno spazio metrico compatto ha entropia $0$. In particolare ogni rotazione $R_\alpha$ della circonferenza ha $h(R_\alpha) = 0$.
:::

::: proof
Per un'isometria $d_n = d$, quindi $s(n, \varepsilon) = s(1, \varepsilon)$ per ogni $n$, e $\frac1n \log s(n, \varepsilon) \to 0$.
:::

Una rotazione irrazionale ha orbite dense eppure ha entropia $0$: per un'entropia positiva le orbite si devono separare, e una rotazione non separa niente.

Per i sottoshift, l'entropia è il tasso di crescita delle parole calcolato nel Capitolo 8.

::: theorem thm:chao-sft-entropy (Entropia di un sottoshift di tipo finito)
Sia $A$ una matrice irriducibile $N \times N$ con elementi $0$ e $1$ e con radice di Perron $\lambda$. Lo shift su $\Sigma_A$ ha entropia $\log \lambda$. In particolare lo shift completo su $N$ simboli ha entropia $\log N$.
:::

::: proof
Sia $W_m$ il numero di parole ammesse di lunghezza $m$. Ogni riga di $A$ contiene un $1$, quindi ogni parola ammessa si prolunga a un punto di $\Sigma_A$. Fissa $k \ge 1$ e sia $\varepsilon = 2^{-(k-1)}$. Per la @prop:symb-cylinders, i punti che differiscono in una posizione $i < k$ hanno $d \ge \varepsilon$, e i punti che coincidono in tutte le posizioni $i \le k$ hanno $d < \varepsilon$.

Scegli un punto di $\Sigma_A$ in ogni cilindro ammesso di lunghezza $n + k - 1$. Due di questi punti differiscono in una qualche posizione $j < n + k - 1$, e con $i = \max(0, j - k + 1) \le n - 1$ i punti $\sigma^i(s)$ e $\sigma^i(t)$ differiscono nella posizione $j - i < k$. Quindi i punti sono $(n, \varepsilon)$-separati, e $s(n, \varepsilon) \ge W_{n + k - 1}$. Un punto in ogni cilindro ammesso di lunghezza $n + k$ dà un insieme $(n, \varepsilon)$-ricoprente nello stesso modo, quindi $r(n, \varepsilon) \le W_{n + k}$. Per l'@eq:symb-growth, $\frac1n \log W_{n + m} \to \log \lambda$ per ogni $m$ fisso, quindi $h(\sigma, \varepsilon) = \log \lambda$ per ogni $\varepsilon$ di questo tipo.
:::

Per il sottoshift della sezione aurea dell'@ex:symb-golden-mean l'entropia è $\log \frac{1 + \sqrt5}{2} = 0.4812$. Lo shift completo su $2$ simboli ha entropia $\log 2$, e le cifre binarie danno una semiconiugazione da questo shift all'applicazione di raddoppio, d'accordo con l'@ex:chao-doubling-entropy e con il @thm:chao-entropy-conjugacy. Nello stesso modo, una partizione di Markov dell'applicazione del gatto, che questo capitolo non costruisce, dà $h(f_A) = \log \lambda = 0.9624$ con $\lambda = \frac{3 + \sqrt5}{2}$ [@adler1970].

::: check chk:chao-entropy
1. Dimostra che $d_n(x, y) \le d_{n+1}(x, y)$ e deducine che $s(n, \varepsilon) \le s(n + 1, \varepsilon)$.
2. Calcola $h(f)$ per $f(x) = x/2$ su $[0, 1]$.
3. Qual è l'entropia dello shift completo su $3$ simboli, e del sottoshift di $\Sigma_3$ in cui il simbolo $2$ non segue mai se stesso?
:::
