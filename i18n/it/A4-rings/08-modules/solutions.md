---
title: Soluzioni
source: content/A4-rings/08-modules/solutions.md
source_hash: "64f58e4c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:modh-modules
1. $\mathbb{Z}$ non è un modulo su $\mathbb{Q}$: il prodotto $\tfrac12 \cdot 1 = \tfrac12$ non appartiene a $\mathbb{Z}$. $\mathbb{Q}$ è un modulo su $\mathbb{Z}$, poiché ogni gruppo abeliano lo è (@prop:modh-abelian-z).
2. $4 \cdot 5 = 20 = 2$ e $(-2) \cdot 3 = -6 = 0$ in $\mathbb{Z}/6$.
3. $T(1, 2) = (2, 0)$ e $T^2(1, 2) = T(2, 0) = (0, 0)$. Quindi $(x^2 + 3x + 1) \cdot (1, 2) = (0, 0) + (6, 0) + (1, 2) = (7, 2)$.
4. $n \mapsto n + 1$ non è un omomorfismo, poiché manda $0$ in $1$. $n \mapsto 3n$ lo è.
:::

::: answer chk:modh-submodules
1. Il primo insieme è un sottomodulo: se $a + b$ e $c + d$ sono pari, lo è anche $r(a + b) + (c + d)$. Il secondo non lo è: $(1, 0)$ e $(0, 1)$ vi appartengono, ma la loro somma $(1, 1)$ no.
2. I sottomoduli sono i sottospazi $T$-invarianti. Una retta invariante è generata da un autovettore, e gli autovettori di $\operatorname{diag}(1, 2)$ sono i multipli non nulli di $e_1$ e di $e_2$. Quindi i sottomoduli sono $0$, $\mathbb{R}e_1$, $\mathbb{R}e_2$ e $\mathbb{R}^2$.
3. $\varphi(5, 7) = 15 - 7 = 8 = 2$ in $\mathbb{Z}/6$, e $\varphi(0, j) = -j$. Quindi $(5, 7)$ appartiene alla classe di $(0, 4)$.
:::

::: answer chk:modh-homomorphisms
1. Ce ne sono $\gcd(12, 18) = 6$, per la @prop:modh-hom-cyclic. I loro valori in $1$ sono i multipli di $18/6 = 3$: $0, 3, 6, 9, 12, 15$.
2. $6x = 0$ in $\mathbb{Z}/9$ esattamente quando $3 \mid x$, quindi il nucleo è $\{0, 3, 6\}$. L'immagine è $\{0, 6, 3\}$, lo stesso insieme. Il conucleo è $(\mathbb{Z}/9)/\{0, 3, 6\} \cong \mathbb{Z}/3$.
3. $x \mapsto 2x$ è un omomorfismo: il suo valore in $1$ è $2$, e $3 \cdot 2 = 6 = 0$ in $\mathbb{Z}/6$. L'applicazione $x \mapsto x$ non è ben definita: $3 = 0$ in $\mathbb{Z}/3$, ma $3 \neq 0$ in $\mathbb{Z}/6$.
:::

::: answer chk:modh-direct-sums
1. $\mathbb{Z}/10 = \{0, 5\} \oplus \{0, 2, 4, 6, 8\}$. I due si intersecano in $0$, e la somma ha $2 \cdot 5 = 10$ elementi.
2. Sì. Il sottomodulo $D = \mathbb{Z}(1, 1)$ ha il complemento $K = \mathbb{Z}(1, 0)$: $D \cap K = 0$, e $D + K$ contiene $(1, 0)$ e $(1, 1) - (1, 0) = (0, 1)$.
3. No. In $\mathbb{Z}/4$ l'elemento $1$ ha ordine $4$. In $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ ogni elemento $y$ soddisfa $2y = 0$.
:::

