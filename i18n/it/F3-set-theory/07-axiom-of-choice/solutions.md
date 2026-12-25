---
title: Soluzioni
source: content/F3-set-theory/07-axiom-of-choice/solutions.md
source_hash: "6bb75ee0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cho-choice-functions
1. Sia $f(X)$ l'elemento di $X$ con il valore assoluto minimo, quello positivo quando ce ne sono due.
2. Sia $f((a, b)) = (a + b)/2$, il punto medio.
3. Sceglie un punto da ogni insieme di una famiglia, come nel punto 1. L'assioma non è necessario: la regola «prendi la radice $\sqrt{y} \ge 0$» dà la funzione.
:::

::: answer chk:cho-well-ordering
1. $a_0 = 3$, $a_1 = 2$, $a_2 = 1$ e $a_3 = A$. Quindi $\theta = 3$, e il buon ordinamento è $3, 2, 1$.
2. L'insieme $\emptyset$ potrebbe essere un elemento di $A$, e allora non potrebbe segnare la fine. Nessun insieme è un elemento di sé stesso, per la fondazione, quindi $A \notin A$.
3. $a_n = n$ per ogni $n$, e $a_\omega = A$. Quindi $\theta = \omega$.
:::

::: answer chk:cho-zorn
1. Gli elementi massimali sono $5$, $6$, $7$, $8$ e $9$. L'insieme $\{2, 4, 8\}$ è una catena.
2. Le catene finite hanno maggiorante, quelle infinite no. Il lemma di Zorn richiede un maggiorante per ogni catena, e $\omega$ non ha un elemento massimale.
3. La catena degli insiemi $\{0, 1, \dots, n\}$ non ha un maggiorante in $P$, poiché un maggiorante contiene $\omega$.
:::

::: answer chk:cho-equivalence
1. Di due elementi qualsiasi della catena, uno contiene l'altro, quindi coincidono dove sono entrambi definiti. Un insieme di funzioni che coincidono sui loro domini comuni ha una funzione come unione.
2. Richiede buoni ordinamenti su entrambi gli insiemi, quindi richiede il teorema del buon ordinamento, enunciato 2.
3. Sia $f(X)$ l'elemento minimo di $X$ nel buon ordinamento.
:::

::: answer chk:cho-uses
1. I punti minimali sono $a$ e $b$. L'algoritmo elenca $a$, $b$, $c$, $d$. Ci sono $5$ estensioni lineari: $a b c d$, $a b d c$, $b a c d$, $b a d c$ e $b d a c$.
2. I sottoinsiemi finiti di $\omega$ non formano una famiglia a carattere finito: ogni sottoinsieme finito di $\omega$ vi appartiene, ma $\omega$ no. Gli insiemi con al più $3$ elementi sì.
3. Le catene $\emptyset \subseteq \{1\} \subseteq \{1, 2\} \subseteq \{1, 2, 3\}$ e $\emptyset \subseteq \{1\} \subseteq \{1, 3\} \subseteq \{1, 2, 3\}$.
:::

::: answer chk:cho-weak-forms
1. La prima non richiede alcun assioma, per induzione su $n$. La seconda richiede la scelta numerabile. La terza richiede la scelta dipendente, poiché ogni termine dipende dal precedente.
2. No. L'applicazione $k \mapsto 2n + k$ per $k < 2$ elenca $A_n$ per ogni $n$ mediante una regola, quindi non serve alcuna scelta.
3. Sia $f(A_n) = \sqrt{n + 2}$, la radice positiva.
:::

## Soluzioni degli esercizi

::: solution exr:cho-finite-families
1. $\{(\{1, 2\}, 1), (\{3\}, 3), (\{2, 5, 7\}, 2)\}$.
2. Ci sono $2 \cdot 1 \cdot 3 = 6$ funzioni di scelta.
3. Ci sono $k_1 k_2 \cdots k_n$ funzioni di scelta. Gli insiemi sono disgiunti, quindi l'immagine di una funzione di scelta è una trasversale, e ogni trasversale è l'immagine di una funzione di scelta. Quindi ci sono anche $k_1 k_2 \cdots k_n$ trasversali.
:::

::: solution exr:cho-maximal-small
1. Gli elementi massimali sono $6$, $7$, $8$, $9$ e $10$. Non esiste un elemento massimo.
2. Gli elementi massimali sono $\{1, 2\}$, $\{1, 3\}$ e $\{2, 3\}$. Non esiste un elemento massimo.
3. Non ci sono elementi massimali, né un elemento massimo.
:::

::: solution exr:cho-chains-bounds
1. Un maggiorante contiene ogni $n$, quindi è $\omega$. Quindi $\omega$ è l'unico maggiorante, ed è il minimo.
2. Ogni $x$ con $\tfrac{1}{2} \le x < 1$ è un maggiorante di $(0, \tfrac{1}{2})$. La catena $(0, 1)$ non ha maggiorante in $(0, 1)$.
3. Per $x \in (0, 1)$, il punto $(x + 1)/2$ è maggiore e appartiene a $(0, 1)$. L'ipotesi che non vale è che ogni catena abbia un maggiorante: la catena $(0, 1)$ non ne ha.
:::

