---
title: Il teorema spettrale complesso
source: content/A2-advanced-linear-algebra/09-spectral/03-spec-complex.md
source_hash: "7db0b48e"
translator: agent
reviewed_by: ""
---

Ora mostriamo che la condizione $T^*T = TT^*$ della @sec:spec-normal è anche sufficiente. La dimostrazione unisce il teorema di Schur a un fatto sulle matrici triangolari.

## Triangolari e normali

::: lemma lem:spec-triangular-normal (Matrici triangolari normali)
Una matrice triangolare superiore normale è diagonale.
:::

::: proof
Sia $T = (t_{jk})$ triangolare superiore e normale, di ordine $n$, e siano $e_1, \dots, e_n$ la base canonica. La colonna 1 di $T$ è $t_{11}e_1$, e la colonna 1 di $T^*$ contiene i coniugati della riga 1 di $T$. Per il criterio della norma (@prop:spec-normal-norm),
$$ |t_{11}|^2 = \lVert Te_1 \rVert^2 = \lVert T^*e_1 \rVert^2 = |t_{11}|^2 + |t_{12}|^2 + \dots + |t_{1n}|^2 . $$
Quindi $t_{12} = \dots = t_{1n} = 0$. Ora la colonna 2 di $T$ è $t_{22}e_2$, e lo stesso confronto per $e_2$ dà $t_{23} = \dots = t_{2n} = 0$. Si continua riga per riga.
:::

::: lean lem:spec-triangular-normal
:::

## Il teorema

::: theorem thm:spec-complex (Teorema spettrale complesso)
Sia $T$ un operatore su uno spazio con prodotto scalare complesso di dimensione finita $V$. Le seguenti condizioni sono equivalenti:

1. $T$ è normale;
2. $V$ ammette una base ortonormale di autovettori di $T$;
3. la matrice di $T$ in una certa base ortonormale è diagonale.

Per le matrici: $A$ è normale se e solo se $A = UDU^*$ con $U$ unitaria e $D$ diagonale.
:::

::: proof
Gli enunciati 2 e 3 dicono la stessa cosa. L'enunciato 3 implica l'enunciato 1, come all'inizio della @sec:spec-normal: in una base ortonormale la matrice di $T^*$ è la trasposta coniugata $\overline{D}$, e $\overline{D}D = D\overline{D}$. Ora sia $T$ normale. Per il teorema di Schur (@thm:spec-schur), la matrice $A$ di $T$ in una certa base ortonormale è triangolare superiore. In una base ortonormale la matrice di $T^*$ è $A^*$, quindi $A^*A = AA^*$. Per il @lem:spec-triangular-normal, $A$ è diagonale.
:::

::: lean thm:spec-complex
:::

A1 ha dimostrato la forma reale di questo teorema (@thm:spectral-real): una matrice reale ammette una base ortonormale reale di autovettori esattamente quando è simmetrica. Una matrice reale simmetrica è autoaggiunta, quindi i suoi autovalori sono reali. Allora gli autospazi reali riempiono $\mathbb{R}^n$, e il teorema complesso dà quello reale.

::: example ex:spec-complex-2 (Una matrice normale che non è né hermitiana né unitaria)
Sia $T = \begin{pmatrix} 2 & i \\ i & 2 \end{pmatrix}$. Allora $T^* = \begin{pmatrix} 2 & -i \\ -i & 2 \end{pmatrix}$, e $T^*T = TT^* = 5I$. Quindi $T$ è normale. Poiché $T(1, 1) = (2 + i)(1, 1)$ e $T(1, -1) = (2 - i)(1, -1)$,
$$ T = UDU^*, \qquad U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad D = \begin{pmatrix} 2 + i & 0 \\ 0 & 2 - i \end{pmatrix} . $$
I due autovalori non sono reali, quindi $T$ non è autoaggiunta. Non hanno modulo 1, quindi $T$ non è unitaria.
:::

## La decomposizione spettrale

Siano $\lambda_1, \dots, \lambda_m$ gli autovalori distinti di un operatore normale $T$, con autospazi $E_1, \dots, E_m$. Per la @prop:spec-normal-eigen questi autospazi sono ortogonali, e per il @thm:spec-complex la loro somma dà $V$. Sia $P_k$ la proiezione ortogonale su $E_k$. Allora
$$ T = \lambda_1P_1 + \dots + \lambda_mP_m, \qquad P_1 + \dots + P_m = I, \qquad P_jP_k = 0 \text{ per } j \neq k . $$ {#eq:spec-decomposition}
Questa è la [[spectral-decomposition|decomposizione spettrale]] di $T$. Essa agisce su un vettore in tre passi: si scompone $v$ nelle sue componenti $P_kv$ negli autospazi, si moltiplica ogni componente per il suo autovalore e si somma. La @fig:spec-projections mostra i tre passi.

::: figure fig:spec-projections {fig=a2-spec-projections width=0.7}
La decomposizione spettrale $T = 3P_1 + P_2$ di $T = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. Il vettore $v = (1.6, 0.4)$ si scompone in $P_1v = (1, 1)$ sulla retta di autovettori relativa a 3 e $P_2v = (0.6, -0.6)$ sulla retta di autovettori relativa a 1. Il vettore colorato $Tv = 3P_1v + P_2v = (3.6, 2.4)$ somma le parti dilatate.
:::

I prodotti $P_jP_k = 0$ rendono facili le potenze: $T^2 = \sum \lambda_k^2P_k$, e $p(T) = \sum p(\lambda_k)P_k$ per ogni polinomio $p$. Per ogni funzione $f$ sugli autovalori possiamo definire $f(T) = \sum f(\lambda_k)P_k$. La @sec:spec-positive usa $f(x) = \sqrt x$.

Gli autovalori ora determinano il tipo di un operatore normale. Per l'@eq:spec-decomposition, $T^* = \sum \overline{\lambda_k}P_k$ e $T^*T = \sum |\lambda_k|^2P_k$. Quindi un operatore normale è autoaggiunto esattamente quando i suoi autovalori sono reali, antiautoaggiunto esattamente quando sono immaginari, e unitario esattamente quando stanno sulla circonferenza goniometrica.

## L'immagine numerica di un operatore normale

Sia $T$ normale con una base ortonormale $e_1, \dots, e_n$ di autovettori, $Te_k = \lambda_ke_k$. Per un versore $v = \sum c_ke_k$,
$$ \langle v, Tv \rangle = \sum_k |c_k|^2\lambda_k, \qquad \sum_k |c_k|^2 = 1 . $$
Questa è una media degli autovalori con pesi $|c_k|^2$. Quindi l'immagine numerica $W(T)$ della @sec:cip-self-adjoint è il poligono convesso con gli autovalori come vertici. Per un operatore non normale è più grande, come mostra la @fig:spec-numerical-range.

::: figure fig:spec-numerical-range {fig=a2-spec-numerical-range width=0.95}
Due matrici di ordine 4 con gli stessi quattro autovalori (punti). A sinistra: $T_1$ è normale, e la sua immagine numerica è il poligono con gli autovalori come vertici. A destra: $T_2$ è triangolare superiore con l'elemento 0.8 sopra la diagonale, e la sua immagine numerica è una regione convessa più grande attorno allo stesso poligono (tratteggiata).
:::

::: check chk:spec-complex
La matrice $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ è normale. Trova un'unitaria $U$ e una diagonale $D$ tali che $A = UDU^*$.
:::
