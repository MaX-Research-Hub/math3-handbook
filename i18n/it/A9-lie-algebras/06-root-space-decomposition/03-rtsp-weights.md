---
title: Pesi e spazi di peso
source: content/A9-lie-algebras/06-root-space-decomposition/03-rtsp-weights.md
source_hash: "8c2bb08d"
translator: agent
reviewed_by: ""
---

Una matrice diagonale ha autovalori. Uno spazio di matrici diagonali ha al loro posto delle funzioni lineari.

## Autospazi simultanei

::: definition def:rtsp-weight (Pesi)
Sia $H$ una sottoalgebra torale di un'algebra di Lie semisemplice $L$ su $\mathbb{C}$, sia $V$ un $L$-modulo di dimensione finita e sia $\mu \in H^*$. Poniamo
$$ V_\mu = \{v \in V : h v = \mu(h)v \ \text{ per ogni } h \in H\} . $$
La funzione $\mu$ è un **peso del modulo** $V$ rispetto a $H$ quando $V_\mu \neq 0$.
:::

::: lean def:rtsp-weight
:::

::: definition def:rtsp-weight-space (Spazi di peso)
Se $\mu$ è un peso di $V$ rispetto a $H$, allora $V_\mu$ è lo **spazio di peso** di $\mu$. Il numero $\dim V_\mu$ è la molteplicità del peso $\mu$.
:::

::: lean def:rtsp-weight-space
:::

Quindi un peso registra gli autovalori di tutti gli $h \in H$ su un autovettore comune. Per $L = \mathfrak{sl}_2$ e $H = \mathbb{C}h$, una funzione $\mu$ è determinata dal numero $\mu(h)$, e $V_\mu$ è l'autospazio di $h$ per questo numero. Questo è lo spazio di peso della @def:sltw-weight.

::: proposition prop:rtsp-weight-decomposition (Scomposizione in spazi di peso) {lean="none: needs toral subalgebras, which Mathlib does not have"}
Sia $H$ una sottoalgebra torale di $L$ e sia $V$ un $L$-modulo di dimensione finita.

1. $V$ ha solo un numero finito di pesi, e $V$ è la somma diretta dei suoi spazi di peso.
2. Se $W \subseteq V$ è un sottospazio con $hW \subseteq W$ per ogni $h \in H$, allora $W$ è la somma diretta degli spazi $W \cap V_\mu$.
:::

::: proof
1. Sia $h_1, \dots, h_r$ una base di $H$. Ciascun $h_i$ è un elemento semisemplice di $L$, quindi agisce su $V$ come un operatore diagonalizzabile (@thm:ssla-preserve-jordan). Questi operatori commutano tra loro, poiché $H$ è abeliana (@prop:rtsp-toral-abelian). Per il @lem:rtsp-common-basis, $V$ ha una base $v_1, \dots, v_d$ con $h_iv_j = \mu_j(h_i)v_j$ per opportuni numeri, che definiscono funzioni $\mu_j \in H^*$. Per linearità $hv_j = \mu_j(h)v_j$ per ogni $h \in H$. Quindi $v_j \in V_{\mu_j}$ e $V$ è la somma degli spazi $V_{\mu_1}, \dots, V_{\mu_d}$.

Ora sia $v = \sum_j c_jv_j$ un elemento di $V_\mu$ per un certo $\mu \in H^*$. Confrontando i coefficienti in $hv = \mu(h)v$ si ottiene $c_j(\mu_j(h) - \mu(h)) = 0$ per ogni $h$. Quindi $c_j = 0$ quando $\mu_j \neq \mu$. Ciò mostra che $V_\mu$ è il sottospazio generato dai $v_j$ con $\mu_j = \mu$. Quindi i pesi sono quelli distinti tra $\mu_1, \dots, \mu_d$, e la somma dei loro spazi di peso è diretta.

2. Le restrizioni degli operatori di $h_1, \dots, h_r$ a $W$ commutano e sono diagonalizzabili (@lem:inv-restriction-diagonalizable). Quindi $W$ ha una base di autovettori comuni e ciascuno di essi appartiene a qualche $W \cap V_\mu$. Questi spazi stanno in spazi $V_\mu$ diversi, quindi la loro somma è diretta.
:::

