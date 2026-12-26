---
title: Il lemma di Nakayama
source: content/A6-modules/12-jacobson-radical/03-jrad-nakayama.md
source_hash: "f35c79ec"
translator: agent
reviewed_by: ""
---

## Il lemma

Per un ideale bilatero $I$ e un modulo sinistro $M$, l'insieme $IM$ delle somme finite $\sum a_i m_i$ con $a_i \in I$ è un sottomodulo (@sec:lmod-carry-over).

::: theorem thm:jrad-nakayama (Il lemma di Nakayama)
Sia $M$ un $R$-modulo sinistro finitamente generato e sia $J = J(R)$.

1. Se $JM = M$, allora $M = 0$.
2. Se $N$ è un sottomodulo tale che $N + JM = M$, allora $N = M$.
:::

::: proof
1. Supponiamo $M \neq 0$ e prendiamo generatori $m_1, \dots, m_n$ con $n \geq 1$ il più piccolo possibile. Poiché $m_1 \in JM$ e ogni elemento di $JM$ è una somma $\sum a_k y_k$ con $a_k \in J$ e $y_k$ combinazione degli $m_i$, si ottiene $m_1 = r_1 m_1 + \dots + r_n m_n$ con tutti gli $r_i \in J$, poiché $J$ è bilatero (@thm:jrad-characterizations). Quindi $(1 - r_1) m_1 = r_2 m_2 + \dots + r_n m_n$. Per il @thm:jrad-characterizations, $1 - r_1$ è un elemento invertibile. Dunque $m_1$ è una combinazione di $m_2, \dots, m_n$, e questi $n - 1$ elementi generano $M$. Questo contraddice la scelta di $n$.

2. Il quoziente $M/N$ è finitamente generato e $J(M/N) = (JM + N)/N = M/N$. Per il punto 1, $M/N = 0$.
:::

::: lean thm:jrad-nakayama
:::

Questo è il **lemma di Nakayama**. La dimostrazione estende l'@exr:proj-kaplansky dagli anelli commutativi locali a un anello qualsiasi.

Nel lemma l'ipotesi che $M$ sia finitamente generato è necessaria. Sia $R = \mathbb{Z}_{(p)}$, le frazioni $a/b$ con $p \nmid b$. Il suo radicale è $p\mathbb{Z}_{(p)}$, poiché $R$ è locale. Il modulo $M = \mathbb{Q}$ soddisfa $pM = M$, poiché $x = p \cdot (x/p)$, quindi $J(R)M = M$ e $M \neq 0$. Qui $\mathbb{Q}$ non è finitamente generato su $\mathbb{Z}_{(p)}$. Per un numero finito di frazioni esiste un $e$ tale che $p^e$ moltiplicato per ciascuna di esse non abbia $p$ al denominatore. Lo stesso vale per le loro combinazioni, quindi $1/p^{e+1}$ non è tra queste.

## Sollevamento dei generatori

::: corollary cor:jrad-lift-generators (Generatori modulo il radicale)
Sia $M$ finitamente generato e siano $m_1, \dots, m_n \in M$ tali che le loro immagini generino $M/J(R)M$. Allora $m_1, \dots, m_n$ generano $M$.
:::

::: proof
Sia $N = Rm_1 + \dots + Rm_n$. Ogni $m \in M$ è della forma $\sum r_i m_i$ modulo $J(R)M$, quindi $N + J(R)M = M$. Per il @thm:jrad-nakayama, $N = M$.
:::

::: lean cor:jrad-lift-generators
:::

Prendiamo $R = \mathbb{Z}/4$, con $J(R) = (2)$, e $M = R^2$ (@fig:jrad-nakayama). Allora $JM = 2M$ ha $4$ elementi e $M/JM \cong (\mathbb{Z}/2)^2$. Gli elementi $u = (1, 2)$ e $v = (2, 3)$ vanno in $(1, 0)$ e $(0, 1)$, che generano $(\mathbb{Z}/2)^2$. Quindi $u$ e $v$ generano $M$. Infatti la matrice con colonne $u$ e $v$ ha determinante $3 - 4 = -1$, un elemento invertibile di $\mathbb{Z}/4$. L'ideale deve stare nel radicale. Per $M = \mathbb{Z}$, l'immagine di $3$ genera $M/5M$, ma $3$ non genera $\mathbb{Z}$. Qui $5\mathbb{Z} \not\subseteq J(\mathbb{Z}) = 0$.

::: figure fig:jrad-nakayama {fig=a6-jrad-nakayama width=0.85}
A sinistra: i $16$ elementi di $M = (\mathbb{Z}/4)^2$, con i $4$ elementi di $JM = 2M$ nel colore in evidenza. A destra: il quoziente $M/JM \cong (\mathbb{Z}/2)^2$. Gli elementi $u = (1, 2)$ e $v = (2, 3)$ vanno nella base $(1, 0)$, $(0, 1)$ del quoziente, quindi generano $M$.
:::

