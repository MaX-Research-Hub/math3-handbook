---
title: Note
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/notes.md
source_hash: "79f2310e"
translator: agent
reviewed_by: ""
---

## Storia

L'idea di indicare un punto con due numeri è antica. Scrittori greci come Apollonio descrivevano le curve con lunghezze misurate a partire da linee fisse [@stillwell2010]. Ma il metodo di questo capitolo, che trasforma una figura in un'equazione, nasce in Francia negli anni Trenta del Seicento. In quegli anni Pierre de Fermat scrisse di rette e curve con due lunghezze incognite, ma il suo lavoro fu pubblicato solo dopo la sua morte [@oconnor2002f]. Cartesio pubblicò *La Géométrie* nel 1637, come appendice del suo *Discorso sul metodo* [@oconnor1997d]. Il nome «coordinate cartesiane» deriva dalla forma latina del suo nome, Cartesius.

Né Fermat né Cartesio disegnarono gli assi come facciamo noi. Usarono una sola linea e misurarono la seconda lunghezza con un angolo fissato rispetto a essa. Le coordinate negative e due assi perpendicolari arrivarono più tardi. Stillwell [@stillwell2010] racconta come il nuovo metodo unì algebra e geometria, così che un problema sulle circonferenze potesse diventare un problema su equazioni.

::: note {for=history}
Lo sapevi? La prima frase de *La Géométrie* dice che ogni problema di geometria può essere ridotto alle lunghezze di alcune linee rette. Cartesio poi usò il suo metodo su un antico problema di Pappo sulle linee, che i geometri greci avevano lasciato irrisolto [@oconnor1997d].
:::

## Dove porta questo capitolo

S14 usa i quadrati delle distanze per verificare gli angoli retti e per trovare punti a distanze uguali. S15 incontra la circonferenza $x^2 + y^2 = 13$ e trova dove interseca una parabola, con la distanza dall'origine $\sqrt{x^2 + y^2}$ della @prop:dist-origin. S16 dimostra teoremi di geometria con le coordinate e la formula della distanza. In S23, un vettore da $(x_1, y_1)$ a $(x_2, y_2)$ ha lunghezza data dal @thm:dist-formula, e nello spazio la lunghezza di un vettore ha tre quadrati, come nel @thm:dist-space-diagonal. Un libro successivo di trigonometria scrive i punti della circonferenza $x^2 + y^2 = r^2$ come $(r\cos t, r\sin t)$.

Nella libreria Lean Mathlib, il piano di questo capitolo è `EuclideanSpace ℝ (Fin 2)`. Il teorema `EuclideanSpace.dist_eq` dice che la distanza è la radice della somma dei quadrati delle differenze delle coordinate, che è il @thm:dist-formula. Il punto `midpoint ℝ A B` è il punto medio, e `Metric.sphere C r` è la circonferenza con centro $C$ e raggio $r$ [@mathlib2026]. Mathlib ha anche il prodotto `ℝ × ℝ`, ma la sua distanza è la maggiore delle due differenze, non la distanza di questo capitolo.

## Altri libri

Gelfand, Glagoleva e Kirillov [@gelfand1990] scrissero un breve libro sul metodo delle coordinate per studenti delle superiori, con distanze, circonferenze e punti nello spazio. Kodaira [@kodaira1996] dà la formula della distanza, il punto medio e l'equazione della circonferenza nel corso giapponese per la seconda superiore. Jacobs [@jacobs2003] ha un capitolo sulla geometria analitica con molti problemi sulla distanza e sul punto medio.