::: answer chk:modh-free
1. I vettori $(1, 1)$ e $(1, -1)$ formano una base. Ogni $(a, b)$ con $a + b$ pari è $s(1, 1) + t(1, -1)$ con $s = (a + b)/2$ e $t = (a - b)/2$, che sono interi, e solo in questo modo.
2. La prima matrice ha determinante $4 - 3 = 1$, quindi è un automorfismo di $\mathbb{Z}^2$ (@prop:modh-free-matrices). La seconda ha determinante $2$, che non è un elemento invertibile di $\mathbb{Z}$, quindi non lo è: $(1, 0)$ non appartiene alla sua immagine.
3. $\mathbb{Z}[x]$ è libero, con base $1, x, x^2, \dots$. $\mathbb{Z}[\tfrac12]$ non è libero, per la dimostrazione della @prop:modh-q-not-free: due suoi elementi qualsiasi sono sempre dipendenti, e per ogni suo elemento $q \neq 0$, $q/2$ vi appartiene ma non a $\mathbb{Z}q$ (@exr:modh-q-not-free).
:::

::: answer chk:modh-exact
1. Esatta: $f$ è ben definita poiché $3 \cdot 3 = 0$ in $\mathbb{Z}/9$, ed è iniettiva poiché $3x = 0$ in $\mathbb{Z}/9$ solo per $x = 0$ in $\mathbb{Z}/3$. L'applicazione $g$ è suriettiva, e $\ker g = \{0, 3, 6\} = \operatorname{im} f$. Non si spezza: $\mathbb{Z}/9$ ha un elemento di ordine $9$, mentre $\mathbb{Z}/3 \oplus \mathbb{Z}/3$ non ne ha alcuno.
2. Esatta: $\operatorname{im} f = \{0, 3\} = \ker g$, $f$ è iniettiva e $g$ è suriettiva. Si spezza: $s(x) = 4x$ è un omomorfismo $\mathbb{Z}/3 \to \mathbb{Z}/6$, poiché $3 \cdot 4 = 12 = 0$ in $\mathbb{Z}/6$, e $g(s(1)) = 4 = 1$ in $\mathbb{Z}/3$.
3. $s(t) = (t, 0, 0)$ soddisfa $\varphi(s(t)) = t$. Il nucleo ha per base $(1, -1, 0)$ e $(0, 1, -1)$: se $a + b + c = 0$, allora $(a, b, c) = a(1, -1, 0) + (a + b)(0, 1, -1)$, e i due vettori sono indipendenti.
:::

::: answer chk:modh-torsion
1. Un elemento $(x, a, b)$ è di torsione esattamente quando $a = b = 0$. Quindi il sottomodulo di torsione è $\mathbb{Z}/6 \oplus 0 \oplus 0$.
2. Un intero annulla $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ esattamente quando è un multiplo di $4$ e di $6$. Quindi l'annullatore è $12\mathbb{Z}$.
3. $T(1, 0) = (0, 0)$, quindi $x \in \operatorname{Ann}((1, 0))$, e nessun polinomio costante non nullo annulla $(1, 0)$. Quindi $\operatorname{Ann}((1, 0)) = (x)$. Per $(0, 1)$: $T(0, 1) = (1, 0)$ e $T^2(0, 1) = 0$. Un polinomio $c_0 + c_1 x + \dots$ annulla $(0, 1)$ esattamente quando $c_0 (0, 1) + c_1 (1, 0) = 0$, cioè $c_0 = c_1 = 0$. Quindi $\operatorname{Ann}((0, 1)) = (x^2)$.
:::

::: answer chk:modh-presentations
1. La matrice $3 \times 2$ con colonne $(4, 0, 0)$ e $(0, 6, 0)$: tre generatori, con $4e_1 = 0$ e $6e_2 = 0$, e nessuna relazione su $e_3$.
2. $\det A = 16 - 36 = -20$, quindi il modulo ha $20$ elementi.
3. L'unica riga è $(4 \ \ 6)$. I passi 3 e 4 la trasformano in $(6 \ \ 4)$, poi $(4 \ \ 2)$, poi $(2 \ \ 0)$. Il pivot è $2$, e il modulo è $\mathbb{Z}/(4\mathbb{Z} + 6\mathbb{Z}) = \mathbb{Z}/2$.
:::

