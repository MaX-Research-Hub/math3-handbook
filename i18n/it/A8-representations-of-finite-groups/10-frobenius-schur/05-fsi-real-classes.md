---
title: Classi reali e caratteri reali
source: content/A8-representations-of-finite-groups/10-frobenius-schur/05-fsi-real-classes.md
source_hash: "8647a3a2"
translator: agent
reviewed_by: ""
---

## Classi reali

Per la @prop:chor-basic, $\chi(g^{-1}) = \overline{\chi(g)}$, quindi un carattere è reale in $g$ quando $g$ è coniugato a $g^{-1}$.

::: definition def:fsi-real-class (Classe reale)
Un elemento $g \in G$ è un **elemento reale** se $g$ è coniugato a $g^{-1}$. Una classe di coniugio è una **classe reale** se contiene gli inversi dei suoi elementi.
:::

::: lean def:fsi-real-class
:::

Per la @sec:ctab-columns la colonna di $g^{-1}$ è la complessa coniugata della colonna di $g$, quindi una classe è reale esattamente quando la sua colonna è reale. In $S_n$ ogni classe è reale, poiché $\sigma$ e $\sigma^{-1}$ hanno lo stesso tipo di ciclo. In $A_4$ le classi di $1$ e $(1\ 2)(3\ 4)$ sono reali, mentre quelle di $(1\ 2\ 3)$ e $(1\ 3\ 2)$ sono inverse a vicenda. In $C_7$ solo la classe di $1$ è reale (@fig:fsi-real-classes).

::: figure fig:fsi-real-classes {fig=a8-fsi-real-classes width=0.95}
L'applicazione $C \mapsto C^{-1}$ sulle classi. A sinistra: $A_4$, dove fissa le classi di $1$ e $(1\ 2)(3\ 4)$ e scambia le due classi di $3$-cicli. A destra: $C_7$, dove fissa solo $1$ e scambia $g^k$ con $g^{7 - k}$.
:::

In $A_4$ ci sono due classi reali e due caratteri a valori reali, $1$ e $\psi$. In $C_7$ c'è una classe reale e un carattere a valori reali. Non è un caso.

::: proposition prop:fsi-real-count (Caratteri reali e classi reali) {lean="none: the proof needs Brauer's permutation lemma on the character table, which is left to a later pass"}
Il numero di caratteri irriducibili a valori reali di $G$ è il numero di classi reali di $G$.
:::

::: proof
Siano $\chi_1, \dots, \chi_r$ i caratteri irriducibili e $g_1, \dots, g_r$ rappresentanti delle classi, e sia $X$ la tabella, con $X_{st} = \chi_s(g_t)$. La coniugazione complessa permuta le righe: $\overline{\chi_s}$ è un carattere irriducibile, quindi $\overline{\chi_s} = \chi_{\alpha(s)}$ per una permutazione $\alpha$. Permuta anche le colonne: $\overline{\chi(g_t)} = \chi(g_t^{-1}) = \chi(g_{\beta(t)})$, dove $g_{\beta(t)}$ è il rappresentante della classe di $g_t^{-1}$. Siano $P$ e $Q$ le matrici di permutazione di $\alpha$ e $\beta$, in modo che la riga $s$ di $PX$ sia la riga $\alpha(s)$ di $X$, e la colonna $t$ di $XQ$ sia la colonna $\beta(t)$ di $X$. Allora
$$ \overline{X} = PX = XQ . $$
Le righe di $X$ sono linearmente indipendenti per il @thm:chor-orthogonality, quindi $X$ è invertibile, e $P = XQX^{-1}$. Matrici simili hanno la stessa traccia. La traccia di $P$ è il numero di $s$ tali che $\alpha(s) = s$, cioè il numero di $\chi_s$ a valori reali. La traccia di $Q$ è il numero di classi reali.
:::

Questo ragionamento è il **lemma di permutazione di Brauer**. Se permutando le righe di una matrice invertibile secondo $\alpha$ si ottiene la stessa matrice che si ottiene permutando le colonne secondo $\beta$, allora $\alpha$ e $\beta$ fissano lo stesso numero di punti. La @fig:fsi-conjugation mostra le due permutazioni per $A_4$. La proposizione non dà una corrispondenza tra caratteri e classi.

::: figure fig:fsi-conjugation {fig=a8-fsi-conjugation width=0.85}
La coniugazione complessa sulla tabella di $A_4$ scambia le righe $\chi_2$, $\chi_3$ e le colonne di $(1\ 2\ 3)$, $(1\ 3\ 2)$. Ognuna delle due permutazioni ha due punti fissi.
:::

## Gruppi di ordine dispari

::: corollary cor:fsi-odd-order (Gruppi di ordine dispari) {lean="none: the proof rests on the count of the real valued irreducible characters by the real classes, which is left to a later pass"}
Sia $|G|$ dispari. Allora il carattere banale è l'unico carattere irriducibile a valori reali di $G$. Ogni altro carattere irriducibile ha tipo complesso.
:::

::: proof
Sia $g$ reale, con $hgh^{-1} = g^{-1}$. Allora $h^2 g h^{-2} = g$, quindi $h^2$ commuta con $g$. L'ordine $m$ di $h$ è dispari, quindi anche $h = (h^2)^{(m + 1)/2}$ commuta con $g$. Dunque $g = hgh^{-1} = g^{-1}$ e $g^2 = 1$. Poiché $|G|$ è dispari, $g = 1$. Quindi la classe di $1$ è l'unica classe reale e per la @prop:fsi-real-count il carattere banale è l'unico carattere irriducibile a valori reali.
:::

Quindi gli altri caratteri irriducibili vengono a coppie $\chi \ne \overline{\chi}$, e il numero di classi è dispari. L'@exr:fsi-odd-squares fornisce una seconda dimostrazione con l'indicatore.

::: check chk:fsi-real-classes
1. Dimostra che ogni classe di $D_4$ e di $Q_8$ è reale.
2. Trova le classi reali e i caratteri a valori reali di $C_6$.
3. Quanti caratteri irriducibili a valori reali ha un gruppo di ordine $15$?
:::
