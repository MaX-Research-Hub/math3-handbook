---
title: "Funzioni iniziali e composizione"
source: content/F5-computability/03-primitive-recursion/01-prec-initial.md
source_hash: "7711cddf"
translator: agent
reviewed_by: ""
---

Un programma a registri è una lista di istruzioni, e il suo significato è un'esecuzione. C'è un altro modo di descrivere un algoritmo: dare alcune funzioni che sono calcolabili a colpo d'occhio, e alcune regole che costruiscono nuove funzioni a partire da quelle vecchie. Ogni regola trasforma un algoritmo per le funzioni vecchie in uno per quelle nuove. Una funzione appartiene alla classe quando una lista finita di applicazioni delle regole la produce. Una lista di questo tipo è anche un programma, ma è una definizione anziché una macchina. Non ha registri, non ha stati e non ha tempo.

In questo capitolo ogni funzione è totale, con argomenti e valori in $\mathbb{N}$, e ha almeno un argomento. Scriviamo $x$ per una tupla $(x_1, \dots, x_k)$ di argomenti, e $\max x$ per il massimo tra $x_1, \dots, x_k$.

::: definition def:prec-initial (Funzioni iniziali e composizione)
Le **funzioni iniziali** sono:

1. la funzione zero $\operatorname{zero} \colon \mathbb{N} \to \mathbb{N}$, con $\operatorname{zero}(x) = 0$;
2. il successore $\operatorname{succ} \colon \mathbb{N} \to \mathbb{N}$, con $\operatorname{succ}(x) = x + 1$;
3. per $1 \le i \le k$, la proiezione $\operatorname{proj}^k_i \colon \mathbb{N}^k \to \mathbb{N}$, con $\operatorname{proj}^k_i(x_1, \dots, x_k) = x_i$.

Siano $l, k \ge 1$, sia $g \colon \mathbb{N}^l \to \mathbb{N}$ e siano $f_1, \dots, f_l \colon \mathbb{N}^k \to \mathbb{N}$. La [[composition|composizione]] $g \circ (f_1, \dots, f_l)$ è la funzione $h \colon \mathbb{N}^k \to \mathbb{N}$ data da
$$ h(x) = g(f_1(x), \dots, f_l(x)). $$
:::

::: lean def:prec-initial
:::

Per $l = 1$ questa è la composizione $g \circ f_1$ di F1. Ogni funzione iniziale è calcolata da un programma a registri di poche righe, e la @prop:rgm-macro compone programmi. Quindi ogni funzione costruita dalle funzioni iniziali per composizione è calcolabile.

## Che cosa fa la composizione

Le proiezioni sembrano inerti, ma con la composizione spostano gli argomenti. Sia $g \colon \mathbb{N}^2 \to \mathbb{N}$. Allora
$$ g \circ (\operatorname{proj}^2_2, \operatorname{proj}^2_1)(x, y) = g(y, x), \quad g \circ (\operatorname{proj}^1_1, \operatorname{proj}^1_1)(x) = g(x, x), \quad g \circ (\operatorname{proj}^3_1, \operatorname{proj}^3_3)(x, y, z) = g(x, z). $$
Così possiamo scambiare gli argomenti, ripetere un argomento e aggiungere argomenti che la funzione ignora. D'ora in poi lo facciamo senza scrivere le proiezioni, e scriviamo per esempio $h(x, y, z) = g(x, z)$.

Le costanti derivano da zero e dal successore. La funzione costante $c$ di $k$ argomenti è
$$ \underbrace{\operatorname{succ} \circ \cdots \circ \operatorname{succ}}_{c} \circ \operatorname{zero} \circ \operatorname{proj}^k_1 . $$
La scriviamo anche come $c$.

La composizione da sola non va lontano. Ogni funzione costruita dalle funzioni iniziali per composizione è una costante $c$ oppure ha la forma $x_i + c$. La dimostrazione è per induzione sulla costruzione: le funzioni iniziali hanno queste forme, e inserire funzioni di questo tipo in una funzione di questo tipo dà ancora una funzione di questo tipo. L'addizione $x + y$ non ha nessuna delle due forme. La seconda regola, nella @sec:prec-recursion, è un ciclo.

## Termini

Una funzione della classe si può costruire in molti modi, e l'algoritmo è il modo, non la funzione. Quindi diamo un nome ai modi. Un *termine* è un albero finito: una foglia è $\operatorname{zero}$, $\operatorname{succ}$ o una proiezione $\operatorname{proj}^k_i$, e un nodo interno applica una regola ai suoi figli. Ogni termine ha un'arità, il numero di argomenti della funzione che denota, e un nodo è ben formato solo quando le arità dei suoi figli corrispondono alla regola. Per la composizione i figli $g, f_1, \dots, f_l$ devono avere le arità $l, k, \dots, k$.

Il pacchetto Go memorizza un termine come una struct con una specie e una lista di figli, costruito dalle funzioni `Zero`, `Succ`, `Proj`, `Comp`, `Rec` e `Rec0`. Il metodo `Arity` restituisce $-1$ quando un termine non è ben formato. I termini sono liste finite di simboli, quindi si possono numerare, come i programmi del Capitolo 1 nella @prop:rgm-numbering. La @sec:prec-diagonal usa la numerazione.

::: check chk:prec-initial
1. Scrivi la funzione $(x, y, z) \mapsto y$ e la costante $2$ di due argomenti come composizioni di funzioni iniziali.
2. Sia $h = \operatorname{succ} \circ (\operatorname{succ} \circ \operatorname{proj}^2_2)$. Quanto vale $h(5, 7)$?
3. Perché $(x, y) \mapsto x + y$ non si costruisce dalle funzioni iniziali solo per composizione?
:::
