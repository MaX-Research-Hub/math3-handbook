---
title: Gli ultrafiltri in azione
source: content/F3-set-theory/09-filters-clubs/03-club-ultrafilter-uses.md
source_hash: "8a68c7e3"
translator: agent
reviewed_by: ""
---

Un ultrafiltro su $\omega$ decide, per ogni proprietà dei numeri naturali, se «quasi tutti» gli $n$ la abbiano. Questa sezione usa questa decisione due volte: per dare a ogni successione limitata un limite e per trovare un insieme infinito su cui una colorazione delle coppie è costante.

## Limiti lungo un ultrafiltro

Sia $U$ un ultrafiltro su $\omega$ e sia $(x_n)$ una successione di numeri reali. Un numero reale $L$ è un *limite di* $(x_n)$ *lungo* $U$ se l'insieme $\{n : |x_n - L| < \varepsilon\}$ appartiene a $U$ per ogni $\varepsilon > 0$. Scriviamo allora $L = \lim_U x_n$. Se $U$ fosse il filtro di Fréchet, questo sarebbe il limite usuale. Un ultrafiltro è più grande, quindi più successioni hanno un limite lungo esso.

::: example ex:club-ultralimit (Ogni successione limitata ha un limite lungo $U$)
Sia $(x_n)$ limitata, con ogni $x_n$ in un intervallo $[a_0, b_0]$. Allora $(x_n)$ ha esattamente un limite lungo $U$.

*Esistenza.* Dimezziamo l'intervallo più volte. Supponiamo che l'insieme $I_k = \{n : x_n \in [a_k, b_k]\}$ appartenga a $U$; ciò vale per $k = 0$, poiché $I_0 = \omega$. Sia $m$ il punto medio di $[a_k, b_k]$. Allora $I_k$ è l'unione degli insiemi degli $n$ con $x_n \in [a_k, m]$ e degli $n$ con $x_n \in [m, b_k]$. Per il punto 3 della @prop:club-ultrafilter-char, uno dei due appartiene a $U$, e prendiamo quella metà come $[a_{k+1}, b_{k+1}]$. Gli intervalli incassati si restringono a un punto $L$. Per $\varepsilon > 0$, prendi $k$ con $b_k - a_k < \varepsilon$. Ogni $n \in I_k$ soddisfa $|x_n - L| < \varepsilon$, quindi l'insieme di questi $n$ appartiene a $U$.

