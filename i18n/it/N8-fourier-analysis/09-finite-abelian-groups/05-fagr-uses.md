---
title: Applicazioni
source: content/N8-fourier-analysis/09-finite-abelian-groups/05-fagr-uses.md
source_hash: "8f28a1d0"
translator: agent
reviewed_by: ""
---

## Matrici circolanti

Le traslazioni di un gruppo commutano tra loro, e i caratteri sono autovettori di tutte insieme: $\chi(x - a) = \overline{\chi(a)} \chi(x)$. Quindi un'applicazione lineare che commuta con ogni traslazione deve essere diagonale nei caratteri.

::: proposition prop:fagr-circulant (Applicazioni che commutano con le traslazioni) {lean="none: Mathlib has no circulant operators diagonalized by characters"}
Sia $T$ un'applicazione lineare dello spazio delle funzioni su $G$. L'applicazione $T$ commuta con tutte le traslazioni $(\tau_a f)(x) = f(x - a)$ se e solo se esiste una funzione $c$ su $G$ tale che
$$ (Tf)(x) = \sum_{y \in G} c(x - y) f(y) . $$ {#eq:fagr-circulant}
Allora ogni carattere $\chi$ è un autovettore di $T$, con autovalore
$$ \lambda_\chi = \sum_{y \in G} c(y) \, \overline{\chi(y)} = |G| \, \hat c(\chi) . $$ {#eq:fagr-eigenvalue}
:::

::: proof
Supponi che $T$ commuti con le traslazioni e poni $c = T\delta_0$. Poiché $\delta_y = \tau_y \delta_0$, ottieni $(T\delta_y)(x) = c(x - y)$, e $f = \sum_y f(y) \delta_y$ dà l'@eq:fagr-circulant. Viceversa, per $T$ come nell'@eq:fagr-circulant poni $y = z - a$ nella somma di $(T\tau_a f)(x) = \sum_z c(x - z) f(z - a)$. Ottieni $\sum_y c(x - a - y) f(y) = (Tf)(x - a)$.

Per $f = \chi$ poni $y = x - z$: $(T\chi)(x) = \sum_z c(z) \chi(x - z) = \chi(x) \sum_z c(z) \overline{\chi(z)}$.
:::

Per $G = \mathbb{Z}/N\mathbb{Z}$ la matrice di $T$ ha l'elemento $c(x - y)$ nella riga $x$ e colonna $y$. Ogni riga è la riga precedente spostata di una posizione a destra, con l'ultimo elemento che torna all'inizio: la matrice è circolante. La sua prima colonna è $c$. Nell'@exr:spec-circulant i numeri $c_0, \dots, c_{N-1}$ sono la prima riga, quindi lì $c(-j) = c_j$, e l'autovalore in $\chi_k$ è $\sum_j c_j e^{2\pi i jk/N}$, con segno più.

## Solo segni

Su $G = (\mathbb{Z}/2\mathbb{Z})^n$ gli elementi sono sequenze $x = (x_1, \dots, x_n)$ di bit. Per la @prop:fagr-product i caratteri sono
$$ \chi_a(x) = (-1)^{a \cdot x} , \qquad a \cdot x = a_1 x_1 + \dots + a_n x_n , \qquad a \in (\mathbb{Z}/2\mathbb{Z})^n . $$ {#eq:fagr-walsh-character}
La matrice quadrata $W_n$ di ordine $2^n$ con elementi $(-1)^{a \cdot x}$ ha solo elementi $1$ e $-1$. L'applicazione $f \mapsto W_n f$ è la **trasformata di Walsh-Hadamard**:
$$ (W_n f)(a) = \sum_{x} (-1)^{a \cdot x} f(x) = 2^n \hat f(\chi_a) . $$ {#eq:fagr-walsh}
La @fig:fagr-walsh mostra la matrice per $n = 3$.

::: figure fig:fagr-walsh {fig=n8-fagr-walsh width=0.8}
La matrice $W_3$, con righe e colonne numerate da tre bit. Le celle con $-1$ sono in ombra. Le linee spesse la dividono nei blocchi $W_2$, $W_2$, $W_2$ e $-W_2$.
:::

::: proposition prop:fagr-walsh (La trasformata di Walsh-Hadamard) {lean="none: Mathlib has no Walsh-Hadamard transform"}
1. $W_n$ è simmetrica, e $W_n^2 = 2^n I$. Quindi $f = 2^{-n} W_n (W_n f)$.
2. Ordina le sequenze come numeri binari, con $x_1$ come prima cifra. Allora $W_0 = (1)$ e
$$ W_n = \begin{pmatrix} W_{n-1} & W_{n-1} \\ W_{n-1} & -W_{n-1} \end{pmatrix} . $$ {#eq:fagr-walsh-blocks}
3. $W_n f$ si calcola con $n 2^n$ addizioni e sottrazioni e nessuna moltiplicazione.
:::

::: proof
1. La matrice è simmetrica perché $a \cdot x = x \cdot a$. L'elemento di $W_n^2$ in $(a, b)$ è $\sum_x \chi_a(x) \chi_b(x) = 2^n \langle \chi_a, \chi_b \rangle$, che vale $2^n$ per $a = b$ e $0$ altrimenti.
2. Separa la prima cifra: $(-1)^{a \cdot x} = (-1)^{a_1 x_1} (-1)^{a_2 x_2 + \dots + a_n x_n}$. Il fattore $(-1)^{a_1 x_1}$ è $-1$ solo nel blocco con $a_1 = x_1 = 1$.
3. Siano $u$ e $v$ la prima e la seconda metà di $f$. Per l'@eq:fagr-walsh-blocks le metà di $W_n f$ sono $W_{n-1} u + W_{n-1} v$ e $W_{n-1} u - W_{n-1} v$. Quindi il numero di operazioni soddisfa $c_n = 2c_{n-1} + 2^n$ con $c_0 = 0$, e per induzione ottieni $c_n = n 2^n$: $2(n - 1)2^{n-1} + 2^n = n 2^n$.
:::

::: algorithm alg:fagr-walsh (Trasformata di Walsh-Hadamard rapida)
1. in ingresso un elenco $f$ di $N = 2^n$ numeri.
2. Per $m = 1, 2, 4, \dots, \frac N2$ dividi $f$ in blocchi di lunghezza $2m$. In ogni blocco sostituisci gli elementi $u, v$ nelle posizioni $k$ e $k + m$ con $u + v$ e $u - v$, per $k = 0, \dots, m - 1$.
3. Restituisci $f$, che ora contiene $W_n f$.
:::

```go file=examples/N8/fft/fft.go region=walsh
for m := 1; m < N; m *= 2 {
    for s := 0; s < N; s += 2 * m {
        for k := s; k < s+m; k++ {
            f[k], f[k+m] = f[k]+f[k+m], f[k]-f[k+m]
            count += 2
        }
    }
}
return count
```

Per $f = (1, 0, 1, 0, 0, 1, 1, 0)$ i tre passaggi danno $(1, 1, 1, 1, 1, -1, 1, 1)$, poi $(2, 2, 0, 0, 2, 0, 0, -2)$, poi $W_3 f = (4, 2, 0, -2, 0, 2, 0, 2)$.

## Una passeggiata aleatoria

Una persona cammina su $\mathbb{Z}/N\mathbb{Z}$ e parte da $0$. A ogni passo resta ferma con probabilità $\frac12$, e si muove di $1$ o di $-1$ con probabilità $\frac14$ ciascuna. Sia $p_n(x)$ la probabilità che si trovi in $x$ dopo $n$ passi. Quanto tempo ci vuole perché tutte le posizioni abbiano circa la stessa probabilità?

Un passo si scrive $p_{n+1}(x) = \sum_y \mu(x - y) p_n(y)$ con $\mu(0) = \frac12$ e $\mu(1) = \mu(-1) = \frac14$ per $N \ge 3$. Per la @prop:fagr-circulant il passo moltiplica il coefficiente di $\chi_k$ per
$$ \lambda_k = \frac12 + \frac14 \Big( e^{2\pi i k/N} + e^{-2\pi i k/N} \Big) = \frac{1 + \cos(2\pi k/N)}{2} = \cos^2 \frac{\pi k}{N} . $$ {#eq:fagr-walk-eigenvalue}
Poiché $\hat p_0(k) = \frac1N$, l'inversione dà
$$ p_n(x) = \frac1N \sum_{k=0}^{N-1} \Big( \cos \frac{\pi k}{N} \Big)^{2n} e^{2\pi i kx/N} . $$ {#eq:fagr-walk}
Il termine con $k = 0$ è $\frac1N$, e tutti gli altri tendono a $0$. La distanza dalla distribuzione uniforme si misura con $d_n = \frac12 \sum_x \big| p_n(x) - \frac1N \big|$, che è il valore massimo di $\big| p_n(S) - \frac{|S|}{N} \big|$ su tutti gli insiemi $S$ di posizioni. Qui $p_n(S)$ è la probabilità di trovarsi in $S$ dopo $n$ passi. La @fig:fagr-random-walk mostra tre di queste distribuzioni.

::: figure fig:fagr-random-walk {fig=n8-fagr-random-walk width=1.0}
La passeggiata su $\mathbb{Z}/12\mathbb{Z}$ che resta ferma con probabilità $\frac12$: la distribuzione $p_n$ dopo $1$, $5$ e $25$ passi. La linea tratteggiata ha altezza $\frac{1}{12}$. Le distanze $d_n$ sono $0.7500$, $0.4740$ e $0.1100$.
:::

Per la disuguaglianza di Cauchy-Schwarz e l'identità di Plancherel
$$ d_n^2 \le \frac N4 \sum_x \Big| p_n(x) - \frac1N \Big|^2 = \frac14 \sum_{k=1}^{N-1} \Big( \cos \frac{\pi k}{N} \Big)^{4n} . $$ {#eq:fagr-walk-upper}
Per $0 \le u < \frac{\pi}{2}$ vale $\cos u \le e^{-u^2/2}$: la funzione $\frac{u^2}{2} + \log \cos u$ si annulla in $0$, e la sua derivata $u - \tan u$ non è positiva. I termini per $k$ e $N - k$ sono uguali, quindi $d_n^2 \le \frac12 \sum_{k \ge 1} e^{-2\pi^2 k^2 n/N^2}$. Questa somma è piccola quando $n$ è un multiplo grande di $N^2$. Nel verso opposto, $\sum_x p_n(x) \overline{\chi_1(x)} = \lambda_1^n$ e $\sum_x \overline{\chi_1(x)} = 0$ danno
$$ \Big( \cos \frac{\pi}{N} \Big)^{2n} = \Big| \sum_x \Big( p_n(x) - \frac1N \Big) \overline{\chi_1(x)} \Big| \le 2 d_n , $$ {#eq:fagr-walk-lower}
quindi $d_n$ non è piccolo prima che $n$ sia confrontabile con $N^2$. Il tempo di mescolamento, il primo $n$ con $d_n \le \frac14$, è $14$ per $N = 12$, $55$ per $N = 24$ e $219$ per $N = 48$. Quando $N$ raddoppia, il tempo diventa circa quattro volte più lungo. [@levin2017] studia questi tempi per molte catene.

Per $N$ pari la possibilità di restare fermi è necessaria. La passeggiata che si muove sempre di $1$ o $-1$ ha autovalori $\cos \frac{2\pi k}{N}$, e per $k = \frac N2$ vale $-1$. Il suo termine nella somma non tende a $0$: dopo un numero dispari di passi la posizione è sempre dispari.

## I coseni del formato JPEG

A1, *Algebra lineare*, racconta che il formato JPEG scrive un blocco di $8 \times 8$ pixel in una base di coseni. Questa base viene dai caratteri di un gruppo con il doppio dei punti. Siano $x_0, \dots, x_{n-1}$ i valori in una riga. La trasformata su $\mathbb{Z}/n\mathbb{Z}$ tratta la riga come periodica, e il salto da $x_{n-1}$ a $x_0$ richiede molte onde. Quindi prima rifletti la riga: poni $y_j = x_j$ e $y_{2n-1-j} = x_j$ per $0 \le j < n$. La somma senza fattore su $\mathbb{Z}/2n\mathbb{Z}$ accoppia i termini $j$ e $2n - 1 - j$, e $e^{-2\pi i(2n - 1 - j)k/2n} = e^{\pi i(j + 1)k/n}$. Quindi
$$ Y_k = \sum_{j=0}^{n-1} x_j \Big( e^{-\pi i jk/n} + e^{\pi i(j + 1)k/n} \Big) = 2 e^{\pi i k/2n} \sum_{j=0}^{n-1} x_j \cos \frac{\pi k (j + \frac12)}{n} . $$ {#eq:fagr-cosine}
L'ultima somma, per $k = 0, \dots, n - 1$, è la trasformata del coseno discreta della riga. JPEG la applica con $n = 8$ alle righe e poi alle colonne di un blocco, a meno di fattori costanti. La riga riflessa non ha salti ai suoi estremi. Per immagini lisce la maggior parte dei coefficienti con $k$ grande è quindi piccola, e il formato li conserva con poche cifre.

::: check chk:fagr-uses
1. La matrice circolante con prima colonna $(0, 1, 0)$ agisce sulle funzioni su $\mathbb{Z}/3\mathbb{Z}$. Quali sono i suoi autovalori?
2. Quanto vale $W_n f$ se $f$ è costantemente $1$?
3. Quale $k \ne 0$ ha il decadimento più lento nell'@eq:fagr-walk?
:::
