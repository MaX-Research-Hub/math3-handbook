---
title: Specializzazione
source: content/G13-schemes/06-separated-and-proper/04-vlc-specialization.md
source_hash: "b4f6d6b6"
translator: agent
reviewed_by: ""
---

## Punti che si specializzano in altri punti

I punti di uno schema non hanno tutti la stessa dimensione. Nel piano $\mathbb{A}^2_k$ il punto generico $\eta$ è denso. Il punto generico $\xi$ della retta $x = 0$ ha questa retta come chiusura, e l'origine $o$ è chiusa (@fig:vlc-specialization). Diciamo che $\eta$ si specializza in $\xi$, e $\xi$ in $o$. La Sezione 3.3 ha introdotto queste parole, e ora diventano uno strumento.

::: figure fig:vlc-specialization {fig=g13-vlc-specialization width=0.95}
Una catena di specializzazioni. Il punto generico $\eta$ del piano rappresenta tutta la superficie, il punto $\xi$ una curva in essa, e $o$ è un punto chiuso sulla curva. Sotto, i primi $(0) \subset (x) \subset (x, y)$ di $k[x, y]$. Un passo a destra è un passo verso una chiusura più piccola e un primo più grande.
:::

::: definition def:vlc-specialization (Specializzazione)
Sia $X$ uno schema e $x, y \in X$. Il punto $x$ è una **specializzazione** di $y$, e $y$ è una *generalizzazione* di $x$, se $x \in \overline{\{y\}}$. Un sottoinsieme $T$ di $X$ è *stabile per specializzazione* se con ogni punto contiene anche tutte le specializzazioni di quel punto.
:::

::: lean def:vlc-specialization
:::

In $\operatorname{Spec} A$ il primo $\mathfrak{q}$ è una specializzazione di $\mathfrak{p}$ esattamente quando $\mathfrak{p} \subseteq \mathfrak{q}$. Se $x$ appartiene a un aperto $U$, allora tutte le generalizzazioni di $x$ appartengono a $U$. Un'applicazione continua $f$ trasforma una specializzazione di $y$ in una specializzazione di $f(y)$.

Ogni chiuso è stabile per specializzazione. Il viceversa è falso. L'insieme di tutti i punti chiusi di $\mathbb{A}^1_k$ è stabile per specializzazione, ma non è chiuso. È l'immagine dell'unione disgiunta degli schemi $\operatorname{Spec}\kappa(x)$ su tutti i punti chiusi $x$. Questa unione non è quasicompatta, e il teorema seguente mostra che questa è la ragione.

::: theorem thm:vlc-closed-image (Immagini e specializzazione) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to Y$ un morfismo quasicompatto.

1. Ogni punto di $\overline{f(X)}$ è una specializzazione di un punto di $f(X)$.
2. L'insieme $f(X)$ è chiuso in $Y$ esattamente quando è stabile per specializzazione.
:::

::: proof
La parte 2 segue dalla parte 1. Per la parte 1 sia $y \in \overline{f(X)}$, e sia $V$ un aperto affine di $Y$ che contiene $y$. Allora $y$ appartiene alla chiusura di $f(X) \cap V$ in $V$. Possiamo quindi sostituire $Y$ con $V$ e $X$ con $f^{-1}(V)$, e supporre che $Y = \operatorname{Spec} A$ e che $X$ sia quasicompatto. Allora $X$ è un'unione finita di aperti affini $U_i$. Sostituisci $X$ con l'unione disgiunta degli $U_i$. Questo non cambia l'immagine. Un'unione disgiunta finita di schemi affini è affine, quindi $X = \operatorname{Spec} B$.

