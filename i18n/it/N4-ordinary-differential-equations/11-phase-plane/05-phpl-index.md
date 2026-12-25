---
title: L'indice di una curva chiusa
source: content/N4-ordinary-differential-equations/11-phase-plane/05-phpl-index.md
source_hash: "b6a84434"
translator: agent
reviewed_by: ""
---

Percorri una volta una curva chiusa e osserva la freccia del campo. Quando torni al punto di partenza la freccia punta nella stessa direzione di prima, quindi ha compiuto un numero intero di giri completi, che è l'indice della curva. Non cambia quando la curva si muove, purché non passi per un equilibrio. Quindi segnala gli equilibri interni a una curva, e la @sec:phpl-equilibrium-index mostra che segnala gli equilibri interni a un'orbita chiusa.

In questa sezione e nella successiva identifichiamo $\mathbb{R}^2$ con $\mathbb{C}$ quando è utile, e scriviamo $S^1$ per la circonferenza goniometrica. Una curva chiusa è una funzione continua $\gamma \colon [0, 1] \to \mathbb{R}^2$ con $\gamma(0) = \gamma(1)$.

## Un angolo continuo

L'angolo di un punto di $S^1$ è definito solo a meno di un multiplo di $2\pi$. Per le curve a tratti lisce la dimostrazione del @thm:winding-integer in N2 costruisce un angolo continuo come integrale di linea del campo degli angoli. Ce ne serve uno per le curve continue, e la dimostrazione è più breve.

::: lemma lem:phpl-lift (Un angolo continuo)
Sia $u \colon [0, 1] \to S^1$ continua e sia $\theta_0$ un numero con $u(0) = (\cos\theta_0, \sin\theta_0)$. Esiste una e una sola funzione continua $\theta \colon [0, 1] \to \mathbb{R}$ con $\theta(0) = \theta_0$ e $u(s) = (\cos\theta(s), \sin\theta(s))$ per ogni $s$.
:::

