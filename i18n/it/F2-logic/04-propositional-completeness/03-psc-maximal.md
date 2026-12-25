---
title: Insiemi coerenti massimali
source: content/F2-logic/04-propositional-completeness/03-psc-maximal.md
source_hash: "91272d2f"
translator: agent
reviewed_by: ""
---

Un'assegnazione decide ogni formula. In questa sezione troviamo insiemi di formule che fanno lo stesso: sono coerenti e contengono $\varphi$ oppure $\neg \varphi$ per ogni $\varphi$. Un insieme così si comporta come l'insieme delle formule vere rispetto a una data assegnazione, e il lemma di Lindenbaum afferma che ogni insieme coerente è contenuto in uno di questi.

## Insiemi coerenti massimali

::: definition def:psc-maximal-consistent (Insieme coerente massimale)
Un insieme $\Gamma$ di formule è un **insieme coerente massimale** se $\Gamma$ è coerente e, per ogni formula $\varphi \notin \Gamma$, l'insieme $\Gamma \cup \{\varphi\}$ è incoerente.
:::

::: lean def:psc-maximal-consistent
:::

Quindi nessuna formula può essere aggiunta a $\Gamma$ senza perdere la coerenza. Un esempio viene da un'assegnazione. Sia $v$ un'assegnazione e sia $\Gamma_v$ l'insieme delle formule $\varphi$ tali che $\overline{v}(\varphi) = 1$. Allora $\Gamma_v$ è coerente per il @cor:psc-satisfiable-consistent, poiché $v$ lo soddisfa. Se $\varphi \notin \Gamma_v$, allora $\overline{v}(\neg \varphi) = 1$, quindi $\neg \varphi \in \Gamma_v$, e $\Gamma_v \cup \{\varphi\}$ contiene $\varphi$ e $\neg \varphi$, che derivano $\bot$. Quindi $\Gamma_v$ è coerente massimale. Il lemma di verità della @sec:psc-completeness mostra che ogni insieme coerente massimale ha questa forma (@exr:psc-maximal-is-assignment).

::: proposition prop:psc-maximal-properties (Proprietà degli insiemi coerenti massimali)
Sia $\Gamma$ un insieme coerente massimale. Per tutte le formule $\varphi$ e $\psi$:

1. se $\Gamma \vdash \varphi$, allora $\varphi \in \Gamma$;
2. $\bot \notin \Gamma$;
3. esattamente una tra $\varphi$ e $\neg \varphi$ appartiene a $\Gamma$;
4. $\varphi \wedge \psi \in \Gamma$ se e solo se $\varphi \in \Gamma$ e $\psi \in \Gamma$;
5. $\varphi \vee \psi \in \Gamma$ se e solo se $\varphi \in \Gamma$ oppure $\psi \in \Gamma$;
6. $\varphi \to \psi \in \Gamma$ se e solo se $\varphi \notin \Gamma$ oppure $\psi \in \Gamma$.
:::

::: proof
1. Supponiamo che $\Gamma \vdash \varphi$ e $\varphi \notin \Gamma$. Allora $\Gamma \cup \{\varphi\} \vdash \bot$ per la massimalità, e il taglio (@prop:pnd-cut) dà $\Gamma \vdash \bot$, contro la coerenza.
2. Se $\bot \in \Gamma$, allora $\Gamma \vdash \bot$.
3. Non entrambe: $\varphi$ e $\neg \varphi$ derivano $\bot$ per ${\to}\mathrm{E}$. Almeno una: se $\varphi \notin \Gamma$, allora $\Gamma \cup \{\varphi\}$ è incoerente, quindi $\Gamma \vdash \neg \varphi$ per il punto 3 della @prop:psc-consistent-iff, e $\neg \varphi \in \Gamma$ per il punto 1.
4. Se $\varphi \wedge \psi \in \Gamma$, allora ${\wedge}\mathrm{E}$ dà $\Gamma \vdash \varphi$ e $\Gamma \vdash \psi$, e il punto 1 le pone entrambe in $\Gamma$. Viceversa, ${\wedge}\mathrm{I}$ dà $\Gamma \vdash \varphi \wedge \psi$.
5. Se $\varphi \in \Gamma$ oppure $\psi \in \Gamma$, allora ${\vee}\mathrm{I}$ dà $\Gamma \vdash \varphi \vee \psi$. Viceversa, sia $\varphi \vee \psi \in \Gamma$ e supponiamo che $\varphi \notin \Gamma$ e $\psi \notin \Gamma$. Per il punto 3, $\neg \varphi \in \Gamma$ e $\neg \psi \in \Gamma$. Applichiamo ${\vee}\mathrm{E}$ a $\varphi \vee \psi$: nel caso $[\varphi]^1$, ${\to}\mathrm{E}$ con $\neg \varphi$ dà $\bot$, e nel caso $[\psi]^2$, ${\to}\mathrm{E}$ con $\neg \psi$ dà $\bot$. Quindi $\Gamma \vdash \bot$, il che è falso.
6. Se $\psi \in \Gamma$, allora ${\to}\mathrm{I}$ senza foglie scaricate dà $\Gamma \vdash \varphi \to \psi$. Se $\varphi \notin \Gamma$, allora $\neg \varphi \in \Gamma$ per il punto 3. Da $[\varphi]^1$ e $\neg \varphi$, ${\to}\mathrm{E}$ dà $\bot$, ${\bot}\mathrm{E}$ dà $\psi$, e ${\to}\mathrm{I}^1$ dà $\varphi \to \psi$. Viceversa, se $\varphi \to \psi \in \Gamma$ e $\varphi \in \Gamma$, allora ${\to}\mathrm{E}$ dà $\Gamma \vdash \psi$, quindi $\psi \in \Gamma$.
:::