## Esercizi

::: solution exr:modh-modules-or-not
1. Sì. $\mathbb{R}$ è uno spazio vettoriale sul sottocampo $\mathbb{Q}$, come nel punto 4 dell'@ex:modh-examples.
2. No. Il prodotto $\tfrac12 \cdot 1$ non appartiene a $\mathbb{Z}$.
3. Sì. Il prodotto è ben definito: se $a \equiv a'$ modulo $4$, allora $ab \equiv a'b$ modulo $2$; se $b \equiv b'$ modulo $2$, allora $ab \equiv ab'$ modulo $2$. Gli assiomi valgono perché valgono in $\mathbb{Z}$. Questo è il modulo dato dall'omomorfismo di anelli $\mathbb{Z}/4 \to \mathbb{Z}/2$.
4. No. Il prodotto non è ben definito: $0 = 2$ in $\mathbb{Z}/2$, ma $0 \cdot 1 = 0$ e $2 \cdot 1 = 2$ sono diversi in $\mathbb{Z}/4$.
:::

::: solution exr:modh-submodules-z12
1. Per l'@ex:modh-correspondence ce ne sono sei, uno per ogni divisore $d$ di $12$: i sottogruppi $d\mathbb{Z}/12\mathbb{Z}$ generati da $d$, con $12/d$ elementi. Sono $\{0\}$, $\{0, 6\}$, $\{0, 4, 8\}$, $\{0, 3, 6, 9\}$, $\{0, 2, 4, 6, 8, 10\}$ e $\mathbb{Z}/12$. Quello generato da $d$ è contenuto in quello generato da $d'$ esattamente quando $d' \mid d$, quindi il disegno è il reticolo dei divisori di $12$, capovolto.
2. Gli stessi sei. Il prodotto per $r + 12\mathbb{Z}$ è il prodotto per l'intero $r$, quindi un sottogruppo è chiuso rispetto agli scalari di $\mathbb{Z}/12$ esattamente quando lo è rispetto a quelli di $\mathbb{Z}$.
3. Tutti e sei sono ciclici: ciascuno è generato da $d$.
:::

::: solution exr:modh-is-hom
1. Sì: $2(a + a') - (b + b') = (2a - b) + (2a' - b')$ e $2(ra) - rb = r(2a - b)$.
2. No: $2 \cdot 1 = 2$ viene mandato in $4$, ma $2 \cdot 1^2 = 2$.
3. Sì: è ben definita, poiché $3 \mid 6$, e conserva somme e multipli.
4. L'applicazione $v \mapsto -v$ è un omomorfismo, poiché $T(-v) = -Tv$. La proiezione $P(a, b) = (a, 0)$ non lo è: $PT(1, 0) = P(0, 1) = (0, 0)$, ma $TP(1, 0) = T(1, 0) = (0, 1)$. Quindi $P(x \cdot v) \neq x \cdot P(v)$ per $v = (1, 0)$.
:::

::: solution exr:modh-presentation-z2-z
1. $\mathbb{Z}/2 \oplus \mathbb{Z}$: la colonna $\binom{2}{0}$. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$: la matrice $\operatorname{diag}(4, 6)$. $\mathbb{Z}^3$: la colonna nulla di lunghezza $3$, una relazione che non dice nulla.
2. Il determinante è $4 - 6 = -2$, quindi il modulo ha due elementi, per la @prop:modh-quotient-order. È $\mathbb{Z}/2$, l'unico gruppo con due elementi.
:::

