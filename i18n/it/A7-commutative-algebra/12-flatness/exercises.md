---
title: Esercizi
source: content/A7-commutative-algebra/12-flatness/exercises.md
source_hash: "ffe112ee"
translator: agent
reviewed_by: ""
---

::: exercise exr:flt-rationals {level=1}
Usa il @thm:flt-ideal-criterion per dimostrare che $\mathbb{Q}$ è un $\mathbb{Z}$-modulo piatto e che $\mathbb{Z}/2$ non lo è. Dai un esempio di applicazione iniettiva di $\mathbb{Z}$-moduli che non è più iniettiva dopo il prodotto tensoriale con $\mathbb{Z}/2$.
:::

::: exercise exr:flt-summand {level=1}
Dimostra dalla definizione che un addendo diretto di un modulo piatto è piatto. Un sottomodulo di un modulo piatto è piatto?
:::

::: exercise exr:flt-not-faithful {level=1}
Dimostra che $\mathbb{Z} \to \mathbb{Q}$ è piatto ma non fedelmente piatto. Trova una successione di $\mathbb{Z}$-moduli che non è esatta ma diventa esatta dopo il prodotto tensoriale con $\mathbb{Q}$. Per quali insiemi moltiplicativi $S \subseteq \mathbb{Z}$ con $0 \notin S$ l'applicazione $\mathbb{Z} \to S^{-1}\mathbb{Z}$ è fedelmente piatta?
:::

::: exercise exr:flt-dedekind {level=2}
Dimostra la @prop:flt-dedekind.

1. Dimostra che un modulo piatto su un qualsiasi dominio è privo di torsione.
2. Sia $M$ privo di torsione sul dominio di Dedekind $A$. Dimostra che $M_{\mathfrak{m}}$ è privo di torsione su $A_{\mathfrak{m}}$ e che è piatto.
3. Concludi. $\mathbb{Z}[\sqrt{-5}]/(3)$ è piatto su $\mathbb{Z}[\sqrt{-5}]$?
:::

::: exercise exr:flt-xy-family {level=2}
Sia $B = k[x, y, t]/(xy - t)$.

1. Dimostra che $B$ è piatto su $k[t]$, sia con la torsione sia con l'@eq:flt-xy-basis. Dimostra che gli elementi nell'@eq:flt-xy-basis sono linearmente indipendenti su $k[t]$.
2. L'applicazione $k[t] \to B$ è fedelmente piatta?
3. Esprimi il prodotto $x^i \cdot y^j$ in questa base. Che cosa diventa nella fibra sopra $t = 0$?
:::

::: exercise exr:flt-axes {level=2}
Sia $B = k[x, y]/(xy)$, come algebra su $A = k[x]$.

1. Dimostra che $B$ non è piatto su $A$, con una relazione non banale.
2. Trova il nucleo di $\mu_I : I \otimes_A B \to B$ per $I = (x)$.
3. Per quali primi $\mathfrak{p}$ di $A$ il modulo $B_{\mathfrak{p}}$ è piatto su $A_{\mathfrak{p}}$?
:::

::: exercise exr:flt-local {level=2}
Dimostra la @prop:flt-local.

1. Sia $N$ un $A_{\mathfrak{p}}$-modulo. Dimostra che $N \otimes_A M \cong N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}}$ e deduci che il punto 1 implica il punto 2.
2. Per un $A$-modulo $N$, dimostra che $(N \otimes_A M)_{\mathfrak{m}} \cong N_{\mathfrak{m}} \otimes_{A_{\mathfrak{m}}} M_{\mathfrak{m}}$ e deduci che il punto 3 implica il punto 1.
:::

::: exercise exr:flt-local-faithful {level=2}
Sia $\varphi : A \to B$ un omomorfismo di anelli locali.

