---
title: Estensione degli scalari
source: content/A6-modules/05-tensor-modules/05-tnsm-scalars.md
source_hash: "9a99423d"
translator: agent
reviewed_by: ""
---

## Un modulo su un anello più grande

Per leggere una matrice a coefficienti interi modulo $p$, o una matrice reale su $\mathbb{C}$, si applica ai suoi elementi un omomorfismo di anelli $R \to S$. Il prodotto tensoriale fa questo per ogni modulo.

Sia $\varphi : R \to S$ un omomorfismo di anelli commutativi. Allora $S$ è un $R$-modulo tramite $r \cdot s = \varphi(r)s$. Per un $R$-modulo $M$ e $s' \in S$, l'applicazione bilineare $(s, m) \mapsto s's \otimes m$ induce un'applicazione additiva $t \mapsto s't$ su $S \otimes_R M$ (@thm:tnsm-universal). Gli assiomi del modulo valgono sui tensori puri, che generano $S \otimes_R M$ (@sec:tnsm-construction), quindi valgono ovunque.

::: definition def:tnsm-extension-of-scalars (Estensione degli scalari)
Sia $\varphi : R \to S$ un omomorfismo di anelli commutativi e sia $M$ un $R$-modulo. L'$S$-modulo $S \otimes_R M$, con $s'(s \otimes m) = s's \otimes m$, è l'**estensione degli scalari** di $M$ lungo $\varphi$. Si chiama anche **cambiamento di base** di $M$ a $S$. Per un'applicazione $R$-lineare $f : M \to N$, il cambiamento di base di $f$ è l'applicazione
$$ \mathrm{id}_S \otimes f : S \otimes_R M \to S \otimes_R N, \qquad s \otimes m \mapsto s \otimes f(m) . $$
:::

::: lean def:tnsm-extension-of-scalars
:::

L'applicazione $\mathrm{id}_S \otimes f$ è $S$-lineare, poiché manda $s's \otimes m$ in $s's \otimes f(m)$. L'applicazione $m \mapsto 1 \otimes m$ non è necessariamente iniettiva: per un gruppo abeliano finito $M$, la @prop:tnsm-q-torsion dà $\mathbb{Q} \otimes_{\mathbb{Z}} M = 0$.

## Moduli liberi e matrici

Per il @thm:tnsm-free, il cambiamento di base manda moduli liberi in moduli liberi dello stesso rango:
$$ S \otimes_R R^n \cong S^n, \qquad s \otimes (r_1, \dots, r_n) \mapsto (s\varphi(r_1), \dots, s\varphi(r_n)) . $$ {#eq:tnsm-base-change-free}
Questa applicazione $S$-lineare manda $1 \otimes e_j$ in $e_j$, quindi gli elementi $1 \otimes e_j$ formano una base su $S$.

Sia $f : R^n \to R^m$ con matrice $A = [a_{ij}]$. Allora
$$ (\mathrm{id}_S \otimes f)(1 \otimes e_j) = 1 \otimes \sum_i a_{ij} e_i = \sum_i \varphi(a_{ij}) (1 \otimes e_i) . $$
Quindi il cambiamento di base di $f$ ha matrice $\varphi(A) = [\varphi(a_{ij})]$: il cambiamento di base applica $\varphi$ a ogni elemento. Poiché $\varphi$ è un omomorfismo di anelli, $\varphi(AB) = \varphi(A)\varphi(B)$ e $\det \varphi(A) = \varphi(\det A)$.

::: example ex:tnsm-base-change-matrix (Una matrice a coefficienti interi modulo p)
Sia $A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$ su $\mathbb{Z}$. La sua forma normale di Smith è $\operatorname{diag}(1, 5)$, quindi il suo conucleo è $\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/5$. Poiché $\det A = 5$, il cambiamento di base di $A$ a $\mathbb{Q}$, o a $\mathbb{F}_p$ con $p \neq 5$, è invertibile. Su $\mathbb{F}_5$ il nucleo è generato da $(1, 3)$, poiché $2 + 3$ e $1 + 9$ sono $0$ modulo $5$.

Il cambiamento di base conserva i conuclei (@thm:tnsm-right-exact): il conucleo di $\varphi(A)$ è $\mathbb{F}_p \otimes \mathbb{Z}/5 \cong \mathbb{Z}/\gcd(p, 5)$ per la @prop:tnsm-cyclic-groups. Questo conucleo è $\mathbb{F}_5$ per $p = 5$ e $0$ altrimenti. Il cambiamento di base non conserva i nuclei: $A$ è iniettiva su $\mathbb{Z}$, ma non su $\mathbb{F}_5$.
:::

## Complessificazione

Su un campo, la @def:tnsm-tensor-product coincide con il prodotto tensoriale di spazi vettoriali (@thm:tp-universal, @thm:tnsm-universal). Quindi la complessificazione $V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$ di A2 (@def:tp-complexification) è un cambiamento di base lungo $\mathbb{R} \to \mathbb{C}$, con la regola matriciale della @prop:tp-complex-basis. Per esempio, la rotazione $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ non ha autovalori reali, ma su $\mathbb{C}$ ha gli autovettori $(1, -i)$ per $i$ e $(1, i)$ per $-i$.

## Gli interi gaussiani modulo p

Gli interi gaussiani $\mathbb{Z}[i]$ formano un $\mathbb{Z}$-modulo libero con base $1, i$. Per il @thm:tnsm-quotient,
$$ \mathbb{Z}[i] \otimes_{\mathbb{Z}} \mathbb{Z}/p \cong \mathbb{Z}[i]/p\mathbb{Z}[i] . $$
Per l'@eq:tnsm-base-change-free questo è $\mathbb{F}_p^2$ per ogni primo $p$. Come anello dipende da $p$. Poiché $\mathbb{Z}[i] \cong \mathbb{Z}[x]/(x^2 + 1)$ (@ex:rquo-integer-adjoin), il ragionamento dell'@ex:rquo-two-steps dà
$$ \mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1) . $$
Quindi l'anello dipende da come si scompone $x^2 + 1$ su $\mathbb{F}_p$, come mostra la @fig:tnsm-scalars.

