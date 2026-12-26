---
title: Regolarità
source: content/N10-dynamical-systems/03-stable-manifolds/03-stm-smoothness.md
source_hash: "5a71849c"
translator: agent
reviewed_by: ""
---

Il grafico del @thm:stm-unstable-manifold è di Lipschitz, ma un'applicazione di classe $C^1$ dovrebbe avere una varietà instabile di classe $C^1$, tangente a $E^u$ in $p$. Per dimostrarlo facciamo agire $f$ non solo sui punti, ma anche sui piani tangenti. La derivata $Df(x)$ manda un piano nel cono instabile in un altro piano di questo tipo, e anche questa azione è una contrazione. Il ragionamento richiede un lemma sulle contrazioni che dipendono da un parametro.

::: theorem thm:stm-smooth (Le varietà instabili sono lisce)
Nel @thm:stm-unstable-manifold l'applicazione $\sigma$ è di classe $C^1$ e $D\sigma(0) = 0$, quindi l'insieme instabile locale è un disco di classe $C^1$ tangente a $E^u$ in $p$. Se $f$ è di classe $C^k$, $1 \le k \le \infty$, allora $\sigma$ è di classe $C^k$. Lo stesso vale per l'insieme stabile locale, che è un disco di classe $C^k$ tangente a $E^s$ in $p$.
:::

