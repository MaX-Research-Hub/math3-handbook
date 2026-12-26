---
title: Esercizi
source: content/A9-lie-algebras/07-root-systems/exercises.md
source_hash: "22665c53"
translator: agent
reviewed_by: ""
---

Se un esercizio non dice altro, $\Phi$ è un sistema di radici nello spazio euclideo $E$ e $\Delta$ è una base di $\Phi$.

::: exercise exr:rsys-b2-axioms {level=1}
Sia $\Phi = \{\pm\varepsilon_1, \pm\varepsilon_2, \pm\varepsilon_1 \pm \varepsilon_2\}$ in $\mathbb{R}^2$. Verifica gli assiomi da (R1) a (R4) con le coordinate: scrivi $s_\alpha(x, y)$ per una radice di ciascuna coppia $\pm\alpha$ e trova tutti i valori di $\langle\beta, \alpha\rangle$.
:::

::: exercise exr:rsys-g2-positive {level=1}
Prendi $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = -2\varepsilon_1 + \varepsilon_2 + \varepsilon_3$ come nell'@ex:rsys-g2-coordinates.

1. Scrivi in coordinate le sei radici positive di $G_2$ e indica quali sono corte.
2. Trova $\gamma$ con somma delle coordinate $0$ e $(\gamma, \alpha_1) = (\gamma, \alpha_2) = 1$. Calcola le altezze delle radici positive rispetto a $\gamma$.
:::

::: exercise exr:rsys-b2-dual {level=1}
Sia $\Phi$ il sistema di radici $B_2$ dell'@exr:rsys-b2-axioms. Scrivi $\Phi^\vee$. Trova un'applicazione lineare $f$ che sia un isomorfismo da $\Phi^\vee$ a $\Phi$ e trova le immagini degli elementi lunghi e di quelli corti di $\Phi^\vee$.
:::

::: exercise exr:rsys-regular {level=1}
Sia $\gamma = (1, 3, 2)$ e sia $\Phi$ il sistema di radici $B_3$ in $\mathbb{R}^3$.

1. Dimostra che $\gamma$ è regolare e trova $\Phi^+(\gamma)$ e $\Delta(\gamma)$.
2. Descrivi la camera di $\gamma$ mediante tre disuguaglianze. Quante camere ha $B_3$?
:::

::: exercise exr:rsys-a3-d3 {level=2}
Dimostra che $A_3$ e $D_3$ sono isomorfi. Dai un'applicazione lineare sulla base di $A_3$ e le immagini di tutte le radici positive.
:::

::: exercise exr:rsys-pairs {level=2}
Questa è una seconda dimostrazione che $\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle \in \{0, 1, 2, 3\}$. Siano $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$. Poni $a = \langle\alpha, \beta\rangle$ e $b = \langle\beta, \alpha\rangle$.

1. Trova la matrice di $s_\alpha s_\beta$ sul piano di $\alpha$ e $\beta$ nella base $\alpha, \beta$ e la sua traccia.
2. Dimostra che $s_\alpha s_\beta$ è una rotazione di questo piano e non l'identità. Concludi che $0 \leq ab \leq 3$.
3. Trova l'ordine della rotazione per ogni valore di $ab$.
:::

::: exercise exr:rsys-difference {level=2}
Dimostra il punto 1 del @cor:rsys-difference senza la @prop:rsys-pairs: usa la disuguaglianza di Cauchy e Schwarz (@thm:orth-cauchy-schwarz) per dimostrare che $\langle\alpha, \beta\rangle < 2$ quando $\alpha$ non è più lunga di $\beta$.
:::

::: exercise exr:rsys-obtuse {level=2}
1. Dimostra il @lem:rsys-obtuse per due elementi di una base senza il @cor:rsys-difference: guarda i coefficienti di $s_\alpha(\beta)$.
2. Quali angoli possono formare due radici semplici?
:::

