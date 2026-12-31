---
title: Fibrati in rette
source: content/G7-algebraic-varieties/12-spaces-with-functions/08-vspc-line-bundles.md
source_hash: "54a20671"
translator: agent
reviewed_by: ""
---

Una forma di grado $d$ non è una funzione su $\mathbb{P}^n$, perché $F(cx) = c^dF(x)$. Ma su ogni pagina $x_i \ne 0$ il quoziente $F/x_i^d$ è una funzione. Sull'intersezione di due pagine le due funzioni differiscono per il fattore $(x_j/x_i)^d$. Quindi una forma è una funzione il cui valore cambia secondo una regola nota quando si passa da una pagina all'altra.

## Funzioni di transizione

::: definition def:vspc-line-bundle (Fibrato in rette) {lean="none: Mathlib has no varieties as spaces with functions with morphisms between them, so algebraic line bundles have no statement there"}
Sia $X$ una varietà. Un **fibrato in rette algebrico** su $X$ è una varietà $\mathcal{L}$ con un morfismo $\pi : \mathcal{L} \to X$ tale che ogni fibra $\mathcal{L}_p = \pi^{-1}(p)$ sia uno spazio vettoriale su $k$ di dimensione $1$. Inoltre deve esistere un ricoprimento finito di $X$ con aperti non vuoti $U_i$ e isomorfismi $\Phi_i : \pi^{-1}(U_i) \to U_i \times \mathbb{A}^1$ che mandino ogni $\mathcal{L}_p$ linearmente su $\{ p \} \times k$.

Una *sezione* di $\mathcal{L}$ è un morfismo $s : X \to \mathcal{L}$ con $\pi \circ s = \mathrm{id}_X$. Un isomorfismo di fibrati in rette su $X$ è un isomorfismo di varietà che manda $\mathcal{L}_p$ linearmente su $\mathcal{L}'_p$ per ogni $p$.
:::

