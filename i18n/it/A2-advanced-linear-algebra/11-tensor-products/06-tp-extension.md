---
title: Estensione degli scalari
source: content/A2-advanced-linear-algebra/11-tensor-products/06-tp-extension.md
source_hash: "ad7ae974"
translator: agent
reviewed_by: ""
---

La matrice reale $A = \begin{bmatrix} 0.8 & -0.6 \\ 0.5 & 0.7 \end{bmatrix}$ ha polinomio caratteristico $t^2 - 1.5t + 0.86$ e nessun autovalore reale. A1 ha trovato i suoi autovalori complessi $0.75 \pm 0.5454\,i$ facendo agire $A$ su $\mathbb{C}^2$. Per un operatore $T$ su uno spazio vettoriale reale $V$ questo non ha senso, poiché $V$ non ha vettori complessi. Il prodotto tensoriale fornisce uno spazio con vettori complessi, costruito a partire da $V$ senza scelta di base.

## La complessificazione

Il campo $\mathbb{C}$ è uno spazio vettoriale reale di dimensione 2, con base $1, i$. Quindi per uno spazio vettoriale reale $V$ è definito il prodotto tensoriale $\mathbb{C} \otimes_{\mathbb{R}} V$ su $\mathbb{R}$. È uno spazio vettoriale reale e lo rendiamo complesso. Per $z \in \mathbb{C}$ sia $m_z : \mathbb{C} \to \mathbb{C}$ l'applicazione lineare reale $w \mapsto zw$, e definiamo il prodotto di $z$ per un tensore $t$ come
$$ z \cdot t = (m_z \otimes \mathrm{id}_V)(t), \qquad \text{così che} \quad z \cdot (w \otimes v) = (zw) \otimes v. $$
Le regole della @prop:tp-map-product danno $z \cdot (z' \cdot t) = (zz') \cdot t$, e $m_{z + z'} = m_z + m_{z'}$ dà una proprietà distributiva. Per $z$ reale questo è il prodotto abituale per scalari reali.

::: definition def:tp-complexification (Complessificazione)
La **complessificazione** di uno spazio vettoriale reale $V$ è lo spazio vettoriale complesso $V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$, con il prodotto per scalari complessi qui sopra. La complessificazione di un'applicazione lineare reale $T : V \to W$ è $T_{\mathbb{C}} = \mathrm{id}_{\mathbb{C}} \otimes T : V_{\mathbb{C}} \to W_{\mathbb{C}}$.
:::

::: lean def:tp-complexification
:::

L'applicazione $T_{\mathbb{C}}$ è lineare complessa: $T_{\mathbb{C}}$ e $m_z \otimes \mathrm{id}$ commutano, perché entrambe le composizioni sono $m_z \otimes T$ per la @prop:tp-map-product.

::: proposition prop:tp-complex-basis (Vettori e basi di $V_{\mathbb{C}}$) {lean="none: this library has the complexification, but not its basis from a real basis or the matrix of the complexified map"}
Sia $V$ uno spazio vettoriale reale.

1. Ogni elemento di $V_{\mathbb{C}}$ si scrive in modo unico nella forma $1 \otimes x + i \otimes y$ con $x, y \in V$. Lo scriviamo $x + iy$.
2. Se $e_1, \dots, e_n$ è una base di $V$ su $\mathbb{R}$, allora $1 \otimes e_1, \dots, 1 \otimes e_n$ è una base di $V_{\mathbb{C}}$ su $\mathbb{C}$. Quindi $\dim_{\mathbb{C}} V_{\mathbb{C}} = \dim_{\mathbb{R}} V$.
3. Per un'applicazione lineare reale $T$, $T_{\mathbb{C}}(x + iy) = Tx + i\,Ty$, e la matrice di $T_{\mathbb{C}}$ nelle basi del punto 2 è la matrice reale di $T$.
:::

::: proof
Per il @thm:tp-basis, con la base reale $1, i$ di $\mathbb{C}$, i $2n$ tensori $1 \otimes e_k$ e $i \otimes e_k$ formano una base reale di $V_{\mathbb{C}}$. Raggruppando i termini si ottiene il punto 1. Poiché $i \otimes e_k = i \cdot (1 \otimes e_k)$, gli $1 \otimes e_k$ generano su $\mathbb{C}$, e il punto 1 mostra che sono linearmente indipendenti, il che dà il punto 2. Il punto 3 segue da $T_{\mathbb{C}}(1 \otimes e_j) = 1 \otimes Te_j$. L'@exr:tp-complexify-basis chiede i dettagli.
:::

Quindi $(\mathbb{R}^n)_{\mathbb{C}} = \mathbb{C}^n$, una matrice reale agisce su $\mathbb{C}^n$ con la stessa formula, e gli autovalori complessi di una matrice reale $A$ sono gli autovalori dell'operatore $T_{\mathbb{C}}$. Ora sono definiti per un operatore $T$ su uno spazio reale qualsiasi, senza base. Visto come spazio reale, $V_{\mathbb{C}}$ ha dimensione $2n$; questa è la restrizione degli scalari della @def:fld-restriction-of-scalars.

