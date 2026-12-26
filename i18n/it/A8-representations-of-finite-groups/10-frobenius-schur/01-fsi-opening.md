---
title: Quali rappresentazioni sono reali
source: content/A8-representations-of-finite-groups/10-frobenius-schur/01-fsi-opening.md
source_hash: "397a21cd"
translator: agent
reviewed_by: ""
---

## Due gruppi con la stessa tabella

Supponiamo che $D_4$ agisca sul quadrato con vertici $(\pm 1, 0)$ e $(0, \pm 1)$, come nella @sec:rgal-examples. La rotazione $r$ e la riflessione $s$ agiscono tramite le matrici reali
$$ \rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}. $$
Il carattere è $\psi = (2, -2, 0, 0, 0)$ sulle classi di $1$, $r^2$, $r$, $s$ e $rs$. Il gruppo dei quaternioni $Q_8$ ha una rappresentazione di grado $2$ con le matrici
$$ \sigma(i) = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \qquad \sigma(j) = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad \sigma(k) = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}. $$
Il suo carattere è $(2, -2, 0, 0, 0)$ sulle classi di $1$, $-1$, $i$, $j$ e $k$. Con la corrispondenza della @prop:ctab-d4-q8 i due caratteri coincidono. La @fig:fsi-opening mostra i due gruppi affiancati.

Un cambio di base può rendere reali le matrici di $\sigma$? Supponiamo che tutte le $P\sigma(g)P^{-1}$ siano reali. Facendo la media di un prodotto scalare reale come nel @thm:msk-invariant-inner-product, possiamo supporre che appartengano al gruppo ortogonale $O(2)$. Le sei matrici $\pm\sigma(i)$, $\pm\sigma(j)$, $\pm\sigma(k)$ sono distinte e hanno ordine $4$, quindi $O(2)$ conterrebbe sei elementi di ordine $4$. Un elemento di $O(2)$ con determinante $-1$ è una riflessione, di ordine $2$. Un elemento con determinante $1$ è una rotazione, e solo le rotazioni di $\pm \pi/2$ hanno ordine $4$. Quindi $O(2)$ ha esattamente due elementi di ordine $4$, una contraddizione. Dunque nessuna base rende $\sigma$ reale.

La tabella non può cogliere questa differenza, ma un conteggio dei quadrati sì. In $D_4$ gli elementi con $x^2 = 1$ sono $1$, $r^2$ e le quattro riflessioni. In $Q_8$ sono $1$ e $-1$. La @sec:fsi-square-roots mette in relazione questi conteggi con i tipi.

## Tre tipi

Una rappresentazione con matrici reali ha un carattere a valori reali. Il viceversa non vale per $Q_8$, quindi ci sono tre casi.

::: definition def:fsi-type (Tipo reale, complesso e quaternionico)
Sia $V$ una rappresentazione irriducibile di $G$ su $\mathbb{C}$ con carattere $\chi$.

1. $V$ ha **tipo reale** se esiste una base di $V$ tale che tutte le matrici $\rho(g)$ siano reali.
2. $V$ ha **tipo complesso** se $\chi$ non è a valori reali.
3. $V$ ha **tipo quaternionico** se $\chi$ è a valori reali e $V$ non ha tipo reale.
:::

::: lean def:fsi-type
:::

Ogni rappresentazione irriducibile ha esattamente un tipo. Diciamo anche che $\chi$ ha il tipo di $V$. Il carattere banale ha tipo reale, così come ogni carattere a valori $\pm 1$. Il carattere $\psi$ di $D_4$ ha tipo reale, mentre il carattere $\psi$ di $Q_8$ ha tipo quaternionico, per il ragionamento sopra. Il nome deriva dal @thm:fsi-real-realizable: una rappresentazione di tipo quaternionico è un modulo sui quaternioni $\mathbb{H}$.

Il gruppo ciclico $C_3 = \langle g \rangle$ ha i caratteri $1$, $\chi_1$ e $\chi_2$ con $\chi_1(g) = \omega$ e $\chi_2(g) = \omega^2$, dove $\omega = e^{2\pi i/3}$. Gli ultimi due hanno tipo complesso. La loro somma è il carattere della rotazione del piano di $2\pi/3$:
$$ R = \begin{pmatrix} -\frac{1}{2} & -\frac{\sqrt 3}{2} \\ \frac{\sqrt 3}{2} & -\frac{1}{2} \end{pmatrix}, \qquad \operatorname{tr} R = -1 = \omega + \omega^2 . $$
Su $\mathbb{R}$ questa rappresentazione è irriducibile, poiché $R$ non ha autovettori reali. Su $\mathbb{C}$ si scompone nelle rette proprie di $\omega$ e $\omega^2$, come mostra la @fig:fsi-rotation. Il Capitolo 2 ha incontrato questo esempio nella @sec:msk-fields.

::: figure fig:fsi-rotation {fig=a8-fsi-rotation width=0.9}
A sinistra: la rotazione $R$ di ordine $3$ sposta ogni retta di $\mathbb{R}^2$. A destra: su $\mathbb{C}$ le rette generate da $(1, -i)$ e $(1, i)$ sono invariate, e $R$ le moltiplica per $\omega$ e $\omega^2$.
:::

Quindi una rappresentazione reale irriducibile su $\mathbb{R}$ può scomporsi su $\mathbb{C}$ in due rappresentazioni di tipo complesso. La @sec:fsi-real-algebra mostra che questo è uno dei tre casi possibili, uno per ogni tipo.

::: check chk:fsi-opening
1. Trova il tipo del carattere segno di $S_3$.
2. Dimostra che ogni elemento di ordine $4$ in $D_4$ è $r$ oppure $r^3$.
3. Sia $\chi$ di tipo complesso. Dimostra che $\overline{\chi}$ è un carattere irriducibile diverso da $\chi$.
:::
