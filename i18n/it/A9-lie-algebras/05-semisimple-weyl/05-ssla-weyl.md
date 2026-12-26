---
title: Il teorema di Weyl
source: content/A9-lie-algebras/05-semisimple-weyl/05-ssla-weyl.md
source_hash: "cf7e0cba"
translator: agent
reviewed_by: ""
---

Vogliamo un complemento per ogni sottomodulo. L'elemento di Casimir ne fornisce uno quando il quoziente è un modulo banale di dimensione $1$. Un modulo di applicazioni lineari riduce poi il caso generale a questo.

## Sottomoduli di codimensione $1$

Un'algebra semisemplice agisce come $0$ su ogni modulo di dimensione $1$. Infatti $L = [L, L]$ (@cor:kill-ideals), e le parentesi agiscono come $0$, poiché $\mathfrak{gl}_1$ è abeliana. Quindi per un sottomodulo $W$ di codimensione $1$ il quoziente $V/W$ è sempre banale, cioè $LV \subseteq W$.

::: lemma lem:ssla-codim-one (Sottomoduli di codimensione uno) {lean="none: a step in the proof of Weyl's theorem that uses the Casimir element; Mathlib has neither"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$. Sia $V$ un $L$-modulo di dimensione finita e sia $W$ un sottomodulo con $\dim V/W = 1$. Allora esiste un sottomodulo banale $X$ di dimensione $1$ tale che $V = W \oplus X$.
:::

::: proof
Come abbiamo visto, $LV \subseteq W$. Procediamo per induzione su $\dim W$, per tutte le algebre semisemplice insieme. Se $W = 0$, allora $LV = 0$ e prendiamo $X = V$.

*Caso 1: $W$ non è irriducibile.* Sia $U$ un sottomodulo di $W$ con $0 \neq U \neq W$. Allora $W/U$ ha codimensione $1$ in $V/U$, e $\dim W/U < \dim W$. Per induzione esiste un sottomodulo $\tilde X/U$ di $V/U$ di dimensione $1$ tale che
$$ V/U = W/U \oplus \tilde X/U . $$
Ora $U$ ha codimensione $1$ in $\tilde X$, e $\dim U < \dim W$. Per induzione ancora, $\tilde X = U \oplus X$ con un sottomodulo banale $X$ di dimensione $1$. La somma di $W/U$ e $\tilde X/U$ è diretta, quindi $W \cap \tilde X = U$. Dunque $W \cap X \subseteq U \cap X = 0$. Poiché $\dim W + \dim X = \dim V$, otteniamo $V = W \oplus X$.

*Caso 2: $W$ è irriducibile e $L$ agisce come $0$ su $W$.* Per $x, y \in L$ si ha $xyV \subseteq xW = 0$. Quindi $[x, y]V = 0$, e $LV = 0$, poiché $L = [L, L]$. Ogni complemento dello spazio $W$ in $V$ è un sottomodulo banale.

*Caso 3: $W$ è irriducibile e $L$ non agisce come $0$ su $W$.* Sia $K$ il nucleo dell'azione su $V$. È un ideale e $K \neq L$, quindi $L' = L/K$ è semisemplice (@cor:kill-ideals, punto 3). Ha gli stessi sottomoduli in $V$, quindi possiamo supporre che $V$ sia fedele. Il modulo $W$ può non essere fedele, ma questo non conta. Sia $c = c_V$, che esiste per la @prop:ssla-trace-nondegenerate.

Poiché $LV \subseteq W$ e $c$ è una somma di prodotti $x_iy_i$, anche $cV \subseteq W$. Su $W$, $c$ è un numero $\lambda$: commuta con $L$, e $W$ è irriducibile. Su $V/W$, $c$ è $0$. Quindi la traccia di $c$ su $V$ è $\lambda \dim W + 0$. Per la @prop:ssla-casimir-scalar essa è $\dim L \neq 0$, quindi $\lambda \neq 0$.

Sia $X = \ker c$. È un sottomodulo, e $W \cap X = 0$ perché $\lambda \neq 0$. L'immagine di $c$ sta in $W$, e contiene $cW = W$. Quindi $\dim X = \dim V - \dim W = 1$ e $V = W \oplus X$. Il modulo $X$ ha dimensione $1$, quindi è banale.
:::

Solo il caso 3 usa l'elemento di Casimir. Ha il numero $\lambda \neq 0$ su $W$ e $0$ sul quoziente, quindi il suo nucleo è la retta che cerchiamo (@fig:ssla-codim-one).

::: figure fig:ssla-codim-one {fig=a9-ssla-codim-one width=0.75}
Un modulo $V$ con un sottomodulo irriducibile $W$ di codimensione $1$, disegnato come un piano. L'operatore $c$ moltiplica $W$ per $\lambda \neq 0$ e manda ogni vettore $v$ di $V$ in $W$. Il suo nucleo $X$ è la retta invariante fuori da $W$.
:::

## Il caso generale

Per $L$-moduli $V$ e $W$, $L$ agisce sullo spazio $\operatorname{Hom}(V, W)$ delle applicazioni lineari mediante
$$ (x\varphi)(v) = x\varphi(v) - \varphi(xv) . $$ {#eq:ssla-hom-action}
Come operatori, $x\varphi = x_W\varphi - \varphi x_V$. Questo è un modulo, poiché
$$ x(y\varphi) = x_Wy_W\varphi - x_W\varphi y_V - y_W\varphi x_V + \varphi y_Vx_V . $$
I due termini centrali, insieme, non cambiano quando si scambiano $x$ e $y$. Quindi $x(y\varphi) - y(x\varphi) = [x, y]_W\varphi - \varphi[x, y]_V = [x, y]\varphi$.

Per l'@eq:ssla-hom-action, $x\varphi = 0$ per ogni $x \in L$ esattamente quando $\varphi$ è un omomorfismo di $L$-moduli. La dimostrazione trova un tale $\varphi$ con il lemma, nello spazio a sinistra della @fig:ssla-hom-trick.

::: theorem thm:ssla-weyl (Teorema di Weyl) {lean="none: Mathlib has no Weyl theorem on complete reducibility in v4.36.0"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $V$ un $L$-modulo di dimensione finita. Allora ogni sottomodulo $W$ di $V$ ha un complemento. Quindi $V$ è una somma diretta di sottomoduli irriducibili.
:::

Questo teorema è il **teorema di Weyl sulla completa riducibilità**.

::: proof
Se $W = 0$, il complemento è $V$. Sia $W \neq 0$. In $\operatorname{Hom}(V, W)$ prendiamo i sottospazi
$$ \mathcal{V} = \{\varphi \mid \varphi|_W = a \operatorname{id}_W \text{ per un certo } a \in \mathbb{C}\}, \qquad \mathcal{W} = \{\varphi \mid \varphi|_W = 0\} . $$ {#eq:ssla-hom-spaces}
Sia $\varphi \in \mathcal{V}$ con $\varphi|_W = a \operatorname{id}_W$. Per $x \in L$ e $w \in W$, $(x\varphi)(w) = x(aw) - a(xw) = 0$. Quindi $x\varphi \in \mathcal{W}$. Ciò mostra che $\mathcal{V}$ e $\mathcal{W}$ sono sottomoduli e che $L\mathcal{V} \subseteq \mathcal{W}$. L'applicazione $\varphi \mapsto a$ da $\mathcal{V}$ a $\mathbb{C}$ ha nucleo $\mathcal{W}$. È suriettiva, poiché $\operatorname{id}_W$ si estende a un'applicazione lineare $V \to W$. Quindi $\dim \mathcal{V}/\mathcal{W} = 1$.

Per il @lem:ssla-codim-one, $\mathcal{V} = \mathcal{W} \oplus \mathbb{C}\psi$ con $x\psi = 0$ per ogni $x \in L$. Poiché $\psi \notin \mathcal{W}$, possiamo moltiplicare $\psi$ per uno scalare in modo che $\psi|_W = \operatorname{id}_W$. Allora $\psi : V \to W$ è un omomorfismo di $L$-moduli, ed è una proiezione su $W$. Quindi $\ker \psi$ è un sottomodulo, e $V = W \oplus \ker \psi$.

La seconda affermazione segue per induzione su $\dim V$. Se $V$ è $0$ o irriducibile, non c'è nulla da fare. Il modulo $0$ è la somma vuota. Se $V$ ha un sottomodulo $W$ con $0 \neq W \neq V$, allora $V = W \oplus U$, e $W$ e $U$ sono somme dirette di sottomoduli irriducibili per induzione.
:::

::: figure fig:ssla-hom-trick {fig=a9-ssla-hom-trick width=0.9}
A sinistra, il modulo $\mathcal{V}$ delle applicazioni $\varphi : V \to W$ che sono un numero $a$ su $W$. Le applicazioni con $a = 0$ formano $\mathcal{W}$. Il lemma fornisce la retta invariante $\mathbb{C}\psi$, che incontra il livello $a = 1$ nel punto $\psi$. A destra, questo $\psi$ è una proiezione di $V$ su $W$, e il suo nucleo è il complemento.
:::

La dimostrazione non ha usato i risultati della Sezione 5.2.

Il teorema si collega ai moduli su un anello. Sia $R \subseteq \operatorname{End}(V)$ l'algebra di tutte le somme di prodotti di operatori $x_V$, insieme a $\operatorname{id}$. Gli $R$-sottomoduli di $V$ sono gli $L$-sottomoduli. Quindi $V$ è un [[semisimple-module|modulo semisemplice]] su $R$ (@def:ssm-semisimple-module, @thm:ssm-equivalent), e i risultati del volume *Moduli* valgono per $V$.

::: example ex:ssla-weyl-v1-v1 (La dimostrazione per $V(1) \otimes V(1)$)
Prendiamo $W = \mathbb{C}w$ in $V = V(1) \otimes V(1)$, con $w = v_0 \otimes v_1 - v_1 \otimes v_0$ come nell'@ex:ssla-v1-v1. La proiezione invariante è
$$ \psi(a \otimes b) = \tfrac12\det(a, b)w, $$
dove $\det(a, b)$ è il determinante della matrice con colonne $a, b$. È l'identità su $W$, poiché $\psi(w) = \tfrac12(1 + 1)w$. È invariante perché $\det(xa, b) + \det(a, xb) = \operatorname{tr}(x)\det(a, b) = 0$ per $x \in \mathfrak{sl}_2$. Il suo nucleo è lo spazio dei tensori simmetrici, che è $U \cong V(2)$.

L'elemento di Casimir trova gli stessi due sottomoduli. È $0$ su $W$ e $4$ su $U$, quindi $U$ è il suo autospazio per $4$.
:::

## Trovare un complemento

Una proiezione invariante è una soluzione di equazioni lineari. Quindi possiamo trovare un complemento con un computer, oppure scoprire che non ne esiste nessuno.

::: algorithm alg:ssla-complement (Un complemento di un sottomodulo)
Ingressi: le matrici $X_1, \dots, X_d$ di un'algebra di Lie su $\mathbb{Q}^n$, e una matrice $M$ di tipo $n \times r$ le cui colonne indipendenti generano un sottomodulo. Uscita: una base di un complemento, oppure l'indicazione che non esiste.

1. Per ogni $i$, trova la matrice $A_i$ di ordine $r$ tale che $X_iM = MA_i$. È la matrice dell'azione sul sottomodulo.
2. Scrivi le equazioni lineari $PM = I$ e $PX_i = A_iP$ nelle $rn$ incognite di una matrice $P$ di tipo $r \times n$.
3. Se le equazioni non hanno soluzione, rispondi che non esiste un complemento. Altrimenti restituisci una base di $\ker P$.
:::

La matrice $MP$ è allora una proiezione invariante sul sottomodulo. Viceversa, un complemento fornisce una tale proiezione, quindi il passo 3 dà la risposta giusta. L'algoritmo non richiede che $L$ sia semisemplice. Nelle nostre prove trova il complemento $V(2)$ in $V(1) \otimes V(1)$, e risponde che $\mathbb{C}e_1 \subseteq \mathbb{C}^2$ non ha un complemento rispetto a $\mathfrak{b}_2$. Per moduli grandi conviene prima lavorare sugli autospazi dell'elemento di Casimir, poiché ciascuno di essi è un sottomodulo.

Le equazioni $PX_i = A_iP$ per una singola matrice $X_i$ sono scritte da questo ciclo, dove `equation` aggiunge una nuova riga di zeri al sistema.

```go file=examples/A9/casimir/casimir.go region=complement
for a := range r {
    for j := range n { // entry (a, j) of p x - act p = 0
        row := equation()
        for b := range n {
            row[a*n+b].Add(row[a*n+b], x[b][j])
        }
        for b := range r {
            row[b*n+j].Sub(row[b*n+j], act[a][b])
        }
        rhs = append(rhs, new(big.Rat))
    }
}
```

::: check chk:ssla-weyl
1. Nel caso 3 del lemma, dove la dimostrazione usa che $L$ è semisemplice?
2. Sia $V$ un $\mathfrak{sl}_2$-modulo di dimensione $4$ con un sottomodulo isomorfo a $V(1)$. Quali sono le possibilità per $V$?
3. Sia $W \subseteq V$ un sottomodulo, per un'algebra $L$ semisemplice su $\mathbb{C}$. $V/W$ si immerge in $V$ come sottomodulo?
:::
