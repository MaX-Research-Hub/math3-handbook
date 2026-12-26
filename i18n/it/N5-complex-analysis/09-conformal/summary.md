---
title: Riepilogo
source: content/N5-complex-analysis/09-conformal/summary.md
source_hash: "f3a85eb1"
translator: agent
reviewed_by: ""
---

- Un'applicazione è conforme in $a$ se la sua derivata conserva gli angoli e il loro verso (@def:conf-conformal). Un'applicazione con derivata invertibile è conforme esattamente quando è derivabile in senso complesso, con $f'(a) \ne 0$ (@thm:conf-holomorphic-conformal).
- Due regioni sono conformemente equivalenti se esiste un'applicazione biettiva olomorfa dell'una sull'altra (@def:conf-equivalent), e la sua inversa è olomorfa (@prop:conf-inverse). Il piano non è conformemente equivalente al disco.
- Una trasformazione di Möbius $\frac{az + b}{cz + d}$ è una biiezione di $\hat{\mathbb{C}}$, la sua matrice è definita a meno di un fattore, e la composizione è il prodotto tra matrici (@def:conf-mobius, @thm:conf-mobius-group). Trasforma circonferenze in $\hat{\mathbb{C}}$ in circonferenze in $\hat{\mathbb{C}}$ (@thm:conf-circles).
- Una trasformazione di Möbius porta tre punti dati in tre punti dati (@prop:conf-three-points, @alg:conf-three-points). Il birapporto è invariante, ed è reale esattamente per quattro punti su una circonferenza (@def:conf-cross-ratio, @thm:conf-cross-ratio). Le trasformazioni di Möbius conservano i punti simmetrici (@def:conf-symmetric-points, @thm:conf-symmetry).
- La trasformazione di Cayley $\frac{z - i}{z + i}$ manda $\mathbb{H}$ su $\mathbb{D}$ (@def:conf-cayley). Gli automorfismi di $\mathbb{D}$ sono $e^{i\theta} \frac{z - a}{1 - \bar a z}$ (@thm:conf-disc-automorphisms), e quelli di $\mathbb{H}$ sono le matrici reali di determinante $1$ (@prop:conf-half-plane-automorphisms).
- Lemma di Schwarz: una funzione olomorfa $f \colon \mathbb{D} \to \mathbb{D}$ con $f(0) = 0$ soddisfa $|f(z)| \le |z|$ e $|f'(0)| \le 1$, con uguaglianza solo per le rotazioni (@thm:conf-schwarz-lemma). Il lemma di Schwarz-Pick elimina la condizione $f(0) = 0$ (@thm:conf-schwarz-pick), e le applicazioni olomorfe del disco non aumentano la distanza iperbolica (@def:conf-hyperbolic-distance, @cor:conf-hyperbolic-contraction).
- Una trasformazione di Möbius diversa dall'identità ha uno o due punti fissi, e la traccia ne determina il tipo: parabolica, ellittica, iperbolica o lossodromica (@thm:conf-types).
- Le potenze mandano settori su settori, l'esponenziale manda strisce su semipiani, il seno manda una semistriscia su $\mathbb{H}$. L'applicazione di Joukowski $z + \frac1z$ porta l'esterno del disco sul piano privato di $[-2, 2]$ (@prop:conf-joukowski).
- Un'applicazione conforme di $\mathbb{H}$ su un poligono ha derivata $A \prod (z - x_k)^{-\alpha_k}$ (@thm:conf-schwarz-christoffel). Per un rettangolo i lati sono integrali ellittici, che il programma calcola (@alg:conf-schwarz-christoffel).
- Le funzioni armoniche restano armoniche per composizione con applicazioni olomorfe (@prop:conf-harmonic-composition), quindi le applicazioni conformi trasferiscono i problemi di Dirichlet da una regione a un'altra (@cor:conf-dirichlet-transfer).
