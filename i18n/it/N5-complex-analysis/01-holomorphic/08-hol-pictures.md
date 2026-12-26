---
title: Immagini di funzioni complesse
source: content/N5-complex-analysis/01-holomorphic/08-hol-pictures.md
source_hash: "d8f68d47"
translator: agent
reviewed_by: ""
---

Il grafico di una funzione $\mathbb{C} \to \mathbb{C}$ vive in uno spazio di quattro dimensioni reali, quindi non possiamo disegnarlo. Due altre immagini funzionano bene. La prima disegna una griglia nel piano $z$ e la sua immagine nel piano $w$, come nella @fig:hol-opening. La seconda disegna le curve di livello di $u = \operatorname{Re} f$ e $v = \operatorname{Im} f$ nel piano $z$. Per le funzioni olomorfe entrambe le immagini mostrano quadratini che restano quasi quadrati e curve che si incontrano in angolo retto.

## Immagini di griglie

Una linea della griglia è un segmento $t \mapsto z_0 + t d$, e la sua immagine è la curva $t \mapsto f(z_0 + td)$. Per $f(z) = z^2$ e la retta verticale $x = a \neq 0$ otteniamo $u = a^2 - t^2$ e $v = 2at$, quindi l'immagine è la parabola $u = a^2 - v^2/4a^2$, che si apre verso sinistra. La retta orizzontale $y = b \neq 0$ va nella parabola $u = v^2/4b^2 - b^2$, che si apre verso destra. Nell'immagine del punto $a + bi$ le due parabole si incontrano in angolo retto, come fanno le due rette.

Per $f(z) = 1/z$ le immagini sono circonferenze. Scrivi $w = 1/z$, quindi $z = 1/w$, e poni $w = u + iv$. La retta $x = a$ con $a \neq 0$ è l'insieme dei punti dove $\operatorname{Re}(1/w) = u/(u^2 + v^2) = a$, cioè $u^2 + v^2 - u/a = 0$. Questa è la circonferenza di centro $1/(2a)$ e raggio $1/(2|a|)$, priva del punto $0$. Allo stesso modo la retta $y = b$ va nella circonferenza di centro $-i/(2b)$ passante per $0$. La @fig:hol-inversion mostra queste immagini. Sulla sfera di Riemann della @sec:hol-riemann-sphere il punto mancante è l'immagine di $\infty$, e il @thm:hol-stereographic-circles afferma che la retta e la circonferenza sono entrambe circonferenze sulla sfera.

::: figure fig:hol-inversion {fig=n5-hol-inversion width=0.85}
(a) Le rette $x = a$ e $y = b$ per $a, b = \pm\tfrac12, \pm1, \pm2$. (b) Le loro immagini mediante $z \mapsto 1/z$: circonferenze per $0$ con centri $1/(2a)$ sull'asse reale e $-i/(2b)$ sull'asse immaginario. La retta $x = \tfrac12$ va nella circonferenza $|w - 1| = 1$, e la retta $x = 2$ nella circonferenza $|w - \tfrac14| = \tfrac14$.
:::

Un programma disegna queste immagini per qualsiasi applicazione. Campiona ogni linea della griglia in molti punti, applica $f$ ai campioni e unisce le immagini con segmenti. Vicino a un punto dove $f$ non è definita, come $0$ per $1/z$, due immagini di campioni vicini possono trovarsi molto distanti, e il segmento tra loro sarebbe una linea falsa che attraversa l'immagine. Il programma interrompe lì la spezzata.

::: algorithm alg:hol-grid-image (Immagini delle linee della griglia)
1. dato $f$, un segmento da $a$ a $b$, un numero $n$ di passi e un limite $J$ per la lunghezza di un passo dell'immagine
2. per $k = 0, 1, \dots, n$
3. | calcola $z = a + (b - a) k / n$ e $w = f(z)$
4. | se $w$ non è finito, oppure l'ultimo punto del pezzo corrente dista da $w$ più di $J$, chiudi il pezzo corrente
5. | se $w$ è finito, aggiungi $w$ al pezzo corrente
6. restituisci i pezzi con almeno due punti
:::

