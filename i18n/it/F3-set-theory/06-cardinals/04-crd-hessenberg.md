---
title: Il prodotto di un cardinale con sé stesso
source: content/F3-set-theory/06-cardinals/04-crd-hessenberg.md
source_hash: "526fedb9"
translator: agent
reviewed_by: ""
---

L'accoppiamento della sezione precedente mostra che $\aleph_0 \cdot \aleph_0 = \aleph_0$. Il teorema principale di questa sezione è lo stesso fatto per ogni cardinale infinito: $\kappa \cdot \kappa = \kappa$. La dimostrazione pone un buon ordinamento sulle coppie di ordinali e mostra per induzione che le coppie di $\omega_\alpha$ hanno tipo $\omega_\alpha$.

## L'ordine canonico

L'enumerazione di Cantor ordina le coppie per la loro diagonale $x + y$. Per ordinali più grandi la somma del Capitolo 5 non è simmetrica, e usiamo invece il massimo. Le coppie sono enumerate quadrato per quadrato, come nella @fig:crd-opening.

::: definition def:crd-canonical-order (Ordine canonico)
Per coppie di ordinali, $(\alpha, \beta) \lhd (\gamma, \delta)$ quando

1. $\max(\alpha, \beta) < \max(\gamma, \delta)$, oppure
2. $\max(\alpha, \beta) = \max(\gamma, \delta)$ e $\alpha < \gamma$, oppure
3. $\max(\alpha, \beta) = \max(\gamma, \delta)$, $\alpha = \gamma$ e $\beta < \delta$.

Questa relazione è l'ordine canonico delle coppie di ordinali.
:::

::: lean def:crd-canonical-order
:::

L'ordine confronta prima gli strati, e dentro uno strato è l'ordine lessicografico. Ordina quindi le coppie secondo la terna $(\max(\alpha, \beta), \alpha, \beta)$, confrontata da sinistra a destra.

