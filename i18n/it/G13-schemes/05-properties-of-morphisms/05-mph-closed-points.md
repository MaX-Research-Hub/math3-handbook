---
title: Punti chiusi
source: content/G13-schemes/05-properties-of-morphisms/05-mph-closed-points.md
source_hash: "3cb23593"
translator: agent
reviewed_by: ""
---

## I punti di una retta sopra un campo piccolo

I punti chiusi di $\mathbb{A}^1_{\mathbb{F}_2} = \operatorname{Spec}\mathbb{F}_2[x]$ sono gli ideali massimali di $\mathbb{F}_2[x]$. Ognuno è generato da un unico polinomio monico irriducibile $g$, e il suo campo residuo $\mathbb{F}_2[x]/(g)$ ha $2^d$ elementi per $d = \deg g$. I polinomi $x$ e $x + 1$ danno i due punti con coordinate in $\mathbb{F}_2$. Il punto $(x^2 + x + 1)$ non è visibile sopra $\mathbb{F}_2$. Corrisponde ai due elementi di $\mathbb{F}_4$ fuori da $\mathbb{F}_2$, che sono coniugati. La @fig:mph-closed-points mostra i punti fino al grado $5$.

::: figure fig:mph-closed-points {fig=g13-mph-closed-points width=0.95}
I punti chiusi di $\mathbb{A}^1$ su $\mathbb{F}_2$, ordinati secondo il grado del campo residuo. Un punto di grado $d$ è rappresentato da $d$ elementi coniugati di $\mathbb{F}_{2^d}$ in un'unica cornice.
:::

In uno schema generale i punti chiusi possono essere rari. Lo schema $\operatorname{Spec}\mathbb{Z}_{(p)}$ ha due punti e un punto chiuso. L'aperto $\{(0)\}$ non contiene alcun punto chiuso dello schema. Esistono persino schemi non vuoti privi di punti chiusi (@exr:schm-no-closed-point). Per gli schemi di tipo finito su un campo o su $\mathbb{Z}$ questo non accade.

## I punti chiusi si riconoscono dal campo residuo

::: proposition prop:mph-closed-points (Punti chiusi e campi residui) {lean="none: the proof is long and is left to a later pass"}
Sia $S$ uguale a $\operatorname{Spec} k$ per un campo $k$, oppure a $\operatorname{Spec}\mathbb{Z}$. Sia $X$ uno schema localmente di tipo finito su $S$.

1. Per $S = \operatorname{Spec} k$, un punto $x \in X$ è chiuso esattamente quando $\kappa(x)$ è un'estensione finita di $k$. Per $S = \operatorname{Spec}\mathbb{Z}$, un punto $x$ è chiuso esattamente quando $\kappa(x)$ è un campo finito.
2. Se $U \subseteq X$ è aperto, allora un punto di $U$ che è chiuso in $U$ è chiuso in $X$.
3. I punti chiusi di $X$ sono densi in ogni sottoinsieme chiuso di $X$: se $Z$ è chiuso, $U$ è aperto e $Z \cap U \ne \varnothing$, allora $Z \cap U$ contiene un punto chiuso di $X$.
4. Sia $Y$ anch'esso localmente di tipo finito su $S$. Allora ogni $S$-morfismo $X \to Y$ manda punti chiusi in punti chiusi.
:::

::: proof
Diciamo che il campo $\kappa(x)$ è *piccolo* se è finito su $k$, oppure se è un campo finito, nei due casi di $S$.

*Un punto chiuso di un aperto affine ha campo residuo piccolo.* Sia $U = \operatorname{Spec} A$ un aperto affine. Allora $A$ è un'algebra finitamente generata su $k$ o su $\mathbb{Z}$. Un punto chiuso di $U$ è un ideale massimale $\mathfrak{m}$ di $A$. Il campo $A/\mathfrak{m}$ è finito su $k$ per la @prop:nlst-residue-fields, oppure è un campo finito per la @prop:nlst-z-residue.

*Un punto con campo residuo piccolo è chiuso in $X$.* Sia $\kappa(x)$ piccolo e sia $U = \operatorname{Spec} A$ un aperto affine che contiene $x$. Allora $x$ è un primo $\mathfrak{p}$ di $A$. Se $S = \operatorname{Spec} k$, allora $k \subseteq A/\mathfrak{p} \subseteq \kappa(x)$. Il dominio $A/\mathfrak{p}$ è intero sul campo $k$, quindi è un campo (@prop:intx-field). Se $S = \operatorname{Spec}\mathbb{Z}$, allora $A/\mathfrak{p}$ è un dominio finito, quindi è un campo. In entrambi i casi $\mathfrak{p}$ è massimale e $x$ è chiuso in $U$. Un aperto affine che non contiene $x$ non incontra l'insieme $\{x\}$. Quindi $\{x\}$ è chiuso in ogni elemento di un ricoprimento aperto, e $x$ è chiuso in $X$.

Ora seguono la parte 1 e la parte 2. Se $x$ è chiuso in un aperto $U$, allora è chiuso in ogni aperto affine $U' \subseteq U$ con $x \in U'$. Quindi $\kappa(x)$ è piccolo e $x$ è chiuso in $X$.

Per la parte 3, prendi un aperto affine $U' \subseteq U$ che incontra $Z$. L'insieme $Z \cap U'$ è un sottoinsieme chiuso non vuoto di uno schema affine, quindi contiene un ideale massimale dell'anello, cioè un punto chiuso di $U'$. Per la parte 2 è chiuso in $X$.

Per la parte 4, sia $x$ chiuso e $y$ la sua immagine. Allora $\kappa(y)$ è un sottocampo di $\kappa(x)$ e contiene $k$ se $S = \operatorname{Spec} k$. Quindi $\kappa(y)$ è piccolo.
:::

