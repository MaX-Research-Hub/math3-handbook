---
title: Tabelle di gruppi piccoli
source: content/A8-representations-of-finite-groups/04-character-tables/04-ctab-small.md
source_hash: "14a62535"
translator: agent
reviewed_by: ""
---

## Gruppi ciclici e prodotti diretti

Sia $G = C_n = \langle g \rangle$ e $\zeta = e^{2\pi i/n}$. Ogni classe ha un solo elemento e, per il @thm:rgal-abelian-degree-one, tutti gli $n$ caratteri irriducibili sono lineari. Un carattere lineare è determinato dal suo valore in $g$, che è una radice $n$-esima dell'unità. Quindi i caratteri sono $\chi_j(g^k) = \zeta^{jk}$ per $j = 0, \dots, n - 1$, e la tabella è la matrice $(\zeta^{jk})_{j,k}$. La sua tabella pesata $U = n^{-1/2}(\zeta^{jk})$ è la matrice della trasformata di Fourier discreta.

Per un prodotto di due gruppi, la tabella è un prodotto di tabelle. Per i caratteri $\chi$ di $G$ e $\psi$ di $H$, sia $\chi \times \psi$ la funzione $(g, h) \mapsto \chi(g)\psi(h)$ su $G \times H$.

::: proposition prop:ctab-direct-product (Prodotti diretti) {lean="none: the proof needs that the products of the irreducible characters of two groups are all the irreducible characters of their direct product, which is left to a later pass"}
I caratteri irriducibili di $G \times H$ sono i $\chi \times \psi$ con $\chi \in \operatorname{Irr}(G)$ e $\psi \in \operatorname{Irr}(H)$, e sono a due a due distinti.
:::

::: proof
Siano $\chi$ e $\psi$ i caratteri di $\rho$ su $V$ e di $\sigma$ su $W$. Allora $(g, h) \mapsto \rho(g) \otimes \sigma(h)$ è una rappresentazione di $G \times H$ su $V \otimes W$, e $\operatorname{tr}(A \otimes B) = \operatorname{tr}A \operatorname{tr}B$. Quindi $\chi \times \psi$ è un carattere. La somma su $G \times H$ si spezza in un prodotto di somme, dunque
$$ \langle \chi \times \psi, \chi' \times \psi' \rangle_{G \times H} = \langle \chi, \chi' \rangle_G\,\langle \psi, \psi' \rangle_H . $$
Perciò i $\chi \times \psi$ sono ortonormali, quindi sono irriducibili e a due a due distinti. Il coniugio in $G \times H$ agisce su ciascun fattore, per cui le classi di $G \times H$ sono i prodotti $C \times D$ di classi. Il loro numero è il numero dei caratteri $\chi \times \psi$, e il @thm:chor-basis dimostra che non ce ne sono altri.
:::

Quindi la tabella di $G \times H$ è il prodotto di Kronecker delle due tabelle. L'@exr:ctab-klein scrive la tabella di $C_2 \times C_2$ in questo modo.

## Gruppi diedrali

Sia $D_n = \langle r, s : r^n = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$, di ordine $2n$. Poiché $sr^ks^{-1} = r^{-k}$ e $r(r^ks)r^{-1} = r^{k+2}s$, le classi sono le seguenti.

- Per $n$ dispari: $\{1\}$, le coppie $\{r^k, r^{-k}\}$ per $1 \le k \le (n-1)/2$, e tutte le $n$ riflessioni. Sono $(n + 3)/2$ classi.
- Per $n$ pari: $\{1\}$, $\{r^{n/2}\}$, le coppie $\{r^k, r^{-k}\}$ per $1 \le k < n/2$, le riflessioni $r^{2k}s$ e le riflessioni $r^{2k+1}s$. Sono $n/2 + 3$ classi.

Il commutatore $srs^{-1}r^{-1} = r^{-2}$ mostra che $D_n' = \langle r^2 \rangle$. Per $n$ dispari questo è $\langle r \rangle$ di indice $2$, e i due caratteri lineari mandano $s$ in $\pm 1$ e $r$ in $1$. Per $n$ pari ha indice $4$, e i quattro caratteri lineari mandano $r$ e $s$ in $\pm 1$ in modo indipendente.

