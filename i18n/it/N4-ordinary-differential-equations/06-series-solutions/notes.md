---
title: Note
source: content/N4-ordinary-differential-equations/06-series-solutions/notes.md
source_hash: "89c993a2"
translator: agent
reviewed_by: ""
---

## Storia

Le funzioni di questo capitolo apparvero nella meccanica e nell'astronomia molto prima della loro teoria. La storia di Watson in [@watson1922, Capitolo I] le ricostruisce. Daniel Bernoulli incontrò una serie del tipo di Bessel nel 1738, quando studiò le oscillazioni di una catena pesante sospesa da un estremo. Eulero arrivò all'equazione di Bessel nel 1764 per le vibrazioni di una membrana circolare, il tamburo della @sec:frob-bessel-zeros. Fourier usò la funzione di ordine zero per il flusso di calore in un cilindro solido.

Friedrich Wilhelm Bessel studiò l'integrale di $\cos(n\theta - x \sin\theta)$ in una memoria del 1824 sulle perturbazioni planetarie, e da allora le funzioni $J_n$ portano il suo nome. Nel problema di Keplero l'anomalia eccentrica di un pianeta è la somma $M + \sum_n \frac{2}{n} J_n(ne) \sin(nM)$, la serie dell'@exr:frob-watson-paper [@watson1922, S17.2].

Lazarus Fuchs chiese nel 1866 quali equazioni lineari hanno soluzioni che vicino a un punto singolare diventano tutte finite dopo la moltiplicazione per una potenza di $t - t_0$ [@fuchs1866]. Trovò che i coefficienti devono avere in quel punto poli di ordine limitato, il che per un'equazione del secondo ordine è la condizione della @def:frob-regular-singular. Le potenze possibili sono le radici di un'equazione algebrica, l'equazione indiciale della @def:frob-indicial.

Georg Frobenius diede un metodo diretto nel 1873 [@frobenius1873]. Formò una serie in $t$ e un esponente variabile $r$ la cui immagine tramite l'equazione è un singolo termine $F(r) \, t^r$. Dimostrò che la serie converge uniformemente in $r$, e ottenne le soluzioni logaritmiche per derivazione rispetto a $r$ in una radice multipla, come alla fine della @sec:frob-method e nell'@exr:frob-frobenius-paper.

Il trattato di Watson del 1922 raccolse la teoria delle funzioni di Bessel [@watson1922]. Parte dalla funzione generatrice @eq:frob-generating, dimostra l'integrale di Bessel e tratta zeri, forme asintotiche e tavole in circa 800 pagine.

## Dove porta questo capitolo

Il Capitolo 7 pone le equazioni di Legendre e di Bessel con condizioni ai due estremi di un intervallo, e il Capitolo 8 dimostra il teorema di confronto di Sturm usato nella @sec:frob-bessel-zeros. Lì l'ortogonalità del @thm:frob-legendre-orthogonal e dell'@exr:frob-hermite-orthogonal diventa un caso dell'ortogonalità delle autofunzioni di un problema di Sturm-Liouville, e gli zeri di $J_\nu$ diventano autovalori.

N5 tratta le stesse equazioni con una variabile complessa. Una soluzione in un punto ordinario si estende lungo ogni cammino che evita i punti singolari, e il raggio dell'@ex:frob-radius è la distanza dal punto singolare più vicino nel piano complesso. Circondare un punto singolare regolare moltiplica $t^r$ per $e^{2\pi i r}$ e aggiunge un multiplo di $2\pi i$ a $\ln t$, il che spiega gli esponenti e i logaritmi di questo capitolo.

N9 separa le equazioni di Laplace, del calore e delle onde in coordinate sferiche e cilindriche, il che dà le equazioni di Legendre e di Bessel, e sviluppa le soluzioni nelle funzioni $P_n$ e $J_n(j_{n,k} r)$. N23 dimostra le forme asintotiche @eq:frob-airy-plus, @eq:frob-airy-minus e @eq:frob-bessel-asymptotic, e tratta le serie divergenti in un punto singolare irregolare.

## Altri libri

[@teschl2012, Capitolo 4] tratta equazioni nel dominio complesso, con il metodo di Frobenius per le equazioni del secondo ordine nella Sezione 4.2 e per i sistemi lineari con singolarità. [@olver2026] raccoglie le formule per le funzioni di Airy nel Capitolo 9, per le funzioni di Bessel nel Capitolo 10 e per i polinomi ortogonali classici nel Capitolo 18.

In Mathlib i polinomi di Hermite sono `Polynomial.hermite`, nella normalizzazione per il peso $e^{-t^2/2}$ con coefficiente direttore $1$, che è $2^{-n/2} H_n(t/\sqrt{2})$. I polinomi di Legendre compaiono come `Polynomial.shiftedLegendre` su $[0, 1]$, in relazione con $P_n$ tramite $t \mapsto 2t - 1$. La funzione gamma è `Real.Gamma`, con `Real.Gamma_add_one` per $\Gamma(s + 1) = s \Gamma(s)$ e `Real.Gamma_one_half_eq` per $\Gamma(\frac12) = \sqrt{\pi}$ [@mathlib2026]. Le funzioni di Bessel non sono in Mathlib.
