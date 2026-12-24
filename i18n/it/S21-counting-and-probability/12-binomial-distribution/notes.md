---
title: Note
source: content/S21-counting-and-probability/12-binomial-distribution/notes.md
source_hash: "c8c96030"
translator: agent
reviewed_by: ""
---

## Storia

Jakob Bernoulli studiò prove ripetute con una probabilità di successo fissa nel suo libro *Ars conjectandi*, stampato nel 1713, otto anni dopo la sua morte [@bernoulli1713]. La distribuzione del numero di successi viene da questo libro, e le prove portano oggi il suo nome [@miller2026b]. Nella Parte IV, Bernoulli dimostrò che la proporzione di successi si avvicina alla probabilità di successo con probabilità vicina a 1, quando il numero di prove è grande. Questa è la prima legge dei grandi numeri [@bernoulli1713], il fatto alla base della @fig:bdi-grow e dell'@exr:bdi-how-many.

Abraham de Moivre scoprì che per un numero grande di prove le barre della distribuzione binomiale seguono una curva a campana. Lo pubblicò in latino nel 1733 e in inglese nella seconda edizione del suo libro nel 1738 [@demoivre1738]. La curva è la curva normale di S22.

I nomi arrivarono dopo. Jeff Miller trova «prove di Bernoulli» in un libro di J. V. Uspensky del 1937. Il nome più antico della distribuzione era «legge binomiale». Karl Pearson usò il nome «distribuzione binomiale» in un articolo del 1895, e Ronald Fisher lo usò nel suo libro del 1925 [@miller2026b].

Il ragionamento dell'@ex:bdi-arbuthnot proviene da un breve articolo di John Arbuthnot presentato alla Royal Society nel 1710 [@arbuthnot1710]. Arbuthnot confrontò le nascite di maschi e femmine a Londra per 82 anni. Il suo articolo è forse il primo uso della probabilità per la statistica sociale, e il primo test di significatività formale [@oconnor2005ar]. Il problema dell'@ex:bdi-pepys giunse a Isaac Newton dal diarista Samuel Pepys [@mosteller1965].

## Dove porta questo capitolo

S22, *Statistica*, trasforma la @sec:bdi-decide in test di significatività con regole stabilite in anticipo. Usa anche la curva normale come approssimazione della distribuzione binomiale quando $n$ è grande. Il volume P1, *Probabilità*, dimostra la legge dei grandi numeri per tutte le variabili aleatorie con varianza finita. Studia inoltre il limite di $\operatorname{Bin}(n, p)$ quando $n$ cresce e $np$ resta fisso: è la distribuzione di Poisson.

## Altri libri

Grinstead e Snell [@grinstead1997, Capitoli 3 e 5] trattano le prove di Bernoulli e la distribuzione binomiale, con simulazioni di lancio di moneta, e il libro è gratuito. Blitzstein e Hwang [@blitzstein2019] ricavano la distribuzione binomiale con racconti e variabili indicatrici. Feller [@feller1968, capitolo VI] è la trattazione classica della distribuzione binomiale e della sua forma. Mosteller [@mosteller1965] contiene il problema di Pepys e altri brevi problemi su prove ripetute.
