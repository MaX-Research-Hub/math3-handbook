---
title: Esercizi
source: content/F3-set-theory/09-filters-clubs/exercises.md
source_hash: "061189c9"
translator: agent
reviewed_by: ""
---

::: exercise exr:club-which-filters {level=1}
Quali di queste famiglie di sottoinsiemi di $\omega$ sono filtri, quali sono ideali e quali né l'uno né l'altro? Per ogni filtro, di' se è principale.

1. Gli insiemi che contengono $3$.
2. Gli insiemi finiti.
3. Gli insiemi che contengono ogni multiplo di $10$.
4. Gli insiemi con almeno due elementi.
5. Gli insiemi il cui complementare ha al più tre elementi.
:::

::: exercise exr:club-three-point {level=1}
Sia $S = \{a, b, c\}$.

1. Elenca gli ultrafiltri su $S$. Quanti elementi ha ciascuno di essi e quali contengono $\{a, b\}$?
2. Dimostra che $\{\{a, b\}, \{a, c\}, \{b, c\}, \{a, b, c\}\}$ non è un filtro. Quale proprietà della @def:club-filter non vale?
3. Quanti filtri su $S$ contengono $\{a, b\}$?
:::

::: exercise exr:club-clubs-omega1 {level=1}
Quali di questi insiemi sono club in $\omega_1$? Giustifica ogni risposta.

1. $\{\alpha : \omega^\omega \le \alpha < \omega_1\}$.
2. $\{\omega \cdot \alpha + 1 : \alpha < \omega_1\}$.
3. Gli ordinali limite numerabili che non sono limiti di ordinali limite.
4. I numeri epsilon minori di $\omega_1$.
5. $\{\omega \cdot n : n \in \omega\} \cup \{\omega^2\}$.
:::

::: exercise exr:club-ultrafilter-char {level=2}
Sia $U$ un filtro su $S$.

1. Dimostra che $U$ è un ultrafiltro se e solo se, per ogni partizione di $S$ in un numero finito di insiemi disgiunti $A_1, \dots, A_k$, esattamente un $A_i$ appartiene a $U$.
2. Deduci il punto 3 della @prop:club-ultrafilter-char dal punto 1.
3. Dimostra che se $U$ è un ultrafiltro e $A \in U$, allora $\{B \cap A : B \in U\}$ è un ultrafiltro su $A$.
:::

::: exercise exr:club-finite-principal {level=2}
1. Dimostra che un filtro $F$ è principale se e solo se l'intersezione di tutti i suoi elementi appartiene a $F$.
2. Trova un filtro non principale su $\omega$ che non sia un ultrafiltro e che non sia il filtro di Fréchet.
3. Dimostra che un ultrafiltro non principale su $S$ contiene ogni sottoinsieme cofinito di $S$.
:::

::: exercise exr:club-two-clubs {level=2}
1. Dimostra, senza usare il @thm:club-club-filter, che l'intersezione di due club $C$ e $D$ in $\omega_1$ è un club. Scegli i punti $c_0 < d_0 < c_1 < d_1 < \dots$ alternatamente in $C$ e $D$.
2. Sia $C$ un club in $\omega_1$. Dimostra che l'insieme $C'$ degli ordinali limite $\alpha < \omega_1$ tali che $\sup(C \cap \alpha) = \alpha$ è un club, e che $C' \subseteq C$.
:::

::: exercise exr:club-stationary-unbounded {level=2}
Sia $\kappa$ un cardinale regolare più che numerabile.

1. Dimostra che ogni sottoinsieme stazionario di $\kappa$ è non limitato.
2. Dimostra che gli ordinali di cofinalità $\omega_1$ formano un insieme stazionario in $\omega_2$.
3. Deduci che il filtro dei club su $\omega_2$ non è un ultrafiltro.
:::

::: exercise exr:club-ultralimit {level=2}
Sia $U$ un ultrafiltro su $\omega$ e siano $(x_n)$ e $(y_n)$ successioni limitate di numeri reali.

1. Dimostra che $\lim_U (x_n + y_n) = \lim_U x_n + \lim_U y_n$ e $\lim_U (x_n y_n) = \lim_U x_n \cdot \lim_U y_n$.
2. Dimostra che se $x_n \le y_n$ per ogni $n$, allora $\lim_U x_n \le \lim_U y_n$.
3. Sia $U$ non principale. Dimostra che $\lim_U x_n = L$ ogni volta che $x_n \to L$ nel senso usuale, e trova una successione limitata il cui limite lungo $U$ dipende da $U$.
:::

