---
title: Riepilogo
source: content/G3-curves-and-surfaces/04-first-fundamental-form/summary.md
source_hash: "6e8c400a"
translator: agent
reviewed_by: ""
---

- La prima forma fondamentale di una superficie regolare è il prodotto scalare di $\mathbb{R}^3$ ristretto a ogni piano tangente (@def:ffm-first-fundamental-form). In una carta ha coefficienti $E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle$, $F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle$, $G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$, con matrice $J^{\mathsf T}J$ e determinante $EG - F^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2$ (@eq:ffm-gram). Un cambio di carta trasforma la matrice in $D\boldsymbol{\phi}^{\mathsf T} M\,D\boldsymbol{\phi}$ (@eq:ffm-change).
- Una superficie di rotazione con profilo di velocità unitaria ha $E = f^2$, $F = 0$, $G = 1$ (@prop:ffm-revolution). La sfera in latitudine e longitudine ha $E = \cos^2\varphi$, $F = 0$, $G = 1$ (@eq:ffm-sphere).
- Le lunghezze delle curve e gli angoli tra curve su una superficie derivano da $E$, $F$, $G$ (@def:ffm-length, @eq:ffm-angle). Le curve coordinate sono ortogonali dove $F = 0$. Una lossodromia sulla sfera incontra tutti i meridiani con lo stesso angolo e avvolge ogni polo infinite volte (@prop:ffm-loxodrome).
- L'area di una regione è l'integrale di $\sqrt{EG - F^2}$ (@def:ffm-area) e non dipende dalla carta (@thm:ffm-area-invariant). Il toro ha area $4\pi^2AR$ e una calotta di altezza $h$ della sfera unitaria ha area $2\pi h$.
- Un'isometria conserva la prima forma fondamentale, e due superfici sono localmente isometriche esattamente quando hanno carte con gli stessi $E$, $F$, $G$ (@thm:ffm-isometry-criterion). Il piano è localmente isometrico al cilindro e al cono, e l'elicoide al catenoide, con una famiglia di superfici con gli stessi coefficienti (@prop:ffm-helicoid-catenoid).
- Un'applicazione conforme moltiplica la prima forma fondamentale per $\lambda^2$ (@def:ffm-conformal, @thm:ffm-conformal-criterion). La proiezione stereografica e la proiezione di Mercatore sono conformi e, sulla carta di Mercatore, le lossodromie sono rette (@prop:ffm-stereographic-conformal, @prop:ffm-mercator). La proiezione di Archimede sul cilindro è equiareale (@thm:ffm-archimedes) e un'applicazione conforme ed equiareale è un'isometria locale (@thm:ffm-conformal-equiareal).
- La distorsione di un'applicazione in un punto è la coppia di valori singolari del suo differenziale, rappresentata dall'indicatrice di Tissot (@prop:ffm-tissot). Ogni superficie ha coordinate isoterme, con $E = G$ e $F = 0$ (@thm:ffm-isothermal-existence, enunciato qui), quindi due superfici qualsiasi sono localmente conformi tra loro.
- Al computer, le differenze centrali danno $E$, $F$, $G$, la lunghezza di una curva su una superficie e l'area con la regola del punto medio, il cui errore sulla sfera è vicino a $\pi^3/(6n^2)$ (@alg:ffm-coefficients).
