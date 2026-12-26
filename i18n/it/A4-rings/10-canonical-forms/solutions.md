---
title: Soluzioni
source: content/A4-rings/10-canonical-forms/solutions.md
source_hash: "fc1fabd2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:canf-module
1. Sì. Per $v = e_1 + e_2$, $Av = (1, 2)$, e $v, Av$ sono indipendenti, quindi $v$ genera $V_A$. $\operatorname{Ann}(V_A) = (m_A) = ((x - 1)(x - 2))$, e $\operatorname{Ann}(e_1) = (x - 1)$, poiché $Ae_1 = e_1$.
2. Qui $x$ agisce come $1$, quindi ogni sottospazio è un sottomodulo, e $V_A = Fe_1 \oplus Fe_2$. Ogni retta $Fe_i$ è ciclica con annullatore $(x - 1)$, quindi è isomorfa a $F[x]/(x - 1)$. Per ogni $v$, $F[x]\,v = Fv$ ha dimensione al più $1$, quindi nessun $v$ genera $V_A$.
3. I sottospazi $A$-invarianti: $0$, la retta $\mathbb{R}e_1$ e $\mathbb{R}^2$. Una retta $\mathbb{R}v$ con $v = (a, b)$ e $b \neq 0$ non è invariante, poiché $Av = (b, 0)$ non è un multiplo di $v$.
:::

::: answer chk:canf-presentation
1. $xI - A = \begin{pmatrix} x - 1 & -1 \\ 0 & x - 1 \end{pmatrix}$. L'elemento $-1$ è un elemento invertibile e il determinante è $(x - 1)^2$, quindi la forma normale di Smith è $\operatorname{diag}(1, (x - 1)^2)$.
2. Modulo $K$, $x e_1 \equiv Ae_1 = 2e_1$, quindi $x^2 e_1 \equiv 4 e_1$, e $x e_2 \equiv 3 e_2$. Quindi $x^2 e_1 + x e_2 \equiv (4, 3)$.
3. Il prodotto degli elementi diagonali è $\det(xI - A) = \chi_A$, a meno di un elemento invertibile, e $\chi_A$ è monico di grado $n$, quindi non è $0$.
:::

::: answer chk:canf-rational
1. $(x - 2)(x^2 + 3) = x^3 - 2x^2 + 3x - 6$, quindi
$$ R(A) = (2) \oplus (2) \oplus \begin{pmatrix} 0 & 0 & 6 \\ 1 & 0 & -3 \\ 0 & 1 & 2 \end{pmatrix} . $$
2. $A$ è già in forma canonica razionale: è una matrice a blocchi diagonali di matrici compagne $C(d_1), \dots, C(d_s)$ con $d_1 \mid \dots \mid d_s$.
3. I gradi hanno somma $2$, quindi $d_1 = x - a$ e $d_2 = x - a$. Queste sono le matrici scalari $aI$.
:::

::: answer chk:canf-similarity
1. Sì. Entrambe hanno $\chi = (x - 2)^2$, e nessuna delle due è scalare, quindi ciascuna ha l'unico fattore invariante $(x - 2)^2$.
2. La forma normale di Smith di $\operatorname{diag}(x - 1, x - 2, x - 2)$ è $\operatorname{diag}(1, x - 2, (x - 1)(x - 2))$. Quindi gli invarianti di similitudine sono $x - 2$ e $(x - 1)(x - 2)$.
3. Sì. L'ultimo fattore invariante è $m$ e il prodotto è $\chi$. Se $\deg m = 3$, l'elenco è $(m)$. Se $\deg m = 2$, l'elenco è $(\chi/m, m)$. Se $\deg m = 1$, l'elenco è $(m, m, m)$. Quindi $\chi$ e $m$ determinano l'elenco, e il @thm:canf-similarity si applica.
:::

::: answer chk:canf-jordan
1. $J_2(3) \oplus J_1(3) \oplus J_3(-1)$. I fattori invarianti sono $x - 3$ e $(x - 3)^2 (x + 1)^3$.
2. I cali sono $3$ e $2$: tre blocchi, due di dimensione almeno $2$, nessuno di dimensione almeno $3$. Quindi le dimensioni sono $2, 2, 1$.
3. $r_{k-1} - r_k$ è il numero dei divisori elementari $(x - \lambda)^e$ con $e \geq k$, per la @prop:canf-block-count. Questo numero non può crescere al crescere di $k$.
:::

