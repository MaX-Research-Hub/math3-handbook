---
title: Note
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/notes.md
source_hash: "c559439b"
translator: agent
reviewed_by: ""
---

## Storia

Julius Plücker usò equazioni omogenee per le curve piane nel suo libro del 1835, che tratta in dettaglio le curve cubiche [@plucker1835]. I numeri che mettono in relazione una curva piana con la sua curva duale sono ora chiamati formule di Plücker.

Eugenio Bertini enunciò due teoremi sui sistemi lineari di ipersuperfici in un articolo datato dicembre 1880 e pubblicato nel 1882 [@bertini1882]. Uno di essi afferma che un membro generale non ha punti singolari fuori dagli zeri comuni del sistema e dei punti singolari della varietà ambiente. Bertini stesso lavorò in tutto lo spazio proiettivo su $\mathbb{C}$. Steven Kleiman racconta la storia dei due teoremi e confronta le loro dimostrazioni [@kleiman1997]. Nel 1974 dimostrò il teorema sulle traslazioni generali dell'@exr:tspc-kleiman [@kleiman1974].

Oscar Zariski chiarì nel 1947 che cosa sia un punto semplice di una varietà su un campo arbitrario [@zariski1947]. Su un campo non perfetto, la condizione sull'anello locale e la condizione sulle derivate differiscono. Sul nostro campo $k$ coincidono, per il @thm:tspc-cotangent.

## Dove porta

Il Capitolo 6 studia le curve piane. In un punto liscio di una curva basta un uniformizzante $t$, e l'anello locale è un anello di valutazione discreto. Il Capitolo 7 conta i punti comuni di due curve, e un punto trasversale conta una volta. Il Capitolo 8 usa le serie formali della @sec:tspc-parameters per i differenziali su una curva, e il Capitolo 9 lavora con questi differenziali. Il Capitolo 11 ha bisogno di superfici cubiche lisce.

Per gli schemi lo spazio tangente di una fibra è tutto il nucleo del differenziale. L'insieme $\operatorname{Sing} X$ è il punto di partenza della risoluzione delle singolarità. Hironaka dimostrò nel 1964 che questo è possibile in caratteristica $0$ [@hironaka1964].

In Mathlib [@mathlib2026] lo spazio cotangente di un anello locale è `IsLocalRing.CotangentSpace`. Un anello locale regolare è `IsRegularLocalRing`, e `IsRegularLocalRing.iff_finrank_cotangentSpace` confronta la dimensione dell'anello con quella dello spazio cotangente. L'identità di Eulero è `MvPolynomial.IsHomogeneous.sum_X_mul_pderiv`.

## Altri libri

Shafarevich tratta questo capitolo nel Capitolo II, Sezioni 1-3 e 6 [@shafarevich2013]. Reid dà una breve trattazione degli spazi tangenti nella Sezione 6 [@reid1988]. Harris presenta molti esempi nelle Lezioni 14-17, tra cui varietà duali, varietà determinantali e il teorema di Bertini [@harris1992]. Hartshorne dimostra il teorema di Bertini con lo stesso conteggio di coppie nel Capitolo II, Sezione 8, e la liscezza generica nel Capitolo III, Sezione 10 [@hartshorne1977].
