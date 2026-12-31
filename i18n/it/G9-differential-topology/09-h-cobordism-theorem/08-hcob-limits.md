---
title: I limiti del teorema
source: content/G9-differential-topology/09-h-cobordism-theorem/08-hcob-limits.md
source_hash: "90f8b41e"
translator: agent
reviewed_by: ""
---

Il @thm:hcob-h-cobordism ha due ipotesi forti: i gruppi fondamentali sono banali e la dimensione è almeno $6$. Che cosa resta senza di esse? Questa sezione riporta ciò che si sa. I suoi teoremi principali hanno dimostrazioni lunghe che non riportiamo, e le fonti sono indicate.

## Due varietà h-cobordanti e diverse

Gli [[lens-space|spazi lenticolari]] $L(7, 1)$ e $L(7, 2)$ hanno tutti e due gruppo fondamentale $\mathbb{Z}/7$ (@prop:covr-lens). Sono omotopicamente equivalenti, poiché $2 \equiv 3^2 \bmod 7$, e non sono omeomorfi [@milnor1966].

::: theorem thm:hcob-milnor-lens (Milnor) {lean="none: Mathlib has no lens spaces and no cobordism relation"}
Le varietà chiuse di dimensione 7 $L(7, 1) \times S^4$ e $L(7, 2) \times S^4$ sono h-cobordanti e non sono diffeomorfe.
:::