::: example ex:tnsm-gaussian-mod-p (Tre anelli sullo stesso spazio vettoriale)
1. Per $p = 2$, $x^2 + 1 = (x + 1)^2$. Quindi $1 + i \neq 0$ è un [[nilpotent-element|elemento nilpotente]]: $(1 + i)^2 = 2i = 0$ (@ex:rquo-f2-not-field).
2. Per $p = 3$, $x^2 + 1$ non ha radici in $\mathbb{F}_3$, quindi $\mathbb{Z}[i]/(3) \cong \mathbb{F}_9$ è un campo (@ex:rquo-f9).
3. Per $p = 5$, $x^2 + 1 = (x - 2)(x + 2)$. Per il teorema cinese dei resti (@thm:rcrt-crt),
$$ \mathbb{Z}[i]/(5) \cong \mathbb{F}_5 \times \mathbb{F}_5, \qquad a + bi \mapsto (a + 2b, \ a - 2b) , $$
dove $i$ va alle radici quadrate $2$ e $-2$ di $-1$. Gli [[idempotent-element|idempotenti]] $e = 3 + 4i$ e $1 - e = 3 + i$ vanno in $(1, 0)$ e $(0, 1)$.
:::

::: figure fig:tnsm-scalars {fig=a6-tnsm-scalars width=0.9}
Gli elementi $a + bi$ di $\mathbb{Z}[i]/(p)$ per $p = 2, 3, 5$, con $a$ in orizzontale e $b$ in verticale; il punto $0$ è vuoto e gli elementi invertibili sono neri. (a) Il nilpotente $1 + i$. (b) Tutti e otto gli elementi non nulli sono invertibili, poiché $\mathbb{Z}[i]/(3)$ è un campo. (c) Gli elementi non nulli che non sono invertibili stanno sulle rette $a + 2b = 0$ e $a - 2b = 0$, i multipli di $1 - e$ e di $e$; gli altri $16 = 4 \cdot 4$ punti sono gli elementi invertibili di $\mathbb{F}_5 \times \mathbb{F}_5$.
:::

La @sec:tnsm-algebras spiega questo prodotto, e la @sec:tnsm-fields sostituisce $\mathbb{F}_p$ con un campo $L$.

::: check chk:tnsm-scalars
1. Trova il cambiamento di base del $\mathbb{Z}$-modulo $\mathbb{Z}/6 \oplus \mathbb{Z}$ a $\mathbb{Q}$ e a $\mathbb{F}_3$.
2. Per quali primi $p$ il cambiamento di base di $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ a $\mathbb{F}_p$ è invertibile?
3. In $\mathbb{Z}[i]/(5)$, trova le immagini di $2 + i$ e $2 - i$ in $\mathbb{F}_5 \times \mathbb{F}_5$, e spiega perché il loro prodotto è $0$.
:::
