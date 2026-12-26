---
title: Moduli proiettivi che non sono liberi
source: content/A6-modules/03-projective-modules/03-proj-examples.md
source_hash: "3584fba3"
translator: agent
reviewed_by: ""
---

## Addendi diretti dell'anello

Sia $e$ un idempotente di $R$. Allora anche $1 - e$ è idempotente, e ogni $r \in R$ si scrive come $re + r(1 - e)$. Se $re = s(1 - e)$, moltiplicando a destra per $e$ si ottiene $re = re^2 = s(1 - e)e = 0$. Quindi
$$ R = Re \oplus R(1 - e) $$ {#eq:proj-ring-split}
come $R$-moduli sinistri, e $Re$ e $R(1 - e)$ sono proiettivi per il @thm:proj-equivalent. Sono liberi solo in casi speciali. Un prodotto di due anelli ha gli idempotenti $(1, 0)$ e $(0, 1)$, e il teorema cinese dei resti (@thm:rcrt-crt) fa di $\mathbb{Z}/6$ un tale prodotto.

::: proposition prop:proj-crt-summands (Addendi diretti di Z/6)
Come moduli su $R = \mathbb{Z}/6$, i sottomoduli $3R = \{0, 3\} \cong \mathbb{Z}/2$ e $4R = \{0, 2, 4\} \cong \mathbb{Z}/3$ sono proiettivi e non liberi, e $R = 3R \oplus 4R$.
:::

::: proof
In $R$, $3^2 = 9 = 3$, $4^2 = 16 = 4$, $3 + 4 = 1$ e $3 \cdot 4 = 0$. Quindi $3$ è un idempotente e $4 = 1 - 3$, e l'@eq:proj-ring-split dà $R = 3R \oplus 4R$, con entrambi gli addendi diretti proiettivi. Un $R$-modulo libero di rango $n$ ha $6^n$ elementi, mentre $3R$ e $4R$ ne hanno rispettivamente $2$ e $3$. Quindi non sono liberi.
:::

::: lean prop:proj-crt-summands
:::

La @fig:proj-crt mostra i due idempotenti. Lo stesso vale per ogni prodotto $R = R_1 \times R_2$ di due anelli non nulli: l'ideale sinistro $R_1 \times 0$ è proiettivo e non è libero quando $R_1$ e $R_2$ sono finiti, contando gli elementi come sopra.

::: figure fig:proj-crt {fig=a6-proj-crt width=0.9}
L'applicazione $n \mapsto (n \bmod 2, n \bmod 3)$ identifica $\mathbb{Z}/6$ con $\mathbb{Z}/2 \times \mathbb{Z}/3$. Gli idempotenti $e = 3$ e $1 - e = 4$ vanno in $(1, 0)$ e $(0, 1)$, con $3 + 4 = 1$ e $3 \cdot 4 = 0$. Quindi $\mathbb{Z}/6 = 3\,\mathbb{Z}/6 \oplus 4\,\mathbb{Z}/6$, e i due addendi sono $\mathbb{Z}/6$-moduli proiettivi che non sono liberi.
:::

## Le colonne di un anello di matrici

Sia $S = M_n(k)$ con $k$ un campo e $n \geq 2$, e siano $e_{ii}$ le matrici elementari sulla diagonale. Sono idempotenti con $e_{11} + \cdots + e_{nn} = 1$ e $e_{ii}e_{jj} = 0$ per $i \neq j$. Per una matrice $a$, il prodotto $ae_{jj}$ mantiene la colonna $j$ di $a$ e pone a $0$ le altre colonne.

::: proposition prop:proj-columns (Le colonne di un anello di matrici) {lean="none: the proof needs a rank count for modules over a matrix ring, a long argument that is not in Lean yet"}
L'$S$-modulo sinistro $V = k^n$ delle colonne è proiettivo e non libero su $S = M_n(k)$, e $S \cong V^n$.
:::

::: proof
Ogni matrice è la somma delle sue colonne, $a = ae_{11} + \cdots + ae_{nn}$, e la somma è diretta, poiché $ae_{jj}$ è $0$ fuori dalla colonna $j$. Quindi $S = Se_{11} \oplus \cdots \oplus Se_{nn}$ come $S$-moduli sinistri. Il modulo $Se_{jj}$ è l'insieme delle matrici che sono $0$ fuori dalla colonna $j$, e l'applicazione $ae_{jj} \mapsto ae_j$, che manda la matrice nella sua colonna $j$, è un isomorfismo $Se_{jj} \to V$ di $S$-moduli sinistri, poiché $b(ae_{jj})e_j = b(ae_j)$. Quindi $S \cong V^n$, e $V$ è un addendo diretto del modulo libero $S$. È proiettivo per il @thm:proj-equivalent. Un $S$-modulo libero di rango $m$ ha dimensione $mn^2$ su $k$, mentre $V$ ha dimensione $n$, che non è un multiplo di $n^2$. Quindi $V$ non è libero.
:::

La @fig:proj-columns disegna il caso $n = 2$. Il Capitolo 10 dimostra che ogni modulo su $M_n(k)$ è una somma diretta di copie di $V$. Il Capitolo 14 mostra che i $M_n(k)$-moduli e i $k$-moduli si comportano nello stesso modo, con $V$ al posto di $k$; la libertà è una delle poche proprietà che questo scambio perde.

::: figure fig:proj-columns {fig=a6-proj-columns width=0.9}
Ogni matrice è la somma delle sue due colonne, $A = Ae_{11} + Ae_{22}$. Quindi $M_2(k) = M_2(k)e_{11} \oplus M_2(k)e_{22}$ come moduli sinistri. Ciascun addendo diretto è il modulo $k^2$ dei vettori colonna, che è proiettivo ma non libero su $M_2(k)$.
:::

## Su un dominio a ideali principali

::: theorem thm:proj-pid-free (Moduli proiettivi su un dominio a ideali principali)
Sia $R$ un dominio a ideali principali. Ogni $R$-modulo proiettivo finitamente generato è libero.
:::

::: proof
Sia $P$ finitamente generato e proiettivo. Per il @thm:proj-equivalent, $P$ è un addendo diretto di un $R^n$, quindi è un sottomodulo di $R^n$. Un sottomodulo di $R^n$ su un dominio a ideali principali è libero (@thm:snf-submodule-free).
:::

::: lean thm:proj-pid-free
:::

Quindi su $\mathbb{Z}$, su $k[x]$ e su un campo, i moduli proiettivi finitamente generati sono quelli liberi, e un modulo come $\mathbb{Z}/n$ con $n \geq 2$ non è proiettivo. Il teorema vale anche senza la condizione «finitamente generato», poiché un sottomodulo di qualsiasi modulo libero su un dominio a ideali principali è libero, ma A4 ha dimostrato solo il caso finito. Gli esempi sopra mostrano che il teorema può non valere quando $R$ ha idempotenti diversi da $0$ e $1$, per esempio in un prodotto di anelli o in un anello di matrici. La sezione seguente mostra che non vale neppure per un dominio che non è a ideali principali.

::: check chk:proj-examples
1. Elenca gli idempotenti di $\mathbb{Z}/10$, e scrivi $\mathbb{Z}/10$ come somma di due moduli proiettivi che non sono liberi.
2. Su $S = M_3(k)$, trova la dimensione su $k$ di $Se_{11} \oplus Se_{22}$. È libero?
3. $\mathbb{Q}$, con $x$ che agisce come $0$, è un $\mathbb{Q}[x]$-modulo proiettivo?
:::
