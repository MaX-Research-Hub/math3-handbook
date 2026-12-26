---
title: Partizioni di Markov
source: content/N10-dynamical-systems/08-symbolic-dynamics/06-symb-markov.md
source_hash: "118e2c75"
translator: agent
reviewed_by: ""
---

Per l'applicazione logistica oltre $4$ la codifica era una coniugazione. Per le applicazioni che conservano tutto l'intervallo, come l'applicazione di raddoppio e l'applicazione a tenda, la codifica è solo una semiconiugazione: un insieme numerabile di punti, i razionali diadici, ha due nomi. Questa sezione codifica un'applicazione con una partizione dell'intervallo i cui pezzi vengono mandati in unioni di pezzi, e mostra la stessa idea per l'applicazione del gatto sul toro del Capitolo 4.

## L'applicazione di raddoppio

Sia $D(x) = 2x \bmod 1$ l'applicazione di raddoppio sulla circonferenza $\mathbb{R}/\mathbb{Z}$, e sia
$$ \pi(s) = \sum_{k = 0}^{\infty} \frac{s_k}{2^{k+1}} \bmod 1 $$
per $s \in \Sigma_2$, il numero con le cifre binarie $s_0 s_1 s_2 \ldots$. Allora $\pi(\sigma(s)) = 2 \pi(s) - s_0 \equiv D(\pi(s)) \pmod 1$, che è l'@eq:orb-doubling-binary. L'applicazione $\pi$ è continua, poiché le successioni in un cilindro di lunghezza $n$ vanno in numeri che distano tra loro al più $2^{-n}$. È suriettiva, poiché ogni numero ha uno sviluppo binario. È iniettiva tranne che nei razionali diadici $j/2^m$ della circonferenza, che hanno due sviluppi, come $0111\ldots$ e $1000\ldots$ per $\frac12$, e $\overline{0}$ e $\overline{1}$ per $0$. Quindi $\pi$ è una semiconiugazione dallo shift su $\Sigma_2$ a $D$ nel senso della @def:orb-conjugacy, e non una coniugazione: la circonferenza è connessa e $\Sigma_2$ no. Il simbolo $s_k$ registra se $D^k(x)$ appartiene a $[0, \frac12]$ oppure a $[\frac12, 1]$.

## Partizioni di Markov dell'intervallo

::: definition def:symb-markov-partition (Partizione di Markov)
Sia $f \colon [0, 1] \to [0, 1]$ continua, e siano $0 = c_0 < c_1 < \cdots < c_m = 1$ con gli intervalli $J_i = [c_{i-1}, c_i]$. Gli intervalli $J_1, \ldots, J_m$ formano una **partizione di Markov** di $f$ se $f$ è strettamente monotona su ogni $J_i$ e $f$ manda l'insieme $\{ c_0, \ldots, c_m \}$ in se stesso. La sua matrice di transizione $M$ ha $M_{ij} = 1$ quando $J_j \subseteq f(J_i)$ e $M_{ij} = 0$ altrimenti.
:::

Poiché $f$ è monotona su $J_i$ e manda gli estremi in punti $c_p$ e $c_q$, l'immagine $f(J_i)$ è l'intervallo tra $c_p$ e $c_q$, unione degli intervalli $J_j$ con $M_{ij} = 1$. L'applicazione è espandente sulla partizione se esiste $c > 1$ tale che $|f(x) - f(y)| \ge c\, |x - y|$ ogni volta che $x$ e $y$ appartengono a uno stesso $J_i$.

::: proposition prop:symb-markov-semiconjugacy (La codifica di una partizione di Markov)
Sia $J_1, \ldots, J_m$ una partizione di Markov di $f$ con la matrice di transizione $M$, su cui $f$ è espandente, e sia $\Sigma_M$ il sottoshift dell'@eq:symb-sigma-a sui simboli $1, \ldots, m$. Per ogni $s \in \Sigma_M$ esiste uno e un solo punto $\pi(s)$ tale che $f^n(\pi(s)) \in J_{s_n}$ per ogni $n \ge 0$. L'applicazione $\pi \colon \Sigma_M \to [0, 1]$ è continua e suriettiva, e $\pi \circ \sigma = f \circ \pi$. Un punto $x$ ha una e una sola controimmagine rispetto a $\pi$, a meno che la sua orbita incontri uno dei punti $c_j$.
:::