Per $1 \le j < n/2$, sia $\rho_j(r) = \operatorname{diag}(\zeta^j, \zeta^{-j})$ e sia $\rho_j(s)$ la matrice che scambia i due vettori della base. Queste matrici soddisfano le relazioni, e il carattere è
$$ \psi_j(r^k) = 2\cos(2\pi jk/n), \qquad \psi_j(r^ks) = 0 . $$
Scriviamo $\psi_j(r^k) = \zeta^{jk} + \zeta^{-jk}$. Allora $|\psi_j(r^k)|^2 = 2 + \zeta^{2jk} + \zeta^{-2jk}$, e la somma su $k$ degli ultimi due termini è $0$ poiché $\zeta^{2j} \ne 1$. Quindi $\langle \psi_j, \psi_j \rangle = 2n/2n = 1$, e $\psi_j$ è irriducibile. I valori $\psi_j(r) = 2\cos(2\pi j/n)$ sono distinti per $j$ diversi nell'intervallo considerato. Il conteggio è ora completo: per $n$ dispari, $2 + (n-1)/2$ caratteri, e per $n$ pari, $4 + (n/2 - 1)$. In entrambi i casi si ottiene il numero di classi di coniugio. Come verifica, i quadrati danno $2 + 4(n-1)/2 = 2n$ e $4 + 4(n/2 - 1) = 2n$.

Sia $\varphi = (1 + \sqrt{5})/2$ il numero aureo, con $\varphi^2 = \varphi + 1$. Allora $2\cos(2\pi/5) = \varphi - 1$ e $2\cos(4\pi/5) = -\varphi$. La @fig:ctab-dihedral mostra le tabelle di $D_5$ e $D_6$.

::: figure fig:ctab-dihedral {fig=a8-ctab-dihedral width=0.95}
A sinistra: la tabella di $D_5$, con le classi $1$, $\{r, r^4\}$, $\{r^2, r^3\}$ e le cinque riflessioni. Le due righe di grado $2$ assumono i valori $\varphi - 1$ e $-\varphi$ in $r$ e $r^2$, nei due ordini. A destra: la tabella di $D_6$, con quattro righe lineari e due righe di grado $2$.
:::

## Due gruppi di ordine 8

I gruppi $D_4$ e $Q_8$ sono i due gruppi di ordine $8$ non abeliani (@thm:cls-order-eight). Le loro tabelle coincidono.

::: proposition prop:ctab-d4-q8 (D4 e Q8 condividono una tabella) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
I gruppi $D_4$ e $Q_8$ non sono isomorfi. Con la corrispondenza $1 \leftrightarrow 1$, $r^2 \leftrightarrow -1$, $r \leftrightarrow i$, $s \leftrightarrow j$, $rs \leftrightarrow k$ tra i rappresentanti delle classi, le loro tabelle dei caratteri sono uguali.
:::

::: proof
Il gruppo $D_4$ ha cinque elementi di ordine $2$, cioè $r^2$ e le quattro riflessioni. Il gruppo $Q_8$ ne ha uno, cioè $-1$. Quindi non sono isomorfi.

Sia $G$ uno dei due gruppi, e $z$ l'elemento $r^2$ oppure $-1$. In entrambi i casi $Z(G) = \{1, z\}$, e le classi sono $\{1\}$, $\{z\}$ e tre classi $\{x, zx\}$. Il quoziente $G/Z(G)$ ha ordine $4$, e le immagini di $r$ e $s$, oppure di $i$ e $j$, sono due elementi diversi di ordine $2$. Il gruppo ciclico $C_4$ ha un solo elemento di ordine $2$, quindi il quoziente è $C_2 \times C_2$. È abeliano, quindi $G' \subseteq Z(G)$, e $G' \ne 1$ poiché $G$ non è abeliano. Dunque $G' = Z(G)$ e, per la @prop:ctab-derived, $G$ ha quattro caratteri lineari. Sono i sollevamenti dei quattro caratteri di $C_2 \times C_2$, e coincidono, attraverso la corrispondenza tra le classi.

