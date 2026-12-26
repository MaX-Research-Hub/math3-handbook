---
title: Note
source: content/A5-galois-theory/12-infinite-galois/notes.md
source_hash: "3ebbb782"
translator: agent
reviewed_by: ""
---

## Storia

Steinitz [@steinitz1910] costruì nel 1910 la chiusura algebrica di ogni campo e descrisse le estensioni algebriche di $\mathbb{F}_p$ mediante i numeri che oggi portano il suo nome (@exr:igal-steinitz). Per le estensioni infinite il teorema fondamentale non vale come enunciato, poiché troppi sottogruppi hanno lo stesso campo fisso. Krull [@krull1928] lo sistemò nel 1928. Dotò il gruppo di Galois della topologia della @def:igal-krull e dimostrò che i sottogruppi chiusi corrispondono ai campi intermedi.

Gli interi $p$-adici sono più antichi. Hensel li introdusse intorno al 1897 per studiare i numeri modulo tutte le potenze di $p$ contemporaneamente. Il completamento profinito $\widehat{\mathbb{Z}}$ e la nozione generale di gruppo profinito arrivarono dopo, con la coomologia di Galois degli anni Cinquanta. Kronecker [@kronecker1853] enunciò nel 1853 che le estensioni abeliane di $\mathbb{Q}$ sono contenute nei campi ciclotomici, e Weber [@weber1886] pubblicò una dimostrazione nel 1886. Nel linguaggio di questo capitolo, $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \cong \widehat{\mathbb{Z}}^\times$.

## Dove porta questo capitolo

T2 *Teoria algebrica dei numeri* studia il gruppo di Galois assoluto di un campo di numeri attraverso i suoi elementi di Frobenius, il teorema di Chebotarev e la teoria dei corpi di classe, che descrive il suo quoziente abeliano. T4 *Curve ellittiche* fa agire $G_{\mathbb{Q}}$ sui punti di ordine finito di una curva ellittica, mediante un omomorfismo in $\operatorname{GL}_2(\mathbb{Z}_\ell)$. Gli interi $p$-adici tornano in N3 come palla unitaria chiusa di $\mathbb{Q}_p$.

Il pacchetto `profinite` verifica i numeri del capitolo: la famiglia `Odd`, le potenze trovate con `Match`, i conteggi di `CountIrreducible` e gli ordini di `FrobOrder` e `Order`. In Mathlib [@mathlib2026], `krullTopology` è la topologia della @def:igal-krull, e `krullTopology_t2` afferma che separa i punti. `InfiniteGalois.IntermediateFieldEquivClosedSubgroup` è il @thm:igal-fundamental per ogni estensione di Galois. Le sue due metà sono `InfiniteGalois.fixedField_fixingSubgroup` e `InfiniteGalois.fixingSubgroup_fixedField`. `InfiniteGalois.isOpen_iff_finite` è il punto 3, e `InfiniteGalois.normal_iff_isGalois` è il punto 4. `InfiniteGalois.mulEquivToLimit` è il @thm:igal-galois-limit, e `InfiniteGalois.profiniteGalGrp` fa del gruppo di Galois un `ProfiniteGrp`. `Field.absoluteGaloisGroup` è $\operatorname{Aut}(\overline{K}/K)$, isomorfo a $G_K$ per restrizione, e `PadicInt` è $\mathbb{Z}_p$.

## Altri libri

[@dummitfoote2004, Sezione 14.9] tratta i gruppi di Galois infiniti e la topologia di Krull, con $\overline{\mathbb{F}}_p$ e le torri ciclotomiche come esempi. Neukirch [@neukirch1999, Capitolo IV, Sezione 1] enuncia il teorema fondamentale per le estensioni infinite e lo usa per la teoria dei corpi di classe. Il libro di Ribes e Zalesskii [@ribeszalesskii2010] è il riferimento per i gruppi profiniti, i loro sottogruppi chiusi e le loro presentazioni.
