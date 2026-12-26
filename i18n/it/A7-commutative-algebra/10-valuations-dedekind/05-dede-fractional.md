---
title: Ideali frazionari e scomposizione
source: content/A7-commutative-algebra/10-valuations-dedekind/05-dede-fractional.md
source_hash: "e58afde0"
translator: agent
reviewed_by: ""
---

Per scomporre gli ideali vogliamo poter dividere per un ideale. Un quoziente come $\tfrac12 P$ non sta più nell'anello, quindi ammettiamo i denominatori. In questa sezione $A$ è un dominio con campo delle frazioni $K$.

::: definition def:dede-fractional (Ideale frazionario)
Un **ideale frazionario** di $A$ è un $A$-sottomodulo $I$ di $K$ tale che $aI \subseteq A$ per un certo $a \in A$ non nullo. È principale quando $I = \alpha A$ per un certo $\alpha \in K$.
:::

::: lean def:dede-fractional
:::

Un ideale di $A$ è un ideale frazionario, con $a = 1$. Un $A$-sottomodulo di $K$ finitamente generato è un ideale frazionario: basta prendere un denominatore comune. Se $A$ è noetheriano, vale il viceversa, poiché $I \cong aI$ è un ideale di $A$. Il prodotto $IJ$ è l'insieme delle somme finite di prodotti $\alpha\beta$ con $\alpha \in I$ e $\beta \in J$. Prodotti, somme e intersezioni di ideali frazionari sono ancora ideali frazionari.

::: definition def:dede-invertible (Ideale invertibile)
Un ideale frazionario $I$ è un **ideale invertibile** quando esiste un ideale frazionario $J$ tale che $IJ = A$.
:::

::: lean def:dede-invertible
:::

