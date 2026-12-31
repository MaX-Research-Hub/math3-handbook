---
title: Note
source: content/T1-elementary-number-theory/05-arithmetic-functions/notes.md
source_hash: "775139cf"
translator: agent
reviewed_by: ""
---

## Storia

La regola di Euclide per i numeri perfetti chiude il Libro IX degli Elementi [@joyce1996ix36], e i quattro numeri perfetti 6, 28, 496 e 8128 erano già noti nell'antichità. Thābit ibn Qurra, nel nono secolo, diede la regola per le coppie amichevoli dell'@exr:arf-amicable. Eulero dimostrò il viceversa della regola di Euclide in un articolo sui numeri amichevoli che scrisse intorno al 1747 e che fu pubblicato solo nel 1849, dopo la sua morte [@euler1849]. Dal 1996 la ricerca dei primi di Mersenne è un progetto condiviso su molti computer, e la sua tabella dei 52 primi di Mersenne noti è pubblica [@gimps].

Möbius enunciò la sua formula di inversione nel 1832, in un articolo sull'inversione delle serie di potenze [@mobius1832]. Le serie dell'@exr:arf-lambert provengono da quell'articolo. Dirichlet trovò il valore medio di $\tau(n)$ con l'errore $O(\sqrt{x})$ nel 1849, con il metodo dell'iperbole, e nello stesso articolo trovò il valore medio di $\varphi(n)$ [@dirichlet1849].

## Dove porta

Il Capitolo 10 usa $\Lambda$ per definire la funzione di Chebyshev $\psi(x)$, dimostra le stime di Chebyshev per il numero dei primi, e usa i polinomi ciclotomici della @sec:arf-mobius per trovare infiniti primi $\equiv 1 \pmod n$. Enuncia anche il teorema dei numeri primi. Il Capitolo 11 dimostra il test di Lucas e Lehmer per i numeri di Mersenne. In T3 il prodotto di Dirichlet diventa il prodotto delle serie di Dirichlet $\sum f(n) n^{-s}$, la serie di $\mu$ è $1/\zeta(s)$, e le somme della @sec:arf-averages diventano l'inizio della teoria analitica dei numeri. Il conteggio della @prop:arf-irreducible-count ritorna in A5, con i campi finiti.

## Altri libri

[@hardy2008, Capitoli 16-18] tratta le funzioni aritmetiche, l'inversione di Möbius e i valori medi di $\tau$, $\sigma$ e $\varphi$, con molte più stime. [@irelandrosen1990, Capitolo 2] è una breve esposizione delle funzioni moltiplicative, dell'inversione di Möbius e dei numeri perfetti. [@nivenzuckerman1991, Capitolo 4] copre gli stessi argomenti con molti esercizi.
