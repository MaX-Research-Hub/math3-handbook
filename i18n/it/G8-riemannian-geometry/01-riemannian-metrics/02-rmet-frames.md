---
title: Metriche e riferimenti
source: content/G8-riemannian-geometry/01-riemannian-metrics/02-rmet-frames.md
source_hash: "de806792"
translator: agent
reviewed_by: ""
---

Sia $x = (x^1, \dots, x^n)$ una carta su $U \subseteq M$, con i campi coordinati $\partial_i = \frac{\partial}{\partial x^i}$. Su $U$ la metrica è la matrice simmetrica definita positiva $G = (g_{ij})$ con elementi lisci $g_{ij} = \langle \partial_i, \partial_j \rangle$. Allora $g = \sum_{i, j} g_{ij} \, dx^i \, dx^j$ e $\langle X, Y \rangle = \sum_{i, j} g_{ij} X^i Y^j$. Se $y$ è una seconda carta e $J$ è la matrice delle derivate $\frac{\partial x^i}{\partial y^j}$, allora $g$ ha nella carta $y$ la matrice
$$ \tilde{G} = J^{\mathsf T} G J . $$ {#eq:rmet-change}
Nelle coordinate polari del piano, $dx^2 + dy^2$ diventa $dr^2 + r^2 d\theta^2$.

In ogni punto i vettori $w$ con $|w| \le \rho$ formano un ellissoide, per $n = 2$ un'ellisse. Nella carta è dato da $w^{\mathsf T} G w \le \rho^2$. È grande dove la carta restringe la varietà. La @fig:rmet-ellipses disegna queste ellissi per due metriche.

::: figure fig:rmet-ellipses {fig=g8-rmet-ellipses width=0.95}
Le palle $|w| \le 0.2$ negli spazi tangenti, disegnate in due carte. (a) La sfera unitaria in longitudine $u$ e latitudine $v$, con $g = \cos^2 v \, du^2 + dv^2$. (b) Il semipiano con $g = \frac{dx^2 + dy^2}{y^2}$, dove le palle sono dischi di raggio $0.2 y$.
:::

## Riferimenti ortonormali

I campi coordinati raramente sono ortonormali.

::: definition def:rmet-frame (Riferimento ortonormale)
Un **riferimento ortonormale** su un insieme aperto $U \subseteq M$ è una famiglia di campi vettoriali lisci $E_1, \dots, E_n$ su $U$ tale che $E_1(p), \dots, E_n(p)$ è una base ortonormale di $T_pM$ per ogni $p \in U$.
:::

::: proposition prop:rmet-frames (Esistenza locale di riferimenti ortonormali)
Ogni punto di $M$ ha un intorno con un riferimento ortonormale. Più precisamente, siano $X_1, \dots, X_n$ campi lisci su $U$ che costituiscono una base di $T_pM$ in ogni $p \in U$. Allora esiste un unico riferimento ortonormale $E_1, \dots, E_n$ su $U$ tale che ogni $E_k$ è una combinazione di $X_1, \dots, X_k$ con coefficiente positivo di $X_k$.
:::

::: proof
Usiamo il metodo di Gram-Schmidt in ogni punto. Poni
$$ V_k = X_k - \sum_{i < k} \langle X_k, E_i \rangle E_i , \qquad E_k = \frac{V_k}{|V_k|} , \qquad k = 1, \dots, n . $$
Se $E_1, \dots, E_{k-1}$ sono lisci, allora anche $V_k$ lo è. Non è $0$ in nessun punto, poiché $X_k$ non appartiene allo spazio generato da $X_1, \dots, X_{k-1}$. Quindi $|V_k|$ è una funzione liscia positiva, e $E_k$ è liscio. In ogni punto $E_k$ è il versore nello spazio generato da $X_1, \dots, X_k$ che è ortogonale a $X_1, \dots, X_{k-1}$ e ha coefficiente positivo di $X_k$. Questo dimostra l'unicità. Per la prima affermazione prendi i campi coordinati.
:::

Il coriferimento duale è la famiglia dei campi covettoriali $\omega^1, \dots, \omega^n$ con $\omega^i(E_j) = \delta^i_j$. Inserendo gli $E_j$ si vede che $g = \sum_i \omega^i \otimes \omega^i$ e $X = \sum_i \langle X, E_i \rangle E_i$. Viceversa, quando $g$ è una somma di quadrati di $n$ campi covettoriali, questi formano un coriferimento ortonormale.

::: example ex:rmet-polar-frame (Un riferimento che non è un riferimento coordinato)
Sul piano privato del punto $0$, $g = dr^2 + (r \, d\theta)^2$. Quindi $\omega^1 = dr$, $\omega^2 = r \, d\theta$ è un coriferimento ortonormale, con il riferimento $E_1 = \partial_r$, $E_2 = \frac1r \partial_\theta$. Se $E_1, E_2$ fossero i campi coordinati di una carta $(y^1, y^2)$, allora $\omega^2 = dy^2$ avrebbe $d\omega^2 = 0$. Ma $d(r \, d\theta) = dr \wedge d\theta \ne 0$.
:::

Una carta con campi coordinati ortonormali esiste solo se la metrica è piatta, poiché allora $g = \sum_i (dx^i)^2$.

## Vettori e covettori

La metrica identifica $T_pM$ con $T_p^*M$: un vettore $v$ dà il covettore $v^\flat = \langle v, \cdot \rangle$, e un covettore $\omega$ dà il vettore $\omega^\sharp$ con $\langle \omega^\sharp, w \rangle = \omega(w)$. In una carta questo è la moltiplicazione per $G$ e per $G^{-1} = (g^{ij})$ (@eq:tlie-musical). In un riferimento ortonormale $E_i^\flat = \omega^i$, quindi $v$ e $v^\flat$ hanno le stesse componenti.

Il gradiente $\nabla f = (df)^\sharp$ (@def:tlie-gradient) è $\sum_i (E_i f) E_i$ in un riferimento ortonormale.

::: pitfall
Le componenti $X^i$ in una carta e le componenti $\langle X, E_i \rangle$ in un riferimento ortonormale sono componenti diverse di uno stesso vettore. La lunghezza è la radice della somma dei loro quadrati solo per la seconda.
:::

## Isometrie locali

Un'isometria locale $F \colon (M, g) \to (N, h)$ soddisfa $F^*h = g$ (@def:tlie-isometry). In altre parole, $dF_p$ manda una base ortonormale di $T_pM$ in una base ortonormale di $T_{F(p)}N$, per ogni $p$. Per le superfici in $\mathbb{R}^3$ questa è la definizione di G3.

Un'isometria locale conserva la lunghezza di ogni curva, quindi $d_h(F(p), F(q)) \le d_g(p, q)$. Un'isometria conserva la distanza, poiché la sua inversa soddisfa la stessa disuguaglianza. Un'isometria locale può accorciare le distanze: l'applicazione $t \mapsto (\cos t, \sin t)$ da $\mathbb{R}$ sulla circonferenza unitaria manda $0$ e $2\pi$ nello stesso punto.

::: check chk:rmet-frames
1. La metrica su un insieme aperto del piano è $dx^2 + 2x \, dx \, dy + (1 + x^2) \, dy^2$. Scrivila come somma di due quadrati e trova un riferimento ortonormale.
2. Sia $g = e^{2x}(dx^2 + dy^2)$. Calcola $|\nabla x|$.
:::
