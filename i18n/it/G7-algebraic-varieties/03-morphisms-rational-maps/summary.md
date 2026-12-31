---
title: Riepilogo
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/summary.md
source_hash: "46aa359c"
translator: agent
reviewed_by: ""
---

- La circonferenza è una retta travestita se si aggiungono i punti all'infinito: per $\operatorname{char} k \ne 2$ la circonferenza proiettiva è isomorfa a $\mathbb{P}^1$ (@ex:mrat-circle). La circonferenza affine privata di $P$ è la retta privata dei punti con $t^2 = -1$.
- Una funzione regolare è vicino a ogni punto un quoziente di forme dello stesso grado. Una sola formula potrebbe non bastare per tutta la varietà (@ex:mrat-two-formulas).
- Su una varietà affine $X$ le funzioni regolari sono l'anello delle coordinate $k[X]$, e su $D(f)$ sono $k[X]_f$ (@thm:mrat-affine-regular).
- I morfismi verso una varietà affine $Y$ corrispondono agli omomorfismi di $k$-algebre $k[Y] \to \mathcal{O}_X(X)$ (@prop:mrat-to-affine). Il piano privato dell'origine non è affine (@prop:mrat-punctured).
- L'embedding di Segre rende $\mathbb{P}^n \times \mathbb{P}^m$ una varietà proiettiva, i cui insiemi chiusi hanno equazioni biomogenee (@prop:mrat-segre). Le diagonali e i grafici sono chiusi (@prop:mrat-graph).
- Per ogni varietà $Y$ la proiezione $\mathbb{P}^n \times Y \to Y$ manda insiemi chiusi in insiemi chiusi (@thm:mrat-complete). Quindi le immagini di varietà proiettive sono chiuse, e le funzioni regolari su una varietà proiettiva irriducibile sono costanti (@cor:mrat-constant).
- L'embedding di Veronese trasforma le ipersuperfici di grado $d$ in sezioni iperpiane (@prop:mrat-veronese).
- Un'applicazione razionale di una varietà irriducibile è definita su un aperto non vuoto. Il suo dominio di definizione si determina con tutti i rappresentanti (@def:mrat-domain).
- Le applicazioni razionali dominanti $X \dashrightarrow Y$ corrispondono agli omomorfismi $k(Y) \to k(X)$ (@thm:mrat-function-fields). Due varietà irriducibili sono birazionali esattamente quando hanno aperti non vuoti isomorfi (@cor:mrat-birational).
- Se $\operatorname{char} k \ne 2$, le quadriche irriducibili sono razionali (@prop:mrat-quadric), mentre la cubica $y^2 = x^3 - x$ non lo è (@prop:mrat-cubic-not-rational). Una curva con un'applicazione dominante da $\mathbb{P}^1$ è razionale (@cor:mrat-luroth).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{O}_X(U)$ | l'anello delle funzioni regolari sull'aperto $U \subseteq X$ | @sec:mrat-regular |
| $\mathcal{O}_{X,p}$ | l'anello locale di $X$ in $p$, con l'ideale massimale $\mathfrak{m}_p$ | @sec:mrat-regular |
| $\sigma$, $\Sigma_{n,m}$ | l'embedding di Segre di $\mathbb{P}^n \times \mathbb{P}^m$ e la sua immagine | @sec:mrat-products |
| $\Delta_Y$, $\Gamma_\varphi$ | la diagonale di $Y$ e il grafico di $\varphi$ | @sec:mrat-products |
| $\nu_d$ | l'embedding di Veronese con tutti i monomi di grado $d$ | @sec:mrat-veronese |
| $X \dashrightarrow Y$ | un'applicazione razionale | @sec:mrat-rational |
| $\operatorname{dom} \varphi$ | il dominio di definizione di $\varphi$ | @sec:mrat-rational |
| $k(X)$ | il campo delle funzioni della varietà irriducibile $X$ | @sec:mrat-rational |
| $\kappa$ | la trasformazione di Cremona quadratica di $\mathbb{P}^2$ | @sec:mrat-rational-varieties |