::: exercise exr:rsys-dual {level=2}
Sia $\Delta^\vee = \{\alpha^\vee : \alpha \in \Delta\}$. Dimostra che $\Delta^\vee$ è una base di $\Phi^\vee$. Come primo passo, dimostra che un vettore regolare $\gamma$ di $\Phi$ è regolare per $\Phi^\vee$ e trova $(\Phi^\vee)^+(\gamma)$.
:::

::: exercise exr:rsys-rank-two-chambers {level=2}
Sia $R_m$ con $m \in \{2, 3, 4, 6\}$ il sistema di radici dell'@ex:rsys-four con le radici $\beta_0, \dots, \beta_{2m - 1}$. Leggi gli indici modulo $2m$.

1. Dimostra che le basi di $R_m$ sono gli insiemi $\{\beta_k, \beta_{k + m - 1}\}$ per $0 \leq k < 2m$. Qual è l'angolo tra le due radici semplici?
2. Concludi di nuovo che $A_2$, $B_2$ e $G_2$ hanno rispettivamente $6$, $8$ e $12$ camere. In quante basi si trova una data radice?
:::

::: exercise exr:rsys-compute {level=2 compute=true}
Usa le funzioni Go `Closure` e `Positive` per costruire $A_3$, $B_3$, $C_3$ e $D_4$ a partire dalle loro radici semplici. Verifica che hanno $12$, $18$, $18$ e $24$ radici e conta le radici positive di ciascuna altezza.
:::

::: exercise exr:rsys-lean {level=2 lean=true}
Dimostra in Lean che il quadrato di ognle riflessionione di un `RootPairing` è l'identità. Usa `RootPairing.reflection_sq`.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    P.reflection i ^ 2 = 1 := by
  sorry
