---
title: Che cosa decidono le basi di Gröbner
source: content/A7-commutative-algebra/13-groebner-bases/08-grob-decide.md
source_hash: "e43fe383"
translator: agent
reviewed_by: ""
---

Con l'algoritmo di Buchberger, molte domande sugli ideali di $P$ diventano calcoli finiti. Per l'appartenenza c'è il @cor:grob-membership, e per l'uguaglianza di ideali il @thm:grob-reduced. In questa sezione aggiungiamo zeri, radicali e intersezioni, e poi ci chiediamo quanto costa un calcolo. Se i coefficienti dei polinomi dati appartengono a un sottocampo di $k$, come $\mathbb{Q}$ in $\mathbb{C}$, allora tutti i calcoli restano nel sottocampo.

## Gli zeri e il radicale

Siano $f_1, \dots, f_s \in P$. Per il Nullstellensatz (@cor:nlst-any-field) non hanno uno zero comune su $\overline{k}$ esattamente quando generano $P$, e questo avviene esattamente quando la loro base di Gröbner ridotta è $\{1\}$.

::: proposition prop:grob-radical-membership (Appartenenza al radicale)
Sia $I = (f_1, \dots, f_s)$ un ideale di $P$, sia $f \in P$ e sia $t$ una nuova variabile. Fissiamo un ordine monomiale qualsiasi su $P[t]$. Allora $f \in \operatorname{rad}(I)$ esattamente quando la base di Gröbner ridotta di $(f_1, \dots, f_s, 1 - tf)$ in $P[t]$ è $\{1\}$.
:::

::: proof
Per il trucco di Rabinowitsch (@lem:nlst-rabinowitsch), $f \in \operatorname{rad}(I)$ esattamente quando $1$ appartiene all'ideale $(f_1, \dots, f_s, 1 - tf)$ di $P[t]$. Un ideale è tutto l'anello esattamente quando la sua base di Gröbner ridotta è $\{1\}$.
:::

::: lean prop:grob-radical-membership
:::

La proposizione vale su ogni campo. Decide se $f$ si annulla su tutti gli zeri comuni di $f_1, \dots, f_s$ su $\overline{k}$.

*Certificati.* Se la base è $\{1\}$, esistono $g_i$ tali che $1 = \sum_i g_i f_i$. Per trovarli, annotiamo come ogni nuovo elemento si ottiene dai generatori. Prendiamo $f_1 = x^2$ e $f_2 = 1 - xy$ in ordine lessicografico. I primi due passi sono
$$ S(f_1, f_2) = y f_1 + x f_2 = x , \qquad S(x, f_2) = y \cdot x + f_2 = 1 . $$
Sostituiamo la prima equazione nella seconda:
$$ 1 = y^2 f_1 + (1 + xy) f_2 . $$
Questo è il certificato dell'@ex:nlst-degree per $d = 2$. Non serve nessuna limitazione superiore per il grado, quindi questo metodo sostituisce la ricerca dell'@alg:nlst-certificate. Leggiamo ora $y$ come la nuova variabile $t$. Allora lo stesso calcolo mostra che $x \in \operatorname{rad}((x^2))$.

## Le intersezioni e i quozienti

::: proposition prop:grob-intersection (Intersezione di ideali)
Siano $I = (f_1, \dots, f_s)$ e $J = (h_1, \dots, h_m)$ ideali di $P$, e sia $t$ una nuova variabile. Sia $U$ l'ideale di $P[t]$ generato da tutti i $t f_i$ e da tutti i $(1 - t) h_j$. Allora $I \cap J = U \cap P$.
:::

::: proof
Sia $f \in I \cap J$. Allora $tf$ e $(1 - t)f$ appartengono a $U$, e così pure la loro somma $f$.

Viceversa, sia $f \in U \cap P$, quindi $f = \sum_i a_i t f_i + \sum_j b_j (1 - t) h_j$ con $a_i, b_j \in P[t]$. Poiché $f$ non contiene $t$, si può sostituire qualsiasi valore per $t$. Per $t = 1$ si ottiene $f = \sum_i a_i(1) f_i \in I$, e per $t = 0$ si ottiene $f = \sum_j b_j(0) h_j \in J$.
:::

::: lean prop:grob-intersection
:::

Quindi una base di Gröbner di $U$ in ordine lessicografico, con $t$ come variabile maggiore, dà una base di Gröbner di $I \cap J$, per il @thm:grob-elimination. Per $I = (x)$ e $J = (x^2, y)$ in $k[x, y]$, la base ridotta di $U = (tx, (1 - t)x^2, (1 - t)y)$ in ordine lessicografico con $t > x > y$ è
$$ tx, \qquad ty - y, \qquad x^2, \qquad xy . $$
Quindi $(x) \cap (x^2, y) = (x^2, xy)$, una decomposizione primaria del Capitolo 4. Per $f \ne 0$ il quoziente $(I : f)$ si ricava da $I \cap (f)$, dividendo i generatori per $f$ (@exr:grob-quotient).

## Il costo

Il @thm:grob-algorithm non dà una limitazione per il numero di passi, e la base può essere molto più grande dei dati di partenza. In ordine lessicografico, nell'@exr:grob-mayr-meyer ci sono generatori di grado $d$ la cui base contiene un elemento di grado $d^{n - 1}$. La limitazione generale di Hermann per l'appartenenza è doppiamente esponenziale in $n$: per i certificati l'abbiamo vista nell'@eq:nlst-hermann.

Un metodo migliore può evitarlo? La risposta negativa si deve a Mayr e Meyer [@mayrmeyer1982]. Per interi $n, d \ge 2$ hanno costruito un ideale con generatori di grado al più $cd$ in al più $cn$ variabili, con una costante $c$. Un certo elemento dell'ideale è una combinazione dei generatori solo con coefficienti di grado doppiamente esponenziale in $n$. Enunciamo questo risultato come lo riporta [@swanson2003], e non lo dimostriamo. Quindi l'appartenenza è decidibile, ma nessun algoritmo può scrivere in fretta i coefficienti in tutti i casi. Molti ideali di uso pratico sono lontani da questo caso peggiore. Una buona scelta dell'ordine aiuta, e grevlex dà spesso basi piccole.

La @fig:grob-map mostra come le parti del capitolo dipendono l'una dall'altra.

::: figure fig:grob-map {fig=a7-grob-map width=0.85}
La mappa del capitolo. Ogni freccia indica che una parte è usata nella successiva. Gli ordini e la divisione conducono alle basi di Gröbner, e l'algoritmo di Buchberger le calcola. Le due file inferiori elencano ciò che queste basi decidono.
:::

::: check chk:grob-decide
1. L'elemento $x + y$ appartiene a $\operatorname{rad}((x^2, y^3))$? Quale base di Gröbner lo decide, e quale potenza di $x + y$ lo mostra a mano?
2. $x^2 + 1$ e $x^2 + y^2$ hanno uno zero comune in $\mathbb{R}^2$? La base di Gröbner ridotta di $(x^2 + 1, x^2 + y^2)$ in $\mathbb{R}[x, y]$ è uguale a $\{1\}$?
3. Calcola $(x) \cap (y)$ in $k[x, y]$ con la @prop:grob-intersection.
:::
