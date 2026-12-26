---
title: Il gruppo delle classi di ideali
source: content/A7-commutative-algebra/10-valuations-dedekind/06-dede-class-group.md
source_hash: "bc85e6a4"
translator: agent
reviewed_by: ""
---

Ogni numero non nullo determina un ideale principale, e l'ideale $P$ di $\mathbb{Z}[\sqrt{-5}]$ mostra che non tutti gli ideali nascono così. La differenza si misura con un gruppo.

::: definition def:dede-class-group (Gruppo delle classi di ideali)
Sia $A$ un dominio di Dedekind con campo delle frazioni $K$. Il **gruppo delle classi di ideali** $\operatorname{Cl}(A)$ è il gruppo degli ideali frazionari non nulli di $A$ modulo il sottogruppo di quelli principali $\alpha A$ con $\alpha \in K^\times$. Scriviamo $[I]$ per la classe di $I$.
:::

::: lean def:dede-class-group
:::

Quindi $[I] = [J]$ esattamente quando $J = \alpha I$ per un certo $\alpha \in K^\times$. Moltiplicando per un denominatore comune si vede che ogni classe contiene un ideale di $A$.

::: proposition prop:dede-class-trivial (Gruppo delle classi banale)
Per un dominio di Dedekind $A$ le seguenti condizioni sono equivalenti: $\operatorname{Cl}(A)$ è banale; $A$ è un dominio a ideali principali; $A$ è un dominio a fattorizzazione unica.
:::

::: proof
Le prime due coincidono, poiché ogni ideale non nullo è principale esattamente quando ogni ideale frazionario non nullo lo è. Un dominio a ideali principali è un dominio a fattorizzazione unica (@thm:ufd-pid-ufd). Sia $A$ un dominio a fattorizzazione unica e $\mathfrak{p}$ un primo non nullo. Un elemento non nullo di $\mathfrak{p}$ è un prodotto di elementi primi, quindi uno di essi, $\pi$, appartiene a $\mathfrak{p}$. L'ideale $(\pi)$ è un primo non nullo, dunque è massimale, e $\mathfrak{p} = (\pi)$. Per il @thm:dede-factorization ogni ideale non nullo è un prodotto di ideali principali.
:::

::: lean prop:dede-class-trivial
:::

Un campo, $\mathbb{Z}$, $\mathbb{Z}[i]$, $k[x]$ e ogni DVR hanno gruppo delle classi banale. Il prossimo obiettivo è il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$.

## La norma di un ideale

Per un ideale non nullo $I$ di un dominio di Dedekind $A$ sia $N(I)$ il numero degli elementi di $A/I$. La norma trasforma le domande sugli ideali in domande sui numeri interi.

::: lemma lem:dede-norm (La norma è moltiplicativa)
1. Sia $A$ un dominio di Dedekind tale che $A/\mathfrak{p}$ sia finito per ogni primo non nullo $\mathfrak{p}$. Allora $N(I)$ è finito e $N(IJ) = N(I)N(J)$ per tutti gli ideali $I$, $J$ non nulli.
2. Sia $A = \mathbb{Z}[\sqrt d]$ con $d$ non quadrato. Allora $\alpha A$ ha indice $|N(\alpha)|$ in $A$ per ogni $\alpha \in A$ non nullo.
:::

::: proof
1. Per il @thm:dede-factorization basta mostrare che $N(I\mathfrak{p}) = N(I)N(\mathfrak{p})$ per un primo non nullo $\mathfrak{p}$. Questo significa che $I/I\mathfrak{p}$ ha $N(\mathfrak{p})$ elementi. È uno spazio vettoriale sul campo $A/\mathfrak{p}$ e non è $0$ per la fattorizzazione unica. Un ideale $J$ con $I\mathfrak{p} \subseteq J \subseteq I$ dà $\mathfrak{p} \subseteq I^{-1}J \subseteq A$, quindi $J$ è $I\mathfrak{p}$ oppure $I$. Dunque la dimensione di $I/I\mathfrak{p}$ è $1$.
2. Per $\alpha = a + b\sqrt d$ gli elementi della base $1$, $\sqrt d$ vanno in $a + b\sqrt d$ e $bd + a\sqrt d$ quando si moltiplica per $\alpha$. Il determinante è $a^2 - db^2 = N(\alpha)$. L'indice dell'immagine di una matrice intera è il valore assoluto del suo determinante, quando questo non è $0$, per la forma normale di Smith (@thm:snf-smith).
:::

