---
title: La famiglia quadratica
source: content/N10-dynamical-systems/13-julia-sets/01-jul-quadratic.md
source_hash: "5ba2169f"
translator: agent
reviewed_by: ""
---

Il piano $\mathbb{R}^2$ è l'insieme $\mathbb{C}$ dei numeri complessi $z = x + iy$, con modulo $|z| = \sqrt{x^2 + y^2}$ come lunghezza. Le regole $|zw| = |z|\,|w|$ e $|z + w| \le |z| + |w|$ bastano per tutta questa sezione. La distanza tra $z$ e $w$ è $|z - w|$, quindi gli aperti, i chiusi, gli insiemi compatti e le applicazioni continue di $\mathbb{C}$ sono quelli di $\mathbb{R}^2$. Scrivi $D_R = \{ z : |z| \le R \}$ per il disco chiuso di raggio $R$ centrato in $0$.

::: definition def:jul-quadratic-family (La famiglia quadratica)
Per $c \in \mathbb{C}$ sia $f_c(z) = z^2 + c$, un'applicazione di $\mathbb{C}$ in se stesso. Le applicazioni $f_c$ con $c \in \mathbb{C}$ formano la **famiglia quadratica**. Quando $c$ è fissato scriviamo $f$ al posto di $f_c$.
:::

La derivata $f'(z) = 2z$ è un polinomio, calcolato con le stesse regole dei polinomi reali. Si annulla solo in $0$, il punto critico di $f$, e il valore critico è $f(0) = c$. Ogni punto $w$ ha le controimmagini $\pm\sqrt{w - c}$. Sono due punti, tranne per $w = c$, la cui unica controimmagine è $0$. Quindi $f$ è due a uno tranne nel punto critico, e per questo $0$ avrà un ruolo speciale in tutto il capitolo.

Perché solo $z^2 + c$? Perché ogni polinomio di secondo grado si comporta come uno di questi, dopo una traslazione e un cambio di scala.

::: proposition prop:jul-normal-form (Forma normale)
Sia $p(z) = \alpha z^2 + \beta z + \gamma$ con $\alpha \ne 0$. Esiste uno e un solo $c$ per cui un'applicazione affine $h(z) = az + b$ con $a \ne 0$ soddisfa $h \circ p = f_c \circ h$: è $c = \alpha\gamma + \beta/2 - \beta^2/4$, con $a = \alpha$ e $b = \beta/2$.
:::

::: proof
Vale $h(p(z)) = a\alpha z^2 + a\beta z + a\gamma + b$ e $f_c(h(z)) = a^2 z^2 + 2ab z + b^2 + c$. Le due espressioni coincidono per ogni $z$ se e solo se $a\alpha = a^2$, $a\beta = 2ab$ e $a\gamma + b = b^2 + c$. Poiché $a \ne 0$, questo significa $a = \alpha$, $b = \beta/2$ e $c = \alpha\gamma + \beta/2 - \beta^2/4$. Quindi $c$ e $h$ sono unici.
:::

L'applicazione $h$ è una coniugazione (@def:orb-conjugacy) da $p$ a $f_c$. Manda orbite in orbite, punti fissi in punti fissi e orbite limitate in orbite limitate. Due applicazioni $f_c$ e $f_{c'}$ con $c \ne c'$ non sono mai coniugate da un'applicazione affine, poiché tutte e due sono della forma $p$ e $c$ è unico.

## Il raggio di fuga

Quasi tutte le orbite di $f$ vanno all'infinito, e in fretta. Il teorema seguente dice quanto deve essere lontano un punto perché questo sia certo.

::: theorem thm:jul-escape (Fuga)
Sia $R = \max(2, |c|)$.

1. Se $|z| > R$, allora $|f^n(z)| \ge (|z| - 1)^n |z|$ per ogni $n$, quindi $|f^n(z)| \to \infty$.
2. L'orbita di $z$ è limitata se e solo se $|f^n(z)| \le R$ per ogni $n \ge 0$.
3. L'insieme dei $z$ con orbita limitata è $\bigcap_{n \ge 0} f^{-n}(D_R)$. È compatto e non vuoto, e gli insiemi $f^{-n}(D_R)$ decrescono con $n$.
:::

