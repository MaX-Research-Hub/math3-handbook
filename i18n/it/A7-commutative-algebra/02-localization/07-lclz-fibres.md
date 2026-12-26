---
title: Campi residui e fibre
source: content/A7-commutative-algebra/02-localization/07-lclz-fibres.md
source_hash: "a97b8bfa"
translator: agent
reviewed_by: ""
---

Ogni punto di uno spettro ha un campo associato. Per $\mathbb{Z}$ il punto $(p)$ ha $\mathbb{F}_p$ e il punto $(0)$ ha $\mathbb{Q}$. La localizzazione costruisce questo campo per ogni primo, e con esso le fibre dell'applicazione $\varphi^*$ della @prop:prsp-functorial.

::: definition def:lclz-residue-field (Campo residuo di un ideale primo)
Sia $\mathfrak{p}$ un primo di $A$. Il **campo residuo di un ideale primo** $\mathfrak{p}$ è il campo $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$, il campo residuo dell'anello locale $A_{\mathfrak{p}}$.
:::

::: lean def:lclz-residue-field
:::

Per l'@eq:lclz-quotient, $k(\mathfrak{p}) \cong (A/\mathfrak{p})_{\mathfrak{p}}$, la localizzazione del dominio $A/\mathfrak{p}$ nell'immagine di $A \setminus \mathfrak{p}$. Tale immagine è l'insieme di tutti gli elementi non nulli di $A/\mathfrak{p}$, quindi $k(\mathfrak{p})$ è il campo delle frazioni di $A/\mathfrak{p}$. Per un ideale massimale $\mathfrak{m}$ il dominio $A/\mathfrak{m}$ è già un campo, e $k(\mathfrak{m}) = A/\mathfrak{m}$. Per $k[x, y]$ il punto $(x)$ ha campo residuo $k(y)$, e il punto $(0)$ ha $k(x, y)$.

::: definition def:lclz-fibre (Fibra di un omomorfismo di anelli)
Sia $\varphi : A \to B$ un omomorfismo di anelli e $\mathfrak{p}$ un primo di $A$. La **fibra di un omomorfismo di anelli** $\varphi$ sopra $\mathfrak{p}$ è l'insieme $(\varphi^*)^{-1}(\mathfrak{p})$ dei primi $\mathfrak{q}$ di $B$ tali che $\varphi^{-1}(\mathfrak{q}) = \mathfrak{p}$.
:::

::: lean def:lclz-fibre
:::

::: theorem thm:lclz-fibre (La fibra è uno spettro)
Sia $\varphi : A \to B$ un omomorfismo di anelli e $\mathfrak{p}$ un primo di $A$. I primi di $B \otimes_A k(\mathfrak{p})$ corrispondono ai primi della fibra di $\varphi$ sopra $\mathfrak{p}$, per contrazione lungo $B \to B \otimes_A k(\mathfrak{p})$. La biiezione conserva le inclusioni.
:::

::: proof
Poniamo $S = A \setminus \mathfrak{p}$ e $T = \varphi(S)$. Per la @sec:lclz-modules, $B \otimes_A A_{\mathfrak{p}} \cong T^{-1}B$ come anelli. Tensorizzando con $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ su $A_{\mathfrak{p}}$ si ottiene
$$ B \otimes_A k(\mathfrak{p}) \cong T^{-1}B / \mathfrak{p}\, T^{-1}B . $$
Per il @thm:lclz-prime-correspondence, i primi di $T^{-1}B$ corrispondono ai primi $\mathfrak{q}$ di $B$ che non incontrano $T$. Ora $\mathfrak{q}$ non incontra $T$ esattamente quando $\varphi^{-1}(\mathfrak{q})$ non incontra $S$, cioè quando $\varphi^{-1}(\mathfrak{q}) \subseteq \mathfrak{p}$. Per la @prop:prsp-functorial, i primi del quoziente sono i primi $T^{-1}\mathfrak{q}$ che contengono $\mathfrak{p}T^{-1}B$. Poiché $T^{-1}\mathfrak{q}$ si contrae in $\mathfrak{q}$, per il @thm:lclz-prime-correspondence ciò avviene esattamente quando $\varphi(\mathfrak{p}) \subseteq \mathfrak{q}$, cioè quando $\mathfrak{p} \subseteq \varphi^{-1}(\mathfrak{q})$. Le due condizioni insieme dicono $\varphi^{-1}(\mathfrak{q}) = \mathfrak{p}$.
:::

::: lean thm:lclz-fibre
:::

Per un quoziente $B = A[x]/(g)$, l'anello della fibra è $k(\mathfrak{p})[x]/(\bar g)$. Per $\mathbb{Z} \to \mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$ e un primo $p$, l'anello della fibra è $\mathbb{F}_p[x]/(x^2 + 1)$. Si presentano tre casi (@fig:lclz-gaussian-fibres), e sono i punti che la @sec:prsp-opening ha trovato a mano.

