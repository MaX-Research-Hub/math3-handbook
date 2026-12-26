---
title: Frazioni in un anello qualsiasi
source: content/A7-commutative-algebra/02-localization/01-lclz-opening.md
source_hash: "8da8b479"
translator: agent
reviewed_by: ""
---

Per un dominio $R$ e un insieme moltiplicativo $S$ con $0 \notin S$, in A4 abbiamo costruito l'anello delle frazioni $S^{-1}R$ dentro $\operatorname{Frac} R$ (@def:idom-ring-of-fractions). Lì $a/s = b/t$ esattamente quando $at = bs$. Con divisori dello zero questa regola è sbagliata. In $\mathbb{Z}/6$ prendi $S = \{1, 2, 4\}$, le potenze di $2$. Una volta che $2$ è invertibile, $3/1 = 0/1$, come mostrato all'inizio, ma $3 \cdot 1 \neq 0 \cdot 1$. La frazione $3/1$ si annulla perché $2 \cdot 3 = 0$ con $2 \in S$. Quindi la regola deve ammettere un fattore di $S$.

::: definition def:lclz-localization (Localizzazione di un anello)
Sia $A$ un anello e $S$ un insieme moltiplicativo di $A$ (@def:idom-multiplicative-set). Su $A \times S$ poniamo $(a, s) \sim (b, t)$ quando
$$ u(at - bs) = 0 \quad \text{per un certo } u \in S . $$ {#eq:lclz-equivalence}
La **localizzazione di un anello** $A$ rispetto a $S$ è l'insieme $S^{-1}A$ delle classi $a/s$ delle coppie, con
$$ \frac{a}{s} + \frac{b}{t} = \frac{at + bs}{st} , \qquad \frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st} . $$
L'applicazione $\iota : A \to S^{-1}A$, $a \mapsto a/1$, è l'applicazione canonica.
:::

::: lean def:lclz-localization
:::

Questo è il modulo localizzato di A6 (@def:injf-localized-module) per $M = A$, con un prodotto. La relazione è transitiva: se $u(at - bs) = 0$ e $v(bw - ct) = 0$, allora
$$ uvt(aw - cs) = vw \cdot u(at - bs) + us \cdot v(bw - ct) = 0 , $$
e $uvt \in S$. Un calcolo della stessa forma mostra che il prodotto non dipende dalla scelta delle coppie, e gli assiomi dell'anello valgono perché valgono in $A$. Lo zero è $0/1$ e l'uno è $1/1$.

