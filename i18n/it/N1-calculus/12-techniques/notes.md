---
title: Note
source: content/N1-calculus/12-techniques/notes.md
source_hash: "4aa6ff1f"
translator: agent
reviewed_by: ""
---

## Storia

Gottfried Wilhelm Leibniz e Johann Bernoulli scrissero sull'integrazione delle funzioni razionali nel 1702 e nel 1703. Scomposero il denominatore in fattori e la frazione in parti semplici, come nel @thm:partial-fractions. Leibniz dubitava che $x^4 + a^4$ si scomponesse in fattori reali di secondo grado, e lo prese come un segno che alcune funzioni razionali richiedono nuove funzioni trascendenti. Infatti $x^4 + a^4 = (x^2 + \sqrt 2 a x + a^2)(x^2 - \sqrt 2 a x + a^2)$. La questione fu risolta quando Eulero e poi Gauss dimostrarono che ogni polinomio reale si scompone in fattori reali di grado 1 e 2.

John Wallis trovò il suo prodotto nel 1656 nell'*Arithmetica Infinitorum* [@wallis1656]. Conosceva le aree sotto $(1 - x^2)^n$ per interi $n$, che sono i nostri $W_{2n+1}$, e voleva l'area del quarto di disco, cioè il caso $n = \frac12$. Indovinò il valore per interpolazione tra i casi noti, senza una dimostrazione nel nostro senso. Il suo è il primo prodotto infinito per $\pi$ formato solo da numeri razionali.

Leonhard Eulero mostrò in un articolo scritto nel 1734 che $H_n - \ln n$ tende a una costante, e la calcolò a cinque decimali [@euler1740]. [@havil2003] racconta la storia di $\gamma$. Colin Maclaurin enunciò il criterio dell'integrale nel suo *Treatise of Fluxions* del 1742, e Augustin-Louis Cauchy gli diede la forma del @thm:integral-test.

Eulero trovò la funzione gamma in due lettere a Christian Goldbach del 1729 e 1730. La scrisse dapprima come prodotto infinito e poi come integrale, vicino all'@eq:tech-gamma [@davis1959]. Adrien-Marie Legendre le diede il nome e la lettera $\Gamma$ all'inizio del XIX secolo.

Abraham de Moivre studiò i coefficienti binomiali per problemi di probabilità. Intorno al 1730 scoprì che $n!$ è vicino a $C \, n^{n + 1/2} e^{-n}$ per una costante $C$ che calcolò solo numericamente [@oconnor2004m]. James Stirling trovò negli stessi anni, nel suo *Methodus Differentialis* del 1730, che $C = \sqrt{2\pi}$ [@stirling1730]. De Moivre usò poi la formula per approssimare la legge binomiale con la curva $e^{-x^2/2}$. Pierre-Simon Laplace calcolò $\int e^{-x^2} \, dx = \sqrt \pi$ in una memoria del 1774 sulla probabilità [@laplace1986], e la legge normale divenne un oggetto centrale della probabilità.

## Dove porta questo capitolo

Il Capitolo 13 calcola integrali che non hanno primitiva in forma chiusa, come $\int_0^1 e^{-x^2} \, dx$, con regole numeriche e stime dell'errore. Il Capitolo 14 dimostra la derivazione sotto il segno di integrale per famiglie più generali, con convergenza uniforme. Il Capitolo 15 dà le serie di Taylor che producono le serie asintotiche per $H_n$ e per $\ln n!$, e la formula di Eulero-Maclaurin raffina il @thm:integral-test in uno sviluppo. Il volume di analisi complessa calcola integrali come $\int_0^\infty \frac{\sin x}{x} \, dx = \frac\pi2$ con i residui, e studia $\Gamma$ come funzione di una variabile complessa. Il volume di probabilità usa il @thm:gaussian-integral per la legge normale e la formula di Stirling per il teorema del limite centrale della legge binomiale. Il volume sulla misura e l'integrazione sostituisce la maggior parte degli integrali impropri con integrali di Lebesgue.

## Altri libri

[@spivak2008, Capitolo 19] tratta l'integrazione in termini elementari, con fratti semplici, molte sostituzioni e il prodotto di Wallis negli esercizi. [@abbott2015, Sezioni 8.3 e 8.4] costruiscono la funzione gamma e dimostrano la formula di Stirling nello stile di questo capitolo. [@rudin1976, Capitolo 8] dimostra le proprietà principali di $\Gamma$ e la formula di Stirling. [@hairer2008, Capitolo II] segue Wallis, Eulero e Stirling con i loro calcoli originali. [@graham1994, Capitolo 9] confronta somme con integrali nello stile della @sec:tech-integral-test e dà le serie asintotiche di $H_n$ e $n!$. [@stillwell2010] colloca il prodotto di Wallis e il lavoro di Eulero nella loro storia.
