---
title: Più colori
source: content/D1-discrete-mathematics/14-ramsey/03-more-colors.md
source_hash: "7d87dd43"
translator: agent
reviewed_by: ""
---

Colora gli archi di un grafo completo con tre colori invece di due. Esiste di nuovo una dimensione che obbliga ad avere un triangolo di un solo colore? Il trucco è fondere due colori in uno e usare il teorema con meno colori.

## Numeri di Ramsey per $r$ colori

::: definition def:ram-multicolor (Numeri di Ramsey per più colori)
Sia $r \ge 1$ e $k_1, \dots, k_r \ge 1$. Il numero di Ramsey $R(k_1, \dots, k_r)$ è il più piccolo $n$ tale che ogni colorazione degli archi di $K_n$ con i colori $1, \dots, r$ contenga, per qualche $i$, un $K_{k_i}$ nel colore $i$. Scriviamo $R_r(3)$ per $R(3, \dots, 3)$ con $r$ numeri 3.
:::

::: lean def:ram-multicolor
:::

Per $r = 2$ questa è la @def:ramsey-number con il rosso come colore 1 e il blu come colore 2. Per $r = 1$ c'è un solo colore, ogni arco lo ha, e $R(k_1) = k_1$.

::: theorem thm:ram-multicolor (Teorema di Ramsey per $r$ colori)
Per ogni $r \ge 1$ e $k_1, \dots, k_r \ge 1$, il numero $R(k_1, \dots, k_r)$ esiste. Per $r \ge 3$,
$$ R(k_1, \dots, k_r) \le R\bigl(k_1, \dots, k_{r-2}, R(k_{r-1}, k_r)\bigr) . $$ {#eq:ram-merge}
:::

::: proof
Procediamo per induzione su $r$. I casi $r = 1$ e $r = 2$ valgono per l'osservazione precedente e per il @thm:ramsey-finite. Sia $r \ge 3$ e sia $m = R(k_{r-1}, k_r)$. Per l'ipotesi induttiva, $n = R(k_1, \dots, k_{r-2}, m)$ esiste, per $r - 1$ colori.

Prendi una colorazione degli archi di $K_n$ con $r$ colori. Fondi i colori $r - 1$ e $r$ in un nuovo colore, chiamato $r - 1$. Il risultato è una colorazione con $r - 1$ colori. Per la scelta di $n$, contiene un $K_{k_i}$ nel colore $i$ per qualche $i \le r - 2$, oppure un $K_m$ nel colore fuso. Nel primo caso abbiamo finito, poiché i colori $1, \dots, r - 2$ non sono cambiati. Nel secondo caso, gli archi di questo $K_m$ hanno solo i vecchi colori $r - 1$ e $r$. Poiché $m = R(k_{r-1}, k_r)$, contiene un $K_{k_{r-1}}$ nel colore $r - 1$ oppure un $K_{k_r}$ nel colore $r$.
:::

::: lean thm:ram-multicolor
:::

La fusione dimostra l'esistenza ma dà stime grossolane. Per i triangoli, la partizione da un vertice fa meglio.

## Tre colori e triangoli

::: proposition prop:ram-r333 (Tre colori)
$R(3, 3, 3) \le 17$.
:::

::: proof
Colora gli archi di $K_{17}$ con tre colori e fissa un vertice $v$. Ha 16 archi. Per il principio dei cassetti generale (@thm:pigeonhole-general), almeno $\lceil 16/3 \rceil = 6$ di essi hanno lo stesso colore, diciamo il colore 1, verso i vertici di un insieme $A$ con $|A| \ge 6$. Se un arco interno ad $A$ ha colore 1, forma con $v$ un triangolo di colore 1. Altrimenti gli archi interni ad $A$ hanno solo i colori 2 e 3. Poiché $|A| \ge 6 = R(3, 3)$, l'insieme $A$ contiene un triangolo di colore 2 o di colore 3.
:::

::: lean prop:ram-r333
:::

La stima è la migliore possibile: R. E. Greenwood e A. M. Gleason nel 1955 diedero una colorazione di $K_{16}$ con tre colori senza alcun triangolo monocromatico [@greenwood1955]. Quindi $R(3, 3, 3) = 17$ (@exr:ram-r333). Questo è l'unico valore esatto noto di un numero di Ramsey $R_r(3)$ con più di due colori.

La stessa partizione funziona per $r$ colori. Un vertice di $K_n$ ha $n - 1$ archi. Se $n - 1 > r (R_{r-1}(3) - 1)$, il principio dei cassetti dà un colore con almeno $R_{r-1}(3)$ di quegli archi, e il ragionamento finisce come sopra. Questo dà
$$ R_r(3) \le r \bigl(R_{r-1}(3) - 1\bigr) + 2 , $$ {#eq:ram-triangle-colors}
e l'@exr:ram-multicolor-bound la trasforma in $R_r(3) \le 3 \cdot r!$. La Sezione 5 usa i numeri $R_r(3)$ per risolvere un'equazione negli interi.

::: example ex:ram-r333-bound (Da due a tre colori)
Con $r = 2$, l'(@eq:ram-triangle-colors) dà $R(3, 3) \le 2 (R_1(3) - 1) + 2 = 2 \cdot 2 + 2 = 6$, di nuovo il problema della festa. Con $r = 3$ dà $R_3(3) \le 3 \cdot 5 + 2 = 17$, che è la @prop:ram-r333. Con $r = 4$ dà $R_4(3) \le 4 \cdot 16 + 2 = 66$. Il valore vero di $R_4(3)$ è sconosciuto; è compreso tra 51 e 62.
:::

::: check chk:ram-colors
1. Quanto vale $R(3, 3, 2)$? (Un $K_2$ di colore 3 è un singolo arco di colore 3.)
2. Usa l'(@eq:ram-merge) per stimare dall'alto $R(3, 3, 3)$ e confronta il risultato con la @prop:ram-r333.
3. Perché la dimostrazione della @prop:ram-r333 non funziona per $K_{16}$?
:::
