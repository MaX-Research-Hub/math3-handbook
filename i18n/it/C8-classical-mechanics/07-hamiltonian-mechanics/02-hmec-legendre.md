---
title: La trasformata di Legendre di una funzione convessa
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/02-hmec-legendre.md
source_hash: "7cfabbe1"
translator: agent
reviewed_by: ""
---

Fissa un punto $q$ e considera $L$ come funzione di $v$ soltanto. Per tornare da $p$ a $v$ dobbiamo risolvere $\partial L/\partial v = p$. Se $L$ è convessa in $v$, questa equazione è la condizione per un massimo, e ha sempre una soluzione quando $L$ cresce abbastanza rapidamente.

## La trasformata

Sia $f \colon \mathbb{R}^n \to \mathbb{R}$ di classe $C^1$. In questa sezione supponiamo due proprietà aggiuntive:

- $f$ è strettamente [[convex-function-rn|convessa]]: $f((1 - s)v + sw) < (1 - s)f(v) + sf(w)$ per $v \ne w$ e $0 < s < 1$;
- $f$ cresce più in fretta di ogni funzione lineare: $f(v)/\lvert v\rvert \to \infty$ per $\lvert v\rvert \to \infty$.

::: definition def:hmec-legendre-transform (Trasformata di una funzione convessa)
La trasformata di Legendre di $f$ è la funzione
$$ g(p) = \sup_{v \in \mathbb{R}^n} \bigl( p \cdot v - f(v) \bigr) , \qquad p \in \mathbb{R}^n . $$ {#eq:hmec-transform}
:::

::: lean def:hmec-legendre-transform
:::

Per $n = 1$, la @fig:hmec-legendre dà la figura. Il numero $p \cdot v - f(v)$ è l'altezza della retta di pendenza $p$ passante per $0$ sul grafico di $f$. Cerchiamo il punto dove la distanza è massima. Lì la tangente al grafico ha pendenza $p$.

::: figure fig:hmec-legendre {fig=c8-hmec-legendre width=0.72}
La trasformata di $f(v) = \frac14v^4$ per $p = 1.5$. La retta $pv$ sta sopra il grafico tra $0$ e $(4p)^{1/3}$. La distanza è massima nel punto $v_*$ dove la tangente al grafico è parallela alla retta. La sua altezza è $g(p)$, e la tangente incontra l'asse verticale in $-g(p)$.
:::

::: proposition prop:hmec-legendre-involution (La trasformata della trasformata)
Sia $f$ di classe $C^1$, strettamente convessa e cresca più in fretta di ogni funzione lineare. Sia $g$ la sua trasformata di Legendre.

1. Per ogni $p$ l'estremo superiore è raggiunto in un unico punto $v$, e questa è l'unica soluzione di $\nabla f(v) = p$. Quindi $\nabla f \colon \mathbb{R}^n \to \mathbb{R}^n$ è una biiezione, e $g(p) = p \cdot v - f(v)$ per $p = \nabla f(v)$.
2. La funzione $g$ è di classe $C^1$, e $\nabla g$ è l'applicazione inversa di $\nabla f$. Tutte e due le applicazioni sono continue.
3. La funzione $g$ è strettamente convessa e cresce più in fretta di ogni funzione lineare, e la sua trasformata di Legendre è $f$.
4. Se $f$ è liscia e la sua [[hessian-matrix|matrice hessiana]] è definita positivo in ogni punto, allora $g$ è liscia. Le matrici hessiane di $f$ in $v$ e di $g$ in $p = \nabla f(v)$ sono matrici inverse.
:::

::: proof
1. Fissa $p$. La funzione $h(v) = f(v) - p \cdot v$ è continua, e $h(v) \ge \lvert v\rvert\bigl( f(v)/\lvert v\rvert - \lvert p\rvert \bigr) \to \infty$. Per la @prop:ext-coercive-min questa funzione ha un minimo, in un punto con $\nabla f(v) = p$. Se $h$ avesse il minimo in due punti, il suo valore a metà tra i due sarebbe minore, poiché $h$ è strettamente convessa. Infine, $h$ è convessa, quindi ogni $v$ con $\nabla h(v) = 0$ è un minimo per il @thm:convex-critical-global. Quindi questo $v$ è unico.

2. Scrivi $v(p)$ per la soluzione di $\nabla f(v) = p$. Mostriamo prima che $v(p)$ è continua. Sia $p_j \to p$ e $v_j = v(p_j)$. Poiché $v_j$ è un minimo, $f(v_j) - p_j \cdot v_j \le f(0)$. Quindi $f(v_j)/\lvert v_j\rvert \le \lvert p_j\rvert + f(0)/\lvert v_j\rvert$ dove $v_j \ne 0$. Se gli $v_j$ non fossero limitati, il primo membro tenderebbe a $\infty$ lungo una sottosuccessione mentre il secondo resterebbe limitato. Quindi sono limitati. Per il @thm:bolzano-weierstrass-rn ogni sottosuccessione ha una sottosuccessione con un limite $w$. Allora $\nabla f(w) = p$ poiché $\nabla f$ è continua, quindi $w = v(p)$. Quindi $v_j \to v(p)$.

    Ora prendi $v(p)$ come candidato per il momento $p'$, e $v(p')$ come candidato per $p$. Questo dà
    $$ (p' - p) \cdot v(p) \;\le\; g(p') - g(p) \;\le\; (p' - p) \cdot v(p') . $$ {#eq:hmec-squeeze}
    Quindi $g(p') - g(p) - (p' - p) \cdot v(p)$ è compreso tra $0$ e $\lvert p' - p\rvert\,\lvert v(p') - v(p)\rvert$. Poiché $v(p') \to v(p)$, la funzione $g$ è derivabile con $\nabla g(p) = v(p)$, e questa è continua.

3. Sia $p = (1 - s)p_0 + sp_1$ con $p_0 \ne p_1$ e $0 < s < 1$, e sia $v = v(p)$. Allora
    $$ g(p) = (1 - s)\bigl( p_0 \cdot v - f(v) \bigr) + s\bigl( p_1 \cdot v - f(v) \bigr) < (1 - s)g(p_0) + sg(p_1) , $$
    poiché $\nabla f(v)$ non può essere contemporaneamente $p_0$ e $p_1$. Per la crescita, sia $R > 0$ e prendi $v = Rp/\lvert p\rvert$. Allora $g(p) \ge R\lvert p\rvert - \max_{\lvert v\rvert \le R}f(v)$, quindi $g(p)/\lvert p\rvert > R - 1$ per tutti i $\lvert p\rvert$ sufficientemente grandi. Quindi le parti 1 e 2 valgono per $g$. L'estremo superiore di $p \cdot v - g(p)$ rispetto a $p$ è raggiunto dove $\nabla g(p) = v$, cioè in $p = \nabla f(v)$. Il suo valore è $p \cdot v - \bigl( p \cdot v - f(v) \bigr) = f(v)$.

4. La derivata di $\nabla f$ è la matrice hessiana, che è invertibile. Per il @thm:inverse-function l'applicazione inversa $\nabla g$ è liscia, e la sua derivata in $p$ è la matrice inversa.
:::

::: lean prop:hmec-legendre-involution
:::

::: corollary cor:hmec-young (Disuguaglianza di Young)
Per ogni $v$ e ogni $p$ in $\mathbb{R}^n$,
$$ p \cdot v \le f(v) + g(p) , $$ {#eq:hmec-young}
con uguaglianza esattamente quando $p = \nabla f(v)$.
:::

::: proof
Questa è la definizione di $g(p)$ come estremo superiore, con la parte 1 della @prop:hmec-legendre-involution per l'uguaglianza.
:::

::: lean cor:hmec-young
:::

::: example ex:hmec-quadratic (Una forma quadratica)
Per $f(v) = \frac12v \cdot Wv$ con una matrice definita positiva $W$, si ha $p = Wv$ e
$$ g(p) = p \cdot W^{-1}p - \tfrac12p \cdot W^{-1}p = \tfrac12p \cdot W^{-1}p . $$
In particolare $\frac12\lvert v\rvert^2$ è la trasformata di se stessa, $\frac12m\lvert v\rvert^2$ ha trasformata $\lvert p\rvert^2/(2m)$, e l'@eq:hmec-young dice $p \cdot v \le \frac12\lvert v\rvert^2 + \frac12\lvert p\rvert^2$.
:::

::: example ex:hmec-quartic (La trasformata di $\frac14\lvert v\rvert^4$)
Qui $\nabla f(v) = \lvert v\rvert^2v$. Se questo è $p$, allora $\lvert p\rvert = \lvert v\rvert^3$ e $p \cdot v = \lvert v\rvert^4$. Quindi
$$ g(p) = \lvert v\rvert^4 - \tfrac14\lvert v\rvert^4 = \tfrac34\lvert p\rvert^{4/3} . $$ {#eq:hmec-quartic}
Per $n = 1$ e $p = 8$ ottieni $v = 2$ e $g(8) = 16 - 4 = 12$. La matrice hessiana di $f$ è $0$ in $v = 0$, quindi la parte 4 non si applica. Infatti $g$ è di classe $C^1$, ma $g''(p) = \frac13p^{-2/3}$ non è limitata intorno a $0$ per $n = 1$.
:::

Se $L$ è liscia, e in ogni $q$ la sua matrice hessiana $W$ è definita positivo e $L$ cresce più in fretta di ogni funzione lineare di $v$, allora $L$ è iperregolare. Infatti $\mathbb{F}L$ è un diffeomorfismo locale per l'@eq:hmec-fl-derivative, ed è una biiezione per la parte 1. L'energia potenziale sposta soltanto $L$ di una costante per ogni $q$.

## Il metodo di Newton per la trasformata

Per $n = 1$ dobbiamo risolvere $f'(v) = p$ con una funzione $f'$ crescente. Il metodo di Newton è veloce vicino alla soluzione. Ma per $f = \frac14v^4$ il punto iniziale $v = 0$ ha $f''(0) = 0$, e il passo di Newton non è definito. Quindi l'algoritmo mantiene un intervallo che contiene la soluzione, e dimezza l'intervallo quando un passo di Newton non è buono.

::: algorithm alg:hmec-legendre (La trasformata di Legendre)
1. In ingresso: $f$ con le proprietà di questa sezione, $f'$ e $f''$ per $n = 1$, e un numero $p$
2. poni $a = -1$ e $b = 1$; raddoppia $a$ finché $f'(a) > p$, e raddoppia $b$ finché $f'(b) < p$
3. poni $v = 0$
4. ripeti:
5. $\quad$ poni $r = f'(v) - p$; se $r = 0$, vai al passo 9
6. $\quad$ se $r < 0$, poni $a = v$; altrimenti poni $b = v$
7. $\quad$ poni $w = \frac12(a + b)$; se $f''(v) > 0$ e $\lvert r\rvert$ è al massimo metà del valore precedente, poni invece $w$ uguale al punto di $[a, b]$ più vicino a $v - r/f''(v)$
8. $\quad$ se $w = v$ nell'aritmetica del calcolatore, vai al passo 9; altrimenti poni $v = w$
9. restituisci $v$ e $g(p) = pv - f(v)$
:::

Nel primo ciclo non c'è un valore precedente di $\lvert r\rvert$, e un passo di Newton è consentito. Il passo 2 termina perché $f'$ assume tutti i valori reali ed è crescente. In aritmetica esatta $v$ converge alla soluzione. Supponi che il passo 7 dimezzi l'intervallo infinite volte. Allora $b - a \to 0$, e la soluzione resta tra $a$ e $b$. Altrimenti $\lvert r\rvert$ viene dimezzato in ogni ciclo a partire da un certo ciclo, quindi $f'(v) \to p$, e $v \to (f')^{-1}(p)$ per la parte 2 della @prop:hmec-legendre-involution. I passi da 5 a 8 sono questo codice:

```go file=examples/C8/phaseflow/phaseflow.go region=legendre
v, last := 0.0, math.Inf(1)
for i := 0; i < 300; i++ {
    r := df(v) - p
    if r == 0 {
        break
    } else if r < 0 {
        a = v
    } else {
        b = v
    }
    w := a + (b-a)/2
    if h := d2(v); h > 0 && math.Abs(r) <= last/2 {
        w = math.Min(math.Max(v-r/h, a), b)
    }
    if w == v {
        break
    }
    v, last = w, math.Abs(r)
}
return v, p*v - f(v)
```

Per $f = \frac14v^4$ e $p = 10$ l'intervallo è inizialmente $[-1, 4]$. I valori di $v$ sono $0$, $2$, $2.166667$, $2.154504$ e $2.154434692$, e poi $\sqrt[3]{10} = 2.154434690$ a tutte le cifre stampate. Il primo passo è un dimezzamento, poiché $f''(0) = 0$. Il valore è $g(10) = 16.158260$. Un errore $\delta$ in $v$ cambia poco $pv - f(v)$, poiché la derivata di questa funzione è $0$ nella soluzione.

Per due variabili la funzione `Legendre2` riduce $f(v) - p \cdot v$ con passi di Newton usando la matrice hessiana. Accorcia un passo che non riduce abbastanza la funzione. Dove la matrice hessiana non è definito positivo, si muove lungo $p - \nabla f(v)$.

::: check chk:hmec-legendre
1. Trova la trasformata di $f(v) = \cosh v$ su $\mathbb{R}$.
2. Usa il @cor:hmec-young con $f = \frac14v^4$ per dimostrare $pv \le \frac14v^4 + \frac34\lvert p\rvert^{4/3}$. Quando vale l'uguaglianza per $v = 2$?
3. La funzione $f(v) = e^v$ è strettamente convessa. Quanto vale $\sup_v(pv - f(v))$ per $p > 0$, $p = 0$ e $p < 0$? Quale ipotesi non è soddisfatta?
:::
