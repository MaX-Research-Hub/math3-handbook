---
title: Gruppi quoziente
source: content/A3-groups/03-homomorphisms-quotients/04-hom-quotients.md
source_hash: "f0381b99"
translator: agent
reviewed_by: ""
---

Scrivi la tabella di $S_3$ con le righe e le colonne ordinate per le classi laterali di $A_3$, e colora ogni casella secondo la sua classe laterale. La tabella si divide in quattro blocchi di un solo colore ciascuno (@fig:hom-coset-blocks). Quindi la classe laterale di un prodotto dipende solo dalle classi laterali dei fattori, e i blocchi si moltiplicano come la tabella di un gruppo con due elementi. Se invece ordini per le classi laterali di $\langle (1\ 2) \rangle$, i blocchi contengono colori misti. La differenza è la normalità.

::: figure fig:hom-coset-blocks {fig=a3-hom-coset-blocks width=0.95}
La tabella di $S_3$, con ogni casella colorata secondo la sua classe laterale. A sinistra: ordinata secondo le classi laterali del sottogruppo normale $A_3$, la tabella si divide in blocchi $3 \times 3$ di un unico colore. A destra: ordinata secondo le classi laterali sinistre di $\langle (1\ 2) \rangle$, che non è normale, diversi blocchi $2 \times 2$ contengono due o tre colori.
:::

## Moltiplicazione delle classi laterali

Vogliamo moltiplicare due classi laterali secondo la regola $(aN)(bN) = abN$. Questa è una regola sull'insieme quoziente $G/N$ della relazione di equivalenza della @prop:cos-cosets-partition. Per la @prop:well-defined-quotient-map è una funzione esattamente quando non dipende dalla scelta dei rappresentanti $a$ e $b$.

::: proposition prop:hom-quotient-group (Il gruppo quoziente)
Sia $N$ un sottogruppo di $G$ e sia $G/N$ l'insieme delle sue classi laterali sinistre.

1. La regola $(aN)(bN) = abN$ è ben definita esattamente quando $N$ è normale.
2. Se $N$ è normale, $G/N$ è un gruppo rispetto a questa regola, con elemento neutro $N = eN$ e con $(aN)^{-1} = a^{-1}N$. Se $G$ è finito, $|G/N| = [G : N] = |G|/|N|$.
:::

::: proof
1. Sia $N$ normale e siano $a' = an$ e $b' = bm$ altri rappresentanti, con $n$ e $m$ in $N$. Allora
$$ a'b' = anbm = ab\,(b^{-1}nb)\,m . $$
L'elemento $b^{-1}nb$ appartiene a $N$ per la normalità, quindi $a'b' \in abN$ e $a'b'N = abN$. Viceversa, supponiamo che la regola sia ben definita. Prendiamo $g$ in $G$ e $n$ in $N$. Le classi laterali $nN$ ed $eN$ sono uguali, quindi $(nN)(g^{-1}N) = (eN)(g^{-1}N)$, cioè $ng^{-1}N = g^{-1}N$. Quindi $g n g^{-1} \in N$, per il punto 3 della @prop:cos-cosets-partition, e $N$ è normale per la @prop:hom-normal-test.
2. Gli assiomi derivano da quelli di $G$: $(aN)\big((bN)(cN)\big) = a(bc)N = (ab)cN = \big((aN)(bN)\big)(cN)$, $(eN)(aN) = aN = (aN)(eN)$, e $(aN)(a^{-1}N) = eN = (a^{-1}N)(aN)$. L'ordine è il numero delle classi laterali, e il teorema di Lagrange (@thm:cos-lagrange) dà $|G|/|N|$.
:::

::: definition def:hom-quotient-group (Gruppo quoziente)
Sia $N$ un sottogruppo normale di $G$. Il gruppo $G/N$ della @prop:hom-quotient-group è il **gruppo quoziente** di $G$ per $N$, si legge «$G$ modulo $N$». L'applicazione $\pi : G \to G/N$, $\pi(a) = aN$, è l'applicazione quoziente.
:::

L'applicazione quoziente è un omomorfismo, poiché $\pi(ab) = abN = (aN)(bN)$. È suriettiva e il suo nucleo è l'insieme degli $a$ con $aN = N$, che è $N$. Con la @prop:hom-kernel-normal questo fornisce una seconda descrizione dei sottogruppi normali: sono esattamente i nuclei degli omomorfismi.

In un gruppo scritto con $+$ le classi laterali sono $a + N$, e la regola si scrive $(a + N) + (b + N) = (a + b) + N$. Ogni sottogruppo di un gruppo abeliano è normale, quindi ogni sottogruppo determina un quoziente.

## Esempi