::: lean prop:psc-maximal-properties
:::

Confronta le parti da 3 a 6 con le tavole di verità. Leggi "$\varphi \in \Gamma$« come »$\varphi$ è vera". Allora il punto 3 è la tavola di $\neg$, il punto 4 è la tavola di $\wedge$, il punto 5 è la tavola di $\vee$ e il punto 6 è la tavola di $\to$. Il punto 5 è quello che non vale per gli insiemi coerenti in generale: $\{p \vee q\}$ contiene una disgiunzione e nessuna delle sue parti.

## Lemma di Lindenbaum

Ora ingrandiamo un insieme coerente fino a un insieme coerente massimale. L'idea è di esaminare tutte le formule una per una e di aggiungere ogni formula quando mantiene l'insieme coerente. Per questo serve che le formule siano in una lista.

::: lemma lem:psc-formulas-countable (Le formule sono numerabili)
L'insieme di tutte le formule è infinito numerabile. Esiste quindi una lista $\varphi_0, \varphi_1, \varphi_2, \dots$ in cui ogni formula compare.
:::

::: proof
Assegna a ogni simbolo un numero naturale: $\bot$, $\neg$, $\wedge$, $\vee$, $\to$, $\leftrightarrow$, $($ e $)$ ricevono i numeri da $0$ a $7$, e la variabile $p_i$ riceve $8 + i$. Questa applicazione dai simboli a $\mathbb{N}$ è iniettiva. Quindi ogni formula, una stringa di simboli, diventa una lista finita di numeri naturali, e formule diverse danno liste diverse. Per la @prop:card-finite-sequences l'insieme di queste liste è numerabile, quindi l'insieme delle formule è numerabile. È infinito, poiché contiene ogni $p_i$.
:::

::: lean lem:psc-formulas-countable
:::

::: theorem thm:psc-lindenbaum (Lemma di Lindenbaum)
Ogni insieme coerente di formule è contenuto in un insieme coerente massimale.
:::

::: proof
Sia $\Gamma$ coerente e sia $\varphi_0, \varphi_1, \dots$ la lista del @lem:psc-formulas-countable. Definiamo gli insiemi $\Gamma_n$ per ricorsione:
$$ \Gamma_0 = \Gamma, \qquad \Gamma_{n + 1} = \begin{cases} \Gamma_n \cup \{\varphi_n\} & \text{se } \Gamma_n \cup \{\varphi_n\} \text{ è coerente}, \\ \Gamma_n & \text{altrimenti}. \end{cases} $$
Sia $\Gamma^*$ l'unione di tutti i $\Gamma_n$. Ogni $\Gamma_n$ è coerente, per induzione su $n$: $\Gamma_0$ è coerente, e $\Gamma_{n + 1}$ è $\Gamma_n$ oppure un insieme coerente per definizione.