::: proof
Siano $s \in \Sigma_M$ e $n \ge 0$. Poni $K_n = J_{s_n}$, e per $k = n - 1, \ldots, 0$ sia $K_k$ l'insieme degli $x \in J_{s_k}$ tali che $f(x) \in K_{k+1}$. Poiché $K_{k+1} \subseteq J_{s_{k+1}} \subseteq f(J_{s_k})$ e $f$ è un omeomorfismo da $J_{s_k}$ su $f(J_{s_k})$, ogni $K_k$ è un intervallo chiuso non vuoto che $f$ manda su $K_{k+1}$, e $|K_k| \le |K_{k+1}|/c$. Quindi l'insieme $K^{(n)}(s) = K_0$ dei punti con $f^k(x) \in J_{s_k}$ per $k \le n$ è un intervallo chiuso di lunghezza al più $c^{-n}$. Questi intervalli sono annidati in $n$, quindi hanno in comune uno e un solo punto $\pi(s)$. Se $s$ e $t$ coincidono fino alla posizione $n$, allora $\pi(s)$ e $\pi(t)$ stanno in $K^{(n)}(s)$ e distano al più $c^{-n}$, quindi $\pi$ è continua. Il punto $f(\pi(s))$ soddisfa $f^n(f(\pi(s))) \in J_{s_{n+1}}$ per ogni $n$, quindi è $\pi(\sigma(s))$ per l'unicità.

Sia $x \in [0, 1]$. Scegli $s_0$ con $x \in J_{s_0}$. Una volta scelto $s_n$ con $f^n(x) \in J_{s_n}$, il punto $f^{n+1}(x)$ appartiene a $f(J_{s_n})$, unione di intervalli $J_j$ con $M_{s_n j} = 1$, quindi possiamo scegliere $s_{n+1}$ tra questi $j$ con $f^{n+1}(x) \in J_{s_{n+1}}$. Questo dà $s \in \Sigma_M$ con $\pi(s) = x$. Se l'orbita di $x$ non incontra nessun $c_j$, ogni $f^n(x)$ appartiene a uno e un solo $J_i$, quindi le scelte sono forzate.
:::

Per l'applicazione a tenda $T(x) = 1 - |2x - 1|$ con i punti $0, \frac12, 1$, i due intervalli vanno su $[0, 1]$, la matrice di transizione ha solo $1$, e $T$ è espandente con $c = 2$. Quindi l'applicazione di codifica $\pi$ è una semiconiugazione dallo shift completo su $\Sigma_2$ a $T$, e, per la @prop:orb-tent-logistic, all'applicazione logistica con $\mu = 4$. I punti $0, \frac12, \frac23, 1$ danno una partizione di Markov più fine, poiché $T(\frac12) = 1$, $T(1) = 0$ e $T(\frac23) = \frac23$. La mostra la @fig:symb-markov.

::: figure fig:symb-markov {fig=n10-symb-markov panels=2 width=1.0}
Una partizione di Markov dell'applicazione a tenda. (a) Il grafico di $T$ con i punti $0, \frac12, \frac23, 1$ sui due assi, che dividono $[0, 1]$ in $J_1 = [0, \frac12]$, $J_2 = [\frac12, \frac23]$ e $J_3 = [\frac23, 1]$. Allora $T(J_1) = J_1 \cup J_2 \cup J_3$, $T(J_2) = J_3$ e $T(J_3) = J_1 \cup J_2$. (b) Il grafo della matrice di transizione $M$ dell'@eq:symb-tent-matrix.
:::

