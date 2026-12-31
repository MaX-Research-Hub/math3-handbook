---
title: Note
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/notes.md
source_hash: "fbae6a64"
translator: agent
reviewed_by: ""
---

## Storia

Girard affermò nel 1629 che l'area di un triangolo sferico sta all'emisfero come la differenza tra la somma dei suoi angoli e due angoli retti sta a quattro angoli retti [@girard1629]. G2 dimostra il suo teorema con i fusi, come facciamo dopo il @thm:lgb-girard. Negli anni Ottanta del Settecento gli osservatori di Parigi e Greenwich furono uniti da una catena di triangoli. Per queste misure Legendre scoprì che un piccolo triangolo sferico si può risolvere come un triangolo piano con gli stessi lati, se si sottrae un terzo dell'eccesso da ogni angolo. Questo è il @thm:lgb-legendre.

Gauss diede il teorema per una superficie nell'Articolo 20 delle sue Disquisitiones del 1827 [@gauss1827]. In un triangolo formato da linee più brevi, la differenza tra la somma degli angoli e due angoli retti è uguale alla curvatura integrale del triangolo, cioè l'area orientata della sua immagine sulla sfera ausiliaria. La sua dimostrazione usa coordinate polari geodetiche rispetto a un vertice, e la formula per la variazione dell'angolo lungo una geodetica in queste coordinate. Negli Articoli da 26 a 29 confronta un piccolo triangolo geodetico con il triangolo piano che ha gli stessi lati, ed estende la regola di Legendre a qualsiasi superficie. Lo applica al triangolo del Brocken, dell'Hohehagen e dell'Inselsberg del suo rilievo dell'Hannover. L'eccesso è di circa 15 secondi d'arco (@exr:lgb-gauss1827).

Bonnet estese il teorema a regioni con per bordo curve qualsiasi nella sua memoria del 1848 [@bonnet1848]. Diede il nome di curvatura geodetica alla curvatura della proiezione di una curva sul piano tangente. Per una parte di superficie con la geometria di un disco e un bordo senza punti angolosi, trovò una somma semplice. L'integrale della curvatura geodetica lungo il bordo più la curvatura integrale è $2\pi$ (@exr:lgb-bonnet1848). La forma del @thm:lgb-gauss-bonnet con gli angoli esterni, e la dimostrazione con un campo di riferimenti e il teorema di Green, sono quelle dei testi moderni. La rotazione della tangente in una carta usa il teorema della rotazione delle tangenti, che Hopf dimostrò nel 1935 [@hopf1935].

Foucault mostrò la rotazione della Terra con un pendolo a Parigi nel 1851 [@foucault1851]. Usò prima un filo di $2$ m nella sua cantina, poi un filo di $11$ m all'Osservatorio, e nel marzo del 1851 un filo di $67$ m sotto la cupola del Panthéon. Nella sua nota all'Accademia dà la velocità angolare alla latitudine $v_0$ come la velocità della Terra moltiplicata per $\sin v_0$ (@exr:lgb-foucault1851). Qui la velocità angolare viene dal trasporto parallelo lungo un parallelo (@prop:lgb-foucault). La fisica del pendolo, con la forza di Coriolis nel riferimento della Terra, non è in questo volume.

## Dove porta

Il Capitolo 10 divide una superficie compatta in regioni semplici e somma il teorema locale su tutte le parti. Gli angoli nei vertici e gli integrali sul bordo si combinano in $2\pi$ volte la caratteristica di Eulero, e il risultato è il teorema di Gauss-Bonnet globale $\iint_S K\,dA = 2\pi\chi(S)$. L'@exr:lgb-annulus è il primo passo: il teorema per una fascia ha $0$ al posto di $2\pi$. Il Capitolo 12 usa il @thm:lgb-angle-sum per i triangoli del piano iperbolico, dove l'area è $\pi$ meno la somma degli angoli.

In G8 il riferimento della @sec:lgb-angles diventa un riferimento ortonormale su una superficie riemanniana, e $a\,du + b\,dv$ diventa la sua forma di connessione. La sua derivata esterna è $-K$ volte la forma d'area, e questo è il passaggio della dimostrazione che usa il teorema di Green. Il @thm:lgb-holonomy e la @prop:lgb-small-loop sono il caso bidimensionale del fatto che la curvatura di una connessione è la sua olonomia per unità d'area. La dimostrazione intrinseca di Chern del teorema in tutte le dimensioni pari, il teorema di Chern-Gauss-Bonnet, è in G11.

## Altri libri

[@docarmo2016, Sezione 4-5] dimostra il teorema locale con una parametrizzazione ortogonale e il teorema di Green, e ricava la somma degli angoli dei triangoli geodetici, l'olonomia attorno a una regione semplice e il teorema globale. La sua Sezione 4-4 contiene il valore algebrico della derivata covariante e l'angolo tra due campi. [@pressley2010, Capitolo 13] dimostra il teorema per curve chiuse semplici e per poligoni curvilinei, e contiene una sezione sull'olonomia e sulla curvatura gaussiana. Mathlib contiene l'angolo non orientato di tre punti di uno spazio affine euclideo come `EuclideanGeometry.angle` e la somma degli angoli di un triangolo come `EuclideanGeometry.angle_add_angle_add_angle_eq_pi` [@mathlib2026]. Non contiene il teorema di Green nella forma necessaria alla dimostrazione, né la curvatura geodetica o la curvatura gaussiana di una superficie in $\mathbb{R}^3$.
