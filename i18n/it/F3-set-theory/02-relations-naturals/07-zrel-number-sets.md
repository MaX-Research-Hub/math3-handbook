---
title: I sistemi numerici come insiemi
source: content/F3-set-theory/02-relations-naturals/07-zrel-number-sets.md
source_hash: "c13d5626"
translator: agent
reviewed_by: ""
---

In F1, Capitolo 11, abbiamo costruito $\mathbb{Z}$ da $\mathbb{N}$ e $\mathbb{Q}$ da $\mathbb{Z}$, ogni volta come quoziente di un insieme di coppie, e abbiamo descritto $\mathbb{R}$ come insieme di tagli di $\mathbb{Q}$. Ogni passo usa solo prodotti, quozienti, insiemi delle parti e separazione. Le Sezioni 2.2 e 2.3 hanno mostrato che queste operazioni danno insiemi. Quindi con $\mathbb{N} = \omega$, ogni sistema numerico di F1 è un insieme di ZF. Questa sezione percorre i passi e indica l'assioma che ciascuno usa. La @fig:zrel-number-tower dà lo schema.

::: figure fig:zrel-number-tower {fig=f3-zrel-number-tower width=1.0}
I sistemi numerici, costruiti uno dopo l'altro. L'assioma dell'infinito dà $\omega$, che è $\mathbb{N}$. Un quoziente di $\omega \times \omega$ dà $\mathbb{Z}$, e un quoziente di $\mathbb{Z} \times \mathbb{Z}^{*}$ dà $\mathbb{Q}$, dove $\mathbb{Z}^{*}$ è $\mathbb{Z}$ senza $0$. La separazione da $\mathcal{P}(\mathbb{Q})$ dà l'insieme $\mathbb{R}$ dei tagli. Sotto ogni freccia c'è la relazione o l'assioma del passo.
:::

## Gli interi

Su $\omega \times \omega$ poniamo $(a, b) \sim (c, d)$ quando $a + d = b + c$. Questa è una relazione di equivalenza (F1, @def:int-pair), ed è un insieme: è ricavata da $(\omega \times \omega) \times (\omega \times \omega)$ per separazione. Gli interi sono le classi:
$$ \mathbb{Z} = (\omega \times \omega)/{\sim} , $$
un sottoinsieme di $\mathcal{P}(\omega \times \omega)$, come nella Sezione 2.2. La classe di $(a, b)$ rappresenta $a - b$. L'addizione, la moltiplicazione e l'ordine sono definiti sulle classi mediante le formule di F1, Sezione 11.3 (@sec:integer-pairs), e F1 ha dimostrato che sono ben definite. Ogni operazione è un insieme di coppie, ricavato da un prodotto di insiemi noti.

