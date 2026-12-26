---
title: Il teorema di struttura, forma dei fattori invarianti
source: content/A4-rings/09-pid-modules/05-snf-invariant.md
source_hash: "7f0f0ad5"
translator: agent
reviewed_by: ""
---

Ora mettiamo insieme i pezzi. Un modulo finitamente generato è un quoziente di $R^n$, e basi adattate rendono il quoziente una somma diretta di moduli ciclici.

::: theorem thm:snf-structure (Moduli finitamente generati su un dominio a ideali principali)
Sia $R$ un dominio a ideali principali e $M$ un $R$-modulo finitamente generato. Allora
$$ M \cong R^s \oplus R/(d_1) \oplus R/(d_2) \oplus \dots \oplus R/(d_t) $$
per un intero $s \geq 0$ ed elementi non nulli $d_1, \dots, d_t$ di $R$ che non sono elementi invertibili, con $d_1 \mid d_2 \mid \dots \mid d_t$.
:::

::: proof
Sia $M$ generato da $n$ elementi, e sia $\pi: R^n \to M$ l'applicazione che manda la base standard in questi elementi. È suriettiva, quindi $M \cong R^n / K$ con $K = \ker \pi$, per il primo teorema di isomorfismo. Per la @prop:snf-stacked esistono basi adattate $e_1, \dots, e_n$ e $d_1, \dots, d_r$ per $K \subseteq R^n$. Per il @cor:snf-quotient-of-stacked,
$$ M \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} . $$
Se $d_i$ è un elemento invertibile, allora $(d_i) = R$ e $R/(d_i) = 0$, quindi omettiamo questi addendi. Poiché $d_1 \mid d_2 \mid \dots$, gli elementi invertibili vengono per primi: se $d_i$ è un elemento invertibile e $j < i$, allora $d_j$ divide un elemento invertibile, e quindi è invertibile anch'esso. Gli elementi che restano sono non nulli, non sono elementi invertibili e ciascuno divide ancora il successivo. Poniamo $s = n - r$ e li numeriamo di nuovo $d_1, \dots, d_t$.
:::

Il @thm:snf-structure è il **teorema di struttura per i moduli finitamente generati** su un dominio a ideali principali. La dimostrazione è costruttiva quando sappiamo calcolare in $R$: si scelgono dei generatori, si trova una matrice di presentazione e la si riduce a forma normale di Smith. La @sec:snf-uniqueness dimostra che $s$ e i $d_i$, a meno di elementi invertibili, dipendono solo da $M$.

::: definition def:snf-invariant-factors (Fattori invarianti di un modulo)
Nel @thm:snf-structure gli elementi $d_1, \dots, d_t$, ciascuno a meno di un elemento invertibile, sono i **fattori invarianti del modulo** $M$, e l'intero $s$ è il *rango* di $M$.
:::

::: lean def:snf-invariant-factors
:::

Su $\mathbb{Z}$ prendiamo i $d_i$ positivi, e questi sono i fattori invarianti di un gruppo abeliano in A3 (@def:fab-invariant-factors). Su $F[x]$ li prendiamo monici. Per il modulo $V_A$ di una matrice sono i fattori invarianti di A2 (@def:rcf-invariant-factors) che non sono uguali a $1$, come mostra il Capitolo 10. Se $M$ è libero, il rango di $M$ coincide con il rango di un modulo libero (@def:modh-rank), poiché allora $t = 0$ per il @thm:snf-uniqueness.

::: example ex:snf-structure (Moduli in forma dei fattori invarianti)
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ è presentato da $\operatorname{diag}(4, 6)$. I suoi minori danno $\Delta_1 = 2$ e $\Delta_2 = 24$, quindi la forma normale di Smith è $\operatorname{diag}(2, 12)$, e $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/12$. I fattori invarianti sono $2, 12$ e il rango è $0$.
2. La matrice $\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{pmatrix}$ ha $\Delta_1 = 1$, $\Delta_2 = 3$ e determinante $0$. Quindi la sua forma normale di Smith è $\operatorname{diag}(1, 3, 0)$, e il gruppo che presenta è $\mathbb{Z} \oplus \mathbb{Z}/3$, di rango $1$ con l'unico fattore invariante $3$.
3. Per $A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$, il modulo $V_A$ su $\mathbb{Q}[x]$ è $\mathbb{Q}[x]/((x - 2)^2)$, per l'@ex:snf-two-reductions. Ha rango $0$ e l'unico fattore invariante $(x - 2)^2$.
4. $R^n$ ha rango $n$ e nessun fattore invariante. Il modulo nullo ha rango $0$ e nessun fattore invariante.
:::

