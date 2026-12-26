---
title: Anelli semisemplici
source: content/A6-modules/10-semisimple-modules/07-ssm-rings.md
source_hash: "12772ac2"
translator: agent
reviewed_by: ""
---

## Anelli i cui moduli si spezzano tutti

Per alcuni anelli ogni modulo è semisemplice. Su un campo questo equivale a dire che ogni sottospazio ha un complemento. L'anello $\mathbb{Q}[C_6]$ dell'introduzione ha la stessa proprietà. Basta considerare l'anello come modulo su se stesso.

::: definition def:ssm-semisimple-ring (Anello semisemplice)
Un anello $R$ è un **anello semisemplice** quando il modulo sinistro ${}_R R$ è semisemplice.
:::

::: lean def:ssm-semisimple-ring
:::

::: theorem thm:ssm-ring-modules (Moduli su un anello semisemplice)
Per un anello $R$ le seguenti condizioni sono equivalenti.

1. $R$ è semisemplice.
2. Ogni $R$-modulo sinistro è semisemplice.
3. Ogni $R$-modulo sinistro è proiettivo.
:::

::: proof
1 implica 2. Ogni modulo $M$ è un quoziente di un modulo libero $R^{(I)}$, una somma diretta di copie di $R$ (@prop:modh-quotient-of-free). Il modulo libero è semisemplice, e anche il suo quoziente $M$ lo è, per la @prop:ssm-sub-quotient.

2 implica 3. Sia $p : F \to M$ suriettiva, con $F$ libero e nucleo $K$. Per il punto 2, $F$ è semisemplice, quindi $F = K \oplus P$ per un sottomodulo $P$ (@thm:ssm-equivalent). Allora la restrizione di $p$ è un isomorfismo $P \cong M$. Dunque $M$ è un addendo diretto di un modulo libero, ed è proiettivo (@thm:proj-equivalent).

3 implica 1. Sia $L$ un ideale sinistro. Il modulo $R/L$ è proiettivo, quindi la successione esatta $0 \to L \to R \to R/L \to 0$ si spezza (@thm:proj-equivalent). Dunque $L$ ha un complemento in $R$, e $R$ è semisemplice per il @thm:ssm-equivalent.
:::

::: lean thm:ssm-ring-modules
:::

::: corollary cor:ssm-ring-finite (Un anello semisemplice è una somma finita) {lean="none: this library has not stated the finite direct sum and the finite number of simple modules yet"}
Sia $R$ un anello semisemplice. Allora $R = L_1 \oplus \dots \oplus L_N$ con un numero finito di ideali sinistri semplici $L_a$. Ogni $R$-modulo sinistro semplice è isomorfo a uno degli $L_a$, quindi $R$ ha solo un numero finito di moduli semplici a meno di isomorfismo.
:::

::: proof
Per il @thm:ssm-equivalent, $R = \bigoplus_{a \in I} L_a$ con ideali sinistri semplici $L_a$. L'elemento $1$ ha un numero finito di componenti non nulle, quindi $1$ appartiene a una somma finita $\bigoplus_{a \in F} L_a$. Questa somma è un ideale sinistro che contiene $1$, quindi è $R$, e $I = F$. Sia $S$ semplice e $s \neq 0$ in $S$. L'applicazione $R \to S$, $r \mapsto rs$, è suriettiva, quindi è non nulla su qualche $L_a$. Per il @thm:ssm-schur è un isomorfismo $L_a \cong S$.
:::

Dunque $R$ ha lunghezza finita come modulo sinistro, e i moduli semplici sono gli addendi diretti di $R$. Raggruppiamoli per tipo come $R \cong S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$. Allora il @thm:lmod-end-of-r e il @thm:ssm-end-isotypic danno
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) , $$
con $D_i = \operatorname{End}_R(S_i)$. Il Capitolo 11 trasforma questo risultato nel teorema di Artin-Wedderburn.

## Esempi

::: proposition prop:ssm-matrix-ring (Anelli di matrici e prodotti)
1. Per un anello a divisione $D$ e $n \geq 1$, $M_n(D)$ è un anello semisemplice.
2. Un prodotto finito $R_1 \times \dots \times R_r$ di anelli semisemplici è un anello semisemplice.
:::

::: proof
1. Nella dimostrazione della @prop:ssm-matrix-simple, $M_n(D) = C_1 \oplus \dots \oplus C_n$ con ogni $C_j \cong D^n$ semplice.

2. Sia $R = R_1 \times \dots \times R_r$ e sia $e_i$ l'elemento con $1$ nella posizione $i$ e $0$ altrove. Allora $R = Re_1 \oplus \dots \oplus Re_r$ come modulo sinistro, e $Re_i = 0 \times \dots \times R_i \times \dots \times 0$. L'anello $R$ agisce su $Re_i$ attraverso il suo fattore $R_i$, quindi gli $R$-sottomoduli di $Re_i$ sono gli ideali sinistri di $R_i$. Dunque $Re_i$ è una somma di $R$-moduli semplici, poiché $R_i$ è semisemplice, e lo è anche $R$.
:::