Per un campo algebricamente chiuso $k$ la parte 1 dà $\kappa(x) = k$, e si ritrova il @lem:schm-closed-points. La parte 4 è il motivo per cui un morfismo di varietà può essere descritto dal suo effetto sui punti chiusi. Senza la condizione di tipo finito non vale: il morfismo $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ manda un punto chiuso nel punto generico.

## Contare i punti chiusi

Sia $k$ un campo e $X$ localmente di tipo finito su $k$. Il *grado* di un punto chiuso $x$ è $[\kappa(x) : k]$. Per $k = \mathbb{F}_q$ sia $N_d$ il numero dei punti chiusi di $X$ di grado $d$.

::: proposition prop:mph-count (Punti a valori in un campo e punti chiusi) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema di tipo finito su $\mathbb{F}_q$. Allora ogni $N_d$ è finito, e per il numero dei punti a valori in $\mathbb{F}_{q^n}$ si ha
$$ |X(\mathbb{F}_{q^n})| = \sum_{d \mid n} d\,N_d . $$ {#eq:mph-count}
Qui $X(\mathbb{F}_{q^n})$ denota l'insieme degli $\mathbb{F}_q$-morfismi $\operatorname{Spec}\mathbb{F}_{q^n} \to X$.
:::

::: proof
Per la @prop:schm-points un elemento di $X(\mathbb{F}_{q^n})$ è un punto $x \in X$ insieme a un omomorfismo $\kappa(x) \to \mathbb{F}_{q^n}$ sopra $\mathbb{F}_q$. Quindi $\kappa(x)$ è un campo finito e $x$ è chiuso per la @prop:mph-closed-points. Sia $d$ il suo grado. Il campo $\mathbb{F}_{q^n}$ contiene $\mathbb{F}_{q^d}$ esattamente quando $d$ divide $n$. In questo caso ci sono $d$ omomorfismi, perché le potenze dell'applicazione $a \mapsto a^q$ danno tutti i $d$ automorfismi di $\mathbb{F}_{q^d}$ sopra $\mathbb{F}_q$. Questo dimostra la formula.

L'insieme $X(\mathbb{F}_{q^n})$ è finito. Infatti $X$ è un'unione finita di aperti affini, e per $U = \operatorname{Spec} A$ con $m$ generatori di $A$ ci sono al più $q^{nm}$ omomorfismi $A \to \mathbb{F}_{q^n}$. Quindi $N_d$ è finito, per la formula con $n = d$.
:::

::: example ex:mph-count-line (La retta e il piano)
1. Per la retta, $|X(\mathbb{F}_{2^n})| = 2^n$. Quindi
$$ 2 = N_1 , \quad 4 = N_1 + 2N_2 , \quad 8 = N_1 + 3N_3 , \quad 16 = N_1 + 2N_2 + 4N_4 , \quad 32 = N_1 + 5N_5 . $$ {#eq:mph-count-line}
Questo dà $N_1, \dots, N_5 = 2, 1, 2, 3, 6$.
2. Per il piano, $|X(\mathbb{F}_{2^n})| = 4^n$. Quindi $N_1 = 4$, $N_2 = (16 - 4)/2 = 6$ e $N_3 = (64 - 4)/3 = 20$. Un punto di questo tipo non corrisponde a un solo polinomio. Il punto di grado $2$ con $x = y = \omega$, dove $\omega^2 + \omega + 1 = 0$, è l'ideale $(x^2 + x + 1, y - x)$.
:::

::: example ex:mph-count-circle (La circonferenza sopra un campo con sette elementi)
Sia $X$ la circonferenza $x^2 + y^2 = 1$ sopra $\mathbb{F}_7$. Per il conteggio della @sec:fpr-opening ci sono $8$ soluzioni in $\mathbb{F}_7$, poiché lì $-1$ non è un quadrato. In $\mathbb{F}_{49}$ esiste un elemento $i$ con $i^2 = -1$. Lo stesso conteggio con le rette per $(-1, 0)$ dà $49 + 1 - 2 = 48$ soluzioni. Quindi $N_1 = 8$ e $N_2 = (48 - 8)/2 = 20$.
:::

Sopra $\mathbb{Z}$ i punti chiusi di $\mathbb{A}^1_{\mathbb{Z}}$ sono gli ideali $(p, g)$ con $g$ irriducibile modulo $p$. Tutti i campi residui sono finiti. Per un dato numero $q$ solo un numero finito di punti chiusi ha campo residuo con $q$ elementi (@exr:mph-finitely-many-points). Quindi possiamo formare un prodotto su tutti i punti chiusi, un fattore per ciascuno. Per $\operatorname{Spec}\mathbb{Z}$ questo porta alla funzione zeta di Riemann.

::: check chk:mph-closed-points
1. Trova $N_1$, $N_2$ e $N_3$ per la retta sopra $\mathbb{F}_3$.
2. Quali punti di $\operatorname{Spec}\mathbb{R}[x, y]/(x^2 + y^2 + 1)$ sono chiusi? Lo schema ha un punto con campo residuo $\mathbb{R}$?
3. Il punto $(2x - 1)$ di $\mathbb{A}^1_{\mathbb{Z}}$ ha campo residuo $\mathbb{Q}$. Dimostra direttamente che non è chiuso.
4. Sia $X = \operatorname{Spec}\mathbb{Z}_{(p)}[x]$. Trova un punto chiuso di $X$ la cui immagine in $\operatorname{Spec}\mathbb{Z}_{(p)}$ è il punto generico. Perché questo non contraddice la parte 4 della @prop:mph-closed-points?
:::
