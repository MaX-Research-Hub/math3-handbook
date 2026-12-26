---
title: Esercizi
source: content/N10-dynamical-systems/08-symbolic-dynamics/exercises.md
source_hash: "8057df7f"
translator: agent
reviewed_by: ""
---

::: exercise exr:symb-distance {level=1}
Sia $s = \overline{01}$, $t = \overline{0}$ e $r = 0\overline{1}$ in $\Sigma_2$.

1. Calcola $d(s, t)$, $d(t, r)$ e $d(s, r)$ con l'@eq:symb-metric, e verifica la disuguaglianza triangolare per i tre punti.
2. Trova il più grande $n$ tale che $r \in [s_0 \ldots s_{n-1}]$, e confronta $d(s, r)$ con le stime della @prop:symb-cylinders.
3. Sia $\beta \colon \Sigma_4 \to \Sigma_2$ l'applicazione che scrive ogni simbolo $j$ con le sue due cifre binarie, in modo che $\beta(2\,0\,3\ldots) = 10\,00\,11\ldots$. Dimostra che $\beta$ è un omeomorfismo.
:::

::: exercise exr:symb-period-three {level=1}
1. Elenca gli otto punti $s \in \Sigma_2$ con $\sigma^3(s) = s$, e raggruppali in orbite di $\sigma$.
2. Tramite l'applicazione $\pi(s) = \sum_k s_k 2^{-(k+1)} \bmod 1$ della @sec:symb-markov, trova i punti della circonferenza che danno, e confrontali con i punti di periodo $3$ dell'applicazione di raddoppio della @prop:orb-doubling-periodic. Perché sono solo sette?
3. Quanti punti di periodo minimo $3$ ha lo shift di $\Sigma_3$, e quante orbite formano?
:::

::: exercise exr:symb-golden-trace {level=1}
Sia $A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ la matrice dello shift della sezione aurea.

1. Calcola $A^2$, $A^4$ e $A^5$, e dimostra che $\operatorname{tr} A^5 = 11$.
2. Elenca gli $11$ punti dello shift della sezione aurea con $\sigma^5(s) = s$, come parole ripetute di lunghezza $5$ in cui $11$ non appare, nemmeno nel passaggio dalla fine all'inizio.
3. Dimostra che $\operatorname{tr} A^n = \varphi^n + (-1/\varphi)^n$, e verifica il valore per $n = 5$.
:::

::: exercise exr:symb-prime-six {level=2}
1. Usa l'@eq:orb-divisor-sum e il @thm:symb-shift per trovare il numero di punti di periodo minimo $6$ dello shift di $\Sigma_2$, e il numero delle loro orbite.
2. Fai lo stesso per lo shift della sezione aurea, con il @thm:symb-trace.
3. Dimostra che il numero di orbite di periodo minimo $n$ in $\Sigma_2$ è $\frac1n \sum_{d \mid n} \mu_M(n/d) 2^d$, con la funzione di Möbius $\mu_M$. Dimostra che questo è il numero di collane binarie di lunghezza $n$ che non sono una ripetizione di una parola più corta.
:::

::: exercise exr:symb-not-mixing {level=2}
Sia
$$ A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{bmatrix} . $$

1. Disegna il grafo di $A$, e dimostra che $A$ è irriducibile ma non primitiva.
2. Dimostra che $\operatorname{tr} A^n = 0$ per $n$ dispari e $\operatorname{tr} A^n = 2^{n/2 + 1}$ per $n$ pari.
3. Dimostra che lo shift di $\Sigma_A$ è topologicamente transitivo ma non topologicamente mescolante, trovando aperti $U$ e $V$ con $\sigma^n(U) \cap V = \emptyset$ per ogni $n$ dispari.
4. Dimostra che $\sigma^2$ manda l'insieme $\Sigma_A \cap [0]$ in se stesso, e che su questo insieme è coniugato allo shift completo su due simboli.
:::

