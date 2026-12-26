---
title: Riepilogo
source: content/N2-multivariable-calculus/05-chain-rule/summary.md
source_hash: "4fdfefb7"
translator: agent
reviewed_by: ""
---

- La derivata di una composizione è la composizione delle derivate: $D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$ (@thm:chain-rule-rn). La dimostrazione maggiora i due resti e non divide mai per $\lVert \mathbf{k} \rVert$.
- In termini di matrici, $J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) J_{\mathbf{f}}(\mathbf{a})$, e ogni elemento è una somma sulle variabili intermedie (@thm:jacobian-product). Per matrici quadrate i determinanti si moltiplicano.
- La regola della catena richiede la derivata totale dell'applicazione esterna; le derivate parziali non bastano (@ex:chain-partials-not-enough).
- Lungo una curva, $(f \circ \boldsymbol{\gamma})' = \nabla f \cdot \boldsymbol{\gamma}'$. Quindi il gradiente è ortogonale a ogni curva di un insieme di livello (@prop:chain-gradient-level-set), e la derivazione implicita dà $y' = -F_x / F_y$.
- Per una funzione reale, $f(\mathbf{b}) - f(\mathbf{a}) = \nabla f(\mathbf{c}) \cdot (\mathbf{b} - \mathbf{a})$ per un punto $\mathbf{c}$ del segmento (@prop:chain-mvt-scalar). Per applicazioni a valori in $\mathbb{R}^m$ vale solo la disuguaglianza del valor medio $\lVert \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a}) \rVert \le M \lVert \mathbf{b} - \mathbf{a} \rVert$ (@thm:mean-value-inequality), che richiede il segmento nel dominio.
- Un'applicazione con derivata nulla su un insieme aperto connesso per cammini è costante (@prop:zero-derivative-constant-rn).
- Una funzione è omogenea di grado $k$ se e solo se $\mathbf{x} \cdot \nabla f(\mathbf{x}) = k f(\mathbf{x})$ (@prop:euler-homogeneous).
- Le applicazioni polare, cilindrica e sferica hanno determinanti jacobiani $r$, $r$ e $\rho^2 \sin\varphi$ (@prop:chain-spherical-determinant).
