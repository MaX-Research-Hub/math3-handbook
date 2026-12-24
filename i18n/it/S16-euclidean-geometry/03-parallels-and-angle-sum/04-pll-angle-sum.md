---
title: La somma degli angoli di un triangolo
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/04-pll-angle-sum.md
source_hash: "4ba27a4e"
translator: agent
reviewed_by: ""
---

Ora possiamo dimostrare il teorema della pagina iniziale. La dimostrazione è quella di S12, Capitolo 2, ma ogni passo ora ha un motivo che viene dagli assiomi, e possiamo vedere dove entra l'Assioma 6.

::: theorem thm:pll-angle-sum (La somma degli angoli di un triangolo)
I tre angoli di un triangolo hanno somma $180^\circ$.
:::

La @fig:pll-angle-sum mostra l'idea: una parallela a un lato per il vertice opposto.

::: figure fig:pll-angle-sum {fig=s16-pll-angle-sum width=0.57}
La retta $DE$ per $C$ è parallela ad $AB$. Gli angoli alterni in $C$ copiano gli angoli $\alpha$ e $\beta$ del triangolo e, insieme a $\gamma$, riempiono l'angolo piatto in $C$.
:::

::: proof
Sia $ABC$ un triangolo con angoli $\alpha$, $\beta$ e $\gamma$ in $A$, $B$ e $C$. Sia $DE$ la retta per $C$ parallela ad $AB$, con $D$ dalla parte opposta a $B$ rispetto alla retta $AC$, ed $E$ dalla parte opposta ad $A$ rispetto alla retta $BC$ (@fig:pll-angle-sum).

| Enunciato | Motivo |
| --- | --- |
| 1. Esiste una retta $DE$ per $C$ parallela ad $AB$ | @cor:pll-parallel-exists |
| 2. $\angle DCA = \alpha$ | angoli alterni della trasversale $AC$ delle parallele $DE$ e $AB$, @thm:pll-parallel-alternate |
| 3. $\angle ECB = \beta$ | angoli alterni della trasversale $BC$, @thm:pll-parallel-alternate |
| 4. $\angle DCA + \angle ACB + \angle BCE = 180^\circ$ | $D$, $C$, $E$ stanno su una retta; somma degli angoli e angoli adiacenti, @def:prf-axiom-protractor |
| 5. $\alpha + \gamma + \beta = 180^\circ$ | 2, 3 e 4 |

Il passo 4 usa il fatto che $A$ e $B$ stanno dalla stessa parte della retta $DE$, perché il segmento $AB$ non incontra la retta parallela $DE$. Quindi le semirette $CA$ e $CB$ dividono l'angolo piatto $DCE$ in tre parti.
:::

L'Assioma 6 entra solo nei passi 2 e 3, tramite il @thm:pll-parallel-alternate. Il passo 1 non richiede un nuovo assioma: l'esistenza della parallela è già data dal @cor:pll-parallel-exists.

La prima conseguenza è l'enunciato di S12 sugli angoli esterni. Confrontalo con la disuguaglianza del @thm:pll-exterior-inequality: ora conosciamo la misura esatta.

