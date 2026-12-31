---
title: Note
source: content/T1-elementary-number-theory/01-integers-mod-n/notes.md
source_hash: "96331449"
translator: agent
reviewed_by: ""
---

## Storia

I problemi con i resti sono antichi. Il problema di Sunzi, contenuto in un manuale cinese scritto tra il terzo e il quinto secolo, chiede un numero con resti assegnati modulo 3, 5 e 7. Il metodo di Garner nella @sec:zn-computing lo risolve modulo per modulo. Ma per lungo tempo ognuno di questi problemi fu risolto per conto suo, senza un linguaggio comune.

Gauss diede quel linguaggio nelle sue *Disquisitiones Arithmeticae* del 1801 [@gauss1801]. Introduse la parola modulo e il simbolo $\equiv$ nei primi due articoli. La Sezione 2 del libro tratta le congruenze del primo grado e i loro sistemi, con i risultati della @sec:zn-linear e della @sec:zn-crt. Nell'articolo 43 Gauss dimostrò che una congruenza di grado $m$ modulo un primo ha al massimo $m$ radici, e disse che il primo a scoprirlo era stato Lagrange. Osservò che il teorema non vale per moduli composti.

Il teorema di Wilson ha una storia curiosa, raccontata da Weil [@weil1984]. Edward Waring lo enunciò nelle sue *Meditationes Algebraicae* del 1770 e lo attribuì al suo studente John Wilson, ma nessuno dei due aveva una dimostrazione. Lagrange lo dimostrò nel 1771 confrontando i coefficienti di due polinomi, l'idea dell'@exr:zn-wilson-history. Negli articoli 76-78 Gauss raccontò questa storia e dimostrò il teorema accoppiando gli inversi. Nell'articolo 78 enunciò il risultato dell'@exr:zn-gauss-product sul prodotto degli elementi invertibili modulo un $n$ qualsiasi.

Kurt Hensel introdusse i numeri $p$-adici nel 1897 [@hensel1897]. Scrisse un numero come una serie $a_0 + a_1 p + a_2 p^2 + \dots$ in potenze di un primo e ne determinò le cifre una alla volta, come nella @fig:zn-hensel-tree. Il sollevamento del @thm:zn-hensel è un passo di quella costruzione, e il risultato sui numeri $p$-adici porta il suo nome.

Harvey Garner propose nel 1959 di costruire calcolatori che memorizzano un intero con i suoi resti modulo vari moduli coprimi [@garner1959]. Le somme e i prodotti si calcolano allora in ogni modulo nello stesso tempo, senza riporti tra loro, e l'@alg:zn-crt converte i resti nelle cifre ordinarie. I programmi moderni usano la stessa idea per moltiplicare numeri enormi. La ricerca del modo più breve di calcolare $x^e$, le catene di addizioni della @sec:zn-computing, è trattata a fondo da Knuth [@knuth1997, Sezione 4.6.3].

## Dove porta

Il resto del volume lavora dentro $(\mathbb{Z}/n\mathbb{Z})^{\times}$. Il Capitolo 2 studia gli ordini degli elementi invertibili, dimostra con il @thm:zn-lagrange che $(\mathbb{Z}/p\mathbb{Z})^{\times}$ ha un elemento le cui potenze danno ogni elemento invertibile, e determina per quali $n$ questo vale. I Capitoli 3 e 4 chiedono quali elementi invertibili sono quadrati, e il conteggio delle radici della @prop:zn-root-count ritorna per $x^2 \equiv a$. Il Capitolo 11 riconosce i numeri primi con l'elevamento al quadrato ripetuto, fattorizza numeri e torna all'RSA, che usa il teorema di Eulero, l'@alg:zn-power-mod e l'@alg:zn-crt. Il pacchetto `modarith` è importato in tutti. Fuori da questo volume, A3 tratta $(\mathbb{Z}/n\mathbb{Z})^{\times}$ come un gruppo, e T2 e T5 proseguono con i numeri $p$-adici di Hensel.

## Altri libri

[@irelandrosen1990, Capitoli 3 e 4] tratta le congruenze, il teorema cinese dei resti come enunciato sugli anelli, e la struttura degli elementi invertibili modulo $n$, a un ritmo più sostenuto e con più algebra. [@nivenzuckerman1991, Capitolo 2] tratta le congruenze, il teorema cinese dei resti, i moduli che sono potenze di un primo e il calcolo veloce, con molti esercizi, e prosegue con le radici primitive.