::: answer chk:canf-cayley-hamilton
1. Ciascun $d_i$ divide $(x - 1)^2$ e ha grado almeno $1$, e i gradi hanno somma $6$, con $d_s = (x - 1)^2$. Gli elenchi sono $(x - 1)^2, (x - 1)^2, (x - 1)^2$; poi $x - 1, x - 1, (x - 1)^2, (x - 1)^2$; e $x - 1, x - 1, x - 1, x - 1, (x - 1)^2$.
2. No. Per il @cor:canf-char-min, $m_A$ divide $\chi_A$, ma $x^3 - x$ non divide $x^3$.
3. $A^2 = A$ dice che $x^2 - x = x(x - 1)$ annulla $A$, quindi $m_A$ divide $x(x - 1)$. I suoi fattori sono distinti e di primo grado, quindi $A$ è diagonalizzabile.
:::

::: answer chk:canf-dictionary
1. Con $\mathbb{Z}/2 \leftrightarrow F[x]/(x)$ e $\mathbb{Z}/4 \leftrightarrow F[x]/(x^2)$, l'operatore è il nilpotente $J_1(0) \oplus J_2(0)$ di dimensione $3$.
2. Ogni operatore $T$ ha un vettore $v$ con $m_{T,v} = m_T$.
3. Le partizioni di $3$ sono $3$, $2 + 1$ e $1 + 1 + 1$. Quindi ci sono $3$ gruppi e $3$ classi di matrici nilpotenti.
:::

::: answer chk:canf-finite-fields
1. $5^2 + 5 = 30$ classi di similitudine, e $5^2 - 1 = 24$ classi di coniugio di $\mathrm{GL}_2$.
2. $A^2 = I$ significa che $m_A$ divide $x^2 - 1 = (x - 1)^2$ su questo campo. Quindi $m_A = x - 1$ oppure $(x - 1)^2$: la classe di $I$, e la classe di $J_2(1)$ con $3$ elementi.
3. $1 + 1 + 8 + 8 + 12 + 6 + 6 + 6 = 48$. Sì.
:::

## Esercizi

::: solution exr:canf-rational-from-factors
La dimensione è $1 + 2 + 3 = 6$. $\chi_A = (x + 1)^3 (x - 2)^3$ e $m_A = (x + 1)(x - 2)^2$. Poiché $(x + 1)(x - 2) = x^2 - x - 2$ e $(x + 1)(x - 2)^2 = x^3 - 3x^2 + 4$,
$$ R(A) = (-1) \oplus \begin{pmatrix} 0 & 2 \\ 1 & 1 \end{pmatrix} \oplus \begin{pmatrix} 0 & 0 & -4 \\ 1 & 0 & 0 \\ 0 & 1 & 3 \end{pmatrix} . $$
:::

::: solution exr:canf-jordan-from-divisors
La forma di Jordan è $J_3(1) \oplus J_1(1) \oplus J_2(-2) \oplus J_1(-2) \oplus J_1(i)$, di dimensione $8$. Per la regola del @thm:snf-elementary, le potenze più grandi di ogni fattore vanno nell'ultimo fattore invariante, e le altre in quello precedente. Quindi $d_1 = (x - 1)(x + 2)$ e $d_2 = (x - 1)^3 (x + 2)^2 (x - i)$. Allora $\chi_A = (x - 1)^4 (x + 2)^3 (x - i)$ e $m_A = d_2$.
:::

::: solution exr:canf-similar-three
$A - 2I$ e $B - 2I$ hanno rango $1$ e quadrato nullo. Quindi $A$ e $B$ hanno i blocchi $J_2(2)$ e $J_1(2)$, e i fattori invarianti $x - 2$ e $(x - 2)^2$. $C = J_3(2)$ ha l'unico fattore invariante $(x - 2)^3$. Quindi $A$ e $B$ sono simili, e $C$ non è simile a nessuna delle due.
:::

::: solution exr:canf-cayley-check
$\chi_A = x^2 - 5x - 2$. $A^2 = \begin{pmatrix} 7 & 10 \\ 15 & 22 \end{pmatrix}$, e $A^2 - 5A - 2I = \begin{pmatrix} 7 - 5 - 2 & 10 - 10 \\ 15 - 15 & 22 - 20 - 2 \end{pmatrix} = 0$. $A$ non è scalare, quindi $s = 1$ e l'unico fattore invariante è $x^2 - 5x - 2$.
:::

