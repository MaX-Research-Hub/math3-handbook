---
title: La dimostrazione
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/02-asum-proof.md
source_hash: "dcce893c"
translator: agent
reviewed_by: ""
---

In questa sezione dimostriamo la somma degli angoli per ogni triangolo, con un motivo per ogni passo. Poi ne ricaviamo cinque risultati brevi.

## La somma degli angoli di un triangolo

Un triangolo $ABC$ ha tre angoli: $\angle CAB$ in $A$, $\angle ABC$ in $B$ e $\angle BCA$ in $C$. Quando in figura non c'è nessun altro angolo in un vertice, li indichiamo con $\angle A$, $\angle B$ e $\angle C$.

::: definition def:asum-angle-sum (Somma degli angoli di un triangolo)
La **somma degli angoli di un triangolo** è la somma delle misure dei suoi tre angoli.
:::

::: theorem thm:asum-triangle-sum (Somma degli angoli di un triangolo)
In ogni triangolo $ABC$,
$$\angle A + \angle B + \angle C = 180^\circ.$$
:::

::: proof
Siano gli angoli del triangolo $a$ in $A$, $b$ in $B$ e $c$ in $C$, come nella @fig:asum-proof. Il punto $C$ non sta sulla retta $AB$. Quindi per il @thm:apl-one-parallel esiste esattamente una retta $l$ per $C$ parallela ad $AB$. Scegliamo un punto $D$ di $l$ dalla parte di $A$ rispetto a $C$, e un punto $E$ di $l$ dalla parte di $B$.

La retta $AC$ è una trasversale delle rette parallele $l$ e $AB$. Gli angoli $\angle DCA$ e $\angle CAB$ stanno tra le rette parallele, da parti opposte di $AC$. Quindi sono angoli alterni interni, e $\angle DCA = a$ per il @thm:apl-alternate.

Allo stesso modo, $BC$ è una trasversale di $l$ e $AB$, e gli angoli $\angle ECB$ e $\angle CBA$ sono alterni interni. Quindi $\angle ECB = b$.

In $C$, i tre angoli $\angle DCA$, $\angle ACB$ e $\angle BCE$ stanno affiancati sulla retta $l$, e insieme riempiono l'angolo piatto $\angle DCE$. Quindi per la @prop:prot-on-a-line,
$$a + c + b = 180^\circ.$$
Non abbiamo usato le misure di questo triangolo, quindi la dimostrazione vale per ogni triangolo.
:::

::: figure fig:asum-proof {fig=s12-asum-proof width=0.65}
La retta $l$ per $C$ è parallela ad $AB$. L'angolo $a$ in $A$ è alterno interno all'angolo $a$ in $C$, e l'angolo $b$ in $B$ è alterno interno all'angolo $b$ in $C$. In $C$ gli angoli $a$, $c$ e $b$ riempiono un angolo piatto.
:::

La retta $l$ non fa parte del triangolo. L'abbiamo disegnata per far funzionare la dimostrazione. È una retta ausiliaria, come la retta $k$ nell'@ex:apl-zigzag. Molte dimostrazioni in geometria iniziano con una buona retta ausiliaria.

Guarda che cosa ha usato la dimostrazione: la parallela per un punto, gli angoli alterni interni uguali e gli angoli su una retta. Ognuno di questi è dimostrato nel Capitolo 1 o visto in S7 a partire dal fatto fondamentale delle rette parallele. Quindi la somma degli angoli dipende dal fatto fondamentale. Per questo non vale su una sfera, dove non ci sono rette parallele.

## Cinque risultati dalla somma degli angoli

Un risultato che segue da un teorema in poche righe è un corollario.

::: corollary cor:asum-third-angle (Il terzo angolo)
Se due angoli di un triangolo sono $x$ e $y$, il terzo angolo è $180^\circ - x - y$. Quindi se due angoli di un triangolo sono uguali a due angoli di un secondo triangolo, anche i terzi angoli sono uguali.
:::

::: proof
I tre angoli hanno somma $180^\circ$, quindi il terzo angolo è $180^\circ - x - y$. In entrambi i triangoli questo numero è lo stesso.
:::

Il Capitolo 6 usa la seconda frase per i triangoli della stessa forma.

::: corollary cor:asum-right-triangle (Gli angoli di un triangolo rettangolo)
In un triangolo rettangolo, i due angoli che non sono retti sono acuti, e sono complementari.
:::

::: proof
Gli altri due angoli hanno somma $180^\circ - 90^\circ = 90^\circ$. Quindi sono [[complementary-angles|complementari]], e ciascuno di essi è minore di $90^\circ$.
:::

::: corollary cor:asum-one-large (Al massimo un angolo grande)
Un triangolo ha al massimo un angolo che è retto o ottuso. Gli altri due angoli sono acuti.
:::