::: solution exr:modh-hom-zm-zn
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18) \cong \mathbb{Z}/6$, con valori $0, 3, 6, 9, 12, 15$ in $1$, per la @prop:modh-hom-cyclic. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/5, \mathbb{Z}/7) = 0$, poiché $\gcd(5, 7) = 1$: l'unico valore in $1$ è $0$.
2. Il primo enunciato è la @prop:modh-hom-from-r con $R = \mathbb{Z}$. Per il secondo, un omomorfismo $\varphi: \mathbb{Z}/n \to \mathbb{Z}$ soddisfa $n\varphi(1) = \varphi(n \cdot 1) = \varphi(0) = 0$ in $\mathbb{Z}$, quindi $\varphi(1) = 0$ e $\varphi = 0$.
3. Sia $\varphi: \mathbb{Q} \to \mathbb{Z}$ un omomorfismo e $q \in \mathbb{Q}$. Per ogni $n \geq 1$, $\varphi(q) = \varphi(n \cdot \tfrac{q}{n}) = n\varphi(\tfrac{q}{n})$, quindi $n$ divide $\varphi(q)$. L'unico intero che ogni $n \geq 1$ divide è $0$.
:::

::: solution exr:modh-ideal-free
1. Per $a, b \in I$, $b \cdot a - a \cdot b = 0$. Se $a$ e $b$ non sono entrambi $0$, questa è una relazione con coefficienti non nulli. Se uno di essi è $0$, diciamo $a$, allora $1 \cdot a = 0$ è una relazione.
2. Se $I$ è libero, una base ha al più un elemento per il punto 1, e non è vuota, poiché $I \neq 0$. Quindi $I = Ra$ per l'elemento di base $a$, e $I$ è principale. Viceversa, se $I = Ra$ con $a \neq 0$, allora $ra = 0$ implica $r = 0$, poiché $R$ è un dominio d'integrità. Quindi $\{a\}$ è una base.
3. Per il punto 2 basta che $(2, x)$ non sia principale. Se $(2, x) = (f)$, allora $f$ divide $2$, quindi $f = \pm 1$ oppure $\pm 2$. Ma $\pm 2$ non divide $x$, e $1 \notin (2, x)$, poiché ogni elemento $2g + xh$ ha termine noto pari.
:::

::: solution exr:modh-q-not-free
1. Supponiamo $\mathbb{Q} = \mathbb{Z}q_1 + \dots + \mathbb{Z}q_k$ con $q_i = a_i / b_i$. Sia $b = b_1 \cdots b_k$. Allora ogni elemento di $\mathbb{Q}$ è un multiplo intero di $1/b$. Ma $1/(2b)$ non lo è, poiché $1/(2b) = n/b$ darebbe $n = 1/2$.
2. $\mathbb{Z}[\tfrac12]$ è un sottomodulo di $\mathbb{Q}$, e $\mathbb{Q}$ è privo di torsione: $nq = 0$ con $n \neq 0$ implica $q = 0$. Due suoi elementi qualsiasi sono dipendenti, come nella dimostrazione della @prop:modh-q-not-free, quindi una base sarebbe formata da un singolo elemento $q = a/2^k \neq 0$. Ma $q/2 = a/2^{k+1}$ appartiene a $\mathbb{Z}[\tfrac12]$ e non a $\mathbb{Z}q$.
:::

::: solution exr:modh-torsion-quotient
Scriviamo $f_1 = (1, 2)$ e $f_2 = (0, 1)$. Formano una base di $\mathbb{Z}^2$, poiché $(a, b) = af_1 + (b - 2a)f_2$ e $(2, 4) = 2f_1$.

1. $2(1, 2) = (2, 4)$ appartiene a $\mathbb{Z}(2, 4)$, quindi la classe di $f_1$ è annullata da $2$. Non è $0$, poiché $(1, 2)$ non è un multiplo intero di $(2, 4)$.
2. Sia $n(a, b) \in \mathbb{Z}(2, 4)$ con $n \neq 0$. Nella base $f_1, f_2$ il membro di destra non ha componente $f_2$, quindi $n(b - 2a) = 0$, e $b = 2a$. Quindi le classi di torsione sono le classi di $af_1$, che sono $0$ e la classe di $f_1$. Allora $M_{\mathrm{tors}} \cong \mathbb{Z}/2$, e $M/M_{\mathrm{tors}} = \mathbb{Z}^2 / \mathbb{Z}f_1 \cong \mathbb{Z}$, tramite $(a, b) \mapsto b - 2a$.
3. L'automorfismo $(a, b) \mapsto (a, b - 2a)$ di $\mathbb{Z}^2$ manda $f_1$ in $e_1$ e $(2, 4)$ in $(2, 0)$. Quindi $M \cong \mathbb{Z}^2/\mathbb{Z}(2, 0) \cong \mathbb{Z}/2 \oplus \mathbb{Z}$.
:::

