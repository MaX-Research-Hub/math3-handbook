---
title: La disuguaglianza di Cheeger
source: content/C5-data-analysis/09-spectral-clustering/07-spc-cheeger.md
source_hash: "92b383ca"
translator: agent
reviewed_by: ""
---

La @sec:spc-cuts ha mostrato che $\lambda_2(L_{\mathrm{sym}})$ è una minorazione di ogni taglio normalizzato. Ma una minorazione non ci dice che l'autovettore trova un buon taglio. Questa sezione dimostra il viceversa: un insieme ricavato dall'autovettore ha conduttanza al più $\sqrt{2 \lambda_2}$. Insieme, le due stime formano la disuguaglianza di Cheeger, che spiega perché il secondo autovalore misura quanto bene un grafo si spezza.

## Conduttanza

::: definition def:spc-conductance (Conduttanza)
Sia $W$ un grafo di similarità con tutti i gradi positivi. La **conduttanza** di un insieme $S$ con $\emptyset \ne S \ne V$ è
$$ \varphi(S) = \frac{w(S, \bar S)}{\min(\operatorname{vol} S, \operatorname{vol} \bar S)} , $$
e la conduttanza del grafo è $\varphi(G) = \min_S \varphi(S)$.
:::

::: lean def:spc-conductance
:::

La conduttanza è un taglio normalizzato che conta solo il lato più piccolo. Poiché $1 / \min(a, b) \le 1/a + 1/b \le 2 / \min(a, b)$ per $a, b > 0$, si ha $\varphi(S) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$. Per la passeggiata aleatoria della @sec:spc-laplacians, $\varphi(S)$ è la probabilità che un passo dalla distribuzione stazionaria, condizionato a partire dal lato più piccolo, lo lasci. Una conduttanza piccola indica un collo di bottiglia per la passeggiata [@sinclair1989].

::: lemma lem:spc-cheeger-easy (La metà facile)
$\lambda_2(L_{\mathrm{sym}}) \le 2 \varphi(G)$.
:::

::: proof
Per ogni $S$, il @thm:spc-ncut-relaxation dà $\lambda_2(L_{\mathrm{sym}}) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$. Prendi $S$ con $\varphi(S) = \varphi(G)$.
:::

::: lean lem:spc-cheeger-easy
:::

## Tagli a scansione

La metà difficile arrotonda un vettore a un insieme con una soglia. Un vettore $y$ e un numero $t$ danno l'insieme di livello $\{ i : y_i > t \}$. Al calare di $t$, gli insiemi di livello crescono di un vertice alla volta nell'ordine delle componenti.

::: proposition prop:spc-sweep (Un buon insieme di livello) {lean="none: Mathlib has no volume or conductance of a vertex set of a weighted graph, and no sweep over the level sets of a vector"}
Sia $y \in \mathbb{R}^n$ con $y \ge 0$, $y \ne 0$ e $\operatorname{vol} \{ i : y_i > 0 \} \le \operatorname{vol} V / 2$. Allora un insieme di livello $S_t = \{ i : y_i^2 > t \}$ con $0 \le t < \max_i y_i^2$ ha $\varphi(S_t) \le \sqrt{2 R(y)}$, dove $R$ è il quoziente di Rayleigh dell'@eq:spc-lambda2.
:::

