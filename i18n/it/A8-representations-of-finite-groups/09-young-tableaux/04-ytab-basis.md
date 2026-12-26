---
title: La base standard
source: content/A8-representations-of-finite-groups/09-young-tableaux/04-ytab-basis.md
source_hash: "0514811d"
translator: agent
reviewed_by: ""
---

I politabloidi generano $S^\lambda$, ma sono $n!$ e sono ben lontani dall'essere indipendenti. Questa sezione dimostra che i politabloidi dei tableaux standard formano una base. L'indipendenza deriva da un ordine sui tabloidi, e la generazione da relazioni che riscrivono qualsiasi politabloide.

## Dominanza per i tabloidi

Per un tabloide $\{t\}$ di forma $\lambda$ e per $k = 1, \dots, n$, sia $m_{ik}(t)$ il numero di elementi $\le k$ nelle prime $i$ righe di $\{t\}$. Diciamo che $\{s\}$ **domina** $\{t\}$, e scriviamo $\{s\} \trianglerighteq \{t\}$, se $m_{ik}(s) \ge m_{ik}(t)$ per tutti gli $i$ e $k$. Se tutti questi numeri coincidono, allora ogni riga contiene gli stessi numeri, quindi $\{s\} = \{t\}$. Questo è dunque un ordine parziale, e scriviamo $\{s\} \triangleright \{t\}$ quando $\{s\} \trianglerighteq \{t\}$ e $\{s\} \ne \{t\}$. I numeri piccoli nelle righe alte rendono grande un tabloide. La @fig:ytab-dominance-tabloids mostra l'ordine sui sei tabloidi di forma $(2, 2)$.

::: figure fig:ytab-dominance-tabloids {fig=a8-ytab-dominance-tabloids width=0.95}
L'ordine di dominanza sui sei tabloidi di forma $(2, 2)$, con i tabloidi più grandi in alto e un segmento per ogni copertura. Il tabloide $\{12|34\}$ è il più grande e $\{34|12\}$ il più piccolo. I tabloidi $\{14|23\}$ e $\{23|14\}$ non sono confrontabili.
:::

::: lemma lem:ytab-dominance-tabloids (Dominanza per i tabloidi) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
Sia $t$ un tableau di Young di forma $\lambda$.

1. Se $k < l$ e $k$ si trova in una riga inferiore di $\{t\}$ rispetto a $l$, allora $(k\ l)\{t\} \triangleright \{t\}$.
2. Se $t$ è standard e $q \in C_t$ con $q \ne 1$, allora $\{qt\} \triangleleft \{t\}$.
:::

::: proof
1. Sia $l$ nella riga $a$ e $k$ nella riga $b$, con $a < b$, e poniamo $s = (k\ l)t$. Per $r < k$ e per $r \ge l$, gli elementi $\le r$ si trovano nelle stesse righe di $s$ e $t$. Per $k \le r < l$, l'elemento $k$ si sposta dalla riga $b$ alla riga $a$, e gli altri elementi $\le r$ restano. Quindi $m_{ir}(s) = m_{ir}(t) + 1$ per $a \le i < b$, e $m_{ir}(s) = m_{ir}(t)$ per gli altri $i$.
2. Diciamo che due numeri di una colonna di un tableau formano un'inversione se il più grande si trova sopra il più piccolo. Dimostriamo l'enunciato per $s = qt$ per induzione sul numero di inversioni di $s$. Le colonne di $s$ contengono gli stessi insiemi delle colonne di $t$. Se $s$ non ha inversioni, le sue colonne sono crescenti, quindi $s = t$ e $q = 1$. Altrimenti una colonna di $s$ ha due caselle adiacenti con $l$ sopra $k$ e $k < l$. Scambiando i due numeri si ottiene $s' = (k\ l)s = (k\ l)q\,t$, con $(k\ l)q \in C_t$ e un'inversione in meno. Per il punto 1, $\{s\} \triangleleft \{s'\}$. Per induzione, $\{s'\} \trianglelefteq \{t\}$, con uguaglianza quando $s' = t$. Quindi $\{s\} \triangleleft \{t\}$.
:::

Quindi per un $t$ standard, il tabloide $\{t\}$ compare in $e_t$ con coefficiente $1$, e ogni altro tabloide di $e_t$ sta strettamente sotto di esso.

## Relazioni di Garnir

Per un insieme $A$ di numeri, sia $S_A$ il gruppo delle permutazioni di $A$ che fissano tutti gli altri numeri.