Sia $I$ il nucleo di $A \to B$. Se $a \in A$ si annulla su $f(X)$, la sua immagine in $B$ è nilpotente, quindi una potenza di $a$ sta in $I$. Quindi $\overline{f(X)} = V(I)$, e il primo $\mathfrak{p}$ di $y$ contiene $I$. Per la @prop:prsp-minimal-exist, applicata ad $A/I$, esiste un primo $\mathfrak{q}$ con $I \subseteq \mathfrak{q} \subseteq \mathfrak{p}$ che è minimale tra i primi che contengono $I$. Mostriamo che $\mathfrak{q} \in f(X)$. L'anello $A/I$ è un sottoanello di $B$. La localizzazione in $\mathfrak{q}$ è esatta, quindi $(A/I)_{\mathfrak{q}} \subseteq B_{\mathfrak{q}}$, e $B_{\mathfrak{q}} \ne 0$. Un primo di $B_{\mathfrak{q}}$ sta sopra un primo di $(A/I)_{\mathfrak{q}}$, e questo anello ha un solo primo. Quindi esiste un primo di $B$ sopra $\mathfrak{q}$.
:::

Con la struttura ridotta su un sottoinsieme chiuso, il teorema descrive le applicazioni chiuse.

::: corollary cor:vlc-closed-map (Le applicazioni chiuse sollevano le specializzazioni) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to Y$ un morfismo quasicompatto. Sono equivalenti:

1. $f(Z)$ è chiuso per ogni sottoinsieme chiuso $Z$ di $X$.
2. Per ogni $x \in X$ e ogni specializzazione $y'$ di $f(x)$ esiste una specializzazione $x'$ di $x$ tale che $f(x') = y'$.
:::

::: proof
Supponi che valga 1. L'insieme $f(\overline{\{x\}})$ è chiuso e contiene $f(x)$. Quindi contiene $y'$. Ora supponi che valga 2, e sia $Z$ un sottoinsieme chiuso, con la sua struttura ridotta (@prop:fpr-reduced). L'immersione chiusa $Z \to X$ è quasicompatta, quindi $Z \to Y$ è quasicompatto. Per 2 l'immagine di $Z$ è stabile per specializzazione, perché $Z$ contiene tutte le specializzazioni dei suoi punti. Per il @thm:vlc-closed-image essa è chiusa.
:::

## Ogni specializzazione proviene da un anello di valutazione

Sia $R$ un [[valuation-ring|anello di valutazione]] con campo delle frazioni $K$. È un dominio locale, quindi $\operatorname{Spec} R$ ha un punto generico e un punto chiuso, e il primo si specializza nel secondo. Un morfismo $\operatorname{Spec} R \to X$ li manda in due punti di $X$, il secondo dei quali è una specializzazione del primo. Ogni specializzazione in $X$ nasce in questo modo, e possiamo prescrivere il campo $K$. La @fig:vlc-domination mostra gli anelli che usiamo.

::: figure fig:vlc-domination {fig=g13-vlc-domination width=0.95}
A sinistra: un chiuso $Z$ con il suo punto generico $\eta$ e un punto $x$ su di esso. A destra: l'anello locale $A$ di $x$ su $Z$ sta nel campo $\kappa(\eta)$, e questo campo sta in $K$. L'anello di valutazione $R$ sta tra $A$ e $K$. Il suo ideale massimale interseca $A$ nell'ideale massimale di $A$.
:::

::: proposition prop:vlc-valuation (Specializzazioni e anelli di valutazione) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema, $\eta \in X$, e sia $x$ una specializzazione di $\eta$. Sia $\sigma : \kappa(\eta) \to K$ un omomorfismo in un campo $K$. Allora esistono un anello di valutazione $R$ di $K$ e un morfismo $h : \operatorname{Spec} R \to X$ tali che

1. la composizione $\operatorname{Spec} K \to \operatorname{Spec} R \to X$ è il morfismo della coppia $(\eta, \sigma)$;
2. $h$ manda il punto chiuso di $\operatorname{Spec} R$ in $x$.
:::

::: proof
Sia $Z = \overline{\{\eta\}}$ con la sua struttura ridotta. Questo è uno schema integro con punto generico $\eta$, e $x \in Z$. L'anello locale $A = \mathcal{O}_{Z,x}$ è un dominio locale con campo delle frazioni $\kappa(\eta)$. Quindi $\sigma$ immerge $A$ in $K$. Per il @thm:dede-existence esiste un anello di valutazione $R$ di $K$ che contiene $\sigma(A)$ e lo domina. Sia $h$ la composizione
$$ \operatorname{Spec} R \to \operatorname{Spec}\mathcal{O}_{Z,x} \to Z \to X . $$ {#eq:vlc-valuation}
Su $\operatorname{Spec} K$ è dato da $A \subseteq \kappa(\eta) \to K$, ed è la coppia $(\eta, \sigma)$. La controimmagine in $A$ dell'ideale massimale di $R$ è l'ideale massimale di $A$. Quindi il punto chiuso va nel punto chiuso di $\operatorname{Spec} A$, e poi in $x$.
:::

Lo schema $X$ può avere funzioni nilpotenti in $\eta$, e $\eta$ non è necessariamente il punto generico di una componente di $X$. Il sottoschema chiuso ridotto $Z$ elimina entrambe le difficoltà. Ammettiamo un campo $K$ più grande di $\kappa(\eta)$, perché nei criteri $K$ appartiene a un punto di un altro schema.

::: example ex:vlc-rank-two (Due passi in un anello di valutazione)
Sia $X = \mathbb{A}^2_k = \operatorname{Spec} k[x, y]$ e sia $v$ la valutazione su $K = k(x, y)$ dell'@ex:dede-lex. Il valore di un polinomio è la coppia $(i, j)$ più piccola nell'ordine lessicografico tale che $x^iy^j$ vi compaia. Sia $R$ l'anello di valutazione. Allora $k[x, y] \subset R$, perché tutte queste coppie sono almeno $(0, 0)$. L'anello $R$ ha i primi
$$ 0 \ \subset\ \mathfrak{p} = \{ \varphi : v(\varphi) = (i, j) \text{ con } i > 0 \text{, or } \varphi = 0 \} \ \subset\ \mathfrak{m} = \{ \varphi : v(\varphi) > (0, 0) \text{, or } \varphi = 0 \} . $$ {#eq:vlc-rank-two}
Un polinomio appartiene a $\mathfrak{p}$ quando $x$ compare in ognuno dei suoi termini, e appartiene a $\mathfrak{m}$ quando non ha termine costante. Quindi le intersezioni con $k[x, y]$ sono $0$, $(x)$ e $(x, y)$. Il morfismo $\operatorname{Spec} R \to \mathbb{A}^2_k$ percorre tutta la catena $\eta$, $\xi$, $o$ della @fig:vlc-specialization. Per un anello di valutazione discreta $\operatorname{Spec} R$ ha due punti, quindi mostra solo un passo.
:::

Sia $X$ localmente noetheriano, sia $x \ne \eta$, e sia $K$ un'estensione di tipo finito di $\kappa(\eta)$. Allora $R$ può essere scelto come anello di valutazione discreta. Il motivo è una forma più forte del @thm:dede-existence per i domini locali noetheriani [@stacksproject2026, Tag 00PH]. Non lo dimostriamo, e le nostre dimostrazioni non lo usano.

::: check chk:vlc-specialization
1. Elenca tutte le coppie $(\mathfrak{p}, \mathfrak{q})$ in $\operatorname{Spec}\mathbb{Z}$ tali che $\mathfrak{q}$ sia una specializzazione di $\mathfrak{p}$.
2. L'immagine di $\operatorname{Spec}\mathbb{Z}_{(3)} \to \operatorname{Spec}\mathbb{Z}$ è stabile per specializzazione? È chiusa?
3. Il morfismo $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ è quasicompatto. Verifica la parte 1 del @thm:vlc-closed-image in questo caso.
4. Sia $X = \mathbb{A}^1_k = \operatorname{Spec} k[t]$ con punto generico $\eta$. Sia $x$ il punto $0$, e sia $\sigma$ l'identità di $K = \kappa(\eta) = k(t)$. Quale anello di valutazione $R$ ottieni nella @prop:vlc-valuation?
:::
