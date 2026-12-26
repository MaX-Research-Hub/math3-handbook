---
title: Estensioni cicliche
source: content/A5-galois-theory/08-radicals/03-kumm-cyclic.md
source_hash: "7cfaced1"
translator: agent
reviewed_by: ""
---

Il @thm:kumm-pure afferma che l'aggiunta di una radice $n$-esima dà un'estensione ciclica, quando sono presenti le radici $n$-esime dell'unità. Questa sezione dimostra il viceversa: ogni estensione ciclica di grado $n$ è generata da una radice $n$-esima. La radice si costruisce dall'estensione mediante una somma pesata di coniugate, la risolvente di Lagrange.

## Risolventi di Lagrange

::: definition def:kumm-resolvent (Risolvente di Lagrange)
Sia $L/K$ un'estensione di Galois il cui gruppo è ciclico di ordine $n$, generato da $\sigma$. Sia $\zeta \in K$ con $\zeta^n = 1$ e sia $\theta \in L$. La **risolvente di Lagrange** di $\theta$ rispetto a $\zeta$ è
$$ (\zeta, \theta) = \theta + \zeta\sigma(\theta) + \zeta^2\sigma^2(\theta) + \dots + \zeta^{n-1}\sigma^{n-1}(\theta) . $$
:::

::: lean def:kumm-resolvent
:::

La risolvente è una somma delle coniugate di $\theta$, ciascuna con una radice dell'unità come peso (@fig:kumm-resolvent). Applicando $\sigma$ ogni coniugata si sposta di una posizione. Poiché $\sigma$ fissa $\zeta \in K$, $\sigma^n = 1$ e $\zeta^n = 1$, si ha
$$ \sigma((\zeta, \theta)) = \sum_{k=0}^{n-1} \zeta^k\sigma^{k+1}(\theta) = \zeta^{-1}\sum_{k=0}^{n-1} \zeta^{k+1}\sigma^{k+1}(\theta) = \zeta^{-1}(\zeta, \theta) . $$
Quindi $\sigma$ moltiplica la risolvente per $\zeta^{-1}$, e $\sigma((\zeta, \theta)^n) = \zeta^{-n}(\zeta, \theta)^n = (\zeta, \theta)^n$. La potenza $n$-esima è fissata da tutto il gruppo, quindi appartiene a $K$.

::: figure fig:kumm-resolvent {fig=a5-kumm-resolvent width=0.85}
La risolvente di Lagrange di $\theta = 2\cos(2\pi/9)$ nel campo cubico ciclico di $x^3 - 3x + 1$, rispetto a $\omega$. Le tre coniugate $\theta$, $\sigma(\theta)$, $\sigma^2(\theta)$ stanno sull'asse reale. Pesate con $1$, $\omega$, $\omega^2$, danno $(\omega, \theta) = 3e^{2\pi i/9}$, il cui cubo $27\omega$ appartiene a $\mathbb{Q}(\omega)$.
:::

## Le estensioni cicliche sono estensioni di Kummer

::: theorem thm:kumm-cyclic (Estensioni cicliche)
Sia $K$ un campo di caratteristica 0 che contiene una radice primitiva $n$-esima dell'unità $\zeta$. Sia $L/K$ un'estensione di Galois con gruppo ciclico di ordine $n$. Allora $L = K(\beta)$ per un certo $\beta \in L$ con $\beta^n \in K$.
:::

::: proof
Sia $\sigma$ un generatore di $\operatorname{Gal}(L/K)$. Gli automorfismi $1, \sigma, \dots, \sigma^{n-1}$ sono distinti e ciascuno, ristretto a $L^\times$, è un carattere $L^\times \to L^\times$. Per il teorema di Dedekind (@thm:ftgt-dedekind) la combinazione
$$ \theta \mapsto \theta + \zeta\sigma(\theta) + \dots + \zeta^{n-1}\sigma^{n-1}(\theta) $$
non è identicamente nulla su $L^\times$, poiché i suoi coefficienti non sono tutti nulli. Esiste quindi $\theta \in L^\times$ tale che $\beta = (\zeta, \theta) \neq 0$. Come calcolato sopra, $\sigma^j(\beta) = \zeta^{-j}\beta$ per ogni $j$, e $\beta^n \in K$. Poiché $\zeta$ è primitiva e $\beta \neq 0$, gli elementi $\zeta^{-j}\beta$ per $j = 0, \dots, n - 1$ sono distinti. Quindi solo l'identità di $\operatorname{Gal}(L/K)$ fissa $\beta$. Per il teorema fondamentale (@thm:ftgt-fundamental), $\operatorname{Gal}(L/K(\beta)) = 1$ dà $K(\beta) = L$.
:::

::: lean thm:kumm-cyclic
:::