Ne seguono subito due fatti. Primo, $a/1 = 0$ esattamente quando $ua = 0$ per un certo $u \in S$, quindi
$$ \ker \iota = \{ a \in A : ua = 0 \text{ per un certo } u \in S \} . $$ {#eq:lclz-kernel}
Dunque $\iota$ è iniettiva quando $S$ non ha divisori dello zero, come in A4. Secondo, $S^{-1}A = 0$ esattamente quando $0 \in S$, poiché $1/1 = 0/1$ significa $u = 0$ per un certo $u \in S$. Per $\mathbb{Z}/6$ e $S = \{1, 2, 4\}$, l'@eq:lclz-kernel dà $\ker \iota = \{0, 3\}$.

Ogni $\iota(s)$ è invertibile, con inverso $1/s$. Il teorema successivo afferma che $S^{-1}A$ è l'anello più semplice con questa proprietà.

::: theorem thm:lclz-universal (Proprietà universale)
Sia $\varphi : A \to B$ un omomorfismo di anelli tale che $\varphi(s)$ sia un elemento invertibile di $B$ per ogni $s \in S$. Esiste un unico omomorfismo di anelli $\psi : S^{-1}A \to B$ con $\psi \circ \iota = \varphi$, e $\psi(a/s) = \varphi(a)\varphi(s)^{-1}$.
:::

::: proof
Se $\psi$ esiste, allora $\psi(a/s)\varphi(s) = \psi(a/s)\psi(s/1) = \psi(a/1) = \varphi(a)$, quindi $\psi$ è data dalla formula indicata. È ben definita: se $u(at - bs) = 0$, allora $\varphi(u)(\varphi(a)\varphi(t) - \varphi(b)\varphi(s)) = 0$. Poiché $\varphi(u)$, $\varphi(s)$ e $\varphi(t)$ sono invertibili, $\varphi(a)\varphi(s)^{-1} = \varphi(b)\varphi(t)^{-1}$. La formula rispetta somme e prodotti, come $\varphi$.
:::

::: lean thm:lclz-universal
:::

Quindi un anello con la proprietà universale è $S^{-1}A$, a meno di un unico isomorfismo. Per esempio, l'applicazione quoziente $\mathbb{Z}/6 \to \mathbb{Z}/3$ manda $2$ in un elemento invertibile, quindi si fattorizza attraverso $S^{-1}(\mathbb{Z}/6)$, e l'@exr:lclz-z6 mostra che l'applicazione ottenuta è un isomorfismo.

::: algorithm alg:lclz-fraction (Frazioni in una localizzazione di $\mathbb{Z}/n$)
Ingressi: $n \ge 1$ ed elementi $g_1, \dots, g_r$ di $\mathbb{Z}/n$. Uscita: l'insieme moltiplicativo $S$ che generano, e il nucleo $K$ di $\iota$, che dice quando due frazioni sono uguali.

1. Parti con $S = \{1\}$. Finché qualche prodotto $sg_i$ con $s \in S$ non è in $S$, aggiungilo.
2. Poni $a$ in $K$ quando $sa = 0$ per un certo $s \in S$.
3. Per confrontare $a/s$ e $b/t$, verifica se $at - bs \in K$.
:::

Il passo 3 è l'@eq:lclz-equivalence: $u(at - bs) = 0$ per un certo $u \in S$ dice che $at - bs \in K$. Il ciclo del passo 1 si ferma, poiché $S$ cresce dentro un insieme finito.

```go file=examples/A7/localize/localize.go region=fraction
r := &Ring{N: n, S: make([]bool, n), Killed: make([]bool, n)}
r.S[mod(1, n)] = true
for grew := true; grew; { // close S under products with the generators
    grew = false
    for s := 0; s < n; s++ {
        for _, g := range gens {
            if t := mod(s*g, n); r.S[s] && !r.S[t] {
                r.S[t], grew = true, true
            }
        }
    }
}
for a := 0; a < n; a++ {
    for s := 0; s < n; s++ {
        if r.S[s] && mod(s*a, n) == 0 {
            r.Killed[a] = true // a lies in the kernel of Z/n -> S^{-1}(Z/n)
        }
    }
}
```

I test in `examples/A7/localize/localize_test.go` verificano che $\mathbb{Z}/6$ con $2$ invertito ha $3$ classi, con $1/2 = 2$, e che $\mathbb{Z}/8$ con $2$ invertito ha una sola classe.

::: pitfall
L'applicazione canonica può non essere iniettiva, e $S^{-1}A$ può essere $0$. Una frazione $a/s$ è $0$ quando un certo $u \in S$ annulla $a$, non quando $a = 0$. In $\mathbb{Z}/8$ con $S = \{1, 2, 4, 0\}$, ogni frazione è $0$.
:::

::: example ex:lclz-axes-away (Invertire un divisore dello zero)
Sia $A = k[x, y]/(xy)$, l'anello dei due assi, e $S = \{1, x, x^2, \dots\}$. Poiché $x \cdot y = 0$ con $x \in S$, l'@eq:lclz-kernel mette $y$ nel nucleo. L'applicazione $A \to k[x, x^{-1}]$ che annulla $y$ manda $x$ in un elemento invertibile, quindi il @thm:lclz-universal dà un'applicazione $S^{-1}A \to k[x, x^{-1}]$. È suriettiva. Una frazione $a/x^n$ va a $0$ solo quando $a \in (y)$, e allora $xa = 0$, quindi l'applicazione è un isomorfismo. Geometricamente, invertire $x$ elimina i punti dove $x$ si annulla. Ciò che resta dei due assi è l'asse $x$ senza l'origine.
:::

::: check chk:lclz-opening
1. In $\mathbb{Z}/12$ sia $S = \{1, 3, 9\}$. Trova il nucleo di $\iota$.
2. È iniettiva $\mathbb{Z} \to \mathbb{Z}[\tfrac12]$? Perché?
3. In $\mathbb{Z}/6$ con $S = \{1, 2, 4\}$, dimostra che $1/2 = 2/1$.
:::