::: lean lem:dede-norm
:::

Se $N(I) = n$, allora $n \cdot 1 = 0$ in $A/I$, quindi $n \in I$ e $I$ divide $(n)$. Così per trovare gli ideali di norma piccola si scompongono i numeri primi.

::: proposition prop:dede-quadratic-primes (Numeri primi in $\mathbb{Z}[\sqrt d]$)
Sia $d \ne 0, 1$ privo di quadrati con $d \equiv 2, 3 \pmod 4$, $A = \mathbb{Z}[\sqrt d]$, e $p$ un numero primo.

1. Se $r^2 \equiv d \pmod p$ per un intero $r$, allora $\mathfrak{p} = (p, \sqrt d - r)$ e $\mathfrak{p}' = (p, \sqrt d + r)$ sono primi di norma $p$, e $(p) = \mathfrak{p}\mathfrak{p}'$. Coincidono esattamente quando $p \mid 2r$.
2. Se $d$ non è un quadrato modulo $p$, allora $(p)$ è un primo di norma $p^2$.
:::

::: proof
Per la @prop:intx-quadratic, $A$ è integralmente chiuso, quindi è un dominio di Dedekind, e $A/(p) \cong \mathbb{F}_p[x]/(x^2 - d)$.

1. La sostituzione di $\sqrt d$ con $r$ definisce un omomorfismo di anelli $A \to \mathbb{F}_p$ con nucleo $\mathfrak{p}$, quindi $\mathfrak{p}$ è un primo di norma $p$. Lo stesso vale per $\mathfrak{p}'$ con $-r$. Il prodotto $\mathfrak{p}\mathfrak{p}'$ è generato da $p^2$, $p(\sqrt d + r)$, $p(\sqrt d - r)$ e $d - r^2$, tutti in $(p)$. Sia $\mathfrak{p}\mathfrak{p}'$ sia $(p)$ hanno norma $p^2$, quindi coincidono. Se $\mathfrak{p} = \mathfrak{p}'$, allora $2r \in \mathfrak{p} \cap \mathbb{Z} = p\mathbb{Z}$. Se $p \mid 2r$, allora $\sqrt d + r = (\sqrt d - r) + 2r \in \mathfrak{p}$, e gli ideali coincidono.
2. Il polinomio $x^2 - d$ è irriducibile su $\mathbb{F}_p$, quindi $A/(p)$ è un campo con $p^2$ elementi.
:::

::: lean prop:dede-quadratic-primes
:::

::: algorithm alg:dede-factor (I fattori primi di $(p)$ in $\mathbb{Z}[\sqrt d]$)
Ingressi: un numero primo $p$ e un $d \ne 0, 1$ privo di quadrati. Uscita: i fattori primi di $(p)$ con le ripetizioni, oppure un errore se $\mathbb{Z}[\sqrt d]$ non è integralmente chiuso.

```go file=examples/A7/dedekind/dedekind.go region=factor
if mod(d, 4) == 1 {
    return nil, fmt.Errorf("Z[√%d] is not integrally closed", d)
}
for r := int64(0); r < p; r++ {
    if mod(r*r-d, p) == 0 { // a root r of x^2 - d modulo p
        one := Generated(d, Elem{p, 0}, Elem{-r, 1})
        two := Generated(d, Elem{p, 0}, Elem{r, 1})
        return []Ideal{one, two}, nil // equal when 2r = 0 modulo p
    }
}
return []Ideal{Generated(d, Elem{p, 0})}, nil // no root: (p) is prime
```
:::