::: corollary cor:pll-exterior-angle (Teorema dell'angolo esterno)
Un angolo esterno di un triangolo è uguale alla somma dei suoi due angoli interni non adiacenti.
:::

::: proof
Sia $\angle ACD$ l'angolo esterno in $C$ del triangolo $ABC$. Per l'@eq:pll-linear-pair, $\angle ACD = 180^\circ - \angle ACB$. Per il @thm:pll-angle-sum, $180^\circ - \angle ACB = \angle A + \angle B$.
:::

La @fig:pll-exterior-angle mostra una seconda dimostrazione, che non usa la somma degli angoli. La parallela $CE$ a $BA$ divide l'angolo esterno in una copia di $\alpha$ (angoli alterni) e una copia di $\beta$ (angoli corrispondenti).

::: figure fig:pll-exterior-angle {fig=s16-pll-exterior-angle width=0.57}
La retta $CE$ è parallela a $BA$. Suddivide l'angolo esterno $\angle ACD$ in $\angle ACE = \alpha$, un angolo alterno, e $\angle ECD = \beta$, un angolo corrispondente.
:::

La somma degli angoli ci dà un elenco di fatti che useremo in ogni capitolo successivo.

::: corollary cor:pll-angle-facts (Fatti che seguono dalla somma degli angoli)
(a) I due angoli acuti di un triangolo rettangolo hanno somma $90^\circ$.

(b) Ciascun angolo di un triangolo equilatero è di $60^\circ$.

(c) Se due angoli di un triangolo sono uguali a due angoli di un altro triangolo, allora anche i terzi angoli sono uguali.

(d) In un triangolo isoscele con angolo $\theta$ tra i lati uguali, ciascun angolo alla base è di $90^\circ - \frac{\theta}{2}$.
:::

::: proof
(a) Se $\angle C = 90^\circ$, allora $\angle A + \angle B = 180^\circ - 90^\circ = 90^\circ$. (b) Un triangolo equilatero è isoscele con ciascun lato come base, quindi per il @thm:cgr-base-angles tutti e tre gli angoli sono uguali. Ciascuno è di $180^\circ \div 3 = 60^\circ$. (c) Ciascun terzo angolo è di $180^\circ$ meno la somma degli altri due, e queste somme sono uguali. (d) Gli angoli alla base sono uguali per il @thm:cgr-base-angles, quindi ciascuno è di $\frac{1}{2}(180^\circ - \theta)$.
:::

::: example ex:pll-algebra-angles
In un triangolo gli angoli sono $x + 10^\circ$, $2x$ e $3x - 40^\circ$. Per il @thm:pll-angle-sum, $6x - 30^\circ = 180^\circ$, quindi $x = 35^\circ$, e gli angoli sono $45^\circ$, $70^\circ$ e $65^\circ$. Verifica: $45 + 70 + 65 = 180$.
:::

::: example ex:pll-exterior-use
L'angolo esterno in $C$ di un triangolo $ABC$ è di $130^\circ$, e $\angle A = 2\angle B$. Per il @cor:pll-exterior-angle, $\angle A + \angle B = 130^\circ$, quindi $3\angle B = 130^\circ$. Allora $\angle B = 43\tfrac{1}{3}^\circ$, $\angle A = 86\tfrac{2}{3}^\circ$, e $\angle ACB = 180^\circ - 130^\circ = 50^\circ$.
:::

::: example ex:pll-bisector-angle
In un triangolo $ABC$, $\angle A = 70^\circ$ e $\angle B = 50^\circ$. La bisettrice dell'angolo $C$ incontra $AB$ in $D$. Trova $\angle ADC$. Anzitutto $\angle C = 180^\circ - 70^\circ - 50^\circ = 60^\circ$, quindi $\angle ACD = 30^\circ$. Nel triangolo $ADC$, $\angle ADC = 180^\circ - 70^\circ - 30^\circ = 80^\circ$. Come verifica, $\angle BDC$ è un angolo esterno del triangolo $ADC$, quindi è di $70^\circ + 30^\circ = 100^\circ$, e infatti $80^\circ + 100^\circ = 180^\circ$.
:::

::: pitfall pit:pll-circular (Un circolo vizioso)
Ecco una «dimostrazione» della somma degli angoli. «Per il teorema dell'angolo esterno, $\angle ACD = \angle A + \angle B$. Aggiungi $\angle ACB$ a entrambi i membri: $180^\circ = \angle A + \angle B + \angle ACB$.» Ogni passo è corretto, ma il teorema dell'angolo esterno è stato dimostrato dalla somma degli angoli nel @cor:pll-exterior-angle. Quindi la dimostrazione usa ciò che deve dimostrare, l'errore del @pit:prf-circular. È una dimostrazione solo se il teorema dell'angolo esterno ha una dimostrazione propria, come quella della @fig:pll-exterior-angle. Quando citi un teorema, controlla che la sua dimostrazione non abbia usato l'enunciato che stai dimostrando.
:::

::: remark rem:pll-sum-and-axiom (La somma degli angoli e l'Assioma 6)
La somma degli angoli richiede l'Assioma 6 e, in un certo senso, è l'Assioma 6. Con i soli Assiomi da 1 a 5, si può dimostrare che la somma degli angoli di ogni triangolo è al massimo $180^\circ$. Si può anche dimostrare che se un triangolo ha somma esattamente $180^\circ$, allora ogni triangolo ce l'ha, e ne segue l'Assioma 6. Quindi il triangolo di Gauss tra le montagne era davvero un modo di mettere alla prova l'assioma. L'@exr:pll-saccheri e l'@exr:pll-legendre compiono i primi passi di questa teoria.
:::

::: check chk:pll-angle-sum
1. Due angoli di un triangolo sono di $38^\circ$ e $57^\circ$. Trova il terzo angolo e i tre angoli esterni.
2. Un triangolo rettangolo ha un angolo di $24^\circ$. Trova l'altro angolo acuto.
3. Quali passi della dimostrazione del @thm:pll-angle-sum usano l'Assioma 6?
4. Un triangolo isoscele può avere un angolo alla base di $90^\circ$? Indica due motivi diversi.
:::
