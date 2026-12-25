---
title: Conta i modi
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/02-chc-count.md
source_hash: "7121c264"
translator: agent
reviewed_by: ""
---

Un dado può cadere in 6 modi, e ogni faccia è probabile quanto le altre. Diciamo che i 6 modi sono ugualmente probabili. Il 6 esce in 1 dei 6 modi, quindi la probabilità che vinca Kim è 1 su 6. Un numero da 1 a 5 esce in 5 dei 6 modi, quindi la probabilità di Ben è 5 su 6.

::: proposition prop:chc-count (Conta i modi)
Quando tutti i modi sono ugualmente probabili, la probabilità di una cosa è il numero di modi in cui succede, sul numero di tutti i modi.
:::

::: proof (Perché funziona)
Se tiri il dado molte volte, ogni faccia esce circa tante volte quanto le altre. Quindi ogni faccia esce circa 1 volta su 6. Kim vince con 1 faccia, quindi vince circa 1 volta su 6. Ben vince con 5 facce, quindi vince circa 5 volte su 6.
:::

Possiamo scrivere una probabilità come frazione: 1 su 6 è $\frac{1}{6}$, e 5 su 6 è $\frac{5}{6}$. «Impossibile» vuol dire 0 modi, quindi la sua probabilità è 0. «Certo» vuol dire tutti i modi, quindi la sua probabilità è 1. Sulla linea della probabilità della @fig:chc-line, B si trova a $\frac{1}{6}$ e D a $\frac{5}{6}$.

Un gioco è equo quando ogni giocatore ha la stessa probabilità di vincere. Il gioco di Kim non è equo. Un gioco equo con un dado: Kim vince con 1, 2 o 3, e Ben vince con 4, 5 o 6. Ognuno ha 3 probabilità su 6, che è $\frac{1}{2}$.

Uno spinner con parti uguali funziona nello stesso modo. Ogni parte è un modo. La @fig:chc-spinners mostra tre spinner.

::: figure fig:chc-spinners {fig=s8-chc-spinners width=0.9}
Tre spinner con parti uguali. (a) La probabilità del blu è 1 su 2. (b) È 1 su 4. (c) È 2 su 6, che è $\frac{1}{3}$.
:::

::: example ex:chc-even (Un numero pari)
Qual è la probabilità che con un dado esca un numero pari? Le facce pari sono 2, 4 e 6: 3 modi su 6. Quindi la probabilità è 3 su 6, che è $\frac{3}{6} = \frac{1}{2}$: è alla pari.
:::

::: pitfall pit:chc-unequal (Parti diverse tra loro)
Lo spinner della @fig:chc-unequal ha 3 parti, e una è blu. Ben dice che la probabilità del blu è 1 su 3. Ma le parti non sono ugualmente probabili: la parte blu è metà del cerchio. La probabilità del blu è 1 su 2. Conta i modi solo quando sono ugualmente probabili.
:::

::: figure fig:chc-unequal {fig=s8-chc-unequal width=0.45}
Uno spinner con parti diverse tra loro. Il blu è metà del cerchio, il rosso e l'arancione sono un quarto ciascuno.
:::

::: check chk:chc-count
1. Qual è la probabilità che con un dado esca un numero maggiore di 4?
2. Uno spinner ha 5 parti uguali: 2 sono rosse e 3 sono blu. Qual è la probabilità del rosso?
3. Lan vince se esce 1 o 2. Tom vince se esce 5 o 6. Nessuno vince con 3 o 4. Il gioco è equo?
:::