::: solution exr:canf-smith-three
$$ xI - A = \begin{pmatrix} x - 3 & -1 & 0 \\ 1 & x - 1 & 0 \\ 0 & 0 & x - 2 \end{pmatrix} . $$
Scambiamo le prime due righe. Sottraiamo dalla seconda riga la nuova prima riga moltiplicata per $x - 3$, e dalla seconda colonna la prima colonna moltiplicata per $x - 1$. L'elemento in $(2, 2)$ diventa $-1 - (x - 3)(x - 1) = -(x - 2)^2$. Quindi $xI - A \approx \operatorname{diag}(1, -(x - 2)^2, x - 2)$. Scambiamo le ultime due righe e le ultime due colonne, e rendiamo gli elementi monici: la forma normale di Smith è $\operatorname{diag}(1, x - 2, (x - 2)^2)$. Allora
$$ R(A) = (2) \oplus \begin{pmatrix} 0 & -4 \\ 1 & 4 \end{pmatrix}, \qquad J = J_1(2) \oplus J_2(2) . $$
:::

::: solution exr:canf-minpoly-from-smith
I fattori invarianti sono $x$, $x(x - 1)$ e $x(x - 1)^2$. Quindi $\chi_A = x^3 (x - 1)^3$ e $m_A = x(x - 1)^2$. I divisori elementari sono $x, x, x, x - 1, (x - 1)^2$, e la forma di Jordan è $J_1(0) \oplus J_1(0) \oplus J_1(0) \oplus J_1(1) \oplus J_2(1)$. Il nucleo di $A$ ha dimensione $3$, uno per ogni blocco in $0$, quindi il rango è $3$. $A$ non è diagonalizzabile, poiché $(x - 1)^2$ divide $m_A$.
:::

::: solution exr:canf-nilpotent-classes
Le partizioni di $3$ danno tre classi.

| Blocchi | Fattori invarianti | $\operatorname{rank} N$ | $\operatorname{rank} N^2$ |
| --- | --- | --- | --- |
| $J_3(0)$ | $x^3$ | $2$ | $1$ |
| $J_2(0) \oplus J_1(0)$ | $x, x^2$ | $1$ | $0$ |
| $0$ | $x, x, x$ | $0$ | $0$ |

Per la dimensione $5$ ci sono $7$ classi, una per ciascuna delle partizioni $5$, $4 + 1$, $3 + 2$, $3 + 1 + 1$, $2 + 2 + 1$, $2 + 1 + 1 + 1$ e $1 + 1 + 1 + 1 + 1$.
:::

::: solution exr:canf-transpose
$xI - A^{\mathsf T} = (xI - A)^{\mathsf T}$. Se $P(xI - A)Q = D$ è la forma normale di Smith, allora $Q^{\mathsf T}(xI - A^{\mathsf T})P^{\mathsf T} = D^{\mathsf T} = D$, e $P^{\mathsf T}$, $Q^{\mathsf T}$ sono invertibili. Quindi $xI - A$ e $xI - A^{\mathsf T}$ hanno la stessa forma normale di Smith, e $A \sim A^{\mathsf T}$ per il @thm:canf-similarity. La dimostrazione mostra che esiste una $S$ con $A^{\mathsf T} = S^{-1}AS$, ma non ne costruisce una.
:::

::: solution exr:canf-f2-classes
Per la @prop:canf-classes-gl2 con $q = 2$ ci sono $6$ classi:

| Fattori invarianti | Una matrice | Dimensione |
| --- | --- | --- |
| $x, x$ | $0$ | $1$ |
| $x + 1, x + 1$ | $I$ | $1$ |
| $x^2$ | $J_2(0)$ | $3$ |
| $(x + 1)^2$ | $J_2(1)$ | $3$ |
| $x(x + 1)$ | $\operatorname{diag}(0, 1)$ | $6$ |
| $x^2 + x + 1$ | $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ | $2$ |

Le dimensioni hanno somma $16 = 2^4$. Le classi invertibili sono quelle di $I$, $J_2(1)$ e $C(x^2 + x + 1)$, di dimensioni $1$, $3$ e $2$. Il gruppo $\mathrm{GL}_2$ permuta i $3$ vettori non nulli di $F^2$, e solo $I$ li fissa tutti. Quindi $\mathrm{GL}_2 \cong S_3$, e le classi corrispondono: l'identità, le $3$ trasposizioni e i $2$ cicli di lunghezza $3$.
:::