1. Per $p = 2$, $x^2 + 1 = (x + 1)^2$. La fibra è un solo punto $(1 + i)$, e l'anello della fibra $\mathbb{F}_2[x]/((x + 1)^2)$ ha il nilpotente $x + 1$.
2. Per $p = 3$ e $p = 7$, $x^2 + 1$ è irriducibile. La fibra è il solo punto $(p)$, con campo residuo $\mathbb{F}_{p^2}$.
3. Per $p = 5$, $x^2 + 1 = (x - 2)(x - 3)$, e per il teorema cinese dei resti l'anello della fibra è $\mathbb{F}_5 \times \mathbb{F}_5$. La fibra ha due punti, $(2 + i) = (5, i - 3)$ e $(2 - i) = (5, i - 2)$. Il caso $p = 13$ è analogo, con le radici $5$ e $8$.

Sopra $(0)$ l'anello della fibra è $\mathbb{Q}[x]/(x^2 + 1) = \mathbb{Q}(i)$, un solo punto, l'ideale nullo di $\mathbb{Z}[i]$.

Il piano $\operatorname{Spec}\mathbb{Z}[x]$ del Capitolo 1 è una famiglia dello stesso tipo. Per $\mathbb{Z} \to \mathbb{Z}[x]$ l'anello della fibra sopra $p$ è $\mathbb{F}_p[x]$, quindi la fibra è la retta $\operatorname{Spec}\mathbb{F}_p[x]$, e la fibra sopra $(0)$ è $\operatorname{Spec}\mathbb{Q}[x]$. Le fibre di $\mathbb{Z}[i]$ sono i punti di queste rette che contengono $x^2 + 1$.

::: figure fig:lclz-gaussian-fibres {fig=a7-lclz-gaussian-fibres width=0.9}
Le fibre di $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ sopra cinque primi. Sopra $2$ c'è un punto con un nilpotente, segnato con un cerchietto. Sopra $3$ e $7$ c'è un punto con campo residuo $\mathbb{F}_{p^2}$, disegnato grande e vuoto. Sopra $5$ e $13$ la fibra ha due punti.
:::

La stessa verifica funziona per $\mathbb{Z}[\sqrt{d}] = \mathbb{Z}[x]/(x^2 - d)$ con $d$ non quadrato. Il programma qui sotto scompone $x^2 - d$ modulo $p$ con `rings.Fibre`, la funzione del pacchetto `rings` di A7 che trova le radici, e dice in quale caso siamo. I test lo eseguono per $\mathbb{Z}[i]$ sopra $2, 3, 5, 7, 13$ e per $\mathbb{Z}[\sqrt{-5}]$ sopra $2, 3, 5, 7$.

::: algorithm alg:lclz-fibre-quadratic (La fibra di $\mathbb{Z} \to \mathbb{Z}[\sqrt{d}]$ sopra $p$)
Ingressi: un intero $d$ non quadrato, e un primo $p$. Uscita: si spezza, è inerte o si ramifica, con le radici di $x^2 - d$ modulo $p$.

```go file=examples/A7/localize/localize.go region=fibre-quadratic
pts := rings.Fibre(0, -d, p) // the roots of x^2 - d in F_p, or one point -1 when there is none
switch {
case pts[0].Root < 0:
    return Fibre{Kind: "inert"} // x^2 - d is irreducible, the fibre ring is the field F_{p^2}
case pts[0].Double:
    return Fibre{Kind: "ramified", Roots: []int{pts[0].Root}, Nilpotent: true} // (x - r)^2 gives x - r nilpotent
default:
    return Fibre{Kind: "split", Roots: []int{pts[0].Root, pts[1].Root}} // F_p x F_p by the Chinese remainder theorem
}
```
:::

Una fibra può essere vuota. L'applicazione $k[x] \to k[x, y]/(xy - 1)$ proietta l'iperbole sulla retta (@fig:lclz-hyperbola). Sopra il punto $(x - a)$ l'anello della fibra è $k[y]/(ay - 1)$. Per $a \neq 0$ questo è $k$, un solo punto $y = 1/a$. Per $a = 0$ è $k[y]/(-1) = 0$, senza nessun primo. Per ogni altro primo $\mathfrak{p}$ la classe di $x$ è un elemento invertibile di $k(\mathfrak{p})$, e l'anello della fibra $k(\mathfrak{p})[y]/(\bar{x}y - 1) \cong k(\mathfrak{p})$ dà un solo punto. Quindi l'immagine di $\varphi^*$ è $D(x)$.

::: figure fig:lclz-hyperbola {fig=a7-lclz-hyperbola width=0.7}
L'iperbole $xy = 1$ sopra la retta. Per ogni $a \neq 0$ la retta verticale incontra la curva una volta. Per $a = 0$ non la incontra, e la fibra è vuota.
:::

::: check chk:lclz-fibres
1. Trova $k(\mathfrak{p})$ per $\mathfrak{p} = (y - x^2)$ in $k[x, y]$.
2. Descrivi la fibra di $\mathbb{Z} \to \mathbb{Z}[\sqrt{-5}]$ sopra $3$.
3. Descrivi la fibra di $k[x] \to k[x, y]/(y^2 - x)$ sopra $(x - 1)$ e sopra $(x)$, per $k$ di caratteristica diversa da $2$.
:::