::: proof
$R$ non cambia se si moltiplica $y$ per un numero positivo, quindi possiamo supporre $\max_i y_i^2 = 1$. Per $0 < t < 1$ l'insieme $S_t$ non è vuoto, ed è contenuto nel supporto di $y$, quindi $\min(\operatorname{vol} S_t, \operatorname{vol} \bar S_t) = \operatorname{vol} S_t$. Confrontiamo due integrali in $t \in (0, 1)$. Il vertice $i$ appartiene a $S_t$ per $t < y_i^2$, quindi
$$ \int_0^1 \operatorname{vol} S_t \, dt = \sum_i d_i y_i^2 = y^{\mathsf T} D y . $$
Un arco $\{i, j\}$ è tagliato quando $t$ è compreso tra $y_i^2$ e $y_j^2$, quindi
$$ \int_0^1 w(S_t, \bar S_t) \, dt = \sum_{i < j} w_{ij} \lvert y_i^2 - y_j^2 \rvert = \sum_{i < j} w_{ij} \lvert y_i - y_j \rvert \, (y_i + y_j) . $$
Per la disuguaglianza di Cauchy-Schwarz e $(y_i + y_j)^2 \le 2 y_i^2 + 2 y_j^2$, l'ultima somma è al più
$$ \Big( \sum_{i < j} w_{ij} (y_i - y_j)^2 \Big)^{1/2} \Big( 2 \sum_{i < j} w_{ij} (y_i^2 + y_j^2) \Big)^{1/2} = \sqrt{y^{\mathsf T} L y} \, \sqrt{2 \, y^{\mathsf T} D y} = \sqrt{2 R(y)} \; y^{\mathsf T} D y . $$
Quindi $\int_0^1 \big( w(S_t, \bar S_t) - \sqrt{2 R(y)} \operatorname{vol} S_t \big) \, dt \le 0$. La funzione integranda è costante su ogni intervallo tra valori consecutivi $y_i^2$, quindi è al più 0 su uno di questi intervalli. Per $t$ in quell'intervallo, $w(S_t, \bar S_t) \le \sqrt{2 R(y)} \operatorname{vol} S_t$, che è la tesi.
:::

## La disuguaglianza

::: theorem thm:spc-cheeger (Disuguaglianza di Cheeger)
Sia $W$ un grafo di similarità con tutti i gradi positivi, e sia $\lambda_2 = \lambda_2(L_{\mathrm{sym}})$. Allora
$$ \frac{\lambda_2}{2} \le \varphi(G) \le \sqrt{2 \lambda_2} . $$
Inoltre, sia $g$ un autovettore di $L_{\mathrm{rw}}$ per $\lambda_2$ con $g^{\mathsf T} D \mathbf{1} = 0$, e ordina i vertici in modo che $g_{v_1} \le \dots \le g_{v_n}$. Allora uno degli insiemi $\{v_1, \dots, v_j\}$ con $1 \le j < n$ ha conduttanza al più $\sqrt{2 \lambda_2}$.
:::

::: proof
La disuguaglianza a sinistra è il @lem:spc-cheeger-easy. Quella a destra segue dalla seconda affermazione, che ora dimostriamo.

Per il @thm:spc-laplacians, parte 2, $L g = \lambda_2 D g$, quindi $R(g) = \lambda_2$. Poiché $g^{\mathsf T} D \mathbf{1} = 0$ e $g \ne 0$, $g$ non è costante. Quando $\lambda_2 > 0$, la condizione $g^{\mathsf T} D \mathbf{1} = 0$ vale per ogni autovettore, poiché $D^{1/2} g$ e $D^{1/2} \mathbf{1}$ sono autovettori di $L_{\mathrm{sym}}$ relativi ad autovalori diversi. Sia $m = g_{v_r}$, la mediana pesata di $g$, dove $r$ è il più piccolo indice con $\operatorname{vol} \{v_1, \dots, v_r\} \ge \operatorname{vol} V / 2$. Allora gli insiemi $\{ i : g_i < m \}$ e $\{ i : g_i > m \}$ hanno entrambi volume al più $\operatorname{vol} V / 2$.

Poni $z = g - m \mathbf{1}$. Il numeratore di $R$ usa solo differenze, quindi non cambia. Il denominatore cresce: $z^{\mathsf T} D z = g^{\mathsf T} D g - 2 m \, g^{\mathsf T} D \mathbf{1} + m^2 \operatorname{vol} V \ge g^{\mathsf T} D g$. Quindi $R(z) \le \lambda_2$, e $z \ne 0$.