::: solution exr:cho-forms-proof
Il punto 2 implica il punto 1. Sia $\mathcal{F}$ un insieme di insiemi non vuoti e indicizziamolo con sé stesso: $A_X = X$ per $X \in \mathcal{F}$. Un elemento di $\prod_{X \in \mathcal{F}} X$ è una funzione $f$ su $\mathcal{F}$ con $f(X) \in X$, una funzione di scelta.

Il punto 3 implica il punto 2. Sia $A = \{(i, a) : i \in I, a \in A_i\}$ e sia $p(i, a) = i$. Ogni $A_i$ è non vuoto, quindi $p$ è una suriezione su $I$. Sia $g$ un'inversa destra. Allora $g(i) = (i, a_i)$ per un certo $a_i \in A_i$, e $i \mapsto a_i$ appartiene al prodotto.
:::

::: solution exr:cho-independent-graph
1. Sia $P$ l'insieme degli insiemi indipendenti, ordinato per inclusione. Contiene $\emptyset$. Sia $C$ una catena non vuota e sia $U = \bigcup C$. Due vertici di $U$ appartengono a elementi $X$ e $Y$ di $C$, e uno di questi contiene l'altro. Quindi entrambi appartengono a un insieme indipendente, e non sono adiacenti. Quindi $U \in P$ è un maggiorante di $C$. Il lemma di Zorn dà un elemento massimale.
2. Nessun numero pari è adiacente a un altro. Ogni dispari $n$ è adiacente al pari $n - 1$, quindi nessun numero dispari può essere aggiunto. L'insieme $\{1, 4, 6, 8, 10, \dots\}$ è indipendente e massimale: $0$ e $2$ sono adiacenti a $1$, $3$ e $5$ sono adiacenti a $4$, e ogni numero dispari $n \ge 7$ è adiacente a $n - 1$.
:::

::: solution exr:cho-finite-extension
Sia $(A, \le)$ finito. Se $A$ è vuoto, la lista vuota va bene. Altrimenti $A$ ha un elemento minimale $m$: parti da un punto qualsiasi e scendi finché puoi, il che termina poiché $A$ è finito. Per induzione, $A \setminus \{m\}$ ha un'estensione lineare $L$. Metti $m$ prima di $L$. Se $x < y$, allora $y \ne m$, poiché $m$ è minimale. Se $x = m$, allora $x$ viene per primo. Altrimenti $x$ viene prima di $y$ in $L$.

Se $\le$ non è totale, prendi $a$ e $b$ non confrontabili. L'ordine $M'$ del @thm:cho-szpilrajn con $a$ prima di $b$ è un ordine parziale (@exr:cho-szpilrajn-step), e ha un'estensione lineare, con $a$ prima di $b$. Allo stesso modo ce n'è una con $b$ prima di $a$. Quindi ci sono due estensioni lineari.
:::

::: solution exr:cho-count-extensions
1. $1$, $2$, $6$, $24$, $120$. Ogni ordine dei punti è un'estensione, quindi ci sono $n!$.
2. $2$. Il punto $(0, 0)$ viene per primo e $(1, 1)$ per ultimo, e $(0, 1)$ e $(1, 0)$ vengono in qualsiasi ordine.
3. $48$.
4. $5$, come nella @fig:cho-szpilrajn e nel test del pacchetto.
:::

::: solution exr:cho-szpilrajn-step
$M'$ contiene $M$, quindi è riflessivo.

Antisimmetria. Siano $(x, y)$ e $(y, x)$ in $M'$. Se entrambi appartengono a $M$, allora $x = y$. Se $(x, y)$ è nuovo e $(y, x) \in M$, allora $b \mathrel{M} y \mathrel{M} x \mathrel{M} a$, quindi $b \mathrel{M} a$, il che è falso. Se entrambi sono nuovi, allora $b \mathrel{M} x$ e $x \mathrel{M} a$, quindi ancora $b \mathrel{M} a$.

Transitività. Siano $(x, y)$ e $(y, z)$ in $M'$. Se entrambi sono in $M$, lo è anche $(x, z)$. Se $(x, y)$ è nuovo e $(y, z) \in M$, allora $x \mathrel{M} a$ e $b \mathrel{M} y \mathrel{M} z$, quindi $(x, z)$ è nuovo. Se $(x, y) \in M$ e $(y, z)$ è nuovo, allora $x \mathrel{M} y \mathrel{M} a$ e $b \mathrel{M} z$, quindi $(x, z)$ è nuovo. Se entrambi fossero nuovi, si avrebbe $b \mathrel{M} y$ e $y \mathrel{M} a$, il che è falso.
:::

::: solution exr:cho-zorn-from-hausdorff
Sia $P$ un ordine parziale in cui ogni catena ha un maggiorante. Per il principio di massimalità di Hausdorff, la catena $\emptyset$ è un sottoinsieme di una catena massimale $C$. Sia $u$ un maggiorante di $C$. Se $u < v$ per un certo $v \in P$, allora $c \le u < v$ per ogni $c \in C$, quindi $v \notin C$ e $C \cup \{v\}$ è una catena più grande. Questo è falso, quindi $u$ è massimale.
:::

