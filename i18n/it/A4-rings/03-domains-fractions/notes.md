---
title: Note
source: content/A4-rings/03-domains-fractions/notes.md
source_hash: "2891622a"
translator: agent
reviewed_by: ""
---

## Storia

La regola $(a + b)^p \equiv a^p + b^p$ modulo un primo $p$ è antica. Gauss dimostrò nell'articolo 51 delle *Disquisitiones Arithmeticae* che $(a + b + c + \cdots)^p \equiv a^p + b^p + c^p + \cdots \pmod p$, e da ciò dedusse il teorema di Fermat [@gauss1801]. L'@exr:idom-gauss-fermat segue la sua dimostrazione. L'applicazione di Frobenius della @sec:idom-frobenius è la stessa regola, letta come omomorfismo di anelli.

La norma di $a + b\sqrt d$ è ancora più antica. Brahmagupta conosceva l'identità dell'@exr:idom-norm-mult già nel VII secolo, e la usava per ottenere nuove soluzioni di $x^2 - dy^2 = \pm 1$ da quelle già note. Fermat propose il caso $d = 61$ come problema nel 1657, e Lagrange diede la prima dimostrazione pubblicata che una soluzione esiste sempre [@lenstra2002]. Nel linguaggio di questo capitolo, si tratta di domande sugli elementi invertibili di $\mathbb{Z}[\sqrt d]$.

Gli anelli di interi algebrici come $\mathbb{Z}[\sqrt{-5}]$ nascono dall'aritmetica nel XIX secolo. Kummer scoprì che la fattorizzazione unica non vale in alcuni di essi, e la ripristinò con i suoi numeri ideali. Dedekind sostituì i numeri ideali con gli ideali [@kleiner1998]. L'esempio introduttivo $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ è il caso elementare standard.

Steinitz diede la prima teoria astratta dei campi nel 1910 [@steinitz1910]. Definì la caratteristica e il campo primo, e dimostrò che ogni campo contiene $\mathbb{Q}$ oppure uno degli $\mathbb{F}_p$.

## Dove porta questo capitolo

Il Capitolo 4 si chiede quando un elemento di un dominio si scompone in primi in un solo modo. Usa la norma e il pacchetto `quadint` per mostrare che $\mathbb{Z}[i]$ ha fattorizzazione unica e che $\mathbb{Z}[\sqrt{-5}]$ non ce l'ha. Il Capitolo 5 dimostra il lemma di Gauss, che confronta la scomposizione in $R[x]$ e in $(\operatorname{Frac} R)[x]$. Quindi il campo delle frazioni di questo capitolo è lo strumento che trasporta un problema da $\mathbb{Z}[x]$ a $\mathbb{Q}[x]$.

L'applicazione di Frobenius ritorna in A5. Lì è un automorfismo di ogni campo finito, e genera il gruppo di Galois di $\mathbb{F}_{p^n}$ su $\mathbb{F}_p$. Gli anelli di frazioni della @sec:idom-localization sono l'inizio della localizzazione, che A7 sviluppa per tutti gli anelli commutativi e per i moduli.

## Altri libri

[@dummitfoote2004, Sezione 7.5] costruisce gli anelli di frazioni $D^{-1}R$ per un anello commutativo $R$ e un insieme moltiplicativo $D$ di non divisori dello zero, e dimostra la proprietà universale richiesta dall'@exr:idom-universal-localization. Il campo delle frazioni di un dominio è il suo esempio principale. [@dummitfoote2004, Sezione 7.1] definisce i domini d'integrità e dimostra che un dominio finito è un campo.
