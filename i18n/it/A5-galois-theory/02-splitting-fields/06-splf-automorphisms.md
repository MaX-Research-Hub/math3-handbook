---
title: Automorfismi di un'estensione
source: content/A5-galois-theory/02-splitting-fields/06-splf-automorphisms.md
source_hash: "6909f572"
translator: agent
reviewed_by: ""
---

Il coniugio complesso $a + bi \mapsto a - bi$ è una biiezione $\mathbb{C} \to \mathbb{C}$ che rispetta le somme e i prodotti e fissa ogni numero reale. Scambia le due radici $\pm i$ di $x^2 + 1$. Questa sezione studia le applicazioni di questo tipo per un'estensione qualsiasi.

::: definition def:splf-automorphism (Automorfismo di un'estensione)
Sia $L/K$ un'estensione. Un **automorfismo di un'estensione** $L/K$, oppure un **$K$-automorfismo** di $L$, è un isomorfismo di campi $\sigma \colon L \to L$ tale che $\sigma(c) = c$ per ogni $c \in K$. I $K$-automorfismi di $L$ formano un gruppo rispetto alla composizione, indicato con $\operatorname{Aut}(L/K)$.
:::

::: lean def:splf-automorphism
:::

L'identità è un $K$-automorfismo, la composizione di due di essi fissa $K$, e così pure l'inversa di uno di essi. Quindi $\operatorname{Aut}(L/K)$ è un sottogruppo del gruppo di tutti gli [[automorphism|automorfismi]] di $L$. Un $K$-automorfismo è anche un'applicazione lineare di $L$ come spazio vettoriale su $K$, poiché $\sigma(c\beta) = \sigma(c)\sigma(\beta) = c\,\sigma(\beta)$.

::: proposition prop:splf-roots-permuted (Gli automorfismi permutano le radici)
Sia $\sigma \in \operatorname{Aut}(L/K)$ e $f \in K[x]$.

1. Se $\alpha \in L$ è una radice di $f$, allora anche $\sigma(\alpha)$ lo è. Quindi $\sigma$ permuta l'insieme $R$ delle radici di $f$ in $L$.
2. Se $L = K(\alpha_1, \dots, \alpha_n)$, allora $\sigma$ è determinato dai valori $\sigma(\alpha_1), \dots, \sigma(\alpha_n)$.
3. Se $L$ è generato su $K$ dall'insieme $R$, allora l'applicazione che manda $\sigma$ nella sua restrizione a $R$ è un omomorfismo di gruppi iniettivo da $\operatorname{Aut}(L/K)$ al gruppo delle permutazioni di $R$.
:::

::: proof
1. Sia $f = \sum a_i x^i$. Poiché $\sigma$ fissa ogni $a_i$, si ha $f(\sigma(\alpha)) = \sum a_i\sigma(\alpha)^i = \sigma\bigl(\sum a_i\alpha^i\bigr) = \sigma(0) = 0$. Quindi $\sigma$ manda $R$ in $R$. È iniettiva e $R$ è finito, quindi permuta $R$.
2. Ogni elemento di $L$ è un quoziente di polinomi negli $\alpha_i$ con coefficienti in $K$ (@prop:fext-adjoin-quotients). L'applicazione $\sigma$ fissa i coefficienti e rispetta somme, prodotti e quozienti, quindi i valori $\sigma(\alpha_i)$ ne determinano l'immagine.
3. La restrizione rispetta la composizione, quindi è un omomorfismo. È iniettiva per il punto 2.
:::

::: lean prop:splf-roots-permuted
:::

Quindi per un campo di spezzamento di un polinomio di grado $n$, $\operatorname{Aut}(L/K)$ è isomorfo a un sottogruppo di $S_n$ (@def:grp-symmetric-group). Per il teorema di Lagrange (@thm:cos-lagrange) il suo ordine divide $n!$. Il teorema successivo dà una limitazione più stretta.

::: theorem thm:splf-aut-bound (L'ordine del gruppo degli automorfismi)
Sia $L$ un campo di spezzamento di $f \in K[x]$ su $K$. Allora $\lvert\operatorname{Aut}(L/K)\rvert \le [L : K]$, con uguaglianza quando le radici di $f$ in $L$ sono distinte.
:::

::: proof
Applichiamo il @thm:splf-uniqueness con $K' = K$, $L' = L$ e $\sigma$ l'identità. Gli isomorfismi $L \to L$ che estendono l'identità di $K$ sono gli elementi di $\operatorname{Aut}(L/K)$.
:::

::: lean thm:splf-aut-bound
:::

## Tre gruppi

::: example ex:splf-v4 (I quattro automorfismi di Q(√2, √3))
Sia $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$. Le quattro radici $\pm\sqrt 2, \pm\sqrt 3$ sono distinte e $[L : \mathbb{Q}] = 4$, quindi $\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 4$. Un $\mathbb{Q}$-automorfismo manda $\sqrt 2$ in una radice di $x^2 - 2$ e $\sqrt 3$ in una radice di $x^2 - 3$. Quindi i quattro automorfismi sono i quattro cambi di segno
$$ \sigma_{\epsilon, \eta} \colon \sqrt 2 \mapsto \epsilon\sqrt 2, \quad \sqrt 3 \mapsto \eta\sqrt 3, \qquad \epsilon, \eta \in \{1, -1\} , $$
rappresentati nella @fig:splf-v4. Sulla base $1, \sqrt 2, \sqrt 3, \sqrt 6$, l'applicazione $\sigma_{\epsilon, \eta}$ moltiplica le coordinate per $1, \epsilon, \eta, \epsilon\eta$. Ciascuna composta con sé stessa dà l'identità. Quindi $\operatorname{Aut}(L/\mathbb{Q})$ è il [[klein-four-group|gruppo di Klein]] $V_4$ (@def:grp-klein-four).
:::

::: figure fig:splf-v4 {fig=a5-splf-v4 width=0.9}
I quattro automorfismi di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ su $\mathbb{Q}$ in una griglia 2 per 2, secondo il segno di $\sqrt 2$ (colonne) e di $\sqrt 3$ (righe). Ogni casella elenca le immagini di $\sqrt 2$, $\sqrt 3$ e $\sqrt 6$. L'elemento $\sqrt 6$ cambia segno esattamente quando cambia segno uno solo tra $\sqrt 2$ e $\sqrt 3$.
:::

::: example ex:splf-cbrt2-trivial (Un campo senza automorfismi tranne l'identità)
Sia $L = \mathbb{Q}(\theta)$ con $\theta = \sqrt[3]{2}$. Un $\mathbb{Q}$-automorfismo manda $\theta$ in una radice cubica di 2 in $L$. Il campo $L$ è contenuto in $\mathbb{R}$ e $\theta$ è l'unica radice cubica reale di 2. Quindi $\sigma(\theta) = \theta$ e $\operatorname{Aut}(L/\mathbb{Q})$ è banale, benché $[L : \mathbb{Q}] = 3$. L'uguaglianza del @thm:splf-aut-bound non vale qui, perché $L$ non è un campo di spezzamento.
:::

::: proposition prop:splf-cbrt2-s3 (Gli automorfismi di Q(∛2, ω)) {lean="none: the statement is a computation in the splitting field of x^3 - 2 over Q, which Mathlib does not carry out"}
Sia $L = \mathbb{Q}(\theta, \omega)$, il campo di spezzamento di $x^3 - 2$. La restrizione alle tre radici $\theta, \omega\theta, \omega^2\theta$ è un isomorfismo da $\operatorname{Aut}(L/\mathbb{Q})$ al gruppo $S_3$ di tutte le permutazioni delle radici. Il gruppo è generato da
$$ \rho \colon \theta \mapsto \omega\theta, \ \omega \mapsto \omega \qquad\text{e}\qquad \kappa \colon \theta \mapsto \theta, \ \omega \mapsto \omega^2 , $$
dove $\rho$ ha ordine 3 e $\kappa$ è il coniugio complesso.
:::

::: proof
Le radici sono distinte e $[L : \mathbb{Q}] = 6$, quindi $\operatorname{Aut}(L/\mathbb{Q})$ ha ordine 6 per il @thm:splf-aut-bound. Per la @prop:splf-roots-permuted si immerge in $S_3$, che ha anch'esso ordine 6. Quindi l'immersione è suriettiva. Un automorfismo manda $\theta$ in una delle 3 radici di $x^3 - 2$ e $\omega$ in una delle 2 radici di $x^2 + x + 1$, e questi due valori lo determinano. Ciò dà al più $3 \cdot 2 = 6$ scelte, e gli automorfismi sono 6, quindi ogni scelta si realizza. In particolare $\rho$ esiste, e agisce così: $\theta \mapsto \omega\theta \mapsto \omega^2\theta \mapsto \theta$, un ciclo di ordine 3. Il coniugio complesso manda $L$ in sé stessa, poiché permuta le radici di $x^3 - 2$, che generano $L$. Fissa $\theta$ e scambia $\omega\theta$ con $\omega^2\theta$, una trasposizione. Un ciclo di ordine 3 e una trasposizione generano $S_3$.
:::

Le radici di $x^3 - 2$ sono i vertici di un triangolo equilatero, e i sei automorfismi vi agiscono come le sei simmetrie del triangolo (@fig:splf-s3-triangle). L'automorfismo $\rho$ è la rotazione di un terzo di giro, e $\kappa$ è la riflessione rispetto all'asse reale. È l'isomorfismo $D_3 \cong S_3$ dell'@ex:grp-d3-s3.

::: figure fig:splf-s3-triangle {fig=a5-splf-s3-triangle width=0.95}
I sei automorfismi di $\mathbb{Q}(\sqrt[3]{2}, \omega)$ come simmetrie del triangolo delle radici di $x^3 - 2$. Riga superiore: l'identità, $\rho$ e $\rho^2$, rotazioni di 0, 120 e 240 gradi. Riga inferiore: $\kappa$, $\rho\kappa$ e $\rho^2\kappa$, le riflessioni. In ogni pannello una freccia va da ogni radice alla sua immagine.
:::

Il gruppo degli automorfismi di $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$ dell'@ex:splf-x4-plus-1 ha anch'esso ordine 4. I suoi elementi mandano $\zeta_8$ in $\zeta_8^k$ per $k = 1, 3, 5, 7$. Poiché $k^2 \equiv 1 \pmod 8$ per ogni $k$ dispari, ogni elemento ha ordine al più 2, e il gruppo è di nuovo $V_4$. Permuta le quattro radici, ma è molto più piccolo di $S_4$: per il punto 2 della @prop:splf-roots-permuted, l'immagine di $\zeta_8$ determina l'automorfismo.

::: pitfall pit:splf-aut-not-all-perms (Non ogni permutazione delle radici è un automorfismo)
In $\mathbb{Q}(\sqrt 2, \sqrt 3)$, lo scambio $\sqrt 2 \leftrightarrow \sqrt 3$ che fissa $-\sqrt 2$ e $-\sqrt 3$ è una permutazione delle quattro radici, ma nessun automorfismo la realizza. Un automorfismo manda una radice di $x^2 - 2$ in una radice di $x^2 - 2$. Il gruppo $V_4$ ha 4 elementi, e le quattro radici ammettono $4! = 24$ permutazioni.
:::

::: check chk:splf-automorphisms
1. Elenca gli elementi di $\operatorname{Aut}(\mathbb{Q}(i)/\mathbb{Q})$.
2. In $\mathbb{Q}(\sqrt[3]{2}, \omega)$, calcola $\rho^2(\sqrt[3]{4})$ e $\kappa\rho(\omega\sqrt[3]{2})$.
3. L'applicazione $a + b\sqrt 2 \mapsto a + 2b\sqrt 2$ è un automorfismo di $\mathbb{Q}(\sqrt 2)$?
:::