::: solution exr:cho-comparability-choice
Sia $i \colon A \to \alpha$ un'iniezione in un ordinale. Allora $a \prec b$ se e solo se $i(a) < i(b)$ è un buon ordinamento su $A$, una copia di un sottoinsieme di $\alpha$. Quindi ogni insieme ha un buon ordinamento, e la dimostrazione che l'enunciato 2 implica l'enunciato 1 del @thm:cho-equivalence dà una funzione di scelta. La @prop:cho-comparability confronta $A$ con l'ordinale $h(A)$, e $h(A)$ non si inietta in $A$, quindi $A$ si inietta in $h(A)$. La dimostrazione del @thm:crd-hartogs usa il rimpiazzamento per raccogliere i tipi d'ordine dei sottoinsiemi ben ordinati di $A$ nell'insieme $h(A)$.
:::

::: solution exr:cho-tukey-choice
Sia $\Phi$ l'insieme delle funzioni di scelta parziali di $\mathcal{F}$. Un insieme $g$ appartiene a $\Phi$ se e solo se valgono due condizioni. Ogni elemento di $g$ è una coppia $(X, x)$ con $X \in \mathcal{F}$ e $x \in X$. Nessuna coppia di $g$ ha la stessa prima componente e seconda componente diversa. Ciascuna condizione riguarda uno o due elementi di $g$, quindi $g \in \Phi$ se e solo se ogni sottoinsieme finito di $g$ appartiene a $\Phi$. E $\emptyset \in \Phi$. Per il lemma di Tukey, $\Phi$ ha un elemento massimale $g$. Come nella dimostrazione che 3 implica 1 del @thm:cho-equivalence, $\operatorname{dom} g = \mathcal{F}$.
:::

::: solution exr:cho-dc-cc
Sia $S$ l'insieme delle successioni finite $(a_0, \dots, a_{n-1})$ con $a_i \in A_i$, inclusa la successione vuota. Sia $s \mathrel{R} t$ quando $t$ estende $s$ di un termine. Una successione di lunghezza $n$ ha un'estensione, poiché $A_n$ è non vuoto, e questa è una scelta. Per $\mathsf{DC}$ esistono $s_0 \mathrel{R} s_1 \mathrel{R} \cdots$. Ogni $s_{k+1}$ estende $s_k$, quindi l'unione degli $s_k$ è una funzione $f$ su $\omega$ con $f(n) \in A_n$. Per l'insieme $\{A_n : n \in \omega\}$, sia $c(X) = f(n)$ per il minimo $n$ con $A_n = X$. Allora $c$ è una funzione di scelta.
:::

::: solution exr:cho-total-order
1. La relazione di uguaglianza su $A$ è un ordine parziale. Per il @thm:cho-szpilrajn ha un'estensione lineare, un ordine totale su $A$.
2. Un ordine totale in cui ogni sottoinsieme non vuoto ha un elemento minimo è un buon ordinamento, per la @def:wo-well-order. La funzione non fa che indicare questi elementi minimi.
3. L'ordine totale del punto 1 può non avere elementi minimi. Su $\mathbb{R}$ potrebbe essere l'ordine usuale, in cui $(0, 1)$ non ha un elemento minimo. La dimostrazione del @thm:cho-szpilrajn non consente alcun controllo sugli elementi minimi.
:::

::: solution exr:cho-zermelo-proofs
Questo è un esercizio di lettura. Confronta dove ogni dimostrazione introduce la funzione di scelta, a quali insiemi applica la funzione e come ogni dimostrazione conclude che ogni elemento dell'insieme riceve un posto. Poi confronta con la ricorsione del @thm:cho-well-ordering, dove il numero di Hartogs fa terminare l'elenco.
:::

::: solution exr:cho-zorn-paper
Questo è un esercizio di lettura. Scrivi il principio con le parole catena, maggiorante ed elemento massimale della Sezione 7.3. Per ogni applicazione, individua la famiglia di insiemi, la catena e l'unione che funge da maggiorante. La dimostrazione del lemma di Tukey (@prop:cho-tukey), che la Sezione 7.5 usa per le basi degli spazi vettoriali, è il modello.
:::

::: solution exr:cho-kuratowski-paper
Questo è un esercizio di lettura. Confronta l'ipotesi del principio con «ogni catena ha un maggiorante» nel lemma di Zorn e con il carattere finito nel lemma di Tukey. Nota quale principio precedente l'articolo usa per la dimostrazione e confrontalo con la dimostrazione del @thm:cho-zorn.
:::

::: solution exr:cho-szpilrajn-paper
Questo è un esercizio di lettura. Individua il passo in cui l'articolo aggiunge una coppia di punti non confrontabili all'ordine, e confronta l'ordine che costruisce con $M'$ nel @thm:cho-szpilrajn e nell'@exr:cho-szpilrajn-step.
:::