::: solution exr:modh-invariant-subspaces
1. Un sottomodulo $W$ di $V_T$ è chiuso rispetto alle somme e rispetto agli scalari costanti, quindi è un sottospazio. È chiuso rispetto a $x$, quindi $T(W) \subseteq W$. Viceversa, un sottospazio invariante è chiuso rispetto a ogni potenza $T^i$, e quindi rispetto a ogni $f(T) = \sum c_i T^i$.
2. Per $\operatorname{diag}(1, 2)$: $0$, $\mathbb{R}e_1$, $\mathbb{R}e_2$ e $\mathbb{R}^2$, come nell'@chk:modh-submodules. Per $T(a, b) = (b, 0)$: una retta invariante è generata da un autovettore. Da $(b, 0) = \lambda(a, b)$ si ottiene $\lambda b = 0$ e $b = \lambda a$, quindi $b = 0$. I sottomoduli sono $0$, $\mathbb{R}e_1$ e $\mathbb{R}^2$.
3. Per $v \neq 0$, i vettori $v$ e $Tv$ sono indipendenti, poiché $Tv$ è $v$ ruotato di un angolo retto. Quindi $\mathbb{R}[x]v \supseteq \mathbb{R}v + \mathbb{R}Tv = \mathbb{R}^2$, e $v$ genera. L'annullatore di $v$ contiene $x^2 + 1$. Nessun polinomio non nullo di grado al più $1$ annulla $v$, poiché $c_0 v + c_1 Tv = 0$ impone $c_0 = c_1 = 0$. Quindi $\operatorname{Ann}(v) = (x^2 + 1)$: è $(g)$ per il polinomio monico $g$ di grado minimo in esso, e $g = x^2 + 1$. Per la @prop:modh-cyclic, $V_T \cong \mathbb{R}[x]/(x^2 + 1)$.
:::

::: solution exr:modh-cokernel
Per $A$: $A(u, v) = (u + 2v)(2, 1)$. Il nucleo è $\mathbb{Z}(2, -1)$, l'immagine è $\mathbb{Z}(2, 1)$. L'applicazione $\psi(a, b) = a - 2b$ da $\mathbb{Z}^2$ su $\mathbb{Z}$ ha nucleo $\mathbb{Z}(2, 1)$, quindi il conucleo è isomorfo a $\mathbb{Z}$.

Per $B$: il nucleo è $0$, l'immagine è $2\mathbb{Z} \oplus 4\mathbb{Z}$, e il conucleo è $\mathbb{Z}/2 \oplus \mathbb{Z}/4$.
:::

::: solution exr:modh-isomorphism-proof
1. Sia $K = \ker\varphi$. Se $m + K = m' + K$, allora $m - m' \in K$, quindi $\varphi(m) = \varphi(m')$, e $\bar\varphi$ è ben definita. È un omomorfismo: $\bar\varphi(r(m + K) + (m' + K)) = \varphi(rm + m') = r\varphi(m) + \varphi(m')$. Se $\bar\varphi(m + K) = 0$, allora $m \in K$, e $m + K$ è lo zero di $M/K$. Quindi $\bar\varphi$ è iniettiva. La sua immagine è $\operatorname{im}\varphi$.
2. Con $A = 4\mathbb{Z}$ e $B = 6\mathbb{Z}$: $A + B = 2\mathbb{Z}$ e $A \cap B = 12\mathbb{Z}$. Quindi $(4\mathbb{Z} + 6\mathbb{Z})/6\mathbb{Z} \cong 4\mathbb{Z}/12\mathbb{Z}$, che è ciclico di ordine $3$, generato da $4$.
3. Sia $p: M \to N$ un omomorfismo con $p(n) = n$ su $N$ (@prop:modh-summand). La sua restrizione a $L$ è un omomorfismo $L \to N$ che fissa $N$, quindi $N$ è un addendo diretto di $L$. Il viceversa è falso: $N = L = 2\mathbb{Z}$ è un addendo diretto di $L$, ma non di $M = \mathbb{Z}$ (@ex:modh-not-summand).
:::

