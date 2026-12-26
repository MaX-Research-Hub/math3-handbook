---
title: Terne sl2
source: content/A9-lie-algebras/02-sl2-representations/05-sltw-triples.md
source_hash: "d5eaa929"
translator: agent
reviewed_by: ""
---

## Copie di $\mathfrak{sl}_2$ in un'algebra di Lie

::: definition def:sltw-triple (Terna sl2)
Sia $L$ un'algebra di Lie su $\mathbb{C}$. Una **terna sl2** in $L$ è una terna $(x, t, y)$ di elementi di $L$, non tutti nulli, tale che
$$ [t, x] = 2x, \qquad [t, y] = -2y, \qquad [x, y] = t . $$ {#eq:sltw-triple}
:::

::: lean def:sltw-triple
:::

Questi sono i commutatori dell'@eq:lalg-sl2-table con $x, t, y$ al posto di $e, h, f$. Quindi una terna sl2 è la stessa cosa di un [[lie-algebra-homomorphism|omomorfismo]] non nullo $\varphi : \mathfrak{sl}_2 \to L$, con $\varphi(e) = x$, $\varphi(h) = t$ e $\varphi(f) = y$. Il nucleo di $\varphi$ è un ideale di $\mathfrak{sl}_2$ diverso da $\mathfrak{sl}_2$, e $\mathfrak{sl}_2$ è semplice (@thm:lalg-sl2-simple), quindi $\varphi$ è iniettivo. Perciò $x$, $t$, $y$ sono linearmente indipendenti e il loro sottospazio generato è una sottoalgebra isomorfa a $\mathfrak{sl}_2$.

Se $V$ è un modulo su $L$, allora $\mathfrak{sl}_2$ agisce su $V$ tramite $zv = \varphi(z)v$. Perciò per la @prop:sltw-symmetric, $t$ ha autovalori interi su ogni modulo di $L$ di dimensione finita. Se $\dim L$ è finita, ciò include $\operatorname{ad} t$ su $L$.

## Due terne in $\mathfrak{sl}_3$

::: example ex:sltw-triples-sl3 (Una terna su una coppia di indici, e la terna principale)
Per $i \ne j$ le unità matriciali danno la terna $(E_{ij}, E_{ii} - E_{jj}, E_{ji})$ in $\mathfrak{sl}_n$. Per $i = 1$ e $j = 2$ in $\mathfrak{sl}_3$ questa è
$$ x = E_{12}, \qquad t = \operatorname{diag}(1, -1, 0), \qquad y = E_{21} . $$ {#eq:sltw-root-triple}

La matrice $x' = E_{12} + E_{23}$ è nilpotente con $x'^2 = E_{13} \ne 0$ e $x'^3 = 0$. Appartiene alla terna
$$ x' = E_{12} + E_{23}, \qquad t' = \operatorname{diag}(2, 0, -2), \qquad y' = 2E_{21} + 2E_{32} . $$ {#eq:sltw-principal-triple}
Infatti $[t', E_{12}] = (2 - 0)E_{12}$ e $[t', E_{23}] = (0 + 2)E_{23}$, quindi $[t', x'] = 2x'$, e analogamente $[t', y'] = -2y'$. Inoltre $[x', y'] = 2(E_{11} - E_{22}) + 2(E_{22} - E_{33}) = t'$, poiché $[E_{12}, E_{32}] = 0$ e $[E_{23}, E_{21}] = 0$.
:::

Le due terne agiscono sul modulo naturale $\mathbb{C}^3$ in modi diversi. Con l'@eq:sltw-root-triple, $t$ ha gli autovalori $1, -1, 0$, e $\mathbb{C}^3 = V(1) \oplus V(0)$, con addendi $\langle \mathbf{e}_1, \mathbf{e}_2 \rangle$ e $\langle \mathbf{e}_3 \rangle$. Con l'@eq:sltw-principal-triple, $t'$ ha gli autovalori $2, 0, -2$. Il vettore $\mathbf{e}_1$ è primitivo di peso $2$, quindi genera una copia di $V(2)$, e questa è tutto $\mathbb{C}^3$.

::: proposition prop:sltw-sl3-restrictions (Il modulo aggiunto di $\mathfrak{sl}_3$ rispetto a due terne) {lean="none: a computation with explicit matrices of sl3 and two triples; Mathlib has no such example"}
Come modulo su $\mathfrak{sl}_2$, il modulo aggiunto di $\mathfrak{sl}_3(\mathbb{C})$ è isomorfo a

1. $V(2) \oplus V(1) \oplus V(1) \oplus V(0)$ rispetto alla terna dell'@eq:sltw-root-triple;
2. $V(4) \oplus V(2)$ rispetto alla terna dell'@eq:sltw-principal-triple.
:::

::: proof
Per una matrice diagonale $t = \operatorname{diag}(t_1, t_2, t_3)$ si ha $[t, E_{ij}] = (t_i - t_j)E_{ij}$, e $[t, d] = 0$ per $d$ diagonale. Quindi $\operatorname{ad} t$ è diagonale sulla base formata dalle sei unità matriciali $E_{ij}$ con $i \ne j$ e due matrici diagonali di traccia $0$. I suoi autovalori sono le sei differenze $t_i - t_j$, e $0$ due volte.

Per $t = \operatorname{diag}(1, -1, 0)$ le unità matriciali $E_{12}, E_{13}, E_{32}$ hanno pesi $2, 1, 1$, e $E_{21}, E_{31}, E_{23}$ hanno pesi $-2, -1, -1$. Quindi $n_2 = 1$, $n_1 = 2$ e $n_0 = 2$. Per la @prop:sltw-complete-reducibility, dimostrata nella Sezione 2.7 indipendentemente da questa sezione, il modulo è somma diretta di moduli irriducibili. Per l'@eq:sltw-multiplicity, $a_2 = 1$, $a_1 = 2$ e $a_0 = 2 - 1 = 1$.

Per $t' = \operatorname{diag}(2, 0, -2)$ le unità matriciali $E_{12}, E_{23}, E_{13}$ hanno pesi $2, 2, 4$, e le loro trasposte hanno pesi opposti. Quindi $n_4 = 1$, $n_2 = 2$ e $n_0 = 2$, e tutte le molteplicità dispari sono $0$. Ciò dà $a_4 = 1$, $a_2 = 2 - 1 = 1$ e $a_0 = 2 - 2 = 0$.
:::

Possiamo vedere gli addendi nelle matrici (@fig:sltw-sl3-triples). Nel punto 1, $V(2)$ è il sottospazio generato dalla terna stessa. Le due copie di $V(1)$ sono $\langle E_{13}, E_{23} \rangle$ e $\langle E_{32}, E_{31} \rangle$, l'ultima colonna e l'ultima riga. L'addendo $V(0)$ è generato da $\operatorname{diag}(1, 1, -2)$, che commuta con il blocco in alto a sinistra. Nel punto 2, $V(4)$ è generato dal vettore primitivo $E_{13}$, e $V(2)$ è il sottospazio generato dalla terna. L'@exr:sltw-sl3 dimostra la proposizione a partire da questi vettori, senza la Sezione 2.7.

::: figure fig:sltw-sl3-triples {fig=a9-sltw-sl3-triples width=0.95}
Il modulo aggiunto di $\mathfrak{sl}_3$ rispetto alle due terne, suddiviso in stringhe. Ogni punto è un vettore di peso. In (a) le righe sono $V(2)$, $V(1)$, $V(1)$ e $V(0)$. In (b) sono $V(4)$ e $V(2)$. Il vettore $z$ è $\operatorname{diag}(1, 1, -2)$. La dimensione è $8$ in entrambi i casi.
:::

## Ogni elemento nilpotente appartiene a una terna

La matrice $e$ su $V(m)$ ha elementi non nulli $m, m - 1, \dots, 1$ immediatamente sopra la diagonale, e $0$ in tutte le altre posizioni. Quindi è nilpotente, con un unico blocco di Jordan. Possiamo invertire questo ragionamento. Sia $x \ne 0$ una matrice nilpotente in $\mathfrak{sl}_n(\mathbb{C})$. Per la forma di Jordan (@thm:jor-existence), $\mathbb{C}^n$ è somma diretta di sottospazi sui quali $x$ ha un unico blocco, di ordini $d_1, \dots, d_r$. Un blocco di ordine $d$ è simile a $e$ su $V(d - 1)$, poiché entrambi sono nilpotenti con un unico blocco. Quindi possiamo scegliere $t$ e $y$ su ogni sottospazio come le matrici che $h$ e $f$ hanno su $V(d_i - 1)$. Le loro tracce sono $0$, e $(x, t, y)$ è una terna sl2 in $\mathfrak{sl}_n(\mathbb{C})$. La terna dell'@eq:sltw-principal-triple è il caso di un unico blocco di ordine $3$.

Il teorema di Jacobson-Morozov afferma che ciò vale in ogni algebra di Lie semisemplice. Lo enunciamo senza dimostrazione.

Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ (@def:nsol-semisimple nel Capitolo 3; ogni algebra di Lie semplice di dimensione finita lo è), e sia $x \ne 0$ un elemento di $L$ tale che $\operatorname{ad} x$ sia nilpotente. Allora esistono $t, y \in L$ tali che $(x, t, y)$ sia una terna sl2 [@jacobson1962, Capitolo III].

::: check chk:sltw-triples
1. Verifica che $(E_{13}, E_{11} - E_{33}, E_{31})$ sia una terna sl2 in $\mathfrak{sl}_3$.
2. È $(2E_{12}, E_{11} - E_{22}, 2E_{21})$ una terna sl2? Quale multiplo di $E_{21}$ la sistema?
3. Sia $(x, t, y)$ una terna sl2 in $L$, e supponi che $L$ sia abeliana. È possibile?
:::
