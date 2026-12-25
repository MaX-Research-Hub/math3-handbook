---
title: Due costruzioni dei numeri reali
source: content/N1-calculus/01-real-numbers/08-constructions-of-r.md
source_hash: "649e3e94"
translator: agent
reviewed_by: ""
---

La @def:reals-real-numbers prende per buona l'esistenza di un campo ordinato completo. Questa sezione mostra che tale ipotesi non è necessaria: un campo ordinato completo si può costruire a partire da $\mathbb{Q}$, ed è unico. Diamo in sintesi le due costruzioni classiche. Ciascuna richiede qualche pagina per essere verificata completamente, e gli esercizi ti guidano attraverso una di esse. Nulla di quanto segue nel volume dipende da questa sezione.

## Tagli di Dedekind

Richard Dedekind trovò la sua costruzione nel 1858, mentre insegnava analisi a Zurigo e non riusciva a giustificare ai suoi studenti la completezza della retta. La pubblicò nel 1872 [@dedekind1872]. L'idea: un numero reale è determinato quando si sa quali razionali stanno sotto di esso. Quindi definisci un numero reale come quell'insieme di razionali.

::: definition def:reals-dedekind-cut (Taglio di Dedekind)
Un **taglio di Dedekind** è un sottoinsieme $\alpha$ di $\mathbb{Q}$ tale che:

1. $\alpha$ non è vuoto e $\alpha \neq \mathbb{Q}$;
2. se $p \in \alpha$ e $q < p$ è razionale, allora $q \in \alpha$;
3. $\alpha$ non ha elemento massimo.
:::

Un taglio è una semiretta di razionali che scende verso $-\infty$, aperto in alto. Ogni razionale $r$ dà il taglio $r^* = \{ q \in \mathbb{Q} : q < r \}$. L'insieme
$$ \sqrt{2}^{\,*} = \{ q \in \mathbb{Q} : q \le 0 \text{ oppure } q^2 < 2 \} $$
è anch'esso un taglio, per la @prop:reals-rationals-gap, e non è della forma $r^*$ per nessun $r$: i razionali al di sopra di esso non hanno elemento minimo. La @fig:reals-dedekind-cut disegna entrambi i tipi.

::: figure fig:reals-dedekind-cut {fig=n1-dedekind-cut width=1}
Due tagli di Dedekind. (a) Il taglio $r^*$ del razionale $r = 3/2$: i razionali minori di $3/2$, e al di sopra di essi il resto, con $3/2$ come elemento minimo del resto. (b) Il taglio di $\sqrt{2}$: i razionali $q \le 0$ oppure con $q^2 < 2$. Qui nessuna delle due parti ha un estremo in $\mathbb{Q}$; il taglio stesso riempie il buco.
:::

Sia $\mathbb{R}$ l'insieme di tutti i tagli. L'ordine è l'inclusione: $\alpha < \beta$ quando $\alpha$ è un sottoinsieme proprio di $\beta$. La completezza è ora quasi immediata. Sia $A$ un insieme non vuoto di tagli limitato superiormente da un taglio $\beta$. Allora l'unione $\gamma$ di tutti i tagli in $A$ è un taglio, contiene ogni $\alpha \in A$ ed è contenuto in ogni maggiorante. Quindi $\gamma = \sup A$. La somma è $\alpha + \beta = \{ p + q : p \in \alpha, q \in \beta \}$. Il prodotto richiede attenzione con i segni. Per tagli positivi è l'insieme dei prodotti $pq$ con $p \in \alpha$, $q \in \beta$ e $p, q > 0$, insieme a tutti i razionali $\le 0$. Il lavoro consiste nel verificare gli undici assiomi della @def:reals-ordered-field, soprattutto l'esistenza degli opposti e degli inversi. Rudin riporta ogni passo [@rudin1976, Capitolo 1, appendice], e l'@exr:reals-dedekind lo segue.

## Successioni di Cauchy

Georg Cantor e Charles Méray, nel 1872 e nel 1869, scelsero l'altro punto di vista naturale: un numero reale è ciò verso cui converge una successione di razionali. Una successione come $1, 1.4, 1.41, 1.414, \dots$ ha termini che si avvicinano tra loro, anche se non esiste un limite razionale. Il Capitolo 3 chiama tali successioni successioni di Cauchy. Un numero reale viene allora definito come una classe di successioni di Cauchy di numeri razionali, dove due successioni appartengono alla stessa classe quando la loro differenza tende a 0. Le operazioni si eseguono termine per termine e la completezza diventa il teorema secondo cui ogni successione di Cauchy di questi nuovi numeri ha un limite.

Questa costruzione richiede più lavoro di quella di Dedekind, ma si estende ad altri contesti, come i numeri $p$-adici della teoria dei numeri e il completamento di uno spazio metrico nei volumi successivi. La libreria Lean Mathlib, usata dalla parte formale di questo libro, costruisce i numeri reali in questo modo.

## Un solo campo, a meno di cambiare i nomi

Le due costruzioni danno oggetti diversi: un taglio è un insieme di razionali, una classe di successioni è un insieme di successioni. Ma in tutto ciò che conta danno lo stesso campo ordinato.

::: proposition prop:reals-unique-field (Unicità del campo ordinato completo)
Siano $F$ e $G$ campi ordinati completi. Esiste esattamente una bigezione $\phi : F \to G$ tale che $\phi(x + y) = \phi(x) + \phi(y)$, $\phi(xy) = \phi(x)\phi(y)$, e $x < y$ implica $\phi(x) < \phi(y)$.
:::

::: proof
Diamo lo schema; l'@exr:reals-unique-outline ne completa alcune parti. Ogni campo ordinato contiene una copia di $\mathbb{Q}$ (@ex:reals-no-order). Un'applicazione $\phi$ come nell'enunciato deve mandare $1$ in $1$, quindi manda $1 + 1$ in $1 + 1$. Alla fine manda ogni razionale $p/q$ di $F$ nel razionale $p/q$ di $G$. Entrambi i campi sono archimedei, per la dimostrazione del @thm:reals-archimedean, quindi per ogni $x \in F$ l'insieme $\{ q \in \mathbb{Q} : q < x \}$ ha $x$ come estremo superiore in $F$, per il @thm:reals-rationals-dense. Un'applicazione $\phi$ che preserva l'ordine deve mandare $x$ nell'estremo superiore in $G$ degli stessi razionali. Quindi $\phi$ è unica. Per l'esistenza, definiamo $\phi(x)$ in questo modo e verifichiamo che è una bigezione che rispetta somma, prodotto e ordine.
:::

::: lean prop:reals-unique-field
:::

Non importa quindi quale costruzione si scelga, né se se ne scelga una. Due campi ordinati completi qualsiasi sono copie l'uno dell'altro, e tutti i loro teoremi coincidono. È per questo che il resto del volume lavora a partire dagli assiomi.

::: check chk:constructions-of-r
1. L'insieme $\{ q \in \mathbb{Q} : q \le 1 \}$ è un taglio di Dedekind? Se no, quale condizione non vale?
2. Quale taglio è la somma $r^* + s^*$ di due tagli razionali?
3. Nella dimostrazione della @prop:reals-unique-field, dove entra la densità dei razionali?
:::
