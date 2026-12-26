---
title: Applicazioni
source: content/N10-dynamical-systems/11-ergodic-basics/05-erg-applications.md
source_hash: "e9ede868"
translator: agent
reviewed_by: ""
---

Le potenze di $2$ iniziano con $2, 4, 8, 16, 32, 64, 128, 256, 512, 1024$. Le loro cifre iniziali non sono distribuite uniformemente: la @fig:erg-benford le conta per $n \le 1000$, e la cifra $1$ è all'inizio $301$ volte, la cifra $9$ solo $45$ volte.

::: figure fig:erg-benford (Legge di Benford) {fig=n10-erg-benford panels=1 width=1.0}
Le frequenze delle cifre iniziali $d$ di $2^n$, $n = 1, \ldots, 1000$, come barre, e i numeri $\log_{10}(1 + 1/d)$ come punti. I conteggi sono $301, 176, 125, 97, 79, 69, 56, 52, 45$, ognuno a distanza minore di $0.0025 \cdot 1000$ da $1000 \log_{10}(1 + 1/d)$.
:::

::: definition def:erg-benford (Legge di Benford)
Una successione di numeri positivi **segue la legge di Benford** quando, per ogni $d = 1, \ldots, 9$, la frazione dei suoi primi $N$ termini con cifra decimale iniziale $d$ tende a $\log_{10}(1 + 1/d)$ per $N \to \infty$.
:::

La somma dei numeri $\log_{10}(1 + 1/d)$ è $\log_{10} 10 = 1$. Sono $0.30103$, $0.17609$, $0.12494$, $0.09691$, $0.07918$, $0.06695$, $0.05799$, $0.05115$ e $0.04576$.

::: proposition prop:erg-benford (Cifre iniziali delle potenze di due)
La successione $2^n$, $n \ge 1$, segue la legge di Benford.
:::

::: proof
Scrivi $2^n = 10^{m + s}$ con $m$ intero e $s = n \log_{10} 2 \bmod 1$. La cifra iniziale di $2^n$ è la parte intera di $10^s$, quindi è $d$ se e solo se $\log_{10} d \le s < \log_{10}(d + 1)$. Il numero $\log_{10} 2$ è irrazionale: da $\log_{10} 2 = p/q$ con $p, q \ge 1$ seguirebbe $2^q = 10^p$, ma $5$ divide $10^p$ e non $2^q$. Quindi $n \log_{10} 2$ è equidistribuita modulo $1$ (@sec:erg-weyl), e la frazione degli $n \le N$ con $s$ in $[\log_{10} d, \log_{10}(d + 1))$ tende alla lunghezza di questo intervallo.
:::

La dimostrazione suggerisce due modi di contare, e il pacchetto li confronta. Uno conserva il valore esatto di $2^n$; l'altro legge la cifra da $n \log_{10} 2$ in virgola mobile.

::: algorithm alg:erg-benford (Cifre iniziali delle potenze di due)
1. In ingresso: un numero $N$.
2. Metodo esatto: scrivi $2^n$ in blocchi, in base $10^9$; per $n = 1, \ldots, N$ raddoppialo con i riporti, e leggi la cifra iniziale dal blocco più alto.
3. Con i logaritmi: per $n = 1, \ldots, N$ poni $s \leftarrow n \log_{10} 2 \bmod 1$, e conta la cifra $\lfloor 10^s \rfloor$.
4. In uscita: le due tabelle di conteggi, da confrontare.
:::

La funzione `LeadingDigits` del pacchetto `ergodic` è il metodo esatto.

```go file=examples/N10/ergodic/ergodic.go region=benford
var c [10]int
limbs := []uint64{1}
for n := 1; n <= N; n++ {
    carry := uint64(0)
    for i, v := range limbs {
        v = 2*v + carry
        limbs[i], carry = v%1e9, v/1e9
    }
    if carry > 0 {
        limbs = append(limbs, carry)
    }
    top := limbs[len(limbs)-1] // 1 <= top < 10^9
    for top >= 10 {
        top /= 10
    }
    c[top]++
}
return c
```

Per $N = 10^5$ i conteggi sono $30102$, $17611$, $12492$, $9692$, $7919$, $6695$, $5797$, $5116$ e $4576$, da confrontare con $10^5 \log_{10}(1 + 1/d)$ e i valori dati sopra. Il test confronta i blocchi con il pacchetto `math/big` di Go per $N = 2000$, e i due metodi tra loro per $N = 10^5$. Il metodo dei logaritmi nasconde una trappola. Per $n = 1, 2, 3$ la potenza $2^n$ è fatta di una sola cifra, quindi $s$ è esattamente uguale a $\log_{10} d$, e l'arrotondamento può rendere $10^s$ un po' minore di $d$. Per $4 \le n \le 10^5$ la parte frazionaria dista sempre almeno $1.66 \times 10^{-6}$ da ogni $\log_{10} d$, ben più dell'errore di arrotondamento di circa $10^{-11}$.