Il ciclo dei passi da 2 a 5 è il seguente codice.

```go file=examples/N5/cplx/cplx.go region=sample
for k := 0; k <= n; k++ {
    z := a + (b-a)*complex(float64(k)/float64(n), 0)
    w := f(z)
    if !finite(w) || (len(cur) > 0 && cmplx.Abs(w-cur[len(cur)-1]) > jump) {
        if len(cur) > 1 {
            out = append(out, cur)
        }
        cur = nil
        if !finite(w) {
            continue
        }
    }
    cur = append(cur, w)
}
```

I test del pacchetto controllano le immagini di $x = 1$ mediante $z^2$ e $1/z$, e che l'immagine dell'asse immaginario mediante $1/z$ torni in due pezzi. Il pacchetto stima inoltre $u_x$, $u_y$, $v_x$ e $v_y$ con rapporti incrementali centrali e riporta il difetto $|u_x - v_y| + |u_y + v_x|$ dell'@eq:hol-cauchy-riemann. Con il passo $10^{-5}$ il difetto è inferiore a $10^{-8}$ per $z^2$, ed è $2$ per $\bar z$ in ogni punto.

## Curve di livello

La seconda immagine disegna le curve $u = c$ e $v = d$ per diverse costanti. Per $f(z) = z^2$ queste sono le iperboli $x^2 - y^2 = c$ e $2xy = d$, come nella @fig:hol-level-curves.

::: figure fig:hol-level-curves {fig=n5-hol-level-curves width=0.42}
Le curve di livello di $u = x^2 - y^2$ e di $v = 2xy$ per i livelli $0$, $\pm\tfrac12$, $\pm1$ e $\pm2$. Lontano da $0$ ogni curva $u = c$ incontra ogni curva $v = d$ in angolo retto. In $0$, dove la derivata $2z$ si annulla, gli insiemi di livello $u = 0$ (le bisettrici) e $v = 0$ (gli assi) si incontrano con angolo $\pi/4$.
:::

::: corollary cor:hol-orthogonal-levels (Le curve di livello si incontrano in angolo retto)
Sia $f = u + iv$ olomorfa su $U$, e sia $a \in U$ con $f'(a) \neq 0$. Allora i gradienti di $u$ e $v$ in $a$ sono ortogonali, non nulli e della stessa lunghezza $|f'(a)|$. Quindi le curve di livello di $u$ e $v$ per $a$ si incontrano in angolo retto.
:::

::: proof
Per l'@eq:hol-cauchy-riemann i gradienti sono $\nabla u = (u_x, u_y)$ e $\nabla v = (v_x, v_y) = (-u_y, u_x)$. Il loro prodotto scalare è $0$, ed entrambi hanno lunghezza $\sqrt{u_x^2 + u_y^2} = |f'(a)|$, che non è $0$. La curva di livello di una funzione per un punto è ortogonale al suo gradiente lì, per N2 (@cor:inv-level-set-graph e la @prop:tangent-space-kernel), quindi le due curve di livello si incontrano in angolo retto.
:::

::: lean cor:hol-orthogonal-levels
:::

Le due immagini mostrano un unico fatto. Un'applicazione olomorfa con $f'(a) \neq 0$ ruota tutte le direzioni in $a$ dello stesso angolo, quindi conserva gli angoli tra le curve. Il Capitolo 9 chiama queste applicazioni conformi.

::: check chk:hol-pictures
1. Trova l'immagine della retta $y = x$ mediante $z^2$ e mediante $1/z$.
2. Trova le curve di livello di $\operatorname{Re}(1/z)$ e $\operatorname{Im}(1/z)$ e controlla che si incontrino in angolo retto.
3. Che cosa disegna il programma dell'@alg:hol-grid-image per l'immagine dell'asse reale mediante $1/z$, campionata da $-1$ a $1$ con un numero pari di passi?
:::