Insieme, il @thm:kumm-pure e il @thm:kumm-cyclic dicono questo. Su un campo di caratteristica 0 dotato di una radice primitiva $n$-esima dell'unità, le estensioni cicliche di grado $n$ sono esattamente i campi $K(\sqrt[n]{a})$ con $x^n - a$ irriducibile. La dimostrazione dice anche come trovare $\sqrt[n]{a}$: si provano le risolventi $(\zeta, \theta)$ finché una non è diversa da 0. Spesso $\theta$ può essere un generatore di $L$.

::: example ex:kumm-cyclic-cubic (Un'estensione ciclica di grado 3 come estensione di Kummer)
Sia $K = \mathbb{Q}(\omega)$ e sia $L$ il campo di spezzamento di $x^3 - 3x + 1$ su $K$. Le sue radici sono $a_1 = 2\cos(2\pi/9)$, $a_2 = a_1^2 - 2$ e $a_4 = a_2^2 - 2$, come nel @pit:kumm-contained. Il polinomio di terzo grado è irriducibile su $K$, poiché $a_1$ ha grado 3 su $\mathbb{Q}$ e $K$ ha grado 2. Quindi $L = K(a_1)$ è ciclico di grado 3 su $K$, con $\sigma(a_1) = a_2$, $\sigma(a_2) = a_4$ e $\sigma(a_4) = a_1$. Le risolventi di $\theta = a_1$ sono
$$ r_1 = a_1 + \omega a_2 + \omega^2 a_4, \qquad r_2 = a_1 + \omega^2 a_2 + \omega a_4 . $$
Sia $\zeta = e^{2\pi i/9}$, così che $a_k = \zeta^k + \zeta^{-k}$ e $\omega = \zeta^3$. Allora $\omega a_2 = \zeta^5 + \zeta$ e $\omega^2 a_4 = \zeta + \zeta^2$, quindi
$$ r_1 = 3\zeta + \zeta^2 + \zeta^5 + \zeta^8 = 3\zeta + \zeta^2(1 + \omega + \omega^2) = 3\zeta . $$
Il coniugio complesso dà $r_2 = \bar r_1 = 3\zeta^{-1}$. Quindi $r_1^3 = 27\omega$, $r_2^3 = 27\omega^2$ e $r_1 r_2 = 9$. Poiché $a_1 + a_2 + a_4 = 0$, sommando le risolventi si ottiene
$$ a_1 = \frac{r_1 + r_2}{3} = \frac{\sqrt[3]{27\omega} + \sqrt[3]{27\omega^2}}{3} , $$
con le radici cubiche scelte in modo che il loro prodotto sia 9. Quindi $L = K(\zeta) = K(\sqrt[3]{\omega})$, come promette il @thm:kumm-cyclic: $\zeta = r_1/3$ appartiene a $L$ e $a_1 = \zeta + \zeta^{-1}$ appartiene a $K(\zeta)$.
:::

L'algoritmo seguente calcola le risolventi di radici numeriche. Date le coniugate $\theta, \sigma(\theta), \dots, \sigma^{n-1}(\theta)$ nel loro ordine ciclico, calcola $(\zeta, \theta)$ e la sua potenza $n$-esima. La potenza $n$-esima deve appartenere a $K$, il che fornisce una verifica sull'ordine delle coniugate.

::: algorithm alg:kumm-resolvent (Risolvente di Lagrange di coniugate numeriche)
1. siano $r_0, \dots, r_{n-1}$ le coniugate di $\theta$, con $r_k = \sigma^k(\theta)$
2. Poni $s \gets 0$ e $z \gets 1$
3. per $k = 0, \dots, n - 1$: $s \gets s + z r_k$, poi $z \gets z\zeta$
4. restituisci $s$ e $s^n$
:::

```go file=examples/A5/radicals/radicals.go region=resolvent
var s complex128
zk := complex(1, 0)
for _, x := range r {
    s += zk * x // the weight z^k on the k-th root
    zk *= z
}
return s
```

Lagrange inventò le risolventi nel 1771 per spiegare perché le equazioni di terzo e di quarto grado sono risolubili [@lagrange1771]. Per il polinomio di terzo grado, il cubo $r_1^3$ della risolvente assume solo due valori, $r_1^3$ e $r_2^3$, sotto le sei permutazioni delle radici (@exr:splf-lagrange). Questi due valori sono le radici di un'equazione di secondo grado. Per il polinomio di quinto grado, la risolvente analoga assume troppi valori, e Lagrange sospettò che non esistesse nessuna formula.

::: check chk:kumm-cyclic
1. Sia $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ e $K = \mathbb{Q}(\sqrt 2)$, con $\sigma(\sqrt 3) = -\sqrt 3$. Calcola $(-1, \sqrt 2 + \sqrt 3)$ e il suo quadrato.
2. Con $\zeta = 1$, che cos'è $(1, \theta)$? Perché non serve come generatore?
3. Nell'@ex:kumm-cyclic-cubic, calcola $\sigma(r_1)$ e $\sigma(r_2)$ mediante $r_1$ e $r_2$.
:::
