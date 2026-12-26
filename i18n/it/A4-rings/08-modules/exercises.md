---
title: Esercizi
source: content/A4-rings/08-modules/exercises.md
source_hash: "46eb8093"
translator: agent
reviewed_by: ""
---

::: exercise exr:modh-modules-or-not {level=1}
Quali di questi sono moduli? Indica un motivo per ogni risposta.

1. $\mathbb{R}$ su $\mathbb{Q}$, con il prodotto di $\mathbb{R}$.
2. $\mathbb{Z}$ su $\mathbb{Q}$, con il prodotto di $\mathbb{Q}$.
3. $\mathbb{Z}/2$ su $\mathbb{Z}/4$, con $(a + 4\mathbb{Z})(b + 2\mathbb{Z}) = ab + 2\mathbb{Z}$.
4. $\mathbb{Z}/4$ su $\mathbb{Z}/2$, con $(a + 2\mathbb{Z})(b + 4\mathbb{Z}) = ab + 4\mathbb{Z}$.
:::

::: exercise exr:modh-submodules-z12 {level=1}
1. Elenca i sottomoduli di $\mathbb{Z}/12$ come $\mathbb{Z}$-modulo e disegnalli ordinati per inclusione.
2. Elenca i sottomoduli di $\mathbb{Z}/12$ come $\mathbb{Z}/12$-modulo. Confronta con il punto 1.
3. Quali di essi sono ciclici?
:::

::: exercise exr:modh-is-hom {level=1}
Quali di queste applicazioni sono omomorfismi di moduli?

1. $\mathbb{Z}^2 \to \mathbb{Z}$, $(a, b) \mapsto 2a - b$, su $\mathbb{Z}$.
2. $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto n^2$, su $\mathbb{Z}$.
3. $\mathbb{Z}/6 \to \mathbb{Z}/3$, $x \mapsto x$ modulo $3$, su $\mathbb{Z}$.
4. $V_T \to V_T$, $v \mapsto -v$, e $V_T \to V_T$, $(a, b) \mapsto (a, 0)$, su $\mathbb{R}[x]$, dove $T$ è la rotazione dell'@ex:modh-rotation.
:::

::: exercise exr:modh-presentation-z2-z {level=1}
1. Scrivi le matrici di presentazione di $\mathbb{Z}/2 \oplus \mathbb{Z}$, di $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ e di $\mathbb{Z}^3$.
2. Quale modulo presenta $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ su $\mathbb{Z}$?
:::

::: exercise exr:modh-hom-zm-zn {level=2}
1. Trova $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18)$ e $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/5, \mathbb{Z}/7)$, ed elenca i valori in $1$.
2. Dimostra che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, M) \cong M$ per ogni gruppo abeliano $M$, e che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$ per $n \geq 1$.
3. Dimostra che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z}) = 0$.
:::

::: exercise exr:modh-ideal-free {level=2}
Sia $R$ un dominio d'integrità e $I$ un ideale non nullo di $R$, come $R$-modulo.

1. Dimostra che due elementi qualsiasi di $I$ sono linearmente dipendenti.
2. Dimostra che $I$ è libero esattamente quando è principale.
3. Dimostra che l'ideale $(2, x)$ di $\mathbb{Z}[x]$ non è un $\mathbb{Z}[x]$-modulo libero.
:::

::: exercise exr:modh-q-not-free {level=2}
1. Dimostra che $\mathbb{Q}$ non è finitamente generato come $\mathbb{Z}$-modulo. Suggerimento: un insieme finito di frazioni ha un denominatore comune.
2. Dimostra che $\mathbb{Z}[\tfrac12] = \{a / 2^k : a \in \mathbb{Z}, k \geq 0\}$ è privo di torsione su $\mathbb{Z}$, ma non è libero.
:::

::: exercise exr:modh-torsion-quotient {level=2}
Sia $M = \mathbb{Z}^2 / \mathbb{Z}(2, 4)$.

1. Dimostra che la classe di $(1, 2)$ è un elemento di torsione non nullo di $M$.
2. Trova $M_{\mathrm{tors}}$ e $M / M_{\mathrm{tors}}$.
3. Dimostra che $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}$. Suggerimento: cambia la base di $\mathbb{Z}^2$ in $(1, 2), (0, 1)$.
:::

::: exercise exr:modh-invariant-subspaces {level=2}
1. Dimostra che i sottomoduli di $V_T$ sono gli spazi $W$ con $T(W) \subseteq W$.
2. Trova tutti i sottomoduli di $V_T$ per $T = \operatorname{diag}(1, 2)$ su $\mathbb{R}^2$, e per $T(a, b) = (b, 0)$.
3. Dimostra che $V_T$ per la rotazione dell'@ex:modh-rotation è ciclico, generato da qualsiasi vettore non nullo, ed è isomorfo a $\mathbb{R}[x]/(x^2 + 1)$.
:::

::: exercise exr:modh-cokernel {level=2}
Trova il nucleo, l'immagine e il conucleo delle applicazioni $\mathbb{Z}^2 \to \mathbb{Z}^2$ date da
$$ A = \begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix} \quad\text{e}\quad B = \begin{pmatrix} 2 & 0 \\ 0 & 4 \end{pmatrix} . $$
:::

