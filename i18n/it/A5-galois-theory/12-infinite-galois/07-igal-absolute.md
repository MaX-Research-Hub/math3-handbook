---
title: Il gruppo di Galois assoluto
source: content/A5-galois-theory/12-infinite-galois/07-igal-absolute.md
source_hash: "64347417"
translator: agent
reviewed_by: ""
---

Ogni estensione di Galois di un campo $K$ è contenuta in una più grande estensione di Galois. Il suo gruppo raccoglie tutti i gruppi di Galois di questo libro in una volta, come quozienti. Questa sezione gli dà un nome, lo calcola per i campi per cui è possibile e indica i libri che lo studiano su $\mathbb{Q}$.

## La più grande estensione di Galois

Sia $\overline{K}$ una chiusura algebrica di $K$. Per $\mathbb{F}_p$ ne abbiamo costruita una nella @sec:igal-closure-fp. Per $\mathbb{Q}$ il campo $\overline{\mathbb{Q}}$ dei numeri algebrici in $\mathbb{C}$ è una chiusura algebrica (@ex:fext-algebraic-numbers). Ogni campo $K$ ammette una chiusura algebrica (@thm:aclo-existence) e due qualsiasi sono isomorfe su $K$ (@thm:aclo-uniqueness).

Gli elementi di $\overline{K}$ separabili su $K$ formano un sottocampo $K^{\mathrm{sep}}$, la chiusura separabile (punto 3 del @cor:sepn-separable-tower). Questo sottocampo è normale su $K$, poiché i coniugati di un elemento separabile sono separabili. Quindi $K^{\mathrm{sep}}/K$ è di Galois. Quando $K$ è perfetto, per esempio di caratteristica 0 o finito, $K^{\mathrm{sep}} = \overline{K}$.

Il **gruppo di Galois assoluto** di $K$ è $G_K = \operatorname{Gal}(K^{\mathrm{sep}}/K)$, munito della topologia di Krull. Ogni estensione finita di Galois $E$ di $K$ si immerge in $K^{\mathrm{sep}}$ su $K$. Allora $\operatorname{Gal}(E/K)$ è il quoziente di $G_K$ per il sottogruppo normale aperto $\operatorname{Gal}(K^{\mathrm{sep}}/E)$, per il punto 4 del @thm:igal-fundamental quando $K^{\mathrm{sep}}$ è numerabile, come per $\mathbb{Q}$ e $\mathbb{F}_q$. Per $K^{\mathrm{sep}}$ non numerabile lo stesso vale una volta dimostrata la @prop:igal-extend con il lemma di Zorn, come si osserva dopo la sua dimostrazione. Quindi i gruppi di Galois finiti su $K$ sono esattamente i quozienti finiti di $G_K$ per sottogruppi normali aperti.

## Quattro campi

Per un campo finito la risposta è il @thm:igal-galois-fp. La sua dimostrazione funziona con $q$ al posto di $p$, quindi $G_{\mathbb{F}_q} \cong \widehat{\mathbb{Z}}$, topologicamente generato da $x \mapsto x^q$.

Per $\mathbb{R}$, il campo $\mathbb{C}$ è algebricamente chiuso per il @thm:ftgt-fta ed è algebrico su $\mathbb{R}$. Quindi $\overline{\mathbb{R}} = \mathbb{C}$ e $G_{\mathbb{R}} = \operatorname{Gal}(\mathbb{C}/\mathbb{R}) \cong \mathbb{Z}/2$, generato dal coniugio complesso. Per $\mathbb{C}$ stesso, $G_{\mathbb{C}}$ è banale.

Per $\mathbb{Q}$ non si conosce una descrizione completa di $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$. Il campo $\overline{\mathbb{Q}}$ è numerabile, quindi il @thm:igal-fundamental gli si applica. Ogni estensione di Galois di questo capitolo dà un quoziente di $G_{\mathbb{Q}}$:

- $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \cong \widehat{\mathbb{Z}}^\times$, per il @thm:igal-cyclotomic;
- $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \cong \mathbb{Z}_p^\times$, un quoziente del primo;
- il gruppo $(\mathbb{Z}/2)^{\mathbb{N}}$ della @prop:igal-square-roots, anch'esso un quoziente del primo, poiché $\sqrt p \in \mathbb{Q}^{\mathrm{ab}}$.

Il sottogruppo dei commutatori di $G_{\mathbb{Q}}$ ha come chiusura $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}^{\mathrm{ab}})$, per il teorema di Kronecker-Weber. Quindi il più grande quoziente abeliano di $G_{\mathbb{Q}}$ per un sottogruppo normale chiuso è $\widehat{\mathbb{Z}}^\times$. I quozienti non abeliani sono la parte difficile. Il problema inverso di Galois chiede se ogni gruppo finito sia un quoziente di $G_{\mathbb{Q}}$, cioè il gruppo di Galois di una qualche estensione finita di $\mathbb{Q}$. Šafarevič lo ha dimostrato per i gruppi risolubili. Per molti gruppi semplici è noto, e in generale è aperto.

## Dove va il gruppo di Galois assoluto

T2 *Teoria algebrica dei numeri* studia $G_{\mathbb{Q}}$ attraverso i suoi quozienti finiti. Un primo $p$ che non ramifica in un'estensione di Galois finita $E$ ha un elemento di Frobenius in $\operatorname{Gal}(E/\mathbb{Q})$, una classe di coniugio che si riduce a $x \mapsto x^p$ modulo $p$. Il teorema di Chebotarev stabilisce con quale frequenza compare ogni classe, e il Capitolo 10 lo usa per fare congetture sui gruppi di Galois. La teoria dei corpi di classe descrive il quoziente abeliano di $G_K$ per ogni campo di numeri $K$, così come il teorema di Kronecker-Weber fa per $\mathbb{Q}$. T4 *Curve ellittiche* fa agire $G_{\mathbb{Q}}$ sui punti di ordine $\ell^k$ di una curva ellittica. Questi punti formano $(\mathbb{Z}/\ell^k)^2$, e il limite inverso rispetto a $k$ è il modulo di Tate $\mathbb{Z}_\ell^2$. Quindi l'azione è un omomorfismo $G_{\mathbb{Q}} \to \operatorname{GL}_2(\mathbb{Z}_\ell)$, continuo rispetto alla topologia di Krull. Il carattere ciclotomico della @sec:igal-cyclotomic è la stessa costruzione per le radici dell'unità, con $\operatorname{GL}_1(\mathbb{Z}_\ell) = \mathbb{Z}_\ell^\times$.

::: check chk:igal-absolute
1. Qual è $G_{\mathbb{F}_9}$ e quale elemento lo genera topologicamente?
2. Perché $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q})$ è un quoziente di $G_{\mathbb{Q}}$? Indica il sottogruppo normale aperto.
3. Quali sono i sottogruppi aperti di $G_{\mathbb{R}}$ e quali campi fissano?
:::
