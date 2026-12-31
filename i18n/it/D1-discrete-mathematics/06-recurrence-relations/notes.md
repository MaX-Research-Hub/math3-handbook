---
title: Note
source: content/D1-discrete-mathematics/06-recurrence-relations/notes.md
source_hash: "942f2891"
translator: agent
reviewed_by: ""
---

## Storia

Leonardo di Pisa pose il problema dei conigli nel suo libro di aritmetica, il Liber Abaci del 1202 [@sigler2002]. Il nome «numeri di Fibonacci» arrivò molto dopo, da E. Lucas, che li studiò insieme ai numeri $L_n$ dell'@exr:rec-binet-identities in una lunga memoria del 1878 [@lucas1878]. Quella memoria contiene anche i fatti sulla divisibilità dell'@exr:rec-fibonacci-gcd. Lucas inventò anche le torri di Hanoi. Vendette il rompicapo come giocattolo nel 1883, sotto un falso nome, con la storia di un tempio in cui i sacerdoti spostano 64 dischi d'oro. La storia è stampata nel suo libro di giochi matematici [@lucas1893].

Il metodo delle Sezioni 2-4 si sviluppò nel XVIII secolo, nel lavoro di A. de Moivre, D. Bernoulli, L. Eulero e J. L. Lagrange sulle serie ricorrenti e sulle equazioni alle differenze. De Moivre conosceva la formula del @thm:binet già nel 1730. J. Binet la pubblicò nel 1843 [@binet1843], in una memoria sulle equazioni alle differenze lineari, e il suo nome le è rimasto associato. J. Steiner contò le regioni del piano e dello spazio tagliate da rette e piani nel 1826 [@steiner1826], come nella @prop:lines-regions e nell'@exr:rec-regions-space. D. D. Wall studiò i periodi dei numeri di Fibonacci modulo $m$ nel 1960 [@wall1960]. Diverse domande su di essi sono ancora aperte.

Le stesse equazioni $F_{2k} = F_k(2F_{k+1} - F_k)$ e $F_{2k+1} = F_k^2 + F_{k+1}^2$ dietro il raddoppio veloce derivano anche dalle potenze della matrice con righe $(1, 1)$ e $(1, 0)$, ed entrambe le idee appaiono nell'analisi degli algoritmi. G. Lamé usò i numeri di Fibonacci nel 1844 per stimare il numero di passi dell'algoritmo euclideo [@knuth1997, Sezione 4.5.3].

## Dove porta

Il Capitolo 7 risolve di nuovo le ricorrenze lineari con le funzioni generatrici e i fratti semplici, e risolve la regola di Catalan della Sezione 6, che non è lineare. Il Capitolo 16 tratta la regola divide et impera $T(n) = aT(n/b) + f(n)$ per ogni $n$. A1 Algebra lineare spiega i teoremi delle Sezioni 2 e 3. Lì le soluzioni di una regola omogenea di ordine $k$ formano uno spazio vettoriale di dimensione $k$. Il passo da $(a_n, \dots, a_{n+k-1})$ alla finestra successiva è una matrice, e i suoi autovalori sono le radici del polinomio caratteristico. Le equazioni differenziali lineari di N1, Capitolo 17, seguono lo stesso schema, con $e^{rx}$ al posto di $r^n$ e $x e^{rx}$ per una radice doppia. In teoria dei numeri, i numeri di Fibonacci e di Lucas danno test di primalità, e i periodi dell'@exr:rec-pisano conducono a problemi aperti.

## Altri libri

[@graham1994, Capitolo 1] inizia con le torri di Hanoi e le rette nel piano, e le risolve per tentativi e per induzione come nella Sezione 1. [@graham1994, Sezione 6.6] contiene molte identità per i numeri di Fibonacci. [@levin2019, Sezione 2.4] risolve le ricorrenze con il polinomio caratteristico al livello di questo capitolo, con molti esercizi. [@lovasz2003, Capitolo 4] è un capitolo breve e leggibile sui numeri di Fibonacci e la formula di Binet. [@stanley2012, Capitolo 4] tratta le ricorrenze lineari con le funzioni generatrici razionali, a un livello più elevato.
