---
title: Equidistribuzione
source: content/N10-dynamical-systems/11-ergodic-basics/04-erg-weyl.md
source_hash: "0423902b"
translator: agent
reviewed_by: ""
---

Poni $x = 0$ nel @thm:erg-rotation. I punti $n\alpha \bmod 1$ riempiono la circonferenza in modo uniforme, come mostra la @fig:erg-rotation per l'$\alpha$ aureo. Dieci punti la dividono in archi di tre lunghezze, $0.0557$, $0.0902$ e $0.1459$, e la più grande è la somma delle altre due. Duecento punti lasciano archi di $0.0031$, $0.0050$ e $0.0081$. Nessun arco è molto più lungo degli altri, e ogni arco della circonferenza riceve la sua quota di punti.

::: figure fig:erg-rotation {fig=n10-erg-rotation panels=2 width=1.0}
I punti $k\alpha \bmod 1$, $\alpha = \frac{\sqrt5 - 1}{2}$, sulla circonferenza. (a)~$k = 0, \ldots, 9$, etichettati con $k$; gli archi tra punti consecutivi hanno le tre lunghezze $0.0557$, $0.0902$ e $0.1459$. (b)~$k = 0, \ldots, 199$; gli archi hanno lunghezze $0.0031$, $0.0050$ e $0.0081$.
:::

