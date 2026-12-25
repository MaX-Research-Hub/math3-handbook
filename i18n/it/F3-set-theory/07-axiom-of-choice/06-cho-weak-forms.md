---
title: Le forme deboli e il prezzo della scelta
source: content/F3-set-theory/07-axiom-of-choice/06-cho-weak-forms.md
source_hash: "df487619"
translator: agent
reviewed_by: ""
---

Molte dimostrazioni in analisi compiono un'infinità numerabile di scelte, una per ogni numero naturale. Non hanno bisogno dell'assioma della scelta completo. Questa sezione introduce due assiomi più deboli, dice che cosa dimostra ciascuno ed espone i risultati sull'indipendenza della scelta.

::: definition def:cho-countable-choice (Scelta numerabile)
L'assioma della **scelta numerabile**, $\mathsf{CC}$, afferma che ogni insieme numerabile di insiemi non vuoti ammette una funzione di scelta.
:::

::: lean def:cho-countable-choice
:::

::: definition def:cho-dependent-choice (Scelta dipendente)
L'assioma della **scelta dipendente**, $\mathsf{DC}$, afferma: sia $R$ una relazione su un insieme non vuoto $A$ tale che per ogni $x \in A$ esista $y \in A$ con $x \mathrel{R} y$. Allora esiste una successione $(x_n)_{n \in \omega}$ in $A$ con $x_n \mathrel{R} x_{n+1}$ per ogni $n$.
:::

::: lean def:cho-dependent-choice
:::

Nella scelta dipendente ogni scelta può dipendere dalla precedente, come in un cammino lungo $R$. L'assioma della scelta implica $\mathsf{DC}$: si prenda una funzione di scelta $g$ per i sottoinsiemi non vuoti di $A$ e si definiscano $x_0 = g(A)$ e $x_{n+1} = g(\{y : x_n \mathrel{R} y\})$ per ricorsione su $\omega$. A sua volta $\mathsf{DC}$ implica $\mathsf{CC}$ (@exr:cho-dc-cc). La @fig:cho-weak-forms mostra i tre assiomi e un enunciato che ciascuno dimostra.

::: figure fig:cho-weak-forms {fig=f3-cho-weak-forms width=0.8}
L'assioma della scelta implica la scelta dipendente, e la scelta dipendente implica la scelta numerabile. Accanto a ciascun assioma c'è un enunciato che ne segue: l'assioma della scelta completo dà i buoni ordinamenti, il lemma di Zorn e le basi; la scelta dipendente dà il criterio di buona fondazione tramite successioni; la scelta numerabile dà le unioni numerabili.
:::

## Unioni numerabili

Il Capitolo 10 di F1 ha dimostrato che un'unione numerabile di insiemi numerabili è numerabile (@prop:card-countable-union). La dimostrazione sceglie un'enumerazione di ogni insieme, e quindi compie un'infinità numerabile di scelte.

::: proposition prop:cho-countable-union (Unioni numerabili con la scelta numerabile)
Supponi $\mathsf{CC}$. Sia $(A_n)_{n \in \omega}$ una famiglia di insiemi numerabili. Allora $\bigcup_n A_n$ è numerabile.
:::

::: proof
Possiamo togliere gli insiemi vuoti. Per ogni $n$, l'insieme $E_n$ delle suriezioni da $\omega$ su $A_n$ è non vuoto, poiché $A_n$ è numerabile e non vuoto. Per $\mathsf{CC}$ esiste una funzione di scelta, che dà una suriezione $f_n \in E_n$ per ogni $n$. L'applicazione $(n, k) \mapsto f_n(k)$ è una suriezione da $\omega \times \omega$ sull'unione. Composta con l'inversa dell'accoppiamento di Cantor (@alg:crd-cantor-pairing), dà una suriezione $s$ da $\omega$ sull'unione. Allora $x \mapsto \min s^{-1}[\{x\}]$ è un'iniezione dell'unione in $\omega$, senza ulteriori scelte.
:::

