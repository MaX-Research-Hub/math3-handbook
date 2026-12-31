---
title: Abbastanza sezioni dopo un twist
source: content/G13-schemes/08-quasi-coherent-sheaves/09-qcoh-serre.md
source_hash: "fcbfff01"
translator: agent
reviewed_by: ""
---

## Fasci globalmente generati

::: definition def:qcoh-globally-generated (Fascio globalmente generato) {lean="none: the definition is left to a later pass, with the results that use it"}
Un $\mathcal{O}_X$-modulo $\mathcal{F}$ è un **fascio globalmente generato** se esistono sezioni $s_i \in \Gamma(X, \mathcal{F})$, $i \in I$, i cui germi generano la spiga $\mathcal{F}_x$ per ogni $x \in X$. Equivalentemente, esiste un morfismo suriettivo $\mathcal{O}_X^{(I)} \to \mathcal{F}$.
:::

Su uno schema affine ogni fascio quasicoerente è globalmente generato, perché $\Gamma(X, \mathcal{F})$ lo genera. Su $\mathbb{P}^n_A$ il fascio $\mathcal{O}(d)$ con $d \ge 0$ è globalmente generato da $x_0^d, \dots, x_n^d$, poiché $x_i^d$ è una base su $U_i$. Per $n \ge 1$, $d < 0$ e $A \ne 0$ non lo è, perché $0$ è l'unica sezione.

Il pullback di un fascio globalmente generato è globalmente generato, per le sezioni $f^\ast s_i$. Anche un quoziente lo è.

## Il teorema di Serre

Sia $A$ un anello noetheriano e $i : X \to \mathbb{P}^n_A$ un sottoschema chiuso. Poni $\mathcal{O}_X(1) = i^\ast\mathcal{O}(1)$. Per un $\mathcal{O}_X$-modulo $\mathcal{F}$ e $m \in \mathbb{Z}$ poni $\mathcal{F}(m) = \mathcal{F} \otimes i^\ast\mathcal{O}(m)$. La coordinata $x_j$ dà una sezione di $\mathcal{O}_X(1)$, che chiamiamo anch'essa $x_j$.

::: theorem thm:qcoh-serre (Abbastanza sezioni dopo un twist) {lean="none: the statement uses the twisting sheaves on Proj, which this library has not stated yet"}
Sia $A$ un anello noetheriano, $X$ un sottoschema chiuso di $\mathbb{P}^n_A$ con $n \ge 0$, e $\mathcal{F}$ un fascio coerente su $X$.

1. Esiste un $m_0$ tale che per ogni $m \ge m_0$ il fascio $\mathcal{F}(m)$ è generato da un numero finito di sezioni globali.
2. Per ogni $m \ge m_0$ esiste un morfismo suriettivo $\mathcal{O}_X(-m)^r \to \mathcal{F}$ con $r$ finito.
3. Esiste un modulo graduato di tipo finito $M$ su $S = A[x_0, \dots, x_n]$ con $i_\ast\mathcal{F} \cong \widetilde{M}$.
:::

::: proof
1. Lo schema $\mathbb{P}^n_A$ è ricoperto dagli spettri degli $n + 1$ anelli noetheriani $A_j$. Quindi è noetheriano, e lo è anche $X$. L'insieme $X_{x_j}$ dove $x_j$ genera $\mathcal{O}_X(1)$ è $V_j = X \cap U_j$. È un sottoschema chiuso di $U_j$, quindi è affine. Per la @prop:qcoh-finite-type il modulo $\Gamma(V_j, \mathcal{F})$ ha un numero finito di generatori $t_{j1}, \dots, t_{jq}$, con un unico $q$ per tutti i $j$.

   Per il @lem:qcoh-extend con $\mathcal{L} = \mathcal{O}_X(1)$ e $f = x_j$ esiste un numero $m$ tale che $t_{jl} \otimes x_j^m$ è la restrizione di una sezione $s_{jl} \in \Gamma(X, \mathcal{F}(m))$. Se questo vale per un $m$, vale per ogni numero maggiore: moltiplica $s_{jl}$ per potenze di $x_j$. Esiste quindi un $m_0$ tale che ogni $m \ge m_0$ funziona per tutte le coppie $(j, l)$, che sono in numero finito. Su $V_j$ la sezione $x_j^m$ è una base di $\mathcal{O}_X(m)$. Quindi i $t_{jl} \otimes x_j^m$ con $l = 1, \dots, q$ generano $\mathcal{F}(m)$ su $V_j$. Gli insiemi $V_j$ ricoprono $X$, quindi le $(n + 1)q$ sezioni $s_{jl}$ generano $\mathcal{F}(m)$.