::: proposition prop:crd-canonical-order (L'ordine canonico è un buon ordinamento)
1. Per ogni ordinale $\theta$, l'ordine canonico è un buon ordinamento su $\theta \times \theta$.
2. Se $\delta = \max(\beta, \gamma)$, allora ogni predecessore di $(\beta, \gamma)$ appartiene a $(\delta + 1) \times (\delta + 1)$.
3. L'insieme $\theta \times \theta$ è un segmento iniziale dell'ordine canonico su tutte le coppie di ordinali.
:::

::: proof
1. L'applicazione $(\alpha, \beta) \mapsto (\max(\alpha, \beta), \alpha, \beta)$ è iniettiva e trasporta l'ordine canonico nell'ordine lessicografico su $\theta \times \theta \times \theta$. Questo ordine è un buon ordinamento, per la @prop:wo-lex-product usata due volte. Un sottoinsieme di un buon ordinamento è ben ordinato.
2. Un predecessore $(\alpha, \alpha')$ soddisfa $\max(\alpha, \alpha') \le \delta$, quindi $\alpha \le \delta$ e $\alpha' \le \delta$.
3. Se $(\alpha, \alpha') \lhd (\beta, \gamma)$ e $\beta, \gamma < \theta$, allora $\max(\alpha, \alpha') \le \max(\beta, \gamma) < \theta$, quindi $(\alpha, \alpha') \in \theta \times \theta$.
:::

::: lean prop:crd-canonical-order
:::

Su $\omega \times \omega$, il quadrato $n \times n$ contiene le prime $n^2$ coppie. Lo strato di $m$ contiene le $m$ coppie $(0, m), \dots, (m - 1, m)$, e poi le $m + 1$ coppie $(m, 0), \dots, (m, m)$. Questo determina la posizione di ogni coppia.

::: algorithm alg:crd-canonical-order (Posizione nell'ordine canonico di $\omega \times \omega$)
1. dati: una coppia $(x, y)$ di numeri naturali
2. poni $m = \max(x, y)$, lo strato della coppia
3. se $x < m$: restituisci $m^2 + x$
4. altrimenti: restituisci $m^2 + m + y$
:::

In Go, la posizione e la sua inversa sono

```go file=examples/F3/pairing/pairing.go region=canonical
m := max(x, y) // the shell of the pair
if x < m {
    return m*m + x // (0, m), (1, m), ..., (m-1, m)
}
return m*m + m + y // then (m, 0), (m, 1), ..., (m, m)
```

```go file=examples/F3/pairing/pairing.go region=canonical-inverse
m := isqrt(z) // the shell: m*m <= z < (m+1)*(m+1)
r := z - m*m
if r < m {
    return r, m
}
return m, r - m
```

I test verificano che la posizione sia coerente con l'ordine, cioè che $(a, b) \lhd (c, d)$ esattamente quando la posizione di $(a, b)$ è minore. Verificano anche che ogni quadrato $n \times n$ occupi le posizioni minori di $n^2$, per $n \le 300$. Quindi l'ordine canonico su $\omega \times \omega$ ha tipo $\omega$.

## Teorema di Hessenberg

::: theorem thm:crd-hessenberg (Teorema di Hessenberg)
Per ogni ordinale $\alpha$, l'ordine canonico su $\omega_\alpha \times \omega_\alpha$ ha tipo d'ordine $\omega_\alpha$. Quindi $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$, e $\kappa \cdot \kappa = \kappa$ per ogni cardinale infinito $\kappa$.
:::

::: proof
Usiamo l'induzione su $\alpha$, mediante il @thm:tfr-induction. Supponiamo che il risultato valga per ogni $\xi < \alpha$, e sia $\theta$ il tipo dell'ordine canonico su $\omega_\alpha \times \omega_\alpha$.

Per prima cosa, $\omega_\alpha \le \theta$. L'applicazione $\beta \mapsto (\beta, \beta)$ manda $\omega_\alpha$ in $\omega_\alpha \times \omega_\alpha$ e conserva l'ordine. Un'applicazione che conserva l'ordine da un buon ordinamento in un altro buon ordinamento non può abbassare il tipo. La sua immagine ha tipo $\omega_\alpha$, e un sottoinsieme di un buon ordinamento ha tipo al più quello dell'intero.

Ora supponi che $\omega_\alpha < \theta$. Allora l'isomorfismo da $\theta$ a $\omega_\alpha \times \omega_\alpha$ manda l'ordinale $\omega_\alpha$ in qualche coppia $(\beta, \gamma)$. I suoi predecessori formano un insieme di tipo $\omega_\alpha$, quindi sono $\aleph_\alpha$. Sia $\delta = \max(\beta, \gamma)$. Per la @prop:crd-canonical-order, tutti questi predecessori appartengono a $(\delta + 1) \times (\delta + 1)$.

Poiché $\delta < \omega_\alpha$ e $\omega_\alpha$ è un ordinale limite infinito, anche $\delta + 1 < \omega_\alpha$. Sia $\mu = |\delta + 1|$, quindi $\mu < \aleph_\alpha$, dato che $\omega_\alpha$ è iniziale. Se $\mu$ è finito, allora $\mu \cdot \mu$ è finito. Se $\mu$ è infinito, allora $\mu = \aleph_\xi$ per un certo $\xi < \alpha$, per la @prop:crd-alephs, e $\mu \cdot \mu = \mu$ per l'ipotesi induttiva. In ogni caso $|(\delta + 1) \times (\delta + 1)| < \aleph_\alpha$. Eppure questo insieme contiene $\aleph_\alpha$ predecessori: una contraddizione. Quindi $\theta = \omega_\alpha$.

Un tipo d'ordine $\omega_\alpha$ dà una biiezione da $\omega_\alpha \times \omega_\alpha$ su $\omega_\alpha$, quindi $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$. Ogni cardinale infinito è un qualche $\aleph_\alpha$.
:::

::: lean thm:crd-hessenberg
:::

La @fig:crd-canonical-square mostra il passo della dimostrazione. La coppia in posizione $\omega_\alpha$ avrebbe $\aleph_\alpha$ predecessori, ma questi stanno in un quadrato troppo piccolo.

::: figure fig:crd-canonical-square {fig=f3-crd-canonical-square width=0.45}
I predecessori di una coppia nell'ordine canonico di $\omega_\alpha \times \omega_\alpha$. Quando $\max(\beta, \gamma) = \delta$, ogni coppia precedente a $(\beta, \gamma)$ appartiene al quadrato colorato $(\delta + 1) \times (\delta + 1)$.
:::

Il teorema determina la somma e il prodotto di due cardinali qualsiasi, se almeno uno è infinito.

::: proposition prop:crd-max (Somme e prodotti sono massimi)
Siano $\kappa$ e $\lambda$ cardinali, con almeno uno infinito. Allora

$$
\kappa + \lambda = \max(\kappa, \lambda),
$$

e se entrambi sono non nulli, allora $\kappa \cdot \lambda = \max(\kappa, \lambda)$.
:::

::: proof
Sia $\mu = \max(\kappa, \lambda)$, un cardinale infinito. Per il punto 5 della @prop:crd-laws, e con $2 \le \mu$,

$$
\mu \le \kappa + \lambda \le \mu + \mu = 2 \cdot \mu \le \mu \cdot \mu = \mu,
$$

usando il @thm:crd-hessenberg alla fine. Se $\kappa$ e $\lambda$ sono non nulli, allora $\mu = \mu \cdot 1 \le \kappa \cdot \lambda \le \mu \cdot \mu = \mu$.
:::

::: lean prop:crd-max
:::

Quindi $\aleph_3 + \aleph_5 = \aleph_3 \cdot \aleph_5 = \aleph_5$, e $\aleph_0 \cdot \aleph_1 = \aleph_1$. Un insieme di cardinalità $\aleph_\alpha$ è l'unione disgiunta di due insiemi di cardinalità $\aleph_\alpha$, e anche di $\aleph_\alpha$ insiemi di cardinalità $\aleph_\alpha$. Per induzione, $\kappa^n = \kappa$ per ogni $\kappa$ infinito e ogni numero naturale $n \ge 1$, dove $\kappa^n$ è il prodotto di $n$ fattori $\kappa$.

::: pitfall
Ogni passo di questa sezione usa un buon ordinamento. Per un insieme $A$ privo di buon ordinamento, ZF non dimostra che $A \times A \approx A$. Tarski dimostrò che l'enunciato «$A \times A \approx A$ per ogni insieme infinito $A$» implica l'assioma della scelta.
:::

::: check chk:crd-hessenberg
1. Elenca le prime dieci coppie di $\omega \times \omega$ nell'ordine canonico.
2. Quale coppia ha posizione $30$ nell'ordine canonico, secondo l'@alg:crd-canonical-order?
3. Calcola $\aleph_2 + \aleph_0 \cdot \aleph_1$ e $\aleph_\omega \cdot 5$.
:::
