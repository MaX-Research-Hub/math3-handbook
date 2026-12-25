---
title: Assiomi e piani finiti
source: content/G2-classical-geometry/08-projective-plane/03-rpp-axioms.md
source_hash: "27188ae0"
translator: agent
reviewed_by: ""
---

Il piano $\mathbf{P}^2(F)$ ha tre proprietà che usano solo punti, rette e incidenza. Le prendiamo come assiomi, come abbiamo fatto nel Capitolo 1 per le geometrie di incidenza.

::: definition def:rpp-projective-plane (Piano proiettivo)
Un **piano proiettivo** è un insieme di punti e un insieme di rette, con una relazione «il punto $P$ appartiene alla retta $\ell$», tale che:

- P1: due punti distinti qualsiasi appartengono a esattamente una retta;
- P2: due rette distinte qualsiasi si incontrano in esattamente un punto;
- P3: esistono quattro punti, a tre a tre non allineati.

Un **piano proiettivo finito** è un piano proiettivo con un numero finito di punti.
:::

::: lean def:rpp-projective-plane
:::

Un piano proiettivo è una geometria di incidenza nel senso della @def:hax-incidence-geometry, poiché il @thm:rpp-counts qui sotto mostra che ogni retta ha almeno tre punti. Per P2 non ha parallele. Il piano $\mathbf{P}^2(F)$ soddisfa P1 e P2 per il @thm:rpp-join-meet. Per P3 prendi $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$ e $[1 : 1 : 1]$: tre qualsiasi di essi hanno determinante $\pm 1$, quindi per il @thm:rpp-collinear-det non ce ne sono tre allineati.

## Ordine e conteggi

::: theorem thm:rpp-counts (Conteggi in un piano proiettivo)
In un piano proiettivo tutte le rette hanno lo stesso numero di punti. Se questo numero è finito, indichiamolo con $n + 1$. Allora $n \ge 2$, e:

1. ogni punto appartiene a $n + 1$ rette;
2. ci sono $n^2 + n + 1$ punti;
3. ci sono $n^2 + n + 1$ rette.
:::

::: proof
Siano $A$, $B$, $C$, $D$ i quattro punti di P3. Per prima cosa, la retta $AB$ ha un terzo punto. Le rette $AB$ e $CD$ si incontrano in un punto $E$ per P2. Se $E = A$, allora $A$ appartiene a $CD$, e $A$, $C$, $D$ sono allineati, il che è falso. Allo stesso modo $E \ne B$.

Ora siano $\ell \ne m$ due rette. Troviamo un punto $X$ che non appartenga a nessuna delle due. Se uno tra $A$, $B$, $C$, $D$ non appartiene a nessuna delle due, prendiamolo. Altrimenti ciascuno dei quattro appartiene a $\ell$ o a $m$. Ciascuna delle due rette contiene al massimo due di essi, quindi ciascuna ne contiene esattamente due e nessun punto appartiene a entrambe. Siano $\ell = AB$ e $m = CD$. Sia $X$ il punto comune di $AC$ e $BD$. Se $X$ appartenesse ad $AB$, sarebbe $A$, il punto comune di $AB$ e $AC$, e allora $A$ apparterrebbe a $BD$. Questo è falso, e allo stesso modo $X$ non appartiene a $CD$.

Per un punto $P$ su $\ell$, la retta $XP$ incontra $m$ in un punto $P'$. La stessa regola da $m$ a $\ell$ è l'inversa di $P \mapsto P'$, quindi questa applicazione è una biiezione da $\ell$ a $m$. Quindi tutte le rette hanno lo stesso numero $n + 1$ di punti, e $n + 1 \ge 3$ per il primo passo.

(1) Sia $P$ un punto. Una delle rette $AB$, $AC$, $BC$ non contiene $P$: se tutte e tre contenessero $P$, allora $AB$ e $AC$ avrebbero in comune $A$ e $P$, quindi $P = A$, e allo stesso modo $P = B$. Sia $\ell$ una retta di queste. Ogni retta per $P$ incontra $\ell$ in un punto, e ogni punto $Q$ di $\ell$ determina la retta $PQ$. Quindi le rette per $P$ corrispondono agli $n + 1$ punti di $\ell$.

(2) Ciascun punto diverso da $P$ appartiene a esattamente una delle $n + 1$ rette per $P$, e ciascuna di esse contiene $n$ punti diversi da $P$. Quindi ci sono $1 + (n + 1)n = n^2 + n + 1$ punti.

(3) Contiamo le coppie formate da un punto e una retta che passa per quel punto. Con $L$ rette, questo dà $L(n + 1) = (n^2 + n + 1)(n + 1)$.
:::

::: lean thm:rpp-counts
:::

::: definition def:rpp-order (Ordine di un piano proiettivo)
L'**ordine di un piano proiettivo** con un numero finito di punti è il numero $n$ del @thm:rpp-counts, uno in meno del numero di punti su una retta.
:::

::: lean def:rpp-order
:::

Per un campo $\mathbb{F}_q$ con $q$ elementi, una retta di $\mathbf{P}^2(\mathbb{F}_q)$ è un sottospazio di dimensione $2$. Ha $q^2 - 1$ vettori non nulli, e ogni punto ne ha $q - 1$, quindi la retta ha $q + 1$ punti. Quindi $\mathbf{P}^2(\mathbb{F}_q)$ ha ordine $q$ e $q^2 + q + 1$ punti.