La fonte è [@milnor1961b]. Quindi un h-cobordismo $W$ di dimensione $8$ fra di esse non è un cilindro. Che cosa dice il nostro teorema a questo proposito? Il rivestimento universale $\widetilde{W}$ è compatto, poiché il gruppo ha $7$ elementi. Ha dimensione $8$. L'inclusione $V \to W$ è un'equivalenza omotopica, quindi la parte di $\widetilde{W}$ sopra $V$ è il rivestimento universale $S^3 \times S^4$ di $V$. Lo stesso vale per $V'$. Perciò $\widetilde{W}$ è un h-cobordismo con gruppi fondamentali banali e, per il @thm:hcob-h-cobordism,
$$ \widetilde{W} \cong S^3 \times S^4 \times [0, 1] . $$ {#eq:hcob-cover-cylinder}
Quindi $W$ è un quoziente di un cilindro per sette simmetrie. Ma nessun diffeomorfismo come nell'@eq:hcob-cover-cylinder trasforma queste simmetrie in applicazioni che rispettino l'altezza $t \in [0, 1]$. Altrimenti $W$ sarebbe un cilindro.

## L'ostacolo

*Questa parte può aspettare una seconda lettura.* Che cosa va storto nella dimostrazione quando $\pi = \pi_1(W)$ non è banale? Sia $W$ un h-cobordismo da $V$ a $V'$ e solleva tutti i manici al rivestimento universale $\widetilde{W}$. Sopra ogni manico ci sono le traslate di un sollevamento per gli elementi $g \in \pi$. Così il complesso di catene dei manici di $\widetilde{W}$ è fatto di moduli liberi sull'*anello di gruppo*
$$ \mathbb{Z}[\pi] = \Bigl\{ \sum_g a_g g \ :\ a_g \in \mathbb{Z}, \text{ quasi tutti } 0 \Bigr\} , $$ {#eq:hcob-group-ring}
con un elemento di base per ogni manico di $W$. Le sue matrici hanno elementi in $\mathbb{Z}[\pi]$, e il coefficiente di $g$ conta i punti in cui la sfera di attaccamento incontra un sollevamento della sfera di cintura con l'etichetta $g$.

Gli argomenti della @sec:hcob-whitney funzionano per ogni etichetta. Due punti di segno opposto con *la stessa* $g$ hanno fra di loro un laccio banale in $W$, quindi esiste un disco di Whitney. Un manico può scorrere sopra la traslata di un altro manico per $g$. Perciò possiamo aggiungere a un'altra colonna un multiplo $\pm g$ di una colonna. Un'altra libertà è la scelta del sollevamento: moltiplica una colonna o una riga per $\pm g$. Alla fine restano due indici, e la matrice $D$ fra di essi è invertibile su $\mathbb{Z}[\pi]$. Le nostre mosse la trasformano nella matrice identità?

Su $\mathbb{Z}$ la risposta è sì (@lem:hcob-elementary). Su $\mathbb{Z}[\pi]$ può essere no. L'ostacolo è un elemento di un gruppo. Consideriamo tutte le matrici invertibili su $\mathbb{Z}[\pi]$ di tutte le dimensioni, dove $A$ conta quanto $\begin{pmatrix} A & 0 \\ 0 & 1 \end{pmatrix}$. Questo è ciò che una coppia standard di manici fa a una matrice. Il *gruppo di Whitehead* $\operatorname{Wh}(\pi)$ è il quoziente di questo gruppo per il sottogruppo generato dalle matrici elementari e dalle matrici $1 \times 1$ $(\pm g)$. È abeliano [@milnor1966]. La *torsione* $\tau(W, V) \in \operatorname{Wh}(\pi)$ di un h-cobordismo i cui manici hanno solo due indici vicini è la classe di $D$ o della sua inversa, secondo la parità dell'indice.

::: theorem thm:hcob-s-cobordism (Il teorema dell'h-cobordismo semplice di Barden, Mazur e Stallings) {lean="none: Mathlib has no Whitehead group and no handle decompositions"}
Sia $V$ una varietà chiusa connessa di dimensione almeno $5$ con gruppo fondamentale $\pi$.

1. Sia $W$ un h-cobordismo da $V$ a $V'$. Esiste un diffeomorfismo $W \to V \times [0, 1]$ che manda ogni $x \in V$ in $(x, 0)$ esattamente quando $\tau(W, V) = 0$.
2. Ogni elemento di $\operatorname{Wh}(\pi)$ è la torsione di un h-cobordismo da $V$.
:::

Per la dimostrazione vedi [@kervaire1965; @milnor1966]. Per $\pi = 1$ la parte 1 è il nostro teorema, poiché $\operatorname{Wh}(1) = 0$ per il @lem:hcob-elementary. Ora consideriamo un gruppo che non è $0$.

::: example ex:hcob-unit (Un'unità che non è un segno per un elemento)
Sia $\pi = \mathbb{Z}/5$ con generatore $t$. In $\mathbb{Z}[\pi]$ abbiamo $t^3 = t^{-2}$ e
$$ (t + t^{-1} - 1)(t^2 + t^{-2} - 1) = t^3 + t^{-1} + t + t^{-3} - t - t^{-1} - t^2 - t^{-2} + 1 = 1 . $$ {#eq:hcob-unit}
Quindi la matrice $1 \times 1$ $u = (t + t^{-1} - 1)$ è invertibile. La sua classe in $\operatorname{Wh}(\mathbb{Z}/5)$ non è $0$. Per vederlo poni $\zeta = e^{2\pi i/5}$ al posto di $t$ in tutti gli elementi di una matrice e prendi il valore assoluto del suo determinante. Questo dà un omomorfismo dalle matrici invertibili ai numeri reali positivi. Le matrici elementari vanno in $1$, e lo stesso vale per le matrici $(\pm t^k)$. Invece $u$ va in $|2\cos 72^\circ - 1| \approx 0.382$. Per la parte 2 del @thm:hcob-s-cobordism esiste un h-cobordismo di dimensione $6$ con questa torsione su ogni varietà connessa chiusa di dimensione 5 con gruppo $\mathbb{Z}/5$. Non è un cilindro.
:::

## Dimensioni piccole

Ora supponi che tutti i gruppi siano banali. Per quali dimensioni $n$ di $W$ ogni h-cobordismo semplicemente connesso con estremi semplicemente connessi è un cilindro?

| $n = \dim W$ | Diffeomorfo a un cilindro? | Motivo |
| --- | --- | --- |
| $1$ | sì | $W$ è un intervallo |
| $2$ | non esiste un $W$ di questo tipo | ogni 1-varietà chiusa non vuota contiene una circonferenza |
| $3$ | sì | $V \cong S^2$, e la congettura di Poincaré in dimensione $3$ [@perelman2002] |
| $4$ | aperto | $V \cong S^3$, e non si conosce una dimostrazione con revisione che stabilisca se ogni 4-sfera di omotopia sia diffeomorfa a $S^4$ (vedi le note) |
| $5$ | no | una coppia di 4-varietà [@donaldson1987] |
| $\geq 6$ | sì | @thm:hcob-h-cobordism |

Per $n = 3$ incolla una palla a ogni estremo di $W$. Il risultato è una 3-varietà chiusa semplicemente connessa, quindi è $S^3$. Per il teorema del disco (@thm:tubn-disc) il complementare di due dischi disgiunti in $S^3$ è sempre la stessa varietà a meno di diffeomorfismo, e $W$ è un cilindro.

La dimensione $5$ è la più sorprendente. I livelli fra i manici hanno dimensione $4$. Un disco di Whitney è un'applicazione di un disco di dimensione $2$ in una varietà di dimensione $4$. In posizione generale ha ancora punti doppi isolati, e il @lem:hcob-disc-exists non vale. Si possono eliminare in altro modo?

::: theorem thm:hcob-freedman-donaldson (Freedman, Donaldson) {lean="none: Mathlib has no cobordism relation"}
1. Sia $W$ un h-cobordismo semplicemente connesso di dimensione $5$ con estremi semplicemente connessi. Allora $W$ è omeomorfo a $V \times [0, 1]$.
2. Esistono 4-varietà lisce chiuse e semplicemente connesse $V$ e $V'$ che sono h-cobordanti e non diffeomorfe.
:::

La parte 1 è in [@freedman1982]. Freedman inserisce un nuovo disco in ogni punto doppio, poi dischi nei punti doppi dei nuovi dischi, e così via senza fine. Il limite è un disco per la topologia, ma non è liscio. La parte 2 è in [@donaldson1987]. Donaldson usa un'equazione differenziale su una 4-varietà, e le sue soluzioni vedono la struttura liscia. Insieme, le due parti dicono che $V$ e $V'$ sono omeomorfe e non diffeomorfe. Quindi in dimensione $4$ le varietà lisce e le varietà topologiche sono molto distanti, anche quando i gruppi sono banali.

::: pitfall pit:hcob-five (Dimensione di che cosa?)
Il numero $6$ nel teorema è la dimensione del cobordismo. Le varietà $V$ e $V'$ hanno dimensione almeno $5$. Una frase come «il teorema è falso in dimensione $4$» riguarda $V$ e significa lo stesso che «è falso per $\dim W = 5$».
:::

::: check chk:hcob-limits
1. Sia $V$ chiusa e connessa con $\dim V \geq 5$, e sia $\pi_1(V)$ un gruppo con $\operatorname{Wh}(\pi_1(V)) = 0$. Che cosa sai sugli h-cobordismi da $V$?
2. Perché $\operatorname{Wh}(1) = 0$?
3. Supponi che ogni 4-sfera di omotopia sia diffeomorfa a $S^4$. Dimostra che allora la risposta nella riga $n = 4$ è «sì».
:::
