---
title: Esercizi
source: content/A4-rings/09-pid-modules/exercises.md
source_hash: "89d24da5"
translator: agent
reviewed_by: ""
---

::: exercise exr:snf-two-by-two {level=1}
Trova la forma normale di Smith su $\mathbb{Z}$ di ciascuna matrice, e il gruppo $\mathbb{Z}^2 / N$, dove $N$ è il sottogruppo generato dalle colonne.

1. $\begin{pmatrix} 3 & 6 \\ 9 & 12 \end{pmatrix}$.
2. $\begin{pmatrix} 4 & 10 \\ 6 & 14 \end{pmatrix}$.
3. $\begin{pmatrix} 5 & 0 \\ 0 & 7 \end{pmatrix}$.
:::

::: exercise exr:snf-z4-z6-z9 {level=1}
Sia $G = \mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/9$.

1. Trova i divisori elementari e i fattori invarianti di $G$.
2. $G$ è isomorfo a $\mathbb{Z}/12 \oplus \mathbb{Z}/18$?
:::

::: exercise exr:snf-order-60 {level=1}
Elenca i gruppi abeliani di ordine $60$ a meno di isomorfismo. Dai ciascuno tramite i suoi fattori invarianti e tramite i suoi divisori elementari.
:::

::: exercise exr:snf-cyclic-sums {level=1}
Quali di questi moduli sono ciclici?

1. $\mathbb{Z}/6 \oplus \mathbb{Z}/35$ e $\mathbb{Z}/6 \oplus \mathbb{Z}/9$, su $\mathbb{Z}$.
2. $\mathbb{Q}[x]/(x^2 + 1) \oplus \mathbb{Q}[x]/(x - 1)$, su $\mathbb{Q}[x]$.
3. $\mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1)$, su $\mathbb{Q}[x]$.
:::

::: exercise exr:snf-order-360 {level=2}
Elenca i gruppi abeliani di ordine $360$ a meno di isomorfismo, tramite i loro fattori invarianti. Quanti di essi sono ciclici?
:::

::: exercise exr:snf-qx-two {level=2}
Su $\mathbb{Q}[x]$, trova la forma normale di Smith di $xI - A$ per ciascuna matrice $A$, e descrivi il modulo $V_A$ come somma diretta di moduli ciclici.

1. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
2. $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.
3. $A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$.
:::

::: exercise exr:snf-stacked-basis {level=2}
Sia $N \subseteq \mathbb{Z}^2$ il sottogruppo generato da $(3, 1)$ e $(1, 3)$. Trova basi adattate per $N \subseteq \mathbb{Z}^2$, verifica che funzionano, e trova $\mathbb{Z}^2 / N$.
:::

::: exercise exr:snf-z3-quotient {level=2}
Sia $N \subseteq \mathbb{Z}^3$ il sottogruppo generato dalle colonne di
$$ A = \begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix} . $$
Trova i fattori invarianti e i divisori elementari di $\mathbb{Z}^3 / N$, e verifica che il suo ordine è $|\det A|$.
:::

::: exercise exr:snf-index-p {level=2}
Sia $p$ un primo.

1. Dimostra che un sottogruppo $N$ di indice $p$ in $\mathbb{Z}^n$ contiene $p\mathbb{Z}^n$, e che $\mathbb{Z}^n / N \cong \mathbb{Z}/p$.
2. Dimostra che i sottogruppi di indice $p$ corrispondono ai sottospazi di dimensione $n - 1$ di $\mathbb{F}_p^n$, e che ce ne sono $(p^n - 1)/(p - 1)$.
3. Verifica il conteggio confrontandolo con la @prop:snf-sublattice-count per $n = 2$.
:::

::: exercise exr:snf-not-pid {level=2}
Su $R = \mathbb{Z}[x]$, dimostra che la matrice $\begin{pmatrix} 2 & x \end{pmatrix}$, di dimensioni $1 \times 2$, non è equivalente a una matrice $\begin{pmatrix} d & 0 \end{pmatrix}$. Quindi il @thm:snf-smith non vale su $\mathbb{Z}[x]$.
:::

::: exercise exr:snf-subgroups-q {level=3}
1. Dimostra che ogni sottogruppo di $\mathbb{Q}$ generato da un numero finito di elementi è ciclico.
2. Deduci che $\mathbb{Q}$ non è generato da un numero finito di elementi come $\mathbb{Z}$-modulo.
3. Dimostra che $\mathbb{Q}$ non ha elementi di torsione tranne $0$. Quale ipotesi del @cor:snf-torsion-free non è soddisfatta?
:::

::: exercise exr:snf-unimodular-row {level=3}
Sia $R$ un dominio a ideali principali, e siano $a_1, \dots, a_n \in R$ con massimo comune divisore $1$. Dimostra che esiste una matrice invertibile $n \times n$ su $R$ la cui prima riga sia $(a_1, \dots, a_n)$. Trova una matrice di questo tipo per $(6, 10, 15)$ su $\mathbb{Z}$.
:::

::: exercise exr:snf-hom-count {level=3}
Sia $G = \mathbb{Z}/m_1 \oplus \dots \oplus \mathbb{Z}/m_k$ e $H = \mathbb{Z}/n_1 \oplus \dots \oplus \mathbb{Z}/n_l$.