L'insieme $W^u_{B_r}(p)$ è la *varietà instabile locale* $W^u_{\mathrm{loc}}(p)$ di $p$, e $W^s_{\mathrm{loc}}(p) = W^s_{B_r}(p)$ è la sua varietà stabile locale. Per il @thm:stm-unstable-manifold le orbite all'indietro in $W^u_{\mathrm{loc}}(p)$ tendono a $p$, quindi vale la @prop:stm-global, e
$$ W^u(p) = \bigcup_{k \ge 0} f^k\big( W^u_{\mathrm{loc}}(p) \big) , \qquad W^s(p) = \bigcup_{k \ge 0} f^{-k}\big( W^s_{\mathrm{loc}}(p) \big) . $$ {#eq:stm-global-manifolds}
Ogni $f^k(W^u_{\mathrm{loc}}(p))$ è un disco di classe $C^k$ con la stessa dimensione di $E^u$, e ciascuno contiene il precedente. L'unione è la *varietà instabile* di $p$, come in N4. È l'immagine di $E^u$ secondo un'applicazione liscia iniettiva con derivata iniettiva, ma può tornare vicina a se stessa quanto vuole, quindi può non essere un sottoinsieme chiuso né un grafico.

## Contrazioni sulle fibre

::: lemma lem:stm-fiber-contraction (Contrazioni sulle fibre)
Siano $X$ e $Y$ spazi metrici completi, sia $T \colon X \to X$ una contrazione con punto fisso $x^*$ e sia $S \colon X \times Y \to Y$ tale che $d(S(x, y), S(x, y')) \le \kappa \, d(y, y')$ per ogni $x, y, y'$, con $\kappa < 1$. Sia $y^*$ il punto fisso di $S(x^*, \cdot)$ e supponi che $x \mapsto S(x, y^*)$ sia continua in $x^*$. Allora ogni orbita di $\Phi(x, y) = (T(x), S(x, y))$ converge a $(x^*, y^*)$.
:::

::: proof
Sia $(x_k, y_k) = \Phi^k(x_0, y_0)$, quindi $x_k \to x^*$, e siano $e_k = d(y_k, y^*)$ ed $\eta_k = d(S(x_k, y^*), S(x^*, y^*))$, che tende a $0$. Per la disuguaglianza triangolare
$$ e_{k+1} \le d\big( S(x_k, y_k), S(x_k, y^*) \big) + d\big( S(x_k, y^*), y^* \big) \le \kappa e_k + \eta_k . $$
Quindi $e_k \le e_0 + \sup_j \eta_j / (1 - \kappa)$ è limitato, e con $e = \limsup e_k$ la disuguaglianza dà $e \le \kappa e$, quindi $e = 0$.
:::

Il lemma non chiede che $\Phi$ sia una contrazione di $X \times Y$, e può non esserlo, poiché la dipendenza di $S$ da $x$ è solo continua.

## Dimostrazione della regolarità

::: proof (del @thm:stm-smooth per $k = 1$)
Prendi $\tilde f = A + \tilde F$ dalla dimostrazione del @thm:stm-unstable-manifold. Per la dimostrazione della @prop:hgr-cutoff, $\tilde F$ è di classe $C^1$ con $\lVert D\tilde F(x) \rVert \le \delta$, e $D\tilde F$ si annulla all'esterno di una palla, quindi è uniformemente continua. Basta dimostrare che $\sigma^*$ è di classe $C^1$.

*Piani.* Sia $L$ l'insieme delle applicazioni lineari $P \colon E^u \to E^s$ con $\lVert P \rVert \le 1$, e sia $E$ lineare con $\lVert E \rVert \le \delta$. La dimostrazione del @lem:stm-graph-image usa la limitatezza di $F$ solo nell'ultima frase. Per l'applicazione lineare $A + E$ al posto di $f$, la dimostrazione dice che $A + E$ manda il grafico di $P \in L$ sul grafico di un'applicazione lineare, che scriviamo $(A + E)_* P \in L$. La stima nella dimostrazione della @prop:stm-global-graph, presa sulla palla unitaria di $E^u$, dà $\lVert (A + E)_* P - (A + E)_* Q \rVert \le (\lambda + 2\delta) \lVert P - Q \rVert$.

*La contrazione sulle fibre.* Sia $\Lambda$ lo spazio delle applicazioni continue da $E^u$ a $L$ con la distanza uniforme, che è uno spazio completo. Per $\sigma \in \Sigma$ e $P \in \Lambda$ poni
$$ S(\sigma, P)(c) = D\tilde f(x)_* \, P(a) , \qquad a = g^{-1}(c) , \quad x = a + \sigma(a) , $$ {#eq:stm-plane-transform}
dove $g$ è l'applicazione del @lem:stm-graph-image relativa a $\sigma$. Quindi $S$ porta il piano nel punto $x$ del grafico di $\sigma$ in un piano in $f(x)$. È una contrazione in $P$ con costante $\lambda + 2\delta$. È continua in $\sigma$: per $\sigma, \tau \in \Sigma$ le due applicazioni $g$ differiscono al più di $\delta d(\sigma, \tau)$, quindi per il @lem:stm-graph-image le loro inverse differiscono al più di $\mu^{-1} \delta d(\sigma, \tau)$, e $D\tilde F$ è uniformemente continua. Per il @lem:stm-fiber-contraction, l'orbita di $(0, 0)$ rispetto a $\Phi(\sigma, P) = (\Gamma\sigma, S(\sigma, P))$ converge a $(\sigma^*, P^*)$.

*Derivate.* Sia $(\sigma_j, P_j) = \Phi^j(0, 0)$. Dimostriamo per induzione che $\sigma_j$ è di classe $C^1$ con $D\sigma_j = P_j$, e per $j = 0$ è vero. Supponilo per $j$. L'applicazione $g(a) = \tilde f_u(a + \sigma_j(a))$ ha derivata $A_u + D\tilde F_u(x)(I + P_j(a))$, che è invertibile perché $\lVert A_u^{-1} D\tilde F_u(x)(I + P_j(a)) \rVert \le \lambda \delta < 1$. Quindi $g^{-1}$ è di classe $C^1$ per il @thm:bder-inverse-function, e $\sigma_{j+1} = \tilde f_s \circ (I + \sigma_j) \circ g^{-1}$ è di classe $C^1$. Il suo grafico è $\tilde f(\text{graph } \sigma_j)$. Il piano tangente a questo grafico in $\tilde f(x)$ è l'immagine secondo $D\tilde f(x)$ del piano tangente in $x$, che è il grafico di $P_j(a)$. Quindi $D\sigma_{j+1} = P_{j+1}$ per l'@eq:stm-plane-transform.

Così $\sigma_j \to \sigma^*$ e $D\sigma_j \to P^*$ uniformemente. Un limite uniforme di applicazioni di classe $C^1$ le cui derivate convergono uniformemente è di classe $C^1$, e la sua derivata è il limite delle derivate: è la @prop:nsp-derivative-limit, la cui dimostrazione con la disuguaglianza del valor medio funziona in più variabili. Quindi $\sigma^*$ è di classe $C^1$ con $D\sigma^* = P^*$. In $c = 0$ vale $x = 0$ e $D\tilde f(0) = A$, quindi $P^*(0) = A_* P^*(0) = A_s P^*(0) A_u^{-1}$. L'applicazione $P \mapsto A_s P A_u^{-1}$ ha costante $\lambda^2 < 1$, quindi il suo unico punto fisso è $0$, e $D\sigma^*(0) = 0$.
:::

Per $k \ge 2$ si aggiungono altre fibre, le derivate di ordine fino a $k$, ciascuna con una contrazione la cui costante dipende da $\lambda^{k}$ e dalle derivate di ordine più basso. I dettagli sono in [@hirsch1977] e [@palis1982]; noi usiamo il risultato senza dimostrazione. Per la varietà stabile applica tutto a $f^{-1}$.

Una varietà instabile di dimensione uno si può calcolare a partire dal @thm:stm-smooth. Vicino a $p$ è una curva tangente all'autovettore instabile $v$, quindi un segmento breve da $p + s_0 v$ a $f(p + s_0 v)$ dista dalla curva $O(s_0^2)$. Le iterate di questo *segmento fondamentale* coprono il ramo di $W^u(p)$ dal lato di $v$, per l'@eq:stm-global-manifolds, e l'errore si riduce a mano a mano che il segmento va avanti, poiché la parte stabile di una differenza si contrae.

::: algorithm alg:stm-unstable (Un ramo di una varietà instabile)
1. In ingresso: un'applicazione $f$ del piano, un punto di sella $p$ con autovalore instabile $\mu$ e autovettore di norma $1$ $v$, un valore iniziale $s_0$, un passo $h$, un numero $m$ di pezzi; se $\mu < 0$ sostituisci $f$ con $f \circ f$.
2. Poni $a \leftarrow p + s_0 v$, $b \leftarrow f(a)$ e $z(t) = a + t(b - a)$ per $t \in [0, 1]$.
3. Per $k = 0, \dots, m - 1$: calcola $f^k(z(0))$ e $f^k(z(1))$; dimezza ogni intervallo di parametri $[t_0, t_1]$ finché vale $|f^k(z(t_0)) - f^k(z(t_1))| > h$; aggiungi i punti $f^k(z(t))$ nell'ordine di $t$.
4. In uscita: la spezzata, che parte da $a$ lungo il ramo di $W^u(p)$ che passa per $a$.
:::

```go file=examples/N10/manifold/manifold.go region=unstable
a := Vec{p[0] + s0*v[0], p[1] + s0*v[1]}
b := g(a)
seg := func(t float64) Vec { return Vec{a[0] + t*(b[0]-a[0]), a[1] + t*(b[1]-a[1])} }
iter := func(z Vec, k int) Vec {
    for i := 0; i < k; i++ {
        z = g(z)
    }
    return z
}
curve := []Vec{a}
for k := 0; k < pieces; k++ {
    // stack of parameter intervals, processed left to right
    type item struct {
        t0, t1 float64
        z0, z1 Vec
        depth  int
    }
    z0, z1 := iter(seg(0), k), iter(seg(1), k)
    stack := []item{{0, 1, z0, z1, 0}}
    for len(stack) > 0 {
        it := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if Dist(it.z0, it.z1) > h && it.depth < maxDepth {
            tm := (it.t0 + it.t1) / 2
            zm := iter(seg(tm), k)
            stack = append(stack, item{tm, it.t1, zm, it.z1, it.depth + 1},
                item{it.t0, tm, it.z0, zm, it.depth + 1})
            continue
        }
        curve = append(curve, it.z1)
    }
}
return curve, nil
```

I pezzi si incastrano esattamente, poiché l'ultimo punto $f^k(b)$ di un pezzo è il primo punto $f^{k+1}(a)$ del successivo. Ogni nuovo punto costa $k$ valutazioni di $f$, quindi il costo del $k$-esimo pezzo cresce con $k$ e con la sua lunghezza. Il pacchetto verifica il metodo sull'inversa dell'applicazione della @prop:stm-parabola, la cui varietà instabile $y = x^2$ è trovata con un errore di $10^{-6}$. Lo verifica anche sull'applicazione di Hénon, dove le immagini dei punti calcolati distano dalla curva meno di $3 \cdot 10^{-3}$. La @fig:stm-opening è disegnata in questo modo.

::: check chk:stm-smoothness
1. Per $E = 0$, dimostra che $A_* P = A_s P A_u^{-1}$ e trova le iterate $(A_*)^j P$.
2. Perché l'@alg:stm-unstable usa $f \circ f$ quando $\mu < 0$?
3. La parabola $y = x^2$ è la varietà stabile dell'@eq:stm-parabola-map. Verifica direttamente che è tangente a $E^s$ in $0$ e trova la varietà instabile globale.
:::
