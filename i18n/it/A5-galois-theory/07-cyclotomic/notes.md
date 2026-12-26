---
title: Note
source: content/A5-galois-theory/07-cyclotomic/notes.md
source_hash: "83ff952b"
translator: agent
reviewed_by: ""
---

## Storia

Gauss [@gauss1801] chiuse le *Disquisitiones Arithmeticae* con una sezione sulla divisione della circonferenza. Dimostrò che $\Phi_p$ è irriducibile per un primo $p$, raggruppò le radici in periodi e risolse i periodi mediante una catena di equazioni di grado inferiore. Per $p = 17$ ogni equazione della catena è di secondo grado, e questo diede il poligono di 17 lati, trovato nel 1796 (@exr:cycl-gauss-17). Gauss affermò che il poligono di $n$ lati è costruibile esattamente quando $n$ è il prodotto di una potenza di 2 e di primi di Fermat distinti. Dimostrò solo la sufficienza, e Wantzel [@wantzel1837] dimostrò la necessità nel 1837. Richelot calcolò il poligono di 257 lati nel 1832, e Hermes impiegò circa dieci anni sul poligono di 65537 lati.

La dimostrazione di Gauss dell'irriducibilità funziona per i primi. Kronecker dimostrò nel 1854 che $\Phi_n$ è irriducibile per ogni $n$, e Dedekind fornì nel 1857 la dimostrazione per riduzione modulo primi che si trova nella @sec:cycl-irreducible.

Kummer [@kummer1847] studiò l'anello $\mathbb{Z}[\zeta_p]$, sperando di scomporre $x^p + y^p$ in fattori lineari e così dimostrare l'ultimo teorema di Fermat. Per $p = 23$ la scomposizione in elementi non è unica, e Kummer la ripristinò con fattori primi ideali (@exr:cycl-kummer). Dedekind li trasformò negli ideali di A4.

Kronecker [@kronecker1853] affermò nel 1853 che ogni estensione abeliana di $\mathbb{Q}$ è contenuta in un campo ciclotomico. Weber [@weber1886] pubblicò una dimostrazione nel 1886, e Hilbert ne diede una completa nel 1896. Il «sogno di gioventù» di Kronecker era descrivere le estensioni abeliane di altri campi allo stesso modo, mediante valori speciali di funzioni analitiche. Per i campi quadratici immaginari questo funziona con le funzioni ellittiche, e ciò portò alla teoria dei corpi di classe.

## Dove porta questo capitolo

Il Capitolo 8 aggiunge le radici $n$-esime $\sqrt[n]{a}$ a un campo che già contiene $\zeta_n$, e ottiene un gruppo di Galois ciclico. Un'estensione radicale è costruita in due livelli: una ciclotomica, che è abeliana per il @thm:cycl-galois-group, ed estensioni di Kummer sopra di essa. Il Capitolo 8 usa ciò per mostrare che le equazioni risolubili per radicali hanno gruppi risolubili, e il Capitolo 9 lo applica all'equazione di quinto grado. Il Capitolo 10 riduce i polinomi modulo primi per trovare tipi di cicli nei gruppi di Galois, come fa il @thm:cycl-mod-q per $\Phi_n$. Il Capitolo 12 colloca tutti i $\mathbb{Q}(\zeta_{p^k})$ in un'unica estensione infinita di $\mathbb{Q}$, il cui gruppo di Galois è il gruppo degli elementi invertibili degli interi $p$-adici. I volumi di teoria dei numeri trattano $\mathbb{Z}[\zeta_n]$, i suoi elementi invertibili e i suoi ideali.

Il pacchetto `cyclotomic` costruisce $\Phi_n$ con i polinomi a coefficienti interi `zpoly` di A4. In Mathlib [@mathlib2026], `Polynomial.cyclotomic n R` è $\Phi_n$ su un anello $R$. Il lemma `Polynomial.prod_cyclotomic_eq_X_pow_sub_one` è la @prop:cycl-product. `Polynomial.cyclotomic.irreducible_rat` è il @thm:cycl-irreducible, e `Polynomial.natDegree_cyclotomic` dà il grado $\varphi(n)$. `CyclotomicField n ℚ` è il campo, e la classe `IsCyclotomicExtension` afferma che un campo è generato da radici dell'unità. `IsCyclotomicExtension.Rat.galEquivZMod` è il @thm:cycl-galois-group, e `IsPrimitiveRoot.autToPow` manda $\sigma$ nell'esponente $a$ con $\sigma(\zeta) = \zeta^a$. `Nat.exists_prime_gt_modEq_one` è il punto 2 della @prop:cycl-primes-1-mod-n. Mathlib non contiene i periodi di Gauss né il teorema di Kronecker-Weber.

## Altri libri

[@dummitfoote2004, Sezioni 13.6 e 14.5] tratta lo stesso materiale: i polinomi ciclotomici, la loro irriducibilità, il gruppo di Galois e il poligono di 17 lati con i suoi periodi. Ireland e Rosen [@irelandrosen1990] trattano il lato aritmetico. Il loro Capitolo 6 usa le somme di Gauss per dimostrare la reciprocità quadratica, e il Capitolo 13 studia l'anello $\mathbb{Z}[\zeta_p]$ e la scomposizione dei primi in esso. Cox [@cox2011] offre una trattazione completa dei periodi di Gauss e della costruzione dei poligoni, con la storia.