1. Dimostra il viceversa del @cor:flt-local-faithful: se $\varphi$ è fedelmente piatto, allora è un omomorfismo locale. Dai un esempio di applicazione piatta tra anelli locali che non è fedelmente piatta.
2. Sia $\varphi$ un omomorfismo locale piatto. Dimostra che $A$ è un dominio se lo è $B$, e che $A$ è noetheriano se lo è $B$. Usa l'@eq:flt-contract.
:::

::: exercise exr:flt-not-projective {level=2}
Sia $A = \prod_{n \ge 1} \mathbb{F}_2$ e sia $I$ l'ideale delle successioni con un numero finito di $1$.

1. Dimostra che ogni ideale finitamente generato di $A$ è generato da un elemento $e$ con $e^2 = e$. Deduci che ogni $A$-modulo è piatto.
2. Dimostra che $A/I$ non è proiettivo.
:::

::: exercise exr:flt-cusp {level=2}
Sia $A = k[x^2, x^3] \subseteq B = k[x]$, $\mathfrak{q} = xB$ e $\mathfrak{p} = \mathfrak{q} \cap A$.

1. Dimostra che l'estensione $A \subseteq B$ ha la proprietà del going down.
2. Dimostra che $B/\mathfrak{p}B$ ha dimensione $2$ su $k$ e che $B$ non è piatto su $A$. Usa il @thm:flt-local-free.
:::

::: exercise exr:flt-ideal-criterion {level=3}
Dimostra che il punto 2 del @thm:flt-ideal-criterion implica il punto 1 senza usare moduli dei caratteri. Sia $\mu_I$ iniettiva per ogni ideale $I$.

1. Sia $K \subseteq A^n$ un sottomodulo. Dimostra per induzione su $n$ che $K \otimes_A M \to M^n$ è iniettiva. Usa $K \cap A^{n - 1}$ e l'ideale delle ultime coordinate di $K$.
2. Sia $N$ finitamente generato e $N' \subseteq N$. Scrivi $N = A^n/K$ e $N' = L/K$, e dimostra che $N' \otimes_A M \to N \otimes_A M$ è iniettiva.
3. Togli la condizione su $N$.
:::

::: exercise exr:flt-equational {level=3}
1. Deduci il punto 3 del @thm:flt-equational dal punto 2 per induzione sul numero $m$ di righe di $P$, senza usare prodotti tensoriali.
2. Sia $M$ piatto e $N$ finitamente presentato. Dimostra che ogni applicazione lineare $N \to M$ è una composizione $N \to A^q \to M$ per un certo $q$.
3. Dimostra che un modulo $M$ con la proprietà del punto 2 per tutti gli $N$ finitamente presentati è piatto.
:::

::: exercise exr:flt-going-down {level=3}
Questa è una seconda dimostrazione del @thm:flt-going-down. Sia $A \to B$ piatto, $\mathfrak{p}' \subseteq \mathfrak{p}$ primi di $A$, e $\mathfrak{q}$ un primo di $B$ sopra $\mathfrak{p}$.

