---
title: Spazi vettoriali su un campo
source: content/A2-advanced-linear-algebra/01-vector-spaces/index.md
source_hash: "40081f4d"
translator: agent
reviewed_by: ""
---

Il piano sul campo $\mathbb{F}_3$ ha nove punti. Ogni coordinata è 0, 1 oppure 2, e l'aritmetica è quella dei resti della divisione per 3. Una retta per l'origine è l'insieme dei multipli $t(a, b)$ di un vettore non nullo, quindi ha tre punti. La @fig:fld-opening mostra le quattro rette di questo piano che passano per l'origine. Sembrano spezzate, perché una retta esce dal quadrato da un lato e rientra dal lato opposto. Ciononostante ciascuna di esse è un sottospazio nel senso di A1: contiene $0$ ed è chiusa rispetto alle somme e ai multipli.

::: figure fig:fld-opening {fig=a2-fld-opening width=0.95}
Il piano su $\mathbb{F}_3$. (a) I nove punti e le quattro rette per l'origine, i multipli di $(1, 0)$, $(0, 1)$, $(1, 1)$ e $(1, 2)$. La retta di $(1, 2)$ è disegnata in due pezzi, poiché esce dal quadrato e rientra. (b) La retta reale $y = 2x$ passa per $(0, 0)$, $(1, 2)$ e $(2, 4)$; modulo 3 il punto $(2, 4)$ diventa $(2, 1)$, il terzo punto della retta di $(1, 2)$ su $\mathbb{F}_3$.
:::

In A1 i campi diversi da $\mathbb{R}$ sono stati usati solo nella Sezione 4.7, per un codice su $\mathbb{F}_2$. Questo volume lavora su un campo qualsiasi fin dall'inizio, e gran parte di A1 resta valida senza modifiche. Due cose sono nuove. Un campo finito dà spazi finiti, così possiamo contare vettori, rette e sottospazi. Inoltre uno spazio può non avere una base finita, come avviene per i polinomi e per le successioni. Allora una base richiede famiglie infinite, e la sua esistenza richiede un assioma della teoria degli insiemi, il lemma di Zorn.

Il capitolo costruisce dapprima i campi finiti $\mathbb{F}_p$ e la caratteristica di un campo. Estende poi le nozioni di indipendenza e di base a famiglie indicizzate da un insieme qualsiasi, dimostra con il lemma di Zorn che ogni spazio ha una base e mostra che due basi qualsiasi hanno la stessa cardinalità. Le ultime due sezioni raccolgono le applicazioni lineari da $V$ in $W$ in un unico spazio e lasciano variare il campo. Quindi $\mathbb{C}^n$ è uno spazio su $\mathbb{R}$ di dimensione $2n$, e un campo finito ha un numero di elementi pari a una potenza di un primo.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare in $\mathbb{F}_p$, trovare inversi con l'algoritmo euclideo esteso e dimostrare che $\mathbb{Z}/n\mathbb{Z}$ è un campo esattamente quando $n$ è primo;
- trovare la caratteristica e il campo primo di un campo;
- risolvere sistemi lineari e trovare ranghi su $\mathbb{F}_p$ e su $\mathbb{Q}$, e spiegare perché il rango di una matrice a interi può dipendere dal campo;
- lavorare con famiglie di vettori indicizzate da un insieme infinito e con combinazioni a supporto finito;
- enunciare il lemma di Zorn e usarlo per dimostrare che ogni spazio vettoriale ha una base;
- dimostrare che due basi di uno spazio hanno la stessa cardinalità e mostrare che $\mathbb{R}$ ha dimensione non numerabile su $\mathbb{Q}$;
- contare i sottospazi di dimensione $k$ in $\mathbb{F}_q^n$;
- dare a $\operatorname{Hom}(V, W)$ una struttura di spazio vettoriale e trovarne la dimensione;
- cambiare il campo degli scalari e usare la legge della torre per contare gli elementi di un campo finito.

## Prerequisiti

Da A1 ti servono [[vector-space|spazi vettoriali]] e [[subspace|sottospazi]] (Capitolo 4), la definizione di [[field|campo]] e il campo $\mathbb{F}_2$ (Sezione 4.7), [[linear-independence|indipendenza]], [[basis|basi]] e [[dimension|dimensione]] (Capitolo 5), e [[linear-map|applicazioni lineari]] con le loro [[matrix-of-map|matrici]] (Capitolo 6). Dal volume F1 ti servono [[congruence>|congruenze]] e [[bezout-identity>|identità di Bézout]] (Capitoli 8 e 9), [[indexed-family>|famiglie indicizzate]], [[partial-order>|ordini parziali]] e [[maximal-element>|elementi massimali]] (Capitolo 6), e [[countable-set>|insiemi numerabili]] e [[cardinality>|cardinalità]] (Capitolo 10).
