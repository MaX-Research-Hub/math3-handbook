---
title: Prodotti tensoriali di campi
source: content/A6-modules/05-tensor-modules/07-tnsm-fields.md
source_hash: "6bf1eae4"
translator: agent
reviewed_by: ""
---

## Aggiungere una radice su un campo più grande

L'@ex:tnsm-gaussian-mod-p e la @prop:tnsm-cc condividono lo schema che segue.

::: theorem thm:tnsm-fields (Prodotti tensoriali con una radice aggiunta) {lean="none: the proof needs an isomorphism from the tensor product with a field made by adjoining a root to a quotient of a polynomial ring, a long construction that is not in Lean yet"}
Siano $k \subseteq L$ campi, $f \in k[x]$ monico di grado $n \geq 1$, e $K = k[x]/(f)$. Sia $f = g_1^{e_1} \cdots g_r^{e_r}$ in $L[x]$, con i $g_i$ distinti, monici e irriducibili.

1. Esiste un isomorfismo di $k$-algebre $K \otimes_k L \cong L[x]/(f)$ con $\bar x^j \otimes c \mapsto c\bar x^j$.
2. $L[x]/(f) \cong L[x]/(g_1^{e_1}) \times \dots \times L[x]/(g_r^{e_r})$.
3. $K \otimes_k L$ ha un nilpotente non nullo esattamente quando qualche $e_i \geq 2$. Se tutti gli $e_i = 1$, è un prodotto di $r$ campi $L[x]/(g_i)$, di gradi $\deg g_i$ su $L$.
:::

::: proof
1. Il punto 3 del @thm:tnsm-algebra, applicato a $\bar x \mapsto \bar x$ e all'inclusione di $L$, dà l'applicazione $h$ del punto 1. È $L$-lineare e manda la base su $L$ $\bar x^j \otimes 1$, $j < n$, di $K \otimes_k L$ (@prop:quo-polys-mod-p, @thm:tnsm-free) nella base $\bar x^j$ di $L[x]/(f)$.

2. Irriducibili monici distinti sono coprimi, quindi gli ideali $(g_i^{e_i})$ sono coprimi a due a due (@def:rcrt-coprime), con prodotto $(f)$. Applichiamo il @thm:rcrt-crt.

3. Se $e_i \geq 2$, la classe di $g_i$ è un nilpotente non nullo in $L[x]/(g_i^{e_i})$. Se tutti gli $e_i = 1$, gli anelli $L[x]/(g_i)$ sono campi (@prop:rquo-irreducible-maximal), e un prodotto di campi non ha nilpotenti non nulli.
:::

## Tre esempi

::: example ex:tnsm-sqrt2 (Due copie di $\mathbb{Q}(\sqrt 2)$)
Sia $K = L = \mathbb{Q}(\sqrt 2)$, con $f = x^2 - 2 = (x - \sqrt 2)(x + \sqrt 2)$ su $L$. Il teorema dà
$$ \mathbb{Q}(\sqrt 2) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 2) \cong \mathbb{Q}(\sqrt 2) \times \mathbb{Q}(\sqrt 2), \qquad a \otimes b \mapsto (ab, \ \sigma(a)b) , $$
dove $\sigma(p + q\sqrt 2) = p - q\sqrt 2$.
:::

::: example ex:tnsm-cube-root (Due copie di $\mathbb{Q}(\sqrt[3]{2})$)
Sia $\alpha = \sqrt[3]{2}$ e $K = L = \mathbb{Q}(\alpha)$. Su $L$,
$$ x^3 - 2 = (x - \alpha)(x^2 + \alpha x + \alpha^2) . $$
Il fattore di secondo grado è irriducibile su $L \subseteq \mathbb{R}$, poiché le sue radici $\alpha\omega$ e $\alpha\omega^2$ non sono reali ($\omega = e^{2\pi i/3}$). Quindi
$$ \mathbb{Q}(\alpha) \otimes_{\mathbb{Q}} \mathbb{Q}(\alpha) \cong \mathbb{Q}(\alpha) \times \mathbb{Q}(\alpha)[x]/(x^2 + \alpha x + \alpha^2) . $$
Il secondo fattore ha grado $6$ su $\mathbb{Q}$ e contiene le radici $\alpha$ e $\bar x$ di $x^3 - 2$, quindi è il campo di spezzamento $\mathbb{Q}(\alpha, \alpha\omega)$.
:::

::: example ex:tnsm-inseparable (Un prodotto tensoriale con un nilpotente)
Sia $k = \mathbb{F}_p(t)$ e $K = k(u)$ con $u^p = t$. Su $K$ l'applicazione di Frobenius (@prop:idom-frobenius-hom) dà
$$ x^p - t = x^p - u^p = (x - u)^p . $$
Quindi un fattore monico di $x^p - t$ in $k[x]$, di grado $j$ con $0 < j < p$, è $(x - u)^j$, e il suo coefficiente $-ju$ di $x^{j-1}$ appartiene a $k$. Poiché $j \neq 0$ in $\mathbb{F}_p$, $u \in k$, quindi $t = (a/b)^p$ per polinomi $a$ e $b$. Ma $\deg(t\,b^p) = 1 + p\deg b$ e $\deg a^p = p \deg a$ sono diversi. Dunque $x^p - t$ è irriducibile su $k$, e $K = k[x]/(x^p - t)$ ha grado $p$.