::: proof
1. Sia $|z| > R$ e $k = |z| - 1$, quindi $k > 1$. Poiché $|c| \le R < |z|$,
$$ |f(z)| \ge |z|^2 - |c| \ge |z|^2 - |z| = k\,|z| > |z| . $$
Quindi $|f(z)| > R$ e $|f(z)| - 1 \ge k$. Per induzione $|f^n(z)| \ge k^n |z|$.
2. Se $|f^n(z)| > R$ per qualche $n$, allora la parte 1 vale per $f^n(z)$ e l'orbita è illimitata. Se $|f^n(z)| \le R$ per ogni $n$, l'orbita è limitata.
3. La prima affermazione è la parte 2 in altre parole. Per la parte 1, $|z| > R$ implica $|f(z)| > R$, quindi $f^{-1}(D_R) \subseteq D_R$. Con le controimmagini in $f^n$ questo diventa $f^{-n-1}(D_R) \subseteq f^{-n}(D_R)$. Ogni $f^{-n}(D_R)$ è chiuso, poiché $f^n$ è continua, quindi l'intersezione è un sottoinsieme chiuso di $D_R$, che è compatto per il @thm:heine-borel. Non è vuoto: le radici di $z^2 - z + c = 0$ sono punti fissi di $f$, e le loro orbite sono limitate.
:::

Il numero $R = \max(2, |c|)$ è il **raggio di fuga** di $f_c$. La parte 1 non dice soltanto che le orbite oltre questo raggio fuggono. A ogni passo il modulo viene moltiplicato almeno per $|z| - 1$, così cresce presto come una torre di quadrati, come per $z \mapsto z^2$ nell'@ex:orb-squaring.

::: example ex:jul-escape-i
Sia $c = i$, quindi $R = 2$. Il punto $z = 1$ ha orbita $1$, $1 + i$, $(1 + i)^2 + i = 3i$, e $|3i| > 2$. Fugge quindi al passo $2$, e la parte 1, usata per $3i$, dà $|f^{n+2}(1)| \ge 3 \cdot 2^n$. Il punto $z = 0$ ha orbita $0$, $i$, $-1 + i$, $-i$, $-1 + i$, $\ldots$, che non lascia mai $D_2$.
:::

## Il tasso di fuga