::: solution exr:canf-diagonalizable
1. $m = x^2 + 1$. È irriducibile su $\mathbb{Q}$ e $\mathbb{R}$, quindi la matrice non è diagonalizzabile su questi campi. Su $\mathbb{C}$, $m = (x - i)(x + i)$, ed è diagonalizzabile.
2. $m = (x - 1)^2$, quindi non è diagonalizzabile su alcun campo.
3. $m_A$ divide $x^3 - x = x(x - 1)(x + 1)$. In $\mathbb{Q}$ le tre radici sono distinte, quindi $A$ è diagonalizzabile su tutti e tre i campi. Sul campo con $2$ elementi, $x^3 - x = x(x + 1)^2$, e $A = J_2(1)$ soddisfa $A^2 = I$, quindi $A^3 = A$, ma non è diagonalizzabile.
4. $e_1$ è un vettore ciclico, quindi $m = \chi = x^3 - 1 = (x - 1)(x^2 + x + 1)$. Il fattore $x^2 + x + 1$ è irriducibile su $\mathbb{Q}$ e $\mathbb{R}$, quindi la matrice non è diagonalizzabile su questi campi. Su $\mathbb{C}$ le tre radici cubiche di $1$ sono distinte, ed è diagonalizzabile.
:::

::: solution exr:canf-presentation-dimension
1. La dimostrazione del @thm:canf-presentation mostra che ogni $f$ è congrua modulo $K$ a una colonna costante. Quindi le classi di $e_1, \dots, e_n$ generano $F[x]^n / K$ su $F$.
2. Poiché $K \subseteq \ker \varepsilon$, l'applicazione $\varepsilon$ induce un'applicazione lineare $\bar\varepsilon: F[x]^n / K \to V_A$, suriettiva poiché $\varepsilon$ lo è. Il dominio ha dimensione al più $n$, e il codominio ha dimensione $n$. Quindi $\bar\varepsilon$ è una biiezione, e $\ker \varepsilon = K$.
3. Con la forma normale di Smith $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$, $F[x]^n / K \cong \bigoplus F[x]/(d_i)$, di dimensione $\sum \deg d_i = \deg \det(xI - A) = n$.
:::

::: solution exr:canf-real-similar
Le parti reale e immaginaria di $AS = SB$ danno $AU = UB$ e $AV = VB$. Quindi $A(U + tV) = (U + tV)B$ per ogni numero reale $t$. La funzione $p(t) = \det(U + tV)$ è un polinomio in $t$ di grado al più $n$, e $p(i) = \det S \neq 0$. Quindi $p$ non è il polinomio nullo, e ha al più $n$ radici. Scegliamo un reale $t$ che non sia radice. Allora $R = U + tV$ è reale e invertibile, e $B = R^{-1}AR$.
:::

::: solution exr:canf-classes-three
Per il @thm:canf-similarity, contiamo gli elenchi $d_1 \mid \dots \mid d_s$ di polinomi monici con gradi la cui somma è $3$.

- $s = 1$: un qualsiasi polinomio monico di terzo grado, $q^3$ elenchi.
- $s = 2$: $\deg d_1 = 1$ e $\deg d_2 = 2$, con $d_1 = x - a$ che divide $d_2 = (x - a)(x - b)$, $q^2$ elenchi.
- $s = 3$: $d_1 = d_2 = d_3 = x - a$, $q$ elenchi.

Quindi ci sono $q^3 + q^2 + q$ classi. Per $\mathrm{GL}_3$, togliamo gli elenchi con radice $0$: restano $q^3 - q^2$ polinomi di terzo grado con termine noto non nullo, $(q - 1)^2$ coppie $a, b \neq 0$ e $q - 1$ valori $a \neq 0$. La somma è $q^3 - q$. Per $q = 2$ i conteggi sono $14$, come nell'@exr:rcf-f2-classes, e $6$.
:::

::: solution exr:canf-commuting
1. $v \mapsto Sv$ è $F$-lineare. Rispetta il prodotto per $x$ esattamente quando $S(Av) = A(Sv)$ per ogni $v$, cioè $SA = AS$. Allora rispetta il prodotto per ogni polinomio.
2. Un omomorfismo $\varphi$ è determinato da $\bar g = \varphi(\bar 1)$, poiché $\varphi(\bar f) = f \cdot \varphi(\bar 1) = \bar f \bar g$. Ciascun $\bar g$ ne dà uno. In $V_A$ questo dice $S = g(A)$. Due polinomi danno la stessa matrice esattamente quando $d = m_A$ divide la loro differenza, quindi lo spazio di queste matrici è isomorfo a $F[x]/(d)$, di dimensione $\deg d = n$.
3. Per il punto 1 le matrici che commutano con $A$ sono gli endomorfismi di $V_A \cong \bigoplus_i F[x]/(d_i)$. Sono le matrici degli omomorfismi $F[x]/(d_i) \to F[x]/(d_j)$. Un omomorfismo di questo tipo è determinato da $\bar g = \varphi(\bar 1)$ con $d_i \bar g = 0$ in $F[x]/(d_j)$, cioè $d_j \mid d_i g$. Con $h = \gcd(d_i, d_j)$ questo dice $(d_j / h) \mid g$. Quindi gli omomorfismi formano lo spazio $(d_j/h)F[x] / (d_j)$, isomorfo a $F[x]/(h)$, di dimensione $\deg h$. Sommando su $i$ e $j$ si ottiene $\sum_{i,j} \deg \gcd(d_i, d_j)$.
:::