L'esempio seguente disegna l'isomorfismo.

::: example ex:snf-lattice-quotient (Un quoziente del reticolo del piano)
Sia $N \subseteq \mathbb{Z}^2$ generato da $(2, 4)$ e $(6, 2)$, le colonne di $A = \begin{pmatrix} 2 & 6 \\ 4 & 2 \end{pmatrix}$. L'@alg:snf-smith dà $\operatorname{diag}(2, 10)$, con
$$ P = \begin{pmatrix} 1 & 0 \\ 2 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -3 \\ 0 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 \\ 0 & 10 \end{pmatrix} . $$
L'applicazione $v \mapsto Pv$ manda $N$ su $2\mathbb{Z} \oplus 10\mathbb{Z}$. Quindi
$$ (a, b) \mapsto (a \bmod 2, \ (2a - b) \bmod 10) $$
è un isomorfismo $\mathbb{Z}^2 / N \to \mathbb{Z}/2 \oplus \mathbb{Z}/10$. Il gruppo ha $20 = |\det A|$ elementi. La classe di $(1, 2)$ ha ordine $2$, e la classe di $(0, 1)$ ha ordine $10$. La @fig:snf-lattice-quotient etichetta ogni punto di un parallelogramma di $N$ con la sua immagine.
:::

::: figure fig:snf-lattice-quotient {fig=a4-snf-lattice-quotient width=0.85}
Il quoziente $\mathbb{Z}^2 / N$ con $N$ generato da $(2, 4)$ e $(6, 2)$. I punti cerchiati sono i punti di $N$. I venti punti di $\mathbb{Z}^2$ nel parallelogramma ombreggiato, inclusi due dei suoi lati, appartengono a venti classi diverse. Ciascuno porta la coppia $(a \bmod 2, (2a - b) \bmod 10)$ della sua classe in $\mathbb{Z}/2 \oplus \mathbb{Z}/10$.
:::

Per un modulo di rango $0$ l'ultimo fattore invariante ha un significato proprio.

::: proposition prop:snf-annihilator (L'ultimo fattore invariante)
Sia $M$ un $R$-modulo finitamente generato di rango $0$, con fattori invarianti $d_1 \mid \dots \mid d_t$. Allora $\operatorname{Ann}(M) = (d_t)$, e un elemento di $M$ ha annullatore $(d_t)$.
:::

::: proof
Scriviamo $M = R/(d_1) \oplus \dots \oplus R/(d_t)$. Poiché $d_i \mid d_t$, $d_t$ annulla ogni addendo, quindi $(d_t) \subseteq \operatorname{Ann}(M)$. L'elemento $m = (0, \dots, 0, 1)$ ha $\operatorname{Ann}(m) = (d_t)$, quindi $\operatorname{Ann}(M) \subseteq \operatorname{Ann}(m) = (d_t)$.
:::

Per $R = \mathbb{Z}$ questo afferma che un gruppo abeliano finito ha un elemento il cui ordine è l'esponente del gruppo, come in A3 (@prop:fab-exponent-element). Per $V_A$ afferma che l'ultimo fattore invariante è il polinomio minimo di $A$.

::: check chk:snf-invariant
1. Trova i fattori invarianti di $\mathbb{Z}/6 \oplus \mathbb{Z}/10 \oplus \mathbb{Z}/15$.
2. Il $\mathbb{Q}[x]$-modulo $M$ è presentato da $\operatorname{diag}(x, x(x - 1))$. Trova i suoi fattori invarianti e $\operatorname{Ann}(M)$.
3. Trova l'annullatore di $\mathbb{Z}/4 \oplus \mathbb{Z}/6$, e un elemento il cui annullatore sia lo stesso ideale.
:::
