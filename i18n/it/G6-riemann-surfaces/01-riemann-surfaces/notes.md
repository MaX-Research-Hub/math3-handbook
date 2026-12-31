---
title: Note
source: content/G6-riemann-surfaces/01-riemann-surfaces/notes.md
source_hash: "ab2e8ab8"
translator: agent
reviewed_by: ""
---

## Cenni storici

Riemann distese una funzione a valori multipli sul piano nella sua tesi del 1851 [@riemann1851]. La sua superficie sta sopra il piano $z$, con fogli che si incontrano nei punti di diramazione. Nella sua memoria sulle funzioni abeliane del 1857 [@riemann1857] costruì in questo modo le superfici delle funzioni algebriche. Contò i tagli che rendono ognuna semplicemente connessa, e da quel conteggio viene il genere. Per Riemann la superficie era un'immagine sopra il piano. Weyl diede la definizione astratta mediante carte nel suo libro del 1913 [@weyl1913], con una base numerabile tra gli assiomi. Radó dimostrò nel 1925 che la base numerabile segue dagli altri assiomi [@rado1925], nello stesso articolo in cui triangolò ogni superficie.

Klein trovò la quartica della Sezione 1.7 nel 1879 mentre studiava la trasformazione di ordine $7$ delle funzioni ellittiche [@klein1879]. Dimostrò che ha $168$ automorfismi e disegnò la sua tassellazione con triangoli di angoli $\pi/2$, $\pi/3$ e $\pi/7$. Eulero dimostrò l'identità @eq:rsurf-euler per le funzioni omogenee nel suo libro sul calcolo differenziale [@euler1755].

## Dove porta

Il Capitolo 2 conta i punti di diramazione di un'applicazione olomorfa, dimostra la formula di Riemann-Hurwitz e trova il genere delle altre superfici che ricorrono nel libro. Costruisce anche la superficie di Riemann compatta di qualsiasi polinomio irriducibile $F(x, y)$ e dimostra che una curva proiettiva liscia è connessa. Il Capitolo 8 dimostra il viceversa: ogni superficie di Riemann compatta è la superficie di un polinomio ed è una curva liscia in qualche $\mathbb{P}^n$. I tori della Sezione 1.3 tornano nel Capitolo 7, dove si dimostra che ogni superficie di genere $1$ è un toro. Il Capitolo 9 dimostra il teorema di uniformizzazione, secondo cui ogni superficie di Riemann semplicemente connessa è $\mathbb{P}^1$, $\mathbb{C}$ o $\mathbb{D}$.

In Mathlib [@mathlib2026], una superficie di Riemann è uno spazio connesso `M` con `ChartedSpace ℂ M` e `IsManifold 𝓘(ℂ) 1 M`, le cui applicazioni di transizione sono olomorfe. Un'applicazione olomorfa è un'`MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f`. Su una varietà complessa compatta e connessa una funzione di questo tipo è costante, per `MDifferentiable.exists_eq_const_of_compactSpace`, che si usa nell'@exr:rsurf-lean, e `MDifferentiable.apply_eq_of_compactSpace`. Il principio del massimo è `MDifferentiableOn.eqOn_of_isPreconnected_of_isMaxOn_norm`. Il semipiano superiore è `UpperHalfPlane`, una varietà complessa in cui l'inclusione è olomorfa, `UpperHalfPlane.mdifferentiable_coe`. Il piano proiettivo è un caso di `Projectivization`. La sfera `OnePoint ℂ` non ha ancora una struttura complessa in Mathlib, e la forma normale locale e i teoremi sulle curve piane delle Sezioni 1.6 e 1.7 non vi sono presenti.

## Altri libri

Forster [@forster1981] parte dalle superfici del prolungamento analitico, come fa la Sezione 1.1, e dimostra il teorema di Radó nella sua Sezione 23. Miranda [@miranda1995] costruisce la maggior parte dei suoi esempi a partire da curve piane e dalle loro carte, come fanno le Sezioni 1.6 e 1.7. Donaldson [@donaldson2011] arriva al teorema di uniformizzazione per via analitica, seguendo il percorso della Parte IV di questo libro.