::: solution exr:modh-rank-proof
1. Sia $\varphi: R^m \to R^n$ suriettiva, e $\mathfrak{m}$ un ideale massimale, con $k = R/\mathfrak{m}$. Come nella dimostrazione del @thm:modh-rank, $\varphi$ induce un'applicazione $k$-lineare $k^m \cong R^m/\mathfrak{m}R^m \to R^n/\mathfrak{m}R^n \cong k^n$. È suriettiva, poiché $\varphi$ lo è. Un'applicazione lineare suriettiva su $k^n$ ha rango $n$, e il suo rango è al più $m$. Quindi $m \geq n$.
2. Se un modulo libero di rango $n$ è generato da $m$ elementi, allora la @prop:modh-quotient-of-free dà un'applicazione $R^m \to R^n$ suriettiva. Quindi $m \geq n$.
3. La dimostrazione richiede un ideale massimale, e l'anello nullo non ne ha alcuno: il suo unico ideale è l'anello stesso. Sull'anello nullo ogni modulo è $0$, quindi $R^m \cong R^n$ per ogni $m$ e $n$.
:::

::: solution exr:modh-splitting-lemma
Poniamo $k(m) = (r(m), g(m))$. È un omomorfismo $M \to N \oplus P$.

È iniettiva. Se $r(m) = 0$ e $g(m) = 0$, allora $m = f(n)$ per un certo $n$, per l'esattezza in $M$. Allora $n = rf(n) = r(m) = 0$, quindi $m = 0$.

È suriettiva. Dato $(n, p)$, scegliamo $m_0$ con $g(m_0) = p$, e poniamo $m = m_0 + f(n - r(m_0))$. Allora $g(m) = p$, poiché $gf = 0$, e $r(m) = r(m_0) + n - r(m_0) = n$.

Sia $h = k^{-1}$. Poiché $k(f(n)) = (rf(n), gf(n)) = (n, 0)$, si ottiene $h(n, 0) = f(n)$. La seconda componente di $k(h(n, p)) = (n, p)$ è $g(h(n, p))$, quindi $g(h(n, p)) = p$.
:::

::: solution exr:modh-not-finitely-generated
1. Supponiamo $I = (f_1, \dots, f_k)$. Gli $f_i$ coinvolgono solo un numero finito di variabili, diciamo tra $x_1, \dots, x_N$. Allora $x_{N+1} = \sum_i g_i f_i$ per alcuni $g_i \in R$. Applichiamo l'omomorfismo di anelli $R \to R$ che manda $x_1, \dots, x_N$ in $0$ e fissa le altre variabili. Ogni $f_i$ appartiene a $I$, quindi il suo termine noto è $0$, e viene mandato in $0$. Il membro di sinistra $x_{N+1}$ resta fisso. Quindi $x_{N+1} = 0$, il che è falso.
2. Il modulo $R$ è generato da $1$, e il suo sottomodulo $I$ non è finitamente generato.
3. Il nucleo di $R \to R/I$, $r \mapsto r(1 + I)$, è $I$. Una matrice di presentazione per questo generatore avrebbe un numero finito di colonne che generano $I$, e questo è escluso dal punto 1.
:::

::: solution exr:modh-noether
Una soluzione indica la sezione di [@noether1927] in cui compaiono i teoremi di isomorfismo, ed elenca le loro ipotesi. L'elenco comprende un modulo, un insieme di operatori che vi agiscono sopra, sottomoduli che gli operatori mandano in sé, e applicazioni che rispettano la somma e gli operatori. Poi confronta queste ipotesi con quelle del @thm:modh-isomorphism-theorems, e indica di quali l'articolo non ha bisogno, per esempio un anello di scalari commutativo. Con le nostre parole, il primo teorema si enuncia così. Se $\varphi$ è un omomorfismo di $M$ su $N$, allora $N$ è isomorfo al quoziente di $M$ per il sottomodulo degli elementi che $\varphi$ manda in $0$. L'esercizio vuole far vedere che l'articolo dimostra i teoremi una volta sola, per i moduli, e poi li usa per gli ideali.
:::

