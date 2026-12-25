---
title: Riepilogo
source: content/F6-category-theory/06-adjunctions/summary.md
source_hash: "9122e3a3"
translator: agent
reviewed_by: ""
---

- Il gruppo libero su $S$ è caratterizzato da una biiezione tra gli omomorfismi $F(S) \to G$ e le applicazioni $S \to U(G)$, naturale in $S$ e $G$ (@prop:adj-free-group). I gruppi abeliani liberi, i moduli liberi e gli anelli di polinomi hanno la stessa forma (@ex:adj-free-three).
- Un'aggiunzione $F \dashv G$ è una biiezione $\mathcal{D}(F(X), Y) \cong \mathcal{C}(X, G(Y))$, naturale in $X$ e $Y$ (@def:adj-adjunction). $F$ è l'aggiunto sinistro e $G$ è l'aggiunto destro.
- L'unità $\eta \colon 1 \Rightarrow G F$ e la counità $\varepsilon \colon F G \Rightarrow 1$ soddisfano le identità triangolari, e una tale coppia determina l'aggiunzione (@thm:adj-unit-counit). Un aggiunto sinistro esiste esattamente quando ogni oggetto ha una freccia universale verso $G$ (@thm:adj-universal-arrows).
- L'abelianizzazione, l'anello di gruppo, gli spazi discreti e indiscreti, il coprodotto e il prodotto, l'esponenziale e le immagini diretta e inversa dei sottoinsiemi sono aggiunti (@prop:adj-abelianization, @prop:adj-discrete-indiscrete, @prop:adj-exponential).
- Una sottocategoria riflessiva è una sottocategoria piena la cui inclusione ha un aggiunto sinistro (@def:adj-reflective). Un aggiunto destro è pienamente fedele esattamente quando la counità è un isomorfismo (@thm:adj-reflective). I gruppi abeliani, i gruppi privi di torsione, gli spazi di Hausdorff e gli spazi compatti di Hausdorff sono riflessivi (@prop:adj-hausdorff, @prop:adj-stone-cech), ma i campi non sono riflessivi negli anelli commutativi.
- Gli aggiunti sono unici a meno di un unico isomorfismo naturale (@thm:adj-unique), e le aggiunzioni si compongono (@prop:adj-compose). Gli aggiunti destri conservano i limiti e gli aggiunti sinistri conservano i colimiti (@thm:adj-preserves-limits). Perciò il funtore dimenticante $\mathsf{Grp} \to \mathsf{Set}$ non ha un aggiunto destro, e il funtore gruppo libero non ha un aggiunto sinistro.
- Una connessione di Galois è un'aggiunzione tra insiemi parzialmente ordinati (@def:adj-galois). Il suo operatore di chiusura $g \circ f$ ha elementi chiusi, che corrispondono agli elementi chiusi dall'altra parte (@prop:adj-galois-closure). Tra reticoli completi, un'applicazione monotona ha un aggiunto inferiore esattamente quando conserva tutti gli estremi inferiori (@prop:adj-galois-meets). La funzione parte intera, le immagini dei sottoinsiemi e la chiusura di Kuratowski sono esempi.
- Ogni equivalenza fa parte di un'equivalenza aggiunta (@thm:adj-adjoint-equivalence), e ogni aggiunzione si restringe a un'equivalenza tra gli oggetti nei quali l'unità e la counità sono isomorfismi (@prop:adj-fixed). L'estensione degli scalari è aggiunta sinistra della restrizione degli scalari.
- Il pacchetto `galois` calcola l'aggiunto inferiore e l'aggiunto superiore di un'applicazione monotona tra insiemi parzialmente ordinati finiti (@alg:adj-galois) e gli elementi chiusi di una connessione di Galois. Verifica inoltre le identità triangolari di un'aggiunzione tra categorie finite (@alg:adj-triangles).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $F \dashv G$ | $F$ è aggiunto sinistro di $G$ | @sec:adj-definition |
| $\eta$ | l'unità di un'aggiunzione, una trasformazione naturale dall'identità a $G F$ | @sec:adj-definition |
| $\varepsilon$ | la counità di un'aggiunzione, una trasformazione naturale da $F G$ all'identità | @sec:adj-definition |
| $G^{\mathrm{ab}}$ | l'abelianizzazione di un gruppo $G$, il suo quoziente per il sottogruppo dei commutatori | @sec:adj-gallery |
| $\mathbb{Z}[G]$ | l'anello di gruppo di un gruppo $G$ | @sec:adj-gallery |
| $R^{\times}$ | il gruppo delle unità di un anello $R$ | @sec:adj-gallery |
| $\Delta$ | il funtore diagonale da una categoria al suo prodotto con sé stessa | @sec:adj-gallery |
| $Z^Y$ | l'insieme delle applicazioni da $Y$ a $Z$ | @sec:adj-gallery |
| $f_\ast$ | l'immagine diretta dei sottoinsiemi tramite un'applicazione $f$ | @sec:adj-gallery |
| $f^\ast$ | la controimmagine dei sottoinsiemi tramite un'applicazione $f$ | @sec:adj-gallery |
| $\forall_f$ | l'aggiunto destro della controimmagine, l'insieme dei punti la cui intera fibra appartiene a un sottoinsieme | @sec:adj-gallery |
| $\beta X$ | la compattificazione di Stone-Čech di uno spazio $X$ | @sec:adj-reflective |
| $\lfloor r \rfloor$ | la parte intera di un numero reale $r$, il più grande intero minore o uguale a $r$ | @sec:adj-galois |