::: lean prop:cho-countable-union
:::

La @fig:cho-countable-union mostra la griglia della dimostrazione. Le infinite enumerazioni $f_n$ sono la scelta numerabile. Senza di esse, ZF non può completare la dimostrazione: il Capitolo 6 ha osservato che ZF non dimostra questa proposizione, se ZF è coerente [@jech2003].

::: figure fig:cho-countable-union {fig=f3-cho-countable-union width=0.6}
La dimostrazione della @prop:cho-countable-union. La riga $n$ elenca $A_n$ nell'enumerazione $f_n$ fornita dalla scelta numerabile. Il percorso elenca l'unione diagonale per diagonale, nell'ordine dell'accoppiamento di Cantor.
:::

## Successioni decrescenti

Il Capitolo 4 ha dimostrato che una relazione ben fondata non ammette successioni infinite decrescenti, e ha affermato che il viceversa richiede un principio di scelta (@def:tfr-well-founded, @exr:tfr-descending). Quel principio è la scelta dipendente.

::: proposition prop:cho-descending (Relazioni ben fondate e successioni decrescenti)
Supponi $\mathsf{DC}$. Una relazione $R$ su un insieme $A$ è ben fondata se e solo se non esiste una successione $(x_n)$ in $A$ con $x_{n+1} \mathrel{R} x_n$ per ogni $n$.
:::

::: proof
Se $R$ è ben fondata, l'insieme dei termini di una successione così non avrebbe un elemento minimale, quindi la successione non esiste. Viceversa, supponiamo che $R$ non sia ben fondata. Allora qualche sottoinsieme non vuoto $S \subseteq A$ non ha un elemento minimale: per ogni $x \in S$ esiste $y \in S$ con $y \mathrel{R} x$. Applichiamo $\mathsf{DC}$ a $S$ e alla relazione $x \mathrel{R'} y$ se e solo se $y \mathrel{R} x$. Fornisce una successione con $x_{n+1} \mathrel{R} x_n$ per ogni $n$.
:::

::: lean prop:cho-descending
:::

## L'indipendenza della scelta

L'assioma della scelta è un teorema di ZF, oppure lo è la sua negazione? Nessuna delle due, se ZF è coerente. Gödel dimostrò nel 1938 che ZF non confuta la scelta: se ZF è coerente, allora anche ZFC lo è [@godel1938]. Cohen inventò il forcing nel 1963 e lo usò per dimostrare che ZF non dimostra nemmeno la scelta, se ZF è coerente [@cohen1963]. F9 racconta la storia del forcing.

La scelta ha conseguenze che sembrano strane. Con la scelta, Banach e Tarski dimostrarono nel 1924 che una palla piena nello spazio si può dividere in un numero finito di pezzi che, ricomposti con moti rigidi, danno due palle della stessa grandezza [@banachtarski1924]. I pezzi non sono insiemi misurabili, quindi non hanno volume, e il risultato non contraddice la misura del volume. Molti teoremi di algebra e analisi usano la scelta. Il libro di Moore racconta la storia del dibattito [@moore1982].

::: check chk:cho-weak-forms
1. Quale forma di scelta richiede ciascuna costruzione? La prima: la scelta di un punto da ciascuno di $n$ insiemi non vuoti. La seconda: una successione $x_n \in A_n$ per insiemi non vuoti $A_n$. La terza: una successione $x_0 > x_1 > \dots$ in un insieme senza elemento minimo.
2. Sia $A_n = \{2n, 2n + 1\}$. La dimostrazione che $\bigcup A_n$ è numerabile richiede $\mathsf{CC}$?
3. Sia $A_n$ l'insieme delle due radici quadrate di $n + 2$ in $\mathbb{R}$. Fornisci una funzione di scelta per la famiglia $(A_n)$ senza usare alcun assioma.
:::
