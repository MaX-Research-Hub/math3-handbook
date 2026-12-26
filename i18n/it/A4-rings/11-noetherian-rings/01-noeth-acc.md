---
title: La condizione della catena ascendente
source: content/A4-rings/11-noetherian-rings/01-noeth-acc.md
source_hash: "6e5e9d2e"
translator: agent
reviewed_by: ""
---

In questo capitolo gli anelli sono commutativi con $1$. Un modulo è un modulo su un anello di questo tipo, come nel Capitolo 8.

## Tre condizioni

Sia $M$ un $R$-modulo. Una *catena ascendente* di sottomoduli è una successione $N_1 \subseteq N_2 \subseteq N_3 \subseteq \cdots$ di sottomoduli di $M$. La catena *si ferma* quando esiste un $n$ tale che $N_m = N_n$ per ogni $m \geq n$. Per l'anello $R$ come modulo su se stesso, i sottomoduli sono gli ideali, quindi una catena ascendente di sottomoduli di $R$ è una catena ascendente di ideali.

::: definition def:noeth-acc (Condizione della catena ascendente)
Un $R$-modulo $M$ soddisfa la **condizione della catena ascendente** quando ogni catena ascendente di sottomoduli di $M$ si ferma. Un anello $R$ la soddisfa quando $R$ la soddisfa come $R$-modulo, cioè quando ogni catena ascendente di ideali di $R$ si ferma.
:::

::: lean def:noeth-acc
:::

Il Capitolo 4 ha dimostrato la condizione per i domini a ideali principali (@lem:ufd-ascending-principal). La dimostrazione prendeva l'unione della catena e usava il suo generatore. La stessa idea funziona ogni volta che ogni sottomodulo è finitamente generato, e vale anche il viceversa. Una terza forma della condizione parla di elementi massimali: un elemento $N$ di un insieme $\mathcal{S}$ di sottomoduli è *massimale* in $\mathcal{S}$ quando nessun elemento di $\mathcal{S}$ contiene strettamente $N$.

::: theorem thm:noeth-equivalent (Tre forme della condizione della catena)
Per un $R$-modulo $M$ le seguenti condizioni sono equivalenti.

1. $M$ soddisfa la condizione della catena ascendente.
2. Ogni insieme non vuoto di sottomoduli di $M$ ha un elemento massimale.
3. Ogni sottomodulo di $M$ è finitamente generato.
:::

::: proof
1 implica 2. Sia $\mathcal{S}$ un insieme non vuoto di sottomoduli senza elementi massimali. Scegliamo $N_1 \in \mathcal{S}$. Poiché $N_1$ non è massimale, un certo $N_2 \in \mathcal{S}$ contiene strettamente $N_1$. Poiché $N_2$ non è massimale, un certo $N_3 \in \mathcal{S}$ contiene strettamente $N_2$, e così via. Si ottiene una catena $N_1 \subsetneq N_2 \subsetneq N_3 \subsetneq \cdots$ che non si ferma mai.

2 implica 3. Sia $N$ un sottomodulo e sia $\mathcal{S}$ l'insieme dei sottomoduli finitamente generati di $N$. Contiene $0$, quindi non è vuoto. Sia $N_0$ un elemento massimale. Se $N_0 \neq N$, scegliamo $m \in N$ fuori da $N_0$. Allora $N_0 + Rm$ è finitamente generato, sta in $N$ e contiene strettamente $N_0$. Ciò contraddice la scelta di $N_0$. Quindi $N = N_0$ è finitamente generato.

3 implica 1. Sia $N_1 \subseteq N_2 \subseteq \cdots$ una catena e sia $N$ l'unione. È un sottomodulo: due elementi di $N$ appartengono a certi $N_k$ e $N_l$, quindi entrambi appartengono a $N_{\max(k, l)}$, e così pure la loro somma e i loro multipli. Per 3, $N$ è generato da un numero finito di elementi $m_1, \dots, m_r$. Ciascun $m_i$ appartiene a un certo $N_{k_i}$. Sia $n$ il più grande tra i $k_i$. Allora tutti gli $m_i$ appartengono a $N_n$, quindi $N \subseteq N_n \subseteq N_m \subseteq N$ per $m \geq n$, e la catena si ferma in $n$.
:::

::: lean thm:noeth-equivalent
:::

Il primo passo sceglie $N_2, N_3, \dots$ uno dopo l'altro, una successione infinita di scelte. Questo usa l'assioma della scelta dipendente di F3, che il libro dà per scontato. Il terzo passo è la dimostrazione del @lem:ufd-ascending-principal con $r$ generatori al posto di uno.

::: definition def:noeth-noetherian-module (Modulo noetheriano)
Un $R$-modulo è un **modulo noetheriano** quando soddisfa le tre condizioni del @thm:noeth-equivalent.
:::

::: lean def:noeth-noetherian-module
:::

