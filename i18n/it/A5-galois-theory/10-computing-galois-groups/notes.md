---
title: Note
source: content/A5-galois-theory/10-computing-galois-groups/notes.md
source_hash: "7f837283"
translator: agent
reviewed_by: ""
---

## Storia

Il discriminante dell'equazione di secondo grado è antico quanto la formula risolutiva, e i discriminanti di terzo e quarto grado arrivarono con le formule di Cardano e Ferrari. Come abbiamo detto nel Capitolo 8, Lagrange nel 1771 usò la risolvente cubica dell'equazione di quarto grado. Galois capì che una funzione delle radici che assume pochi valori sotto il gruppo, come $\delta$ o $\theta_1$, rivela se il gruppo è piccolo. Le risolventi della @def:cgal-resolvent trasformano quell'idea in un algoritmo.

Il legame tra numeri primi e gruppi arrivò più tardi. Dedekind mise in relazione la scomposizione di $f$ modulo $p$ con gli ideali primi del campo di una radice, in un lavoro sulla teoria degli ideali degli anni 1870. Frobenius associò a un primo la permutazione delle radici nel 1880, e dimostrò il teorema di densità per le sue divisioni (@exr:cgal-frobenius-divisions). Pubblicò l'articolo solo nel 1896 [@frobenius1896], dove attribuisce a Dedekind la scoperta indipendente della stessa permutazione. Frobenius congetturò la forma più forte con le classi di coniugio. Chebotarev la dimostrò all'inizio degli anni 1920, e la versione tedesca apparve nel 1926 [@chebotarev1926]. Artin usò l'idea della sua dimostrazione per la legge di reciprocità della teoria dei corpi di classe.

Hilbert [@hilbert1892] dimostrò il suo teorema di irriducibilità nel 1892, e con esso trovò polinomi su $\mathbb{Q}$ con gruppi $S_n$ e $A_n$ per ogni $n$. Noether si chiese nel 1918 se il metodo generico funzionasse per ogni gruppo. Šafarevič dimostrò nel 1954 che ogni gruppo finito risolubile si realizza su $\mathbb{Q}$. Negli anni 1980 il metodo di rigidità di Belyi, Fried, Matzat e Thompson realizzò la maggior parte dei gruppi semplici sporadici, tra cui il Mostro. Il gruppo di Mathieu $M_{23}$ è ancora aperto [@malle1999]. Stauduhar nel 1973 diede il metodo della discesa nel reticolo dei sottogruppi con le risolventi.

## Dove porta questo capitolo

Il Capitolo 11 costruisce una chiusura algebrica di ogni campo. Il Capitolo 12 raccoglie tutte le estensioni di Galois finite di $\mathbb{Q}$ in un unico gruppo profinito. In quel linguaggio il teorema di Kronecker-Weber dice che il più grande quoziente abeliano di $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ è $\varprojlim(\mathbb{Z}/n)^\times$. Nella teoria algebrica dei numeri la classe di Frobenius di un primo è definita per ogni estensione di Galois di campi numerici, attraverso gli ideali primi sopra $p$. Il teorema di Chebotarev vale anche in quel contesto, e insieme alla legge di reciprocità di Artin è alla base della teoria dei corpi di classe. La densità nel @thm:cgal-chebotarev deriva dalla funzione zeta del campo e dal suo comportamento in $s = 1$, come nel teorema di Dirichlet.

I sistemi di algebra computerizzata calcolano i gruppi di Galois con i metodi di questo capitolo. Scompongono modulo molti primi per indovinare il gruppo, e poi usano le risolventi o il metodo di Stauduhar per dimostrarlo. Il pacchetto `galoisgroup` compie i primi passi per il terzo e il quarto grado. Calcola i discriminanti con il risultante, sceglie il ramo dell'@alg:cgal-quartic, e conta gli schemi modulo i primi numeri primi. In Mathlib [@mathlib2026], `Cubic.discr` è il discriminante di un polinomio di terzo grado, e `Cubic.discr_eq_prod_three_roots` lo scrive come prodotto dei quadrati delle differenze delle radici (@exr:cgal-lean-cubic-disc). `Polynomial.Gal` è il gruppo di un polinomio, e `Polynomial.Gal.galActionHom` è la sua azione sulle radici.

## Altri libri

[@dummitfoote2004, Sezioni 14.6 e 14.8] calcolano i gruppi dei polinomi di terzo e di quarto grado con il discriminante e la risolvente cubica, ed enunciano il teorema di Dedekind e il teorema di Chebotarev con esempi. Serre [@serre1992, Capitolo 3] dimostra il teorema di irriducibilità di Hilbert e prosegue con il metodo di rigidità. Malle e Matzat [@malle1999] trattano in dettaglio il metodo di rigidità, con tabelle dei gruppi noti come realizzabili su $\mathbb{Q}$. Neukirch [@neukirch1999, Capitolo VII, Sezione 13] dimostra il teorema di Chebotarev con le funzioni zeta e le serie $L$ dei campi numerici.
