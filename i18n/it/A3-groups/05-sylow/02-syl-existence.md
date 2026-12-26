---
title: Esistenza
source: content/A3-groups/05-sylow/02-syl-existence.md
source_hash: "c8a84f32"
translator: agent
reviewed_by: ""
---

Per trovare un sottogruppo di ordine $p^k$, facciamo agire $G$ sui sottoinsiemi di $G$ con $p^k$ elementi, per moltiplicazione a sinistra. Un sottogruppo $H$ di ordine $p^k$ è uno di questi sottoinsiemi, e il suo stabilizzatore è $H$ stesso. La dimostrazione procede al contrario: troviamo un sottoinsieme il cui stabilizzatore ha ordine $p^k$. Il conteggio richiede un fatto sui coefficienti binomiali modulo $p$.

## Un coefficiente binomiale modulo p

Prendiamo $p = 3$ e guardiamo il triangolo di Pascal modulo 3 (@fig:syl-pascal-mod-p). Molti elementi sono multipli di 3. Ma nella riga $n = 3^k m$, con $3 \nmid m$, l'elemento $\binom{n}{3^k}$ non è mai un multiplo di 3. Per esempio, $\binom{6}{3} = 20 \equiv 2$, $\binom{12}{3} = 220 \equiv 1$, $\binom{15}{3} = 455 \equiv 2$ e $\binom{18}{9} = 48620 \equiv 2 \pmod 3$. Ogni volta il resto è il resto di $m$.

::: figure fig:syl-pascal-mod-p {fig=a3-syl-pascal-mod-p width=0.75}
Righe da 0 a 26 del triangolo di Pascal, ogni elemento colorato secondo il suo resto modulo 3: bianco per 0, chiaro per 1 e scuro per 2. Nella riga $n = 3^k m$, con $3 \nmid m$, l'elemento $\binom{n}{3^k}$ è cerchiato. È congruo a $m$ modulo 3, quindi non è mai bianco.
:::

Per la dimostrazione usiamo polinomi in $x$ a coefficienti interi. Scriviamo $f \equiv g \pmod p$ quando ogni coefficiente di $f - g$ è un multiplo di $p$. Se $f \equiv g$, allora $fh \equiv gh$ per ogni polinomio $h$ di questo tipo, poiché ogni coefficiente di $(f - g)h$ è una somma di prodotti con un fattore che viene da $f - g$. Quindi le congruenze tra polinomi si possono moltiplicare, come le congruenze tra interi.

::: lemma lem:syl-binomial-mod-p (Un coefficiente binomiale modulo p)
Sia $p$ un primo, e siano $k \geq 0$ e $m \geq 1$. Allora
$$ \binom{p^k m}{p^k} \equiv m \pmod p . $$ {#eq:syl-binomial}
:::

::: proof
Per prima cosa, $p$ divide $\binom{p}{i}$ per $0 < i < p$. Infatti, $\binom{p}{i} \, i! \, (p - i)! = p!$, e $p$ divide il membro di destra. I fattori di $i!$ e $(p - i)!$ sono minori di $p$, quindi per il lemma di Euclide (@thm:euclid-lemma) $p$ non divide $i! \, (p - i)!$. Quindi $p$ divide $\binom{p}{i}$. Per il teorema binomiale (@thm:binomial-theorem) si ottiene
$$ (1 + x)^p \equiv 1 + x^p \pmod p . $$
Lo stesso ragionamento con $x^{p^{j}}$ al posto di $x$ dà $(1 + x^{p^j})^p \equiv 1 + x^{p^{j+1}}$. Per induzione su $j$ si ottiene $(1 + x)^{p^j} \equiv 1 + x^{p^j}$ per ogni $j$: eleviamo alla $p$ la congruenza per $j$ e usiamo quella precedente. Ora eleviamo la congruenza per $j = k$ alla potenza $m$:
$$ (1 + x)^{p^k m} \equiv (1 + x^{p^k})^m \pmod p . $$
Confrontiamo i coefficienti di $x^{p^k}$. A sinistra è $\binom{p^k m}{p^k}$. A destra, $x^{p^k}$ compare solo nel termine $m \, x^{p^k}$, quindi il coefficiente è $m$.
:::

Quando $p \nmid m$, il lemma dice che $p$ non divide $\binom{p^k m}{p^k}$. Questo è l'unico fatto sui numeri di cui la dimostrazione di esistenza ha bisogno.

## Il primo teorema

::: theorem thm:syl-first (Il primo teorema di Sylow)
Sia $G$ un gruppo finito e $p$ un primo, con $|G| = p^k m$ e $p \nmid m$. Allora $G$ ha un sottogruppo di ordine $p^k$.
:::

::: proof
Sia $X$ l'insieme dei sottoinsiemi di $G$ con $p^k$ elementi. Per $g \in G$ e $A \in X$, l'insieme $gA = \{ga : a \in A\}$ ha $p^k$ elementi, poiché l'applicazione $a \mapsto ga$ è iniettiva. La regola $g \cdot A = gA$ è un'azione di $G$ su $X$: $eA = A$ e $g(hA) = (gh)A$.

Per il @lem:syl-binomial-mod-p, $|X| = \binom{p^k m}{p^k} \equiv m \not\equiv 0 \pmod p$. Le orbite formano una partizione di $X$, quindi le loro cardinalità sommate danno $|X|$. Quindi qualche orbita ha cardinalità non multipla di $p$. Scegliamo $A$ in un'orbita così e poniamo $H = G_A = \{g \in G : gA = A\}$, il suo stabilizzatore. È un sottogruppo (@prop:act-stabilizer-subgroup).

Per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer), $|G| = |G \cdot A| \cdot |H|$. Qui $p^k$ divide $|G|$ e $p$ non divide $|G \cdot A|$, quindi per il lemma di Euclide $p^k$ divide $|H|$. In particolare $|H| \geq p^k$.