::: definition def:noeth-noetherian-ring (Anello noetheriano)
Un anello $R$ è un **anello noetheriano** quando è un modulo noetheriano su se stesso. Equivalentemente, ogni catena ascendente di ideali di $R$ si ferma, oppure ogni insieme non vuoto di ideali ha un elemento massimale, oppure ogni ideale di $R$ è finitamente generato.
:::

::: lean def:noeth-noetherian-ring
:::

La terza forma è quella che verifichiamo più spesso. La seconda forma è quella che usiamo più spesso nelle dimostrazioni. Sostituisce un'induzione: per dimostrare che ogni ideale ha una proprietà, si prende un ideale che sia massimale tra quelli che non l'hanno e si giunge a una contraddizione. Questo ragionamento si chiama *induzione noetheriana*.

## Primi esempi

::: proposition prop:noeth-pid (I domini a ideali principali sono noetheriani)
Ogni campo e ogni dominio a ideali principali è un anello noetheriano. Lo sono anche $\mathbb{Z}$, $F[x]$ per un campo $F$, gli interi gaussiani $\mathbb{Z}[i]$ e gli anelli $\mathbb{Z}/n$.
:::

::: proof
In un dominio a ideali principali ogni ideale ha un generatore, quindi la forma 3 vale. Un campo ha solo gli ideali $0$ e $(1)$, ed è un dominio a ideali principali. $\mathbb{Z}$, $F[x]$ e $\mathbb{Z}[i]$ sono euclidei (Capitolo 4), quindi sono domini a ideali principali (@thm:ufd-euclidean-pid). L'anello $\mathbb{Z}/n$ ha solo un numero finito di ideali, quindi ogni catena si ferma.
:::

::: lean prop:noeth-pid
:::

L'anello $\mathbb{Z}/n$ non è un dominio d'integrità quando $n$ non è primo, ma è comunque noetheriano. Ogni anello finito è noetheriano, con lo stesso argomento.

::: example ex:noeth-infinitely-many (Infinite variabili)
Sia $R = \mathbb{Z}[x_1, x_2, x_3, \dots]$ l'anello dei polinomi in un numero numerabile di variabili. Ciascun elemento è un polinomio in un numero finito di esse. La catena
$$ (x_1) \subseteq (x_1, x_2) \subseteq (x_1, x_2, x_3) \subseteq \cdots $$
non si ferma mai. Infatti, l'omomorfismo $R \to R$ che manda $x_1, \dots, x_n$ in $0$ e fissa le altre variabili annulla $(x_1, \dots, x_n)$ e non annulla $x_{n+1}$. Quindi $x_{n+1} \notin (x_1, \dots, x_n)$ e ogni passo è proprio. L'anello $R$ non è noetheriano, e l'unione della catena, l'ideale $(x_1, x_2, \dots)$, non è finitamente generato. La @fig:noeth-chain mostra questa catena accanto a una catena di $\mathbb{Z}$ che si ferma.
:::

::: figure fig:noeth-chain {fig=a4-noeth-chain width=0.85}
Due catene ascendenti di ideali. A sinistra: in $\mathbb{Z}$, ogni passo aggiunge un generatore, $(12) \subseteq (12, 18) = (6) \subseteq (6, 15) = (3) \subseteq (3, 10) = (1)$, e la catena si ferma a $(1)$. A destra: in $\mathbb{Z}[x_1, x_2, \dots]$ ogni passo aggiunge una nuova variabile, e la catena non si ferma mai.
:::

::: pitfall pit:noeth-subring (Un sottoanello di un anello noetheriano)
Un sottoanello di un anello noetheriano non è necessariamente noetheriano. L'anello $\mathbb{Z}[x_1, x_2, \dots]$ dell'@ex:noeth-infinitely-many è un dominio d'integrità, quindi è contenuto nel suo campo delle frazioni (Capitolo 3). Un campo è noetheriano, e questo sottoanello non lo è. La sezione successiva mostra che i quozienti si comportano meglio dei sottoanelli.
:::

Anelli non noetheriani compaiono anche nell'analisi. Nell'anello delle funzioni continue $\mathbb{R} \to \mathbb{R}$, sia $I_n$ l'insieme delle funzioni che si annullano su $[n, \infty)$. Gli $I_n$ sono ideali, e $I_1 \subsetneq I_2 \subsetneq \cdots$, poiché una funzione che si annulla su $[n + 1, \infty)$ ma non in $n$ appartiene a $I_{n+1}$ e non a $I_n$. Quindi questo anello non è noetheriano.

::: check chk:noeth-acc
1. Trova una catena ascendente di ideali di $\mathbb{Z}$ con quattro passi propri che parte da $(90)$. Perché nessuna catena partente da $(90)$ può avere più di quattro passi propri?
2. Quali di questi anelli sono noetheriani: $\mathbb{Q}$, $\mathbb{Z}/12$, $\mathbb{Z}[x_1, x_2, \dots]$, $\mathbb{R}[x]$?
3. Nel @thm:noeth-equivalent, prendi $M = \mathbb{Z}$ e come $\mathcal{S}$ l'insieme degli ideali $(n)$ con $n \geq 2$. Trova gli elementi massimali di $\mathcal{S}$.
:::
