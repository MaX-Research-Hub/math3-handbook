---
title: Esercizi
source: content/G13-schemes/09-line-bundles-and-divisors/exercises.md
source_hash: "095c8561"
translator: agent
reviewed_by: ""
---

::: exercise exr:lbd-number {level=1}
Trova il divisore di $12/35$ su $\operatorname{Spec}\mathbb{Z}$. Quali numeri razionali hanno divisore $0$?
:::

::: exercise exr:lbd-line-function {level=1}
Trova il divisore di $xy/(x + y)^2$ su $\mathbb{P}^1_k$ con coordinate omogenee $x, y$, e verifica il suo grado.
:::

::: exercise exr:lbd-cubic {level=1}
Sia $C \subset \mathbb{P}^2_k$ la curva di una forma irriducibile $F$ di grado $3$. Trova la sua classe in $\operatorname{Cl}(\mathbb{P}^2_k)$ e una funzione che mostri $C \sim L_1 + L_2 + L_3$ per tre rette.
:::

::: exercise exr:lbd-two-lines {level=1}
Trova il gruppo delle classi di $\mathbb{P}^2_k$ privato di due rette distinte, e tutte le unità su questo aperto.
:::

::: exercise exr:lbd-square {level=2}
Sia $A = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ e $P = (2, w)$ come nella @sec:lbd-opening.

1. Calcola $P^2$ e trova un generatore.
2. La funzione di transizione di $\widetilde{P}$ è $g = w/2$ su $D(6)$. Dimostra che $g^2 = v_3/v_2$ con un'unità $v_2$ su $D(2)$ e un'unità $v_3$ su $D(3)$.
:::

::: exercise exr:lbd-quadric-class {level=2}
Sia $k$ un campo. Dimostra che $\operatorname{Cl}(\mathbb{P}^1_k \times_k \mathbb{P}^1_k) \cong \mathbb{Z}^2$ e trova generatori. Trova la classe della diagonale.
:::

::: exercise exr:lbd-open-affine-space {level=2}
Sia $U$ un sottoinsieme aperto non vuoto di $\mathbb{A}^n_k$. Dimostra che $\operatorname{Cl}(U) = 0$ e $\operatorname{Pic}(U) = 0$. Vale lo stesso per ogni sottoschema chiuso di $\mathbb{A}^n_k$ che è integro e normale?
:::

::: exercise exr:lbd-two-sections {level=2}
Prendi due tra le sezioni $x_0^2, x_0x_1, x_1^2$ di $\mathcal{O}(2)$ su $\mathbb{P}^1_k$. Per ogni scelta stabilisci se generano $\mathcal{O}(2)$. Descrivi il morfismo verso $\mathbb{P}^1_k$ che esse definiscono, su $\mathbb{P}^1_k$ o fuori dai punti base, e la sua immagine.
:::

::: exercise exr:lbd-segre {level=2}
Trova il pullback di $\mathcal{O}(1)$ con l'embedding di Segre $\mathbb{P}^m_k \times_k \mathbb{P}^n_k \to \mathbb{P}^{mn + m + n}_k$ e con l'embedding di Veronese $\mathbb{P}^n_k \to \mathbb{P}^N_k$ dato da tutti i monomi di grado $d$. Quali divisori su $\mathbb{P}^n_k$ sono pullback di iperpiani con l'embedding di Veronese?
:::

::: exercise exr:lbd-random-functions {level=2 compute=true}
Sia $k = \mathbb{F}_p$ e siano $f, g \in k[t]$ polinomi non nulli di grado al più $8$.

1. Scrivi un programma che calcoli il divisore di $f/g$ su $\mathbb{P}^1_k$, con un elemento per ogni polinomio monico irriducibile e uno per il punto $\infty$. Verifica per $1000$ coppie casuali e per $p = 2, 3, 5$ che il grado sia $0$.
2. Trova una funzione per cui la somma degli ordini senza i fattori $[\kappa(x) : k]$ non sia $0$.
3. Dimostra che un polinomio casuale di grado al più $8$, con $0$ compreso, ha in media uno zero in $\mathbb{F}_p$, dove gli zeri multipli contano una volta sola. Confronta con il programma.
:::

::: exercise exr:lbd-lean {level=2 lean=true}
Enuncia e dimostra in Lean che $v(ab) = v(a) + v(b)$ per l'ordine $v$ di un anello di valutazione discreta, con valore $\infty$ in $0$.
:::

::: lean exr:lbd-lean
:::

::: exercise exr:lbd-cone-n {level=3}
Sia $k$ un campo, $n \geq 1$ e $A = k[u, v, w]/(uv - w^n)$.

1. Dimostra che l'applicazione $u \mapsto s^n$, $v \mapsto t^n$, $w \mapsto st$ induce un isomorfismo di $A$ con il sottoanello di $k[s, t]$ generato dai monomi $s^at^b$ con $a \equiv b \pmod n$.
2. Dimostra che $A$ è integralmente chiuso, anche se la caratteristica di $k$ divide $n$.
3. Dimostra l'@eq:lbd-cone-n e che $\operatorname{Cl}(\operatorname{Spec} A) \cong \mathbb{Z}/n$.
:::