::: example ex:zrel-minus-three (L'intero -3 come insieme)
L'intero $-3$ è la classe $[(0, 3)] = \{(0, 3), (1, 4), (2, 5), \dots\}$, l'insieme delle coppie $(a, a + 3)$ con $a \in \omega$. È un insieme infinito di coppie di Kuratowski di naturali di von Neumann. Quindi $-3$ è un insieme di insiemi di insiemi di naturali.
:::

## I razionali

Sia $\mathbb{Z}^{*}$ l'insieme degli interi diversi da $0$. Su $\mathbb{Z} \times \mathbb{Z}^{*}$ poniamo $(a, b) \sim (c, d)$ quando $ad = bc$. F1 ha dimostrato che questa è una relazione di equivalenza (@def:rat-pair), e
$$ \mathbb{Q} = (\mathbb{Z} \times \mathbb{Z}^{*})/{\sim} $$
è un insieme con gli stessi passi di prima. Le operazioni del campo e l'ordine di F1, Sezione 11.4, sono di nuovo insiemi di coppie.

## I numeri reali, in sintesi

F1, Sezione 11.6 (@sec:reals-preview), ha descritto due modi per costruire $\mathbb{R}$ da $\mathbb{Q}$. Seguiamo la via dei tagli. Un *taglio* è un sottoinsieme $C$ di $\mathbb{Q}$ tale che:

1. $C \ne \emptyset$ e $C \ne \mathbb{Q}$;
2. se $q \in C$ e $r < q$, allora $r \in C$;
3. $C$ non ha massimo.

Il taglio $\{q \in \mathbb{Q} : q < 0 \text{ oppure } q^2 < 2\}$ rappresenta $\sqrt{2}$. Ogni condizione è una formula su $C$ con i parametri $\mathbb{Q}$ e il suo ordine, quindi la separazione dà
$$ \mathbb{R} = \{C \in \mathcal{P}(\mathbb{Q}) : C \text{ è un taglio}\} . $$
Questo è il passo che richiede l'assioma dell'insieme delle parti. È anche il passo in cui la grandezza salta. Gli insiemi $\omega$, $\mathbb{Z}$ e $\mathbb{Q}$ sono numerabili, ma $\mathbb{R}$ non lo è, per F1, Capitolo 10.

L'ordine su $\mathbb{R}$ è l'inclusione: $C \le D$ significa $C \subseteq D$. L'estremo superiore di un insieme non vuoto e limitato $\mathcal{S}$ di tagli è la sua unione $\bigcup \mathcal{S}$, che è un taglio. Quindi la completezza di $\mathbb{R}$ deriva dall'assioma dell'unione. La somma di due tagli è $C + D = \{q + r : q \in C, r \in D\}$, e il prodotto richiede un po' di attenzione con i segni. Non diamo le dimostrazioni che $\mathbb{R}$ è un campo ordinato completo. Sono dimostrazioni su insiemi di razionali, e non usano alcun assioma oltre quelli indicati qui.

## Copie, non sottoinsiemi

A scuola $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$. Negli insiemi di questa sezione le inclusioni non valgono.

::: pitfall
Il numero naturale $2$ è l'insieme $\{0, 1\}$, e l'intero $2$ è la classe $[(2, 0)]$, un insieme infinito di coppie. Questi insiemi sono diversi, quindi $\omega \not\subseteq \mathbb{Z}$. Ciò che vale è che l'applicazione $n \mapsto [(n, 0)]$ è un'iniezione da $\omega$ in $\mathbb{Z}$ che conserva addizione, moltiplicazione e ordine (F1, @prop:int-from-pairs). Quindi $\mathbb{Z}$ contiene una copia di $\omega$, e nello stesso modo $\mathbb{Q}$ contiene una copia di $\mathbb{Z}$ e $\mathbb{R}$ una copia di $\mathbb{Q}$. La matematica identifica ogni insieme con la sua copia, e questo non crea problemi, poiché i teoremi usano solo le operazioni e l'ordine.
:::

La stessa osservazione risponde a una domanda che nasce dalle costruzioni: è $3 \in \pi$? Con gli insiemi di questo capitolo, $\pi$ è un taglio, un insieme di classi di coppie di interi, e $3 = \{0, 1, 2\}$. Che valga $3 \in \pi$ dipende dalle scelte della coppia, del quoziente e del taglio, e nessun teorema di analisi ne dipende. Una domanda di questo genere ha una risposta in ZF, ma la risposta non ha significato al di fuori della codifica scelta.

I numeri naturali sono diversi. Due sistemi di Peano qualsiasi sono isomorfi, come dimostrò Dedekind [@dedekind1888], quindi ogni sistema di Peano è $\omega$ con altri nomi. Prendiamo i naturali di von Neumann come numeri naturali nel resto di questo libro, e scriviamo $\omega$ e $\mathbb{N}$ per lo stesso insieme.

::: check chk:zrel-number-sets
1. Scrivi l'intero $0$ come insieme di coppie di naturali, e nomina tre dei suoi elementi.
2. Quali assiomi usa il passo da $\mathbb{Q}$ a $\mathbb{R}$?
3. Dimostra che l'insieme $\{q \in \mathbb{Q} : q < 1\}$ è un taglio.
:::
