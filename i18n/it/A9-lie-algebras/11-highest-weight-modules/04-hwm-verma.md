---
title: Moduli di Verma
source: content/A9-lie-algebras/11-highest-weight-modules/04-hwm-verma.md
source_hash: "a7923397"
translator: agent
reviewed_by: ""
---

Sia $\lambda \in H^*$. Partiamo da una retta su cui $\mathfrak{b}$ agisce tramite $\lambda$, e lasciamo che il resto di $\mathfrak{g}$ agisca il più liberamente possibile.

## La costruzione

Sia $\mathbb{C}_\lambda$ lo spazio vettoriale $\mathbb{C}$ su cui $h \in H$ agisce come il numero $\lambda(h)$ e $\mathfrak{n}^+$ agisce come $0$. Questo è un modulo su $\mathfrak{b}$. Due numeri commutano, quindi la condizione è che ogni parentesi $[x, y]$ con $x, y \in \mathfrak{b}$ agisca come $0$. Per il @lem:hwm-triangular la parentesi sta in $\mathfrak{n}^+$, quindi la condizione vale.

Per la @prop:pbw-modules, $\mathbb{C}_\lambda$ è un modulo sinistro su $U(\mathfrak{b})$. Per il @cor:pbw-injective, $U(\mathfrak{b})$ è una sottoalgebra di $U(\mathfrak{g})$. Quindi $U(\mathfrak{g})$ è un modulo destro su $U(\mathfrak{b})$ per moltiplicazione, e un modulo sinistro su sé stesso.