D'altra parte, scegliamo $a \in A$. Per $h \in H$ si ha $ha \in hA = A$, e l'applicazione $h \mapsto ha$ è iniettiva. Quindi $|H| \leq |A| = p^k$. Quindi $|H| = p^k$.
:::

::: example ex:syl-first-s3 (La dimostrazione per S3 e p = 2)
Sia $G = S_3$ e $p = 2$, quindi $p^k = 2$ e $m = 3$. L'insieme $X$ dei sottoinsiemi con 2 elementi di $S_3$ ha $\binom{6}{2} = 15$ elementi, e $15 \equiv 1 \equiv 3 \pmod 2$. Prendi $A = \{e, (1\ 2)\}$. Il suo stabilizzatore contiene $(1\ 2)$, poiché $(1\ 2)A = A$, quindi è $\{e, (1\ 2)\}$ e l'orbita di $A$ ha $6/2 = 3$ elementi: le tre classi laterali sinistre di $\{e, (1\ 2)\}$. Questa orbita ha cardinalità dispari, come richiede la dimostrazione. Allo stesso modo $\{e, (1\ 3)\}$ e $\{e, (2\ 3)\}$ danno altre due orbite di cardinalità 3. L'insieme $\{e, r\}$ appartiene a un'orbita di cardinalità 6, poiché solo $e$ lo fissa. Quindi $15 = 3 + 3 + 3 + 6$, e tre delle quattro orbite hanno cardinalità dispari.
:::

Lo stabilizzatore $H$ di un insieme $A$ nella dimostrazione soddisfa $HA = A$, quindi $A$ è unione di classi laterali destre $Ha$. Quando $|H| = |A|$, l'insieme $A$ è una singola classe laterale destra $Ha$, e allora $gA = (gHg^{-1})(ga)$ è una classe laterale destra del coniugato $gHg^{-1}$. Quindi un'orbita di cardinalità non divisibile per $p$ è composta da classi laterali destre di $p$-sottogruppi di Sylow, come nell'esempio. La dimostrazione è di [Helmut Wielandt]{.idx} [@wielandt1959]. Lo stesso ragionamento con sottoinsiemi di cardinalità $p^j$, per ogni $p^j$ che divide $|G|$, dà un sottogruppo di ordine $p^j$, come mostra l'@exr:syl-wielandt-general.

Il primo teorema contiene il teorema di Cauchy. Se $P$ è un $p$-sottogruppo di Sylow con $k \geq 1$, scegli $x \neq e$ in $P$. Il suo ordine è $p^j$ con $j \geq 1$, quindi $x^{p^{j-1}}$ ha ordine $p$.

::: check chk:syl-existence
1. Calcola $\binom{20}{4}$ modulo 2 e $\binom{10}{5}$ modulo 5 con il @lem:syl-binomial-mod-p.
2. Nella prova per $G = S_3$ e $p = 3$, quanti sottoinsiemi ha $X$ e qual è lo stabilizzatore di $A_3$?
3. Perché lo stabilizzatore di $A$ è un sottogruppo, e non solo un sottoinsieme?
:::