::: proof
Per due punti $v, w$ di $S^1$ con $w \ne -v$, sia $\angle(v, w) \in (-\pi, \pi)$ l'angolo da $v$ a $w$. È l'$\operatorname{atan2}$ del prodotto vettoriale $v_1 w_2 - v_2 w_1$ e del prodotto scalare $v \cdot w$, ed è continuo dove $w \ne -v$. La funzione $u$ è uniformemente continua, quindi esiste un $n$ tale che $|u(s) - u(s')| < 2$ quando $|s - s'| \le 1/n$. Allora $u(s') \ne -u(s)$ per questi $s$, $s'$. Sia $s_k = k/n$. Definiamo $\theta(s) = \theta(s_k) + \angle(u(s_k), u(s))$ per $s_k \le s \le s_{k+1}$, passo per passo per $k = 0, 1, \dots, n - 1$. Questa $\theta$ è continua, ed è un angolo di $u(s)$ poiché ruotando $u(s_k)$ di $\angle(u(s_k), u(s))$ si ottiene $u(s)$.

Se $\theta$ e $\tilde\theta$ sono due funzioni di questo tipo, allora $(\theta - \tilde\theta)/(2\pi)$ è continua e a valori interi, quindi è costante, e vale $0$ in $s = 0$.
:::

::: definition def:phpl-index-curve (Indice di una curva)
Sia $\gamma$ una curva chiusa in $W$ su cui il campo $\mathbf{f}$ non si annulla. Sia $\theta$ un angolo continuo di $u = \mathbf{f} \circ \gamma / \lVert \mathbf{f} \circ \gamma \rVert$. L'**indice di una curva** $\gamma$ rispetto a $\mathbf{f}$ è
$$ I_{\mathbf{f}}(\gamma) = \frac{\theta(1) - \theta(0)}{2\pi} . $$ {#eq:phpl-index}
:::

::: lean def:phpl-index-curve
:::

Poiché $u(1) = u(0)$, l'indice è un intero. Per l'unicità nel @lem:phpl-lift, se si cambia $\theta_0$ di $2\pi k$ si aggiunge $2\pi k$ a tutta la funzione $\theta$, quindi l'indice non ne dipende. La stessa definizione dà il numero di avvolgimento di qualsiasi curva chiusa $\alpha$ in $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ rispetto all'origine, con $u = \alpha / \lVert \alpha \rVert$. Quindi $I_{\mathbf{f}}(\gamma)$ è il numero di avvolgimento della curva $\mathbf{f} \circ \gamma$ rispetto a $\mathbf{0}$, e quando questa curva è a tratti liscia coincide con il [[winding-number|numero di avvolgimento]] $w(\mathbf{f} \circ \gamma, \mathbf{0})$ della @def:winding-number, per la dimostrazione del @thm:winding-integer. La @fig:phpl-index-curve mostra entrambi i disegni per il campo $\mathbf{f}(z) = z^2$ e la circonferenza goniometrica: mentre $\gamma$ compie un giro, $\mathbf{f} \circ \gamma$ ne compie due, e l'indice è $2$.

::: figure fig:phpl-index-curve {fig=n4-phpl-index-curve panels=2 width=1.0}
(a) Il campo $\mathbf{f}(x, y) = (x^2 - y^2, \, 2xy)$, cioè $z \mapsto z^2$, in $16$ punti della circonferenza goniometrica, numerati a partire da $(1, 0)$ in senso antiorario. (b) Le stesse frecce disegnate dall'origine, con gli stessi numeri. Le punte compiono due giri attorno all'origine mentre i punti ne compiono uno attorno alla circonferenza, quindi l'indice della circonferenza è $2$.
:::

Quando $\gamma$ è a tratti di classe $C^1$ e $\mathbf{f}$ è di classe $C^1$, l'integrale @eq:li-winding di N2 per la curva $\mathbf{f} \circ \gamma$ dà una formula. Scriviamo $F = f \circ \gamma$ e $G = g \circ \gamma$. Allora
$$ I_{\mathbf{f}}(\gamma) = \frac{1}{2\pi} \int_0^1 \frac{F G' - G F'}{F^2 + G^2} \, ds = \frac{1}{2\pi} \oint_\gamma \frac{f \, dg - g \, df}{f^2 + g^2} . $$ {#eq:phpl-index-integral}
Nell'ultima forma $df$ e $dg$ sono i differenziali di $f$ e $g$ su $W$, e l'integrale è l'integrale di linea di N2 lungo $\gamma$.

## Invarianza

Pensa a una persona che cammina attorno a un albero con un cane al guinzaglio. Se il guinzaglio è sempre più corto della distanza tra la persona e l'albero, il cane gira attorno all'albero tante volte quante la persona.

::: lemma lem:phpl-dog (Il cane al guinzaglio)
Siano $\alpha$ e $\beta$ curve chiuse in $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ con $\lVert \beta(s) - \alpha(s) \rVert < \lVert \alpha(s) \rVert$ per ogni $s$. Allora $\alpha$ e $\beta$ hanno lo stesso numero di avvolgimento rispetto a $\mathbf{0}$.
:::

::: proof
In notazione complessa sia $w = \beta / \alpha = 1 + (\beta - \alpha)/\alpha$. Allora $|w(s) - 1| < 1$, quindi $w(s)$ appartiene al semipiano destro. Il suo argomento principale $\arg w(s) \in (-\pi/2, \pi/2)$ è continuo in $s$, e $\arg w(1) = \arg w(0)$ poiché $w(1) = w(0)$. Se $\theta$ è un angolo continuo di $\alpha$, allora $\theta + \arg w$ è un angolo continuo di $\beta = \alpha w$. I due angoli variano della stessa quantità da $s = 0$ a $s = 1$.
:::

::: theorem thm:phpl-index-homotopy (L'indice è invariante)
Sia $F \colon [0, 1] \times [0, 1] \to \mathbb{R}^2 \setminus \{ \mathbf{0} \}$ continua con $F(0, \lambda) = F(1, \lambda)$ per ogni $\lambda$. Allora il numero di avvolgimento della curva chiusa $F(\cdot, \lambda)$ rispetto a $\mathbf{0}$ non dipende da $\lambda$. In particolare:

1. se $H \colon [0, 1] \times [0, 1] \to W$ è continua, ogni $H(\cdot, \lambda)$ è una curva chiusa e $\mathbf{f}$ non si annulla sull'immagine di $H$, allora $I_{\mathbf{f}}(H(\cdot, 0)) = I_{\mathbf{f}}(H(\cdot, 1))$;
2. se $\mathbf{f}$ e $\mathbf{g}$ sono campi continui che non si annullano su una curva chiusa $\gamma$ e non puntano mai in direzioni opposte in un punto di $\gamma$, allora $I_{\mathbf{f}}(\gamma) = I_{\mathbf{g}}(\gamma)$.
:::

::: proof
Il quadrato è compatto, quindi $\lVert F \rVert$ ha un minimo $m > 0$ e $F$ è uniformemente continua. Scegliamo $N$ tale che $\lVert F(s, \lambda) - F(s, \mu) \rVert < m$ quando $|\lambda - \mu| \le 1/N$. Per il @lem:phpl-dog le curve $F(\cdot, k/N)$ e $F(\cdot, (k + 1)/N)$ hanno lo stesso numero di avvolgimento per ogni $k$, e quindi tutte hanno lo stesso numero di avvolgimento.

Per il punto 1, prendiamo $F(s, \lambda) = \mathbf{f}(H(s, \lambda))$. Per il punto 2, prendiamo $F(s, \lambda) = (1 - \lambda) \mathbf{f}(\gamma(s)) + \lambda \mathbf{g}(\gamma(s))$. Non è mai $\mathbf{0}$: uno zero con $0 < \lambda < 1$ renderebbe $\mathbf{g}(\gamma(s))$ un multiplo negativo di $\mathbf{f}(\gamma(s))$.
:::

::: corollary cor:phpl-index-disc (Un indice non nullo richiede un equilibrio)
Sia $D$ il disco chiuso di raggio $r$ centrato in $\mathbf{c}$, contenuto in $W$, e sia $\gamma(s) = \mathbf{c} + r(\cos 2\pi s, \sin 2\pi s)$ il suo bordo. Se $I_{\mathbf{f}}(\gamma) \ne 0$, allora $\mathbf{f}$ ha uno zero in $D$.
:::

::: proof
Se $\mathbf{f}$ non avesse uno zero in $D$, allora $H(s, \lambda) = \mathbf{c} + (1 - \lambda) r (\cos 2\pi s, \sin 2\pi s)$ soddisferebbe il punto 1 del @thm:phpl-index-homotopy. La curva $H(\cdot, 1)$ è costante, e il suo angolo è costante. Quindi $I_{\mathbf{f}}(\gamma) = 0$.
:::

## L'indice di una curva di livello chiusa

L'angolo continuo completa anche l'affermazione del Capitolo 3 che la @prop:phpl-period ha dimostrato per i sistemi conservativi.

::: proposition prop:phpl-closed-level (Una curva di livello chiusa è un'orbita)
Sia $C \subset W$ compatto e invariante, e sia $h \colon C \to S^1$ un omeomorfismo. Se $C$ non contiene equilibri, allora $C$ è un'orbita periodica.
:::

::: proof
Sia $\mathbf{x}$ una soluzione in $C$. Esiste per ogni istante per il @thm:exu-blowup. Per il @lem:phpl-lift, applicato a ogni intervallo $[-n, n]$, la funzione $h \circ \mathbf{x}$ ha un angolo continuo $\theta$ su $\mathbb{R}$. Se $\mathbf{x}$ non è periodica, è iniettiva, e lo è anche $\theta$, poiché angoli uguali danno punti uguali. Una funzione continua iniettiva su $\mathbb{R}$ è strettamente monotona, diciamo crescente. Se $\theta$ è limitata dall'alto, allora $\theta(t)$ converge per $t \to \infty$, quindi $\mathbf{x}(t)$ converge a un punto di $C$, che è un equilibrio (@sec:phpl-nullclines), una contraddizione. Se $\theta$ non è limitata, assume i valori $\theta(0)$ e $\theta(0) + 2\pi$, e $\mathbf{x}$ non è iniettiva, ancora una contraddizione. Quindi $\mathbf{x}$ è periodica. Sia $T$ il suo periodo minimo. Allora $\theta$ è iniettiva e quindi strettamente monotona su $[0, T)$, dunque $\theta(T) \ne \theta(0)$, e $\theta(T) - \theta(0)$ è un multiplo non nullo di $2\pi$. Per il teorema dei valori intermedi $\theta$ assume tutti i valori compresi tra questi due, quindi l'orbita è tutto $C$.
:::

Una componente di un insieme di livello di un primo integrale che è una curva chiusa soddisfa l'ipotesi, se è isolata dal resto dell'insieme di livello come nella dimostrazione della @prop:phpl-period.

## L'indice calcolato

Un programma non può seguire un angolo continuo, ma può sommare piccole rotazioni. Prendi i punti $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ in ordine sulla curva, con $\mathbf{p}_n = \mathbf{p}_0$, e somma gli angoli da $\mathbf{f}(\mathbf{p}_k)$ a $\mathbf{f}(\mathbf{p}_{k+1})$. Se tra punti consecutivi il campo ruota di meno di $\pi$, ogni termine è la variazione effettiva dell'angolo continuo, e la somma è $2\pi$ volte l'indice.

::: algorithm alg:phpl-index (L'indice di un poligono)
1. ingressi: il campo $\mathbf{f}$ e i punti $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ su una curva chiusa, in ordine
2. $S \leftarrow 0$
3. per $k = 0, 1, \dots, n - 1$, con $\mathbf{p}_n = \mathbf{p}_0$:
4. $\quad$ $\mathbf{a} \leftarrow \mathbf{f}(\mathbf{p}_k)$, $\mathbf{b} \leftarrow \mathbf{f}(\mathbf{p}_{k+1})$; se $\mathbf{a} = \mathbf{0}$, fermati con un errore
5. $\quad$ $\delta \leftarrow \operatorname{atan2}(a_1 b_2 - a_2 b_1, \, \mathbf{a} \cdot \mathbf{b})$; se $|\delta| > \pi/2$, fermati e chiedi più punti
6. $\quad$ $S \leftarrow S + \delta$
7. restituisci $S / (2\pi)$
:::

La funzione `Index` del pacchetto `phase` segue l'algoritmo.

```go file=examples/N4/phase/phase.go region=index
n := len(pts)
total := 0.0
for k := 0; k < n; k++ {
    a := f(0, pts[k][:])
    b := f(0, pts[(k+1)%n][:])
    if a[0] == 0 && a[1] == 0 {
        return 0, ErrZero
    }
    cross := a[0]*b[1] - a[1]*b[0]
    dot := a[0]*b[0] + a[1]*b[1]
    turn := math.Atan2(cross, dot)
    if math.Abs(turn) > MaxTurn {
        return 0, ErrCoarse
    }
    total += turn
}
return total / (2 * math.Pi), nil
```

Il controllo del passo 5 è una protezione e non una dimostrazione. Il campo potrebbe compiere un giro completo tra due punti e tornare in una direzione quasi uguale, e la somma perderebbe quel giro. Con $64$ punti sulla circonferenza goniometrica il programma restituisce $2$ per $z^2$, $-1$ per il punto di sella $(x, -y)$ e $1$ per ciascuno dei campi $z$, $iz$ e $-z$.

::: pitfall pit:phpl-index-coarse (Troppi pochi punti)
Per il campo $z^5$ sulla circonferenza goniometrica il campo ruota di $5 \cdot 2\pi/n$ tra punti consecutivi. Con $n = 8$ punti ogni rotazione è $5\pi/4$, più di $\pi$, e la somma degli argomenti principali dà $-3$ invece di $5$. Il controllo del passo 5 ferma il programma in questo caso. Usa abbastanza punti perché il campo ruoti di un angolo piccolo tra loro, e controlla che il risultato resti lo stesso quando raddoppi $n$.
:::

::: check chk:phpl-index
1. Qual è l'indice della circonferenza goniometrica rispetto al campo $\mathbf{f}(z) = \bar z$, cioè $(x, -y)$?
2. Il campo $\mathbf{f}$ non si annulla sul disco chiuso $D$. Qual è l'indice della sua circonferenza di bordo?
3. Due campi $\mathbf{f}$ e $\mathbf{g}$ soddisfano $\mathbf{f} \cdot \mathbf{g} > 0$ su una curva chiusa $\gamma$. Perché $I_{\mathbf{f}}(\gamma) = I_{\mathbf{g}}(\gamma)$?
:::