::: definition def:hwm-verma (Modulo di Verma) {lean="none: Mathlib has no Verma modules"}
Sia $\lambda \in H^*$. Il **modulo di Verma** di peso massimo $\lambda$ è il $\mathfrak{g}$-modulo
$$ M(\lambda) = U(\mathfrak{g}) \otimes_{U(\mathfrak{b})} \mathbb{C}_\lambda, \qquad x(u \otimes z) = xu \otimes z \quad \text{per } x \in \mathfrak{g} . $$ {#eq:hwm-verma}
Scriviamo $v_\lambda = 1 \otimes 1$.
:::

Questa è un'estensione degli scalari da $U(\mathfrak{b})$ a $U(\mathfrak{g})$. Nella @def:tnsm-extension-of-scalars gli anelli sono commutativi. Per anelli non commutativi, la @prop:tnsm-bimodule dà l'azione di $U(\mathfrak{g})$ sul fattore sinistro. Nel prodotto tensoriale un elemento $w \in U(\mathfrak{b})$ può cambiare lato:
$$ uw \otimes 1 = u \otimes w \cdot 1 . $$ {#eq:hwm-change-sides}

## Una base

Un prodotto tensoriale può essere $0$ benché entrambi i fattori non lo siano. Il teorema PBW mostra che qui non accade.

::: proposition prop:hwm-verma-free (Una base del modulo di Verma) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
Sia $\lambda \in H^*$, e siano $y_1, \dots, y_N$ la base di $\mathfrak{n}^-$ della @sec:hwm-highest.

1. $U(\mathfrak{g})$ è un modulo destro libero su $U(\mathfrak{b})$, con i monomi ordinati $y^a = y_1^{a_1} \cdots y_N^{a_N}$ come base.
2. $M(\lambda)$ è un modulo libero su $U(\mathfrak{n}^-)$ di rango $1$ con base $v_\lambda$. Quindi i vettori $y^av_\lambda$ formano una base di $M(\lambda)$ su $\mathbb{C}$.
3. $M(\lambda)$ è un modulo di peso massimo di peso massimo $\lambda$, generato dal vettore di peso massimo $v_\lambda$.
:::

::: proof
1. Nella base dell'@eq:hwm-pbw-order di $U(\mathfrak{g})$ ogni elemento è un prodotto $y^aw$, dove $w = h_1^{b_1} \cdots x_N^{c_N}$ varia in una base PBW di $U(\mathfrak{b})$. Quindi ogni elemento di $U(\mathfrak{g})$ è una somma $\sum_a y^aw_a$ con $w_a \in U(\mathfrak{b})$ unici, quasi tutti nulli. Questo è l'enunciato.

2. Per il punto 1, $U(\mathfrak{g}) = \bigoplus_a y^aU(\mathfrak{b})$, e $w \mapsto y^aw$ è un isomorfismo di moduli destri $U(\mathfrak{b}) \to y^aU(\mathfrak{b})$. Per la @prop:tnsm-direct-sums e la @prop:tnsm-unit,
$$ M(\lambda) \cong \bigoplus_a \bigl(U(\mathfrak{b}) \otimes_{U(\mathfrak{b})} \mathbb{C}_\lambda\bigr) \cong \bigoplus_a \mathbb{C}, $$
dove $y^a \otimes 1$ corrisponde al numero $1$ nell'addendo $a$. Quindi i vettori $y^a \otimes 1 = y^av_\lambda$ formano una base di $M(\lambda)$. L'applicazione $U(\mathfrak{n}^-) \to M(\lambda)$, $u \mapsto uv_\lambda$, manda la base PBW $y^a$ in questa base, quindi è biiettiva.

3. Per il punto 2 con $a = 0$, $v_\lambda \neq 0$. Per $h \in H$ e $x \in \mathfrak{n}^+$, l'@eq:hwm-change-sides dà $hv_\lambda = 1 \otimes \lambda(h) = \lambda(h)v_\lambda$ e $xv_\lambda = 1 \otimes 0 = 0$. Inoltre $u \otimes z = zuv_\lambda$, quindi $v_\lambda$ genera $M(\lambda)$.
:::

Il punto 2 dice che $M(\lambda)$ ha dimensione infinita per ogni $\lambda$, anche per $\lambda = 0$.

## La proprietà universale

::: proposition prop:hwm-verma-universal (Applicazioni da un modulo di Verma) {lean="none: Mathlib has no Verma modules"}
Sia $V$ un $\mathfrak{g}$-modulo, e sia $v \in V_\lambda$ con $\mathfrak{n}^+v = 0$. Esiste esattamente un omomorfismo $\varphi : M(\lambda) \to V$ con $\varphi(v_\lambda) = v$, e la sua immagine è $U(\mathfrak{g})v$. Quindi ogni modulo di peso massimo di peso massimo $\lambda$ è isomorfo a un quoziente di $M(\lambda)$.
:::

::: proof
Un omomorfismo soddisfa $\varphi(uv_\lambda) = u\varphi(v_\lambda) = uv$. Quindi ce n'è al più uno, e la sua immagine è $U(\mathfrak{g})v$. Per l'esistenza consideriamo l'applicazione $U(\mathfrak{g}) \times \mathbb{C}_\lambda \to V$, $(u, z) \mapsto zuv$. Per l'ipotesi su $v$, ogni $w \in \mathfrak{b}$ agisce su $v$ con lo stesso numero con cui agisce su $1 \in \mathbb{C}_\lambda$. Quindi questo vale per ogni $w \in U(\mathfrak{b})$, e $(uw, z)$ e $(u, w \cdot z)$ hanno la stessa immagine. Per il @thm:tnsm-universal esiste un'applicazione additiva $\varphi$ con $\varphi(u \otimes z) = zuv$. Soddisfa $\varphi(u'u \otimes z) = u'\varphi(u \otimes z)$ per $u' \in U(\mathfrak{g})$, quindi è un omomorfismo. Inoltre $\varphi(v_\lambda) = v$.

Se $V$ è un modulo di peso massimo generato da $v$, allora $\varphi$ è suriettiva, e $V \cong M(\lambda)/\operatorname{Ker} \varphi$.
:::

In particolare, gli omomorfismi non nulli $M(\mu) \to V$ corrispondono ai vettori di peso massimo di peso $\mu$ in $V$. Usiamo questo fatto per $V = M(\lambda)$ nella @sec:hwm-sl2 e nella @sec:hwm-limits.

## Conteggio

La base $y^av_\lambda$ è formata da vettori di peso. Per trovare la molteplicità di un peso basta contare i vettori degli esponenti.

::: definition def:hwm-partition-function (Funzione di partizione di Kostant)
Per $\gamma \in H^*$ sia $p(\gamma)$ il numero delle famiglie $(a_\beta)_{\beta \in \Phi^+}$ di interi $a_\beta \geq 0$ con $\sum_{\beta \in \Phi^+} a_\beta\beta = \gamma$. La funzione $p$ è la **funzione di partizione di Kostant** di $\Phi^+$.
:::

::: lean def:hwm-partition-function
:::

Quindi $p(0) = 1$, per la famiglia degli zeri, e $p(\gamma) = 0$ se $\gamma \notin Q^+$.

::: corollary cor:hwm-verma-dims (Dimensioni degli spazi di peso) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
Per ogni $\lambda \in H^*$ e $\gamma \in Q^+$, $\dim M(\lambda)_{\lambda - \gamma} = p(\gamma)$. In un modulo di peso massimo $V$ di peso massimo $\lambda$, $\dim V_{\lambda - \gamma} \leq p(\gamma)$.
:::

::: proof
Il vettore $y^av_\lambda$ ha peso $\lambda - \gamma$ con $\gamma = \sum_j a_j\beta_j$. Per la @prop:hwm-verma-free questi vettori formano una base di $M(\lambda)$, e $p(\gamma)$ di essi hanno peso $\lambda - \gamma$. In $V$ gli stessi monomi generano lo spazio, per il @thm:hwm-structure.
:::

::: example ex:hwm-partition-a2 (La funzione di partizione di $\mathfrak{sl}_3$)
Le radici positive sono $\alpha_1$, $\alpha_2$ e $\alpha_1 + \alpha_2$. Sia $\gamma = a\alpha_1 + b\alpha_2$ con interi $a, b \geq 0$. Se $\alpha_1 + \alpha_2$ compare $c$ volte, allora $\alpha_1$ compare $a - c$ volte e $\alpha_2$ compare $b - c$ volte. Quindi $c$ può valere $0, 1, \dots, \min(a, b)$, e
$$ p(a\alpha_1 + b\alpha_2) = \min(a, b) + 1 . $$ {#eq:hwm-partition-a2}
Sulla retta sotto $\lambda$ con $a = b$ le molteplicità sono $1, 2, 3, \dots$ (@fig:hwm-verma-sl3). Crescono senza limite.
:::

::: figure fig:hwm-verma-sl3 {fig=a9-hwm-verma-sl3 width=0.85}
I pesi di un modulo di Verma di $\mathfrak{sl}_3$ vicino al peso massimo $\lambda$, con le loro molteplicità. I pesi riempiono un cono con angolo di $120$ gradi in $\lambda$. Sulla retta centrale, $\lambda - k(\alpha_1 + \alpha_2)$ ha molteplicità $k + 1$. Da un punto della retta centrale, la molteplicità resta costante nelle direzioni $-\alpha_1$ e $-\alpha_2$.
:::

Per altre algebre calcoliamo $p$ aggiungendo le radici positive una alla volta. Sia $p_k$ il conteggio delle famiglie che usano solo $\beta_1, \dots, \beta_k$. Una famiglia per $\gamma$ usa $\beta_k$ zero volte, oppure è una famiglia per $\gamma - \beta_k$ con un $\beta_k$ in più. Quindi
$$ p_k(\gamma) = p_{k-1}(\gamma) + p_k(\gamma - \beta_k), \qquad p_N = p . $$ {#eq:hwm-recursion}

::: algorithm alg:hwm-verma-dims (Dimensioni in un modulo di Verma)
Ingressi: le radici positive come vettori dei loro coefficienti su $\alpha_1, \dots, \alpha_\ell$, e un vettore $m$ di interi $\geq 0$. Uscita: $p(\gamma)$ per ogni $\gamma \in Q^+$ i cui coefficienti sono al più quelli di $m$.

1. Poni $p(0) = 1$ e $p(\gamma) = 0$ per gli altri $\gamma$ nella tabella.
2. Per ogni radice positiva $\beta$ percorri la tabella in ordine lessicografico. Se $\gamma - \beta$ non ha coefficienti negativi, aggiungi $p(\gamma - \beta)$ a $p(\gamma)$.
3. Restituisci la tabella $p$.
:::

Nel passo 2, $\gamma - \beta$ viene prima di $\gamma$. Quindi il suo elemento ha già il nuovo valore, come richiede l'@eq:hwm-recursion. Nel codice `box` è l'elenco dei vettori in ordine lessicografico, e `sub` restituisce la differenza e dice se i suoi elementi sono $\geq 0$.

```go file=examples/A9/weights/weights.go region=vermadims
p, box := newTable(m)
p.values[0].SetInt64(1) // the family of zeros
for _, beta := range positive {
    for k, g := range box {
        if d, ok := sub(g, beta); ok { // one more copy of beta
            p.values[k].Add(p.values[k], p.At(d...))
        }
    }
}
return p
```

Per $B_2$ sia $\alpha_1$ la radice semplice lunga e $\alpha_2$ quella corta. Le radici positive sono $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$. L'algoritmo dà i valori di $p(a\alpha_1 + b\alpha_2)$ nella tabella.

| | $b = 0$ | $b = 1$ | $b = 2$ | $b = 3$ | $b = 4$ | $b = 5$ |
|---|---|---|---|---|---|---|
| $a = 0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $a = 1$ | $1$ | $2$ | $3$ | $3$ | $3$ | $3$ |
| $a = 2$ | $1$ | $2$ | $4$ | $5$ | $6$ | $6$ |

## I quozienti irriducibili

Per il @thm:hwm-structure, $M(\lambda)$ ha un unico sottomodulo massimale $N(\lambda)$. Scriviamo
$$ L(\lambda) = M(\lambda)/N(\lambda) . $$ {#eq:hwm-irreducible}

::: theorem thm:hwm-classification (Moduli irriducibili di peso massimo) {lean="none: Mathlib has no Verma modules and no irreducible highest weight modules"}
1. Per ogni $\lambda \in H^*$, $L(\lambda)$ è un modulo irriducibile di peso massimo di peso massimo $\lambda$.
2. Ogni modulo irriducibile di peso massimo di peso massimo $\lambda$ è isomorfo a $L(\lambda)$.
3. Se $L(\lambda) \cong L(\mu)$, allora $\lambda = \mu$.
:::

::: proof
1. $N(\lambda)$ è un sottomodulo massimale, quindi $L(\lambda)$ è irriducibile. È generato dall'immagine $\overline{v}$ di $v_\lambda$. Questa immagine non è $0$, perché $v_\lambda \notin N(\lambda)$. Ha peso $\lambda$, e $\mathfrak{n}^+$ lo annulla.

2. Sia $V$ un modulo di questo tipo. Per la @prop:hwm-verma-universal, $V \cong M(\lambda)/K$ per un sottomodulo $K$, e $K$ è massimale perché $V$ è irriducibile. Per il @thm:hwm-structure, $K = N(\lambda)$.

3. Sia $\psi : L(\lambda) \to L(\mu)$ un isomorfismo. Allora $\lambda$ è un peso di $L(\mu)$, quindi $\lambda \leq \mu$ per il @thm:hwm-structure. Con $\psi^{-1}$ si ottiene $\mu \leq \lambda$. Quindi $\lambda = \mu$.
:::

Questo risponde alla prima domanda della @sec:hwm-opening per i moduli di peso massimo: il peso massimo determina il modulo irriducibile. Per $\mathfrak{sl}_2$ possiamo descrivere completamente $N(\lambda)$.

::: check chk:hwm-verma
1. Per $\mathfrak{sl}_3$ calcola $\dim M(\lambda)_{\lambda - \gamma}$ per $\gamma = 4\alpha_1 + 2\alpha_2$, ed elenca i monomi $y^av_\lambda$ per $\gamma = \alpha_1 + \alpha_2$.
2. Quanto vale $L(0)$? Quali pesi ha $N(0)$?
:::
