---
title: L'aggiunta
source: content/A2-advanced-linear-algebra/08-complex-inner-products/04-cip-adjoint.md
source_hash: "5063e423"
translator: agent
reviewed_by: ""
---

Per una matrice complessa $A$, l'@eq:cip-move sposta $A$ da un argomento all'altro del prodotto scalare: $\langle Az, w \rangle = \langle z, A^*w \rangle$. Questa sezione fa lo stesso per un'applicazione lineare $T : V \to W$ tra spazi vettoriali complessi con prodotto scalare di dimensione finita. L'aggiunta $T^*$ ritorna da $W$ a $V$, e in basi ortonormali la sua matrice è la trasposta coniugata. Il resto del capitolo, e il Capitolo 9, classificano gli operatori in base al modo in cui $T$ e $T^*$ sono correlati.

## Esistenza

Fissiamo $w$ in $W$. L'applicazione $v \mapsto \langle w, Tv \rangle$ è un funzionale lineare su $V$, poiché $T$ è lineare e il prodotto scalare è lineare nel secondo argomento. Per il @thm:cip-riesz essa ha un vettore di Riesz in $V$. Chiamiamo quel vettore $T^*w$.

::: theorem thm:cip-adjoint-exists (Esistenza dell'aggiunta)
Siano $V$ e $W$ spazi con prodotto scalare complesso a dimensione finita e sia $T : V \to W$ lineare. Esiste un'unica applicazione $T^* : W \to V$ tale che
$$ \langle T^*w, v \rangle = \langle w, Tv \rangle \quad \text{per ogni } v \text{ in } V \text{ e } w \text{ in } W . $$ {#eq:cip-adjoint}
L'applicazione $T^*$ è lineare.
:::

::: proof
Per ogni $w$, il vettore di Riesz di $v \mapsto \langle w, Tv \rangle$ è l'unico vettore che l'@eq:cip-adjoint ammette per $T^*w$. Quindi $T^*$ esiste ed è unica. Per la linearità, prendiamo $w_1$, $w_2$ in $W$ e uno scalare $c$. Per ogni $v$,
$$ \langle T^*(w_1 + cw_2), v \rangle = \langle w_1 + cw_2, Tv \rangle = \langle w_1, Tv \rangle + \overline{c}\,\langle w_2, Tv \rangle = \langle T^*w_1 + cT^*w_2, v \rangle . $$
I due coniugati del primo argomento si compensano. Quindi $T^*(w_1 + cw_2) = T^*w_1 + cT^*w_2$.
:::

::: lean thm:cip-adjoint-exists
:::

::: definition def:cip-adjoint (Aggiunta)
L'applicazione $T^*$ del @thm:cip-adjoint-exists è l'**aggiunta** di $T$.
:::

::: lean def:cip-adjoint
:::

Il coniugato dell'@eq:cip-adjoint dà la stessa regola con gli argomenti scambiati: $\langle v, T^*w \rangle = \langle Tv, w \rangle$.

## La matrice dell'aggiunta

Siano $e_1, \dots, e_n$ una base ortonormale di $V$ e $f_1, \dots, f_m$ una base ortonormale di $W$. Per l'@eq:cip-coordinates, la coordinata $j$ di $Te_k$ è $\langle f_j, Te_k \rangle$, quindi la matrice $A$ di $T$ ha elementi $a_{jk} = \langle f_j, Te_k \rangle$. Allo stesso modo la matrice di $T^*$ ha elementi
$$ \langle e_j, T^*f_k \rangle = \overline{\langle T^*f_k, e_j \rangle} = \overline{\langle f_k, Te_j \rangle} = \overline{a_{kj}} . $$
Quindi la matrice di $T^*$ è $A^*$, la trasposta coniugata della matrice di $T$. Su $\mathbb{C}^n$ con la base canonica questa è di nuovo l'@eq:cip-move.

::: pitfall pit:cip-adjoint-basis (Una base non ortonormale)
La regola «aggiunta significa trasposta coniugata» vale solo in basi ortonormali. Su $\mathbb{C}^2$ prendiamo il prodotto $\langle z, w \rangle = \overline{z_1}w_1 + 2\overline{z_2}w_2$ dell'@ex:cip-weighted. Sia $Te_1 = 0$ e $Te_2 = e_1$. La trasposta coniugata suggerirebbe $T^*e_1 = e_2$, ma $\langle e_2, e_2 \rangle = 2 \neq 1 = \langle e_1, Te_2 \rangle$. Il valore corretto è $T^*e_1 = \tfrac12 e_2$. Prima passa a una base ortonormale, qui $e_1$ ed $e_2/\sqrt2$.
:::

## Regole

L'aggiunta obbedisce alle regole della trasposta coniugata:
$$ (S + T)^* = S^* + T^*, \quad (cT)^* = \overline{c}\,T^*, \quad (T^*)^* = T, \quad (ST)^* = T^*S^*, \quad I^* = I . $$ {#eq:cip-adjoint-rules}
Ogni regola segue dall'unicità del @thm:cip-adjoint-exists. Per $ST$, $\langle w, STu \rangle = \langle S^*w, Tu \rangle = \langle T^*S^*w, u \rangle$, quindi $T^*S^*$ ha la proprietà che definisce $(ST)^*$. Se $T$ è invertibile, allora $T^*(T^{-1})^* = (T^{-1}T)^* = I^* = I$, quindi $(T^{-1})^* = (T^*)^{-1}$.

::: check chk:cip-adjoint-scalar
Sia $T = 3iI$ su $\mathbb{C}^n$. Trova $T^*$ e trova gli scalari $c$ per cui $(cI)^* = cI$.
:::

## Nuclei e immagini

A1 ha mostrato che lo spazio nullo di una matrice reale è il complemento ortogonale del suo spazio delle righe. L'aggiunta dà questo risultato per qualsiasi applicazione lineare $T : V \to W$. Un vettore $w$ sta in $\ker T^*$ se e solo se $\langle T^*w, v \rangle = 0$ per ogni $v$, cioè $\langle w, Tv \rangle = 0$ per ogni $v$. Quindi
$$ \ker T^* = (\operatorname{range} T)^{\perp}, \qquad \operatorname{range} T^* = (\ker T)^{\perp} , $$ {#eq:cip-kernel-range}
e le stesse due uguaglianze valgono con $T$ e $T^*$ scambiati. L'@exr:cip-kernel-range ti chiede di dimostrare la seconda uguaglianza dalla prima. La @fig:cip-adjoint-diagram disegna i quattro sottospazi per un'applicazione reale di rango 1.

::: figure fig:cip-adjoint-diagram {fig=a2-cip-adjoint-diagram width=0.95}
I quattro sottospazi dell'applicazione $T$ di $\mathbb{R}^2$ con matrice $\frac15\begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix}$ di rango 1. In $V$ la retta $\ker T$ è perpendicolare alla retta $\operatorname{range} T^*$, e in $W$ la retta $\operatorname{range} T$ è perpendicolare a $\ker T^*$. Il vettore $v = (1, 1)$ (colorato) si scompone come $v_0 + v_1$ con $v_0$ in $\ker T$ e $v_1$ in $\operatorname{range} T^*$, e $Tv = Tv_1 = (1.2, 0.6)$.
:::

Con il teorema del rango, la seconda uguaglianza mostra che $T$ e $T^*$ hanno lo stesso rango.

## Un'aggiunta su funzioni

::: example ex:cip-derivative (La derivata sui polinomi trigonometrici)
Sia $V$ il sottospazio generato dalle funzioni $e_k(x) = e^{ikx}$ per $-N \le k \le N$, con il prodotto scalare dell'@eq:cip-integral, e sia $D f = f'$. Poiché $D e_k = ik\,e_k$, l'applicazione $D$ manda $V$ in $V$. Per $f$ e $g$ in $V$, l'integrazione per parti dà
$$ \langle Df, g \rangle = \frac{1}{2\pi}\Big[\overline{f(x)}\,g(x)\Big]_0^{2\pi} - \frac{1}{2\pi}\int_0^{2\pi} \overline{f(x)}\,g'(x)\,dx = -\langle f, Dg \rangle , $$
perché $f$ e $g$ hanno gli stessi valori in $0$ e $2\pi$. Quindi $D^* = -D$. Nella base $e_{-N}, \dots, e_N$ la matrice di $D$ è diagonale con elementi $ik$, il che è coerente. L'applicazione $-iD$ soddisfa $(-iD)^* = i(-D) = -iD$, quindi coincide con la propria aggiunta. In meccanica quantistica $-iD$ è l'operatore impulso, e la @sec:cip-self-adjoint mostra perché un operatore di questo tipo ha autovalori reali.
:::

## L'aggiunta e l'applicazione duale

Il Capitolo 3 ha definito l'applicazione duale $T' : W^* \to V^*$ di un'applicazione lineare $T : V \to W$ come $T'(\psi) = \psi \circ T$ (@def:dual-map). L'aggiunta è l'applicazione duale vista attraverso la rappresentazione di Riesz. Se $\psi = \langle w, \cdot \rangle$, allora $T'(\psi)$ è $v \mapsto \langle w, Tv \rangle$, con vettore di Riesz $T^*w$. In basi duali la matrice di $T'$ è $A^{\mathsf T}$, e i coniugati di $A^*$ provengono dalle due applicazioni di Riesz, che sono semilineari.