::: solution exr:canf-weierstrass
1. Prendiamo $P = B^{-1}$ e $Q = I$: $B^{-1}(xB - A) = xI - B^{-1}A$.
2. Se $P(xB - A)Q = xB' - A'$ con $P$ e $Q$ invertibili e costanti, allora $P$ e $Q$ sono invertibili su $F[x]$, e i due fasci hanno la stessa forma normale di Smith per la @prop:snf-minors. Viceversa, per il punto 1 i fasci sono strettamente equivalenti a $xI - M$ e $xI - M'$ con $M = B^{-1}A$ e $M' = B'^{-1}A'$, che hanno la stessa forma normale di Smith. Per il @thm:canf-similarity, $M' = S^{-1}MS$ per una costante invertibile $S$. Allora $xI - M' = S^{-1}(xI - M)S$, e i fasci sono strettamente equivalenti.
3. L'articolo chiama i fattori $(x - \lambda)^e$ *Elementartheiler*, l'origine del nome divisori elementari. Lavora con il fascio in due variabili, $uB - vA$ nella nostra notazione, e richiede solo che il suo determinante non sia identicamente nullo.
:::

::: solution exr:canf-frobenius
1. Per la @prop:snf-minors, $\Delta_{n-1}$ è il prodotto dei primi $n - 1$ elementi diagonali della forma normale di Smith, $d_1 \cdots d_{s-1}$, e $\Delta_n = \chi_A$ è il prodotto di tutti. Quindi $\chi_A / \Delta_{n-1} = d_s = m_A$ per il @thm:canf-cayley-hamilton.
2. $(xI - A)\operatorname{adj}(xI - A) = \chi_A I$, quindi $\Delta_{n-1}(xI - A)C(x) = \Delta_{n-1} m_A I$. Poiché $F[x]$ è un dominio d'integrità, possiamo cancellare $\Delta_{n-1} \neq 0$.
3. Per la matrice dell'@ex:canf-ranks, ogni elemento di $\operatorname{adj}(xI - A)$ è un multiplo di $x - 2$. L'elemento in $(4, 4)$ è $(x - 2)^3$ e l'elemento in $(1, 2)$ è $(x - 2)(x + 1)$, quindi $\Delta_3 = x - 2$, e $m_A = (x - 2)^3(x + 1)/(x - 2) = (x - 2)^2(x + 1)$, come nell'esempio.
:::

::: solution exr:canf-compute
1. Per $A$ il pacchetto dà $x - 2$ e $x^3 - 3x^2 + 4 = (x - 2)^2(x + 1)$, e
$$ R(A) = (2) \oplus \begin{pmatrix} 0 & 0 & -4 \\ 1 & 0 & 0 \\ 0 & 1 & 3 \end{pmatrix} . $$
La matrice simmetrica $A + A^{\mathsf T}$ ha l'unico fattore invariante $x^4 - 10x^3 + 3x^2 + 92x - 32 = (x - 4)(x^3 - 6x^2 - 21x + 8)$, quindi la sua forma razionale è la matrice compagna di questo polinomio, con ultima colonna $(32, -92, -3, 10)$.
2. `Jordan` restituisce i blocchi $J_3(1)$, $J_2(1)$, $J_1(-2)$ e segnala che riempiono $\mathbb{Q}^6$, per ogni $S$. I test del pacchetto fanno questo per $300$ casi casuali.
3. Un'esecuzione con $2 \times 10^4$ campioni ha dato circa il $99{,}5\%$ di matrici cicliche e circa il $13\%$ con un $\chi_A$ che si spezza. Una matrice non è ciclica solo se $\chi_A$ ha una radice multipla ed è anche speciale, quindi questo è raro. Un $\chi_A$ casuale di terzo grado ha raramente tre radici razionali.
:::