::: proof
Supponiamo che due angoli di un triangolo siano ciascuno di $90^\circ$ o più. Questi due hanno somma $180^\circ$ o più. Allora il terzo angolo è di $0^\circ$ o meno, e un triangolo non ha angoli del genere. Quindi al massimo un angolo è di $90^\circ$ o più, e gli altri due sono minori di $90^\circ$.
:::

::: corollary cor:asum-sixty (Tre angoli uguali)
Se i tre angoli di un triangolo sono uguali, ciascuno di essi è di $60^\circ$. In particolare, ogni angolo di un triangolo equilatero è di $60^\circ$.
:::

::: proof
Tre angoli uguali $x$ hanno somma $3x = 180^\circ$, quindi $x = 60^\circ$. In S7, la piega di un triangolo isoscele ha mostrato che i suoi angoli alla base sono uguali (@prop:shp-iso-base). Un triangolo equilatero è isoscele in due modi, quindi i suoi tre angoli sono uguali.
:::

La piega di S7 è un'esperienza, non una dimostrazione. Il Capitolo 5 usa i triangoli congruenti per dimostrare che gli angoli alla base di un triangolo isoscele sono uguali (@thm:cng-base-angles). Da quel momento la seconda frase del @cor:asum-sixty si basa solo su dimostrazioni.

::: corollary cor:asum-one-perpendicular (Una sola perpendicolare da un punto)
Sia $l$ una retta e $P$ un punto che non sta su $l$. Allora per $P$ passa una sola retta perpendicolare a $l$.
:::

::: proof
Supponiamo che due rette diverse per $P$ siano perpendicolari a $l$, e incontrino $l$ in $A$ e $B$, come nella @fig:asum-one-perp. Allora $A$ e $B$ sono punti diversi, perché le due rette si incontrano solo in $P$, e $P$ non sta su $l$. Quindi $PAB$ è un triangolo con un angolo retto in $A$ e un angolo retto in $B$. Questo non è possibile per il @cor:asum-one-large. Quindi esiste una sola perpendicolare.
:::

::: figure fig:asum-one-perp {fig=s12-asum-one-perp width=0.5}
Se due rette per $P$ fossero perpendicolari a $l$, il triangolo $PAB$ avrebbe due angoli retti. La figura mostra un caso che non può accadere.
:::

Il Capitolo 1 ha dimostrato lo stesso fatto nella @prop:apl-one-perpendicular-through, con le rette parallele. La nuova dimostrazione è più breve, ma non è più fondamentale: la somma degli angoli si basa anch'essa sul fatto fondamentale delle rette parallele.

## Trovare gli angoli con le equazioni

::: example ex:asum-equations (Angoli incogniti in un triangolo)
Trova gli angoli di ogni triangolo.

(a) Gli angoli sono $x$, $2x$ e $3x$. Per il @thm:asum-triangle-sum, $x + 2x + 3x = 180$, quindi $6x = 180$ e $x = 30$. Gli angoli sono $30^\circ$, $60^\circ$ e $90^\circ$. È la forma di una delle squadrette dell'astuccio di geometria.

(b) Gli angoli sono $(x + 10)^\circ$, $(2x - 5)^\circ$ e $(x + 15)^\circ$. Allora $(x + 10) + (2x - 5) + (x + 15) = 180$, quindi $4x + 20 = 180$, $4x = 160$ e $x = 40$. Gli angoli sono $50^\circ$, $75^\circ$ e $55^\circ$. Verifica: $50 + 75 + 55 = 180$.

(c) Un triangolo isoscele ha l'angolo di $40^\circ$ tra i suoi lati uguali. I suoi due angoli alla base sono uguali, diciamo $y$. Allora $40 + 2y = 180$, quindi $2y = 140$ e $y = 70$. Gli angoli alla base sono di $70^\circ$.
:::

::: pitfall pit:asum-big-triangle (Un triangolo più grande ha angoli più grandi)
Kim dice: «Il mio triangolo ha lati lunghi il doppio di quelli del triangolo di Ben, quindi i suoi angoli hanno somma $360^\circ$.» La dimostrazione del @thm:asum-triangle-sum non ha usato lunghezze. Un triangolo grande e un triangolo piccolo hanno entrambi la somma degli angoli di $180^\circ$. Quando i lati di un triangolo raddoppiano, i suoi angoli restano gli stessi.
:::

::: check chk:asum-proof
1. Due angoli di un triangolo sono $38^\circ$ e $97^\circ$. Trova il terzo angolo.
2. Gli angoli di un triangolo possono essere $91^\circ$, $90^\circ$ e $-1^\circ$? Quale corollario te lo dice subito?
3. Un angolo acuto di un triangolo rettangolo è di $27^\circ$. Trova l'altro.
4. Gli angoli di un triangolo sono $(3x)^\circ$, $(x + 20)^\circ$ e $(2x - 20)^\circ$. Trova $x$ e i tre angoli.
5. Nella dimostrazione del @thm:asum-triangle-sum, quali angoli sono alterni interni per la trasversale $BC$?
:::