$\Gamma^*$ è coerente. Se non lo fosse, un sottoinsieme finito $\Delta$ di $\Gamma^*$ deriverebbe $\bot$, per il punto 4 della @prop:psc-consistent-iff. Ogni formula di $\Delta$ appartiene a qualche $\Gamma_n$, e gli insiemi $\Gamma_n$ crescono con $n$. Quindi $\Delta \subseteq \Gamma_N$ per il più grande di tali $n$, chiamiamolo $N$. Allora $\Gamma_N \vdash \bot$ per indebolimento, il che è falso.

$\Gamma^*$ è massimale. Sia $\varphi \notin \Gamma^*$. Allora $\varphi = \varphi_n$ per un certo $n$, e $\varphi_n \notin \Gamma_{n + 1}$. Quindi $\Gamma_n \cup \{\varphi_n\}$ è incoerente, e lo è anche l'insieme più grande $\Gamma^* \cup \{\varphi\}$, per indebolimento.
:::

::: lean thm:psc-lindenbaum
:::

Il **lemma di Lindenbaum** è il passo da «coerente» a «decide ogni formula». La @fig:psc-lindenbaum segue i suoi primi passi in un esempio.

::: example ex:psc-lindenbaum-steps (I primi passi)
Sia $\Gamma = \{p \vee q, \neg p\}$ e supponiamo che la lista inizi con $p$, $\neg p$, $q$, $\neg q$, $q \to p$, $r$. Per decidere se $\Gamma_n \cup \{\varphi_n\}$ è coerente, usiamo il @cor:psc-satisfiable-consistent per «coerente» e una derivazione di $\bot$ per «incoerente».

1. $\Gamma \cup \{p\}$ contiene $p$ e $\neg p$, quindi è incoerente; $p$ viene saltata.
2. $\neg p$ è già nell'insieme, che resta coerente.
3. $\Gamma \cup \{q\}$ è soddisfatta da $p = 0$, $q = 1$; $q$ viene aggiunta.
4. $\neg q$ viene saltata, poiché l'insieme contiene $q$.
5. $q \to p$ viene saltata: con $q$ dà $p$, e con $\neg p$ dà $\bot$.
6. $r$ viene aggiunta, poiché $p = 0$, $q = 1$, $r = 1$ soddisfa l'insieme.

Dopo questi passi l'insieme contiene $q$ e $r$, ed esclude $p$. I valori dell'assegnazione della @sec:psc-completeness sono fissati per queste tre variabili: $v(p) = 0$, $v(q) = 1$, $v(r) = 1$.
:::

::: figure fig:psc-lindenbaum {fig=f2-psc-lindenbaum width=0.95}
I primi sei passi della dimostrazione del lemma di Lindenbaum per $\Gamma = \{p \vee q, \neg p\}$. Ogni colonna è una formula della lista. Una formula aggiunta è in colore e si unisce all'insieme crescente sotto di essa. Una formula saltata è barrata, con il motivo sotto. Gli insiemi $\Gamma_0 \subseteq \Gamma_1 \subseteq \dots$ formano la barra in basso.
:::

La dimostrazione definisce $\Gamma^*$, ma non fornisce un metodo per calcolarla. Per decidere se $\Gamma_n \cup \{\varphi_n\}$ è coerente, servirebbe sapere se esiste qualche derivazione di $\bot$. Per un $\Gamma$ finito, il @cor:psc-decidable della sezione successiva mostra che una tavola di verità lo decide, e quindi ogni passo è calcolabile. Per un $\Gamma$ infinito, nessun singolo calcolo può esaminare tutto $\Gamma$. Questo non conta per la completezza: la dimostrazione ha bisogno solo che $\Gamma^*$ esista.

La dimostrazione ha usato la lista di tutte le formule, e quindi ha usato il fatto che le variabili siano numerabili. La @sec:psc-zorn dimostra il lemma per un qualsiasi insieme di variabili usando il lemma di Zorn di A2. Il Capitolo 2 ha costruito un ultrafiltro di un'algebra di Boole numerabile con una lista di decisioni nello stesso modo (@lem:bool-ultrafilter-exists).

::: check chk:psc-maximal
1. Sia $\Gamma$ coerente massimale con $p \in \Gamma$ e $q \notin \Gamma$. Quali tra $p \to q$, $q \to p$, $\neg q$, $p \wedge \neg q$ appartengono a $\Gamma$?
2. Un insieme coerente massimale può essere finito?
3. Nell'@ex:psc-lindenbaum-steps, che cosa fa il passo 7 con la formula $q \wedge r$?
:::