::: lean prop:ssm-matrix-ring
:::

Dunque ogni prodotto finito $\prod M_{n_i}(D_i)$ è semisemplice. I campi sono semisemplici, così come $\mathbb{Q}[C_n]$ per ogni $n$, e $\mathbb{Z}/n$ per $n$ privi di quadrati, in quanto prodotti di campi. Per il @thm:ssm-ring-modules ogni modulo su di essi è semisemplice. L'anello $\mathbb{Z}/4$ non è semisemplice (@fig:ssm-simple), e nemmeno $\mathbb{F}_2[C_2]$ lo è (@prop:ssm-f2-c2).

L'anello $\mathbb{Z}$ non è semisemplice: i suoi ideali non nulli $n\mathbb{Z}$ sono isomorfi a $\mathbb{Z}$, quindi non ha alcun sottomodulo semplice. Nella terza forma del teorema, il modulo $\mathbb{Z}/2$ non è proiettivo su $\mathbb{Z}$, poiché non è libero (@thm:proj-pid-free). Per gli stessi motivi $k[x]$ non è semisemplice. Un anello semisemplice ha lunghezza finita (@cor:ssm-ring-finite), e questi anelli hanno catene infinite di ideali.

L'anello $T_2(k)$ delle matrici triangolari superiori ha lunghezza finita, ma non è semisemplice. Il suo modulo delle colonne $k^2$ ha il sottomodulo $ke_1$ (@pit:ssm-schur-converse). Un vettore con seconda componente $c \neq 0$ genera $k^2$, poiché $E_{22}$ e $E_{12}$ lo mandano rispettivamente in $ce_2$ e $ce_1$. Dunque i sottomoduli sono $0$, $ke_1$ e $k^2$, e $ke_1$ non ha complemento. Quindi $k^2$ non è semisemplice, e il @thm:ssm-ring-modules si applica. Il Capitolo 12 misura questo difetto con il radicale di Jacobson.

::: example ex:ssm-f2-c3 (L'anello $\mathbb{F}_2[C_3]$ e il modulo di permutazione)
Sia $R = \mathbb{F}_2[C_3]$ con $C_3 = \langle g \rangle$. Per il @thm:ssm-cyclic-group è semisemplice, con $x^3 - 1 = (x + 1)(x^2 + x + 1)$ su $\mathbb{F}_2$. L'elemento $e = 1 + g + g^2$ soddisfa $ge = e$, quindi $e^2 = 3e = e$. Allora $f = 1 + e = g + g^2$ soddisfa anch'esso $f^2 = f$, e $ef = 0$. Dunque
$$ R = Re \oplus Rf , \qquad Re = \{0, e\} \cong \mathbb{F}_2 , \qquad Rf = \{0, f, 1 + g, 1 + g^2\} \cong \mathbb{F}_4 . $$
Su $Re$ l'elemento $g$ agisce come $1$. Su $Rf$ agisce come elemento di ordine $3$ nel campo $\mathbb{F}_4$, con identità $f$. Questi sono i due $R$-moduli sinistri semplici, per il @cor:ssm-ring-finite.

Ora facciamo permutare ciclicamente a $C_3$ le coordinate di $V = \mathbb{F}_2^3$. Per il @thm:ssm-ring-modules, $V$ è semisemplice. Infatti $V = eV \oplus fV$, dove $eV$ è la retta di $(1, 1, 1)$ e $fV$ è il piano dei vettori con somma delle coordinate uguale a $0$. Si intersecano in $0$, poiché $1 + 1 + 1 = 1$ in $\mathbb{F}_2$. Su $\mathbb{F}_3$ lo stesso modulo non è semisemplice: lì $1 + 1 + 1 = 0$, quindi la retta di $(1, 1, 1)$ è contenuta nel piano di somma $0$. Qui $V \cong \mathbb{F}_3[x]/((x - 1)^3)$, poiché $x^3 - 1 = (x - 1)^3$ su $\mathbb{F}_3$. I suoi sottomoduli formano una catena, come nella dimostrazione del @thm:ssm-operator, quindi la retta non ha complemento.
:::

::: check chk:ssm-rings
1. $\mathbb{Z}/30$ è un anello semisemplice? E $\mathbb{Z}/12$?
2. Quanti moduli semplici, a meno di isomorfismo, ha $M_2(\mathbb{C}) \times \mathbb{C}$?
3. Quali ideali sinistri di $M_2(k)$ sono semplici? Trova due scomposizioni diverse di $M_2(k)$ come somma di due ideali sinistri semplici.
:::