1. Dimostra che il numero di omomorfismi $G \to H$ è $\prod_{i, j} \gcd(m_i, n_j)$. Usa la @prop:modh-hom-cyclic.
2. Conta gli omomorfismi $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \to \mathbb{Z}/6 \oplus \mathbb{Z}/8$.
3. Dimostra che due gruppi abeliani finiti $G$ e $G'$ con $|\operatorname{Hom}(\mathbb{Z}/q, G)| = |\operatorname{Hom}(\mathbb{Z}/q, G')|$ per ogni potenza di primo $q$ sono isomorfi.
:::

::: exercise exr:snf-sublattice-count {level=3}
Sia $n \geq 1$.

1. Dimostra che i sottogruppi $N$ di $\mathbb{Z}^2$ con $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$ sono i nuclei degli omomorfismi suriettivi $\mathbb{Z}^2 \to \mathbb{Z}/n$, e che due di queste applicazioni hanno lo stesso nucleo esattamente quando differiscono per un automorfismo di $\mathbb{Z}/n$.
2. Dimostra che ci sono $n^2 \prod_{p \mid n} (1 - 1/p^2)$ omomorfismi suriettivi $\mathbb{Z}^2 \to \mathbb{Z}/n$.
3. Deduci che il numero di questi sottogruppi è $n \prod_{p \mid n} (1 + 1/p)$, e verifica il risultato per $n = 4$ confrontandolo con l'@ex:snf-index-four.
:::

::: exercise exr:snf-smith1861 {level=4 source=smith1861}
L'articolo di Smith [@smith1861] lavora con una matrice rettangolare di interi. Trova il punto in cui definisce gli invarianti della matrice tramite i massimi comuni divisori dei suoi minori, e quello in cui dimostra che una matrice può essere ridotta a forma diagonale. Confronta gli enunciati con il @thm:snf-smith e la @prop:snf-minors. Quali passi della dimostrazione del @thm:snf-smith sono usati nella dimostrazione di Smith?
:::

::: exercise exr:snf-frobenius1879 {level=4 source=frobenius1879}
Frobenius [@frobenius1879] tratta insieme matrici di interi e matrici a polinomi. Individua il suo nome per i fattori invarianti, e la sua dimostrazione che due matrici della stessa dimensione sono equivalenti esattamente quando hanno gli stessi fattori invarianti. Confrontala con la dimostrazione del @thm:snf-uniqueness, che usa i moduli al posto delle matrici.
:::

::: exercise exr:snf-kaplansky1949 {level=4 source=kaplansky1949}
Kaplansky [@kaplansky1949] chiama un anello commutativo $R$ un *anello a divisori elementari* quando ogni matrice su $R$ è equivalente a una matrice diagonale le cui elementi diagonali si dividono a vicenda.

1. Leggi la definizione nell'articolo, e verifica che un dominio a ideali principali è un anello a divisori elementari.
2. Un dominio è un *dominio di Bézout* quando ogni ideale generato da due elementi è principale. Dimostra che un anello a divisori elementari è un dominio di Bézout. Usa la matrice $\begin{pmatrix} a & b \end{pmatrix}$.
:::

::: exercise exr:snf-compute {level=2 compute=true}
Usa il pacchetto `examples/A4/smith`.

1. Trova la forma normale di Smith della matrice $G$, di dimensioni $6 \times 6$, con elementi $\gcd(i, j)$. Verifica che il prodotto dei fattori invarianti sia $\det G = \varphi(1)\varphi(2)\cdots\varphi(6) = 32$, dove $\varphi$ è la funzione di Eulero.
2. Fai lo stesso per la matrice $8 \times 8$ e confronta.
3. Scegli matrici $2 \times 2$ con elementi da $-10$ a $10$ in modo casuale e conserva quelle con $\det A \neq 0$. Stima la frazione di queste per cui $\mathbb{Z}^2 / A\mathbb{Z}^2$ è ciclico. Confrontala con $1/\zeta(4) = 90/\pi^4 \approx 0{,}924$, la densità delle quadruple di interi con massimo comune divisore $1$.
:::

## Parliamone

- Il teorema di struttura ha due forme, quella dei fattori invarianti e quella dei divisori elementari. Discuti con un amico quale forma rende più facile contare i gruppi di un dato ordine, e quale rende più facile leggere il numero minimo di generatori.
- La dimostrazione del @thm:snf-smith richiede solo che ogni coppia di elementi abbia un massimo comune divisore che è una loro combinazione. Rifletti su dove la dimostrazione non funzionerebbe su $\mathbb{Z}[x]$, e perché è necessaria la lunghezza $\ell(a)$.
- Su un campo ogni modulo è libero, e il teorema di struttura dice solo che uno spazio vettoriale ha una dimensione. Spiega quali nuove informazioni dà il teorema su $\mathbb{Z}$, e quali dà su $F[x]$.
- Un piccolo progetto: per ogni $n$ fino a $200$, conta i gruppi abeliani di ordine $n$, e trova l'$n$ con il maggior numero di gruppi.