::: solution exr:modh-projective
1. È la @prop:modh-free-splits.
2. Sia $P$ proiettivo. Per la @prop:modh-quotient-of-free esiste un'applicazione suriettiva $\pi: F \to P$ con $F$ libero. La successione $0 \to \ker\pi \to F \to P \to 0$ si spezza, quindi $F \cong \ker\pi \oplus P$ per il @thm:modh-split, e $P$ è un addendo diretto di $F$. Viceversa, sia $F = P \oplus Q$ libero, e sia $0 \to N \to M \xrightarrow{g} P \to 0$ esatta. L'applicazione $g'(m, q) = (g(m), q)$ da $M \oplus Q$ su $P \oplus Q = F$ si spezza per il punto 1: esiste $s'$ con $g's' = \mathrm{id}$. Scriviamo $s'(p, 0) = (m, q)$. Allora $(g(m), q) = (p, 0)$, quindi $s(p) = m$ definisce un omomorfismo $s: P \to M$ con $gs = \mathrm{id}_P$.
3. Su $\mathbb{Z}$, la successione $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ non si spezza (@ex:modh-split), quindi $\mathbb{Z}/n$ non è proiettivo. Su $\mathbb{Z}/n$, il modulo $\mathbb{Z}/n$ è libero, con base $1$, quindi è proiettivo. In $\mathbb{Z}/6 = \{0, 3\} \oplus \{0, 2, 4\}$ (@ex:modh-z6) entrambe le parti sono $\mathbb{Z}/6$-sottomoduli. Quindi $\{0, 2, 4\}$ è un addendo diretto dello $\mathbb{Z}/6$-modulo libero $\mathbb{Z}/6$, ed è proiettivo per il punto 2. Non è libero, per il punto 4 dell'@ex:modh-free.
:::

::: solution exr:modh-zmodule-compute
1. `Order` restituisce $20$ per la prima matrice, poiché il suo determinante è $-20$. La seconda matrice ha rango $1$: la sua seconda riga è $\tfrac32$ volte la prima, quindi la seconda riga della forma a scala non ha pivot e il modulo è infinito. La terza matrice ha determinante $-3$, e l'ordine è $3$.
2. La forma a scala è $H = \begin{pmatrix} 2 & 0 \\ -2 & 10 \end{pmatrix}$, quindi `Elements` elenca i $20$ vettori $(v_1, v_2)$ con $0 \leq v_1 \leq 1$ e $0 \leq v_2 \leq 9$. La classe di $e_1$ ha ordine $10$. Un multiplo $te_1$ appartiene al sottomodulo generato dalle colonne solo se $t = 2s$ è pari. Allora $(2s, 0) - s(2, -2) = (0, 2s)$ deve appartenere a $\mathbb{Z}(0, 10)$, quindi $5 \mid s$. Quindi nessun elemento ha ordine $20$, e il modulo non è ciclico. Il Capitolo 9 mostra che è $\mathbb{Z}/2 \oplus \mathbb{Z}/10$.
3. Un'esecuzione con $10^5$ matrici per ogni $N$ ha prodotto queste frazioni. Per $N = 5$: $0{,}0408$ dei moduli erano $0$ e $0{,}0559$ erano infiniti. Per $N = 20$: $0{,}0029$ e $0{,}0059$. Per $N = 100$: $0{,}0001$ e $0{,}0005$. Entrambe le frazioni calano rapidamente al crescere di $N$, poiché il determinante si distribuisce su più valori. Quindi una matrice a interi casuale presenta quasi sempre un modulo finito con più di un elemento.
:::
