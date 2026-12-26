---
title: Esercizi
source: content/A6-modules/07-injective-flat/exercises.md
source_hash: "d6349703"
translator: agent
reviewed_by: ""
---

::: exercise exr:injf-q-mod-z {level=1}
1. Dimostra direttamente che $\mathbb{Q}/\mathbb{Z}$ è divisibile: per $x = a/b$ e $n \geq 1$, trova $y$ tale che $ny = x$.
2. Trova tutte le soluzioni di $10y = 1/3$ in $\mathbb{Q}/\mathbb{Z}$.
3. Trova tutte le soluzioni di $10y = 1/3$ in $\mathbb{Z}(3^\infty)$, e confronta con l'@alg:injf-prufer.
:::

::: exercise exr:injf-z-not-divisible {level=1}
1. Sia $f: 2\mathbb{Z} \to \mathbb{Z}/2$ l'applicazione con $f(2) = 1$. Dimostra che $f$ non si estende a $\mathbb{Z}$.
2. Sia $n \geq 2$. Dimostra che $\mathbb{Z}/n \oplus \mathbb{Q}$ non è divisibile.
3. Trova $n \geq 1$ e $x \in \mathbb{Z}[1/2]$ tali che $ny = x$ non abbia soluzione in $\mathbb{Z}[1/2]$.
:::

::: exercise exr:injf-zp-tensor {level=1}
1. Trova $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/p^k$, e $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/q^k$ per un primo $q \neq p$.
2. Trova $\mathbb{Z}_{(3)} \otimes (\mathbb{Z}/12 \oplus \mathbb{Z})$.
3. Trova il nucleo di $\lambda: \mathbb{Z}/12 \oplus \mathbb{Z} \to (\mathbb{Z}/12 \oplus \mathbb{Z})_{(3)}$.
:::

::: exercise exr:injf-quotient-divisible {level=2}
1. Dimostra che un quoziente di un gruppo divisibile è divisibile, e che somme dirette e prodotti di gruppi divisibili sono divisibili.
2. Dimostra che $\mathbb{R}/\mathbb{Z}$ e il gruppo moltiplicativo $\mathbb{C}^\times$ sono divisibili.
3. Trova un gruppo divisibile che abbia un sottogruppo non divisibile.
:::

::: exercise exr:injf-prufer-index {level=2}
1. Dimostra che $\mathbb{Z}(p^\infty)$ non ha sottogruppi di indice finito diversi da $\mathbb{Z}(p^\infty)$.
2. Dimostra che $\mathbb{Z}(p^\infty)/H_k \cong \mathbb{Z}(p^\infty)$ per ogni $k$.
3. Dimostra che $\mathbb{Q}$ non ha sottogruppi di indice finito diversi da $\mathbb{Q}$, e scrivi un sottogruppo non nullo di indice infinito.
:::

::: exercise exr:injf-z6 {level=2}
1. Trova $(\mathbb{Z}/6)_{(2)}$, $(\mathbb{Z}/6)_{(3)}$ e $(\mathbb{Z}/6)_{(5)}$, e il nucleo di $\lambda$ in ogni caso.
2. Sia $S = \{1, 3, 9, 27, \dots\}$. Trova $S^{-1}(\mathbb{Z}/6)$ e il nucleo di $\lambda$.
3. Sia $S = \{1, 6, 36, \dots\}$. Dimostra che $S^{-1}(\mathbb{Z}/6) = 0$, e trova $S^{-1}(\mathbb{Z}/6 \oplus \mathbb{Z})$.
:::

::: exercise exr:injf-products {level=2}
Sia $R$ un anello.

1. Dimostra che un prodotto $\prod_i E_i$ di $R$-moduli iniettivi è iniettivo.
2. Dimostra che un addendo diretto di un $R$-modulo iniettivo è iniettivo.
3. Dimostra che $(\mathbb{Q}/\mathbb{Z})^{\mathbb{N}}$ è un $\mathbb{Z}$-modulo iniettivo, e che $\mathbb{Q} \oplus \mathbb{Z}$ non lo è.
:::

::: exercise exr:injf-z6-ring {level=2}
Sia $R = \mathbb{Z}/6$.