::: example ex:rtsp-weights-tensor (I pesi di $\mathbb{C}^3 \otimes \mathbb{C}^3$)
Sia $L = \mathfrak{sl}_3$ con lo spazio $H$ delle matrici diagonali. Su $\mathbb{C}^3$ il vettore $e_i$ ha peso $\varepsilon_i$. Sul prodotto tensoriale, $h(v \otimes w) = hv \otimes w + v \otimes hw$, quindi
$$ h(e_i \otimes e_j) = (h_i + h_j)\, e_i \otimes e_j . $$
I nove vettori $e_i \otimes e_j$ sono autovettori comuni. I pesi sono $2\varepsilon_i$ con molteplicità $1$ e $\varepsilon_i + \varepsilon_j$ per $i < j$ con molteplicità $2$, e $3 + 3 \cdot 2 = 9$ (@fig:rtsp-weight-spaces). Queste sei funzioni sono distinte su $H$: per esempio, $h = \operatorname{diag}(4, 1, -5)$ dà $8, 2, -10, 5, -1, -4$. Lo spazio di peso di $\varepsilon_1 + \varepsilon_2$ è il sottospazio generato da $e_1 \otimes e_2$ e $e_2 \otimes e_1$. Poiché $\varepsilon_1 + \varepsilon_2 + \varepsilon_3 = 0$ su $H$, questo peso è anche $-\varepsilon_3$.
:::

::: figure fig:rtsp-weight-spaces {fig=a9-rtsp-weight-spaces width=0.85}
I sei spazi di peso di $\mathbb{C}^3 \otimes \mathbb{C}^3$ come colonne. Una colonna di altezza $1$ sta sopra ciascun $2\varepsilon_i$, e una di altezza $2$ sta sopra ciascuna $\varepsilon_i + \varepsilon_j$. Ogni casella è un vettore $e_i \otimes e_j$, scritto $ij$.
:::

## Il modulo aggiunto