2. Fai il prodotto tensoriale di un morfismo suriettivo $\mathcal{O}_X^r \to \mathcal{F}(m)$ con $\mathcal{O}_X(-m)$.
3. Sia $\mathcal{G} = i_\ast\mathcal{F}$. Su $U_j$ è il fascio di $\Gamma(V_j, \mathcal{F})$ come modulo su $A_j$, e $A_j \to \mathcal{O}_X(V_j)$ è suriettivo. Quindi $\mathcal{G}$ è coerente. Per il @thm:qcoh-gamma-star è il fascio di $N = \Gamma_\ast(\mathcal{G})$, quindi $\Gamma(U_j, \mathcal{G}) = N_{(x_j)}$. Un numero finito di elementi $s/x_j^d$ genera questi moduli, per tutti i $j$ insieme. Sia $M \subseteq N$ il sottomodulo graduato generato da questi numeratori $s$, in numero finito. Allora $\widetilde{M} \subseteq \widetilde{N} = \mathcal{G}$, e i due fasci hanno le stesse sezioni su ogni $U_j$.
:::

La @fig:qcoh-serre mostra come una potenza di $x_0$ elimini un polo, come nella parte 1.

::: figure fig:qcoh-serre {fig=g13-qcoh-serre width=0.95}
La sezione $t = (x_1/x_0)^3$ su $U_0 \subset \mathbb{P}^1$ e i suoi prodotti con potenze di $x_0$, sulla circonferenza $x_0 = \cos\theta$, $x_1 = \sin\theta$. Il punto con $x_0 = 0$ corrisponde a $\theta = \pi/2$. I prodotti con $x_0^0$, $x_0$ e $x_0^2$ hanno lì un polo. Il prodotto con $x_0^3$ non ne ha, ed è la sezione $x_1^3$ di $\mathcal{O}(3)$.
:::

Senza l'ipotesi di tipo finito la parte 1 non vale: su $\mathbb{P}^1_k$ nessun twist di $\bigoplus_{d \ge 1} \mathcal{O}(-d)$ è globalmente generato.

::: corollary cor:qcoh-graded-presentation (Fasci coerenti e matrici) {lean="none: the statement uses coherent sheaves, which this library has not stated yet"}
Sia $A$ noetheriano e $\mathcal{G}$ un fascio coerente su $\mathbb{P}^n_A$. Esiste una successione esatta
$$ \bigoplus_{j = 1}^{q} \mathcal{O}(-b_j) \xrightarrow{\ \Phi\ } \bigoplus_{i = 1}^{p} \mathcal{O}(-a_i) \longrightarrow \mathcal{G} \longrightarrow 0 , $$ {#eq:qcoh-graded-presentation}
dove $\Phi$ è una matrice con un elemento in $S_{b_j - a_i}$ nella posizione $(i, j)$.
:::

::: proof
Per la parte 3, $\mathcal{G}$ è il fascio di un modulo graduato di tipo finito $M$. Generatori omogenei di $M$ di gradi $a_i$ danno un morfismo suriettivo $\bigoplus_i S(-a_i) \to M$ che conserva i gradi. L'anello $S$ è noetheriano, quindi il suo nucleo ha un numero finito di generatori omogenei, di gradi $b_j$. Ognuno di essi è un vettore di forme di gradi $b_j - a_i$. Il funtore $M \mapsto \widetilde{M}$ è esatto.
:::

Quindi un fascio coerente sullo spazio proiettivo è dato da una matrice finita di forme.

::: example ex:qcoh-ideal-point (Di nuovo l'ideale di un punto)
Sia $Z$ il punto $(1 : 0 : 0)$ di $\mathbb{P}^2_k$. Le funzioni $x_1/x_0$ e $x_2/x_0$ generano il suo ideale su $U_0$, ed è l'ideale $(x, y)$ della domanda iniziale. Il fascio $\mathcal{I}_Z$ non ha sezioni tranne $0$, perché $\mathcal{O}$ ha solo sezioni costanti, e una costante che si annulla nel punto è $0$. Il primo twist $\mathcal{I}_Z(1)$ è generato da $x_1$ e $x_2$. Quindi $m_0 = 1$ basta. La presentazione è
$$ \mathcal{O}(-2) \xrightarrow{\ \binom{x_2}{-x_1}\ } \mathcal{O}(-1)^2 \longrightarrow \mathcal{I}_Z \longrightarrow 0 . $$ {#eq:qcoh-koszul}
Su $U_0$ coincide con l'@eq:qcoh-opening-presentation.
:::

Il numero $m_0$ dipende da $\mathcal{F}$. Per $n \ge 1$, $A \ne 0$ e $\mathcal{F} = \mathcal{O}(-e)$ su $\mathbb{P}^n_A$ il minimo $m_0$ è $e$.

::: check chk:qcoh-serre
1. Per quali $m$ il fascio di ideali della conica $V(x_0x_2 - x_1^2)$ in $\mathbb{P}^2_k$ è globalmente generato dopo un twist per $m$?
2. Sia $\mathcal{F}$ il fascio a grattacielo $\kappa(x)$ di un punto chiuso di $\mathbb{P}^n_k$. Quali suoi twist sono globalmente generati?
3. Dimostra che il prodotto tensoriale di due fasci globalmente generati è globalmente generato.
4. Dimostra che $\bigoplus_{d \ge 1}\mathcal{O}(-d)$ su $\mathbb{P}^1_k$ non ha alcun twist globalmente generato. È un'unione di fasci coerenti che ne hanno uno?
:::