Per $d \equiv 1 \pmod 4$ l'anello $\mathbb{Z}[\sqrt d]$ non è un dominio di Dedekind, e la scomposizione non vale in $2$. L'unico primo che contiene $2$ è $I = (2, 1 + \sqrt d)$. Poiché $(1 + \sqrt d)^2 = 2(1 + \sqrt d) + (d - 1)$ e $4 \mid d - 1$, si ottiene $I^2 = 2I$. Se $(2)$ fosse un prodotto di primi, sarebbe una potenza di $I$. Ma $I$ e $I^2 = 2I$ hanno indice $2$ e $8$, mentre $(2)$ ha indice $4$.

## Il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$

Consideriamo $\mathbb{Z}[\sqrt{-5}]$ nel piano complesso. Un ideale non nullo $I$ è un reticolo, e il quadrato del valore assoluto di $\alpha$ è $N(\alpha)$. In $\mathbb{Z}[\sqrt d]$ con $d > 0$ la norma non è il quadrato di un valore assoluto, quindi il ragionamento che segue vale solo per $d < 0$. L'*area* di un reticolo è l'area del parallelogramma costruito su una sua base. Per tutto l'anello è $\sqrt 5$, e per $I$ è $\sqrt 5\,N(I)$.

::: lemma lem:dede-short-vector (Un vettore corto in un reticolo)
Sia $\Lambda = \mathbb{Z}\alpha_1 + \mathbb{Z}\alpha_2 \subset \mathbb{C}$ un reticolo di area $\Delta > 0$. Un $\alpha \in \Lambda$ non nullo di valore assoluto minimo soddisfa $|\alpha|^2 \le \frac{2}{\sqrt 3}\Delta$.
:::

::: proof
Poiché $\alpha$ è il più corto, $\alpha/m \notin \Lambda$ per $m \ge 2$. Dunque le sue coordinate nella base $\alpha_1, \alpha_2$ sono coprime e $\alpha$ fa parte di una base $\alpha, \beta$ di $\Lambda$. Sia $h$ la distanza di $\beta$ dalla retta $\mathbb{R}\alpha$, così che $\Delta = |\alpha|h$. Aggiungendo a $\beta$ un multiplo di $\alpha$, possiamo supporre che il piede della perpendicolare da $\beta$ alla retta disti al più $|\alpha|/2$ da $0$. Allora
$$ |\alpha|^2 \le |\beta|^2 \le \tfrac14|\alpha|^2 + h^2 , $$
e quindi $h \ge \frac{\sqrt 3}{2}|\alpha|$ e $\Delta = |\alpha|h \ge \frac{\sqrt 3}{2}|\alpha|^2$.
:::

::: lean lem:dede-short-vector
:::

