---
title: La disuguaglianza triangolare
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/03-iso-triangle-inequality.md
source_hash: "1ed28831"
translator: agent
reviewed_by: ""
---

In S12, Capitolo 3, hai costruito triangoli con tre bastoncini e hai scoperto che bastoncini di 3 cm, 4 cm e 8 cm non si chiudono in un triangolo. La regola è che ogni lato deve essere più corto degli altri due insieme. In S12 abbiamo chiamato questa regola disuguaglianza triangolare e l'abbiamo verificata con riga e compasso. Ora la dimostriamo a partire dagli assiomi.

::: theorem thm:iso-triangle-inequality (La disuguaglianza triangolare)
In ogni triangolo $ABC$,
$$ AB + BC > AC. $$ {#eq:iso-triangle-inequality}
Lo stesso vale per ogni lato: la somma di due lati qualsiasi è maggiore del terzo.
:::

La dimostrazione prolunga il lato $AB$ oltre $B$, come nella @fig:iso-triangle-inequality.

::: figure fig:iso-triangle-inequality {fig=s16-iso-triangle-inequality width=0.6}
Prolunga $AB$ oltre $B$ fino a $D$ con $BD = BC$. Allora $AD = AB + BC$, il triangolo $BCD$ è isoscele e in $\triangle ACD$ l'angolo in $C$ è maggiore dell'angolo in $D$.
:::

::: proof
Sulla semiretta opposta a $BA$ scegli il punto $D$ con $BD = BC$ (Assioma 2), come nella @fig:iso-triangle-inequality. Allora $B$ è compreso tra $A$ e $D$, quindi $AD = AB + BD = AB + BC$.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle BCD = \angle BDC$ | $BC = BD$, e il @thm:cgr-base-angles in $\triangle BCD$ |
| 2. $B$ è interno all'angolo $\angle ACD$ | $B$ è compreso tra $A$ e $D$ |
| 3. $\angle ACD = \angle ACB + \angle BCD > \angle BCD$ | 2, e Assioma 4 (c) |
| 4. $\angle ACD > \angle ADC$ | 3 e 1, perché $\angle ADC = \angle BDC$ |
| 5. $AD > AC$ | 4, e il @thm:iso-larger-side (b) in $\triangle ACD$ |
| 6. $AB + BC > AC$ | 5, perché $AD = AB + BC$ |

I nomi dei vertici sono arbitrari, quindi la stessa dimostrazione vale per ogni lato.
:::

La disuguaglianza è stretta perché $A$, $B$ e $C$ non sono allineati. Per tre punti allineati, $AB + BC = AC$ quando $B$ è compreso tra $A$ e $C$, come nel Capitolo 1. Insieme, per tre punti qualsiasi,
$$ AB + BC \ge AC, $$
e l'uguaglianza vale esattamente quando $B$ sta sul segmento $AC$. Il cammino più breve da $A$ a $C$ passando per un punto $B$ è quello con $B$ sul segmento rettilineo.

::: corollary cor:iso-difference (Un lato è maggiore della differenza degli altri due)
In ogni triangolo, $|AB - BC| < AC < AB + BC$.
:::

::: proof
La disuguaglianza a destra è l'@eq:iso-triangle-inequality. Per quella a sinistra, applica il teorema agli altri due lati: $AC + BC > AB$ dà $AB - BC < AC$, e $AC + AB > BC$ dà $BC - AB < AC$. Queste due dicono $|AB - BC| < AC$.
:::

::: example ex:iso-which-triangles (Quali tre lunghezze formano un triangolo?)
Basta confrontare la lunghezza maggiore con la somma delle altre due.

(a) 3, 4 e 8: $3 + 4 = 7 < 8$, quindi il triangolo non esiste.

(b) 5, 5 e 9: $5 + 5 = 10 > 9$, quindi il triangolo esiste. È isoscele e schiacciato.

(c) 2, 3 e 5: $2 + 3 = 5$, non più di 5. I tre punti sarebbero allineati, quindi non esiste un triangolo.
:::

Perché basta controllare la lunghezza maggiore? Se $c$ è la maggiore tra $a$, $b$, $c$, allora $a + c > b$ e $b + c > a$ valgono subito, quindi solo $a + b > c$ può non valere. Che la condizione sia anche sufficiente, cioè che esista un triangolo con lati $a$, $b$, $c$ quando $a + b > c$, richiede l'assioma del Capitolo 11 secondo cui due circonferenze si intersecano.

::: example ex:iso-third-side (Quanto può essere lungo il terzo lato)
Due lati di un triangolo misurano 4 cm e 9 cm. Per il @cor:iso-difference, il terzo lato $x$ soddisfa $9 - 4 < x < 9 + 4$, cioè $5 < x < 13$. Se il triangolo è anche isoscele, $x$ vale 4 oppure 9, e solo $x = 9$ è compreso tra 5 e 13. Quindi il terzo lato è 9 cm.
:::

::: example ex:iso-road-crossing (Un percorso attraverso una strada)
Due villaggi $A$ e $B$ si trovano da parti opposte di una strada rettilinea $\ell$. Un percorso va da $A$ a un punto $X$ della strada e poi a $B$. Per quale $X$ il percorso $AX + XB$ è più breve? Per l'Assioma 3 (b) il segmento $AB$ incontra $\ell$ in un punto $X_0$, e $AX_0 + X_0B = AB$. Per qualsiasi altro punto $X$ di $\ell$, i punti $A$, $X$, $B$ non sono allineati, perché la retta $AB$ incontra $\ell$ solo in $X_0$. Quindi $AX + XB > AB$ per la disuguaglianza triangolare. Il punto migliore è $X_0$, dove il segmento rettilineo $AB$ attraversa la strada. Quando $A$ e $B$ stanno dalla stessa parte di $\ell$ la questione è più difficile; l'@exr:iso-heron-reflection la risolve.
:::

::: pitfall pit:iso-straight-line-proof (Dare per scontato che la retta sia la via più breve)
«Il segmento $AC$ è il cammino più breve da $A$ a $C$, quindi $AB + BC > AC$.» Questo ragionamento usa ciò che deve dimostrare. L'enunciato che un segmento rettilineo è più breve di un cammino con un angolo è la disuguaglianza triangolare. Una dimostrazione deve raggiungerlo a partire dagli assiomi, come sopra.
:::

::: check chk:iso-triangle-inequality
1. Esiste un triangolo con lati 6, 7 e 12? Con 6, 7 e 13?
2. Due lati di un triangolo misurano 7 e 3. Quali numeri interi può valere il terzo lato?
3. I punti $A$, $B$, $C$ soddisfano $AB = 4$, $BC = 6$ e $AC = 10$. Che cosa puoi dire di questi punti?
:::
