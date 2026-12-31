---
title: Dimensione
source: content/G13-schemes/11-flat-morphisms/03-flm-dimension.md
source_hash: "ea1f4ba7"
translator: agent
reviewed_by: ""
---

## Il conteggio in un punto

Lo scoppiamento del piano ha una fibra troppo grande. Il teorema di questa sezione trasforma «troppo grande» in un numero.

::: theorem thm:flm-dimension (Dimensioni in una famiglia piatta) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to S$ un morfismo piatto di schemi localmente noetheriani, $x \in X$ e $s = f(x)$. Allora
$$ \dim\mathcal{O}_{X,x} = \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x} . $$ {#eq:flm-dimension}
:::

::: proof
L'anello locale della fibra $X_s$ in $x$ è $\mathcal{O}_{X,x} \otimes_{\mathcal{O}_{S,s}} \kappa(s) = \mathcal{O}_{X,x}/\mathfrak{m}_s\mathcal{O}_{X,x}$ (@eq:fpr-fibre e una localizzazione). L'omomorfismo $\mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$ è un omomorfismo locale piatto di anelli locali noetheriani. Quindi l'enunciato è l'@eq:flt-dimension.
:::

I tre numeri sono dimensioni di anelli locali in $x$ e $s$, non dimensioni globali. Per $xy = t$ e il punto chiuso $x = (0, 0)$ sono $2 = 1 + 1$. Nel punto generico della retta $y = 0$ sono $1 = 1 + 0$, perché questo punto è il punto generico di una componente della fibra sopra $t = 0$.

::: example ex:flm-blow-up (Lo scoppiamento del piano non è piatto)
Sia $\beta : X \to \mathbb{A}^2_k$ lo scoppiamento nell'origine $o$, con le due carte dell'@ex:mph-blow-up, e sia $E = \beta^{-1}(o) \cong \mathbb{P}^1_k$. Calcola i due membri dell'@eq:flm-dimension nei punti $x \in E$ (@fig:flm-dimension).

Il punto della base è sempre $o$, e $\dim\mathcal{O}_{\mathbb{A}^2,o} = 2$. Sia $x$ un punto chiuso di $E$. Allora $x$ è un punto chiuso di una carta $\mathbb{A}^2_k$, quindi $\dim\mathcal{O}_{X,x} = 2$ (@prop:mph-dimension). La fibra è $E$, e $\dim\mathcal{O}_{E,x} = 1$. Ma $2 \neq 2 + 1$. Ora sia $x$ il punto generico di $E$. In una carta $E$ è una retta nel piano, quindi $\dim\mathcal{O}_{X,x} = 1$. L'anello locale di $E$ è un campo, e $1 \neq 2 + 0$. Quindi $\beta$ non è piatto in nessun punto di $E$. Fuori da $E$ è un isomorfismo, quindi lì è piatto.
:::

::: figure fig:flm-dimension {fig=g13-flm-dimension width=0.95}
A sinistra: lo scoppiamento sopra il piano, con la fibra $E$ sopra l'origine. A destra: il conteggio in un punto chiuso di $E$. La colonna del dominio ha altezza $2$. Un morfismo piatto richiederebbe la somma $2 + 1$ di base e fibra.
:::

Per ogni morfismo di schemi localmente noetheriani il primo membro dell'@eq:flm-dimension è al più il secondo membro (@prop:kpit-fibre-dimension). Quindi una fibra può essere troppo grande, ma mai troppo piccola.

## Fibre della stessa dimensione

Per schemi su un campo puoi eliminare gli anelli locali dall'enunciato. Ricorda che $\dim_x X$ è la massima dimensione di una componente passante per $x$ (@eq:mph-local-dimension).

::: corollary cor:flm-equal-dimension (Tutte le fibre hanno la stessa dimensione) {lean="none: the proof is long and is left to a later pass"}
Siano $X$ e $S$ schemi irriducibili di tipo finito su un campo $k$ e sia $f : X \to S$ un morfismo piatto su $k$. Allora
$$ \dim_x X_{f(x)} = \dim X - \dim S \quad\text{per ogni } x \in X . $$ {#eq:flm-equal-dimension}
Quindi ogni componente di ogni fibra non vuota ha dimensione $\dim X - \dim S$.
:::

::: proof
Sia $s = f(x)$. Per l'@eq:mph-dimension-at-point applicato a $X$ su $k$, a $S$ su $k$ e a $X_s$ su $\kappa(s)$ si ha
$$ \begin{aligned} \dim X &= \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x), \\ \dim S &= \dim\mathcal{O}_{S,s} + \operatorname{trdeg}_k\kappa(s), \\ \dim_x X_s &= \dim\mathcal{O}_{X_s,x} + \operatorname{trdeg}_{\kappa(s)}\kappa(x) . \end{aligned} $$
Sottrai la seconda riga dalla prima. Per il @thm:flm-dimension la differenza delle dimensioni locali è $\dim\mathcal{O}_{X_s,x}$. La differenza dei gradi di trascendenza è $\operatorname{trdeg}_{\kappa(s)}\kappa(x)$, perché nelle torri i gradi si sommano. Quindi il risultato è la terza riga. Per l'ultima affermazione prendi come $x$ il punto generico di una componente della fibra.
:::

Confronta con il @thm:mph-fibre-dimension. Lì $f$ è un morfismo qualsiasi con immagine densa, e la dimensione $\dim X - \dim S$ è solo una stima dal basso, con uguaglianza su un aperto. La piattezza dà l'uguaglianza ovunque.

Il viceversa è falso. La normalizzazione del nodo ha fibre di dimensione $0 = 1 - 1$, ma non è piatta (@exr:flm-node). Se la base è regolare e il dominio non è troppo cattivo, allora il viceversa è vero. Questo è l'@exr:flm-miracle, che comprende tutti i morfismi tra varietà lisce.

::: check chk:flm-dimension
1. Calcola i tre numeri dell'@eq:flm-dimension per $\mathbb{A}^1_{\mathbb{Z}} \to \operatorname{Spec}\mathbb{Z}$ nel punto $(5, x^2 + 2)$ e nel punto $(x)$.
2. Sia $S$ il piano e $i : \operatorname{Spec} k \to S$ l'immersione chiusa dell'origine. Quali numeri violano il teorema?
3. Quale fibra di $\mathbb{A}^3_k \to \mathbb{A}^2_k$, $(x, y, z) \mapsto (1 + xy, x + z + xyz)$, è vuota? Quali sono le dimensioni delle altre sopra i punti chiusi con coordinate in $k$? Un morfismo piatto $\mathbb{A}^3_k \to \mathbb{A}^2_k$ su $k$ può avere una fibra di dimensione $2$?
4. In quale punto la dimostrazione del @cor:flm-equal-dimension usa che $X$ è irriducibile? Dai un esempio di famiglia piatta sopra una retta con fibre che hanno componenti di dimensioni diverse.
:::