La matrice di transizione è
$$ M = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix} . $$ {#eq:symb-tent-matrix}
Le lunghezze $(\frac12, \frac16, \frac13)$ dei tre intervalli formano un autovettore di $M$ per l'autovalore $2$, poiché $T$ raddoppia la lunghezza di ogni $J_i$ e $(M\ell)_i$ è la lunghezza di $T(J_i)$. Gli autovalori di $M$ sono $2$, $-1$ e $0$, quindi $\operatorname{tr} M^n = 2^n + (-1)^n$. L'applicazione a tenda ha $2^n$ punti con $T^n(x) = x$, che è un numero diverso. La differenza viene dai punti la cui orbita incontra i punti della partizione. Il punto fisso $\frac23$ appartiene a $J_2$ e a $J_3$, e poiché $M_{22} = M_{33} = 0$ i suoi codici sono $\overline{23}$ e $\overline{32}$, due punti di periodo $2$ e nessun punto fisso. La semiconiugazione cambia il numero di punti periodici su un insieme trascurabile, e l'@exr:symb-tent-markov conta la differenza.

## L'applicazione del gatto

L'applicazione del gatto del Capitolo 4 è l'applicazione del toro $\mathbb{R}^2/\mathbb{Z}^2$ data dalla matrice $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$. I suoi autovalori sono $\lambda = \varphi^2 = 2.618$ e $\lambda^{-1}$, con gli autovettori unitari $u = (\varphi, 1)/\nu$ e $v = (-1, \varphi)/\nu$, dove $\nu = \sqrt{\varphi^2 + 1}$. L'applicazione dilata del fattore $\lambda$ lungo $u$ e contrae del fattore $\lambda^{-1}$ lungo $v$. Adler e Weiss trovarono una sua partizione di Markov in due rettangoli con lati lungo $u$ e $v$ [@adler1970]. Sia $R_1$ il quadrato con vertice $0$ e lati $(\varphi/\nu) u$ e $(\varphi/\nu) v$, e sia $R_2$ il quadrato con vertice $(\varphi/\nu) v$ e lati $(1/\nu) u$ e $(1/\nu) v$. La somma delle aree è $(\varphi^2 + 1)/\nu^2 = 1$, e la @fig:symb-cat-markov mostra i due quadrati.

::: figure fig:symb-cat-markov {fig=n10-symb-cat-markov panels=2 width=1.0}
La partizione di Markov dell'applicazione del gatto. (a) I quadrati $R_1$ e $R_2$, con lati lungo la direzione instabile $u$ e la direzione stabile $v$, accanto al quadrato unitario; insieme formano un dominio fondamentale di $\mathbb{Z}^2$. (b) Le immagini $A(R_1)$ e $A(R_2)$, rettangoli lunghi e stretti lungo $u$, sulla tassellazione del piano con le traslazioni di $R_1$ e $R_2$. L'immagine $A(R_1)$ attraversa due copie di $R_1$ e una di $R_2$ da un lato all'altro, e $A(R_2)$ ne attraversa una di ciascuna.
:::

Le traslazioni di $R_1$ e $R_2$ per $\mathbb{Z}^2$ ricoprono il piano, quindi i due quadrati si proiettano in una partizione del toro. Come mostra la @fig:symb-cat-markov, ogni immagine $A(R_i)$ attraversa i rettangoli proiettati $R_j$ in strisce complete da un lato all'altro lungo $u$, in $M_{ij}$ strisce con
$$ M = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix} . $$
Questa è la proprietà di Markov in due dimensioni: le immagini attraversano completamente i pezzi lungo la direzione espandente. Codifica un punto con la successione delle strisce che la sua orbita visita, in avanti e indietro nel tempo. Questo dà lo shift degli archi a due lati di $M$ (@exr:symb-edge-shift), i cui cinque archi etichettano le cinque strisce. Dà anche una semiconiugazione sul toro, iniettiva fuori dalle orbite dei bordi [@adler1970]. La dimostrazione è quella della @prop:symb-markov-semiconjugacy in due direzioni, con rettangoli annidati al posto di intervalli annidati; il Capitolo 9 la dà per il ferro di cavallo. Le tracce di $M^n$ sono $\lambda^n + \lambda^{-n}$, mentre l'applicazione del gatto ha $\lambda^n + \lambda^{-n} - 2$ punti con $A^n x = x$; come per l'applicazione a tenda, i bordi fanno la differenza.

::: check chk:symb-markov
1. Trova il punto $\pi(s)$ dell'applicazione di raddoppio per $s = \overline{01}$, e verifica che $D$ lo mandi in $\pi(\overline{10})$.
2. La partizione di $[0, 1]$ data dai punti $0, \frac13, 1$ è una partizione di Markov dell'applicazione a tenda?
3. Calcola $\operatorname{tr} M^2$ per la matrice dell'@eq:symb-tent-matrix, ed elenca i codici contati dalla traccia, con i punti $T^2(x) = x$ corrispondenti.
:::