::: exercise exr:club-count-filters {level=2 compute=true}
Usa il pacchetto `examples/F3/filter`.

1. Esegui l'@alg:club-filters e l'@alg:club-ultrafilters per $n \le 4$ e verifica i conteggi $2^n - 1$ e $n$.
2. Togli il criterio sulle intersezioni dall'@alg:club-filters. Quante famiglie trova ora il programma per $n = 0, 1, 2, 3, 4$?
3. Spiega il conteggio del punto 2 per $n = 2$ elencando le famiglie.
:::

::: exercise exr:club-ultrafilter-exists {level=3}
Dimostra di nuovo il @thm:club-ultrafilter-exists, usando il lemma di Tukey (@prop:cho-tukey) al posto del lemma di Zorn. Sia $\mathcal{T}$ l'insieme delle famiglie $\mathcal{B} \subseteq \mathcal{P}(S)$ tali che $F \cup \mathcal{B}$ ha la proprietà dell'intersezione finita. Dimostra che $\mathcal{T}$ ha carattere finito, e che un elemento massimale $\mathcal{B}$ di $\mathcal{T}$ è un ultrafiltro che contiene $F$.
:::

::: exercise exr:club-ramsey {level=3}
1. Dimostra il @thm:club-ramsey senza l'assioma della scelta. Costruisci insiemi infiniti $X_0 \supseteq X_1 \supseteq \dots$ e punti $h_k = \min X_k$, dove $X_{k+1}$ è un insieme infinito dei $m \in X_k$ con $m > h_k$ per cui $c(h_k, m)$ è costante. Poi usa i colori degli $h_k$.
2. Dimostra il teorema per colorazioni con $r$ colori, per ogni $r \ge 2$.
3. Deduci che ogni successione di numeri reali distinti ha una sottosuccessione monotona.
:::

::: exercise exr:club-fodor {level=3}
Sia $\kappa$ un cardinale regolare più che numerabile e sia $S \subseteq \kappa$ non stazionario. Dimostra che esiste una funzione regressiva $f$ su $S$ tale che $\{\alpha \in S : f(\alpha) = \gamma\}$ è limitato per ogni $\gamma$. Quindi vale il viceversa del @thm:club-fodor. Usa un club $C$ disgiunto da $S$ e poni $f(\alpha) = \sup(C \cap \alpha)$.
:::

::: exercise exr:club-ulam {level=3}
Sia $\lambda$ un cardinale infinito. Dimostra che non esiste un ultrafiltro non principale su $\lambda^+$ che contenga l'intersezione di ogni famiglia di al più $\lambda$ dei suoi elementi. Segui la dimostrazione del @thm:club-ulam, con le iniezioni $f_\beta : \beta \to \lambda$ per $\beta < \lambda^+$.
:::

::: exercise exr:club-tarski {level=4 source=tarski1930}
L'articolo di Tarski del 1930 ha per titolo «Un contributo alla teoria della misura» [@tarski1930]. Contiene la prima dimostrazione del lemma dell'ultrafiltro. Trova l'enunciato che corrisponde al @thm:club-ultrafilter-exists e scrivilo con le parole di questo capitolo. Quale forma dell'assioma della scelta usa la dimostrazione, e come si confronta con la dimostrazione che usa il lemma di Zorn?
:::

::: exercise exr:club-fodor-paper {level=4 source=fodor1956}
Leggi la nota di Fodor del 1956 sulle funzioni regressive [@fodor1956]. Scrivi il suo teorema principale con le parole di questo capitolo. Come si confronta la sua ipotesi sull'insieme con «stazionario», e come si confronta la sua dimostrazione con quella del @thm:club-fodor tramite intersezione diagonale?
:::

::: exercise exr:club-ulam-paper {level=4 source=ulam1930}
Leggi l'articolo di Ulam del 1930 sulla misura nella teoria degli insiemi in generale [@ulam1930]. Trova la matrice del @thm:club-ulam e la conclusione che trae per gli insiemi di grandezza $\aleph_1$. Quale ipotesi pone sulla misura, e prende in considerazione misure con valori diversi da $0$ e $1$?
:::

::: exercise exr:club-ramsey-paper {level=4 source=ramsey1930}
Leggi il lemma sulle colorazioni nell'articolo di Ramsey «On a problem of formal logic» [@ramsey1930]. Enuncia la sua forma infinita e la sua forma finita. In che modo la forma infinita differisce dal @thm:club-ramsey, e perché Ramsey aveva bisogno del teorema per una questione di logica?
:::
