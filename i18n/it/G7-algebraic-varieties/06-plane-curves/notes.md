---
title: Note
source: content/G7-algebraic-varieties/06-plane-curves/notes.md
source_hash: "f37a8c34"
translator: agent
reviewed_by: ""
---

## Storia

Isaac Newton classificò le cubiche reali in specie in un lavoro pubblicato nel 1704 [@newton1704]. Affermò inoltre che ogni cubica è una proiezione centrale di una curva della forma $y^2 = ax^3 + bx^2 + cx + d$, un risultato vicino al @thm:pcrv-cubics. Gabriel Cramer studiò i punti singolari delle curve nel suo libro del 1750. Contò che $\frac{1}{2}d(d + 3)$ punti determinano una curva di grado $d$ in generale [@cramer1750]. Leonhard Euler spiegò in un articolo stampato nello stesso anno perché nove punti possono non determinare una cubica: le condizioni possono dipendere l'una dall'altra, come nell'@ex:pcrv-grid [@euler1750].

Julius Plücker scrisse sui punti singolari, i flessi e le bitangenti delle curve nel suo libro del 1839 [@plucker1839]. Otto Hesse introdusse il determinante delle derivate seconde nel 1844 [@hesse1844]. Axel Harnack dimostrò il limite dell'@exr:pcrv-harnack nel 1876 e mostrò che è raggiunto per ogni grado [@harnack1876].

## Sviluppi

Il Capitolo 7 definisce la molteplicità di intersezione di due curve in un punto e dimostra il teorema di Bézout. Poi una curva liscia di grado $d \ge 2$ ha al massimo $3d(d - 2)$ flessi in caratteristica $0$. Il Capitolo 8 usa l'ordine in un punto liscio per i divisori sulle curve. Il Capitolo 9 scoppia i punti singolari, e lì il tipo $A_n$ diventa $A_{n - 2}$. In caratteristica $2$ e $3$ una cubica liscia ha l'equazione più lunga
$$ y^2z + a_1xyz + a_3yz^2 = x^3 + a_2x^2z + a_4xz^2 + a_6z^3 . $$

Il Volume T4 studia le cubiche a coefficienti razionali e usa la forma normale per la legge di gruppo su una cubica liscia. Nel Volume G6 una curva complessa liscia è una superficie di Riemann, e l'ordine in un punto è l'ordine di una funzione olomorfa. Per i rami di un punto singolare qualsiasi servono serie di potenze con esponenti frazionari. Se $\operatorname{char} k = 0$, tutte le radici di un polinomio in $y$ sopra $k((x))$ stanno nei campi $k((x^{1/n}))$. Questo è il teorema di Puiseux, e il Volume G29 lo tratta. Nel linguaggio degli schemi, una curva con componenti ripetute è lo schema $\operatorname{Proj} k[x, y, z]/(F)$.

In Mathlib [@mathlib2026] `WeierstrassCurve` è una cubica data dai cinque coefficienti sopra, e `WeierstrassCurve.Δ` è il suo discriminante. Per $y^2 = x^3 + ax + b$ è $-16(4a^3 + 27b^2)$. Il predicato per gli anelli del @thm:pcrv-dvr è `IsDiscreteValuationRing`.

## Altri libri

Fulton tratta le molteplicità e le rette tangenti nel Capitolo 3 e i sistemi lineari nel Capitolo 5 [@fulton1969]. Il libro di Brieskorn e Knörrer riguarda solo le curve piane. Contiene molte figure e molta storia, e il suo ultimo capitolo studia i punti singolari [@brieskornknorrer1986]. Reid inizia con coniche e cubiche nelle Sezioni 1 e 2 [@reid1988]. Shafarevich discute le curve piane, i punti singolari e le parametrizzazioni razionali nel Capitolo I, Sezione 1 [@shafarevich2013].
