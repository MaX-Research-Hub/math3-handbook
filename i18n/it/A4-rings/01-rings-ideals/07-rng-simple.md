---
title: Ideali e campi
source: content/A4-rings/01-rings-ideals/07-rng-simple.md
source_hash: "be8caba0"
translator: agent
reviewed_by: ""
---

Un campo ha il minor numero di ideali che un anello possa avere. Questa breve osservazione è il primo legame tra gli ideali di un anello e la sua aritmetica, e i capitoli successivi si basano su di esso.

## I campi hanno due ideali

::: theorem thm:rng-field-ideals (I campi tramite i loro ideali)
Sia $R$ un anello commutativo con $1 \neq 0$. Allora $R$ è un campo esattamente quando i suoi unici ideali sono $0$ e $R$.
:::

::: proof
Sia $R$ un campo e sia $I$ un ideale non nullo. Allora $I$ contiene qualche elemento $a \neq 0$, che è un elemento invertibile, quindi $I = R$ per la @prop:rng-ideal-test.

Viceversa, supponiamo che $0$ e $R$ siano gli unici ideali e sia $a \neq 0$. L'ideale principale $(a)$ contiene $a$, quindi non è $0$, e dunque $(a) = R$. Quindi $1 \in (a)$, cioè $1 = ba$ per un certo $b$. Poiché $R$ è commutativo, $a$ è un elemento invertibile. Quindi ogni elemento non nullo è invertibile e $R$ è un campo.
:::

::: lean thm:rng-field-ideals
:::

Per $\mathbb{Z}/n$ con $n \geq 2$ il teorema è coerente con la @sec:rng-ideals. Gli ideali di $\mathbb{Z}/n$ corrispondono ai divisori di $n$, quindi ce ne sono esattamente due quando $n$ è primo. Quindi $\mathbb{Z}/n$ è un campo esattamente quando $n$ è primo, il che è anche ciò che afferma la @prop:rng-zn-unit-or-zero-divisor.

La stessa dimostrazione funziona per un anello a divisione $D$ non commutativo: un ideale sinistro, un ideale destro o un ideale bilatero non nullo contiene un elemento invertibile, quindi coincide con $D$. La direzione inversa della dimostrazione richiede la commutatività, come mostra la sezione sugli anelli di matrici qui sotto.

## Omomorfismi da un campo

::: proposition prop:rng-hom-from-field (Omomorfismi da un campo)
Sia $F$ un campo e sia $S$ un anello con $1 \neq 0$. Ogni omomorfismo di anelli $\varphi : F \to S$ è iniettivo.
:::

::: proof
Per il @thm:rng-kernel-ideal il nucleo di $\varphi$ è un ideale di $F$, quindi è $0$ o $F$ per il @thm:rng-field-ideals. Non è $F$, poiché $\varphi(1) = 1 \neq 0$ in $S$. Quindi il nucleo è $0$ e $\varphi$ è iniettivo per la @prop:hom-injective-kernel.
:::

::: lean prop:rng-hom-from-field
:::

Quindi un omomorfismo da un campo ha per immagine una copia del campo. Per esempio, l'immagine di un omomorfismo di anelli $\mathbb{Q} \to S$ è una copia di $\mathbb{Q}$. Ne segue che non esiste un omomorfismo di anelli da $\mathbb{Q}$ a $\mathbb{Z}/n$ per $n \geq 2$: l'immagine avrebbe infiniti elementi. Anche una dimostrazione diretta è breve: $n \cdot 1 = 0$ in $\mathbb{Z}/n$, ma $n \cdot 1$ è un elemento invertibile di $\mathbb{Q}$, e un omomorfismo manda elementi invertibili in elementi invertibili, mentre $0$ non è invertibile. La proposizione è il motivo per cui la teoria dei campi in A5 parla di estensioni $F \subseteq K$ e non di applicazioni $F \to K$.

## Gli anelli di matrici hanno due ideali bilateri

L'anello $M_n(F)$ non è un campo per $n \geq 2$, poiché possiede divisori dello zero. Non ha però ideali bilateri diversi da quelli ovvi.

::: proposition prop:rng-matrix-ideals (Ideali di un anello di matrici)
Sia $F$ un campo e sia $n \geq 1$. Gli unici ideali bilateri di $M_n(F)$ sono $0$ e $M_n(F)$.
:::

L'idea della dimostrazione è spostare un elemento non nullo con le matrici $E_{ij}$ dell'@eq:rng-matrix-units. La diamo per $n = 2$, e l'@exr:rng-matrix-ideals chiede il caso generale.

::: proof
Poniamo $n = 2$. Sia $I$ un ideale non nullo di $M_2(F)$ e sia $A \in I$ con un elemento non nullo $A_{kl} = c$. Per l'@eq:rng-matrix-units, $E_{ik} A E_{lj} = A_{kl} E_{ij} = cE_{ij}$ per ogni $i$ e $j$. Questo prodotto appartiene a $I$, poiché $I$ è chiuso per moltiplicazione a entrambi i lati. Moltiplichiamo per la matrice scalare $c^{-1}I_2$, che appartiene a $M_2(F)$, per ottenere $E_{ij} \in I$. Allora $I_2 = E_{11} + E_{22} \in I$, quindi $I = M_2(F)$ per la @prop:rng-ideal-test.
:::

::: lean prop:rng-matrix-ideals
:::

La dimostrazione usa entrambi i fattori: il fattore sinistro $E_{ik}$ sposta la riga $k$ nella riga $i$, e il fattore destro $E_{lj}$ sposta la colonna $l$ nella colonna $j$. Un ideale sinistro può usare solo il fattore sinistro, e infatti $M_2(F)$ ha l'ideale sinistro $L$ della @sec:rng-ideals, le cui matrici hanno seconda colonna $0$. Perciò il @thm:rng-field-ideals non vale per anelli non commutativi: $M_2(F)$ ha solo due ideali bilateri, ma non è un anello a divisione. Un anello con esattamente due ideali bilateri si dice semplice.

::: example ex:rng-ideals-compared (Tre anelli e i loro ideali)
Gli anelli $\mathbb{Z}$, $\mathbb{Z}/12$ e $\mathbb{Q}$ illustrano la gamma di situazioni del capitolo. L'anello $\mathbb{Z}$ ha infiniti ideali $n\mathbb{Z}$, uno per ogni $n \geq 0$, e solo due elementi invertibili. L'anello $\mathbb{Z}/12$ ha sei ideali, uno per ogni divisore di $12$, quattro elementi invertibili e sette divisori dello zero. Il campo $\mathbb{Q}$ ha due ideali e tutti i suoi elementi non nulli sono invertibili. Meno ideali corrispondono a più elementi invertibili.
:::

::: check chk:rng-simple
1. Quali tra gli anelli $\mathbb{Z}/7$, $\mathbb{Z}/8$, $\mathbb{Z}[i]$ e $\mathbb{R}$ hanno esattamente due ideali?
2. Esiste un omomorfismo di anelli $\mathbb{R} \to \mathbb{Z}$? Esiste un omomorfismo $\mathbb{Z}/5 \to \mathbb{Z}/10$?
3. In $M_2(\mathbb{R})$, dimostra che l'ideale bilatero generato da $E_{11}$, cioè l'insieme di tutte le somme finite $\sum A_i E_{11} B_i$, contiene $I_2$.
:::