La crescita della parte 1 è quasi un elevamento al quadrato, e un limite la misura. Per $|z| \ge R$ vale $|c/z^2| \le 1/|z| \le \frac12$, quindi
$$ \bigl| \log |f(z)| - 2\log |z| \bigr| = \bigl| \log |1 + c/z^2| \bigr| \le \log 2 . $$
Se $|f^n(z)| \ge R$, dividi per $2^{n+1}$ e usa questa disuguaglianza per $f^n(z)$:
$$ \bigl| 2^{-n-1} \log |f^{n+1}(z)| - 2^{-n} \log |f^n(z)| \bigr| \le 2^{-n-1} \log 2 . $$
I secondi membri hanno somma finita, quindi il limite
$$ G_c(z) = \lim_{n \to \infty} 2^{-n} \log |f^n(z)| $$ {#eq:jul-escape-rate}
esiste per ogni $z$ la cui orbita lascia $D_R$, e la convergenza è uniforme per $|z| \ge R$. Poni $G_c = 0$ nei punti con orbita limitata. Allora $G_c(f(z)) = 2G_c(z)$, e $G_c > 0$ esattamente fuori dall'insieme delle orbite limitate. Per $|z| \ge R$ la somma dà $|G_c(z) - \log |z|| \le \log 2$, quindi lontano dall'origine $G_c$ è $\log |z|$ a meno di un errore limitato. Gli insiemi $\{ G_c \le t \}$ si stringono attorno all'insieme delle orbite limitate per $t \to 0$, e per $t$ grande sono vicini a dischi di raggio $e^t$. Le figure di questo capitolo tracciano le curve $|f^n(z)| = 2$. Quando $|c| \le 2$, la stessa disuguaglianza per $f^n(z)$ dà $0 \le G_c \le 2^{1-n} \log 2$ su queste curve, che quindi si avvicinano all'insieme delle orbite limitate quando $n$ cresce.

## Insiemi di Julia

::: definition def:jul-filled (Insieme di Julia pieno)
L'**insieme di Julia pieno** di $f_c$ è l'insieme $K_c$ dei punti $z$ la cui orbita $z, f_c(z), f_c^2(z), \ldots$ è limitata.
:::

::: definition def:jul-julia (Insieme di Julia)
L'**insieme di Julia** di $f_c$ è il bordo $J_c = \partial K_c$ (@def:tsp-boundary).
:::

Per il @thm:jul-escape, $K_c$ è compatto e non vuoto. Poiché $K_c$ è chiuso, $J_c = K_c \setminus \operatorname{int} K_c$ è contenuto in $K_c$. Nemmeno $J_c$ è vuoto. Altrimenti $K_c$ coinciderebbe con il suo interno, e sarebbe aperto e chiuso. Ma non è né vuoto né tutto $\mathbb{C}$, poiché è limitato, e $\mathbb{C}$ è connesso (@def:tcon-connected). Un punto $z$ sta in $J_c$ se e solo se ogni disco di centro $z$ contiene punti con orbita limitata e punti la cui orbita fugge. Quindi in $J_c$ basta una variazione minima del punto iniziale per cambiare il destino di un'orbita.

Il teorema dà l'algoritmo con cui si disegnano quasi sempre gli insiemi di Julia. Un punto della griglia si conta in $K_c$ se la sua orbita resta in $D_R$ per $n_{\max}$ passi. In altre parole, l'immagine mostra $f^{-n_{\max}}(D_R)$, che contiene $K_c$ e gli si avvicina quando $n_{\max}$ cresce.

::: algorithm alg:jul-escape (Tempo di fuga)
1. In ingresso: un parametro $c$, un punto $z$ e un numero massimo di passi $n_{\max}$.
2. Poni $R \leftarrow \max(2, |c|)$.
3. Per $n = 1, 2, \ldots, n_{\max}$ poni $z \leftarrow z^2 + c$; se $|z| > R$, fermati. In uscita: $n$ e «fugge».
4. In uscita: $n_{\max}$ e «resta».
:::

Per il @thm:jul-escape, una risposta «fugge» è sempre corretta, mentre una risposta «resta» è solo un'ipotesi. La funzione `Escape` del pacchetto Go `julia` segue l'algoritmo, ma confronta $|z|^2$ con $R^2$ per evitare una radice quadrata. La funzione `Grid` lo esegue su una griglia, e i suoi test controllano la circonferenza e il segmento della sezione successiva.

```go file=examples/N10/julia/julia.go region=escape
R2 := Radius(c) * Radius(c)
for n := 1; n <= nmax; n++ {
    z = z*z + c
    if real(z)*real(z)+imag(z)*imag(z) > R2 {
        return n, true
    }
}
return nmax, false
```

La @fig:jul-escape mostra le regioni $f^{-n}(D_2)$ per $c = -0.75 + 0.1i$. Ogni nuovo passo del tempo di fuga toglie uno strato, e le regioni si stringono attorno a $K_c$.

::: figure fig:jul-escape {fig=n10-jul-escape panels=1 width=1.0}
Le regioni $f^{-n}(D_2) = \{ z : |f^n(z)| \le 2 \}$ per $c = -0.75 + 0.1i$ e $n = 0, 1, 2, 3, 5, 10, 30$, più scure quando $n$ cresce; la prima è il disco $D_2$. Sono annidate, e $K_c$ è la loro intersezione.
:::

::: pitfall pit:jul-grid
La regione più scura nella @fig:jul-escape sembra una catena di macchie unite tra loro. Tuttavia l'orbita di $0$ per questo $c$ lascia $D_2$ al passo $33$, quindi $c$ sta fuori dall'insieme di Mandelbrot della @sec:jul-mandelbrot. Per il @thm:jul-dichotomy l'insieme $K_c$ è allora un insieme di Cantor, senza punti interni. Le regioni $f^{-n}(D_2)$ restano connesse fino a circa $n = 33$ e poi si spezzano in strozzature molto più sottili di una cella della griglia. Un'immagine di $f^{-n}(D_R)$ non può distinguere un insieme connesso da una polvere di punti vicina.
:::

::: check chk:jul-quadratic
1. Porta $p(z) = 2z^2 + 4z + 1$ nella forma $z^2 + c$.
2. Trova il raggio di fuga per $c = -3$. Dimostra che $z = 2.5$ fugge e $z = 2$ non fugge, benché tutti e due stiano in $D_R$.
3. Dimostra che $K_c$ è simmetrico rispetto a $0$, cioè $-K_c = K_c$.
:::
