---
title: "Collegamento: grado di trascendenza"
source: content/G6-riemann-surfaces/08-algebraic-curves/08-acrv-link-a5.md
source_hash: "fc1f69e6"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge A5. Il resto del volume non la usa.

## I campi che si incontrano {#sec:acrv-link-a5-fields link=A5}

Quali campi sono campi di funzioni di superfici di Riemann compatte? In termini di A5, il @thm:acrv-finite-extension dice che $\mathcal{M}(X)$ è un'estensione finita di $\mathbb{C}(f)$ (@def:fext-finite), e che $f$ è trascendente su $\mathbb{C}$ (@def:fext-algebraic). Quindi $\{ f \}$ è una base di trascendenza di $\mathcal{M}(X)$ su $\mathbb{C}$ (@def:aclo-basis), e il grado di trascendenza è $1$. Vale anche il viceversa.

::: proposition prop:acrv-transcendence (Campi di grado di trascendenza 1) {lean="none: Mathlib does not build a compact Riemann surface from a function field of transcendence degree 1"}
Sia $L/\mathbb{C}$ un'estensione di campi generata da un numero finito di elementi e di grado di trascendenza $1$. Allora $L$ è isomorfo a $\mathcal{M}(X)$ su $\mathbb{C}$ per una superficie di Riemann compatta $X$, unica a meno di applicazioni biolomorfe.
:::

::: proof
Sia $\{ x \}$ una base di trascendenza. Allora $L$ è generato su $\mathbb{C}(x)$ da un numero finito di elementi algebrici, quindi $L/\mathbb{C}(x)$ è finita. La caratteristica è $0$, quindi l'estensione è separabile, e il @thm:sepn-primitive-element dà un $w$ tale che $L = \mathbb{C}(x)(w)$. Sia $m$ il polinomio minimo di $w$ su $\mathbb{C}(x)$ (@def:fext-minimal-polynomial). Come nella dimostrazione del @thm:acrv-primitive, $m$ è un fattore di $\mathbb{C}(x)$ per un polinomio irriducibile $P \in \mathbb{C}[x, y]$, e $L \cong \mathbb{C}(x)[y]/(P)$. Questo è $\mathcal{M}(X_P)$ per la parte 2 del @thm:acrv-equivalence, e la parte 1 dà l'unicità.
:::

Quindi le superfici di Riemann compatte a meno di applicazioni biolomorfe sono la stessa cosa di questi campi a meno di isomorfismi su $\mathbb{C}$. Per una superficie iperellittica, l'estensione $\mathcal{M}(X)$ di $\mathbb{C}(x)$ ha grado $2$, e il suo gruppo di Galois è generato da $y \mapsto -y$.