1. Dimostra che $A_{\mathfrak{p}}/\mathfrak{p}'A_{\mathfrak{p}}$ è un sottoanello di $k(\mathfrak{p}')$. Deduci che $B_{\mathfrak{q}} \otimes_A k(\mathfrak{p}') \neq 0$ e trova $\mathfrak{q}'$.
2. Sia $\mathfrak{q}$ un primo di $B$ minimale sopra $\mathfrak{p}B$, dove ora $\mathfrak{p}$ è un qualsiasi primo di $A$. Dimostra che $\mathfrak{q}$ sta sopra $\mathfrak{p}$. Mostra con l'@eq:flt-blow-up e $\mathfrak{p} = (y)$ che questo può non valere quando l'applicazione non è piatta.
:::

::: exercise exr:flt-blow-up {level=3}
Sia $\varphi : A = k[x, y] \to B = k[x, u]$ con $y \mapsto xu$.

1. Usa la @prop:flt-dimension-formula per dimostrare che $\varphi$ non è piatta.
2. Sia $\mathfrak{q}$ un primo di $B$ e $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$. Dimostra che $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ è piatto esattamente quando $x \notin \mathfrak{q}$.
:::

::: exercise exr:flt-serre {level=4 source=serre1956}
Sia $A = \mathbb{C}[x_1, \dots, x_n]_{(x_1, \dots, x_n)}$ e sia $H$ l'anello delle serie di potenze in $x_1, \dots, x_n$ convergenti in un intorno di $0$. Serre dimostrò che $H$ è piatto su $A$. Puoi usare il fatto che $H$ è un anello locale noetheriano con ideale massimale $\mathfrak{n} = (x_1, \dots, x_n)H$.

1. Dimostra che $A$ e $H$ hanno lo stesso completamento $C = \mathbb{C}[[x_1, \dots, x_n]]$, rispetto a $\mathfrak{m} = (x_1, \dots, x_n)A$ e $\mathfrak{n}$.
2. Siano $A \to H \to C$ omomorfismi di anelli con $C$ piatto su $A$ e fedelmente piatto su $H$. Dimostra che $H$ è piatto su $A$.
3. Dimostra che $A \to H$ è fedelmente piatto. Siano $f, f_1, \dots, f_m$ polinomi con $f = \sum_i h_i f_i$ e tutti $h_i \in H$. Dimostra che esiste un polinomio $g$ con $g(0) \ne 0$ e $gf \in (f_1, \dots, f_m)$ in $\mathbb{C}[x_1, \dots, x_n]$.
:::

::: exercise exr:flt-local-criterion {level=4 source=grothendieck1961}
Sia $(A, \mathfrak{m}) \to (B, \mathfrak{n})$ un omomorfismo locale di anelli locali noetheriani e $M$ un $B$-modulo finitamente generato. Il criterio locale di Grothendieck implica che $M$ è piatto su $A$ appena $\mu_{\mathfrak{m}} : \mathfrak{m} \otimes_A M \to M$ è iniettiva. In questo esercizio lo dimostri. Chiama *buono* un $A$-modulo $N$ se $X \otimes_A M \to Y \otimes_A M$ è iniettiva per ogni successione esatta $0 \to X \to Y \to N \to 0$.

1. Sia $0 \to X \to F \to N \to 0$ esatta con $F$ libero e $X \otimes_A M \to F \otimes_A M$ iniettiva. Dimostra che $N$ è buono. Per un'altra successione $0 \to X' \to Y' \to N \to 0$ usa il modulo $P$ delle coppie in $Y' \times F$ con la stessa immagine in $N$. Deduci che $A/\mathfrak{m}$ è buono.
2. Sia $N_1 \subseteq N$ con $N_1$ e $N/N_1$ buoni. Dimostra che $N$ è buono. Quindi ogni $A$-modulo di lunghezza finita è buono.
3. Sia $I$ un ideale di $A$ e $z \in I \otimes_A M$ con $\mu_I(z) = 0$. Dimostra che $z$ appartiene all'immagine di $(I \cap \mathfrak{m}^n) \otimes_A M$ per ogni $n$. Concludi con il lemma di Artin-Rees e il @thm:acmp-krull-intersection per il $B$-modulo $I \otimes_A M$.
:::

::: exercise exr:flt-compute {level=2 compute=true}
Esegui l'@alg:flt-fibres su $k[x, y] \to k[x, u]$, $y \mapsto xu$, per i punti $(0, 0)$, $(1, 0)$ e $(1, 2)$. Scrivi le fibre e le loro dimensioni. Ripeti per $(x, u) \mapsto (x^2, u^2)$ e spiega la differenza in termini di piattezza.
:::

::: exercise exr:flt-lean {level=2 lean=true}
In Mathlib un modulo piatto è `Module.Flat`. Dimostra che un modulo piatto finitamente presentato su un anello locale è libero.

```lean
import Mathlib

example (A M : Type*) [CommRing A] [IsLocalRing A] [AddCommGroup M] [Module A M]
    [Module.FinitePresentation A M] [Module.Flat A M] : Module.Free A M := by
  sorry
```
:::