1. Elenca gli ideali di $R$, e dimostra che ogni ideale $I$ ha un ideale $J$ tale che $R = I \oplus J$.
2. Usa il @thm:injf-baer per mostrare che ogni $R$-modulo è iniettivo.
3. $\mathbb{Z}/2$ è un $\mathbb{Z}/6$-modulo iniettivo? È un $\mathbb{Z}$-modulo iniettivo?
:::

::: exercise exr:injf-local-groups {level=2}
Sia $p$ un primo.

1. Dimostra che $\mathbb{Q}_{(p)} = \mathbb{Q}$, nel senso che $\lambda: \mathbb{Q} \to \mathbb{Q}_{(p)}$ è biiettiva, e che $\mathbb{Z}(q^\infty)_{(p)} = 0$ per ogni primo $q \neq p$.
2. Dimostra che $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)$.
3. Usa la @prop:injf-localization-exact per mostrare che $\mathbb{Q}/(\mathbb{Z}_{(p)}) \cong \mathbb{Z}(p^\infty)$. Qui $\mathbb{Z}_{(p)}$ è un sottogruppo di $\mathbb{Q}$.
:::

::: exercise exr:injf-zp-not-projective {level=2}
1. Dimostra che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}_{(p)}, \mathbb{Z}) = 0$ e $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}[1/2], \mathbb{Z}) = 0$.
2. Dimostra che $\mathbb{Z}_{(p)}$ e $\mathbb{Z}[1/2]$ sono $\mathbb{Z}$-moduli piatti ma non proiettivi.
3. Dimostra che $\mathbb{Z}_{(p)}$ non è un $\mathbb{Z}$-modulo iniettivo.
:::

::: exercise exr:injf-compute {level=2 compute=true}
Usa `Divide` e `Localize` di `examples/A6/injflat`, oppure un programma tuo che segua l'@alg:injf-prufer e l'@alg:injf-localize.

1. Trova le localizzazioni di $\mathbb{Z}/360$ in ogni primo, e verifica che il prodotto dei loro ordini sia $360$.
2. Sia $A = \mathbb{Z}/12 \oplus \mathbb{Z}/360 \oplus \mathbb{Z}/2520$. Trova ogni $A_{(p)}$, e verifica che il prodotto dei loro ordini sia l'ordine di $A$.
3. Risolvi $12y = 1/8$ in $\mathbb{Z}(2^\infty)$ e $12y = 1/9$ in $\mathbb{Z}(3^\infty)$.
:::

::: exercise exr:injf-lean {level=2 lean=true}
In Mathlib, `n • r` è la somma di $n$ copie di $r$, e `nsmul_eq_mul` afferma che `n • r = n * r` in un anello. Dimostra che $\mathbb{Q}$ è divisibile: ogni equazione $ny = q$ con $n \neq 0$ ha una soluzione.

```lean
example : ∀ (q : ℚ) (n : ℕ), n ≠ 0 → ∃ r : ℚ, n • r = q := by
  sorry
```
:::

::: exercise exr:injf-reduced {level=3}
Sia $A$ un gruppo abeliano, e sia $dA$ il sottogruppo generato da tutti i sottogruppi divisibili di $A$.

1. Dimostra che $dA$ è divisibile. Quindi è il più grande sottogruppo divisibile di $A$.
2. Dimostra che $A = dA \oplus C$ per un sottogruppo $C$ il cui unico sottogruppo divisibile è $0$.
3. Trova $dA$ e $C$ per $A = \mathbb{Q} \oplus \mathbb{Z}/4$ e per $A = \mathbb{Z}(2^\infty) \oplus \mathbb{Z}$.
:::

::: exercise exr:injf-hom-local {level=3}
Sia $R$ un anello commutativo, $S$ un insieme moltiplicativo, e $M$ e $N$ due $R$-moduli.

1. Dimostra che $f/s \mapsto (m/t \mapsto f(m)/(st))$ è un'applicazione ben definita $\theta: S^{-1}\operatorname{Hom}_R(M, N) \to \operatorname{Hom}_{S^{-1}R}(S^{-1}M, S^{-1}N)$.
2. Dimostra che $\theta$ è un isomorfismo per $M = R^n$.
3. Per $R = \mathbb{Z}$, $S = \mathbb{Z} \setminus \{0\}$, $M = \mathbb{Q}$ e $N = \mathbb{Z}$, mostra che $\theta$ non è suriettiva.
:::

