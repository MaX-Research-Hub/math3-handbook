---
title: La proprietà distributiva
source: content/S11-expressions-and-equations/03-like-terms/03-distributive-law.md
source_hash: "c2d8e870"
translator: agent
reviewed_by: ""
---

Quanto fa $6 \cdot 47$? Puoi calcolarlo a mente. Scomponi $47$ in $40 + 7$. Allora $6 \cdot 40 = 240$ e $6 \cdot 7 = 42$, e $240 + 42 = 282$. La @fig:lik-mental mostra perché questo funziona: un rettangolo di $6$ per $47$ è diviso in due rettangoli.

::: figure fig:lik-mental {fig=s11-lik-mental width=0.6}
Un rettangolo di $6$ per $47$, diviso in un rettangolo di $6$ per $40$ e un rettangolo di $6$ per $7$. Le due aree $240$ e $42$ danno l'area totale, quindi $6 \cdot 47 = 282$.
:::

La figura usa l'area di un rettangolo: lunghezza per larghezza. Useremo queste figure in tutto il capitolo, quindi diamo loro un nome.

::: definition def:lik-area-model (Modello dell'area) {lean="none: a picture for a product, not a statement"}
Un **modello dell'area** di un prodotto è un rettangolo che ha per lati i fattori: la sua area è il prodotto. Quando un lato è una somma, una linea divide il rettangolo in parti, una parte per ogni termine della somma.
:::

## La proprietà

La divisione della @fig:lik-mental funziona per tutti i numeri positivi, non solo per $6$, $40$ e $7$. La scriviamo con le lettere.

::: proposition prop:lik-distributive (La proprietà distributiva)
Per tutti i numeri $a$, $b$ e $c$ vale $a(b + c) = ab + ac$.
:::

::: lean prop:lik-distributive
:::

Questa regola è la **proprietà distributiva**. Il fattore $a$ davanti alla parentesi si distribuisce su ogni termine dentro la parentesi. La @fig:lik-area-law la mostra come modello dell'area.

::: figure fig:lik-area-law {fig=s11-lik-area-law width=0.55}
Un rettangolo di altezza $a$ e larghezza $b + c$, diviso in due parti di aree $ab$ e $ac$. Qui $a = 2$, $b = 4$ e $c = 3$, quindi puoi contare i quadretti: $14 = 8 + 6$.
:::

::: proof
Dimostriamo la proprietà per numeri positivi $a$, $b$ e $c$. Disegna un rettangolo di altezza $a$ e larghezza $b + c$, come nella @fig:lik-area-law. La sua area è $a(b + c)$. Una linea lo divide in un rettangolo di $a$ per $b$ e un rettangolo di $a$ per $c$. Le loro aree sono $ab$ e $ac$. Le due parti coprono tutto il rettangolo senza sovrapporsi, quindi le loro aree danno l'area totale: $a(b + c) = ab + ac$.
:::

::: remark rem:lik-other-numbers (Altri numeri)
Un lato di un rettangolo non può essere negativo o zero, quindi la dimostrazione con le aree vale per i numeri positivi. La proprietà però è vera per tutti i numeri. Anzi, le regole dei segni, come $(-2) \cdot 3 = -6$, sono scelte proprio perché la proprietà resti vera. Per esempio, $(-2)(3 + 5) = (-2) \cdot 8 = -16$, e $(-2) \cdot 3 + (-2) \cdot 5 = -6 - 10 = -16$. Poiché $ba = ab$, la proprietà dà anche $(b + c)a = ba + ca$. Poiché $b - c = b + (-c)$, dà $a(b - c) = ab - ac$.
:::

## Sviluppare le parentesi

La proprietà distributiva trasforma un prodotto in una somma. Prendi $3(x + 2)$. Sono tre copie di $x + 2$, come nella @fig:lik-three-copies. Riduci i termini simili di $(x + 2) + (x + 2) + (x + 2)$: ci sono tre tessere $x$ e sei tessere unità. Quindi $3(x + 2) = 3x + 6$.

::: figure fig:lik-three-copies {fig=s11-lik-three-copies width=0.5}
Tre copie di $x + 2$, una in ogni anello. Insieme contengono tre tessere $x$ e sei tessere unità, quindi $3(x + 2) = 3x + 6$.
:::

La @fig:lik-area-bracket dà lo stesso risultato come modello dell'area. Il rettangolo ha altezza $3$ e larghezza $x + 2$. Le sue due parti hanno aree $3 \cdot x = 3x$ e $3 \cdot 2 = 6$.

::: figure fig:lik-area-bracket {fig=s11-lik-area-bracket width=0.5}
Il modello dell'area di $3(x + 2)$. Il rettangolo di altezza $3$ e larghezza $x + 2$ ha due parti, di aree $3x$ e $6$.
:::

::: definition def:lik-expand (Sviluppare) {lean="none: the name of a step of work, not a statement"}
**Sviluppare** un prodotto con una parentesi significa scriverlo come somma di termini usando la proprietà distributiva: moltiplichi il fattore davanti per ogni termine nella parentesi.
:::

::: example ex:lik-expand (Sviluppare una parentesi)
Sviluppa $4(2x - 5)$ e $-2(x + 3)$.

$$
\begin{aligned} 4(2x - 5) &= 4 \cdot 2x + 4 \cdot (-5) && \text{moltiplica ogni termine, con il suo segno} \\ &= 8x - 20 && \text{calcola i prodotti} \end{aligned}
$$

$$
\begin{aligned} -2(x + 3) &= (-2) \cdot x + (-2) \cdot 3 && \text{moltiplica ogni termine} \\ &= -2x - 6 && \text{usa le regole dei segni} \end{aligned}
$$

Verifica con $x = 1$: $4(2 - 5) = -12$ e $8 - 20 = -12$; $-2(1 + 3) = -8$ e $-2 - 6 = -8$.
:::

La proprietà riguarda un fattore che moltiplica una somma. In $3 \cdot (2x)$ la parentesi contiene un solo termine, che è un prodotto, quindi non c'è niente da distribuire. Moltiplichi una volta sola: $3 \cdot (2x) = 6x$. Se moltiplicassi entrambi i fattori per $3$, otterresti $(3 \cdot 2)(3x) = 18x$, che è sbagliato: per $x = 1$ il valore è $6$, non $18$.

::: pitfall pit:lik-first-term-only (3(x + 2) non è 3x + 2)
Il fattore moltiplica ogni termine nella parentesi, non solo il primo. Per $x = 1$, $3(x + 2) = 3 \cdot 3 = 9$, ma $3x + 2 = 5$. Il risultato giusto è $3x + 6$, che vale $9$ per $x = 1$. Disegna una freccia dal fattore a ogni termine nella parentesi.
:::

## Un segno meno davanti a una parentesi

L'espressione $-(x - 4)$ è l'opposto di $x - 4$. È $(-1)(x - 4)$, quindi la proprietà distributiva dà $(-1) \cdot x + (-1) \cdot (-4) = -x + 4$. Ogni termine nella parentesi cambia segno. Con le tessere, scambi ogni tessera con la sua opposta, come nella @fig:lik-minus-bracket.

::: figure fig:lik-minus-bracket {fig=s11-lik-minus-bracket width=0.7}
Le tessere di $x - 4$ e, sotto (b), l'opposto di ogni tessera. L'opposto di $x - 4$ è $-x + 4$: una tessera $-x$ e quattro tessere unità.
:::

::: example ex:lik-minus (Togliere una parentesi)
Semplifica $10 - (x - 4)$.

Passo 1. Scrivi il segno meno come fattore $-1$: $10 + (-1)(x - 4)$.

Passo 2. Sviluppa: $(-1)(x - 4) = -x + 4$.

Passo 3. Riduci i termini simili: $10 - x + 4 = 14 - x$.

Verifica con $x = 1$: $10 - (1 - 4) = 10 + 3 = 13$, e $14 - 1 = 13$.
:::

::: pitfall pit:lik-minus-bracket (-(x - 4) è -x + 4, non -x - 4)
Un segno meno davanti a una parentesi cambia il segno di ogni termine dentro, anche dell'ultimo. Per $x = 0$, $-(x - 4) = -(-4) = 4$, ma $-x - 4 = -4$. Il risultato giusto $-x + 4$ vale $4$ per $x = 0$.
:::

::: check chk:lik-expand
1. Sviluppa $5(x + 4)$.
2. Sviluppa $-3(2a - 1)$.
3. Togli la parentesi: $-(3 - m)$.
4. Calcola $8 \cdot 53$ a mente con la proprietà distributiva.
:::