::: proposition prop:ytab-garnir (Relazioni di Garnir) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Sia $t$ un tableau di Young di forma $\lambda$. Sia $A$ un insieme di numeri nella colonna $j$ di $t$ e $B$ un insieme di numeri nella colonna $j + 1$, con $|A| + |B| > \lambda'_j$. Supponiamo che $\pi$ percorra un insieme di rappresentanti delle classi laterali sinistre di $S_A \times S_B$ in $S_{A \cup B}$. Allora
$$ \sum_\pi \varepsilon(\pi)\, e_{\pi t} = 0 . $$ {#eq:ytab-garnir}
:::

::: proof
Poniamo $G = S_{A \cup B}$ e $G^- = \sum_{\sigma \in G}\varepsilon(\sigma)\sigma$. Sia $q \in C_t$. In $qt$, i numeri di $A$ sono ancora nella colonna $j$, e quelli di $B$ nella colonna $j + 1$, ognuno in una riga diversa. Queste due colonne hanno al più $\lambda'_j$ righe. Poiché $|A| + |B| > \lambda'_j$, almeno una riga di $qt$ contiene un $a \in A$ e un $b \in B$. La trasposizione $(a\ b)$ appartiene a $G$ e fissa $\{qt\}$. Come nel punto 1 del @lem:ytab-submodule, dividiamo $G$ nelle classi laterali di $\{1, (a\ b)\}$ e otteniamo $G^-\{qt\} = 0$. Quindi $G^-e_t = \sum_q \varepsilon(q)G^-\{qt\} = 0$. Ora sia $H = S_A \times S_B$ e $H^- = \sum_{h \in H}\varepsilon(h)h$. Allora $G^- = \sum_\pi \varepsilon(\pi)\pi H^-$. Poiché $H \subseteq C_t$, il @lem:ytab-polytabloid-action dà $H^-e_t = \sum_h \varepsilon(h)^2 e_t = |H|e_t$. Quindi $0 = G^-e_t = |H|\sum_\pi \varepsilon(\pi)\pi e_t$, che è l'@eq:ytab-garnir.
:::

Ogni identità dell'@eq:ytab-garnir è una **relazione di Garnir**. Si usa quando una riga di $t$ ha una discesa. Supponiamo che le colonne di $t$ siano crescenti e che $t(i, j) > t(i, j + 1)$. Prendiamo per $A$ i numeri della colonna $j$ dalla riga $i$ in giù, e per $B$ i numeri della colonna $j + 1$ dalla riga $1$ alla riga $i$. Allora $|A| + |B| = \lambda'_j + 1$, e ogni numero di $B$ è minore di ogni numero di $A$:
$$ t(1, j + 1) < \dots < t(i, j + 1) < t(i, j) < t(i + 1, j) < \cdots . $$
Una classe laterale di $S_A \times S_B$ è determinata dall'insieme dei numeri che manda nei posti di $A$. Quindi possiamo prendere per $\pi$ le permutazioni che scambiano un insieme $A' \subseteq A$ con un insieme $B' \subseteq B$ della stessa dimensione. Il termine $\pi = 1$ è $e_t$, e la relazione esprime $e_t$ tramite gli altri termini. La @fig:ytab-garnir mostra il caso $t = 12|43$, con $A = \{4\}$ e $B = \{2, 3\}$. I termini per $(2\ 4)$ e $(3\ 4)$ danno $e_{12|43} = e_{14|23} + e_{12|34}$. Ordinando la seconda colonna di $14|23$ si ha $e_{14|23} = -e_{13|24}$, quindi
$$ e_{12|43} = e_{12|34} - e_{13|24} . $$

::: figure fig:ytab-garnir {fig=a8-ytab-garnir width=0.95}
Un passo di riduzione per la forma $(2, 2)$. Il tableau $12|43$ ha la discesa $4 > 3$ nella sua seconda riga. La relazione di Garnir per $A = \{4\}$ e $B = \{2, 3\}$ esprime il suo politabloide tramite i tableaux standard $12|34$ e $13|24$.
:::

## La base

::: theorem thm:ytab-standard-basis (La base standard) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
I politabloidi $e_t$ dei tableaux standard $t$ di forma $\lambda$ formano una base di $S^\lambda$. Ogni politabloide è una combinazione di essi a coefficienti interi.
:::

::: proof
Cominciamo dall'indipendenza. Un tableau standard ha righe crescenti, quindi è determinato dal suo tabloide, e tableaux standard distinti $t_1, \dots, t_m$ hanno tabloidi distinti. Supponiamo che $\sum_k c_k e_{t_k} = 0$ con almeno un $c_k \ne 0$. Tra i $t_k$ con $c_k \ne 0$, scegliamo uno, diciamo $t_1$, con $\{t_1\}$ massimale. Per il punto 2 del @lem:ytab-dominance-tabloids, ogni tabloide di $e_{t_k}$ è $\trianglelefteq \{t_k\}$. Quindi $\{t_1\}$ non compare in nessun altro $e_{t_k}$ con $c_k \ne 0$, poiché $\{t_1\} \triangleleft \{t_k\}$ contraddirebbe la massimalità. Il suo coefficiente nella somma è $c_1 \ne 0$, una contraddizione.

Passiamo alla generazione. Per il @lem:ytab-polytabloid-action, $e_{qt} = \pm e_t$ per $q \in C_t$. Quindi ogni politabloide è $\pm e_t$ per un tableau $t$ le cui colonne sono crescenti. Per un $t$ di questo tipo e per $k \le n$, sia $c_{jk}(t)$ il numero di elementi $\le k$ nelle prime $j$ colonne. Scriviamo $[s] \triangleright [t]$ se $c_{jk}(s) \ge c_{jk}(t)$ per tutti i $j, k$, con almeno una disuguaglianza stretta. Supponiamo che un certo $e_t$ non sia una combinazione intera di politabloidi standard, e scegliamo un $t$ di questo tipo con $[t]$ massimale. Allora $t$ non è standard, quindi una riga ha una discesa. Applichiamo la relazione di Garnir sopra: $e_t = -\sum_{\pi \ne 1}\varepsilon(\pi)e_{\pi t}$, e $e_{\pi t} = \pm e_s$, dove $s$ ordina le colonne di $\pi t$. Il tableau $\pi t$ scambia $A' \subseteq A$ nella colonna $j$ con $B' \subseteq B$ nella colonna $j + 1$, dove $|A'| = |B'| \ge 1$ e ogni numero di $B'$ è minore di ogni numero di $A'$. Per ogni $k$, la colonna $j$ guadagna almeno tanti elementi $\le k$ quanti ne perde, e ne guadagna di più per $k = \max B'$. Le colonne $j$ e $j + 1$ nel complesso mantengono il loro insieme, e le altre colonne mantengono il loro. Quindi $c_{jk}(s) \ge c_{jk}(t)$ per tutti i $k$, con una disuguaglianza stretta per $k = \max B'$, gli altri $c_{ik}$ non cambiano, e $[s] \triangleright [t]$. Per la scelta di $t$, ogni $e_s$ è una combinazione intera di politabloidi standard, e allora lo è anche $e_t$, una contraddizione.
:::

::: corollary cor:ytab-dimension (Il grado di $\chi^\lambda$) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$\dim S^\lambda = \chi^\lambda(1) = f^\lambda$, il numero di tableaux standard di forma $\lambda$. Nella base dei politabloidi standard, ogni $\sigma \in S_n$ agisce su $S^\lambda$ con una matrice a elementi interi.
:::

::: proof
La prima affermazione segue dal @thm:ytab-standard-basis e dal @thm:ytab-irreducible. Per la seconda, $\sigma e_t = e_{\sigma t}$ è un politabloide, quindi le sue coordinate sono intere per il @thm:ytab-standard-basis.
:::

Questa è la **rappresentazione naturale di Young**. Migliora il @cor:ytab-rational, passando da matrici razionali a matrici intere.

## Calcolo delle matrici

La dimostrazione di indipendenza permette anche di calcolare le coordinate. Scriviamo un tabloide come la parola delle righe di $1, 2, \dots, n$. Se $\{s\} \triangleright \{t\}$, allora al primo numero $k$ che si trova in righe diverse, la definizione di $m_{ik}$ mostra che $k$ sta più in alto in $\{s\}$. Quindi la parola di $\{s\}$ è minore in ordine lessicografico. Perciò, per $v = \sum_t c_t e_t$ con $t$ standard, il tabloide di $v$ con la parola più piccola è $\{t\}$ per un certo $t$ con $c_t \ne 0$, e il suo coefficiente in $v$ è $c_t$.

::: algorithm alg:ytab-specht (Matrici di un modulo di Specht)
Ingressi: una partizione $\lambda$ di $n$ e $\sigma \in S_n$. Output: la matrice di $\sigma$ su $S^\lambda$ nella base dei politabloidi standard.

1. Elenca i tableaux standard con l'@alg:ytab-standard.
2. Per ogni $t$ standard, sia $v = e_{\sigma t}$ nella base dei tabloidi. Ripeti: prendi il tabloide $\{s\}$ di $v$ con la parola più piccola, registra il suo coefficiente $c$ come coordinata in $s$, e sottrai $ce_s$ da $v$, finché $v = 0$.
3. Le coordinate di $e_{\sigma t}$ formano la colonna di $t$.
:::

```go file=examples/A8/young/young.go region=specht
for len(w) > 0 {
    top := ""
    for k := range w {
        if top == "" || k < top {
            top = k
        }
    }
    s, ok := index[top]
    if !ok {
        panic("young: the vector is not in the Specht module")
    }
    c := w[top]
    x[s] = c
    for k, a := range Polytabloid(std[s]) {
        w[k] -= c * a
        if w[k] == 0 {
            delete(w, k)
        }
    }
}
```

Per $S^{(2, 1)}$, con la base $e_{12|3}, e_{13|2}$, il programma trova
$$ (1\ 2) \mapsto \begin{pmatrix} 1 & 0 \\ -1 & -1 \end{pmatrix}, \qquad (2\ 3) \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
Il test del pacchetto verifica per $n \le 4$ che queste matrici si moltiplicano come le permutazioni, e per $n \le 5$ che le loro tracce sono i valori di $\chi^\lambda$.

::: check chk:ytab-basis
1. Vale $\{13|24\} \trianglerighteq \{14|23\}$? E $\{14|23\} \trianglerighteq \{23|14\}$?
2. Scrivi $e_{21|3}$ nella base $e_{12|3}, e_{13|2}$.
3. Calcola la traccia del prodotto delle due matrici sopra e confrontala con $\chi^{(2, 1)}$ in un 3-ciclo.
:::
