---
title: Note
source: content/A5-galois-theory/05-finite-fields/notes.md
source_hash: "5e184596"
translator: agent
reviewed_by: ""
---

## Storia

Galois [@galois1830] scrisse sui campi finiti due anni prima della morte, in un breve articolo sulla teoria dei numeri. Prese una congruenza irriducibile $F(x) \equiv 0$ modulo $p$ di grado $\nu$ e le attribuì una radice immaginaria $i$, proprio come si aggiunge $\sqrt{-1}$ ai reali. Calcolò con le $p^\nu$ espressioni in $i$, mostrò che soddisfano $x^{p^\nu} = x$ e affermò che una di esse è una radice primitiva (@exr:ffld-galois-imaginaries). I campi $\mathbb{F}_{p^n}$ sono ancora chiamati campi di Galois in onore di questo articolo.

Moore [@moore1893] dimostrò nel 1893 che ogni campo finito è uno dei campi di Galois e che ce n'è uno per ogni potenza di un primo, a meno di isomorfismi (@exr:ffld-moore). Li incontrò mentre costruiva una famiglia di gruppi semplici, i gruppi oggi scritti $\operatorname{PSL}_2(\mathbb{F}_q)$. La sua notazione $\operatorname{GF}[p^n]$ sopravvive come $\operatorname{GF}(q)$ nella teoria dei codici.

I registri a scorrimento nacquero con l'elettronica digitale. Golomb [@golomb1967] diede l'esposizione standard delle loro successioni, con il periodo come ordine di $x$ modulo $f$. Rabin [@rabin1980fields] diede il criterio della @prop:ffld-rabin, insieme a un metodo probabilistico rapido che trova le radici di un polinomio su $\mathbb{F}_q$. Daemen e Rijmen [@daemen2002] scelsero $\mathbb{F}_{256}$ per il loro cifrario perché la sua inversione è ben lontana dall'essere lineare su $\mathbb{F}_2$, e il cifrario divenne l'AES nel 2001.

## Dove porta questo capitolo

Il Capitolo 6 dimostra il teorema fondamentale della teoria di Galois, e i campi finiti ne sono il caso più limpido: il reticolo dei sottocampi di $\mathbb{F}_{p^n}$ è il reticolo dei sottogruppi di $\mathbb{Z}/n$ capovolto (@fig:ffld-lattices). Il Capitolo 7 riduce i polinomi ciclotomici modulo $p$, dove si scompongono secondo l'ordine di $p$. Il Capitolo 10 usa la scomposizione dei polinomi modulo $p$ per trovare elementi di gruppi di Galois su $\mathbb{Q}$, poiché l'applicazione di Frobenius modulo $p$ determina una struttura in cicli. Il Capitolo 11 costruisce la chiusura algebrica di $\mathbb{F}_p$ come nell'@exr:ffld-closure. I volumi di teoria dei numeri e di crittografia si appoggiano al logaritmo discreto e a $\mathbb{F}_{2^n}$, e la teoria dei codici costruisce i codici Reed-Solomon dai polinomi su $\mathbb{F}_q$.

Il pacchetto `gf` si appoggia a `fpoly` di A4. In Mathlib [@mathlib2026], `GaloisField p n` è il campo con $p^n$ elementi, costruito come campo di spezzamento di $x^{p^n} - x$, e `GaloisField.card` ne dà la cardinalità. `FiniteField.pow_card` è $a^q = a$, e `FiniteField.roots_X_pow_card_sub_X` è la @prop:ffld-roots-xq. L'unicità è data da `FiniteField.algEquivOfCardEq` e `GaloisField.algEquivGaloisField`. `FiniteField.nonempty_algHom_iff_finrank_dvd` afferma che un campo finito si immerge in un altro esattamente quando il suo grado divide quello dell'altro, il cuore del @thm:ffld-subfields. L'automorfismo di Frobenius su una base finita è `FiniteField.frobeniusAlgEquivOfAlgebraic`. La ciclicità di $\mathbb{F}_q^\times$ segue da `isCyclic_subgroup_units`, e `ZMod.card_units_eq_totient` conta gli elementi invertibili di $\mathbb{Z}/n$.

## Altri libri

[@dummitfoote2004, Sezione 14.3] tratta gli stessi argomenti: esistenza e unicità, i sottocampi, il gruppo di Galois ciclico e la scomposizione di $x^{p^n} - x$, con il conteggio dei polinomi irriducibili mediante l'inversione di Möbius. Il libro di Lidl e Niederreiter [@lidl1997] è il riferimento standard. Il loro Capitolo 2 costruisce i campi, il Capitolo 3 studia l'ordine di un polinomio e i polinomi primitivi, e il Capitolo 8 tratta le successioni ricorrenti lineari, cioè le uscite dei registri a scorrimento.
