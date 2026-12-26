---
title: L'esattezza del completamento
source: content/A7-commutative-algebra/08-completion-artin-rees/05-acmp-exact.md
source_hash: "5c7a0c27"
translator: agent
reviewed_by: ""
---

Un'applicazione $A$-lineare $f : M \to L$ manda $I^nM$ in $I^nL$. Induce quindi applicazioni $M/I^nM \to L/I^nL$ e un'applicazione $\hat f : \hat{M} \to \hat{L}$ tra i completamenti. Il completamento conserva le successioni esatte? Un limite di applicazioni suriettive può non essere suriettivo, quindi esaminiamo prima i limiti inversi.

::: lemma lem:acmp-limit (Successioni esatte di torri)
Per ogni $n \ge 0$ sia $0 \to P_n \to Q_n \to R_n \to 0$ una successione esatta di gruppi abeliani. Supponiamo che le tre famiglie siano sistemi inversi, con applicazioni che commutano con quelle delle successioni. Se ogni applicazione $P_{n+1} \to P_n$ è suriettiva, allora
$$ 0 \to \varprojlim P_n \to \varprojlim Q_n \to \varprojlim R_n \to 0 $$
è esatta.
:::

::: proof
Possiamo supporre $P_n \subseteq Q_n$. Il nucleo di $\varprojlim Q_n \to \varprojlim R_n$ è formato dalle successioni $(q_n)$ con $q_n \in P_n$ per ogni $n$, quindi è $\varprojlim P_n$. Per la suriettività, sia $(r_n) \in \varprojlim R_n$. Costruiamo $q_n \in Q_n$ sopra $r_n$ passo per passo. Scegliamo un qualsiasi $q_0$ sopra $r_0$. Dato $q_n$, scegliamo un qualsiasi $q' \in Q_{n+1}$ sopra $r_{n+1}$. La sua immagine in $Q_n$ sta sopra $r_n$, quindi differisce da $q_n$ per un elemento $p \in P_n$. Solleviamo $p$ a un $p' \in P_{n+1}$ e correggiamo $q'$ con $p'$. Il nuovo elemento $q_{n+1}$ sta sopra $r_{n+1}$ e si manda in $q_n$.
:::

::: lean lem:acmp-limit
:::

::: theorem thm:acmp-exact (Il completamento è esatto)
Sia $I$ un ideale di un anello $A$ e $0 \to N \to M \to L \to 0$ una successione esatta di $A$-moduli.

1. L'applicazione $\hat{M} \to \hat{L}$ è suriettiva.
2. Se $A$ è noetheriano e $M$ è finitamente generato, allora $0 \to \hat{N} \to \hat{M} \to \hat{L} \to 0$ è esatta.
:::

