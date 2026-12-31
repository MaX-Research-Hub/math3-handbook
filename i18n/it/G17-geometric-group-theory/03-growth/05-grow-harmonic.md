---
title: Funzioni armoniche su un gruppo
source: content/G17-geometric-group-theory/03-growth/05-grow-harmonic.md
source_hash: "bce2bf12"
translator: agent
reviewed_by: ""
---

Per un gruppo risolubile conoscevamo un omomorfismo in $\mathbb{Z}$. Per un gruppo infinito qualsiasi di crescita polinomiale non ne conosciamo uno, e dobbiamo trovarlo. L'idea di Kleiner è cercare prima una classe più ampia di funzioni [@kleiner2010]. Un omomorfismo $f \colon G \to \mathbb{R}$ soddisfa $f(xs) + f(xs^{-1}) = 2f(x)$. Quindi $f(x)$ è la media dei valori nei vicini di $x$. Teniamo solo questa proprietà.

D'ora in poi conta da che parte si moltiplica. I vicini di $x$ sono gli $xs$, a destra. Il gruppo agisce sulle funzioni da sinistra, con $(g \cdot f)(x) = f(g^{-1}x)$.

::: definition def:grow-harmonic (Funzione armonica su un gruppo)
Sia $S$ un insieme finito di generatori simmetrico di $G$. Una **funzione armonica su un gruppo** $G$ rispetto a $S$ è una funzione $f \colon G \to \mathbb{R}$ tale che
$$ f(x) = \frac{1}{|S|} \sum_{s \in S} f(xs) \qquad \text{per ogni } x \in G . $$ {#eq:grow-harmonic}
:::

La funzione $f$ è lipschitziana con costante $L$ se $|f(xs) - f(x)| \leq L$ per ogni $x \in G$ e $s \in S$. Allora $|f(x) - f(y)| \leq L \, d(x, y)$ lungo una geodetica. Indichiamo con $\operatorname{Lip}(f)$ il più piccolo $L$ possibile, e
$$ |\nabla f|^2(x) = \sum_{s \in S} |f(xs) - f(x)|^2 . $$ {#eq:grow-gradient}
Se $f$ è armonica, anche $g \cdot f$ lo è, e $\operatorname{Lip}(g \cdot f) = \operatorname{Lip}(f)$. Il motivo è che $g^{-1}(xs) = (g^{-1}x)s$. Quindi $G$ agisce con applicazioni lineari sullo spazio delle funzioni armoniche lipschitziane.

::: lemma lem:grow-maximum (Principio del massimo)
1. Una funzione armonica che ha un valore massimo è costante. Quindi una funzione armonica con un numero finito di valori è costante.
2. Sia $G$ infinito e $n \geq 1$. Se $f \colon B(n) \to \mathbb{R}$ soddisfa l'@eq:grow-harmonic per ogni $x \in B(n - 1)$, allora $f$ raggiunge il suo valore massimo in un elemento di lunghezza $n$.
:::

::: proof
Sia $f(x) = m$ il valore massimo. La media dei numeri $f(xs) \leq m$ è $m$, quindi sono tutti uguali a $m$. Nella parte 1 andiamo da $x$ lungo i lati e raggiungiamo ogni elemento. Nella parte 2 facciamo lo stesso finché siamo in $B(n - 1)$. Esiste un cammino da $x$ a un elemento fuori da $B(n - 1)$. Il primo elemento su di esso che non appartiene a $B(n - 1)$ ha lunghezza $n$, e $f$ vi assume il valore $m$.
:::

::: example ex:grow-harmonic (Il piano e il gruppo di Heisenberg)
Sia $S = \{ x^{\pm 1}, y^{\pm 1} \}$ in tutti e due i gruppi.

Su $\mathbb{Z}^2$ le funzioni $1$, $p$, $q$, $pq$ e $p^2 - q^2$ di $(p, q)$ sono armoniche (@fig:grow-harmonic). Le prime tre sono lipschitziane, e le ultime due no. Non ce ne sono altre lipschitziane, a parte le combinazioni $\alpha + \beta p + \gamma q$. Infatti per $f$ armonica la differenza $u(p, q) = f(p + 1, q) - f(p, q)$ è armonica, poiché $\mathbb{Z}^2$ è abeliano. Se $f$ è lipschitziana, allora $u$ è limitata, e una funzione armonica limitata su $\mathbb{Z}^2$ è costante (@exr:grow-bounded-harmonic). Lo stesso vale per l'altra direzione. Quindi le funzioni armoniche lipschitziane formano uno spazio di dimensione $3$.

Su $H(\mathbb{Z})$ i quattro vicini di $(p, q, r)$ sono $(p \pm 1, q, r)$ e $(p, q \pm 1, r \pm p)$. Quindi le funzioni $p$, $q$ e $r$ sono armoniche. Ma $r$ non è lipschitziana, poiché varia di $p$ lungo un lato.
:::

::: figure fig:grow-harmonic {fig=g17-grow-harmonic width=1.0}
Funzioni armoniche su $\mathbb{Z}^2$. (a) I valori di $pq$. In $(2, 1)$ il valore $2$ è la media dei quattro valori $3$, $1$, $4$ e $0$ lì attorno. (b) La funzione armonica su $B(10)$ con valori $1$, $0$, $-1$ sulla sfera per $q > 0$, $q = 0$, $q < 0$, calcolata con l'@alg:grow-harmonic. Il blu indica i valori positivi e il rosso i valori negativi, e un punto più grande ha un valore assoluto maggiore.
:::

## L'operatore di media

Sia $\ell^2(G)$ lo spazio di Hilbert delle funzioni $f \colon G \to \mathbb{C}$ con $\|f\|^2 = \sum |f(x)|^2 < \infty$. Per $g \in G$ sia $(\rho(g)f)(x) = f(xg)$. Questo è un operatore unitario, $\rho(gh) = \rho(g)\rho(h)$, e l'aggiunto di $\rho(g)$ è $\rho(g^{-1})$. Sia
$$ A = \frac{1}{|S|} \sum_{s \in S} \rho(s) , \qquad \Delta = 1 - A . $$
Poiché $S$ è simmetrico, $A$ e $\Delta$ sono autoaggiunti. Da $\|\rho(s)f - f\|^2 = 2\|f\|^2 - 2 \operatorname{Re} \langle f, \rho(s)f \rangle$ si ricava
$$ \langle f, \Delta f \rangle = \frac{1}{2|S|} \sum_{s \in S} \| \rho(s)f - f \|^2 \geq 0 . $$ {#eq:grow-energy}
Quindi $\Delta$ è positivo. Una funzione è armonica se $\Delta f = 0$. Ma in $\ell^2(G)$ questo non dà niente di nuovo.

::: lemma lem:grow-laplacian (L'operatore $\Delta$)
Sia $G$ infinito.

1. $\Delta$ è iniettivo su $\ell^2(G)$.
2. Se $G$ ha crescita subesponenziale, allora per ogni $\epsilon > 0$ esiste $f \in \ell^2(G)$ con $\|f\| = 1$ e $\langle f, \Delta f \rangle < \epsilon$.
:::

::: proof
*1.* Se $\Delta f = 0$, allora $\rho(s)f = f$ per ogni $s \in S$ per l'@eq:grow-energy. Quindi $f$ è costante, e una funzione costante su un gruppo infinito appartiene a $\ell^2(G)$ solo se è $0$.

*2.* Sia $1_{B(n)}$ la funzione che vale $1$ su $B(n)$ e $0$ altrove. Il quadrato della sua norma è $b(n)$. La funzione $\rho(s)1_{B(n)}$ è quella dell'insieme $B(n)s^{-1}$, che è contenuto in $B(n + 1)$ e ha anch'esso $b(n)$ elementi. Quindi al più $b(n + 1) - b(n)$ elementi stanno in $B(n)s^{-1}$ ma non in $B(n)$, e altrettanti stanno in $B(n)$ ma non in $B(n)s^{-1}$. Per l'@eq:grow-energy la funzione $f = b(n)^{-1/2} \, 1_{B(n)}$ soddisfa
$$ \langle f, \Delta f \rangle \leq \frac{1}{2|S|} \cdot |S| \cdot \frac{2(b(n + 1) - b(n))}{b(n)} = \frac{b(n + 1)}{b(n)} - 1 . $$
Se ciò fosse almeno $\epsilon$ per ogni $n$, allora $b(n) \geq (1 + \epsilon)^n$, e $G$ avrebbe crescita esponenziale.
:::

## Esistenza

Le funzioni della parte 2 sono quasi armoniche rispetto alla norma, ma sono piatte. Ci servono funzioni con una pendenza che non sia piccola. A metterle d'accordo è la radice quadrata di $\Delta$, poiché $\|\sqrt\Delta f\|^2 = \langle f, \Delta f \rangle$ è la somma dei quadrati delle pendenze.

::: theorem thm:grow-harmonic-exists (Esistono funzioni armoniche lipschitziane)
Sia $G$ un gruppo infinito finitamente generato di crescita subesponenziale e $S$ un insieme finito di generatori simmetrico. Allora esiste una funzione armonica lipschitziana $F \colon G \to \mathbb{R}$ non costante.
:::

::: proof
*Passo 1: funzioni con pendenza $1$ e $\Delta f$ piccolo.* Per la @prop:gelf-square-root esiste un operatore positivo $R$ su $\ell^2(G)$ con $R^2 = \Delta$. Quindi $\|Rf\|^2 = \langle f, \Delta f \rangle$. Se $Rf = 0$, allora $\Delta f = 0$ e $f = 0$. Quindi $R$ è autoaggiunto e iniettivo, e per la @prop:sptr-kernel-range la sua immagine è densa. Affermiamo che per ogni $k \geq 1$ esiste $f_k$ tale che
$$ \| R f_k \| = 1 , \qquad \| \Delta f_k \| \leq \frac1k . $$ {#eq:grow-sequence}
Supponi che non esista per qualche $k$. Per $h = Rf \neq 0$ nell'immagine questo significa che $\|Rh\| = \|\Delta f\| > \frac1k \|h\|$. L'immagine è densa e $R$ è continua, quindi $\|Rh\| \geq \frac1k \|h\|$ per ogni $h \in \ell^2(G)$. Allora $\langle h, \Delta h \rangle = \|Rh\|^2 \geq k^{-2} \|h\|^2$ per ogni $h$, contro la parte 2 del @lem:grow-laplacian.

*Passo 2: funzioni su $G$.* Per l'@eq:grow-energy la somma dei numeri $\| \rho(s) f_k - f_k \|^2$ al variare di $s \in S$ è $2|S| \cdot \|Rf_k\|^2 = 2|S|$. Quindi per ogni $k$ uno di essi è almeno $2$. Un certo $s_0 \in S$ compare per infiniti $k$, e teniamo solo questi $k$. Sia $v_k$ il versore nella direzione di $\rho(s_0) f_k - f_k$, e
$$ F_k(g) = \operatorname{Re} \langle v_k, \rho(g) f_k - f_k \rangle \qquad \text{per } g \in G . $$
Allora $F_k(1) = 0$ e $F_k(s_0) = \| \rho(s_0) f_k - f_k \| \geq \sqrt2$. Per $s \in S$ si ha
$$ F_k(gs) - F_k(g) = \operatorname{Re} \langle v_k, \rho(g) (\rho(s) f_k - f_k) \rangle . $$
Poiché $\rho(g)$ è unitario, il valore assoluto di questo numero è al più $\| \rho(s) f_k - f_k \| \leq \sqrt{2|S|}$. La media su $s$ è $-\operatorname{Re} \langle v_k, \rho(g) \Delta f_k \rangle$, e il suo valore assoluto è al più $\| \Delta f_k \| \leq \frac1k$.

*Passo 3: un limite.* Per ogni $g$ i numeri $F_k(g)$ sono limitati da $\sqrt{2|S|} \, |g|$. Sia $g_1, g_2, \dots$ un elenco degli elementi di $G$. Scegli una sottosuccessione delle $F_k$ che converge in $g_1$, una sottosuccessione di questa che converge in $g_2$, e così via. La successione diagonale converge in ogni $g$ a un numero $F(g)$. I tre fatti del Passo 2 passano al limite. Quindi $\operatorname{Lip}(F) \leq \sqrt{2|S|}$, $F$ è armonica, $F(1) = 0$ e $F(s_0) \geq \sqrt2$.
:::

La prossima sezione mostra che ce ne sono poche.

## Funzioni armoniche su una palla

Su una palla possiamo calcolare. Sia $G$ infinito e scegli dei valori qualsiasi sulla sfera di raggio $n$. Esiste esattamente una funzione su $B(n)$ con questi valori che è armonica nei punti di $B(n - 1)$. Per vederlo, sia $E(f)$ la somma di $|f(xs) - f(x)|^2$ su tutti gli $x \in B(n - 1)$ e $s \in S$, dove un lato interno a $B(n - 1)$ conta la metà per ogni direzione. $E$ è una funzione quadratica dei valori interni, ed è minima dove tutte le sue derivate parziali sono $0$. Questa è l'@eq:grow-harmonic. Esiste un valore minimo, e due soluzioni hanno una differenza con valori $0$ sulla sfera, che è $0$ per il @lem:grow-maximum.

::: algorithm alg:grow-harmonic (Estensione armonica)
*In ingresso:* gli elementi di $B(n)$ in un gruppo infinito con i loro vicini, e i valori $f(x)$ per $|x| = n$. *In uscita:* la funzione armonica su $B(n)$ con questi valori.

1. Scegli dei valori iniziali per $|x| < n$. Calcola $r(x) = \sum_s (f(xs) - f(x))$ per questi $x$, e poni $p = r$.
2. Finché $\|r\|$ è maggiore di una soglia data, sposta $f$ nella direzione $p$ fino al punto in cui $E$ è minima, e calcola il nuovo $r$. Poi prendi una nuova direzione $p$ con la regola del [[conjugate-gradient|metodo del gradiente coniugato]].
:::

Un giro del passo 2 richiede circa $|S| \, b(n - 1)$ operazioni.

```go file=examples/G17/growth/harmonic.go region=harmonic
// Extend cambia f[0], ..., f[m-1] in modo che f sia armonica in questi punti.
// Glgli altri valori restano. next[x] contiene le posizioni dei punti xs. Rende
// minima la somma dei quadrati (f(xs) - f(x))^2 con il metodo del gradiente coniugato.
func Extend(next [][]int, m int, f []float64, eps float64) {
    slope := func(f []float64) []float64 {
        r := make([]float64, m)
        for x := range r {
            for _, y := range next[x] {
                r[x] += f[y] - f[x]
            }
        }
        return r
    }
    r := slope(f)
    p := make([]float64, len(f)) // la direzione di un passo, 0 sulla sfera
    copy(p, r)
    for size := dot(r, r); size > eps*eps; {
        q := slope(p)
        step := -size / dot(q, p[:m])
        for x := range r {
            f[x] += step * p[x]
            r[x] += step * q[x]
        }
        last := size
        size = dot(r, r)
        for x := range r {
            p[x] = r[x] + size/last*p[x]
        }
    }
}
```

::: check chk:grow-harmonic
1. $p^2 + q^2$ è armonica su $\mathbb{Z}^2$? E $p^3 - 3pq^2$?
2. Quali funzioni armoniche ha un gruppo finito?
3. Sia $u$ armonica su $G$ e $g \in G$. La funzione $x \mapsto u(xg)$ è sempre armonica?
:::
