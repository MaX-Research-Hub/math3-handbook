---
title: Due tipi di assiomi di Peano
source: content/F2-logic/10-peano-arithmetic/01-pa-two-kinds.md
source_hash: "3ce1ade5"
translator: agent
reviewed_by: ""
---

F1 descrive i numeri naturali con un punto di partenza $z$ e una funzione successore $s$. Un sistema di Peano (@def:peano-system) è un insieme $P$ con $z \in P$ e $s \colon P \to P$ tale che $s$ è iniettiva, $z$ non è immagine di $s$ e vale l'assioma di induzione:

$$ \text{per ogni } A \subseteq P \text{: se } z \in A \text{ e } s(n) \in A \text{ per ogni } n \in A \text{, allora } A = P . $$

Due sistemi di Peano qualsiasi sono isomorfi (@exr:nq-peano-unique). L'isomorfismo si costruisce per ricorsione (@thm:recursion-theorem) e l'assioma di induzione mostra che è suriettivo. Quindi questi assiomi non lasciano nessuna libertà: ogni struttura che li soddisfa è una copia di $(\mathbb{N}, 0, n \mapsto n + 1)$.

## Induzione per gli insiemi definibili

L'assioma di induzione dice «per ogni sottoinsieme $A$ di $P$». Un enunciato del primo ordine su una struttura ha variabili per gli elementi, ma nessuna variabile per i sottoinsiemi. Quindi un linguaggio del primo ordine non può enunciare questo assioma. Il massimo che può fare è dare un enunciato per ogni formula. Sia $\varphi(x)$ una formula. L'enunciato

$$ \bigl( \varphi(0) \wedge \forall x \, (\varphi(x) \to \varphi(S(x))) \bigr) \to \forall x \, \varphi(x) $$

afferma che l'induzione vale per l'insieme definito da $\varphi$. Considerando tutte le formule insieme si ottiene l'induzione per ogni insieme definibile. Nella @sec:pa-axioms le formule possono anche avere parametri.

Questo è molto meno dell'induzione per tutti i sottoinsiemi. Sia $\mathfrak{M}$ una struttura infinita per un linguaggio numerabile. Le formule sono un'infinità numerabile e ogni formula con ogni scelta di parametri definisce un insieme. Quando l'universo è numerabile, anche l'insieme delle ennuple di parametri è numerabile, e i sottoinsiemi definibili di $M$ sono solo un'infinità numerabile. Ma $\mathcal{P}(M)$ è più che numerabile (@cor:card-power-nat-uncountable). Quindi gli assiomi del primo ordine enunciano l'induzione solo per un'infinità numerabile di sottoinsiemi, su un totale più che numerabile.

## Una struttura che li distingue

Il Capitolo 8 ha dato un modello $\mathfrak{M}$ di $\operatorname{Th}(\mathfrak{N})$ con un elemento $c$ maggiore di tutti i numerali (@prop:lsk-nonstandard-n). Ogni enunciato della forma qui sopra è vero in $\mathfrak{N}$, perché $\mathbb{N}$ soddisfa l'induzione per tutti i sottoinsiemi. Quindi è vero anche in $\mathfrak{M}$.

Sia ora $A$ l'insieme dei valori $\bar{n}^{\mathfrak{M}}$ dei numerali in $\mathfrak{M}$. Contiene $0^{\mathfrak{M}}$ e, con $\bar{n}^{\mathfrak{M}}$, contiene $S^{\mathfrak{M}}(\bar{n}^{\mathfrak{M}}) = \overline{n + 1}^{\mathfrak{M}}$. Ma $c \notin A$, quindi $A \neq M$. L'assioma di induzione di F1 non vale per $A$. Quindi $(M, 0^{\mathfrak{M}}, S^{\mathfrak{M}})$ non è un sistema di Peano, benché ogni enunciato di induzione del primo ordine valga in esso. Quindi nessuna formula definisce $A$ in $\mathfrak{M}$. La @fig:pa-two-peanos mostra le due situazioni, e la @sec:pa-overspill dimostra lo stesso fatto per ogni modello non standard dell'aritmetica di Peano.

::: figure fig:pa-two-peanos {fig=f2-pa-two-peanos width=0.95}
A sinistra: in un sistema di Peano, ogni insieme che contiene il punto di partenza ed è chiuso rispetto al successore è l'insieme intero. A destra: in un modello non standard $\mathfrak{M}$, l'insieme $A$ dei valori dei numerali contiene $0$ ed è chiuso rispetto a $S$, ma non contiene $c$ né gli elementi vicini a $c$. L'induzione del primo ordine non si applica ad $A$, perché nessuna formula lo definisce.
:::

I due tipi di assiomi servono a scopi diversi. Gli assiomi di F1 descrivono $\mathbb{N}$ esattamente, ma il loro linguaggio ha variabili per gli insiemi e non esiste un sistema di dimostrazione completo per quel linguaggio. Gli assiomi del primo ordine hanno il sistema di dimostrazione del Capitolo 6, che è completo grazie al Capitolo 7. Ma per la compattezza hanno modelli non isomorfi a $\mathbb{N}$. Questo capitolo studia gli assiomi del primo ordine e i loro modelli.

::: check chk:pa-two-kinds
1. Sia $\mathfrak{A} = (\mathbb{N} \cup \{\infty\}, 0, s)$ con $s(n) = n + 1$ e $s(\infty) = \infty$. Quali assiomi della @def:peano-system non valgono?
2. Sia $\varphi(x)$ la formula $x = 0 \vee \exists y \, (x = S(y))$. Scrivi l'enunciato di induzione per $\varphi$ e verifica che è vero in $\mathfrak{N}$.
3. Perché il ragionamento qui sopra mostra che l'insieme dei valori dei numerali non è definibile in $\mathfrak{M}$, nemmeno con parametri?
:::
