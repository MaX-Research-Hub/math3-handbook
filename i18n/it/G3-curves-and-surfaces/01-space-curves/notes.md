---
title: Note
source: content/G3-curves-and-surfaces/01-space-curves/notes.md
source_hash: "4eab213c"
translator: agent
reviewed_by: ""
---

## Storia

Nel XVIII secolo le curve nello spazio erano chiamate curve di doppia curvatura, poiché si allontanano da due piani insieme. Michel-Ange Lancret lesse una memoria su queste curve nel 1802, pubblicata nel 1806 [@lancret1806]. Descriveva le curve con la tangente che forma un angolo costante con una direzione fissa, le eliche generalizzate del @thm:scv-lancret.

Il triedro mobile arrivò mezzo secolo dopo. Jean Frédéric Frenet scrisse le derivate dei coseni della tangente, della normale principale e della binormale nella sua tesi del 1847, e ne pubblicò un estratto nel 1852 [@frenet1852]. Joseph Alfred Serret trovò da solo le stesse formule e le pubblicò nel 1851 [@serret1851] (@exr:scv-frenet-paper, @exr:scv-serret-paper). L'articolo di Frenet contiene inoltre il centro della sfera osculatrice del @thm:scv-spherical. Joseph Bertrand chiese nel 1850 quali curve hanno le normali principali in comune con un'altra curva, e trovò la relazione lineare tra le curvature dell'@exr:scv-bertrand [@bertrand1850].

In questi articoli la curvatura e la torsione fissano una curva perché le equazioni di Frenet determinano il triedro passo dopo passo. Per dimostrarlo serve un teorema sull'esistenza e l'unicità delle soluzioni delle equazioni differenziali. Émile Picard diede il metodo delle approssimazioni successive nel 1890 [@picard1890]. Ernst Lindelöf allargò nel 1894 l'intervallo in cui il metodo converge [@lindelof1894]. La nostra dimostrazione del @thm:scv-linear-ode è la loro, applicata a un sistema lineare.

## Dove porta

Il Capitolo 2 resta nel piano, dove la curvatura ha un segno e una curva chiusa ha un indice di rotazione. Il Capitolo 5 misura quanto una superficie si piega con la curvatura normale delle curve su di essa. Il Capitolo 7 dimostra la parte di unicità di un teorema fondamentale per le superfici, il teorema di Bonnet, l'analogo del @thm:scv-fundamental, con le equazioni di Gauss e Codazzi come condizione sui dati. Il Capitolo 8 divide la curvatura di una curva su una superficie in una parte geodetica e una parte normale, $\kappa^2 = \kappa_g^2 + \kappa_n^2$, e risolve le equazioni delle geodetiche con il metodo della @sec:scv-numeric. N4 tratta i sistemi lineari e la loro soluzione numerica in generale, e G8 usa i triedri mobili in geometria riemanniana.

## Altri libri

[@docarmo2016, Sezioni 1-5 e 1-6] enuncia il teorema fondamentale e dà la forma canonica, con esercizi sulle curve di Bertrand, le evolventi e le curve sferiche. [@pressley2010, Capitolo 2] tratta le curve nello spazio con molti esempi svolti. [@montiel2009, Capitolo 1] tratta le curve piane e quelle nello spazio a un ritmo più sostenuto, per un lettore che vuole più teoremi. Mathlib contiene il prodotto vettoriale `crossProduct` di vettori `Fin 3 → R` con le sue identità, e i gruppi ortogonale e ortogonale speciale `Matrix.orthogonalGroup` e `Matrix.specialOrthogonalGroup` [@mathlib2026].