Scomponi $z = z^+ - z^-$ con $z^+_i = \max(z_i, 0)$ e $z^-_i = \max(-z_i, 0)$. Per ogni arco,
$$ (z_i - z_j)^2 \ge (z^+_i - z^+_j)^2 + (z^-_i - z^-_j)^2 . $$
Quando $z_i$ e $z_j$ hanno lo stesso segno, un termine del secondo membro è 0 e l'altro è uguale al primo membro. Quando $z_i > 0 > z_j$, il primo membro è $(z_i + \lvert z_j \rvert)^2 \ge z_i^2 + z_j^2$, cioè il secondo membro. Sommando sugli archi si ottiene $z^{\mathsf T} L z \ge (z^+)^{\mathsf T} L z^+ + (z^-)^{\mathsf T} L z^-$. I supporti di $z^+$ e $z^-$ sono disgiunti, quindi $z^{\mathsf T} D z = (z^+)^{\mathsf T} D z^+ + (z^-)^{\mathsf T} D z^-$. Per $a_1, a_2 \ge 0$ e $b_1, b_2 > 0$, $(a_1 + a_2) / (b_1 + b_2) \ge \min(a_1 / b_1, a_2 / b_2)$. Quindi uno tra $z^+$ e $z^-$ non è nullo e ha quoziente di Rayleigh al più $R(z) \le \lambda_2$. Se uno di essi è nullo, l'altro è uguale a $\pm z$.

Chiamiamo $y$ questo vettore. Il suo supporto ha volume al più $\operatorname{vol} V / 2$, quindi la @prop:spc-sweep si applica e dà un insieme di livello $S$ con $\varphi(S) \le \sqrt{2 \lambda_2}$. Per $y = z^+$ gli insiemi di livello sono $\{ i : g_i > m + \sqrt t \}$, gli ultimi vertici nell'ordine. Per $y = z^-$ sono $\{ i : g_i < m - \sqrt t \}$, i primi vertici. Poiché $\varphi(S) = \varphi(\bar S)$, in entrambi i casi un insieme $\{v_1, \dots, v_j\}$ ha conduttanza al più $\sqrt{2 \lambda_2}$.
:::

::: lean thm:spc-cheeger
:::

Entrambe le disuguaglianze sono ottimali a meno di costanti. Per l'ipercubo $Q_d$ il primo membro è raggiunto: $\lambda_2 = 2/d$ e $\varphi = 1/d$. Per il ciclo $C_n$ con $n$ pari, $\lambda_2 = 1 - \cos(2\pi/n)$ è circa $2 \pi^2 / n^2$, mentre $\varphi = 2/n$ è circa $\sqrt{2 \lambda_2} / \pi$. Quindi la radice quadrata non si può eliminare (@exr:spc-cheeger-tight).

Per un grafo $k$-regolare senza pesi, $L_{\mathrm{sym}} = L / k$ e $\operatorname{vol} S = k \lvert S \rvert$. Quindi $\lambda_2(L_{\mathrm{sym}}) = \mu_2 / k$ e $\varphi(G) = h(G) / k$, con la connettività algebrica $\mu_2$ e l'espansione per archi $h(G)$ di D3. Il teorema diventa $\mu_2 / 2 \le h(G) \le \sqrt{2 k \mu_2}$, che è il caso $k$-regolare del @thm:gmx-cheeger. La sua prima metà vale per ogni grafo.

## La scansione

La dimostrazione fornisce un algoritmo, il **taglio a scansione**. Richiede $g = D^{-1/2} u$, dove $u$ è un autovettore di $L_{\mathrm{sym}}$, e la conduttanza di ogni insieme $\{v_1, \dots, v_j\}$.

::: algorithm alg:spc-sweep (Taglio a scansione)
1. $u \leftarrow$ un autovettore di $L_{\mathrm{sym}}$ per $\lambda_2$, e $g_i \leftarrow u_i / \sqrt{d_i}$
2. ordina i vertici in modo che $g_{v_1} \le \dots \le g_{v_n}$
3. $\mathit{cut} \leftarrow 0$, $\mathit{vol} \leftarrow 0$
4. per $j = 1, \dots, n - 1$:
5. | $\mathit{cut} \leftarrow \mathit{cut} + d_{v_j} - 2 w(v_j, \{v_1, \dots, v_{j - 1}\})$, $\mathit{vol} \leftarrow \mathit{vol} + d_{v_j}$
6. | $\varphi_j \leftarrow \mathit{cut} / \min(\mathit{vol}, \operatorname{vol} V - \mathit{vol})$
7. restituisci l'insieme $\{v_1, \dots, v_j\}$ di $\varphi_j$ più piccolo
:::

