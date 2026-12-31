---
title: La proprietà (T) al calcolatore
source: content/G17-geometric-group-theory/08-property-t/08-kazh-computer.md
source_hash: "bcd51c9c"
translator: agent
reviewed_by: ""
---

Un'equazione nell'anello di gruppo dimostra la proprietà (T), e un calcolatore può cercarne la soluzione.

## Un'equazione nell'anello di gruppo

Sia $S$ un insieme finito e simmetrico di generatori di $G$ con $1 \notin S$. L'anello di gruppo $\mathbb{R}[G]$ è formato dalle somme finite $\xi = \sum_g \xi_g\,g$ a coefficienti reali. Sia $\xi^* = \sum_g \xi_g\,g^{-1}$. Allora $(\xi\eta)^* = \eta^*\xi^*$. Una *somma di quadrati* è un elemento della forma $\xi_1^*\xi_1 + \dots + \xi_n^*\xi_n$. L'*elemento di Laplace* di $S$ è
$$ \Delta = |S| - \sum_{s \in S} s = \frac12 \sum_{s \in S} (1 - s)^*(1 - s) , $$ {#eq:kazh-laplace}
poiché $(1 - s)^*(1 - s) = 2 - s - s^{-1}$. In questa sezione non dividiamo per $|S|$, quindi $\Delta$ è $|S|$ volte l'operatore del Capitolo 3.

Una rappresentazione unitaria $\pi$ dà un operatore $\pi(\xi) = \sum_g \xi_g\,\pi(g)$ per ogni $\xi$. Allora $\pi(\xi^*)$ è l'aggiunto di $\pi(\xi)$, e $\langle \pi(\xi^*\xi)v, v \rangle = \|\pi(\xi)v\|^2 \geq 0$. Quindi una somma di quadrati dà un operatore positivo.

::: proposition prop:kazh-ozawa (La proprietà (T) da una somma di quadrati)
Sia $\varepsilon > 0$. Se $\Delta^2 - \varepsilon\Delta$ è una somma di quadrati in $\mathbb{R}[G]$, allora $\big( S, \sqrt{2\varepsilon/|S|} \big)$ è una coppia di Kazhdan di $G$.
:::

::: proof
Sia $\pi$ una rappresentazione unitaria e $T = \pi(\Delta)$. Per l'@eq:kazh-laplace
$$ \langle Tv, v \rangle = \frac12 \sum_{s \in S} \|\pi(s)v - v\|^2 . $$
Quindi $T$ è un operatore positivo e il suo nucleo è lo spazio dei vettori fissi. L'ipotesi dà $\|Tv\|^2 - \varepsilon\langle Tv, v \rangle \geq 0$ per ogni $v$. Se nessun vettore $\neq 0$ è fisso, allora $\ker T = 0$, e il @lem:kazh-gap dice
$$ \varepsilon\|v\|^2 \leq \langle Tv, v \rangle \leq \frac{|S|}{2} \max_{s \in S} \|\pi(s)v - v\|^2 \qquad \text{per ogni } v . $$
Quindi qualche $s \in S$ sposta $v$ di almeno $\sqrt{2\varepsilon/|S|}\,\|v\|$.
:::

Ozawa dimostrò il viceversa: per ogni gruppo con la proprietà (T) esiste un'equazione così. Se $\varepsilon$ è razionale e minore del gap di $\Delta$ in tutte le rappresentazioni, allora esiste addirittura una somma $\sum r_i\,\xi_i^*\xi_i$ con numeri razionali $r_i > 0$ e coefficienti razionali nei $\xi_i$ [@ozawa2016]. Quindi la proprietà (T) ha sempre una dimostrazione fatta di un numero finito di numeri.

::: example ex:kazh-integers-squares (Nessuna equazione per gli interi)
Sia $G = \mathbb{Z}$ e $S = \{ 1, -1 \}$. Nel carattere $k \mapsto e^{ik\theta}$ l'elemento $\Delta$ è il numero $x = 2 - 2\cos\theta$, e $\Delta^2 - \varepsilon\Delta$ è $x^2 - \varepsilon x$. Per $0 < x < \varepsilon$ questo è negativo (@fig:kazh-squares), ma una somma di quadrati è $\geq 0$ in ogni carattere. Quindi non esiste nessuna equazione per $\varepsilon > 0$.
:::

::: figure fig:kazh-squares {fig=g17-kazh-squares width=0.85}
Il valore di $\Delta^2 - \varepsilon\Delta$ nei caratteri di $\mathbb{Z}$ per $\varepsilon = 1$. È negativo per $0 < |\theta| < \frac\pi3$. Per un $\varepsilon$ più piccolo la parte negativa diventa più piccola, ma non scompare.
:::

Per il gruppo dell'@ex:kazh-seven il calcolo nella dimostrazione del @thm:kazh-zuk si può fare nell'anello di gruppo, senza ricerca. Con $\lambda = \frac{28}{53} < \lambda_1$ al posto di $\lambda_1$ mostra che $\Delta^2 - \frac32\Delta$ è una somma di quadrati, con frazioni esatte.

## Dai numeri approssimati a una dimostrazione

Come troviamo un'equazione così? Scegli un insieme finito $E \subseteq G$, per esempio la palla $B(2)$. Le somme di quadrati di elementi $\xi_i$ con coefficienti solo su $E$ sono gli elementi
$$ \sum_{g, h \in E} P_{gh}\,g^{-1}h \qquad \text{con una matrice semidefinita positiva } P . $$
Quindi cerchiamo una matrice $P \geq 0$ e un $\varepsilon$ grande tale che per ogni $x \in G$ la somma dei $P_{gh}$ con $g^{-1}h = x$ sia il coefficiente di $x$ in $\Delta^2 - \varepsilon\Delta$. Rendere grande una funzione lineare sotto equazioni lineari con la condizione $P \geq 0$ è un *programma semidefinito*. I programmi per questi problemi danno numeri in virgola mobile, e le equazioni valgono solo a meno di un piccolo errore. Il risultato seguente trasforma l'errore in una piccola perdita su $\varepsilon$.

::: proposition prop:kazh-rounding (Un errore è ammesso)
Sia $b \in \mathbb{R}[G]$ con $b = b^*$ e $\sum_g b_g = 0$, e sia $R = \sum_g |b_g|\,|g|_S^2$. Allora $b + R\Delta$ è una somma di quadrati.

Quindi se $\Delta^2 - \varepsilon\Delta = \sum_i \xi_i^*\xi_i + b$, allora $\Delta^2 - (\varepsilon - R)\Delta$ è una somma di quadrati.
:::

::: proof
*Un singolo elemento.* Sia $g = s_1 \cdots s_n$ con $n = |g|_S$ e $s_j \in S$. Poni $a_j = s_1 \cdots s_{j-1}(1 - s_j)$. La somma degli $a_j$ è $1 - g$, e $a_j^*a_j = (1 - s_j)^*(1 - s_j)$. L'identità
$$ n \sum_j a_j^*a_j - \Big( \sum_j a_j \Big)^* \Big( \sum_j a_j \Big) = \sum_{i < j} (a_i - a_j)^*(a_i - a_j) $$
mostra che $n \sum_j (1 - s_j)^*(1 - s_j) - (1 - g)^*(1 - g)$ è una somma di quadrati. Per ogni $s \in S$ l'elemento $2\Delta - (1 - s)^*(1 - s)$ è una somma di quadrati per l'@eq:kazh-laplace. Quindi lo è anche $2n^2\Delta - (1 - g)^*(1 - g)$.

*Tutti gli elementi.* Poiché $b = b^*$ e la somma dei $b_g$ è $0$,
$$ b = \frac12 \sum_g b_g(g + g^{-1} - 2) = -\frac12 \sum_g b_g(1 - g)^*(1 - g) . $$
Se aggiungi $\frac12\sum_g |b_g|(1 - g)^*(1 - g)$, ottieni una somma di quadrati. Per il primo passo anche $R\Delta$ meno quest'ultima somma è una somma di quadrati. Il secondo enunciato segue subito.
:::

Quindi una dimostrazione al calcolatore ha due parti. La ricerca può essere imprecisa, ma nessuno è obbligato a fidarsene. La verifica è un calcolo finito con frazioni: arrotondi gli $\xi_i$ e calcoli $b$ e $R$ in modo esatto. Se $\varepsilon - R > 0$, allora il gruppo ha la proprietà (T). Per un gruppo finito non serve nessun programma semidefinito, poiché in tal caso $\Delta^2 - \varepsilon\Delta$ ha una radice quadrata nell'anello di gruppo se $\varepsilon$ è al più il più piccolo autovalore positivo di $\Delta$.

::: algorithm alg:kazh-squares (Una somma di quadrati con arrotondamento)
In ingresso: un gruppo finito con $S$, un $\varepsilon$ razionale minore del più piccolo autovalore positivo di $\Delta$, un denominatore $D$. In uscita: un elemento $\xi = \xi^*$ a coefficienti razionali e un numero $\varepsilon'$ tale che $\Delta^2 - \varepsilon'\Delta$ sia $\xi^*\xi$ più una somma di quadrati.

1. Calcola gli autovalori e gli autovettori della matrice della moltiplicazione per $\Delta^2 - \varepsilon\Delta$ in virgola mobile. Le radici quadrate degli autovalori danno una radice quadrata approssimata $q$ nell'anello di gruppo.
2. Arrotonda $\frac12(q_g + q_{g^{-1}})$ a un multiplo $\xi_g$ di $\frac1D$. Modifica $\xi_1$ in modo che la somma degli $\xi_g$ sia $0$.
3. Calcola $b = \Delta^2 - \varepsilon\Delta - \xi^2$ e $R = \sum_g |b_g||g|_S^2$ con frazioni esatte.
4. Restituisci $\xi$ e $\varepsilon' = \varepsilon - R$.
:::

Nel passo 3 la somma dei $b_g$ è $0$, poiché i coefficienti di $\Delta$ e di $\xi$ hanno somma $0$. Nell'@exr:kazh-frobenius userai l'algoritmo per un gruppo con $21$ elementi.

```go file=examples/G17/property_t/squares.go region=squares
// Certificate takes a floating point candidate q for the square root of
// D^2 - eps D, where D is the Laplacian. It rounds q to an element r with
// denominator d, and returns r and a number e such that D^2 - e D is a sum of
// squares. All steps after the rounding are exact.
func (g *Group) Certificate(eps *big.Rat, q []float64, d int64) (Element, *big.Rat) {
    r, sum := g.zero(), new(big.Rat)
    for x, y := range g.Inv {
        r[x] = big.NewRat(int64(math.Round((q[x]+q[y])/2*float64(d))), d)
        sum.Add(sum, r[x])
    }
    r[0].Sub(r[0], sum) // now the sum of the coefficients is 0

    lap, minus := g.Laplacian(), big.NewRat(-1, 1)
    c := Combine(g.Product(lap, lap), new(big.Rat).Neg(eps), lap)
    b := Combine(c, minus, g.Product(r, r)) // the residual
    loss := new(big.Rat)
    for x := range b {
        n := big.NewRat(int64(g.Len[x]*g.Len[x]), 1)
        loss.Add(loss, n.Mul(n, new(big.Rat).Abs(b[x])))
    }
    return r, new(big.Rat).Sub(eps, loss)
}
```

## Che cosa hanno trovato i calcolatori

Netzer e Thom furono i primi a usare il metodo. Trovarono un'equazione per $SL(3, \mathbb{Z})$ con $\varepsilon = \frac16$ per le $12$ matrici elementari e i loro inversi [@netzerthom2015]. Kaluba e Nowak la migliorarono e arrivarono a $\varepsilon = 0.5405$ [@kalubanowak2018].

Poi vennero i gruppi per i quali non si conosceva nessun'altra dimostrazione, i gruppi $\operatorname{Aut}(F_n)$ degli automorfismi dei gruppi liberi.

- Per $n = 5$, Kaluba, Nowak e Ozawa dimostrarono al calcolatore che $\operatorname{Aut}(F_5)$ ha la proprietà (T) [@kalubanowakozawa2019].
- Per $n \geq 6$, Kaluba, Kielak e Nowak lo dimostrarono [@kalubakielaknowak2021]. Un'equazione, trovata da un calcolatore, dà le equazioni per tutti questi $n$.
- Per $n = 4$ esiste un preprint di Nitsche con una dimostrazione al calcolatore [@nitsche2020]. Per tutti gli $n$ grandi Nitsche diede poi una dimostrazione senza calcolatore [@nitsche2026].
- Per $n = 2$ e $n = 3$ il gruppo non ha la proprietà. Per $n = 2$ ha il quoziente $GL(2, \mathbb{Z})$, che contiene $SL(2, \mathbb{Z})$ con indice $2$. Per $n = 3$ ha un sottogruppo di indice finito con un omomorfismo suriettivo su $\mathbb{Z}$ [@grunewaldlubotzky2009].

L'ultima riga usa il fatto che la proprietà (T) passa ai sottogruppi di indice finito (@exr:kazh-index).

::: check chk:kazh-computer
1. Calcola $\Delta^2$ per $G = \mathbb{Z}/2$ con $S = \{ s \}$. Per quali $\varepsilon$ l'elemento $\Delta^2 - \varepsilon\Delta$ è una somma di quadrati?
2. Perché la somma dei coefficienti dell'errore $b$ deve essere $0$ nella @prop:kazh-rounding?
3. Un errore ha $|b_g| \leq 10^{-6}$, ed è $0$ fuori dalla palla $B(4)$, che ha $10000$ elementi. Quanto perdi al più su $\varepsilon$?
:::
