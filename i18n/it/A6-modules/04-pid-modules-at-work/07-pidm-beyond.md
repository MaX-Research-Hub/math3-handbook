---
title: Oltre i domini a ideali principali
source: content/A6-modules/04-pid-modules-at-work/07-pidm-beyond.md
source_hash: "b9f948aa"
translator: agent
reviewed_by: ""
---

## Dove si ferma il teorema di struttura

Il teorema di struttura (@thm:snf-structure) ha due ipotesi: l'anello è un dominio a ideali principali e il modulo è finitamente generato. Ogni esempio qui sotto si fonda su un'idea: in un dominio, due elementi non nulli si incontrano sempre.

## Due variabili

Sia $k$ un campo, $R = k[x, y]$ e $\mathfrak{m} = (x, y)$, l'ideale dei polinomi con termine costante $0$. È un sottomodulo finitamente generato del modulo libero $R$ e non ha torsione. Su un dominio a ideali principali un tale modulo è libero (@thm:snf-submodule-free). Su $R$ non lo è.

::: proposition prop:pidm-xy-not-free (L'ideale $(x, y)$) {lean="none: this library has not stated that the ideal is indecomposable and not free"}
Sia $R = k[x, y]$ e $\mathfrak{m} = (x, y)$.

1. Due elementi qualsiasi di $\mathfrak{m}$ sono linearmente dipendenti su $R$, e $\mathfrak{m}$ non è libero.
2. $\mathfrak{m}$ è indecomponibile: se $\mathfrak{m} = N_1 \oplus N_2$, allora $N_1 = 0$ oppure $N_2 = 0$.
3. $\mathfrak{m}$ non è somma diretta di moduli ciclici.
:::

::: proof
1. Per $a, b \in \mathfrak{m}$, si ha $b \cdot a - a \cdot b = 0$, e i coefficienti $(b, -a)$ non sono entrambi $0$ a meno che $a = b = 0$. Quindi una base di $\mathfrak{m}$ ha al più un elemento. Non è vuota, poiché $\mathfrak{m} \neq 0$. Una base $\{c\}$ darebbe $\mathfrak{m} = Rc$. Allora $c$ divide $x$ e $y$, quindi $c$ è una costante non nulla, che non appartiene a $\mathfrak{m}$. Dunque $\mathfrak{m}$ non è libero.

2. Sia $\mathfrak{m} = N_1 \oplus N_2$ e supponiamo che $a \in N_1$ e $b \in N_2$ siano entrambi non nulli. Il prodotto $ab$ è $b \cdot a \in N_1$ e anche $a \cdot b \in N_2$, quindi $ab \in N_1 \cap N_2 = 0$. Ma $R$ è un dominio, quindi $ab \neq 0$. Dunque $N_1 = 0$ oppure $N_2 = 0$.

3. Per il punto 2, una somma diretta di moduli ciclici uguale a $\mathfrak{m}$ ha un solo addendo non nullo, quindi $\mathfrak{m}$ sarebbe ciclico, $\mathfrak{m} = Rc$. Il punto 1 ha mostrato che ciò non avviene.
:::

La dimostrazione usa solo il fatto che $R$ è un dominio e che l'ideale non è principale. Quindi ogni ideale di un dominio che non è principale è indecomponibile e non libero. L'ideale $I = (2, 1 + \sqrt{-5})$ di $\mathbb{Z}[\sqrt{-5}]$ è un esempio, e il @thm:proj-ideal-not-free ha mostrato che è proiettivo. L'ideale $\mathfrak{m}$ non è nemmeno proiettivo (@exr:proj-not-projective-m). La @fig:pidm-xy mostra perché i due generatori $x$ e $y$ di $\mathfrak{m}$ non formano una base.

::: figure fig:pidm-xy {fig=a6-pidm-xy width=0.8}
I monomi $x^iy^j$ con $i, j \leq 4$ come punti. L'ideale $(x, y)$ li contiene tutti tranne $1$. I multipli di $x$ riempiono le colonne $i \geq 1$, i multipli di $y$ riempiono le righe $j \geq 1$, e le due regioni si sovrappongono nei multipli di $xy$. La sovrapposizione è la relazione $y \cdot x - x \cdot y = 0$, ed è il motivo per cui i due generatori non formano una base.
:::

## Moduli non finitamente generati

Su $\mathbb{Z}$ la seconda ipotesi è importante. I razionali non hanno torsione e non sono liberi (@prop:modh-q-not-free). Il ragionamento del punto 2 qui sopra dimostra di più: se $\mathbb{Q} = N_1 \oplus N_2$ con $a = p/q \in N_1$ e $b = r/s \in N_2$ non nulli, allora $qr \cdot a = pr = ps \cdot b$ è un elemento non nullo di $N_1 \cap N_2$. Quindi $\mathbb{Q}$ è indecomponibile e non è ciclico, dunque non è una somma diretta di gruppi ciclici.

Il prodotto $\mathbb{Z}^{\mathbb{N}}$ di un numero numerabile di copie di $\mathbb{Z}$ è il gruppo di tutte le successioni di interi, con la somma presa termine per termine. Non ha torsione e contiene la somma diretta $\mathbb{Z}^{(\mathbb{N})}$ delle successioni con un numero finito di termini non nulli, che è libera con base $e_0, e_1, e_2, \dots$. Il prodotto stesso non è libero. Enunciamo questo fatto senza dimostrazione.

::: theorem thm:pidm-baer-specker (Baer e Specker) {lean="none: the Baer-Specker theorem is not in Mathlib"}
1. Il gruppo $\mathbb{Z}^{\mathbb{N}}$ non è un gruppo abeliano libero [@baer1937].
2. Ogni sottogruppo numerabile di $\mathbb{Z}^{\mathbb{N}}$ è libero [@specker1950].
3. Ogni omomorfismo $\mathbb{Z}^{\mathbb{N}} \to \mathbb{Z}$ è nullo sulle successioni che iniziano con $N$ zeri, per un certo $N$. Quindi $\operatorname{Hom}(\mathbb{Z}^{\mathbb{N}}, \mathbb{Z}) \cong \mathbb{Z}^{(\mathbb{N})}$, per restrizione agli $e_n$ [@specker1950].
:::

Il punto 3 implica il punto 1. Se $\mathbb{Z}^{\mathbb{N}}$ avesse una base $B$, allora $B$ sarebbe non numerabile, poiché $\mathbb{Z}^{\mathbb{N}}$ è non numerabile e un gruppo abeliano libero su un insieme numerabile è numerabile. Per il @thm:modh-free-universal gli omomorfismi in $\mathbb{Z}$ corrisponderebbero alle applicazioni $B \to \mathbb{Z}$, che formano un insieme non numerabile. Il punto 3 dice invece che gli omomorfismi formano un insieme numerabile.

## Domini di Dedekind

Tra i domini a ideali principali e $k[x, y]$ si trovano gli anelli degli interi dei campi numerici, come $\mathbb{Z}[\sqrt{-5}]$. Lì gli ideali possono non essere principali, ma ogni ideale non nullo è proiettivo, e il teorema di Steinitz (@thm:proj-steinitz) descrive i moduli proiettivi finitamente generati. Quelli non nulli sono della forma $R^{n-1} \oplus J$ per un ideale $J$, dove $n \geq 1$ è il rango. L'ideale $J$ conta solo a meno di moltiplicazione per un elemento non nullo del campo delle frazioni. Su un tale anello, un modulo finitamente generato senza torsione è una somma diretta di ideali, quindi è proiettivo [@steinitz1911]. Per un modulo finitamente generato $M$ con sottomodulo di torsione $T$, il quoziente $M/T$ non ha torsione, quindi è proiettivo, e la successione $0 \to T \to M \to M/T \to 0$ si spezza per il @thm:proj-equivalent. Quindi $M \cong T \oplus R^{n-1} \oplus J$ quando $M \neq T$, e il teorema di struttura resta vero con una modifica: la parte libera $R^n$ diventa $R^{n-1} \oplus J$, e la classe di $J$ è un nuovo invariante.

::: check chk:pidm-beyond
1. Trova $r, s \in k[x, y]$, non entrambi $0$, tali che $r \cdot x^2 + s \cdot (xy + y^2) = 0$.
2. L'ideale $(2, x)$ di $\mathbb{Z}[x]$ è libero? È indecomponibile?
3. Dimostra che $\mathbb{Z}[\tfrac12] = \{ a/2^n : a \in \mathbb{Z}, \ n \geq 0 \}$ non è una somma diretta di gruppi ciclici.
:::