::: exercise exr:symb-golden-entropy {level=2}
1. Dimostra che il numero di parole di lunghezza $n$ nello shift della sezione aurea soddisfa $W_{n+2} = W_{n+1} + W_n$, guardando l'ultimo simbolo, e deduci $W_n = F_{n+2}$.
2. Usa la formula di Binet per dimostrare che $\frac1n \log W_n \to \log \varphi = 0.4812$, come dice il @thm:symb-growth.
3. Sia $X$ il sottoshift di $\Sigma_2$ in cui ogni $1$ è seguito da almeno due $0$. Scrivi $X$ come $\Sigma_{A'}$ su un opportuno alfabeto, e trova il suo tasso di crescita.
:::

::: exercise exr:symb-tent-third {level=2}
Sia $T_3(x) = 3x$ per $x \le \frac12$ e $T_3(x) = 3 - 3x$ per $x \ge \frac12$, l'applicazione a tenda di pendenza $3$, e siano $I_0 = [0, \frac13]$ e $I_1 = [\frac23, 1]$.

1. Dimostra che l'insieme $\Lambda$ dei punti le cui orbite restano in $[0, 1]$ è l'insieme di Cantor $C$.
2. Trova gli itinerari di $\frac13$, $\frac14$ e $\frac34$ rispetto a $T_3$, con i simboli di $I_0$ e $I_1$.
3. Dimostra che l'itinerario è una coniugazione da $T_3$ su $C$ allo shift su $\Sigma_2$, e trova il punto con itinerario $\overline{01}$.
:::

::: exercise exr:symb-tent-markov {level=2}
Sia $T$ l'applicazione a tenda, e usa i punti $0, \frac13, \frac12, \frac23, 1$.

1. Dimostra che questi punti danno una partizione di Markov di $T$ in quattro intervalli, e trova la sua matrice di transizione $M$.
2. Dimostra che le lunghezze degli intervalli formano un autovettore di $M$ per l'autovalore $2$.
3. Calcola $\operatorname{tr} M^n$ per $n = 1, 2, 3$, e confronta con i $2^n$ punti tali che $T^n(x) = x$. Quali punti periodici hanno più di un codice, e quali sono?
:::

::: exercise exr:symb-invariants {level=2}
1. Sia $h$ una coniugazione dallo shift di $\Sigma_A$ allo shift di $\Sigma_{A'}$. Dimostra che $h$ manda i punti con $\sigma^n(s) = s$ in quelli di $\Sigma_{A'}$, e deduci che $\operatorname{tr} A^n = \operatorname{tr} A'^n$ per ogni $n$.
2. Dimostra che lo shift completo su due simboli, lo shift della sezione aurea e lo shift della matrice $B$ dell'@eq:symb-matrix-b non sono coniugati a due a due.
3. Dimostra che $\Sigma_A$ e $\Sigma_{A^{\mathsf T}}$ hanno lo stesso numero di punti periodici. Dimostra che l'inversione delle successioni, $R(s)_i = s_{-i}$, è una coniugazione dallo shift a due lati di $A$ all'inverso dello shift a due lati di $A^{\mathsf T}$.
:::

::: exercise exr:symb-zeta-golden {level=2}
1. Sviluppa $1/(1 - t - t^2)$, la funzione zeta dello shift della sezione aurea, fino a $t^6$, e verifica i coefficienti con l'@eq:symb-euler e con i numeri di orbite dati dal @thm:symb-trace.
2. Calcola $\frac{d}{dt} \log \zeta(t)$ per $\zeta(t) = 1/(1 - t - t^2)$, e recupera $\operatorname{tr} A^n$ per $n \le 5$.
3. Un'applicazione ha funzione zeta $1/(1 - 2t - t^2)$. Quanti punti fissi ha, e quanti punti di periodo minimo $2$?
:::

::: exercise exr:symb-count-compute {level=2 compute=true}
Usa le funzioni `Words`, `Periodic`, `Search` e `Zeta` del pacchetto `shift` (@alg:symb-count).

1. Per la matrice dell'@exr:symb-not-mixing e la matrice
$$ C = \begin{bmatrix} 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix} , $$
calcola $W_n$ e $N_n$ per $n \le 12$ dalle potenze, e verificali con `Search`.
2. Stima la radice di Perron di $C$ da $W_{n+1}/W_n$, e confronta con la radice più grande di $\det(tI - C)$.
3. Calcola i coefficienti di $1/\det(I - tC)$ con `Zeta`, e verificali con $\exp(\sum N_n t^n/n)$ fino a $t^8$.
:::

::: exercise exr:symb-lean {level=2 lean=true}
In Lean, definisci la matrice dello shift della sezione aurea come `!![1, 1; 1, 0]` di tipo `Matrix (Fin 2) (Fin 2) ℕ`. Dimostra che la traccia della sua quinta potenza è $11$, il numero di punti di periodo $5$ dell'@exr:symb-golden-trace. Svolgi la potenza con `pow_succ`, poi lascia che `simp` con `Matrix.trace_fin_two` calcoli gli elementi.
:::

::: exercise exr:symb-shift-proof {level=3}
Dimostra le parti 2 e 5 del @thm:symb-shift.

1. Dimostra che $\sigma$ manda $[w_0 w_1 \ldots w_{n-1}]$ su $[w_1 \ldots w_{n-1}]$ per $n \ge 2$ e $[w_0]$ su $\Sigma_N$, e che ogni $s$ ha esattamente le $N$ controimmagini $j s$, $0 \le j < N$.
2. Deduci che $\sigma$ manda aperti in aperti.
3. Sia $s \ne t$, per la prima volta diversi nella posizione $n$. Dimostra che $d(\sigma^n(s), \sigma^n(t)) \ge 1$.
4. Dimostra che lo shift a due lati ha la stessa proprietà con $\sigma^n$ per qualche $n \in \mathbb{Z}$, e che la costante $1$ non si può sostituire con un numero più grande per lo shift a un lato.
:::