::: exercise exr:injf-flat-local {level=3}
Sia $N$ un gruppo abeliano.

1. Dimostra che $N$ è privo di torsione esattamente quando $N_{(p)}$ è privo di torsione per ogni primo $p$.
2. Deduci che $N$ è un $\mathbb{Z}$-modulo piatto esattamente quando ogni $N_{(p)}$ è un $\mathbb{Z}$-modulo piatto.
3. Dimostra che $(\mathbb{Q}/\mathbb{Z})_{(p)}$ non è piatto per ogni primo $p$. Trova un gruppo $N$ che non è piatto la cui localizzazione $N_{(p)}$ è piatta per tutti i primi $p$ tranne uno.
:::

::: exercise exr:injf-eckmannschopf1953 {level=4 source=eckmannschopf1953}
Un sottomodulo $M$ di $E$ è essenziale quando ogni sottomodulo non nullo di $E$ interseca $M$ in un elemento non nullo. Un modulo iniettivo $E$ che contiene $M$ come sottomodulo essenziale è un involucro iniettivo di $M$. Eckmann e Schopf hanno dimostrato che ogni modulo ne ha uno [@eckmannschopf1953].

1. Dimostra che $\mathbb{Q}$ è un involucro iniettivo di $\mathbb{Z}$, e che $\mathbb{Z}(p^\infty)$ è un involucro iniettivo di $\mathbb{Z}/p^n$, con $1 \mapsto 1/p^n$.
2. Trova un involucro iniettivo di $\mathbb{Z}/6$, e dimostra che $\mathbb{Q}/\mathbb{Z}$, con $1 \mapsto 1/6$, non lo è.
3. Sia $M \subseteq E$ con $E$ iniettivo. Usa il lemma di Zorn per mostrare che $E$ contiene un involucro iniettivo di $M$. Suggerimento: prendi $K \supseteq M$ in $E$ massimale con $M$ essenziale in $K$, e dimostra che $K$ è un addendo diretto di $E$.
:::

::: exercise exr:injf-baer1940 {level=4 source=baer1940}
Baer ha dimostrato che i gruppi abeliani che sono addendi diretti di ogni gruppo che li contiene sono i gruppi divisibili [@baer1940]. Questo esercizio determina la struttura di questi gruppi. Sia $D$ divisibile, e sia $T$ il suo sottogruppo di torsione.

1. Dimostra che $T$ è divisibile, e che $D = T \oplus V$ con $V$ uno spazio vettoriale su $\mathbb{Q}$.
2. Dimostra che $T = \bigoplus_p T_p$, dove $T_p$ è il sottogruppo degli elementi il cui ordine è una potenza di $p$, e che ogni $T_p$ è divisibile.
3. Sia $T_p[p] = \{x \in T_p : px = 0\}$, uno spazio vettoriale su $\mathbb{Z}/p$ con una base $B$. Dimostra che $T_p \cong \bigoplus_{B} \mathbb{Z}(p^\infty)$.
4. Deduci che $D$ è una somma di copie di $\mathbb{Q}$ e di gruppi di Prüfer, e che il numero di copie di ciascuno è determinato da $D$.
:::

::: exercise exr:injf-lambek1964 {level=4 source=lambek1964}
1. Sia $R$ commutativo e $N$ un $R$-modulo. Dimostra che $N$ è piatto esattamente quando $\operatorname{Hom}_R(N, E)$ è iniettivo per ogni $R$-modulo iniettivo $E$.
2. Sia $R$ un anello qualsiasi e $N$ un $R$-modulo sinistro. Dimostra che $N$ è piatto esattamente quando $N^+$ è un $R$-modulo destro iniettivo. Questo è il teorema di Lambek [@lambek1964].
3. Per $R = \mathbb{Z}/4$, mostra che $(\mathbb{Z}/2)^+ \cong \mathbb{Z}/2$ non è iniettivo, e confronta con il @chk:injf-flat.
:::