::: proof
Possiamo supporre $N \subseteq M$ e $L = M/N$. Allora $I^nL = (I^nM + N)/N$ e il nucleo della suriezione $M/I^nM \to L/I^nL$ è $(I^nM + N)/I^nM \cong N/(N \cap I^nM)$. Quindi per ogni $n$ la successione
$$ 0 \to N/(N \cap I^nM) \to M/I^nM \to L/I^nL \to 0 $$ {#eq:acmp-level-n}
è esatta. Le applicazioni $N/(N \cap I^{n+1}M) \to N/(N \cap I^nM)$ sono suriettive, quindi si può applicare il @lem:acmp-limit. L'ultima applicazione è $\hat{M} \to \hat{L}$, e questo dimostra il punto 1. Il nucleo di questa applicazione è $\varprojlim N/(N \cap I^nM)$.

Per il punto 2, la filtrazione $(N \cap I^nM)$ di $N$ è stabile per il @thm:acmp-artin-rees. Per la @prop:acmp-same-topology essa differisce da $(I^nN)$ di un spostamento limitato, quindi per il @lem:acmp-compare l'applicazione naturale $\hat{N} \to \varprojlim N/(N \cap I^nM)$ è un isomorfismo.
:::

::: lean thm:acmp-exact
:::

Anche una successione esatta $N \to M \to L$ di moduli finitamente generati su un anello noetheriano rimane esatta. Basta spezzarla in successioni esatte brevi in corrispondenza dell'immagine di $N$ in $M$ e dell'immagine di $M$ in $L$.

Nel punto 2 l'ipotesi «finitamente generato» è necessaria. Per $\mathbb{Z} \subset \mathbb{Q}$ e $I = (p)$, il completamento di $\mathbb{Z}$ è $\mathbb{Z}_p$, ma, poiché $p^n\mathbb{Q} = \mathbb{Q}$, il completamento di $\mathbb{Q}$ è $0$. Quindi l'applicazione $\mathbb{Z}_p \to 0$ tra i completamenti non è iniettiva.

## Il completamento come prodotto tensoriale

Il modulo $\hat{M}$ è un modulo su $\hat{A}$. L'applicazione bilineare $(a, m) \mapsto a \cdot \iota(m)$, dove $\iota : M \to \hat{M}$ è l'applicazione naturale, induce un'applicazione naturale $\hat{A}$-lineare
$$ \alpha_M : \hat{A} \otimes_A M \to \hat{M} . $$ {#eq:acmp-tensor-map}

::: proposition prop:acmp-tensor (Il completamento come prodotto tensoriale)
Sia $I$ un ideale di un anello $A$ e $M$ un $A$-modulo finitamente generato. Allora $\alpha_M$ è suriettiva. Se $A$ è noetheriano, allora $\alpha_M$ è un isomorfismo, quindi $\hat{M} \cong \hat{A} \otimes_A M$.
:::

::: proof
Entrambi i membri dell'@eq:acmp-tensor-map commutano con le somme dirette finite, e $\alpha_A$ è l'isomorfismo $\hat{A} \otimes_A A \cong \hat{A}$. Quindi $\alpha_F$ è un isomorfismo per $F = A^r$. Scegliamo una suriezione $F \to M$ con nucleo $K$ e consideriamo il diagramma
$$ \begin{array}{ccccccc} \hat{A} \otimes K & \to & \hat{A} \otimes F & \to & \hat{A} \otimes M & \to & 0 \\ \downarrow & & \downarrow & & \downarrow & & \\ \hat{K} & \to & \hat{F} & \to & \hat{M} & \to & 0 \end{array} $$
le cui applicazioni verticali sono $\alpha_K$, $\alpha_F$ e $\alpha_M$. Il diagramma commuta, poiché $\alpha$ è naturale. L'applicazione $\hat{F} \to \hat{M}$ è suriettiva per il punto 1 del @thm:acmp-exact, e $\alpha_F$ è suriettiva. Quindi $\alpha_M$ è suriettiva.

Sia $A$ noetheriano. Allora $K$ è finitamente generato, quindi $\alpha_K$ è suriettiva per la prima parte. La riga superiore è esatta per il @thm:tnsm-right-exact, e quella inferiore per il @thm:acmp-exact. Sia $z \in \hat{A} \otimes M$ con $\alpha_M(z) = 0$ e solleviamo $z$ a un $w \in \hat{A} \otimes F$. Allora $\alpha_F(w)$ si manda in $0$ in $\hat{M}$, quindi è l'immagine di un elemento di $\hat{K}$. Questo elemento è $\alpha_K(u)$ per un certo $u \in \hat{A} \otimes K$. L'immagine $w'$ di $u$ in $\hat{A} \otimes F$ soddisfa $\alpha_F(w') = \alpha_F(w)$, quindi $w' = w$. Allora $z$ è l'immagine di $u$ attraverso due applicazioni consecutive di una successione esatta, e $z = 0$.
:::

::: lean prop:acmp-tensor
:::

::: example ex:acmp-quotient (Il completamento di un anello quoziente)
Sia $A$ noetheriano e $J$ un ideale di $A$. Con $M = A/J$ la proposizione dà $\widehat{A/J} \cong \hat{A} \otimes_A A/J \cong \hat{A}/J\hat{A}$, per il @thm:tnsm-quotient. Prendiamo $A = k[x, y]$, $I = (x, y)$ e $J = (y^2 - x^2(1 + x))$, il nodo. Per la @prop:acmp-power-series il suo completamento nell'origine è $k[[x, y]]/(y^2 - x^2(1 + x))$. Sia $2 \neq 0$ in $k$. Per la @sec:acmp-hensel l'anello $k[[x]]$ contiene una serie $w$ con $w^2 = 1 + x$ e termine noto $1$. Quindi
$$ y^2 - x^2(1 + x) = (y - xw)(y + xw) $$
in $k[[x, y]]$. Nessuno dei due fattori appartiene all'ideale, poiché ciascuno ha ordine $1$ mentre gli elementi non nulli dell'ideale hanno ordine almeno $2$. Il nodo è un'unica curva, e $k[x, y]/J$ è un dominio d'integrità. Il suo completamento non è un dominio d'integrità, perché vede i due rami nell'origine.
:::

Sia $A$ noetheriano e $N \to M$ un'applicazione iniettiva di moduli finitamente generati. Per il @thm:acmp-exact e la @prop:acmp-tensor l'applicazione $\hat{A} \otimes_A N \to \hat{A} \otimes_A M$ è iniettiva. Il Capitolo 12 estende questo risultato a tutti i moduli: $\hat{A}$ è un $A$-modulo piatto nel senso della @def:injf-flat.

::: check chk:acmp-exact
1. Trova il completamento di $\mathbb{Z}/12$ rispetto a $I = (2)$ e verificalo con $\mathbb{Z}_2 \otimes \mathbb{Z}/12$.
2. Completa la successione $0 \to \mathbb{Z} \xrightarrow{\ 5\ } \mathbb{Z} \to \mathbb{Z}/5 \to 0$ rispetto a $(5)$ e a $(3)$.
3. In quale punto della dimostrazione del punto 2 del @thm:acmp-exact si usa che $A$ è noetheriano?
:::