::: exercise exr:symb-edge-shift {level=3}
Sia $M$ una matrice $m \times m$ con elementi in $\{ 0, 1, 2, \ldots \}$, la matrice di un grafo $G$ con $M_{ij}$ archi da $i$ a $j$. Il suo *shift degli archi* è l'insieme $X_G$ delle successioni $e_0 e_1 \ldots$ di archi in cui ogni arco termina dove inizia il successivo.

1. Dimostra che $X_G = \Sigma_{A}$ per una matrice $A$ di $0$ e $1$ indicizzata dagli archi, e di' quando $A_{ef} = 1$.
2. Dimostra che il numero di punti con $\sigma^n(s) = s$ in $X_G$ è $\operatorname{tr} M^n$, e generalizza così il @thm:symb-trace.
3. Dimostra che $\det(I - tA) = \det(I - tM)$. (Suggerimento: i due determinanti danno la funzione zeta di $X_G$.)
4. Usa questo risultato per la matrice $M = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ del gatto della @sec:symb-markov: trova la matrice $A$, di tipo $5 \times 5$, e $\operatorname{tr} A^n$.
:::

::: exercise exr:symb-transitive-proof {level=3}
Sia $A$ una matrice di $0$ e $1$ con un $1$ in ogni riga e in ogni colonna. Dimostra le implicazioni inverse del @thm:symb-transitive.

1. Dimostra che ogni cilindro $[i]$ con un simbolo incontra $\Sigma_A$.
2. Supponi che lo shift di $\Sigma_A$ sia topologicamente transitivo. Applica la definizione a $U = [i] \cap \Sigma_A$ e $V = [j] \cap \Sigma_A$, e deduci che $A$ è irriducibile.
3. Supponi che lo shift sia topologicamente mescolante. Dimostra che per ogni $i, j$ esiste $n_{ij}$ tale che $(A^n)_{ij} > 0$ per ogni $n \ge n_{ij}$, e deduci che $A$ è primitiva.
4. Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$, con una riga di $0$. Trova $\Sigma_A$, e dimostra che il suo shift è topologicamente mescolante benché $A$ non sia irriducibile. Quale passaggio delle parti 1 e 2 non vale più?
:::

::: exercise exr:symb-logistic-proof {level=3}
Sia $f(x) = 4.1\, x (1 - x)$. Qui $\mu < 2 + \sqrt5$, quindi la dimostrazione del @thm:symb-logistic non va bene così com'è.

1. Trova $a$ e $|f'(a)|$, e dimostra che $|f'| < 1$ su una parte di $I_0 \cup I_1$.
2. Verifica numericamente che $|(f^2)'(x)| \ge 1.7$ per ogni $x \in \Lambda_2$. (Suggerimento: $(f^2)'(x) = f'(x) f'(f(x))$, e $\Lambda_2$ ha quattro intervalli.)
3. Deduci che gli intervalli $I_w$ con $w$ di lunghezza $n$ hanno lunghezza al più $C \cdot 1.7^{-n/2}$ per una costante $C$.
4. Completa la dimostrazione del @thm:symb-logistic per $\mu = 4.1$.
:::

::: exercise exr:symb-morse-source {level=4 source=morse1938}
Nell'articolo «Symbolic dynamics» [@morse1938], Morse e Hedlund codificano le geodetiche di una superficie a curvatura negativa con successioni di simboli, e poi studiano le successioni per se stesse.

1. Trova come una geodetica viene trasformata in una successione di simboli, e che cosa ha il ruolo dello shift.
2. Trova la loro definizione di successione ricorrente, e la loro discussione della successione di Morse, $0110\,1001\,1001\,0110\ldots$. Dimostra che la chiusura della sua orbita non è tutto $\Sigma_2$.
3. Trova il loro teorema sul numero di blocchi di lunghezza $n$ che appaiono in una successione che non è definitivamente periodica. Confrontalo con i conti $W_n$ di un sottoshift di tipo finito.
:::

::: exercise exr:symb-bowen-source {level=4 source=bowen1970}
Bowen e Lanford dimostrarono che le funzioni zeta dei sottoshift di tipo finito sono razionali [@bowen1970].

1. Trova il loro enunciato del @thm:symb-zeta, e la classe di shift che trattano.
2. Dimostrano che alcuni sottoshift hanno funzioni zeta non razionali. Trova il ragionamento.
3. Dimostra che i numeri $N_n$ di un sottoshift di tipo finito soddisfano una ricorrenza lineare a coefficienti costanti, come $N_n = N_{n-1} + N_{n-3}$ fa per la matrice $B$ dell'@eq:symb-matrix-b. Deduci di nuovo che $\zeta$ è razionale.
:::