::: example ex:hom-quotients (Gruppi quoziente)
1. Il quoziente $\mathbb{Z}/n\mathbb{Z}$ di $\mathbb{Z}$ per $n\mathbb{Z}$ ha come classi laterali gli elementi $a + n\mathbb{Z}$, le classi di resto di F1, con la somma $(a + n\mathbb{Z}) + (b + n\mathbb{Z}) = (a + b) + n\mathbb{Z}$ dell'@ex:rel-addition-mod-n. È per questo che scriviamo $\mathbb{Z}/n$ per gli interi modulo $n$.
2. Le rotazioni $R = \langle r \rangle$ formano un sottogruppo normale di $D_n$ con due classi laterali, le rotazioni e le riflessioni. In $D_n/R$ la classe laterale delle riflessioni moltiplicata per sé stessa dà $R$: due riflessioni producono una rotazione. Quindi $D_n/R$ è un gruppo di ordine 2.
3. In $D_4$ il centro $Z = \{e, r^2\}$ ha le quattro classi laterali $Z$, $rZ$, $sZ$ e $rsZ$. Ognuna elevata al quadrato dà $Z$, poiché $r^2$, $s^2$ e $(rs)^2$ appartengono a $Z$. Quindi $D_4/Z$ è un gruppo di ordine 4 in cui ogni elemento è il proprio inverso, il gruppo di Klein a quattro elementi. La @fig:hom-opening mostra la sua tabella come blocchi della tabella di $D_4$.
4. Il quoziente $\mathbb{R}/\mathbb{Z}$ ha come classi laterali gli elementi $x + \mathbb{Z}$, una per ogni $x$ in $[0, 1)$. Si sommano i due numeri e si scarta la parte intera: $(0.7 + \mathbb{Z}) + (0.6 + \mathbb{Z}) = 0.3 + \mathbb{Z}$. La @fig:hom-circle-quotient avvolge la retta su una circonferenza di lunghezza 1, in modo che ogni classe laterale diventi un punto.
5. Il quoziente $\mathbb{Z}/12$ modulo $\{0, 4, 8\}$ ha le quattro classi laterali della @fig:hom-fibres, e la classe laterale di 1 lo genera. Quindi è un gruppo ciclico di ordine 4.
:::

::: figure fig:hom-circle-quotient {fig=a3-hom-circle-quotient width=0.7}
La retta reale avvolta su una circonferenza di lunghezza 1. I punti $0.25$, $1.25$ e $2.25$ di una stessa classe laterale di $\mathbb{Z}$ vanno in un punto della circonferenza, e allo stesso modo i punti $0.6$, $1.6$ e $2.6$ di un'altra classe laterale. La circonferenza è $\mathbb{R}/\mathbb{Z}$.
:::

::: pitfall pit:hom-quotient-not-subgroup (Un quoziente non è un sottogruppo)
Gli elementi di $G/N$ sono sottoinsiemi di $G$, non elementi di $G$. Quindi $G/N$ non è un sottogruppo di $G$. Un quoziente può inoltre avere proprietà che $G$ non ha. $S_3/A_3$ è abeliano e $S_3$ non lo è. Il quoziente $\mathbb{Z}/n$ è finito e ogni suo elemento ha ordine finito, mentre $\mathbb{Z}$ non ha elementi di ordine finito diversi da $0$.
:::

## La tabella di un quoziente

Un programma costruisce la tabella di $G/N$ a partire dalla tabella di $G$. Elenca le classi laterali di $N$, le numera e moltiplica i primi elementi.

::: algorithm alg:hom-quotient-table (Tabella di un quoziente)
Ingressi: la tabella di un gruppo finito $G$ e un sottogruppo normale $N$. Output: le classi laterali di $N$ e la tabella di $G/N$.

1. Elenca le classi laterali sinistre $C_0 = N, C_1, \dots, C_{m-1}$ e registra il numero $\mathrm{class}(x)$ della classe laterale di ogni elemento $x$.
2. Per ogni coppia $i$, $j$, sia $a$ il primo elemento di $C_i$ e $b$ il primo elemento di $C_j$.
3. | Scrivi nella casella $(i, j)$ della tabella $\mathrm{class}(ab)$.
:::

```go file=examples/A3/quotient/quotient.go region=quotient
q = make([][]int, len(cosets))
for i, c := range cosets {
    q[i] = make([]int, len(cosets))
    for j, d := range cosets {
        q[i][j] = class[t[c[0]][d[0]]] // (aN)(bN) = abN
    }
}
```

Per la @prop:hom-quotient-group i primi elementi danno la stessa risposta di qualsiasi altro, perché $N$ è normale. La funzione `WellDefined` del pacchetto lo verifica per ogni scelta, ed è in accordo con il criterio di normalità su tutti i sottogruppi di $S_3$, $D_4$, $A_4$ e $S_4$. Su $D_4$ e il suo centro il programma restituisce la tabella del gruppo di Klein a quattro elementi, come nella @fig:hom-opening.

::: check chk:hom-quotients
1. Scrivi la tabella di $\mathbb{Z}/12$ modulo $\{0, 4, 8\}$.
2. Qual è l'ordine di $0.75 + \mathbb{Z}$ in $\mathbb{R}/\mathbb{Z}$? Esiste un elemento di ordine infinito?
3. In $Q_8/\{1, -1\}$, calcola $(i\{1, -1\})(j\{1, -1\})$ e il quadrato di ogni classe laterale.
:::