Lo spazio $V_{\mathbb{C}}$ ha un coniugio, $\overline{x + iy} = x - iy$. È l'applicazione $\kappa \otimes \mathrm{id}_V$, dove $\kappa(z) = \bar z$ è lineare reale su $\mathbb{C}$, quindi è lineare reale, ed è semilineare su $\mathbb{C}$: $\overline{z \cdot t} = \bar z \cdot \bar t$. Commuta con $T_{\mathbb{C}}$. Quindi se $T_{\mathbb{C}} u = \lambda u$, allora $T_{\mathbb{C}} \bar u = \bar\lambda \bar u$: gli autovalori complessi di un operatore reale vengono a coppie coniugate, come A1 ha mostrato per le matrici (@prop:eig-conjugate).

## Piani reali invarianti

Un autovettore complesso di $T_{\mathbb{C}}$ determina un piano reale che $T$ manda in sé stesso.

::: proposition prop:tp-real-plane (Il piano di un autovalore complesso) {lean="none: the proof needs the real and imaginary parts of a vector of the complexification, which this library has not stated yet"}
Sia $T$ un operatore su uno spazio vettoriale reale $V$, e sia $\lambda = a + ib$ con $b \ne 0$ un autovalore di $T_{\mathbb{C}}$ con autovettore $u = x + iy$. Allora $x$ e $y$ sono linearmente indipendenti e
$$ Tx = ax - by, \qquad Ty = bx + ay. $$ {#eq:tp-real-plane}
Quindi il piano $P$ generato da $x$ e $y$ è invariante per $T$, e la matrice di $T$ su $P$ nella base $x, y$ è $\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$.
:::

::: proof
Per la parte 3 della @prop:tp-complex-basis, $T_{\mathbb{C}} u = Tx + i\,Ty$, e $\lambda u = (ax - by) + i(bx + ay)$. Per l'unicità nella parte 1 le parti reali e le parti immaginarie coincidono, il che è l'@eq:tp-real-plane. Se $x$ e $y$ fossero dipendenti, allora $u = (s + ir) \cdot (1 \otimes w)$ per un vettore reale $w \ne 0$, quindi $1 \otimes Tw = \lambda \cdot (1 \otimes w)$; la parte immaginaria dà $bw = 0$, il che è falso.
:::

Questa è la fonte dei piani invarianti della @prop:inv-real-invariant. Scriviamo $\lambda = r(\cos\theta + i \sin\theta)$ con $r = |\lambda|$. La matrice $\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$ è $r$ volte la matrice di rotazione dell'angolo $-\theta$. Quindi sul piano $P$, nelle coordinate della base $x, y$, l'operatore $T$ ruota ogni vettore dell'angolo $-\theta$ e moltiplica la sua lunghezza per $r$.

Per la matrice $A$ all'inizio della sezione, $\lambda = 0.75 + 0.5454\,i$ ha $r = \sqrt{0.86} \approx 0.927$, quindi ogni orbita $p, Ap, A^2 p, \dots$ si avvita verso 0 e ruota di $\theta \approx 36^\circ$ a ogni passo. La @fig:tp-spiral mostra un'orbita e i due vettori $x$ e $y$.

::: figure fig:tp-spiral {fig=a2-tp-spiral width=0.8}
L'orbita di $p = (1.6, 0.4)$ sotto $A = \begin{bmatrix} 0.8 & -0.6 \\ 0.5 & 0.7 \end{bmatrix}$: i punti sono $A^k p$ per $k = 0, \dots, 14$. Le frecce nere sono la parte reale $x$ e la parte immaginaria $y$ di un autovettore di $A$ per $\lambda = 0.75 + 0.5454\,i$. Nella base $x, y$ la matrice $A$ è $0.927$ volte una rotazione di circa $-36^\circ$, quindi l'orbita ruota e si riduce dello stesso fattore a ogni passo.
:::

## Altri campi

Nulla nella costruzione è specifico di $\mathbb{R}$ e $\mathbb{C}$. Per un campo $K$ che contiene $F$, come $\mathbb{Q} \subset \mathbb{R}$ o $\mathbb{F}_2 \subset \mathbb{F}_4$, lo spazio $K \otimes_F V$ è uno spazio vettoriale su $K$ con $\dim_K (K \otimes_F V) = \dim_F V$. La dimostrazione è quella della @prop:tp-complex-basis, con una base di $K$ su $F$. Questa è l'estensione degli scalari da $F$ a $K$.

::: pitfall pit:tp-base-field (Il campo sotto il segno di prodotto tensoriale conta)
Lo spazio $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ non è $\mathbb{C}$. Per il @thm:tp-basis ha base reale $1 \otimes 1$, $1 \otimes i$, $i \otimes 1$, $i \otimes i$, quindi la sua dimensione reale è 4, e come spazio complesso (rispetto al fattore sinistro) ha dimensione 2. In $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ non puoi spostare $i$ attraverso il segno $\otimes$: $i \otimes 1 \ne 1 \otimes i$. L'@exr:tp-c-tensor-c chiede di determinare cos'è $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$.
:::

::: check chk:tp-extension
1. Scrivi $(2 + i) \cdot \bigl((1 - i) \otimes e_1\bigr)$ nella forma $x + iy$ con $x, y \in \mathbb{R}^2$.
2. La matrice reale $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$ ha autovettore $u = (i\sqrt2, 1)$ per $\lambda = i\sqrt2$. Trova $x$ e $y$, e verifica l'@eq:tp-real-plane.
3. Quanto vale $\dim_{\mathbb{R}} \bigl(\mathbb{C}^2 \otimes_{\mathbb{R}} \mathbb{R}^3\bigr)$?
:::