Quindi ogni ideale non nullo $I$ di $\mathbb{Z}[\sqrt{-5}]$ contiene un $\alpha$ non nullo con
$$ N(\alpha) \le \frac{2}{\sqrt 3}\sqrt 5\,N(I) < 3N(I) , $$ {#eq:dede-short-bound}
perché $2\sqrt 5/\sqrt 3 = \sqrt{20/3} < 3$. La @fig:dede-lattice-bound mostra il caso $I = Q$.

::: figure fig:dede-lattice-bound {fig=a7-dede-lattice-bound width=0.62}
L'ideale $Q$ come reticolo, con il disco di centro $0$ e raggio $r$, dove $r^2 = \sqrt{20/3} \cdot N(Q)$ vale circa $7{,}75$. La limitazione garantisce un punto non nullo di $Q$ nel disco. I vettori più corti sono $\pm(1 + \sqrt{-5})$, di norma $6$.
:::

::: proposition prop:dede-class-z-sqrt-5 (Il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$)
Il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$ ha ordine $2$. È generato dalla classe di $P = (2, 1 + \sqrt{-5})$.
:::

::: proof
Sia $A = \mathbb{Z}[\sqrt{-5}]$ e prendiamo una classe. Sia $I$ un ideale di $A$ nella classe inversa. Scegliamo $\alpha \in I$ come nell'@eq:dede-short-bound e poniamo $J = \alpha I^{-1}$. Questo è un ideale di $A$, poiché $\alpha A \subseteq I$, e appartiene alla classe data. Da $IJ = \alpha A$ e dal @lem:dede-norm si ottiene $N(J) = N(\alpha)/N(I) < 3$. Se $N(J) = 1$, allora $J = A$. Se $N(J) = 2$, allora $J$ divide $(2) = P^2$, quindi $J = P$. Dunque ogni classe è $[A]$ oppure $[P]$.

Queste due sono distinte. Un generatore di $P$ avrebbe norma $2$, e $a^2 + 5b^2 = 2$ non ha soluzioni intere.
:::

::: lean prop:dede-class-z-sqrt-5
:::

La dimostrazione è anche un metodo: la @fig:dede-class-group lo usa per ordinare gli ideali di norma piccola. Se $I$ e $J$ non sono principali, allora $IJ$ lo è. Nell'@eq:dede-four-products ogni ideale principale ha un numero pari di fattori della classe di $P$. Un numero irriducibile di $\mathbb{Z}[\sqrt{-5}]$ dà o un ideale primo principale o un prodotto di due primi non principali.

::: figure fig:dede-class-group {fig=a7-dede-class-group width=0.9}
Tutti gli ideali di $\mathbb{Z}[\sqrt{-5}]$ di norma al più $10$, ordinati per classe. A sinistra, quelli principali, con un generatore. A destra, la classe di $P$, con $S = (7, \sqrt{-5} - 3)$ e $S' = (7, \sqrt{-5} + 3)$. La linea tratteggiata sta subito dopo la norma $2$: per la @prop:dede-class-z-sqrt-5 ogni classe ha già un ideale prima di questa linea.
:::

Per un ideale di norma prima $p$ basta controllare una sola equazione: l'ideale è principale esattamente quando $a^2 + 5b^2 = p$ ha una soluzione. In questo caso gli ideali generati da $a \pm b\sqrt{-5}$ sono primi di norma $p$, e per la @prop:dede-quadratic-primes non ce ne sono altri.

::: algorithm alg:dede-principal (Primi principali di norma $p$ in $\mathbb{Z}[\sqrt{-5}]$)
Ingressi: un numero primo $p$. Uscita: un numero $a + b\sqrt{-5}$ di norma $p$, se esiste.

```go file=examples/A7/dedekind/dedekind.go region=principal
for b := int64(0); 5*b*b <= p; b++ {
    for a := int64(0); a*a+5*b*b <= p; a++ {
        if a*a+5*b*b == p {
            return Elem{a, b}, true // a + b√-5 has norm p
        }
    }
}
return Elem{}, false
```
:::

Le verifiche trovano i generatori $\sqrt{-5}$ per $p = 5$ e $3 + 2\sqrt{-5}$ per $p = 29$, e nessuno per $2$, $3$, $7$ e $23$. Il teorema di Minkowski sui punti di un reticolo estende il ragionamento a ogni campo numerico e mostra che il gruppo delle classi di $\mathcal{O}_L$ è sempre finito. È un teorema di T2. Per altri domini di Dedekind il gruppo delle classi può essere infinito.

::: check chk:dede-class-group
1. $PQ$ è principale? $PQQ'$?
2. Dimostra che $Q^2$ è principale e trova un generatore.
3. Quale limitazione per $N(J)$ dà la dimostrazione per $\mathbb{Z}[i]$? Che cosa dice di $\operatorname{Cl}(\mathbb{Z}[i])$?
:::