```
:::

::: exercise exr:rsys-rank-two {level=3}
Questa è una seconda dimostrazione del @thm:rsys-rank-two. Sia $\Phi$ di rango $2$ con base $\{\alpha, \beta\}$, con $\alpha$ non più lunga di $\beta$.

1. Dimostra che $(\langle\alpha, \beta\rangle, \langle\beta, \alpha\rangle)$ è $(0, 0)$, $(-1, -1)$, $(-1, -2)$ oppure $(-1, -3)$.
2. Sia $\Phi'$ un secondo sistema di radici con base $\{\alpha', \beta'\}$ e con gli stessi due interi. Dimostra che $\Phi$ e $\Phi'$ sono isomorfi.
3. Concludi che esistono esattamente quattro sistemi di radici di rango $2$ a meno di isomorfismo.
:::

::: exercise exr:rsys-base-exists {level=3}
Questa è una seconda dimostrazione dell'esistenza delle basi. Fissa una base di $E$. Chiama $v \in E$ positivo e scrivi $v > 0$ se $v \neq 0$ e la sua prima coordinata non nulla è un numero positivo. Scrivi $v > w$ se $v - w > 0$. Sia $\Phi^+$ l'insieme degli elementi positivi di $\Phi$ in questo senso. Sia $\Delta$ l'insieme degli elementi di $\Phi^+$ che non sono somma di due elementi di $\Phi^+$.

1. Dimostra che una somma di vettori positivi e un multiplo positivo di un vettore positivo sono positivi, e che per $v \neq w$ vale esattamente una tra $v > w$ e $w > v$.
2. Dimostra che $\Delta$ è una base di $\Phi$ con le radici positive $\Phi^+$. Non usare un vettore regolare.
3. Trova $\Delta$ per $B_n$ e la base standard di $\mathbb{R}^n$.
:::

::: exercise exr:rsys-add-simple {level=3}
1. Dai una seconda dimostrazione della prima affermazione della @prop:rsys-add-simple: se $\beta \in \Phi^+$ e $(\beta, \alpha) \leq 0$ per ogni $\alpha \in \Delta$, applica il @lem:rsys-independent a $\Delta \cup \{\beta\}$.
2. Sia $\alpha \in \Delta$. Dimostra che $s_\alpha$ manda l'insieme $\Phi^+ \setminus \{\alpha\}$ su sé stesso.
3. Sia $\sigma$ la somma di tutte le radici positive. Dimostra che $\langle\sigma, \alpha\rangle = 2$ per ogni $\alpha \in \Delta$ e verifica questo per $G_2$.
:::

::: exercise exr:rsys-simple-irreducible {level=3}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ con una sottoalgebra torale massimale $H$, e sia $\Phi = \Phi_1 \cup \dots \cup \Phi_m$ la decomposizione del suo sistema di radici in parti irriducibili. Sia $I_i$ il sottospazio generato da tutti i $t_\alpha$ e $L_\alpha$ con $\alpha \in \Phi_i$.

1. Dimostra che $L = I_1 \oplus \dots \oplus I_m$ e che ogni $I_i$ è un ideale.
2. Dimostra che $I_1, \dots, I_m$ sono gli ideali semplici di $L$.
3. Quali sono gli ideali semplici di un'algebra $L$ semisemplice di dimensione $11$ con $\dim H = 3$ il cui sistema di radici ha una parte $A_2$?
:::

::: exercise exr:rsys-killing-g2 {level=4 source=killing1888b}
Questo esercizio determina i sistemi di radici di rango $2$, e tra questi quello $G_2$, a partire da due interi e senza un prodotto scalare. Siano $a_{12}, a_{21} \leq 0$ interi, entrambi uguali a $0$ o entrambi diversi da $0$. Su uno spazio vettoriale reale $V$ con base $\alpha_1, \alpha_2$ siano $S_1$ e $S_2$ le applicazioni lineari definite da
$$ \begin{aligned} S_1(\alpha_1) &= -\alpha_1, & S_1(\alpha_2) &= \alpha_2 - a_{21}\alpha_1, \\ S_2(\alpha_2) &= -\alpha_2, & S_2(\alpha_1) &= \alpha_1 - a_{12}\alpha_2 . \end{aligned} $$
Sia $\Psi$ l'insieme di tutte le immagini di $\alpha_1$ e $\alpha_2$ mediante prodotti di $S_1$ e $S_2$.

1. Poni $T = S_1S_2$. Dimostra che $\det T = 1$ e $\operatorname{tr} T = a_{12}a_{21} - 2$.
2. Dimostra che $a_{12}a_{21} \leq 3$ se $\Psi$ è finito.
3. Dimostra che per $a_{12}a_{21} = 0, 1, 2, 3$ l'applicazione $T$ ha ordine $2, 3, 4, 6$ e che $\Psi$ è finito.
4. Trova i dodici elementi di $\Psi$ per $a_{12} = -1$ e $a_{21} = -3$.
:::

::: exercise exr:rsys-coxeter {level=4 source=coxeter1934}
Sia $G$ un gruppo finito di applicazioni ortogonali del piano euclideo generato da riflessioni rispetto a rette per $0$, con almeno due rette diverse.

1. Dimostra che esiste un intero $m \geq 2$ tale che $G$ è composto dalle $m$ rotazioni di multipli di $360^\circ/m$ e da $m$ riflessioni. Per $m \geq 3$ dimostra che $G$ è isomorfo al gruppo diedrale $D_m$ della @def:grp-dihedral.
2. Siano $u, v$ una base del piano e supponi che $G$ mandi $\mathbb{Z}u + \mathbb{Z}v$ in sé stesso. Dimostra che $m \in \{2, 3, 4, 6\}$. Quindi l'ordine di $G$ è $4$, $6$, $8$ oppure $12$.
3. Dimostra che le riflessioni di $A_1 \times A_1$, $A_2$, $B_2$ e $G_2$ generano gruppi di questi quattro ordini, e che ciascuno di questi gruppi manda il reticolo delle radici in sé stesso.
:::