Su $U_i \cap U_j$ si ha
$$ \Phi_i \circ \Phi_j^{-1}(p, v) = (p, g_{ij}(p) \, v) $$ {#eq:vspc-transition}
con una funzione $g_{ij}$ senza zeri. È regolare, poiché $g_{ij}(p)$ è la seconda coordinata dell'immagine di $(p, 1)$. Le $g_{ij}$ sono le *funzioni di transizione* e soddisfano
$$ g_{ii} = 1 , \qquad g_{ij} \, g_{jl} = g_{il} \quad \text{su } U_i \cap U_j \cap U_l . $$ {#eq:vspc-cocycle}
Una sezione $s$ è data su $U_i$ da una funzione regolare $s_i$, con $\Phi_i(s(p)) = (p, s_i(p))$. Quindi le sezioni di $\mathcal{L}$ sono le famiglie di $s_i \in \mathcal{O}_X(U_i)$ tali che
$$ s_i = g_{ij} \, s_j \quad \text{su } U_i \cap U_j . $$ {#eq:vspc-section}
Formano uno spazio vettoriale su $k$. Il fibrato *banale* $X \times \mathbb{A}^1$ ha tutte le $g_{ij} = 1$ e le sue sezioni sono le funzioni regolari su $X$.

::: proposition prop:vspc-transition (Fibrati da funzioni di transizione) {lean="none: Mathlib has no algebraic line bundles on varieties, so bundles from transition functions have no statement there"}
Siano $U_1, \dots, U_r$ un ricoprimento della varietà $X$ con aperti non vuoti.

1. Funzioni regolari $g_{ij}$ senza zeri su $U_i \cap U_j$ che soddisfano l'@eq:vspc-cocycle sono le funzioni di transizione di un fibrato in rette.
2. I fibrati in rette con funzioni di transizione $g_{ij}$ e $g_{ij}'$ sono isomorfi se e solo se esistono funzioni regolari $h_i$ senza zeri su $U_i$ tali che $g_{ij}' = h_i \, g_{ij} \, h_j^{-1}$ per ogni $i, j$.
:::

::: proof
1. Incolla le varietà $U_j \times \mathbb{A}^1$ con $\varphi_{ji}(p, v) = (p, g_{ij}(p)v)$ dalla pagina $j$ alla pagina $i$. La condizione dell'@eq:vspc-triple è l'@eq:vspc-cocycle. Per la parte 2 del @thm:vspc-gluing le proiezioni su $U_j$ danno un morfismo $\pi : \mathcal{L} \to X$. La struttura lineare su una fibra non dipende dalla pagina. $\mathcal{L}$ è separato per lo stesso ragionamento usato per $\tilde{X}$ nel @thm:vspc-normalization: sopra ogni $U_i$ lo spazio $U_i \times \mathbb{A}^1$ è separato, e $X$ è separato.
2. Un isomorfismo $\theta$ è dato su $U_i$ da $\Phi_i' \circ \theta \circ \Phi_i^{-1}(p, v) = (p, h_i(p)v)$ con una funzione regolare $h_i$ senza zeri. Da $\Phi_i' \circ \Phi_j'^{-1} = (\Phi_i' \theta \Phi_i^{-1})(\Phi_i \Phi_j^{-1})(\Phi_j' \theta \Phi_j^{-1})^{-1}$ si ricava la formula. Viceversa, le funzioni $h_i$ con questa formula definiscono applicazioni sulle pagine che coincidono sulle intersezioni.
:::

Due fibrati in rette qualsiasi su $X$ hanno un ricoprimento comune: basta intersecare gli insiemi dei due ricoprimenti. Su un ricoprimento comune i prodotti $g_{ij}g_{ij}'$ soddisfano di nuovo l'@eq:vspc-cocycle, e definiscono il *prodotto tensoriale* $\mathcal{L} \otimes \mathcal{L}'$. Per la parte 2 la sua classe non dipende dalle scelte. Le classi formano un gruppo: il fibrato banale è l'unità, e $g_{ij}^{-1}$ dà l'inverso. Questo è il **gruppo di Picard di una varietà** $X$, scritto $\operatorname{Pic}(X)$.

## I fibrati sullo spazio proiettivo

::: definition def:vspc-twist (Il fibrato $\mathcal{O}(d)$)
Sia $n \ge 1$ e $d \in \mathbb{Z}$. Il fibrato in rette $\mathcal{O}(d)$ su $\mathbb{P}^n$ ha il ricoprimento dato dagli insiemi $U_i = \{ x_i \ne 0 \}$ e le funzioni di transizione $g_{ij} = (x_j/x_i)^d$.
:::

::: lean def:vspc-twist
:::

Su $\mathbb{P}^1$ con $t = x_1/x_0$ e $s = 1/t$ l'unica funzione di transizione che ci serve è $g_{01} = t^d$. Una sezione di $\mathcal{O}(1)$ è una coppia di polinomi con $s_0(t) = t \, s_1(1/t)$. Quindi $s_0(t) = a + bt$ e $s_1(s) = as + b$, e ci sono due sezioni indipendenti. Se $(a, b) \ne (0, 0)$, la sezione ha esattamente uno zero, il punto $[b : -a]$.

::: proposition prop:vspc-sections (Le sezioni sono forme)
Sia $n \ge 1$ e $d \in \mathbb{Z}$. Per $F \in S_d$ le funzioni $s_i = F/x_i^d$ formano una sezione di $\mathcal{O}(d)$ su $\mathbb{P}^n$, e questo dà un isomorfismo da $S_d$ allo spazio delle sezioni. In particolare $\mathcal{O}(d)$ non ha sezioni diverse da $0$ se $d < 0$.
:::

::: proof
Le funzioni $F/x_i^d$ sono regolari su $U_i$ e soddisfano l'@eq:vspc-section. Se sono tutte nulle, allora $F = 0$. Viceversa, sia $(s_i)$ una sezione. Nel campo $k(x_0, \dots, x_n)$ si ha $x_i^ds_i = x_i^d(x_j/x_i)^ds_j = x_j^ds_j$. Quindi $F = x_i^ds_i$ non dipende da $i$. Le funzioni regolari su $U_i$ sono i quozienti di una forma per una potenza di $x_i$ dello stesso grado. Quindi $F$ è un quoziente di un polinomio per una potenza di $x_0$, e anche uno per una potenza di $x_1$. Poiché $x_0$ e $x_1$ sono primi diversi nell'anello a fattorizzazione unica $S$, $F$ è un polinomio. È omogeneo di grado $d$, quindi $F \in S_d$, e $F = 0$ se $d < 0$.
:::

::: lean prop:vspc-sections
:::

Per $n = 1$ lo spazio ha dimensione $d + 1$ per $d \ge 0$. Una sezione di $\mathcal{O}(d)$ diversa da $0$ ha $d$ zeri, contati con molteplicità (@fig:vspc-bundles).

::: figure fig:vspc-bundles {fig=g7-vspc-bundles width=0.95}
Sezioni di $\mathcal{O}(1)$ e $\mathcal{O}(2)$ su $\mathbb{P}^1$, su tutte e due le pagine, con punti reali. In alto, $s_0 = 1 - t$ e $s_1 = s - 1$ hanno lo zero comune $t = s = 1$. In basso, $s_0 = t - t^2$ e $s_1 = s - 1$.
:::

Possiamo contare le sezioni una seconda volta, senza la proposizione. Prendiamo sulla pagina $U_0$ un polinomio $\sum p_et^e$ e sulla pagina $U_1$ un polinomio $\sum q_es^e$, tutti e due di grado al più $M$. La regola $s_0(t) = t^ds_1(1/t)$ è un sistema di equazioni lineari nei coefficienti: la potenza $t^e$ dà $p_e = q_{d - e}$, dove un coefficiente con indice fuori da $0, \dots, M$ è $0$.

::: algorithm alg:vspc-sections (Sezioni dalla funzione di transizione)
Input: $d$, un limite $M \ge d$ con $M \ge 0$, e un primo $p$. Scrivi un'equazione su $\mathbb{F}_p$ per ogni potenza di $t$ che compare. Restituisci la dimensione $2(M + 1) - r$ dello spazio delle soluzioni, dove $r$ è il rango del sistema.
:::

```go file=examples/G7/gluing/gluing.go region=sections
var rows [][]int
for e := min(0, d-M); e <= max(M, d); e++ { // the power t^e
    row := make([]int, 2*(M+1))
    if 0 <= e && e <= M {
        row[e] = 1 // the coefficient p_e
    }
    if i := d - e; 0 <= i && i <= M {
        row[M+1+i] = p - 1 // minus the coefficient q_i
    }
    rows = append(rows, row)
}
return 2*(M+1) - rank(rows, p)
```

Con $M = 10$ e $p = 7$ il programma restituisce $d + 1 = \dim S_d$ per $0 \le d \le 6$, e $0$ per $-6 \le d < 0$.

## Fibrati in rette su una curva

Sia $C$ una curva proiettiva liscia e $D$ un divisore su $C$. Sia $u$ un uniformizzante in $p \in C$. Allora $D$ è il divisore di $u^{n_p(D)}$ vicino a $p$, dove $n_p(D)$ è il coefficiente di $p$ in $D$: rimuovi gli altri zeri e poli di $u$ e gli altri punti di $D$, che sono in numero finito. Esistono quindi un ricoprimento finito $U_i$ e funzioni non nulle $f_i \in k(C)$ con $\operatorname{div} f_i = D$ su $U_i$. Le $f_i$ sono le *equazioni locali* di $D$. La funzione $f_i/f_j$ ha ordine $0$ in ogni punto di $U_i \cap U_j$, quindi è regolare e senza zeri lì. Il fibrato in rette $\mathcal{O}(D)$ ha funzioni di transizione
$$ g_{ij} = \frac{f_i}{f_j} . $$ {#eq:vspc-divisor-bundle}
Le sue sezioni sono lo spazio $L(D)$ del Capitolo 8. Infatti $s_i = g_{ij}s_j$ significa che $f = s_i/f_i$ è lo stesso elemento di $k(C)$ per ogni $i$, e $s_i = ff_i$ è regolare su $U_i$ esattamente quando $\operatorname{div} f + D \ge 0$ su $U_i$.

::: theorem thm:vspc-picard (I fibrati in rette sono classi di divisori) {lean="none: Mathlib has no algebraic line bundles on smooth projective curves and no map from divisors to them, so this isomorphism has no statement there"}
Sia $C$ una curva proiettiva liscia. L'applicazione $D \mapsto \mathcal{O}(D)$ induce un isomorfismo di gruppi $\operatorname{Cl}(C) \to \operatorname{Pic}(C)$.
:::

::: proof
*Ben definita e omomorfismo.* Due sistemi di equazioni locali di $D$ si possono confrontare su un ricoprimento comune. Lì $f_i' = h_if_i$ con $h_i$ regolari senza zeri, quindi $g_{ij}' = h_ig_{ij}h_j^{-1}$, e i fibrati sono isomorfi. Se $f_i$ ed $e_i$ sono equazioni locali di $D$ ed $E$, allora $f_ie_i$ sono equazioni locali di $D + E$. Quindi $\mathcal{O}(D + E) \cong \mathcal{O}(D) \otimes \mathcal{O}(E)$.

*Il nucleo.* Se $D = \operatorname{div} f$, si può prendere $f_i = f$ per ogni $i$, e $\mathcal{O}(D)$ è banale. Viceversa, sia $\mathcal{O}(D)$ banale. Allora $1 = h_i(f_i/f_j)h_j^{-1}$ con funzioni regolari $h_i$ senza zeri su $U_i$. Quindi $h_if_i = h_jf_j$ è un solo elemento $f \in k(C)$ per ogni $i$, e $\operatorname{div} f = \operatorname{div} f_i = D$ su $U_i$. Quindi $D$ è principale. Questo dimostra che l'applicazione è definita su $\operatorname{Cl}(C)$ ed è iniettiva.

*Suriettiva.* Sia $\mathcal{L}$ un fibrato con le funzioni di transizione $g_{ij}$ per il ricoprimento $U_1, \dots, U_r$. Poiché $C$ è irriducibile, tutte le intersezioni sono non vuote e le $g_{ij}$ sono elementi non nulli di $k(C)$. Poni $f_i = g_{i1}$. Per l'@eq:vspc-cocycle si ha $g_{ij}f_j = g_{ij}g_{j1} = g_{i1} = f_i$ su un insieme aperto non vuoto, quindi in $k(C)$. Quindi $f_i/f_j = g_{ij}$ non ha zeri né poli su $U_i \cap U_j$, e $\operatorname{div} f_i = \operatorname{div} f_j$ lì. Esiste quindi un divisore $D$ tale che $D = \operatorname{div} f_i$ su $U_i$ per ogni $i$. Il fibrato $\mathcal{O}(D)$ ha funzioni di transizione $f_i/f_j = g_{ij}$, e $\mathcal{O}(D) \cong \mathcal{L}$.
:::

Su $\mathbb{P}^1$ sia $D = d \, q$ con $q = [0 : 1]$, il punto $x_0 = 0$. Le equazioni locali sono $f_0 = 1$ su $U_0$ e $f_1 = (x_0/x_1)^d$ su $U_1$. Quindi $f_0/f_1 = (x_1/x_0)^d$, e $\mathcal{O}(D) = \mathcal{O}(d)$. Per la @prop:cdiv-line-classes ogni divisore su $\mathbb{P}^1$ è equivalente a un $D$ di questo tipo. Quindi ogni fibrato in rette su $\mathbb{P}^1$ è isomorfo a esattamente un $\mathcal{O}(d)$, e $\operatorname{Pic}(\mathbb{P}^1) \cong \mathbb{Z}$. Lo stesso vale per $\mathbb{P}^n$ con $n \ge 1$ (@exr:vspc-picard-pn).

::: check chk:vspc-line-bundles
1. Una sezione di $\mathcal{O}(3)$ su $\mathbb{P}^1$ ha $s_0 = t^2 - t$ sulla prima pagina. Trova $s_1$. Quali sono gli zeri della sezione?
2. Dimostra che $\mathcal{O}(d) \otimes \mathcal{O}(e) \cong \mathcal{O}(d + e)$.
3. Un fibrato in rette ha una sezione senza zeri. Dimostra che è banale.
:::
