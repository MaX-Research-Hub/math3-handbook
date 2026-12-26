---
title: Esercizi
source: content/A5-galois-theory/04-separability-normality/exercises.md
source_hash: "8d526b3b"
translator: agent
reviewed_by: ""
---

::: exercise exr:sepn-multiple-roots {level=1}
Trova le radici multiple di $f = x^4 - 2x^3 + 2x - 1$ su $\mathbb{Q}$ calcolando $\gcd(f, f')$. Poi scomponi $f$ e indica la molteplicità di ogni radice.
:::

::: exercise exr:sepn-f3-cubic {level=1}
$x^3 + x + 1$ è separabile su $\mathbb{F}_3$? È irriducibile? Scomponilo in fattori su $\mathbb{F}_3$.
:::

::: exercise exr:sepn-sqrt23-normal {level=1}
Dimostra che $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ è normale e separabile. Elenca le sue immersioni in $\mathbb{C}$ e verifica la @prop:sepn-aut-equality.
:::

::: exercise exr:sepn-derivatives {level=1}
Calcola le derivate formali di $x^{10} + x^5 + 1$ su $\mathbb{F}_5$, di $x^6 + x^3 + x$ su $\mathbb{F}_3$ e di $x^4 + x^2$ su $\mathbb{F}_2$. Quali dei tre polinomi sono separabili?
:::

::: exercise exr:sepn-artin-schreier {level=2}
Sia $p$ un primo. Mostra che $f = x^p - x - 1$ è separabile su $\mathbb{F}_p$. Se $\alpha$ è una radice, mostra che $\alpha + 1$ è anch'essa una radice ed elenca tutte le radici in termini di $\alpha$.
:::

::: exercise exr:sepn-primitive-i-fourth-root {level=2}
Sia $\alpha = \sqrt[4]{2}$ e $L = \mathbb{Q}(\alpha, i)$. Mostra che $[L : \mathbb{Q}] = 8$ e che $\alpha + i$ è un elemento primitivo di $L/\mathbb{Q}$. (Elenca gli otto valori $i^a\alpha \pm i$ e mostra che sono distinti.)
:::

::: exercise exr:sepn-degree-two {level=2}
Mostra che ogni estensione di grado 2 è normale. In caratteristica diversa da 2, mostra che è anche separabile e ha la forma $K(\sqrt d)$. In caratteristica 2, dai un esempio di estensione di grado 2 non separabile.
:::

::: exercise exr:sepn-normal-closure-fourth-root {level=2}
Trova la chiusura normale $M$ di $\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q}$ dentro $\mathbb{C}$ e il suo grado su $\mathbb{Q}$. Quante immersioni ha $\mathbb{Q}(\sqrt[4]{2})$ in $M$ e quanti automorfismi?
:::

::: exercise exr:sepn-squarefree-compute {level=2 compute=true}
Usa `SquareFree` e `SquareFreeFp` del pacchetto `examples/A5/separable` per trovare le scomposizioni prive di quadrati di $x^6 - 3x^5 + 6x^3 - 3x^2 - 3x + 2$ su $\mathbb{Q}$ e di $x^9 + x^6 + 2x^3 + 2$ su $\mathbb{F}_3$. Verifica ogni risposta moltiplicando.
:::

::: exercise exr:sepn-lean-separable {level=2 lean=true}
Dimostra in Lean che $x^3 - 2$ è separabile su $\mathbb{Q}$. Il lemma `Polynomial.separable_X_pow_sub_C` afferma che $x^n - a$ è separabile quando $n \neq 0$ e $a \neq 0$ nel campo, e `norm_num` dimostra entrambi i fatti.

```lean
open Polynomial in
example : (X ^ 3 - C (2 : ℚ)).Separable := by
  sorry
```
:::

::: lean exr:sepn-lean-separable
:::

::: exercise exr:sepn-higher-multiplicity {level=3}
Sia $K$ di caratteristica $p$ e sia $\alpha$ una radice di $f$ di molteplicità $m$. Mostra che $\alpha$ è una radice di $f'$ di molteplicità almeno $m - 1$, con uguaglianza quando $p \nmid m$, e almeno $m$ quando $p \mid m$. Dai un esempio in cui $\alpha$ è una radice di $f'$ di molteplicità maggiore di $m$.
:::

::: exercise exr:sepn-normal-embeddings {level=3}
Sia $L/K$ finita e sia $M$ un'estensione normale di $K$ che contiene $L$. Mostra che $L/K$ è normale esattamente quando ogni $K$-immersione $\sigma \colon L \to M$ soddisfa $\sigma(L) = L$.
:::

::: exercise exr:sepn-bad-c {level=3}
Sia $\theta = \sqrt[3]{2}$. Trova tutti i $c \in \mathbb{C}$ per cui due dei sei numeri $\omega^a\theta + c\omega^b$, con $a \in \{0, 1, 2\}$ e $b \in \{1, 2\}$, coincidono. Mostra che nessuno è razionale tranne $c = 0$, cosicché $\theta + c\omega$ è un elemento primitivo di $\mathbb{Q}(\theta, \omega)$ per ogni $c \in \mathbb{Q}$ non nullo.
:::

::: exercise exr:sepn-infinitely-many {level=3}
Nella @prop:sepn-no-primitive, mostra che i campi $K(s + ct)$ per $c \in K$ sono distinti a due a due. (Se $K(s + ct) = K(s + c't)$ con $c \neq c'$, mostra che $s$ e $t$ vi appartengono e confronta i gradi.) Concludi che $L/K$ ha infiniti campi intermedi.
:::

::: exercise exr:sepn-perfect-extension {level=3}
Sia $K$ un campo perfetto e $L/K$ algebrica. Mostra che $L/K$ è separabile. Se $L/K$ è finita, mostra che anche $L$ è perfetto.
:::

::: exercise exr:sepn-steinitz {level=4 source=steinitz1910}
Dimostra il teorema di Steinitz: un'estensione finita $L/K$ ha un elemento primitivo esattamente quando ha un numero finito di campi intermedi. Per un verso, usa l'@exr:sepn-artin. Per l'altro, tratta a parte il caso $K$ finito e per $K$ infinito mostra che i campi $K(\alpha + c\beta)$, $c \in K$, non possono essere tutti distinti.
:::

::: exercise exr:sepn-artin {level=4 source=artin1944}
Sia $L = K(\gamma)$ finita e sia $E$ un campo intermedio. Sia $g = m_{\gamma, E}$ e sia $E_0$ il campo generato su $K$ dai coefficienti di $g$. Mostra che $E_0 = E$ confrontando $[L : E_0]$ e $[L : E]$. Concludi che $L/K$ ha al più tanti campi intermedi quanti sono i divisori monici di $m_{\gamma, K}$ in $L[x]$. È la via di Artin al teorema dell'elemento primitivo.
:::