::: definition def:erg-equidistributed (Successione equidistribuita)
Una successione $x_1, x_2, \ldots$ in $[0, 1)$ è **equidistribuita** quando per ogni $0 \le a < b \le 1$
$$ \frac{\#\{ n \le N : a \le x_n < b \}}{N} \to b - a \qquad (N \to \infty) . $$
Una successione reale è equidistribuita modulo $1$ quando lo sono le sue parti frazionarie.
:::

::: theorem thm:erg-weyl (Criterio di Weyl)
Per una successione $x_1, x_2, \ldots$ in $[0, 1)$ sono equivalenti.
1. La successione è equidistribuita.
2. $\frac1N \sum_{n=1}^N \varphi(x_n) \to \int_0^1 \varphi \, dx$ per ogni $\varphi \in C(\mathbb{S})$.
3. $\frac1N \sum_{n=1}^N e^{2\pi i k x_n} \to 0$ per ogni intero $k \ne 0$.
:::

::: proof
(1) implica (2). Per il @thm:heine-cantor, $\varphi$ è uniformemente continua su $[0, 1]$. Dato $\varepsilon > 0$, scegli $m$ tale che $|\varphi(x) - \varphi(y)| < \varepsilon$ quando $|x - y| \le 1/m$. La funzione a gradini $g$ uguale a $\varphi(j/m)$ su $[j/m, (j+1)/m)$ soddisfa $|\varphi - g| < \varepsilon$. Per (1) e la linearità, le medie di $g$ lungo la successione tendono a $\int_0^1 g \, dx$, che dista meno di $\varepsilon$ da $\int_0^1 \varphi \, dx$. Quindi le medie di $\varphi$ da un certo punto in poi distano al più $2\varepsilon$ da $\int_0^1 \varphi \, dx$.

(2) implica (3). Usa (2) per $\cos 2\pi k x$ e $\sin 2\pi k x$, i cui integrali sono $0$.

(3) implica (1). Per (3) e la linearità, (2) vale per ogni polinomio trigonometrico. Il ragionamento di densità del @thm:erg-rotation lo estende a ogni $\varphi \in C(\mathbb{S})$. Fissa ora $0 \le a < b \le 1$ e $\delta > 0$. Sulla circonferenza esistono funzioni continue $g^- \le \mathbf{1}_{[a, b)} \le g^+$, lineari su archi brevi, come segue. Poni $g^+ = 1$ su $[a, b]$ e $0$ a distanza $\ge \delta$ da $[a, b]$. Poni $g^- = 1$ su $[a + \delta, b - \delta]$ e $0$ fuori da $(a, b)$. Poni $g^- = 0$ quando $b - a \le 2\delta$. Allora $\int g^+ \le b - a + \delta$ e $\int g^- \ge b - a - 2\delta$. La frequenza in (1) sta tra le medie di $g^-$ e di $g^+$, quindi i suoi limiti appartengono a $[b - a - 2\delta, b - a + \delta]$, per ogni $\delta$.
:::

Per l'@eq:erg-rotation-sum, in valore assoluto, le somme in (3) per $x_n = n\alpha$ sono al più $1/(N |\sin \pi k \alpha|)$. Quindi $n\alpha$ è equidistribuita modulo $1$ per ogni $\alpha$ irrazionale: è il teorema di Bohl, Sierpiński e Weyl. Per $\alpha = p/q$ razionale non lo è: tutti i punti stanno in $\{0, \frac1q, \ldots, \frac{q-1}q\}$.

Quanto è uniforme il modo in cui una successione finita riempie $[0, 1)$? La discrepanza a stella di $x_1, \ldots, x_N$ è
$$ D_N^* = \sup_{0 < t \le 1} \Bigl| \frac{\#\{ n \le N : x_n < t \}}{N} - t \Bigr| . $$ {#eq:erg-discrepancy}
Una successione è equidistribuita se e solo se $D_N^* \to 0$. La funzione di conteggio è monotona in $t$, quindi basta controllare $t = j/m$ per un $m$ fissato, con un errore di $1/m$. Per calcolare $D_N^*$ basta ordinare i punti. Siano $x_{(1)} \le \cdots \le x_{(N)}$ i punti ordinati. Tra due di essi il conteggio è costante e $t$ cresce, quindi l'estremo superiore è nei punti stessi:
$$ D_N^* = \max_{1 \le i \le N} \max\Bigl( \frac iN - x_{(i)} , \ x_{(i)} - \frac{i - 1}N \Bigr) . $$ {#eq:erg-sorted}
Ogni massimo interno è almeno $\frac1{2N}$, quindi vale sempre $D_N^* \ge \frac1{2N}$, con l'uguaglianza per i punti medi $x_{(i)} = \frac{2i - 1}{2N}$.

::: algorithm alg:erg-discrepancy (Discrepanza a stella con l'ordinamento)
1. In ingresso: punti $x_1, \ldots, x_N$ in $[0, 1)$.
2. Ordina i punti: $x_{(1)} \le \cdots \le x_{(N)}$.
3. Poni $D \leftarrow 0$; per $i = 1, \ldots, N$: $D \leftarrow \max\bigl(D, \frac iN - x_{(i)}, x_{(i)} - \frac{i-1}N\bigr)$.
4. In uscita: $D$.
:::

La funzione `Discrepancy` del pacchetto `ergodic` segue l'algoritmo, in $O(N \log N)$ passi.

```go file=examples/N10/ergodic/ergodic.go region=discrepancy
s := append([]float64(nil), xs...)
sort.Float64s(s)
n := float64(len(s))
d := 0.0
for i, x := range s { // x is x_(i+1)
    d = math.Max(d, math.Max(float64(i+1)/n-x, x-float64(i)/n))
}
return d
```

Con un arco vuoto lungo la discrepanza è grande. Se nessun punto cade in un arco di lunghezza $g$ tra $x_{(i)}$ e $x_{(i+1)}$, la differenza nell'@eq:erg-discrepancy varia di $g$ lungo l'arco, quindi è almeno $g/2$ a un estremo. L'arco che passa per $0$ dà la stessa minorazione, poiché $D_N^* \ge \max(x_{(1)}, 1 - x_{(N)})$. Quindi $D_N^* \ge g_{\max}/2$. Per il teorema delle tre distanze (@prop:rotn-three-distance), i punti $k\alpha$, $k = 0, \ldots, N - 1$, dividono la circonferenza in archi di al più tre lunghezze. Per l'$\alpha$ aureo e ogni $N \le 3000$ i test controllano questo teorema e $D_N^* \ge g_{\max}/2$. Controllano anche l'@eq:erg-sorted con la definizione, per $\alpha = \sqrt2$.

Per l'$\alpha$ aureo e $k = 0, \ldots, N - 1$ il codice dà $D_N^* = 0.10983$, $0.020776$, $0.0013475$, $0.00029076$ e $0.000026133$ per $N = 10, 10^2, \ldots, 10^5$. Il rapporto $N D_N^* / \log N$ resta tra $0.19$ e $0.48$. Per $\alpha = \sqrt2$ e $N = 10^5$ vale $0.000028207$. La @fig:erg-weyl parte da $n = 1$ invece che da $0$, e questo dà $3.01 \times 10^{-5}$ per l'$\alpha$ aureo a $N = 10^5$. Una maggiorazione $D_N^* \le C \log N / N$ vale per ogni $\alpha$ la cui frazione continua ha quozienti parziali limitati [@kuipers1974, Capitolo 2].

::: figure fig:erg-weyl {fig=n10-erg-weyl panels=1 width=1.0}
La discrepanza a stella $D_N^*$ di $x_1, \ldots, x_N$ in funzione di $N$ con assi logaritmici. Le successioni sono $n\alpha$ e $n^2\alpha$ modulo $1$ con $\alpha = \frac{\sqrt5 - 1}2$, e le parti frazionarie di $\sqrt n$. Le rette tratteggiate sono $1/N$ e $1/\sqrt N$. A $N = 10^5$ i tre valori sono $3.01 \times 10^{-5}$, $0.0016006$ e $0.00316$.
:::

La @fig:erg-weyl confronta tre successioni. La successione $n^2 \alpha$ è equidistribuita modulo $1$ per $\alpha$ irrazionale, e ne diamo un'idea. La disuguaglianza di van der Corput maggiora $|\frac1N \sum_{n \le N} u_n|^2$, per $|u_n| \le 1$, con medie su $h \le H$ di $\frac1N \sum_n u_{n+h} \overline{u_n}$, più un termine dell'ordine di $1/H$. Con $u_n = e^{2\pi i k n^2 \alpha}$ i prodotti sono $e^{2\pi i k (2hn\alpha + h^2 \alpha)}$, una successione lineare in $n$. Le loro medie tendono a $0$ per il caso di $n\alpha$, e ne segue (3) del @thm:erg-weyl. I dettagli sono in [@kuipers1974, Capitolo 1].

Le parti frazionarie di $\sqrt n$ sono anche loro equidistribuite, per un conteggio tra quadrati consecutivi (@exr:erg-sqrt-n). Nella @fig:erg-weyl la loro discrepanza decresce come $1/\sqrt N$, con $\sqrt N D_N^*$ tra $0.8$ e $1.1$, molto più lentamente che per $n\alpha$. I valori di $\sqrt n - m$ per $m^2 \le n < (m + 1)^2$ percorrono $[0, 1)$ una volta, ma ogni giro comincia da $0$. I $\lfloor \sqrt N \rfloor$ quadrati perfetti danno punti in $0$, quindi $D_N^* \ge \lfloor \sqrt N \rfloor / N$, e la $D_N^*$ calcolata è uguale a questa minorazione per $N = 10, 10^2, \ldots, 10^5$. L'equidistribuzione non dice niente sulla rapidità.

::: check chk:erg-weyl
1. Calcola $D_3^*$ per i punti $0$, $\frac13$, $\frac23$ usando l'@eq:erg-sorted.
2. La successione $x_n = \frac1n$ è equidistribuita? Verifica la condizione 3 del @thm:erg-weyl.
3. Perché l'@eq:erg-sorted non chiede che i punti siano distinti?
:::