*Unicità.* Se $L \ne L'$ sono entrambi limiti, poni $\varepsilon = |L - L'| / 2$. Gli insiemi $\{n : |x_n - L| < \varepsilon\}$ e $\{n : |x_n - L'| < \varepsilon\}$ sono disgiunti ed entrambi appartengono a $U$. La loro intersezione $\emptyset$ appartiene a $U$, il che è impossibile.
:::

Il limite lungo $U$ ha le proprietà del limite usuale. Il limite di una somma è la somma dei limiti, e il limite di un prodotto è il prodotto dei limiti: in ogni caso, interseca i due insiemi in $U$. Se $U = \langle \{k\} \rangle$ è principale, allora $\lim_U x_n = x_k$, il che non è interessante. Se $U$ è non principale e $x_n \to L$ nel senso usuale, allora $\lim_U x_n = L$, poiché $U$ contiene ogni insieme cofinito. Per una successione senza limite usuale, è l'ultrafiltro a scegliere. Se $x_n = (-1)^n$, allora $\lim_U x_n = 1$ se $U$ contiene i numeri pari, e $-1$ se non li contiene. La @fig:club-ultralimit mostra un secondo esempio.

::: figure fig:club-ultralimit {fig=f3-club-ultralimit width=0.85}
La successione $x_n = (-1)^n (1 + 1/(n + 1))$, con $U$ un ultrafiltro non principale che contiene i numeri pari. La banda è $|x - 1| < \varepsilon$ con $\varepsilon = 0.15$. I termini nella banda, in colore, hanno indici in $U$, quindi $\lim_U x_n = 1$.
:::

## Teorema di Ramsey per le coppie

Per un insieme $X$, sia $[X]^2$ l'insieme dei sottoinsiemi di $X$ con due elementi. Una *colorazione* delle coppie di $\omega$ è una funzione $c : [\omega]^2 \to \{0, 1\}$. Scriviamo $c(n, m)$ per $c(\{n, m\})$. Un insieme $H \subseteq \omega$ è *omogeneo* per $c$ se $c$ è costante su $[H]^2$.

::: theorem thm:club-ramsey (Teorema di Ramsey per le coppie)
Per ogni colorazione $c : [\omega]^2 \to \{0, 1\}$ esiste un insieme infinito $H \subseteq \omega$ che è omogeneo per $c$.
:::

::: proof
Sia $U$ un ultrafiltro non principale su $\omega$, dal @thm:club-ultrafilter-exists. Per $n \in \omega$ e $i \in \{0, 1\}$, poniamo $R^i_n = \{m > n : c(n, m) = i\}$. I due insiemi $R^0_n$ e $R^1_n$ sono disgiunti, e la loro unione $\{m : m > n\}$ è cofinita, quindi appartiene a $U$. Per la @prop:club-ultrafilter-char, esattamente uno di essi appartiene a $U$. Sia $f(n)$ il colore $i$ con $R^i_n \in U$.

Gli insiemi $\{n : f(n) = 0\}$ e $\{n : f(n) = 1\}$ coprono $\omega$, quindi uno di essi appartiene a $U$. Chiamiamolo $A$, e chiamiamo $i$ il suo colore. Scegliamo $h_0 < h_1 < \dots$ in $A$ per ricorsione. Sia $h_0$ l'elemento minimo di $A$. Dati $h_0, \dots, h_k$, l'insieme
$$
A \cap R^i_{h_0} \cap R^i_{h_1} \cap \dots \cap R^i_{h_k}
$$ {#eq:club-ramsey-step}
è un'intersezione di un numero finito di elementi di $U$, quindi appartiene a $U$. Un ultrafiltro non principale non contiene alcun insieme finito, quindi questo insieme è infinito. Sia $h_{k+1}$ il suo elemento minimo. Allora $h_{k+1} > h_k$, $h_{k+1} \in A$, e $c(h_j, h_{k+1}) = i$ per ogni $j \le k$. Quindi $H = \{h_k : k \in \omega\}$ è infinito, e $c(h_j, h_k) = i$ ogni volta che $j < k$.
:::

::: lean thm:club-ramsey
:::

La dimostrazione non fa scelte dopo aver fissato $U$: ogni $h_{k+1}$ è un elemento minimo. La @fig:club-ramsey mostra una colorazione e un insieme omogeneo. Il teorema di Ramsey in sé non richiede l'assioma della scelta. Nell'@exr:club-ramsey sostituirai $U$ con una successione di insiemi infiniti. D2 studia la forma finita del teorema, con i numeri di Ramsey.

::: figure fig:club-ramsey {fig=f3-club-ramsey width=0.75}
La colorazione delle coppie $\{n, m\}$ con $n < m \le 11$ che assegna il colore $1$ quando $n + m$ è primo. Un quadrato pieno nella colonna $n$ e nella riga $m$ segna il colore $1$, e un quadrato vuoto segna il colore $0$. L'insieme $H = \{2, 4, 6, 8, 10\}$ è omogeneo di colore $0$: le sue coppie, cerchiate, hanno somme pari maggiori di $2$.
:::

Una conseguenza: ogni successione $(x_n)$ di numeri reali distinti ha una sottosuccessione monotona. Colora la coppia $n < m$ con $0$ se $x_n < x_m$ e con $1$ se $x_n > x_m$. Un insieme omogeneo infinito $H$ dà una sottosuccessione crescente o decrescente.

## Ultraprodotti {#sec:club-ultraproducts link=F2}

Il Capitolo 8 di F2 usa gli ultrafiltri per costruire strutture nuove da strutture date (@def:lsk-ultraproduct). Diamo la costruzione per gli insiemi. Sia $(M_i)_{i \in I}$ una famiglia di insiemi non vuoti, e sia $U$ un ultrafiltro su $I$. Per due funzioni $f, g$ nel prodotto $\prod_{i \in I} M_i$, poni $f \sim_U g$ se $\{i : f(i) = g(i)\} \in U$. Questa è una relazione di equivalenza. È riflessiva poiché $I \in U$, ed è transitiva poiché $\{i : f(i) = h(i)\}$ contiene l'intersezione di due insiemi in $U$. L'*ultraprodotto* $\prod_{i \in I} M_i / U$ è l'insieme delle classi di equivalenza $[f]$. Se tutti gli $M_i$ sono lo stesso insieme $M$, è un'*ultrapotenza* di $M$.

Una relazione sui fattori dà una relazione sull'ultraprodotto nello stesso modo. Prendi $M_i = \mathbb{R}$ per ogni $i \in \omega$, e $U$ non principale. Poni $[f] < [g]$ se $\{n : f(n) < g(n)\} \in U$. Questo ordine è totale. Per due classi $[f]$ e $[g]$, i tre insiemi dove $f < g$, $f = g$ e $f > g$ coprono $\omega$, ed esattamente uno di essi appartiene a $U$. Qui l'ultrafiltro fa il lavoro: con il filtro di Fréchet, l'ordine non sarebbe totale. Ogni numero reale $r$ dà la classe $[r]$ della successione costante. La classe $\varepsilon = [n \mapsto 1/(n + 1)]$ è positiva e minore di ogni $[r]$ con $r > 0$, poiché l'insieme degli $n$ con $0 < 1/(n + 1) < r$ è cofinito. Quindi l'ultrapotenza ha elementi positivi infinitesimali. Il teorema di Łoś (@thm:lsk-los) dice che un enunciato del primo ordine vale in un ultraprodotto esattamente quando l'insieme degli $i$ dove vale in $M_i$ appartiene a $U$. Quindi l'ultrapotenza di $\mathbb{R}$ è un campo ordinato, come $\mathbb{R}$.

::: check chk:club-ultrafilter-uses
1. Sia $U$ un ultrafiltro non principale su $\omega$ che contiene i numeri pari. Trova $\lim_U x_n$ per $x_n = 1/(n + 1)$ e per $x_n = (-1)^n + 1/(n + 1)$. Riesci a trovare $\lim_U (-1)^{n(n+1)/2}$ da questi dati?
2. Colora la coppia $\{n, m\}$ con la parità di $n + m$. Trova un insieme omogeneo infinito di colore $0$. Ne esiste uno di colore $1$?
3. Nell'ultrapotenza di $\mathbb{R}$ qui sopra, confronta la classe $[n \mapsto n]$ con la classe $[r]$ di ogni numero reale $r$.
:::
