---
title: Integrali in involuzione
source: content/C8-classical-mechanics/10-liouville-arnold/01-larn-opening.md
source_hash: "e6f37f16"
translator: agent
reviewed_by: ""
---

Un integrale sottrae una dimensione: il moto resta su un insieme di livello. Per un grado di libertà questo basta, perché gli insiemi di livello di $H$ sono curve. Per $n$ gradi di libertà lo spazio delle fasi ha dimensione $2n$. Potrebbe sembrare che servano $2n - 1$ integrali per trovare le orbite. In realtà ne bastano $n$, se i loro parentesi di Poisson si annullano.

## Due definizioni

In questo capitolo $(N, \omega)$ è una varietà simplettica di dimensione $2n$, per esempio $T^*Q$, e tutte le funzioni sono lisce.

::: definition def:larn-involution (Involuzione)
Le funzioni lisce $F_1, \dots, F_n$ su $N$ sono **integrali in involuzione** della funzione hamiltoniana $H$ se
$$ \{F_i, H\} = 0 \quad\text{e}\quad \{F_i, F_j\} = 0 \qquad \text{per ogni } i, j . $$ {#eq:larn-involution}
:::

La prima condizione dice che ogni $F_i$ è un [[first-integral|primo integrale]] (@prop:cano-first-integral). La seconda dice che ogni $F_i$ è costante lungo il flusso di ogni $F_j$. Si può prendere $F_1 = H$, e allora la prima condizione fa parte della seconda.

::: definition def:larn-integrable (Sistema integrabile)
Il sistema $(N, \omega, H)$ è un **sistema integrabile di Liouville** se $H$ ha $n$ integrali in involuzione $F_1, \dots, F_n$, con $2n = \dim N$, tali che l'insieme dei punti dove $dF_1, \dots, dF_n$ sono linearmente dipendenti ha misura nulla.
:::

Misura nulla significa misura nulla in ogni carta, e questo non dipende dalle carte (@prop:pou-measure-zero-invariant). Chiamiamo un punto regolare se $dF_1, \dots, dF_n$ sono indipendenti in quel punto. I punti regolari formano un insieme aperto e, per definizione, questo insieme è denso. In un punto regolare $n$ è il numero massimo possibile di funzioni indipendenti in involuzione, come vedremo nella @prop:larn-lagrangian. Quindi la definizione chiede il massimo possibile.

::: pitfall pit:larn-integrable (Che cosa la definizione non chiede)
- Non chiede che gli integrali siano indipendenti dappertutto. In un equilibrio del pendolo $dH = 0$, e il pendolo è integrabile.
- Funzioni indipendenti non bastano. Le coordinate $q^1$ e $p_1$ sono indipendenti, ma $\{q^1, p_1\} = 1$.
- Vicino a un punto con $dH \ne 0$ esistono sempre coordinate canoniche con $p_1 = H$, e $p_1, \dots, p_n$ sono in involuzione [@arnold1989, §43]. La definizione chiede funzioni su tutto $N$. Quella è una proprietà dell'intero sistema.
:::

## Esempi

::: example ex:larn-one-degree (Un grado di libertà)
Sia $n = 1$ e $F_1 = H$. Il sistema è integrabile se e solo se i punti critici di $H$ hanno misura nulla. Per $H = \frac12p^2 - \cos q$ i punti critici sono $(\pi m, 0)$ con $m \in \mathbb{Z}$, quindi il pendolo è integrabile.
:::

::: example ex:larn-free (La particella libera)
Su $T^*\mathbb{R}^n$ sia $H = \lvert p \rvert^2/(2m)$ e $F_i = p_i$. Tutte le parentesi si annullano, e $dp_1, \dots, dp_n$ sono indipendenti dappertutto. Gli insiemi di livello $p = \text{const}$ sono copie di $\mathbb{R}^n$. Non sono compatti, e nessun moto torna al punto di partenza, tranne la quiete.
:::

::: example ex:larn-oscillators (Oscillatori)
Su $\mathbb{R}^{2n}$ sia
$$ H = \sum_{i = 1}^nF_i , \qquad F_i = \tfrac12\bigl( p_i^2 + \nu_i^2(q^i)^2 \bigr) , \qquad \nu_i > 0 . $$ {#eq:larn-oscillators}
Ogni $F_i$ dipende solo dalla propria coppia $(q^i, p_i)$, quindi tutte le parentesi si annullano. I differenziali sono dipendenti esattamente dove qualche coppia $(q^i, p_i)$ è $(0, 0)$. Questa è un'unione finita di sottospazi lineari di dimensione $2n - 2$, che ha misura nulla. In coordinate normali (@thm:sosc-normal-modes) ogni sistema di piccole oscillazioni attorno a un minimo non degenere ha questa forma dopo linearizzazione.
:::

::: example ex:larn-central (Il campo centrale)
Un punto di massa $m$ nel piano con energia potenziale $U(r)$, $r > 0$, ha gli integrali $H$ e $M = q^1p_2 - q^2p_1$. In coordinate polari
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{p_\theta^2}{r^2} \Bigr) + U(r) , \qquad M = p_\theta . $$ {#eq:larn-central}
Poiché $\theta$ non compare in $H$, $\{M, H\} = 0$. Poiché $dM = dp_\theta$, i differenziali sono dipendenti esattamente dove $\partial H/\partial p_r = 0$ e $\partial H/\partial r = 0$, cioè $p_r = 0$ e $U_{\mathrm{eff}}'(r) = 0$ per il valore $M$. Questi sono gli stati delle orbite circolari, insieme agli stati di quiete dove $U' = 0$. L'insieme $p_r = 0$ ha misura nulla, quindi il sistema è integrabile. Nello spazio, $H$, $\lvert\mathbf{M}\rvert^2$ e $M_3$ sono in involuzione per la @prop:cano-angular-brackets.
:::

::: example ex:larn-top (La trottola simmetrica)
La trottola simmetrica pesante della @def:rigb-heavy-top ha come spazio delle configurazioni $SO(3)$, quindi $n = 3$. I suoi integrali sono $H$, la componente $M_3$ del momento angolare lungo l'asse del corpo e la componente $M_z$ lungo la verticale (@prop:rigb-top-integrals). Sono in involuzione e sono indipendenti tranne che su un insieme di misura nulla. Lo dimostri nell'@exr:larn-top. Sono dipendenti nelle precessioni stazionarie, e anche nella trottola addormentata della @prop:rigb-sleeping-top. Il corpo rigido libero è anch'esso integrabile (@prop:rigb-integrals). Se i suoi momenti principali (@def:rigb-principal-moments) non sono tutti uguali, prendi $H$, $\lvert\mathbf{M}\rvert^2$ e $M_z$. Se lo sono tutti, prendi $H$, $M_3$ e $M_z$.
:::

Che dire del pendolo doppio? Per $n = 2$ serve un integrale in più oltre a $H$. A basse energie il suo moto è vicino a quello di due oscillatori. Ad energie più alte la @fig:lagm-chaos mostra moti che si separano con rapidità esponenziale, e vedremo che nessun moto sui tori di questo capitolo lo fa. Questo è un indizio numerico, non una dimostrazione. Per parametri vicini a un caso limite integrabile, Dullin dimostra con il metodo di Melnikov che il pendolo doppio è caotico [@dullin1994]. Noi non usiamo questo risultato.

::: check chk:larn-opening
1. Sia $n = 2$ e $H = \frac12(p_1^2 + p_2^2) + U(q^1)$. Trova due integrali in involuzione. Quando sono indipendenti tranne che su un insieme di misura nulla?
2. Sono $q^1 + p_2$ e $q^2 + p_1$ in involuzione su $\mathbb{R}^4$?
3. Nell'@ex:larn-oscillators, usa $H, F_2, \dots, F_n$ invece di $F_1, \dots, F_n$. Dove sono dipendenti?
:::
