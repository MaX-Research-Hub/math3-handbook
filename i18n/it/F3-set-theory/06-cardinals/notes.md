---
title: Note
source: content/F3-set-theory/06-cardinals/notes.md
source_hash: "383b2f04"
translator: agent
reviewed_by: ""
---

## Storia

Georg Cantor dimostrò nel 1878 che un quadrato e un segmento hanno la stessa potenza, cioè tanti punti l'uno quanti l'altro [@cantor1878]. Lo stesso articolo enuncia l'ipotesi del continuo. La sua ultima esposizione della teoria, i *Beiträge*, definisce il numero cardinale di un insieme come ciò che resta quando si astrae dalla natura e dall'ordine dei suoi elementi [@cantor1895]. La sua prima parte definisce la somma e il prodotto di numeri cardinali e ne dimostra le leggi. Definisce la potenza mediante le «Belegungen» di un insieme con un altro, le funzioni della @def:crd-power. Con gli sviluppi binari mostra che la potenza del continuo è $2^{\aleph_0}$, come nella @prop:crd-continuum. La sua Sezione 6 introduce il più piccolo cardinale transfinito $\aleph_0$, il numero cardinale dell'insieme dei cardinali finiti. La seconda parte del 1897 mostra che la seconda classe di numeri, l'insieme degli ordinali numerabili, ha il cardinale successore $\aleph_1$ [@cantor1897].

Gerhard Hessenberg dimostrò nel 1906 che $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$, nei suoi *Grundbegriffe der Mengenlehre* [@hessenberg1906]. Friedrich Hartogs dimostrò nel 1915 che per ogni insieme esiste un insieme ben ordinato che non si inietta in esso [@hartogs1915]. Lavorò con gli assiomi di Zermelo, senza scelta e senza rimpiazzamento, per cui il suo insieme ben ordinato non è un ordinale di von Neumann. Nello stesso articolo mostrò che se due insiemi qualsiasi sono confrontabili per grandezza, allora ogni insieme è ben ordinabile. Alfred Tarski dimostrò nel 1924 che se $A \times A \approx A$ per ogni insieme infinito $A$, allora vale l'assioma della scelta [@tarski1924].

## Dove porta questo capitolo

Il Capitolo 7 dimostra che l'assioma della scelta dà a ogni insieme un buon ordinamento, quindi ogni insieme ha un cardinale, e dimostra di nuovo il @thm:crd-union-bound con il lemma di Zorn. Il Capitolo 8 definisce la cofinalità di un ordinale. Mostra che $\aleph_{\alpha + 1}$ è regolare e $\aleph_\omega$ è singolare, dimostra il teorema di König $\kappa < \kappa^{\operatorname{cf} \kappa}$, che nasce dall'@exr:crd-aleph-omega-power, e deduce $2^{\aleph_0} \ne \aleph_\omega$. Il Capitolo 8 enuncia inoltre l'ipotesi del continuo e la sua forma generalizzata, e ciò che si sa sulla loro indipendenza.

Nell'analisi, i conti della @sec:crd-beth mostrano che la maggior parte delle funzioni da $\mathbb{R}$ a $\mathbb{R}$ non è continua, e che la maggior parte dei sottoinsiemi di $\mathbb{R}$ non è aperta.

## Altri libri

*Set Theory* di T. Jech [@jech2003, Capitolo 3] tratta l'aritmetica cardinale, con il teorema di Hessenberg e il buon ordinamento canonico delle coppie. *Set Theory* di K. Kunen [@kunen2011] e *Elements of Set Theory* di H. Enderton [@enderton1977] trattano lo stesso materiale a un ritmo più lento.