La riga 5 aggiunge $v_j$ all'insieme. I suoi archi verso l'insieme smettono di essere tagliati, e gli altri archi iniziano a essere tagliati. Ogni arco è letto due volte, quindi le righe da 3 a 7 costano $O(n + \lvert E \rvert)$ operazioni dopo l'ordinamento. La funzione `Sweep` del pacchetto `spectral` esegue le righe da 2 a 7.

```go file=examples/C5/spectral/cuts.go region=spc-sweep
in := make([]bool, g.N)
cut, vol := 0.0, 0.0
phi = make([]float64, g.N-1)
for j, v := range order[:g.N-1] {
    inside := 0.0
    for t, u := range g.Nbr[v] {
        if in[u] {
            inside += g.Wt[v][t]
        }
    }
    in[v] = true
    cut += d[v] - 2*inside
    vol += d[v]
    phi[j] = cut / math.Min(vol, total-vol)
    if phi[j] < phi[best] {
        best = j
    }
}
```

La @fig:spc-cheeger esegue la scansione sul club di karate e su 100 grafi casuali. Sul club l'insieme di scansione migliore ha 18 membri, i 17 membri del club del responsabile più il membro 9, e conduttanza $10/76 = 0.1316$. Le stime del teorema sono $\lambda_2 / 2 = 0.0661$ e $\sqrt{2 \lambda_2} = 0.5143$. L'insieme di scansione è migliore della partizione per segno, con conduttanza $0.1515$, e la partizione scelta dai membri, con $0.1467$. Sul grafo della @fig:spc-cuts la scansione trova i due gruppi, con conduttanza $1/11 = \varphi(G)$.

::: figure fig:spc-cheeger {fig=c5-spc-cheeger width=0.95}
Nel primo riquadro: la conduttanza degli insiemi $\{v_1, \dots, v_j\}$ della scansione sul club di karate, con il valore minimo $0.1316$ all'insieme di 18 membri, e le stime di Cheeger $0.0661$ e $0.5143$ come linee tratteggiate. Nel secondo riquadro: 100 grafi connessi simulati su 10 vertici, ogni coppia unita con probabilità 0.4 da un arco di peso uniforme su $[0.1, 1]$ (seme 20261909). La conduttanza $\varphi(G)$ (punti pieni) e quella del miglior insieme di scansione (punti vuoti) in funzione di $\lambda_2$, tra le curve $\lambda / 2$ e $\sqrt{2 \lambda}$. La scansione trova $\varphi(G)$ in 62 grafi ed è al più $1.5055$ volte $\varphi(G)$ in tutti.
:::

I grafi casuali stanno con margine dentro le stime. Il più piccolo rapporto tra $\varphi(G)$ e $\lambda_2 / 2$ è $1.1385$, e la scansione è ben lontana da $\sqrt{2 \lambda_2}$. Il teorema è una stima per il caso peggiore. Sui grafi in cui si usa il clustering, la scansione è spesso vicina al miglior insieme, e costa un autovettore e un ordinamento, mentre la ricerca di $\varphi(G)$ è NP-difficile.

Questo capitolo non ha trattato tre domande: come scegliere il grafo dalla teoria, come si comporta il clustering spettrale al crescere del numero di punti, e come si estende la disuguaglianza di Cheeger a $k$ gruppi. Il tutorial di von Luxburg [@vonluxburg2007] esamina le prime due. Il libro di Chung [@chung1997] tratta in profondità la conduttanza e gli autovalori dei grafi.

::: check chk:spc-cheeger
1. Dimostra che $\varphi(S) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$.
2. Perché la dimostrazione del @thm:spc-cheeger deve traslare $g$ dalla mediana pesata $m$ prima di scomporlo in $z^+$ e $z^-$?
3. Un grafo ha $\lambda_2(L_{\mathrm{sym}}) = 0.02$. Cosa dice la disuguaglianza di Cheeger su $\varphi(G)$?
:::