## Insiemi minimali di generatori su un anello locale

Un insieme di generatori di $M$ è minimale quando nessun sottoinsieme proprio genera $M$. Su $\mathbb{Z}$ gli insiemi $\{1\}$ e $\{2, 3\}$ sono entrambi insiemi minimali di generatori di $\mathbb{Z}$, con un numero diverso di elementi. Su un anello locale questo non può accadere.

::: proposition prop:jrad-minimal-generators (Insiemi minimali di generatori) {lean="none: this library has not stated the minimal generating sets and the bases yet"}
Sia $R$ un anello locale con $\mathfrak{m} = J(R)$ e $D = R/\mathfrak{m}$, e sia $M$ finitamente generato. Allora $M/\mathfrak{m}M$ è uno spazio vettoriale di dimensione finita $d$ sull'anello a divisione $D$. Un insieme finito $m_1, \dots, m_n$ è un insieme minimale di generatori di $M$ esattamente quando le immagini formano una base di $M/\mathfrak{m}M$. Quindi ogni insieme minimale di generatori ha $d$ elementi.
:::

::: proof
L'ideale $\mathfrak{m}$ annulla $M/\mathfrak{m}M$, quindi $M/\mathfrak{m}M$ è un $D$-modulo, generato dalle immagini di qualsiasi insieme di generatori di $M$. Sia $m_1, \dots, m_n$ un insieme minimale di generatori. Le immagini generano lo spazio. Se fossero linearmente dipendenti, una delle immagini starebbe nel sottospazio generato dalle altre. Allora le altre genererebbero $M/\mathfrak{m}M$ e, per il @cor:jrad-lift-generators, genererebbero $M$, contro l'ipotesi di minimalità. Quindi le immagini formano una base. Viceversa, se le immagini formano una base, gli $m_i$ generano $M$ per il @cor:jrad-lift-generators. Un sottoinsieme proprio ha immagini che non generano tutto lo spazio, quindi non genera $M$. Le basi di uno spazio vettoriale su $D$ hanno tutte la stessa dimensione, per il @thm:lmod-ibn-division.
:::

In $R = k[[x, y]]$ gli elementi invertibili sono le serie con termine noto diverso da $0$, quindi $R$ è locale con $\mathfrak{m} = (x, y)$. Sia $I = (x^2, xy, y^2)$. Allora $\mathfrak{m}I$ è l'insieme delle serie senza termini di grado inferiore a $3$, e $I/\mathfrak{m}I$ ha base $x^2$, $xy$, $y^2$. Quindi ogni insieme minimale di generatori di $I$ ha $3$ elementi. L'insieme $\{x^2, xy, y^2, x^2 + y^3\}$ genera $I$ ma non è minimale, poiché $x^2 + y^3$ e $x^2$ hanno la stessa immagine.

## Moduli proiettivi su un anello locale

::: proposition prop:jrad-local-free (I moduli proiettivi su un anello locale sono liberi)
Sia $R$ un anello locale. Ogni $R$-modulo sinistro proiettivo finitamente generato $P$ è libero.
:::

::: proof
Sia $\mathfrak{m} = J(R)$, $D = R/\mathfrak{m}$, e scegliamo $x_1, \dots, x_n \in P$ le cui immagini formano una base di $P/\mathfrak{m}P$. Sia $p : R^n \to P$ l'applicazione che manda $e_i$ in $x_i$. È suriettiva per il @cor:jrad-lift-generators. Poiché $P$ è proiettivo, $p$ si spezza (@thm:proj-equivalent), quindi $R^n \cong P \oplus K$ con $K = \ker p$. Allora $K$ è finitamente generato, come immagine di $R^n$ attraverso la proiezione. Riducendo modulo $\mathfrak{m}$ si ottiene $D^n \cong P/\mathfrak{m}P \oplus K/\mathfrak{m}K$. Le dimensioni danno $n = n + \dim_D K/\mathfrak{m}K$, quindi $K = \mathfrak{m}K$. Per il @thm:jrad-nakayama, $K = 0$, e $p$ è un isomorfismo.
:::

::: lean prop:jrad-local-free
:::

Se l'anello non è locale, la proposizione non vale. In $T_2(k)$, che non è locale, la prima colonna $T_2(k) E_{11} = k E_{11}$ è un addendo diretto dell'anello, quindi è proiettivo. Ha dimensione $1$, mentre un modulo libero $T_2(k)^n$ ha dimensione $3n$.

::: check chk:jrad-nakayama
1. $(3, 1)$ e $(1, 3)$ generano $(\mathbb{Z}/9)^2$?
2. Su $\mathbb{Z}_{(3)}$, $\{2, 3\}$ è un insieme minimale di generatori dell'anello? Quanti elementi ha un insieme minimale di generatori?
3. Trova un insieme minimale di generatori dell'ideale $(x^2, x^3)$ di $k[[x]]$.
:::