Lo stesso ragionamento dimostra di più. Un omeomorfismo della circonferenza (@def:rotn-circle-homeomorphism) con numero di rotazione irrazionale può non essere coniugato a una rotazione, come mostra l'esempio di Denjoy nel Capitolo 6. Le sue medie però si comportano bene lo stesso.

::: theorem thm:erg-circle-homeo (Omeomorfismi della circonferenza)
Un omeomorfismo $f$ della circonferenza con numero di rotazione irrazionale $\rho$ è unicamente ergodico.
:::

::: proof
Sia $h$ la semiconiugazione del @thm:rotn-poincare, con $h \circ f = R_\rho \circ h$, e sia $J$ un integrale invariante di $f$. Per $\psi \in C(\mathbb{S})$ poni $K(\psi) = J(\psi \circ h)$. Allora $K$ è lineare e positivo, $K(1) = 1$, e $K(\psi \circ R_\rho) = J(\psi \circ h \circ f) = K(\psi)$. Per il @thm:erg-rotation, $K(\psi) = \int_0^1 \psi \, dt$.

Resta da stringere una data $\varphi \in C(\mathbb{S})$ tra due funzioni del tipo $\psi \circ h$. Le fibre $h^{-1}(t)$ sono punti e archi chiusi, a due a due disgiunti, quindi al più una quantità numerabile di queste sono archi. Fissa $\varepsilon > 0$, e scegli $\delta > 0$ tale che $|\varphi(x) - \varphi(y)| < \varepsilon$ ogni volta che $x$ e $y$ distano al più $\delta$. Sia $m \ge 2$, e scegli $c$ in modo che i punti $s_j = c + j/m$, $0 \le j < m$, abbiano fibre $\{x_j\}$ ridotte a un punto. Poiché $h$ ha un sollevamento non decrescente, la controimmagine dell'arco $[s_j, s_{j+1}]$ è l'arco $I_j$ da $x_j$ a $x_{j+1}$. Questi $m$ archi coprono la circonferenza e hanno in comune solo gli estremi, quindi meno di $1/\delta$ di questi archi sono più lunghi di $\delta$.

Siano $M_j^+$ e $M_j^-$ il massimo e il minimo di $\varphi$ su $I_j$. Allora $M_j^+ - M_j^- < \varepsilon$, tranne per meno di $1/\delta$ valori di $j$, dove è al più $2\|\varphi\|$. Prendi $\psi^+$ lineare a tratti, uguale a $M_j^+$ su $[s_j + \eta, s_{j+1} - \eta]$ e a $\max(M_{j-1}^+, M_j^+)$ in $s_j$, con $\eta > 0$ abbastanza piccolo che $\int_0^1 \psi^+ \, dt \le \frac1m \sum_j M_j^+ + \frac\varepsilon2$. Allora $\psi^+ \ge M_j^+$ su $[s_j, s_{j+1}]$, quindi $\psi^+ \circ h \ge \varphi$ su ogni $I_j$, cioè dappertutto. Costruisci $\psi^-$ nello stesso modo dagli $M_j^-$, in modo che $\psi^- \circ h \le \varphi$. Per la positività di $J$,
$$ \int_0^1 \psi^- \, dt \le J(\varphi) \le \int_0^1 \psi^+ \, dt , \qquad \int_0^1 (\psi^+ - \psi^-) \, dt \le \varepsilon + \frac{2\|\varphi\|}{m \delta} + \varepsilon . $$
Per $m$ grande il secondo membro è minore di $3\varepsilon$. Gli estremi non dipendono da $J$, quindi $J(\varphi)$ è determinato.
:::

Per la rotazione stessa, ogni orbita visita un arco $[a, b)$ con frequenza $b - a$, per la @sec:erg-weyl, e la discrepanza dà una stima dell'errore. Per l'$\alpha$ aureo, $x = 0$ e $N = 10^5$, $N D_N^* = 2.6133$, quindi il numero di punti nell'arco differisce dalla sua quota $10^5 (b - a)$ al più di $5.23$.

::: check chk:erg-applications
1. Quale cifra iniziale ha $2^{10}$, e in quale intervallo cade $10 \log_{10} 2 \bmod 1$?
2. La successione $3^n$ segue la legge di Benford? E $10^n$?
3. Nella dimostrazione del @thm:erg-circle-homeo, perché al più una quantità numerabile di fibre $h^{-1}(t)$ sono archi?
:::
