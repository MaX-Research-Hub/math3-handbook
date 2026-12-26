---
title: Indeterminazione su gruppi finiti
source: content/N8-fourier-analysis/11-uncertainty/06-uncp-finite.md
source_hash: "a2fe1280"
translator: agent
reviewed_by: ""
---

Su un gruppo finito la dimensione naturale di una funzione è il numero di punti in cui non è $0$. Per $f : \mathbb{Z}/N\mathbb{Z} \to \mathbb{C}$ sia $\operatorname{supp} f = \{ j : f(j) \ne 0 \}$. Usiamo la trasformata della @def:fagr-fourier,
$$ \hat f(k) = \frac1N \sum_{j=0}^{N-1} f(j) \, e^{-2\pi i jk/N} , \qquad f(j) = \sum_{k=0}^{N-1} \hat f(k) \, e^{2\pi i jk/N} . $$ {#eq:uncp-dft}
Un fattore costante davanti alla trasformata non ne cambia il supporto, quindi i risultati di questa sezione valgono per ogni normalizzazione.

::: theorem thm:uncp-donoho-stark (Disuguaglianza di Donoho-Stark) {lean="none: Mathlib has no Donoho-Stark inequality"}
Sia $f : \mathbb{Z}/N\mathbb{Z} \to \mathbb{C}$ con $f \ne 0$. Allora
$$ |\operatorname{supp} f| \cdot |\operatorname{supp} \hat f| \ge N . $$ {#eq:uncp-donoho-stark}
:::

::: proof
Per la disuguaglianza triangolare nell'@eq:uncp-dft,
$$ \max |f| \le |\operatorname{supp} \hat f| \, \max |\hat f| , \qquad \max |\hat f| \le \frac1N |\operatorname{supp} f| \, \max |f| . $$
Sostituisci la seconda maggiorazione nella prima e dividi per $\max |f| > 0$.
:::

::: proposition prop:uncp-subgroups (I sottogruppi danno l'uguaglianza) {lean="none: a computation of supports on a cyclic group; Mathlib has no supports of transforms on finite groups"}
Sia $d$ un divisore di $N$, sia $H = \{0, d, 2d, \dots, N - d\}$ e siano $a, m \in \mathbb{Z}/N\mathbb{Z}$. La funzione $f(j) = e^{2\pi i jm/N} \, \mathbf{1}_H(j - a)$ ha $|\operatorname{supp} f| = \frac Nd$ e $|\operatorname{supp} \hat f| = d$.
:::

::: proof
Per $a = m = 0$, $\hat f(k) = \frac1N \sum_{l=0}^{N/d - 1} e^{-2\pi i lk/(N/d)}$. Questa somma geometrica vale $\frac Nd$ se $\frac Nd$ divide $k$, e $0$ altrimenti. Quindi $\hat f$ vale $\frac1d$ sui $d$ multipli di $\frac Nd$. Una traslazione di $f$ moltiplica $\hat f$ per una funzione di modulo $1$, e il fattore $e^{2\pi i jm/N}$ trasla $\hat f$ di $m$. Nessuna delle due operazioni cambia la dimensione di un supporto.
:::

La @fig:uncp-finite mostra tre funzioni su $\mathbb{Z}/12\mathbb{Z}$. Per il sottogruppo $\{0, 3, 6, 9\}$ il prodotto è $4 \cdot 3 = 12$. Per $\{0, 1\}$ è $2 \cdot 11 = 22$, poiché $1 + e^{-2\pi i k/12} = 0$ solo per $k = 6$. Per $\{0, 1, 2\}$ è $3 \cdot 10 = 30$, con gli zeri $k = 4$ e $k = 8$.

::: figure fig:uncp-finite {fig=n8-uncp-finite width=0.95}
I supporti di $f$ (riga in alto) e di $\hat f$ (riga in basso) su $\mathbb{Z}/12\mathbb{Z}$, per le indicatrici di $\{0, 3, 6, 9\}$, $\{0, 1\}$ e $\{0, 1, 2\}$. I punti pieni sono i punti del supporto. I prodotti sono $12$, $22$ e $30$.
:::

Se $N = p$ è primo, gli unici sottogruppi sono $\{0\}$ e l'intero gruppo, e vale un risultato più forte. Tao dimostrò nel 2005 che ogni $f \ne 0$ su $\mathbb{Z}/p\mathbb{Z}$ soddisfa $|\operatorname{supp} f| + |\operatorname{supp} \hat f| \ge p + 1$ [@tao2005]. La dimostrazione usa un teorema di Chebotarev sui minori della matrice $(e^{2\pi i jk/p})$, che qui non dimostriamo. Per $N$ composto l'enunciato è falso: su $\mathbb{Z}/12\mathbb{Z}$ il sottogruppo di prima dà $4 + 3 = 7 < 13$.

## Ricostruire un segnale sparso

Supponi di conoscere $\hat f$ tranne che in $m$ frequenze perse, e che $f$ abbia al più $n$ valori non nulli, in posizioni sconosciute. Se $2nm < N$, allora $f$ è determinata. Siano $f_1$ e $f_2$ due soluzioni e sia $u = f_1 - f_2$. Allora $|\operatorname{supp} u| \le 2n$ e $|\operatorname{supp} \hat u| \le m$. Quindi $u \ne 0$ darebbe $2nm \ge N$. Donoho e Stark usarono questo fatto per spiegare perché un segnale con pochi impulsi può essere ricostruito da dati incompleti [@donohostark1989]. Il ragionamento mostra che $f$ è unica, ma non dà un modo rapido per trovarla.

::: algorithm alg:uncp-supports (Supporti su $\mathbb{Z}/N\mathbb{Z}$)
1. in ingresso i valori $f(0), \dots, f(N - 1)$ e una tolleranza $\tau > 0$
2. Calcola $\hat f(k)$ per $k = 0, \dots, N - 1$ con l'@eq:uncp-dft
3. Restituisci gli insiemi $\{ j : |f(j)| > \tau \}$ e $\{ k : |\hat f(k)| > \tau \}$
:::

```go file=examples/N8/uncertainty/uncertainty.go region=supports
n := len(f)
for k := range f {
    var c complex128
    for j, y := range f {
        c += y * cmplx.Exp(complex(0, -2*math.Pi*float64(j*k%n)/float64(n)))
    }
    if cmplx.Abs(f[k]) > tau {
        s = append(s, k)
    }
    if cmplx.Abs(c)/float64(n) > tau {
        t = append(t, k)
    }
}
return s, t
```

Gli errori di arrotondamento trasformano uno $0$ in un piccolo numero non nullo, quindi la tolleranza è necessaria. Con $\tau = 10^{-9}$ il programma trova i supporti della @fig:uncp-finite. Per $N = 7$ esamina tutte le $2^7 - 1$ funzioni indicatrici di insiemi non vuoti. La somma minima delle due dimensioni è $8 = p + 1$.

::: check chk:uncp-finite
1. Quali funzioni $f$ su $\mathbb{Z}/N\mathbb{Z}$ hanno $|\operatorname{supp} f| = 1$? Qual è $\operatorname{supp} \hat f$?
2. Una funzione su $\mathbb{Z}/12\mathbb{Z}$ può avere supporti di dimensioni $3$ e $3$?
3. Un segnale di lunghezza $1000$ ha al più $10$ valori non nulli. Quante frequenze possono essere perse?
:::