Per un ideale frazionario $I$ non nullo poniamo
$$ I^{-1} = \{\beta \in K : \beta I \subseteq A\} . $$ {#eq:dede-inverse}
Si tratta di un ideale frazionario, perché $\alpha I^{-1} \subseteq A$ per ogni $\alpha \in I$ non nullo, e un multiplo opportuno di $\alpha$ è un elemento non nullo di $A \cap I$. Si ha sempre $II^{-1} \subseteq A$. Se $IJ = A$, allora $J = I^{-1}$: abbiamo $J \subseteq I^{-1}$, e $I^{-1} = I^{-1}IJ \subseteq AJ = J$. Per esempio in $\mathbb{Z}[\sqrt{-5}]$ l'equazione $P^2 = (2)$ dà $P^{-1} = \tfrac12 P$.

::: lemma lem:dede-invertible (Gli ideali invertibili sono finitamente generati e proiettivi)
Sia $I$ un ideale frazionario invertibile di $A$. Allora $I$ è un $A$-modulo proiettivo finitamente generato.
:::

::: proof
Poiché $1 \in II^{-1}$, esistono $\alpha_i \in I$ e $\beta_i \in I^{-1}$ tali che $\alpha_1\beta_1 + \dots + \alpha_n\beta_n = 1$. Per $\alpha \in I$ si ha $\alpha = \sum_i (\alpha\beta_i)\alpha_i$ con $\alpha\beta_i \in A$. Quindi gli $\alpha_i$ generano $I$. Le applicazioni $I \to A^n$, $\alpha \mapsto (\alpha\beta_i)_i$, e $A^n \to I$, $(c_i)_i \mapsto \sum_i c_i\alpha_i$, composte danno l'identità di $I$. Dunque $I$ è un addendo diretto di $A^n$ ed è proiettivo (@thm:proj-equivalent).
:::

::: lean lem:dede-invertible
:::

Viceversa, un ideale frazionario $I$ non nullo e proiettivo è invertibile. Ogni omomorfismo $f \colon I \to A$ è la moltiplicazione per un elemento di $I^{-1}$, poiché $f(\alpha)/\alpha$ è lo stesso per ogni $\alpha \in I$ non nullo. Così una base duale (@exr:proj-dual-basis) dà $\alpha_i \in I$ e $\beta_i \in I^{-1}$ con $\sum_i \alpha_i\beta_i = 1$.

::: theorem thm:dede-invertible (Domini di Dedekind tramite ideali invertibili)
Un dominio $A$ è un dominio di Dedekind se e solo se ogni ideale frazionario non nullo di $A$ è invertibile.
:::

::: proof
*Dedekind implica invertibile.* Sia $I \ne 0$ un ideale frazionario. Poiché $A$ è noetheriano, $I$ è generato da certi $\alpha_1, \dots, \alpha_n$, che possiamo supporre non nulli. Supponiamo che l'ideale $II^{-1}$ non sia $A$. Allora è contenuto in un ideale massimale $\mathfrak{m}$, e $\mathfrak{m} \ne 0$ poiché $II^{-1} \ne 0$. Dunque $A_{\mathfrak{m}}$ è un DVR per la @prop:dede-local. Ordiniamo i generatori in modo che $v_{\mathfrak{m}}(\alpha_1)$ sia il valore minimo. Allora $\alpha_i/\alpha_1 \in A_{\mathfrak{m}}$ per ogni $i$. Con un denominatore comune, $\alpha_i/\alpha_1 = a_i/s$ con $a_i \in A$ e $s \in A \setminus \mathfrak{m}$. Quindi $(s/\alpha_1)\alpha_i = a_i \in A$ per ogni $i$, cioè $s/\alpha_1 \in I^{-1}$. Dunque $s = \alpha_1 \cdot (s/\alpha_1) \in II^{-1} \subseteq \mathfrak{m}$, una contraddizione.

*Invertibile implica Dedekind.* Ogni ideale non nullo è finitamente generato per il @lem:dede-invertible, quindi $A$ è noetheriano.

Sia $\alpha \in K$ intero su $A$. Allora $I = A[\alpha]$ è un $A$-modulo finitamente generato, quindi è un ideale frazionario non nullo, e $I^2 = I$ poiché è un anello. Moltiplicando per $I^{-1}$ si ottiene $I = A$. Dunque $\alpha \in A$ e $A$ è integralmente chiuso.

Sia $\mathfrak{p}$ un primo non nullo e $\mathfrak{m} \supseteq \mathfrak{p}$ un ideale massimale. Allora $J = \mathfrak{m}^{-1}\mathfrak{p} \subseteq \mathfrak{m}^{-1}\mathfrak{m} = A$ è un ideale, e $\mathfrak{p} = \mathfrak{m}J$. Poiché $\mathfrak{p}$ è primo, $\mathfrak{m} \subseteq \mathfrak{p}$ oppure $J \subseteq \mathfrak{p}$. Nel secondo caso $\mathfrak{m}^{-1}\mathfrak{p} \subseteq \mathfrak{p}$, e moltiplicando per $\mathfrak{p}^{-1}$ si ottiene $\mathfrak{m}^{-1} \subseteq A$. Allora $A = \mathfrak{m}\mathfrak{m}^{-1} \subseteq \mathfrak{m}$, il che è falso. Dunque $\mathfrak{p} = \mathfrak{m}$ è massimale e $\dim A \le 1$.
:::

::: lean thm:dede-invertible
:::

Quindi gli ideali frazionari non nulli di un dominio di Dedekind formano un gruppo abeliano rispetto alla moltiplicazione. In questo gruppo contenere equivale a dividere: per ideali non nulli $I \subseteq J$ si ha $I = JC$ con l'ideale $C = J^{-1}I \subseteq A$.

## Fattorizzazione unica degli ideali

::: theorem thm:dede-factorization (Fattorizzazione unica degli ideali)
Sia $A$ un dominio di Dedekind.

1. Ogni ideale non nullo di $A$ è un prodotto $\mathfrak{p}_1 \cdots \mathfrak{p}_r$ di primi non nulli con $r \ge 0$, e i fattori sono unici a meno dell'ordine.
2. Ogni ideale frazionario non nullo è $I = \prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$, un prodotto esteso ai primi non nulli, con $n_{\mathfrak{p}} \in \mathbb{Z}$ unici, quasi tutti nulli. Qui $n_{\mathfrak{p}} = v_{\mathfrak{p}}(I)$, dove
$$ v_{\mathfrak{p}}(I) = \min\{v_{\mathfrak{p}}(\alpha) : \alpha \in I, \ \alpha \ne 0\} . $$ {#eq:dede-ideal-valuation}
:::

::: lean thm:dede-factorization
:::

Il prodotto vuoto è $A$. Per un campo, $A$ è l'unico ideale frazionario non nullo, e il teorema non dice altro.

::: proof
1. *Esistenza.* Supponiamo che un ideale non nullo non sia un prodotto di questo tipo. Poiché $A$ è noetheriano, tra gli ideali di questo genere ce n'è uno massimale, $I$. Siccome $A$ è il prodotto vuoto, $I \ne A$, quindi $I \subseteq \mathfrak{m}$ per un ideale massimale $\mathfrak{m} \ne 0$. Allora $I \subseteq \mathfrak{m}^{-1}I \subseteq A$. Se $\mathfrak{m}^{-1}I = I$, moltiplicando per $I^{-1}\mathfrak{m}$ si ottiene $A = \mathfrak{m}$, il che è falso. Quindi $\mathfrak{m}^{-1}I$ è più grande di $I$, ed è un prodotto di primi non nulli. Allora lo è anche $I = \mathfrak{m} \cdot \mathfrak{m}^{-1}I$, una contraddizione.

   *Unicità.* Sia $\mathfrak{p}_1 \cdots \mathfrak{p}_r = \mathfrak{q}_1 \cdots \mathfrak{q}_s$. Se $r = 0$, il prodotto è $A$, quindi $s = 0$. Se $r > 0$, il prodotto non è $A$, quindi $s > 0$. Allora $\mathfrak{p}_1$ contiene $\mathfrak{q}_1 \cdots \mathfrak{q}_s$, quindi contiene un $\mathfrak{q}_j$. Entrambi sono massimali, quindi $\mathfrak{p}_1 = \mathfrak{q}_j$. Moltiplichiamo per $\mathfrak{p}_1^{-1}$ e usiamo l'induzione su $r$.

2. Scegliamo un $a \in A$ non nullo con $aI \subseteq A$. Allora $I = (aI)(a)^{-1}$ è un quoziente di due prodotti di primi, per il punto 1. Due espressioni di questo tipo per $I$ diventano due prodotti uguali come nel punto 1, dopo averle moltiplicate per uno stesso prodotto di primi. Quindi gli esponenti sono unici. Per la formula, localizziamo in $\mathfrak{p}$. Per un primo $\mathfrak{q} \ne \mathfrak{p}$, $\mathfrak{q} \not\subseteq \mathfrak{p}$, quindi $\mathfrak{q}A_{\mathfrak{p}} = A_{\mathfrak{p}}$. Dunque $IA_{\mathfrak{p}} = (\mathfrak{p}A_{\mathfrak{p}})^{n_{\mathfrak{p}}} = \{\alpha \in K : v_{\mathfrak{p}}(\alpha) \ge n_{\mathfrak{p}}\}$. Gli elementi di $I$ generano $IA_{\mathfrak{p}}$ su $A_{\mathfrak{p}}$, quindi il valore minimo su $I$ è $n_{\mathfrak{p}}$.
:::

Per un $\alpha \in K$ non nullo si ha $v_{\mathfrak{p}}(\alpha A) = v_{\mathfrak{p}}(\alpha)$, quindi $v_{\mathfrak{p}}(\alpha) \ne 0$ solo per un numero finito di $\mathfrak{p}$. Gli esponenti trasformano l'aritmetica degli ideali in quella dei numeri interi. Per ideali frazionari non nulli $I$ e $J$ e ogni primo non nullo $\mathfrak{p}$:
$$ v_{\mathfrak{p}}(IJ) = v_{\mathfrak{p}}(I) + v_{\mathfrak{p}}(J), \quad v_{\mathfrak{p}}(I + J) = \min(v_{\mathfrak{p}}(I), v_{\mathfrak{p}}(J)), \quad v_{\mathfrak{p}}(I \cap J) = \max(v_{\mathfrak{p}}(I), v_{\mathfrak{p}}(J)) . $$ {#eq:dede-exponents}
Inoltre $I \subseteq J$ vale esattamente quando $v_{\mathfrak{p}}(I) \ge v_{\mathfrak{p}}(J)$ per ogni $\mathfrak{p}$, poiché entrambe le condizioni dicono che $IJ^{-1}$ è un ideale di $A$. Le regole per $I + J$ e $I \cap J$ ne seguono, perché questi sono il più piccolo ideale frazionario che contiene $I$ e $J$ e il più grande contenuto in tutti e due.

In $\mathbb{Z}[\sqrt{-5}]$ il teorema spiega l'@eq:dede-six. L'ideale $(6)$ è $P^2QQ'$ in un solo modo, e la @fig:dede-factorization mostra come le due scomposizioni del numero $6$ raggruppino gli stessi quattro fattori.

::: figure fig:dede-factorization {fig=a7-dede-factorization width=0.8}
Due alberi per $(6)$ in $\mathbb{Z}[\sqrt{-5}]$. I quattro fattori primi $P, P, Q, Q'$ stanno al centro. Verso l'alto sono raggruppati come $(2) = P^2$ e $(3) = QQ'$. Verso il basso, sono raggruppati come $(1 + \sqrt{-5}) = PQ$ e $(1 - \sqrt{-5}) = PQ'$. Tutti e due i raggruppamenti arrivano a $(6)$.
:::

## Approssimazione e due generatori

::: proposition prop:dede-crt (Resti e valutazioni assegnati)
Sia $A$ un dominio di Dedekind e $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ primi non nulli distinti.

1. Per $a_i \in A$ e interi $n_i \ge 0$ esiste $a \in A$ con $a \equiv a_i \pmod{\mathfrak{p}_i^{n_i}}$ per ogni $i$.
2. Sia $I$ un ideale frazionario non nullo. Esiste un $\alpha \in I$ non nullo con $v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(I)$ per ogni $i$.
:::

::: proof
1. I $\mathfrak{p}_i$ sono ideali massimali distinti, quindi le potenze $\mathfrak{p}_i^{n_i}$ sono a due a due coprime (@lem:rcrt-coprime-product). Applichiamo il teorema cinese dei resti (@thm:rcrt-crt).
2. Moltiplicando $I$ per un elemento non nullo di $A$ possiamo supporre $I \subseteq A$. Aggiungiamo all'elenco i primi che dividono $I$, e poniamo $n_i = v_{\mathfrak{p}_i}(I)$. Se l'elenco è vuoto, allora $I = A$, e basta prendere $\alpha = 1$. Altrimenti scegliamo $a_i \in \mathfrak{p}_i^{n_i}$ con $a_i \notin \mathfrak{p}_i^{n_i + 1}$. Questo è possibile, poiché le due potenze sono diverse per la fattorizzazione unica. Per il punto 1 esiste $\alpha \in A$ con $\alpha \equiv a_i \pmod{\mathfrak{p}_i^{n_i + 1}}$ per ogni $i$. Allora $\alpha$ appartiene a $\mathfrak{p}_i^{n_i}$ ma non a $\mathfrak{p}_i^{n_i + 1}$, quindi $\alpha \ne 0$ e $v_{\mathfrak{p}_i}(\alpha) = n_i$. Per ogni altro primo $v_{\mathfrak{p}}(\alpha) \ge 0 = v_{\mathfrak{p}}(I)$. Quindi $\alpha A \subseteq I$.
:::

::: lean prop:dede-crt
:::

::: proposition prop:dede-two-generators (Due generatori)
Sia $A$ un dominio di Dedekind, $I$ un ideale frazionario non nullo e $\alpha \in I$ non nullo. Allora esiste $\beta \in I$ tale che $I = \alpha A + \beta A$.
:::

::: proof
Si ha $v_{\mathfrak{p}}(\alpha) \ne v_{\mathfrak{p}}(I)$ solo per un numero finito di primi $\mathfrak{p}$. Per la @prop:dede-crt esiste $\beta \in I$ con $v_{\mathfrak{p}}(\beta) = v_{\mathfrak{p}}(I)$ per ciascuno di essi. Per l'@eq:dede-exponents, $v_{\mathfrak{p}}(\alpha A + \beta A) = \min(v_{\mathfrak{p}}(\alpha), v_{\mathfrak{p}}(\beta)) = v_{\mathfrak{p}}(I)$ per ogni primo non nullo $\mathfrak{p}$. Quindi i due ideali sono uguali.
:::

::: lean prop:dede-two-generators
:::

Il primo generatore si può scegliere liberamente. Nella @fig:dede-two-generators è $3 \in Q$.

::: figure fig:dede-two-generators {fig=a7-dede-two-generators width=0.62}
L'ideale $Q = (3, 1 + \sqrt{-5})$ come reticolo di punti pieni, con i suoi due generatori indicati da frecce. I multipli di $3$ nell'anello sono cerchiati. Formano il reticolo $3\mathbb{Z}[\sqrt{-5}]$, di indice $3$ in $Q$, e il secondo generatore non vi appartiene.
:::

## Ideali come reticoli

Sia $d$ un intero non quadrato. Un ideale non nullo di $\mathbb{Z}[\sqrt d]$ è un sottoreticolo di $\mathbb{Z} \oplus \mathbb{Z}\sqrt d$ di indice finito. Per la @prop:snf-sublattice-count, dopo aver scambiato le due coordinate, ha una sola base $a$, $b + c\sqrt d$ con $a, c > 0$ e $0 \le b < a$, e il suo indice è $ac$. La indichiamo con $[a, b, c]$ e la chiamiamo *forma di Hermite* dell'ideale. Per esempio $P = [2, 1, 1]$, $Q = [3, 1, 1]$, $Q' = [3, 2, 1]$ e $(2) = [2, 0, 2]$. Il prodotto di due ideali è generato su $\mathbb{Z}$ dai quattro prodotti degli elementi di base, quindi il computer può verificare $P^2 = (2)$ con operazioni sulle righe.

::: algorithm alg:dede-lattice (Prodotti di ideali di $\mathbb{Z}[\sqrt d]$)
Ingressi: ideali non nulli $I$ e $J$ in forma di Hermite. Uscita: la forma di Hermite di $IJ$.

```go file=examples/A7/dedekind/dedekind.go region=product
w := []Elem{ // the products of the basis elements
    {i.A * j.A, 0},
    {i.A * j.B, i.A * j.C},
    {j.A * i.B, j.A * i.C},
    {i.B*j.B + d*i.C*j.C, i.B*j.C + i.C*j.B},
}
return hermite(w, d) // row operations give the Hermite form
```
:::

::: check chk:dede-fractional
1. Trova $Q^{-1}$ in $\mathbb{Z}[\sqrt{-5}]$ come multiplo di un ideale.
2. In $\mathbb{Z}$, scrivi l'ideale frazionario $\tfrac{12}{5}\mathbb{Z}$ come prodotto di potenze di primi.
3. Nel dominio $k[x, y]$, trova $I^{-1}$ per $I = (x, y)$. L'ideale $I$ è invertibile?
:::