Qui $r = 1$ ed $e_1 = p$, quindi $K \otimes_k K \cong K[x]/((x - u)^p)$. Allora $\varepsilon = u \otimes 1 - 1 \otimes u$ va nella classe non nulla di $x - u$, e
$$ \varepsilon^p = u^p \otimes 1 - 1 \otimes u^p = t \otimes 1 - 1 \otimes t = 0 , $$
poiché $t \in k$ si sposta da una parte all'altra del segno $\otimes$. Quindi $K \otimes_k K$ non è un prodotto di campi. La @fig:tnsm-inseparable mostra le potenze di $\varepsilon$.
:::

::: figure fig:tnsm-inseparable {fig=a6-tnsm-inseparable width=0.9}
Le potenze di $\varepsilon = u \otimes 1 - 1 \otimes u$ in $K \otimes_k K$ con $K = \mathbb{F}_p(t)(u)$, $u^p = t$, e $p = 2, 3, 5$. Ogni freccia è la moltiplicazione per $\varepsilon$. Le potenze $1, \varepsilon, \dots, \varepsilon^{p-1}$ sono una base di $K \otimes_k K \cong K[x]/((x - u)^p)$ su $K$, e il passo successivo raggiunge $0$.
:::

## Calcolo dei fattori

Per i campi numerici, basta una scomposizione su $\mathbb{Q}$. Siano $C(f)$ e $C(g)$ le matrici compagne di $f$ e $g$ (@def:rcf-companion), con polinomi caratteristici $f$ e $g$ (@thm:rcf-cyclic-companion).