L'algebra $L$ è essa stessa un $L$-modulo, con $x$ che agisce tramite $\operatorname{ad} x$. Per $\alpha \in H^*$ i suoi spazi di peso sono
$$ L_\alpha = \{x \in L : [h, x] = \alpha(h)x \ \text{ per ogni } h \in H\}, $$ {#eq:rtsp-l-alpha}
e usiamo il simbolo $L_\alpha$ anche quando questo spazio è $0$. Lo spazio $L_0$ è formato dagli elementi che commutano con tutto $H$. Per $\mathfrak{sl}_3$ i pesi sono $0$ e le sei funzioni della Sezione 6.1.

Gli elementi di $L_\alpha$ spostano di $\alpha$ gli spazi di peso di ogni modulo. Per $\mathfrak{sl}_2$ questa è la @prop:sltw-raise-lower: $e$ alza il peso di $2$ e $f$ lo abbassa di $2$.

::: proposition prop:rtsp-additive (I pesi si sommano)
Sia $H$ una sottoalgebra torale di $L$, siano $\alpha, \beta, \mu \in H^*$ e sia $V$ un $L$-modulo di dimensione finita. Allora
$$ L_\alpha V_\mu \subseteq V_{\mu + \alpha}, \qquad [L_\alpha, L_\beta] \subseteq L_{\alpha + \beta} . $$
Se $\alpha \neq 0$ e $x \in L_\alpha$, allora $x$ agisce su $V$ come un operatore nilpotente, e $\operatorname{ad} x$ è nilpotente.
:::

::: proof
Sia $x \in L_\alpha$, $v \in V_\mu$ e $h \in H$. Allora $h(xv) = [h, x]v + x(hv) = \alpha(h)xv + \mu(h)xv = (\mu + \alpha)(h)\,xv$. Quindi $xv \in V_{\mu + \alpha}$. La seconda inclusione è la prima applicata al modulo aggiunto.

Sia $\alpha \neq 0$. Per induzione $x^kV_\mu \subseteq V_{\mu + k\alpha}$. Le funzioni $\mu, \mu + \alpha, \mu + 2\alpha, \dots$ sono tutte distinte, e $V$ ha un numero finito di pesi. Quindi $x^kV_\mu = 0$ per $k$ sufficientemente grande. Uno stesso $k$ va bene per tutti i pesi $\mu$, e $V$ è la somma dei suoi spazi di peso. Quindi $x^k = 0$ su $V$.
:::

::: lean prop:rtsp-additive
:::

La @fig:rtsp-additivity mostra la prima inclusione per $\alpha = \varepsilon_1 - \varepsilon_2$ su $\mathbb{C}^3 \otimes \mathbb{C}^3$. Lo spazio $L_\alpha$ è la retta di $E_{12}$, e $E_{12}$ manda $e_2 \otimes e_2$ in $e_1 \otimes e_2 + e_2 \otimes e_1$, di peso $2\varepsilon_2 + \alpha = \varepsilon_1 + \varepsilon_2$.

::: figure fig:rtsp-additivity {fig=a9-rtsp-additivity width=0.7}
I sei pesi di $\mathbb{C}^3 \otimes \mathbb{C}^3$ nel piano. Le tre frecce mostrano gli spostamenti di $L_\alpha$ con $\alpha = \varepsilon_1 - \varepsilon_2$. Un peso senza freccia in uscita ha uno spazio di peso che $L_\alpha$ manda a $0$.
:::

## Calcolo degli spazi di peso

Per un'algebra di Lie di matrici e uno spazio $H$ di matrici diagonali, i pesi del modulo aggiunto non richiedono il calcolo degli autovalori. Una matrice $x = \sum x_{ij}E_{ij}$ è la somma delle sue parti relative ai singoli pesi $\varepsilon_i - \varepsilon_j$, ristretti a $H$. Due posizioni possono avere lo stesso peso su $H$. Allora appartengono alla stessa parte.

::: algorithm alg:rtsp-weights (Spazi di peso del modulo aggiunto)
Ingressi: una base di un'algebra di Lie $L \subseteq \mathfrak{gl}_n$ e una base $a_1, \dots, a_r$ di uno spazio $H \subseteq L$ di matrici diagonali. Uscita: i pesi di $H$ su $L$, ciascuno con una base del suo spazio di peso.

1. Per ogni posizione $(i, j)$ sia $w_{ij}$ l'elenco dei numeri $(a_k)_{ii} - (a_k)_{jj}$ per $k = 1, \dots, r$.
2. Dividi ogni elemento $x$ della base in parti: la parte per $w$ ha gli elementi di $x$ nelle posizioni con $w_{ij} = w$, e $0$ altrove.
3. Per ogni $w$ raccogli le parti non nulle. Conserva una parte quando è linearmente indipendente dalle parti già conservate.
4. Restituisci gli elenchi $w$ con le parti conservate.
:::

L'elenco $w$ contiene i valori di un peso sulla base di $H$. Lo spazio $H$ agisce su $\mathfrak{gl}_n$ tramite operatori diagonalizzabili che commutano e mandano $L$ in $L$. Le loro restrizioni a $L$ sono diagonalizzabili (@lem:inv-restriction-diagonalizable), quindi $L$ ha una base di autovettori comuni (@lem:rtsp-common-basis), e le parti appartengono a $L$. Le parti relative a $w$ generano $L_w$, poiché ogni elemento di $L_w$ è una combinazione di elementi della base e coincide con la sua parte per $w$. In Go le matrici diagonali sono date come elenchi `diag`, e la funzione `position` calcola $w_{ij}$.

```go file=examples/A9/roots/roots.go region=weights
spaces := map[string]*Space{}
for _, x := range l.Basis {
    parts := map[string]algebras.Matrix{}
    for i := range x {
        for j := range x[i] {
            if x[i][j].Sign() != 0 {
                w := position(diag, i, j) // the numbers a_k[i] - a_k[j]
                if parts[w.key()] == nil {
                    parts[w.key()] = algebras.Zero(len(x), len(x))
                }
                parts[w.key()][i][j].Set(x[i][j])
                if spaces[w.key()] == nil {
                    spaces[w.key()] = &Space{Weight: w}
                }
            }
        }
    }
    for k, part := range parts {
        spaces[k].add(part) // keeps part when it is independent
    }
}
return spaces
```

::: example ex:rtsp-so3-weights (Parti in $\mathfrak{so}_3$)
Sia $L$ l'algebra della forma simmetrica $B$ con $B(e_1, e_2) = 1$, $B(e_3, e_3) = 1$ e gli altri valori $0$. La incontriamo di nuovo nella Sezione 6.9 come copia di $\mathfrak{so}_3$. Ha per base $E_{11} - E_{22}$, $E_{13} - E_{32}$, $E_{23} - E_{31}$. Sia $H$ la retta di $a = E_{11} - E_{22}$, quindi $a_{11} = 1$, $a_{22} = -1$, $a_{33} = 0$. Le posizioni $(1, 3)$ e $(3, 2)$ hanno entrambe $w = 1$. Quindi $E_{13} - E_{32}$ è un'unica parte di peso $1$. Allo stesso modo $E_{23} - E_{31}$ ha peso $-1$. Le dimensioni sono $1 + 1 + 1 = 3$.
:::

## La forma di Killing accoppia pesi opposti

Quali spazi di peso la forma di Killing mette in relazione? Solo un peso e il suo opposto.

::: proposition prop:rtsp-orthogonality (Spazi di peso ortogonali)
Sia $H$ una sottoalgebra torale di $L$ con gli spazi di peso $L_\alpha$ del modulo aggiunto, e siano $\alpha, \beta \in H^*$.

1. Se $\alpha + \beta \neq 0$, allora $\kappa(L_\alpha, L_\beta) = 0$.
2. La forma di Killing accoppia $L_\alpha$ e $L_{-\alpha}$ senza degenerazione: per ogni $x \neq 0$ in $L_\alpha$ esiste $y \in L_{-\alpha}$ con $\kappa(x, y) \neq 0$. Quindi $\dim L_\alpha = \dim L_{-\alpha}$.
3. La restrizione di $\kappa$ a $L_0$ è non degenere.
:::

::: proof
1. Scegliamo $h \in H$ con $(\alpha + \beta)(h) \neq 0$. Sia $x \in L_\alpha$ e $y \in L_\beta$. La forma è invariante (@prop:kill-invariant), quindi
$$ \alpha(h)\kappa(x, y) = \kappa([h, x], y) = -\kappa([x, h], y) = -\kappa(x, [h, y]) = -\beta(h)\kappa(x, y) . $$
Quindi $(\alpha + \beta)(h)\,\kappa(x, y) = 0$, e $\kappa(x, y) = 0$.

2. Sia $x \in L_\alpha$ con $\kappa(x, y) = 0$ per ogni $y \in L_{-\alpha}$. Per il punto 1, $\kappa(x, L_\beta) = 0$ per ogni $\beta \neq -\alpha$. Poiché $L$ è la somma dei suoi spazi di peso, $\kappa(x, L) = 0$. La forma di Killing di un'algebra semisemplice è non degenere (@thm:kill-cartan-semisimple), quindi $x = 0$. Ciò mostra che $x \mapsto \kappa(x, \,\cdot\,)$ è un'applicazione iniettiva $L_\alpha \to (L_{-\alpha})^*$, e $\dim L_\alpha \leq \dim L_{-\alpha}$. Lo stesso ragionamento per $-\alpha$ dà la disuguaglianza opposta.

3. Questo è il punto 2 per $\alpha = 0$.
:::

::: lean prop:rtsp-orthogonality
:::

::: check chk:rtsp-weights
1. Trova i pesi delle matrici diagonali di $\mathfrak{sl}_3$ su $\operatorname{Sym}^2(\mathbb{C}^3)$, con le loro molteplicità.
2. Sia $H = 0$. Quali sono i pesi di un $L$-modulo $V \neq 0$, e che cos'è $L_0$?
3. Sia $H$ la retta di $z = \operatorname{diag}(1, 1, -2)$ in $\mathfrak{sl}_3$. Trova i pesi del modulo aggiunto secondo i loro valori in $z$, con le loro molteplicità.
:::