::: exercise exr:lbd-ample-quadric {level=3}
Sia $k$ un campo e $X = \mathbb{P}^1_k \times_k \mathbb{P}^1_k$. Dimostra che $\mathcal{O}(a, b)$ è globalmente generato esattamente quando $a, b \geq 0$, e che è ampio esattamente quando $a, b > 0$. Dimostra che ogni $\mathcal{O}(a, b)$ ampio è molto ampio rispetto a $k$.
:::

::: exercise exr:lbd-cusp {level=3}
Sia $C \subset \mathbb{P}^2_k$ la curva $y^2z = x^3$ con la cuspide $c = (0 : 0 : 1)$, e sia $\nu : \mathbb{P}^1_k \to C$ il morfismo $t \mapsto (t^2 : t^3 : 1)$. Il *grado* di un fascio invertibile $\mathcal{L}$ su $C$ è il $d$ tale che $\nu^\ast\mathcal{L} \cong \mathcal{O}(d)$.

1. Dimostra che $\nu$ è un isomorfismo su $C \setminus \{c\}$, e che $\mathcal{O}_{C, c}$ è formato dagli elementi $g \in k[t]_{(t)}$ con $g'(0) = 0$.
2. Per $a \in k^\times \cup \{\infty\}$ sia $P_a = \nu(a)$. Dimostra che $\mathcal{O}_C(P_a) \cong \mathcal{O}_C(P_b)$ solo per $a = b$. Deduci che $\operatorname{Pic}(C)$ non è isomorfo a $\mathbb{Z}$, per ogni campo $k$.
3. Dimostra che il nucleo del grado è isomorfo al gruppo additivo di $k$.
:::

::: exercise exr:lbd-point-ideal {level=3}
Sia $k$ un campo.

1. Dimostra che nessun ideale massimale di $k[x, y]$ è invertibile.
2. Sia $\widetilde{X}$ lo scoppiamento di $\mathbb{A}^2_k$ nell'origine, con divisore eccezionale $E$. Dimostra che $\operatorname{Pic}(\widetilde{X}) \cong \mathbb{Z}$, con generatore $\mathcal{O}(E)$.
3. Quali curve $C$ per l'origine hanno pullback $b^{-1}(C) = E + C'$ con $C'$ che non contiene $E$?
:::

::: exercise exr:lbd-constant-maps {level=3}
Sia $k$ un campo e $0 \leq m < n$. Dimostra che ogni $k$-morfismo $\mathbb{P}^n_k \to \mathbb{P}^m_k$ è costante, cioè si fattorizza attraverso un punto razionale di $\mathbb{P}^m_k$.
:::

::: exercise exr:lbd-two-origins {level=3}
Sia $X$ la retta su $k$ con due origini $o_1$ e $o_2$ (@ex:schm-two-origins).

1. Dimostra che $\operatorname{Pic}(X) \cong \mathbb{Z}$.
2. Trova le classi di $\mathcal{O}_X(o_1)$ e $\mathcal{O}_X(o_2)$.
3. Quali fasci invertibili su $X$ sono globalmente generati? Uno di essi è ampio?
:::

::: exercise exr:lbd-claborn {level=4 source=claborn1966}
Sia $A$ un dominio di Dedekind con campo delle frazioni $K$, e sia $T$ un insieme di ideali massimali di $A$, non tutti. Sia $B$ l'insieme degli $x \in K$ con $v_{\mathfrak{p}}(x) \geq 0$ per tutti gli ideali massimali $\mathfrak{p} \notin T$.

1. Dimostra che $\mathfrak{p}B = B$ per $\mathfrak{p} \in T$, e $\mathfrak{p}B \neq B$ per $\mathfrak{p} \notin T$.
2. Dimostra che $J = (J \cap A)B$ per ogni ideale $J$ di $B$. Deduci che $B$ è un dominio di Dedekind con ideali massimali $\mathfrak{p}B$, $\mathfrak{p} \notin T$.
3. Dimostra che $\operatorname{Cl}(B)$ è il quoziente di $\operatorname{Cl}(A)$ per il sottogruppo generato dalle classi dei $\mathfrak{p} \in T$.
4. Prendi dalla fonte: per ogni gruppo abeliano libero $F$ esiste un dominio di Dedekind $A$ con $\operatorname{Cl}(A) \cong F$ in cui ogni classe diversa da $0$ contiene un ideale massimale. Deduci che ogni gruppo abeliano è il gruppo delle classi di un dominio di Dedekind.
:::

## Approfondimento

1. «Un fibrato in rette non ha funzioni, ma ha quozienti.» Spiega questa frase con $\mathcal{O}(1)$ e con l'ideale $(2, 1 + \sqrt{-5})$.
2. I divisori di Weil sono facili da disegnare, e i divisori di Cartier sono facili da tirare indietro. Trova un esempio in cui il pullback di un divisore di Weil crea problemi. Usa il cono.
3. Il gruppo delle classi di un anello di interi e il gruppo delle classi di una curva hanno ora un'unica definizione. Quali fatti sul primo hanno un corrispondente per il secondo, e quali no?

Progetto: per i coni $uv = w^n$ con $n \leq 6$ trova generatori degli ideali di $mL$ per $0 \leq m < n$, e il rango delle loro fibre nel vertice. Indovina una regola e dimostrala con i monomi $s^at^b$. Poi fai lo stesso per il sottoanello di $k[s, t]$ generato dai monomi di grado divisibile per $3$.