::: exercise exr:modh-isomorphism-proof {level=3}
1. Dimostra il primo teorema di isomorfismo per i moduli dalle definizioni, senza ricorrere ad A3: mostra che $\bar\varphi$ è ben definita, è un omomorfismo, iniettivo e suriettivo sull'immagine.
2. Usa il secondo teorema di isomorfismo per dimostrare che $(4\mathbb{Z} + 6\mathbb{Z})/6\mathbb{Z} \cong \mathbb{Z}/3$.
3. Siano $N \subseteq L \subseteq M$ sottomoduli. Dimostra che se $N$ è un addendo diretto di $M$, allora $N$ è un addendo diretto di $L$. È vero il viceversa?
:::

::: exercise exr:modh-rank-proof {level=3}
Sia $R$ un anello commutativo non nullo.

1. Dimostra che se esiste un omomorfismo suriettivo $R^m \to R^n$, allora $m \geq n$.
2. Deduci che un modulo libero di rango $n$ non è generato da meno di $n$ elementi.
3. Dove nella dimostrazione del @thm:modh-rank si usa che $R \neq 0$? Che cosa non funziona per l'anello nullo?
:::

::: exercise exr:modh-splitting-lemma {level=3}
Dimostra che il punto 2 implica il punto 3 nel @thm:modh-split. Sia $r: M \to N$ con $rf = \mathrm{id}_N$, e mostra che $m \mapsto (r(m), g(m))$ è un isomorfismo $M \to N \oplus P$ la cui inversa $h$ ha le proprietà del punto 3.
:::

::: exercise exr:modh-not-finitely-generated {level=3}
Sia $F$ un campo e $R = F[x_1, x_2, x_3, \dots]$, l'anello dei polinomi in un numero numerabile di variabili. Ciascun polinomio usa solo un numero finito di esse.

1. Dimostra che l'ideale $I = (x_1, x_2, x_3, \dots)$ non è finitamente generato.
2. Deduci che un sottomodulo di un modulo finitamente generato non è necessariamente finitamente generato.
3. Il modulo $R/I$ è ciclico. Dimostra che il suo modulo delle relazioni per il generatore $1 + I$ è $I$, quindi questo generatore non dà una matrice di presentazione con un numero finito di colonne.
:::

::: exercise exr:modh-noether {level=4 source=noether1927}
L'articolo di Noether [@noether1927] costruisce la teoria degli ideali a partire da assiomi sui moduli. Trova dove vi sono enunciati i teoremi di isomorfismo per i moduli, e confronta le sue ipotesi con quelle del @thm:modh-isomorphism-theorems. Poi scrivi il primo teorema di isomorfismo nelle parole e nei simboli dell'articolo.
:::

::: exercise exr:modh-projective {level=4 source=dummitfoote2004}
Un $R$-modulo $P$ è *proiettivo* quando ogni successione esatta breve $0 \to N \to M \to P \to 0$ si spezza. Leggi la [@dummitfoote2004, Sezione 10.5], e dimostra quanto segue.

1. Ogni modulo libero è proiettivo.
2. Un modulo è proiettivo esattamente quando è un addendo diretto di un modulo libero.
3. Per $n \geq 2$, $\mathbb{Z}/n$ non è un $\mathbb{Z}$-modulo proiettivo, ma è un $\mathbb{Z}/n$-modulo proiettivo. Il sottomodulo $\{0, 2, 4\}$ di $\mathbb{Z}/6$ è un $\mathbb{Z}/6$-modulo proiettivo che non è libero.
:::

::: exercise exr:modh-zmodule-compute {level=2 compute=true}
Usa il pacchetto `examples/A4/zmodule`.

1. Trova gli ordini dei moduli presentati da $\begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$, da $\begin{pmatrix} 2 & 4 & 6 \\ 3 & 6 & 9 \end{pmatrix}$ e da $\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{pmatrix}$.
2. Elenca gli elementi di $\mathbb{Z}^2 / A\mathbb{Z}^2$ per $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$, e trova l'ordine della classe di $e_1$.
3. Genera $10^5$ matrici $2 \times 2$ casuali con elementi da $-N$ a $N$, per $N = 5$, $20$ e $100$. Conta quante volte il modulo è $0$, cioè quante volte $\det A = \pm 1$, e quante volte è infinito.
:::

## Parliamone

- Uno spazio vettoriale ha una base, e i suoi sottospazi hanno un complemento. Per un modulo su $\mathbb{Z}$ può non valere nessuna delle due cose. Discuti con un amico quali dimostrazioni di A1 usano la divisione per uno scalare non nullo, e quali funzionano ancora su $\mathbb{Z}$.
- Il teorema del rango passa da $R$ a un campo $R/\mathfrak{m}$. Spiega a un amico perché la stessa idea non può distinguere $\mathbb{Z}/4$ da $\mathbb{Z}/2$ modulo $2\mathbb{Z}$, e quale altro strumento può farlo.
- Matrici simili danno moduli isomorfi $V_A \cong V_B$. Rifletti su come ciò trasforma la domanda «sono $A$ e $B$ simili?» in una domanda sui moduli.
- Un piccolo progetto: per ogni $n$ fino a $30$, conta i sottomoduli di $\mathbb{Z}/n \oplus \mathbb{Z}/n$ mediante una ricerca, e confronta i conteggi con il numero di divisori di $n$.
