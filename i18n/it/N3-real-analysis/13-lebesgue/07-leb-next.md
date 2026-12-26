---
title: Che cosa viene dopo
source: content/N3-real-analysis/13-lebesgue/07-leb-next.md
source_hash: "b7bd7370"
translator: agent
reviewed_by: ""
---

L'integrale della @sec:leb-riesz-integral generalizza l'integrale di Riemann. La sua importanza sta nei teoremi di convergenza, che questa sezione enuncia senza dimostrazione. Le dimostrazioni usano ancora i due lemmi del @thm:leb-monotone-lemmas, ora per funzioni superiori al posto delle funzioni a gradini. Si trovano in N6, che costruisce lo stesso integrale a partire da una misura.

## Limite sotto il segno di integrale

::: theorem thm:leb-monotone-convergence (Convergenza monotona)
Siano $f_n$ funzioni integrabili secondo Lebesgue su $[a, b]$, con $f_1 \le f_2 \le \dots$ quasi ovunque e con integrali limitati. Allora $(f_n(x))$ converge per quasi ogni $x$ a una funzione $f$ integrabile secondo Lebesgue, e
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b f_n . $$
:::

::: theorem thm:leb-dominated-convergence (Convergenza dominata)
Siano $f_n$ funzioni integrabili secondo Lebesgue su $[a, b]$ tali che $f_n \to f$ quasi ovunque. Supponiamo che esista una funzione $g$ integrabile secondo Lebesgue con $|f_n| \le g$ quasi ovunque per ogni $n$. Allora $f$ è integrabile secondo Lebesgue, e
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b f_n . $$
:::

::: lean thm:leb-dominated-convergence
:::

Per l'integrale di Riemann, il Capitolo 7 ha scambiato il limite e l'integrale nel caso della convergenza uniforme (@prop:nsp-integral-limit). L'integrale di Lebesgue richiede solo la convergenza quasi ovunque e una maggiorante. Per esempio, le $\mathbf 1_{S_k}$ decrescono verso $\mathbf 1_S$, sono tutte limitate da $1$, e gli integrali $\frac12 + 2^{-k-1}$ tendono a $\frac12 = \int_0^1 \mathbf 1_S$. La maggiorante $g$ non si può eliminare: le funzioni $f_n = n \mathbf 1_{(0, 1/n)}$ tendono a $0$ in ogni punto di $[0, 1]$, ma $\int_0^1 f_n = 1$ per ogni $n$.

## Completezza

Per le funzioni integrabili secondo Lebesgue, $d_1(f, g) = \int_a^b |f - g|$ è definita, e come nella @sec:leb-almost-everywhere è una metrica sulle classi di funzioni uguali quasi ovunque. Lo spazio di queste classi si scrive $L^1[a, b]$.

::: theorem thm:leb-l1-complete (Lo spazio $L^1$ è completo)
Lo spazio $L^1[a, b]$ con la metrica $d_1$ è completo, e le classi delle funzioni a gradini vi sono dense. Quindi $L^1[a, b]$ è un completamento delle funzioni a gradini rispetto alla distanza $d_1$.
:::

::: lean thm:leb-l1-complete
:::

Questo risponde alla @prop:leb-l1-not-complete. La successione di Cauchy $(\mathbf 1_{S_k})$ ha limite $\mathbf 1_S$ in $L^1[0, 1]$. Per il @thm:cmpl-completion-exists, due completamenti di uno spazio metrico sono isometrici. Quindi le funzioni integrabili secondo Lebesgue, a meno di uguaglianza quasi ovunque, sono il completamento astratto delle funzioni a gradini, con l'integrale esteso per continuità. Le funzioni integrabili secondo Riemann formano uno spazio intermedio, che non è completo. L'@exr:leb-l1-complete abbozza una dimostrazione del @thm:leb-l1-complete con il @thm:leb-monotone-convergence.

## Misura

Per un insieme $A \subseteq [a, b]$ la cui funzione indicatrice è integrabile secondo Lebesgue, il numero
$$ \lambda(A) = \int_a^b \mathbf 1_A $$
è la misura di Lebesgue di $A$. Un intervallo riceve la sua lunghezza, un insieme di misura nulla riceve $0$, e l'insieme di Cantor grasso riceve $\frac12$. La misura è numerabilmente additiva: se $A_1, A_2, \dots$ sono disgiunti, allora $\lambda(\bigcup_n A_n) = \sum_n \lambda(A_n)$, per il @thm:leb-monotone-convergence applicato alle somme parziali delle indicatrici.

Con la misura, l'integrale si può calcolare affettando l'immagine invece del dominio. Lebesgue descrisse così il suo integrale. Scegliamo livelli $y_0 < y_1 < \dots < y_m$ che coprono i valori di $f$, e formiamo la somma
$$ \sum_{i = 1}^{m} y_{i-1} \, \lambda \big( \{ x : y_{i-1} \le f(x) < y_i \} \big) . $$
Per una funzione limitata $f$ i cui insiemi di livello hanno una misura, queste somme tendono a $\int_a^b f$ al diminuire del più grande scarto $y_i - y_{i-1}$ verso $0$. La @fig:leb-slicing confronta i due modi di affettare. N6 parte dalla misura. Definisce insiemi e funzioni misurabili, e integra rispetto a misure diverse dalla lunghezza, come le misure di Lebesgue-Stieltjes degli integratori del Capitolo 12. Il calcolo delle probabilità con le densità, in P1, usa lo stesso integrale.

::: figure fig:leb-slicing {fig=n3-leb-slicing width=0.9}
(a) L'integrale di Riemann taglia il dominio in pezzi e usa un valore di $f$ su ogni pezzo. (b) L'integrale di Lebesgue taglia l'immagine nei livelli $y_i$ e misura l'insieme dei punti in cui $y_{i-1} \le f < y_i$. Le barre sopra questo insieme hanno altezza $y_{i-1}$. Tra i due livelli più alti l'insieme è unione di due intervalli, indicati sull'asse.
:::

La @fig:leb-integrable-classes colloca gli esempi del capitolo nelle classi di funzioni incontrate finora.

::: figure fig:leb-integrable-classes {fig=n3-leb-integrable-classes width=0.75}
Le classi di funzioni su $[0, 1]$: le funzioni continue, dentro le funzioni integrabili secondo Riemann, dentro le funzioni integrabili secondo Lebesgue. La funzione di Thomae e le funzioni a gradini sono integrabili secondo Riemann e non continue. L'indicatrice dell'insieme di Cantor grasso, la funzione di Dirichlet e $x^{-1/2}$ sono integrabili secondo Lebesgue e non integrabili secondo Riemann. La funzione $1/x$, con valore $0$ in $0$, non è integrabile secondo Lebesgue.
:::

::: check chk:leb-next
1. Usa il @thm:leb-dominated-convergence per trovare $\lim_{n \to \infty} \int_0^1 x^n \, dx$ senza calcolare l'integrale.
2. Perché la successione $f_n = n \mathbf 1_{(0, 1/n)}$ non ammette una funzione integrabile $g$ con $|f_n| \le g$ per ogni $n$?
3. Quanto vale $\lambda$ dell'insieme degli irrazionali in $[0, 1]$?
:::