::: proposition prop:rpp-fano (Il piano di Fano) {lean="none: the proof is long and is left to a later pass"}
Il piano $\mathbf{P}^2(\mathbb{F}_2)$ ha sette punti e sette rette. Le sue rette sono le terne $\{ u, v, u + v \}$ di vettori non nulli di $\mathbb{F}_2^3$, ed è isomorfo al **piano di Fano** della @fig:hax-fano. Ciascun piano proiettivo di ordine $2$ è isomorfo a questo.
:::

::: proof
Su $\mathbb{F}_2$ l'unico scalare non nullo è $1$, quindi i punti sono i sette vettori non nulli. La retta per $u$ e $v$ è il sottospazio $\{ 0, u, v, u + v \}$, quindi i suoi punti sono $u$, $v$ e $u + v$. La @fig:rpp-fano colloca i sette vettori sul piano di Fano del Capitolo 1 in modo che ciascuna delle sue sette rette sia una terna di questo tipo. L'ultimo enunciato è l'@exr:rpp-order-two.
:::

::: figure fig:rpp-fano {fig=g2-rpp-fano width=0.45}
Il piano di Fano come $\mathbf{P}^2(\mathbb{F}_2)$. Ciascun punto è un vettore non nullo di $\mathbb{F}_2^3$, scritto come tre cifre binarie. Tre punti sono allineati esattamente quando la somma dei loro vettori è $0$: la circonferenza contiene $011$, $101$ e $110$.
:::

Quali numeri sono ordini di piani proiettivi? Ogni potenza di un primo $q$ lo è, per $\mathbf{P}^2(\mathbb{F}_q)$. Richard Bruck e Herbert Ryser dimostrarono una condizione nel 1949 [@bruck1949]. Sia $n$ un numero che lascia resto $1$ o $2$ nella divisione per $4$. Se esiste un piano di ordine $n$, allora $n$ è somma di due quadrati. Quindi non esiste un piano di ordine $6$. L'ordine $10$ supera questo test, e una lunga ricerca al computer riferita da Clement Lam nel 1991 ha mostrato che non esiste un piano di ordine $10$ [@lam1991]. Non si sa se esista un piano di ordine $12$.

## Dal piano affine al piano proiettivo e viceversa

Il piano esteso della @def:rpp-point-at-infinity mette in relazione i due tipi di piani.

::: theorem thm:rpp-affine-completion (Piani affini e piani proiettivi) {lean="none: the proof is long and is left to a later pass"}
1. Per ogni piano affine $A$, il piano esteso $\bar{A}$ è un piano proiettivo. Se $A$ ha ordine $n$, allora $\bar{A}$ ha ordine $n$.
2. Sia $\ell$ una retta di un piano proiettivo $\Pi$. I punti non su $\ell$, con le rette $m \ne \ell$ ristrette a questi punti, formano un piano affine, e il suo piano esteso è isomorfo a $\Pi$.
:::

::: proof
(1) Verifichiamo P1. Due punti $P$, $Q$ di $A$ stanno sulla retta $\overline{PQ}$. Ogni altra retta di $\bar{A}$ passante per essi sarebbe $\bar{m}$ con $P$ e $Q$ su $m$, quindi $m = PQ$. Un punto $P$ di $A$ e una classe $c$ di parallele stanno su $\bar{m}$, dove $m$ è la retta di $c$ passante per $P$. Per l'assioma delle parallele esiste esattamente una retta di questo tipo. Due punti all'infinito stanno solo sulla retta all'infinito, poiché ogni $\bar{m}$ ha un solo punto all'infinito.

Per P2, sia $\bar{\ell} \ne \bar{m}$. Se $\ell \parallel m$, esse si incontrano solo nella loro classe. Altrimenti si incontrano in un punto di $A$, e le loro classi sono diverse. La retta $\bar{\ell}$ incontra la retta all'infinito solo nella classe di $\ell$. Per P3, siano $X$, $Y$, $Z$ tre punti di $A$ non allineati. La parallela a $XY$ per $Z$ e la parallela a $XZ$ per $Y$ si incontrano in un punto $W$, poiché le rette parallele a $XY$ e a $XZ$ non possono essere parallele tra loro. Una breve verifica mostra che $W$ non appartiene a nessuna delle rette $XY$, $XZ$, $YZ$. Se $A$ ha ordine $n$, ogni retta ha $n$ punti e ne acquista uno, quindi $\bar{A}$ ha ordine $n$. Il punto 2 è l'@exr:rpp-affine-minus-line.
:::

I piani affini finiti e i piani proiettivi finiti vengono a coppie: esiste un piano proiettivo di ordine $n$ esattamente quando esiste un piano affine di ordine $n$.

::: example ex:rpp-moulton-plane (Il piano di Moulton)
I punti del piano di Moulton sono quelli di $\mathbb{R}^2$. Le sue rette sono le rette verticali e le rette ordinarie di pendenza $m \ge 0$. Una retta di pendenza negativa è spezzata dove attraversa l'asse $x$: per $m < 0$ e ogni $a$, l'insieme dei punti con $y = m(x - a)$ per $y \ge 0$ e $y = (m/2)(x - a)$ per $y \le 0$ è una retta. Forest Ray Moulton mostrò nel 1902 che questo è un piano affine [@moulton1902]. Il suo piano esteso è un piano proiettivo, e il @thm:rpp-moulton mostra che non è $\mathbf{P}^2(F)$ per alcun campo $F$.
:::

::: check chk:rpp-axioms
1. Quanti punti ha una retta di $\mathbf{P}^2(\mathbb{F}_5)$, e quanti punti ha il piano?
2. Nella @fig:rpp-fano, quale retta contiene i punti $100$ e $011$, e qual è il suo terzo punto?
3. Un piano affine ha $25$ punti. Quanti punti e quante rette ha il suo piano esteso?
:::
