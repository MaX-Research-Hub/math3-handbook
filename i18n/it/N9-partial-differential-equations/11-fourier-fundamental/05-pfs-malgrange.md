---
title: Ogni equazione a coefficienti costanti
source: content/N9-partial-differential-equations/11-fourier-fundamental/05-pfs-malgrange.md
source_hash: "157b3842"
translator: agent
reviewed_by: ""
---

## Allontanarsi dagli zeri

Gli zeri del simbolo stanno nei punti reali $\xi$. La moltiplicazione per un'esponenziale allontana l'operatore da lì (@fig:pfs-shift). Per $\lambda \in \mathbb{R}$, $\eta \in \mathbb{R}^n$ e una distribuzione $T$, la regola del prodotto dà $\partial_l (e^{\lambda\eta \cdot x} T) = e^{\lambda\eta \cdot x} (\partial_l + \lambda\eta_l) T$. Applica più volte questa regola:
$$ P(\partial) \big( e^{\lambda\eta \cdot x} T \big) = e^{\lambda\eta \cdot x} \, P(\partial + \lambda\eta) T . $$ {#eq:pfs-shift}
Il simbolo di $P(\partial + \lambda\eta)$ è $P(2\pi i\xi + \lambda\eta)$. In generale ha ancora zeri per ogni $\lambda$, ma formano un insieme di misura $0$. Wagner non prende il reciproco [@wagner2009]. Prende il quoziente $\overline{P}/P$ di modulo $1$, che lascia un errore, e combina più valori di $\lambda$ in modo che gli errori si cancellino.

::: lemma lem:pfs-weights (I pesi)
Siano $\lambda_0, \dots, \lambda_m$ numeri reali distinti e $a_j = \prod_{l \ne j} \frac{1}{\lambda_j - \lambda_l}$, con $0 \le l \le m$. Allora $\sum_{j=0}^m a_j \lambda_j^q = 0$ per $q = 0, \dots, m - 1$, e $\sum_{j=0}^m a_j \lambda_j^m = 1$.
:::

::: proof
Sia $Q$ un polinomio di grado al più $m$. Allora $Q(\lambda) = \sum_j Q(\lambda_j) \prod_{l \ne j} \frac{\lambda - \lambda_l}{\lambda_j - \lambda_l}$, perché entrambi i membri hanno grado al più $m$ e coincidono in $m + 1$ punti. Il coefficiente di $\lambda^m$ nel secondo membro è $\sum_j a_j Q(\lambda_j)$. Prendi $Q(\lambda) = \lambda^q$.
:::

::: lean lem:pfs-weights
:::

## Il teorema

::: theorem thm:pfs-malgrange (Teorema di Malgrange-Ehrenpreis) {lean="none: Mathlib has no Malgrange-Ehrenpreis theorem and no operator P(D) on distributions"}
Sia $P$ un polinomio in $n$ variabili a coefficienti complessi, non il polinomio nullo. Allora $P(\partial)$ ha una soluzione fondamentale $E \in \mathcal{D}'(\mathbb{R}^n)$.

Sia $m$ il grado di $P$ e $P_m = \sum_{|\alpha| = m} a_\alpha z^\alpha$. Scegli $\eta \in \mathbb{R}^n$ con $P_m(\eta) \ne 0$, numeri reali distinti $\lambda_0, \dots, \lambda_m$, e i pesi $a_j$ del @lem:pfs-weights. Allora
$$ E = \frac{1}{\overline{P_m(2\eta)}} \sum_{j=0}^m a_j \, e^{\lambda_j \eta \cdot x} \, T_j , \qquad \hat T_j(\xi) = \frac{\overline{P(2\pi i\xi + \lambda_j\eta)}}{P(2\pi i\xi + \lambda_j\eta)} , $$ {#eq:pfs-wagner}
è una soluzione fondamentale.
:::

Il primo enunciato è il **teorema di Malgrange-Ehrenpreis**, che in N7 è enunciato senza dimostrazione (@thm:lcvx-malgrange-ehrenpreis). Per il polinomio nullo non vale, poiché $0 \ne \delta$.

::: proof
Il piano: $P(\partial)$ del termine $j$ è un polinomio in $\lambda_j$, e i pesi eliminano le sue potenze inferiori.

*Passo 1: gli zeri di un polinomio non nullo su $\mathbb{R}^n$ hanno misura $0$.* Per $n = 1$ sono in numero finito. Per $n > 1$ ordina il polinomio rispetto alle potenze di $\xi_n$. Un coefficiente è un polinomio non nullo in $\xi_1, \dots, \xi_{n-1}$. Per induzione è $0$ solo su un insieme di misura nulla di $\mathbb{R}^{n-1}$. Per tutti gli altri $(\xi_1, \dots, \xi_{n-1})$ c'è un numero finito di zeri $\xi_n$, e il teorema di Fubini dà la misura $0$. In particolare esiste $\eta$ con $P_m(\eta) \ne 0$.

*Passo 2: il denominatore.* Fissa $\lambda \in \mathbb{R}$. La funzione $p(\xi) = P(2\pi i\xi + \lambda\eta)$ è un polinomio in $\xi$. La sua parte di grado $m$ è $(2\pi i)^m P_m(\xi)$, quindi $p$ non è il polinomio nullo, e i suoi zeri hanno misura $0$.

*Passo 3: la formula ha senso.* Per il Passo 2 il quoziente $\bar p/p$ è definito q.o. È misurabile e ha modulo $1$. Quindi è una distribuzione temperata (@prop:tdis-examples) e la trasformata di una $T_j \in \mathcal{S}'(\mathbb{R}^n)$ (@thm:tdis-isomorphism). Poiché $e^{\lambda_j\eta \cdot x}$ è liscia, $e^{\lambda_j\eta \cdot x} T_j$ è una distribuzione. In generale non è temperata.

*Passo 4: un termine.* Fissa $j$ e scrivi $\lambda = \lambda_j$ e $T = T_j$. Per l'@eq:pfs-symbol la trasformata di $P(\partial + \lambda\eta)T$ è $p \cdot \frac{\bar p}{p} = \bar p$ q.o. Sia $\overline P$ il polinomio i cui coefficienti sono i coniugati di quelli di $P$. Poiché $\xi$, $\lambda$ ed $\eta$ sono reali, $\bar p(\xi) = \overline P(-2\pi i\xi + \lambda\eta)$. Questo è il simbolo di $\overline P(-\partial + \lambda\eta)$, e $\hat\delta = 1$. Quindi $P(\partial + \lambda\eta)T = \overline P(\lambda\eta - \partial)\delta$.

Per l'@eq:pfs-shift, $P(\partial)(e^{\lambda\eta \cdot x}T) = e^{\lambda\eta \cdot x} \, \overline P(\lambda\eta - \partial)\delta$. Porta l'esponenziale a destra. Per la regola del prodotto $e^{\lambda\eta \cdot x} (\lambda\eta_l - \partial_l) S = (2\lambda\eta_l - \partial_l)(e^{\lambda\eta \cdot x} S)$ per ogni distribuzione $S$. Inoltre $e^{\lambda\eta \cdot x} \delta = \delta$. Perciò
$$ P(\partial) \big( e^{\lambda\eta \cdot x} T \big) = \overline P(2\lambda\eta - \partial) \delta . $$ {#eq:pfs-one-term}

*Passo 5: la somma.* Il secondo membro è un polinomio in $\lambda$ di grado al più $m$, i cui coefficienti sono distribuzioni. La potenza $\lambda^m$ viene solo dai termini $\overline{a_\alpha} (2\lambda\eta)^\alpha$ con $|\alpha| = m$. Quindi il suo coefficiente è $\overline{P_m(2\eta)} \, \delta$, con $P_m(2\eta) = 2^m P_m(\eta) \ne 0$. Moltiplica per $a_j$ e somma su $j$. Per il @lem:pfs-weights resta solo il coefficiente di $\lambda^m$. Quindi $P(\partial)E = \delta$.
:::

::: figure fig:pfs-shift {fig=n9-pfs-shift width=0.75}
L'operatore $\frac{d^2}{dx^2} + 1$ con $\eta = 1$. Al variare di $\xi$ in $\mathbb{R}$, il punto $s = 2\pi i\xi + \lambda$ percorre la retta verticale $\operatorname{Re} s = \lambda$. La retta $\lambda = 0$ contiene i due zeri $\pm i$ di $s^2 + 1$. Le tre rette $\lambda = 1, 2, 3$ li evitano, e i loro pesi sono $\frac12$, $-1$ e $\frac12$.
:::

::: example ex:pfs-wagner (La formula di Wagner per due operatori sulla retta)
Sia $\eta = 1$, e siano tutti i $\lambda_j$ positivi. Per $\lambda > 0$ e $s = 2\pi i\xi + \lambda$ la funzione $\frac1s$ è la trasformata di $H(x)e^{-\lambda x}$.

Prendi $P(\partial) = \frac{d}{dx}$, con $m = 1$ e $\overline{P_1(2)} = 2$. Allora $\bar s = 2\lambda - s$, e $\bar s/s = -1 + \frac{2\lambda}{s}$. Quindi $e^{\lambda x} T = -\delta + 2\lambda H(x)$. I pesi eliminano $-\delta$, e l'@eq:pfs-wagner dà $E = \frac12 \cdot 2H = H$.

Prendi $P(\partial) = \frac{d^2}{dx^2} + 1$, con $m = 2$ e $\overline{P_2(2)} = 4$. Il coniugato di $s^2 + 1$ è $(2\lambda - s)^2 + 1$, quindi il quoziente è $1 + \frac{4\lambda^2 - 4\lambda s}{s^2 + 1}$. Le funzioni $\frac{1}{s^2 + 1}$ e $\frac{s}{s^2 + 1}$ sono le trasformate di $e^{-\lambda x} H(x) \sin x$ e $e^{-\lambda x} H(x) \cos x$. Quindi $e^{\lambda x} T = \delta + 4\lambda^2 H(x) \sin x - 4\lambda H(x) \cos x$. Resta solo $\lambda^2$, e $E = H(x) \sin x$. Questa è la soluzione dell'@ex:pfs-oscillator.

Se tutti i $\lambda_j$ sono negativi, ottieni $-H(-x) \sin x$. Quindi il risultato dipende dalla scelta dei $\lambda_j$.
:::

Per la @prop:lcvx-solve ogni equazione $P(\partial)u = f$ con $P \ne 0$ e $f \in C_c^\infty(\mathbb{R}^n)$ ha una soluzione liscia su $\mathbb{R}^n$. La soluzione può non essere temperata. È noto che esiste sempre una soluzione fondamentale temperata: è un teorema più difficile di Hörmander [@hormander1958] e di Łojasiewicz [@lojasiewicz1959] che non usiamo. Per coefficienti variabili il teorema non vale, già nell'ordine $1$ (@exr:pfs-lewy1957).

::: algorithm alg:pfs-wagner (I pesi nella formula di Wagner)
In ingresso: numeri reali distinti $\lambda_0, \dots, \lambda_m$. In uscita: i pesi $a_0, \dots, a_m$.

1. Per ogni $j$ parti da $a_j = 1$, e dividi per $\lambda_j - \lambda_l$ per ogni $l \ne j$.
2. Verifica che $\sum_j a_j\lambda_j^q$ sia $0$ per $q < m$ e $1$ per $q = m$, a meno degli arrotondamenti.
:::

```go file=examples/N9/fourier/fourier.go region=wagner
// Weights returns the numbers a_j, the product of 1/(x_j - x_l) over l != j.
func Weights(x []float64) []float64 {
    a := make([]float64, len(x))
    for j := range x {
        a[j] = 1
        for l := range x {
            if l != j {
                a[j] /= x[j] - x[l]
            }
        }
    }
    return a
}
```

I pesi hanno segni diversi e possono essere grandi, quindi i numeri $\lambda_j$ non dovrebbero essere troppo vicini.

::: check chk:pfs-malgrange
1. Che cosa dà l'@eq:pfs-wagner per $m = 0$, cioè $P = c \ne 0$?
2. Per $P(\partial) = \partial_t^2 - \Delta$ su $\mathbb{R}^n \times \mathbb{R}$, puoi prendere $\eta = (e_1, 1)$? Trova un $\eta$ che va bene.
3. Dove la dimostrazione usa che i coefficienti sono costanti?
:::