::: lemma lem:tnsm-kronecker-sum (Un generatore per $K \otimes L$) {lean="none: the proof needs the root formula for a resultant and a choice that makes a polynomial squarefree, a long argument that is not in Lean yet"}
Siano $f, g \in \mathbb{Q}[x]$ monici e irriducibili, di gradi $m$ e $n$, con radici complesse $\alpha_1, \dots, \alpha_m$ e $\beta_1, \dots, \beta_n$. Sia $K = \mathbb{Q}[x]/(f)$, $L = \mathbb{Q}[y]/(g)$ e $s \in \mathbb{Q}$. Sia $h$ il polinomio caratteristico di $C(f) \otimes I_n + s\, I_m \otimes C(g)$:
$$ h(t) = \det\bigl(tI_{mn} - C(f) \otimes I_n - s\, I_m \otimes C(g)\bigr) = \prod_{i=1}^m \prod_{j=1}^n (t - \alpha_i - s\beta_j) . $$ {#eq:tnsm-kronecker-sum}
Se $h$ non ha radici multiple, allora $\mathbb{Q}[t]/(h) \cong K \otimes_{\mathbb{Q}} L$ tramite $t \mapsto \tau = \bar x \otimes 1 + s(1 \otimes \bar y)$. Ciò vale per tutti gli $s$ tranne un numero finito.
:::

::: proof
La matrice è a coefficienti razionali, quindi $h \in \mathbb{Q}[t]$. Per la @prop:tp-kronecker-eigen, applicata a $C(f)$ e $s\,C(g)$, i suoi autovalori con le molteplicità sono le somme $\gamma_{ij} = \alpha_i + s\beta_j$, come nell'@eq:tnsm-kronecker-sum.

Sia $\theta : \mathbb{Q}[t] \to A = K \otimes_{\mathbb{Q}} L$, di dimensione $mn$, l'omomorfismo che manda $t$ in $\tau$. Poiché $\dim A$ è finita, $\ker \theta = (p_0)$ per un $p_0$ monico. Il punto 3 del @thm:tnsm-algebra unisce la valutazione in $\alpha_i$ su $K$ e quella in $\beta_j$ su $L$ in $\chi_{ij} : A \to \mathbb{C}$, con $\chi_{ij}(\tau) = \gamma_{ij}$. Quindi $p_0(\gamma_{ij}) = \chi_{ij}(p_0(\tau)) = 0$ per le $mn$ radici distinte di $h$, e quindi $h$ divide $p_0$. Ma $\mathbb{Q}[t]/(p_0)$ si immerge in $A$, quindi $\deg p_0 \leq mn$. Dunque $p_0 = h$, e $\theta$ è suriettiva su $A$.

I polinomi irriducibili su $\mathbb{Q}$ hanno radici distinte, poiché sono coprimi con le loro derivate. Quindi $\gamma_{ij} = \gamma_{kl}$ con $(i, j) \neq (k, l)$ impone $j \neq l$ e $s = (\alpha_k - \alpha_i)/(\beta_j - \beta_l)$. Ciò esclude un numero finito di $s$.
:::

Quindi $K \otimes_{\mathbb{Q}} L \cong \prod_i \mathbb{Q}[t]/(h_i)$ per i fattori irriducibili monici $h_i$ di $h$ (@thm:rcrt-crt). Quando $f, g \in \mathbb{Z}[x]$ e $s \in \mathbb{Z}$, $h \in \mathbb{Z}[t]$. Per il lemma di Gauss (@thm:pring-gauss-lemma) nella forma della @prop:pring-irreducible-over-fraction-field, i suoi fattori monici in $\mathbb{Q}[t]$ hanno coefficienti interi. Quindi possiamo trovare ogni $h_i$ a partire da approssimazioni delle radici e verificarlo esattamente.

::: algorithm alg:tnsm-fields (I fattori di un prodotto tensoriale di campi numerici) {lean="none: the proof that the method is correct rests on the tensor product of fields and the generator lemma of this chapter, which are not in Lean yet"}
Ingressi: $f, g \in \mathbb{Z}[x]$ irriducibili e monici, di gradi $m$ e $n$. Uscita: i fattori irriducibili monici $h_1, \dots, h_r$ di $h$, con $\mathbb{Q}[x]/(f) \otimes_{\mathbb{Q}} \mathbb{Q}[y]/(g) \cong \prod_i \mathbb{Q}[t]/(h_i)$.

1. per $s = 1, 2, 3, \dots$
2. | calcola esattamente $h$, il polinomio caratteristico di $C(f) \otimes I_n + s\, I_m \otimes C(g)$
3. | fermati quando $\gcd(h, h') = 1$
4. calcola le approssimazioni delle $mn$ radici complesse di $h$
5. per $d = 1, 2, \dots, mn$, e per ogni insieme $S$ di $d$ radici non ancora usate
6. | arrotonda i coefficienti di $\prod_{\gamma \in S}(t - \gamma)$ a interi, ottenendo $q$
7. | se $q$ divide esattamente $h$ in $\mathbb{Z}[t]$, restituisci $q$, segna le radici in $S$ come usate e sostituisci $h$ con $h/q$
8. fermati quando $h = 1$
:::

Ogni $q$ è irriducibile, poiché un fattore proprio deriverebbe da un insieme più piccolo, trovato prima. Un $q$ sbagliato non supera la divisione esatta al passo 7, quindi non viene mai restituito. La funzione `FieldFactors(f, g []int64)` in `examples/A6/tensor` segue questi passi. Costruisce la matrice del passo 2 con il prodotto di Kronecker di `examples/A2/tensor` e calcola esattamente il suo polinomio caratteristico:

```go file=examples/A6/tensor/tensor.go region=norm
X, Y := companion(f), companion(g)
A := a2.Kron(X, identity(len(g)-1))
B := a2.Kron(identity(len(f)-1), Y)
n := len(A)
m := make([][]*big.Rat, n)
for i := range m {
    m[i] = make([]*big.Rat, n)
    for j := range m[i] {
        m[i][j] = new(big.Rat).SetInt64(int64(A[i][j]) + s*int64(B[i][j]))
    }
}
return charPoly(m)
```

::: example ex:tnsm-field-factors (L'algoritmo su due esempi)
Per $f = g = x^2 - 2$, $s = 1$ dà $h = t^2(t^2 - 8)$, con la radice doppia $0$. Lo spostamento $s = 2$ dà
$$ h = t^4 - 20t^2 + 36 = (t^2 - 2)(t^2 - 18) , $$
due campi di grado $2$, come nell'@ex:tnsm-sqrt2.

Per $f = g = x^3 - 2$, $s = 1$ non va bene di nuovo, poiché $\alpha_i + \alpha_j = \alpha_j + \alpha_i$. Con $s = 2$,
$$ h = t^9 - 54t^6 + 108t^3 - 5832 = (t^3 - 54)(t^6 + 108) . $$
La @fig:tnsm-fields mostra le radici: $t^3 - 54$ dà $\mathbb{Q}(\alpha)$, e $t^6 + 108$ dà il campo di grado $6$ nell'@ex:tnsm-cube-root.
:::

::: figure fig:tnsm-fields {fig=a6-tnsm-fields width=0.9}
(a) Le radici $\alpha_1 = \sqrt[3]{2}$, $\alpha_2$ e $\alpha_3$ di $x^3 - 2$. (b) Le nove radici $\alpha_i + 2\alpha_j$ di $h$ per $s = 2$. I tre numeri $3\alpha_i$ sulla circonferenza esterna sono le radici di $t^3 - 54$, il fattore $\mathbb{Q}(\sqrt[3]{2})$. I sei con $i \neq j$ sulla circonferenza interna sono le radici di $t^6 + 108$, il fattore di grado $6$.
:::

::: check chk:tnsm-fields
1. Descrivi $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R}$ con il @thm:tnsm-fields.
2. Perché $\mathbb{Q}(\sqrt 2) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 3)$ non ha idempotenti diversi da $0$ e $1$?
3. Sia $f = g$ di grado $m \geq 2$. Perché lo spostamento $s = -1$ non dà mai un polinomio $h$ con radici distinte?
:::