Il quinto carattere $\psi$ soddisfa $\psi(1)^2 = 8 - 4$, quindi $\psi(1) = 2$. Per la formula della Sezione 4.2, $\psi(g) = -\frac{1}{2}\sum_\lambda \lambda(g)$, dove la somma è sui quattro caratteri lineari $\lambda$. In $z$ ogni $\lambda$ vale $1$, quindi $\psi(z) = -2$. Per $g \notin Z(G)$ la somma è la somma dei quattro caratteri di $C_2 \times C_2$ in un elemento diverso da $1$, che vale $0$ per l'ortogonalità tra colonne. Quindi $\psi$ assume i valori $2, -2, 0, 0, 0$ per entrambi i gruppi.
:::

La @fig:ctab-d4-q8 mostra la tabella condivisa. Il piano del quadrato dà $\psi$ per $D_4$. Per $Q_8$, le matrici $i \mapsto \operatorname{diag}(i, -i)$ e $j \mapsto \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ danno $\psi$, con $k \mapsto \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$.

::: figure fig:ctab-d4-q8 {fig=a8-ctab-d4-q8 width=0.95}
A sinistra: il quadrato, con la rotazione $r$ di un quarto di giro e una riflessione $s$. Al centro: un'unica tabella con due righe di nomi delle classi, per $D_4$ e per $Q_8$. A destra: gli elementi $i, j, k$ con $ij = k$, $jk = i$ e $ki = j$.
:::

## Il gruppo A4

Per la @prop:alt-class-split, poiché $C_{S_4}((1\ 2\ 3)) = \langle (1\ 2\ 3)\rangle \subseteq A_4$, gli otto $3$-cicli di $A_4$ si dividono in due classi di dimensione $4$, quella di $(1\ 2\ 3)$ e quella di $(1\ 3\ 2)$. Con $\{1\}$ e i tre prodotti di due trasposizioni, $A_4$ ha quattro classi. Il gruppo di Klein $V_4$ è normale, e $A_4/V_4 \cong C_3$ è generato dall'immagine di $(1\ 2\ 3)$. Sia $\omega = e^{2\pi i/3}$. I tre caratteri di $C_3$ si sollevano in $\chi_1 = 1$, e in $\chi_2$ e $\chi_3$ con $\chi_2((1\ 2\ 3)) = \omega$ e $\chi_3((1\ 2\ 3)) = \omega^2$. Entrambi valgono $1$ su $V_4$.

L'ultimo carattere $\psi$ soddisfa $\psi(1)^2 = 12 - 3 = 9$, quindi $\psi(1) = 3$. La formula della Sezione 4.2 dà $\psi(g) = -\frac{1}{3}(1 + \chi_2(g) + \chi_3(g))$. In $(1\ 2\ 3)$ questa vale $-\frac{1}{3}(1 + \omega + \omega^2) = 0$, e in $(1\ 2)(3\ 4)$ vale $-1$. Quindi $\psi = 3, 0, -1, 0$. È il carattere $\pi - 1$ di $S_4$ ristretto ad $A_4$, e le rotazioni di un tetraedro regolare lo realizzano su $\mathbb{R}^3$. La @fig:ctab-a4 mostra la tabella.

::: figure fig:ctab-a4 {fig=a8-ctab-a4 width=0.95}
A sinistra: le radici terze dell'unità $1, \omega, \omega^2$ sulla circonferenza goniometrica. A destra: la tabella di $A_4$. Le due righe lineari diverse da $1$ assumono i valori $\omega$ e $\omega^2$ sulle due classi di $3$-cicli, e la riga di grado $3$ è $3, 0, -1, 0$.
:::

::: check chk:ctab-small
1. Quante classi e quanti caratteri di grado $2$ ha $D_8$?
2. Dimostra che $C_6 \cong C_2 \times C_3$ dà la stessa tabella della formula $\zeta^{jk}$, a meno dell'ordine delle righe e delle colonne.
3. Quali elementi di $A_4$ non sono coniugati al loro inverso?
:::
