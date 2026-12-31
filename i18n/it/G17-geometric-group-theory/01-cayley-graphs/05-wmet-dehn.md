---
title: L'area di una relazione
source: content/G17-geometric-group-theory/01-cayley-graphs/05-wmet-dehn.md
source_hash: "ff926709"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}^2$ la parola $x^n y^n x^{-n} y^{-n}$ rappresenta $1$. Il suo laccio è il bordo di un quadrato di lato $n$. Per dimostrare questa relazione da $xy = yx$, riempi il quadrato con quadrati unitari, uno per ogni uso del relatore. Quanti te ne servono?

## Area

In questa sezione $\langle S \mid R \rangle$ è una presentazione finita di $G$, e $M$ è la lunghezza massima di un relatore.

::: definition def:wmet-area (Area di una parola)
Sia $w$ una parola in $S$ con $w = 1$ in $G$. L'**area di una parola** $w$, scritta $\operatorname{Area}(w)$, è il minimo $N$ per cui esistono $u_i \in F(S)$, $r_i \in R$ e $\varepsilon_i = \pm 1$ con
$$ w = \prod_{i=1}^{N} u_i r_i^{\varepsilon_i} u_i^{-1} \quad \text{in } F(S) . $$ {#eq:wmet-area}
:::

Un tale prodotto esiste, poiché $w \in \langle\langle R \rangle\rangle$. Per definizione le parole $w$, $w^{-1}$ e $uwu^{-1}$ hanno la stessa area, e $\operatorname{Area}(vw) \le \operatorname{Area}(v) + \operatorname{Area}(w)$. Nelle figure, $u r u^{-1}$ è un disco con un bastoncino, e in un prodotto di questi i bastoncini si piegano insieme e i dischi riempiono il laccio di $w$ (@fig:wmet-area).

::: figure fig:wmet-area {fig=g17-wmet-area width=0.95}
Il laccio di $x^3 y^3 x^{-3} y^{-3}$ nel grafo di Cayley di $\mathbb{Z}^2$, con lati da $g$ a $gx$, a destra, e a $gy$, in alto. (a) Nove quadrati lo riempiono. I numeri danno l'ordine del prodotto nella dimostrazione della @prop:wmet-area-square, e il cammino in grassetto è il bastoncino $u_3 = x^2y^2$ del quadrato $3$. (b) Se togli il quadrato $1$, otto quadrati riempiono il laccio $x^2 y x y^2 x^{-3} y^{-3}$ che resta.
:::

::: proposition prop:wmet-area-square (L'area di un quadrato)
Nella presentazione $\langle x, y \mid [x, y] \rangle$ di $\mathbb{Z}^2$, la parola $x^n y^n x^{-n} y^{-n}$ ha area $n^2$ per ogni $n \ge 1$.
:::

::: proof
Per la maggiorazione usiamo due identità, valide in ogni gruppo e dimostrabili per induzione su $n$:
$$ [x^n, h] = \prod_{i=1}^{n} x^{n-i} [x, h] x^{-(n-i)} , \qquad [x, y^n] = \prod_{j=1}^{n} y^{j-1} [x, y] y^{-(j-1)} . $$ {#eq:wmet-commutator-powers}
Con $h = y^n$ queste scrivono $[x^n, y^n]$ come prodotto di $n^2$ coniugati di $[x, y]$.

Per la minorazione sia $E_{ij}$ la matrice $3 \times 3$ con $1$ in posizione $(i, j)$ e $0$ altrove. Sia $X = I + E_{12}$, $Y = I + E_{23}$ e $Z = I + E_{13}$. Allora $Z^m = I + mE_{13}$, e $Z$ commuta con $X$ e $Y$. Moltiplicando ottieni $X^nY^n = Z^{n^2} Y^nX^n$, quindi $[X^n, Y^n] = Z^{n^2}$, e $[X, Y] = Z$. Sia $\varphi \colon F(\{x, y\}) \to \mathrm{GL}(3, \mathbb{Z})$ l'applicazione che manda $x$ in $X$ e $y$ in $Y$. Manda ogni coniugato di $[x, y]^{\pm 1}$ in $Z^{\pm 1}$. Quindi un prodotto di $N$ di questi coniugati va in $Z^m$ con $|m| \le N$. La parola $[x^n, y^n]$ va in $Z^{n^2}$, quindi $N \ge n^2$.
:::

Quindi $x^3y^3x^{-3}y^{-3}$ ha area $9$. La minorazione viene da un gruppo più grande, in cui il relatore non è $1$ ma è centrale. La @sec:wmet-gallery studia questo gruppo.

## La funzione di Dehn

::: definition def:wmet-dehn-function (Funzione di Dehn)
La **funzione di Dehn** della presentazione è la funzione $\delta$ per cui $\delta(n)$ è la massima area di una parola $w$ in $S$ con $\ell(w) \le n$ e $w = 1$ in $G$.

Per funzioni $f, g \colon \mathbb{N} \to [0, \infty)$ scriviamo $f \preceq g$ se esiste un intero $C \ge 1$ con $f(n) \le C g(Cn + C) + Cn + C$ per ogni $n$.
:::

Il massimo è su un numero finito di parole. Il termine lineare nella relazione $\preceq$ è necessario. Le presentazioni $\langle a \mid \varnothing \rangle$ e $\langle a, b \mid b \rangle$ danno tutte e due $\mathbb{Z}$. La prima ha $\delta = 0$. Nella seconda la parola $b^n$ ha area $n$, poiché l'omomorfismo in $\mathbb{Z}$ che conta le lettere $b$ manda ogni coniugato di $b^{\pm 1}$ in $\pm 1$.

::: proposition prop:wmet-dehn-invariant (La crescita dell'area appartiene al gruppo)
Siano $\delta$ e $\delta'$ le funzioni di Dehn di due presentazioni finite $\langle S \mid R \rangle$ e $\langle T \mid Q \rangle$ dello stesso gruppo. Allora $\delta \preceq \delta'$ e $\delta' \preceq \delta$.
:::

::: proof
Per simmetria basta dimostrare $\delta \preceq \delta'$. Prendi gli omomorfismi $\alpha \colon F(S) \to F(T)$ e $\beta \colon F(T) \to F(S)$ che conservano l'elemento di $G$ rappresentato, come nella dimostrazione della @prop:wmet-fp-generators. Sia $L$ la lunghezza massima di una parola $\alpha(s)$. Le parole $\beta(q)$ con $q \in Q$ e $s^{-1}\beta(\alpha(s))$ con $s \in S$ rappresentano $1$ in $G$. Sia $A$ la massima tra le loro aree.

Sia $w = x_1 \cdots x_n$ una parola in $S$ con $w = 1$ in $G$. Allora $\alpha(w)$ ha lunghezza al più $Ln$, quindi è un prodotto di al più $\delta'(Ln)$ coniugati di elementi $q^{\pm 1}$. Applica $\beta$: la parola $\beta(\alpha(w))$ ha area al più $A \delta'(Ln)$. Ora confrontala con $w$. Vale $\beta(\alpha(x_i)) = x_ic_i$, dove $c_i$ ha area al più $A$ per le regole sull'area. Nel prodotto $x_1c_1x_2c_2 \cdots x_nc_n$ sposta i $c_i$ a sinistra. Ognuno diventa un coniugato, quindi $\beta(\alpha(w)) = c_1' \cdots c_n' w$ con $\operatorname{Area}(c_i') \le A$. Quindi $\operatorname{Area}(w) \le A \delta'(Ln) + An$. Poiché $\delta'$ è non decrescente, $C = \max(A, L, 1)$ è la costante che ci serve.
:::

La funzione di Dehn di $\mathbb{Z}^2$ cresce come $n^2$. Per la @prop:wmet-area-square $\delta(4n) \ge n^2$. D'altra parte, una parola di lunghezza $n$ che rappresenta $1$ può essere ordinata con al più $n^2$ scambi di lettere vicine, e ogni scambio costa un relatore. Il Capitolo 4 mostra che i gruppi iperbolici hanno una funzione di Dehn lineare, ed enuncia il viceversa.

## Il problema della parola

Per trasformare l'area in un algoritmo ci serve una stima della lunghezza dei bastoncini $u_i$ nell'@eq:wmet-area.

::: lemma lem:wmet-sticks (Bastoncini corti)
Sia $w = 1$ in $G$, $\ell(w) = n$ e $\operatorname{Area}(w) = N \ge 1$. Allora $w$ è un prodotto come nell'@eq:wmet-area con $N$ fattori e $\ell(u_i) \le 2n + 3MN$ per ogni $i$.
:::

::: proof
Possiamo supporre che $w$ sia ridotta. Prendi un prodotto con $N$ fattori e disegnalo nel piano. Per ogni $i$ disegna un bastoncino che legge $u_i$ da un punto $o$, e alla sua fine un laccio che legge $r_i^{\varepsilon_i}$ e delimita una faccia. Il cammino attorno a tutta la figura legge il prodotto. Se questa parola non è ridotta, due lati che si seguono all'esterno leggono $x$ e $x^{-1}$. Sia il primo da $a$ a $b$ e il secondo da $b$ a $c$. Se $c \ne a$, piegali insieme nel piano. Se $c = a$, delimitano una parte della figura, oppure sono un lato percorso due volte, e stacchiamo questa parte. In tutti e due i casi la parola esterna perde la coppia $xx^{-1}$, e nessuna faccia viene aggiunta. Dopo un numero finito di passi la parola esterna è ridotta, quindi è $w$.

Ora ogni lato appartiene a una faccia o all'esterno, quindi ci sono al più $E = MN + n$ lati. Smontiamo la figura. Se c'è una faccia, qualche lato $x$ di una faccia appartiene all'esterno. Sia la parola esterna $pxq$, e sia il bordo della faccia $xv$ a partire dall'inizio di $x$. Allora $pxq = p(xv)p^{-1} \cdot pv^{-1}q$ in $F(S)$. Cancella il lato $x$ e la faccia. La figura che resta è connessa, ha una faccia in meno, e la sua parola esterna è $pv^{-1}q$. Quando non resta nessuna faccia, la figura è un albero e la sua parola esterna è $1$ in $F(S)$. Quindi $w$ è un prodotto di al più $N$ coniugate $p(xv)p^{-1}$. La parola $p$ percorre l'esterno, che passa per ogni lato al più due volte, quindi $\ell(p) \le 2E$. La parola $xv$ è un relatore o il suo inverso, letto da un altro punto iniziale. Questo cambia $p$ di al più $M$ lettere, e $2E + M \le 2n + 3MN$. Il numero di fattori è $N$, poiché $N$ è l'area.
:::

Una funzione $f \colon \mathbb{N} \to \mathbb{N}$ è *calcolabile* se un algoritmo trova $f(n)$ da $n$.

::: theorem thm:wmet-word-problem (Problema della parola e funzione di Dehn)
Sia $\langle S \mid R \rangle$ una presentazione finita con funzione di Dehn $\delta$. Il problema della parola di $\langle S \mid R \rangle$ è risolubile esattamente quando esiste una funzione calcolabile $f \colon \mathbb{N} \to \mathbb{N}$ con $\delta(n) \le f(n)$ per ogni $n$.
:::

::: proof
Supponi che $f$ esista, e sia $w$ una parola di lunghezza $n$. Elenca tutti i prodotti come nell'@eq:wmet-area con al più $f(n)$ fattori e con $\ell(u_i) \le 2n + 3Mf(n)$. L'elenco è finito. Per il @lem:wmet-sticks contiene la forma ridotta di $w$ se $w = 1$ in $G$, e altrimenti non la contiene.

Ora supponi che un algoritmo risolva il problema della parola. Per un dato $n$, usalo per trovare tutte le parole di lunghezza al più $n$ che sono $1$ in $G$. Per ognuna di esse elenca tutti i prodotti come nell'@eq:wmet-area, in un ordine fissato, finché non appare la parola. Sia $f(n)$ il numero massimo di fattori nei prodotti trovati. Allora $f$ è calcolabile e $\delta(n) \le f(n)$.
:::

Per il teorema di Novikov e Boone esiste una presentazione finita con problema della parola irrisolvibile (@thm:pres-novikov-boone, enunciato in A3 senza dimostrazione). Sia $\delta$ la sua funzione di Dehn, e sia $f$ una funzione calcolabile. Allora $\delta(n) > f(n)$ per infiniti $n$. Altrimenti una modifica di $f$ in un numero finito di punti darebbe una maggiorazione calcolabile di $\delta$. Quindi nessuna funzione calcolabile della lunghezza limita il numero di relatori che dimostrano che una parola è $1$.

::: check chk:wmet-dehn
1. Qual è l'area di $x^2 y x^{-2} y^{-1}$ in $\langle x, y \mid [x, y] \rangle$?
2. In $\langle a \mid a^3 \rangle$, qual è l'area di $a^{3k}$?
3. La funzione di Dehn di una presentazione soddisfa $\delta(n) \le 5n + 3$ per ogni $n$. Il suo problema della parola è risolubile?
:::
