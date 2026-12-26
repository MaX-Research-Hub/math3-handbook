---
title: Generatori e relazioni
source: content/A9-lie-algebras/10-enveloping-pbw/07-pbw-relations.md
source_hash: "1b088571"
translator: agent
reviewed_by: ""
---

## Presentazioni

Una presentazione di un gruppo è un quoziente di un gruppo libero (@def:pres-presentation). Con le algebre di Lie libere possiamo fare lo stesso.

::: definition def:pbw-relations (Algebra di Lie data da generatori e relazioni)
Siano $X$ un insieme e $R$ un sottoinsieme di $\mathcal{L}(X)$. L'algebra di Lie con generatori $X$ e relazioni $R$ è
$$ \langle X \mid R \rangle = \mathcal{L}(X)/I , $$
dove $I$ è il più piccolo ideale di $\mathcal{L}(X)$ che contiene $R$. Scriviamo anche una relazione come equazione: $u = v$ sta per l'elemento $u - v$.
:::

::: lean def:pbw-relations
:::

Per la @prop:pbw-free-universal, un omomorfismo $\langle X \mid R \rangle \to M$ è la stessa cosa di un'applicazione $g \colon X \to M$ tale che gli elementi $g(x)$ soddisfino le relazioni in $M$. Ogni algebra di Lie ammette una presentazione: prendiamo una base $(x_i)$ come generatori e tutte le equazioni $[x_i, x_j] = \sum_l c_{ij}^l x_l$ come relazioni. Per $\mathfrak{sl}_2$ si ottiene quanto segue.

::: proposition prop:pbw-sl2-presentation (Una presentazione di $\mathfrak{sl}_2$) {lean="none: an isomorphism from a presented Lie algebra onto sl2; Mathlib does not have it"}
Su ogni campo $k$, l'algebra di Lie
$$ P = \langle e, h, f \mid [h, e] = 2e, \ [h, f] = -2f, \ [e, f] = h \rangle $$
è isomorfa a $\mathfrak{sl}_2(k)$.
:::

::: proof
Le matrici $e$, $h$, $f$ soddisfano le relazioni (@eq:lalg-sl2-table). Esiste quindi un omomorfismo $\pi \colon P \to \mathfrak{sl}_2(k)$ ed è suriettivo. Sia $W \subseteq P$ il sottospazio generato dalle classi di $e$, $h$, $f$. Per le relazioni, la parentesi di due qualsiasi delle tre classi appartiene a $W$. Dunque $W$ è una sottoalgebra che contiene i generatori, e $W = P$. Quindi $\dim P \le 3$ e $\pi$ è iniettivo.
:::

Un omomorfismo suriettivo su un'algebra nota dà una stima dal basso per un'algebra presentata, e il calcolo con le relazioni dà una stima dall'alto.

::: example ex:pbw-heisenberg (L'algebra di Heisenberg)
Sia $P = \langle p, q \mid [p, [p, q]] = 0, \ [q, [p, q]] = 0 \rangle$ e sia $z = [p, q]$. Allora $z$ commuta con entrambi i generatori. Per l'identità di Jacobi gli elementi che commutano con $z$ formano una sottoalgebra, quindi $z$ è centrale. Dunque $P$ è generata da $p$, $q$, $z$. L'algebra di Heisenberg (@def:lalg-heisenberg) soddisfa le relazioni e ha dimensione $3$. Quindi $P$ è l'algebra di Heisenberg. I due relatori $[p, [p, q]]$ e $[q, [p, q]]$ generano $\mathcal{L}_3(X)$, quindi eliminano quella parte e tutte le parti di grado superiore: $\dim P = 2 + 1$.
:::

## L'algebra inviluppante di una presentazione

L'enunciato successivo trasforma una domanda su un'algebra di Lie presentata in una domanda su un'algebra associativa. Usa l'inclusione $\mathcal{L}(X) \subseteq k\langle X \rangle$ del @thm:pbw-free-envelope.

::: proposition prop:pbw-relations-envelope (L'algebra inviluppante di una presentazione) {lean="none: needs the enveloping algebra of a quotient Lie algebra, which Mathlib does not describe"}
Sia $(R)$ l'ideale bilatero di $k\langle X \rangle$ generato da $R$. Allora $U(\langle X \mid R \rangle) \cong k\langle X \rangle/(R)$.
:::

::: proof
Siano $P = \langle X \mid R \rangle$ e $Q = k\langle X \rangle/(R)$. Le immagini di $X$ nell'algebra di Lie $Q$ soddisfano le relazioni. Esiste quindi un omomorfismo di algebre di Lie $P \to Q$, che si estende a $U(P) \to Q$. Nella direzione opposta, l'omomorfismo $k\langle X \rangle \to U(P)$ con $x \mapsto \iota(x)$ manda ogni elemento di $R$ in $0$, quindi induce $Q \to U(P)$. Entrambe le composizioni fissano i generatori, quindi sono identità.
:::

Per $\mathfrak{sl}_2$ otteniamo $U(\mathfrak{sl}_2) = k\langle e, h, f \rangle$ con le relazioni $he - eh = 2e$, $hf - fh = -2f$ ed $ef - fe = h$. Queste sono le regole @eq:pbw-sl2-rules. Per l'algebra di Heisenberg otteniamo l'algebra con due generatori $p$, $q$, in cui $pq - qp$ commuta con $p$ e $q$. In caratteristica $0$, se chiediamo inoltre che $pq - qp = 1$, otteniamo l'algebra di Weyl (@exr:pbw-weyl-quotient).

Ogni algebra di Lie semisemplice su $\mathbb{C}$ ammette una presentazione breve di questo tipo. Il Capitolo 9 scrive le relazioni di Serre, che usano solo gli elementi della matrice di Cartan. Lì si dimostra anche ciò che si può provare su di esse.

::: check chk:pbw-relations
1. Quale algebra di Lie è $\langle x, y \mid [x, y] = y \rangle$? Determinane la dimensione.
2. Dimostra che $\langle x, y \mid [x, y] = x, \ [x, y] = y \rangle$ è $0$.
3. Quale algebra è $U(\langle x, y \mid [x, y] = 0 \rangle)$?
:::
