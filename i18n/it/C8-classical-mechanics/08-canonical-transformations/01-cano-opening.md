---
title: Cambiamento di coordinate nello spazio delle fasi
source: content/C8-classical-mechanics/08-canonical-transformations/01-cano-opening.md
source_hash: "b74b3aac"
translator: agent
reviewed_by: ""
---

Siano $q = (q^1, \dots, q^n)$ e $p = (p_1, \dots, p_n)$ le coordinate naturali di $T^*Q$. La forma canonica è $\omega = \sum_i dq^i \wedge dp_i$ (@thm:dfm-symplectic-canonical). Il campo $X_H$ di una funzione $H$ è definito da $i_{X_H}\omega = dH$, e le sue curve integrali sono le soluzioni delle equazioni di Hamilton @eq:dfm-hamilton-equations. Quindi le equazioni dipendono dalle coordinate solo attraverso $\omega$. Un'applicazione che conserva $\omega$ deve conservare la loro forma.

## Mappe che conservano la forma

::: definition def:cano-canonical-transformation (Trasformazione canonica)
Siano $(N, \omega)$ e $(\bar{N}, \bar\omega)$ varietà simplettiche (@def:dfm-symplectic-form) della stessa dimensione $2n$. Un'applicazione liscia $\Phi \colon N \to \bar{N}$ è una **trasformazione canonica**, o applicazione canonica, se
$$ \Phi^*\bar\omega = \omega . $$ {#eq:cano-canonical}
:::

Questo è il significato della parola in questo capitolo. Alcuni testi ammettono anche $\Phi^*\bar\omega = c\,\omega$ con una costante $c \ne 0$, e alcuni ammettono $\Phi$ dipendente da $t$. Il Capitolo 9 tratta le applicazioni dipendenti dal tempo.

Un'applicazione canonica è un [[local-diffeomorphism|diffeomorfismo locale]]. Infatti se $d\Phi_z(v) = 0$, allora $\omega_z(v, w) = \bar\omega(d\Phi_z v, d\Phi_z w) = 0$ per ogni $w$, e quindi $v = 0$. Ma può non essere iniettiva, come mostrerà l'@ex:cano-polar. Le composizioni di applicazioni canoniche sono canoniche, e anche l'inversa di un diffeomorfismo canonico lo è, poiché $(\Psi \circ \Phi)^* = \Phi^*\Psi^*$.

::: definition def:cano-canonical-coordinates (Coordinate canoniche)
Le **coordinate canoniche** su un aperto $U$ di una varietà simplettica di dimensione $2n$ sono una carta $(q^1, \dots, q^n, p_1, \dots, p_n)$ su $U$ con $\omega = \sum_i dq^i \wedge dp_i$ su $U$.
:::

In altre parole, la carta è un'applicazione canonica in $\mathbb{R}^{2n}$ con la sua forma standard. Le coordinate naturali di $T^*Q$ sono coordinate canoniche, per ogni carta di $Q$. Ce ne sono molte altre.

::: example ex:cano-shears (Colpi e derive)
Sia $U$ una funzione liscia su un aperto $W \subseteq \mathbb{R}^n$, sia $T$ una funzione liscia su $\mathbb{R}^n$ e sia $a \in \mathbb{R}$. Il colpo $K_a$ su $W \times \mathbb{R}^n$ e la deriva $L_a$ su $\mathbb{R}^n \times \mathbb{R}^n$ sono
$$ K_a(q, p) = \bigl( q, \; p - a\nabla U(q) \bigr) , \qquad L_a(q, p) = \bigl( q + a\nabla T(p), \; p \bigr) . $$ {#eq:cano-shears}
Tutte e due sono canoniche. Per il colpo,
$$ \sum_i dq^i \wedge d\Bigl( p_i - a\frac{\partial U}{\partial q^i} \Bigr) = \omega - a\sum_{i, j} \frac{\partial^2U}{\partial q^i\,\partial q^j}\,dq^i \wedge dq^j = \omega , $$
poiché le derivate seconde sono simmetriche in $i$ e $j$ e il prodotto esterno è antisimmetrico. La deriva è analoga. Un colpo modifica tutti i momenti di una quantità che dipende solo dalla posizione, e può essere arbitrariamente non lineare.
:::

## Mappe lineari

Per le applicazioni lineari la condizione diventa una condizione su una matrice. Scrivi $z = (q, p)$ per una colonna di lunghezza $2n$ e poni
$$ J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix} , \qquad J^{\mathsf T} = J^{-1} = -J . $$ {#eq:cano-j}
Allora $\omega(u, w) = u^{\mathsf T}Jw$ e $X_H = J\nabla H$, come nella @def:lyap-hamiltonian.

::: proposition prop:cano-linear (Mappe canoniche lineari)
Per una matrice reale $P$ di dimensione $2n \times 2n$ le seguenti condizioni sono equivalenti:

1. l'applicazione $z \mapsto Pz$ di $\mathbb{R}^{2n}$ è canonica;
2. $P^{\mathsf T}JP = J$;
3. $PJP^{\mathsf T} = J$.

In tal caso $P^{-1} = -JP^{\mathsf T}J$ e $\det P = 1$. Per $n = 1$ la condizione $\det P = 1$ è anche sufficiente.
:::

::: lean prop:cano-linear
:::

Lo dimostri nell'@exr:cano-linear. Per $n \ge 2$ il determinante non decide: $\operatorname{diag}(2, \frac12, 1, 1)$ nell'ordine $(q^1, q^2, p_1, p_2)$ ha determinante $1$, ma trasforma $dq^1 \wedge dp_1$ in $2\,dq^1 \wedge dp_1$. Nella Mathlib di Lean la matrice `Matrix.J` è $-J$. Le condizioni 2 e 3 per $-J$ e per $J$ coincidono.

La @fig:cano-linear mostra tre applicazioni canoniche lineari del piano.

::: figure fig:cano-linear {fig=c8-cano-linear width=1.0}
Il quadrato unitario (tratteggiato) e la sua immagine secondo tre applicazioni canoniche lineari del piano. (a) Il taglio $(q + \frac35p, p)$, una deriva. (b) La rotazione di $35$ gradi. (c) La compressione $(\frac32q, \frac23p)$. Ogni immagine ha area $1$.
:::

## I campi procedono insieme

::: proposition prop:cano-fields (Mappe canoniche e campi hamiltoniani)
Sia $\Phi \colon N \to \bar{N}$ un'applicazione liscia tra varietà simplettiche della stessa dimensione. Allora $\Phi$ è canonica se e solo se per ogni $H$ liscia su $\bar{N}$ il campo $X_{H \circ \Phi}$ su $N$ è correlato a $X_H$ con $\Phi$:
$$ d\Phi_z\bigl( X_{H \circ \Phi}(z) \bigr) = X_H(\Phi(z)) , \qquad z \in N . $$ {#eq:cano-fields}
:::

::: proof
Per ogni $z \in N$ e $w \in T_zN$, la regola della catena dà
$$ \omega\bigl( X_{H \circ \Phi}, w \bigr) = d(H \circ \Phi)(w) = dH(d\Phi\,w) = \bar\omega\bigl( X_H, d\Phi\,w \bigr) . $$ {#eq:cano-fields-proof}
Sia $\Phi$ canonica. Il primo membro è $\bar\omega(d\Phi X_{H \circ \Phi}, d\Phi\,w)$. Poiché $d\Phi_z$ è un isomorfismo, $d\Phi\,w$ assume tutti i valori, e $\bar\omega$ è non degenere. Quindi l'@eq:cano-fields vale.

Ora supponi che l'@eq:cano-fields valga per ogni $H$. Ogni covettore in $\Phi(z)$ è un qualche $dH$, quindi ogni vettore tangente in $\Phi(z)$ è un qualche $X_H(\Phi(z))$. Quindi $d\Phi_z$ è suriettiva, ed è un isomorfismo, poiché le dimensioni coincidono. Per l'@eq:cano-fields i vettori $X_{H \circ \Phi}(z)$ riempiono allora $T_zN$. Con l'@eq:cano-fields, @eq:cano-fields-proof diventa $\omega(v, w) = \bar\omega(d\Phi\,v, d\Phi\,w)$ per $v = X_{H \circ \Phi}(z)$. Questi sono tutti i possibili $v$, quindi $\Phi^*\bar\omega = \omega$.
:::

Per la @prop:vff-related-flows una $\Phi$ canonica trasforma ogni soluzione di $H \circ \Phi$ in una soluzione di $H$. In pratica: scrivi la vecchia funzione $H$ nelle nuove coordinate canoniche, e le equazioni di Hamilton valgono in esse.

::: pitfall pit:cano-one-hamiltonian (Una sola hamiltoniana non basta)
Sia $H = \frac12(q^2 + p^2)$. L'applicazione $\Phi(z) = 2z$ commuta con le rotazioni, quindi trasforma soluzioni di $H$ in soluzioni di $H$. Ma $\Phi^*\omega = 4\omega$, e $\Phi$ non è canonica. Un'applicazione canonica deve conservare la forma delle equazioni per ogni $H$.
:::

## Coordinate polari per l'oscillatore

::: example ex:cano-polar (L'angolo e l'area)
Su $\mathbb{R} \times (0, \infty)$ con le coordinate $(\varphi, I)$ e la forma $d\varphi \wedge dI$ poni
$$ \Phi(\varphi, I) = (q, p) = \bigl( \sqrt{2I}\sin\varphi, \; \sqrt{2I}\cos\varphi \bigr) . $$ {#eq:cano-polar}
Allora
$$ dq \wedge dp = \Bigl( \sqrt{2I}\cos\varphi \cdot \frac{\cos\varphi}{\sqrt{2I}} + \frac{\sin\varphi}{\sqrt{2I}} \cdot \sqrt{2I}\sin\varphi \Bigr) d\varphi \wedge dI = d\varphi \wedge dI . $$
Quindi $\Phi$ è canonica, con $\varphi$ al posto della posizione e $I$ al posto del momento. La funzione $H = \frac12(q^2 + p^2)$ diventa $H \circ \Phi = I$, e le equazioni sono $\varphi' = 1$, $I' = 0$. Il moto è $q = \sqrt{2I}\sin(t + \varphi_0)$, $p = \sqrt{2I}\cos(t + \varphi_0)$.

Quattro osservazioni riguardano questo esempio.

- L'angolo $\varphi$ è misurato dall'asse $p$ nel verso del moto, cioè in senso orario. Con l'angolo antiorario $\theta$ dall'asse $q$ ottieni $dq \wedge dp = dI \wedge d\theta$. Allora $I$ occupa il posto della posizione.
- Le coordinate polari abituali non sono canoniche: $dq \wedge dp = r\,dr \wedge d\theta$.
- L'applicazione $\Phi$ non è iniettiva, poiché $\varphi$ e $\varphi + 2\pi$ danno lo stesso punto. Se $\varphi$ è un angolo in $S^1$, allora $\Phi$ è un diffeomorfismo sul piano senza l'origine. Nell'origine queste coordinate non esistono.
- La forma $p\,dq$ non è conservata. Un calcolo dà $p\,dq - I\,d\varphi = d\bigl( \frac12I\sin 2\varphi \bigr)$, e la derivata di questa è $0$, come deve essere.
:::

La circonferenza dell'energia $I$ racchiude l'area $2\pi I$. Il Capitolo 10 definisce una simile coppia per ogni sistema integrabile.

::: check chk:cano-opening
1. Per quali $a, b, c, d$ l'applicazione $(q, p) \mapsto (aq + bp, cq + dp)$ è canonica?
2. Trova una funzione $\bar{q}(q, p)$ per $p > 0$ tale che $(\bar{q}, \bar{p})$ con $\bar{p} = \frac12p^2$ siano coordinate canoniche. Quali sono le equazioni di una particella libera con $H = \frac12p^2$ in queste coordinate?
3. Sia $\Phi^*\bar\omega = c\,\omega$ con una costante $c \ne 0$. Quale multiplo di $H \circ \Phi$ ha un campo che è $\Phi$-correlato a $X_H$?
:::
