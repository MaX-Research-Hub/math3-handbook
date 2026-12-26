---
title: Il conteggio di Brauer
source: content/A8-representations-of-finite-groups/11-modular-representations/03-modr-count.md
source_hash: "dc14b30e"
translator: agent
reviewed_by: ""
---

Su $\mathbb{C}$ il numero di rappresentazioni irriducibili è il numero delle classi (@thm:chor-basis). In caratteristica $p$ alcune classi vengono escluse dal conteggio.

## Le classi $p$-regolari

::: definition def:modr-p-regular (Elementi $p$-regolari)
Sia $p$ un numero primo. Un elemento $g \in G$ è un **elemento $p$-regolare** se $p$ non divide il suo ordine. Una classe è **$p$-regolare** se i suoi elementi lo sono.
:::

::: lean def:modr-p-regular
:::

Ogni $g$ è un prodotto $g = g_pg_{p'}$ di potenze di $g$ che commutano tra loro, dove l'ordine di $g_p$ è una potenza di $p$ e $g_{p'}$ è $p$-regolare. Infatti, sia $p^bc$ l'ordine di $g$, con $p \nmid c$, e scegliamo interi $u, v$ tali che $up^b + vc = 1$. Poniamo $g_{p'} = g^{up^b}$ e $g_p = g^{vc}$.

Le classi di $S_4$ sono quelle di $1$, $(1\,2)$, $(1\,2)(3\,4)$, $(1\,2\,3)$ e $(1\,2\,3\,4)$. Per $p = 2$, le classi $p$-regolari sono quelle di $1$ e $(1\,2\,3)$. Per $p = 3$, tutte tranne la classe di $(1\,2\,3)$ sono $p$-regolari (@fig:modr-regular-classes).

::: figure fig:modr-regular-classes {fig=a8-modr-regular-classes width=0.9}
Le cinque classi di $S_4$, con le loro dimensioni, evidenziate quando sono $p$-regolari. Per $p = 2$ due classi sono evidenziate, per $p = 3$ sono quattro.
:::

## Il conteggio

::: theorem thm:modr-number-simples (Il conteggio di Brauer dei moduli semplici) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Sia $k$ algebricamente chiuso di caratteristica $p$. Allora il numero dei $k[G]$-moduli semplici, a meno di isomorfismo, è il numero delle classi $p$-regolari di $G$.
:::

La dimostrazione confronta due spazi. Per un'algebra $A$, sia $[A, A]$ il sottospazio generato dagli elementi $ab - ba$, e sia $T(A)$ l'insieme degli $a \in A$ tali che $a^{p^n} \in [A, A]$ per un certo $n \ge 0$.

::: proof
**Passo 1.** Siano $a, b \in A$. Sviluppiamo $(a + b)^p$ nelle $2^p$ parole di lunghezza $p$ in $a$ e $b$. Ruotando una parola si ottiene una parola con la stessa immagine modulo $[A, A]$, poiché $xy \equiv yx$. Una parola che non è $a^p$ né $b^p$ ha $p$ rotazioni distinte, poiché $p$ è primo. Quindi queste parole si raggruppano in insiemi di $p$ termini congruenti, e ogni insieme ha somma $0$ poiché $p = 0$ in $k$. Quindi
$$ (a + b)^p \equiv a^p + b^p \pmod{[A, A]} . $$
Inoltre $(ab)^p = a\bigl(b(ab)^{p-1}\bigr) \equiv \bigl(b(ab)^{p-1}\bigr)a = (ba)^p$, quindi $(ab - ba)^p \equiv (ab)^p - (ba)^p \equiv 0$, usando $(-1)^p \equiv -1$. Quindi $c^p \in [A, A]$ per ogni $c \in [A, A]$, e da $x \equiv y$ segue $x^p \equiv y^p$. Se $a^{p^n}$ appartiene a $[A, A]$, allora vi appartiene anche $a^{p^N}$ per ogni $N \ge n$. Quindi $T(A)$ è un sottospazio che contiene $[A, A]$. Contiene ogni elemento nilpotente, quindi contiene $J(A)$.

**Passo 2.** Sia $A = k[G]$ e $B = A/J \cong M_{n_1}(k) \times \dots \times M_{n_l}(k)$, come nella @sec:modr-indecomposable. Sia $\pi: A \to B$ la proiezione sul quoziente. Allora $\pi(T(A)) \subseteq T(B)$. Viceversa, se $\pi(a)^{p^n} \in [B, B] = \pi([A, A])$, allora $a^{p^n} = c + j$ con $c \in [A, A]$ e $j \in J$. Per $N$ sufficientemente grande, $j^{p^N} = 0$, quindi $a^{p^{n+N}} \equiv c^{p^N} \equiv 0$ per il Passo 1. Quindi $T(A) = \pi^{-1}(T(B))$, e $A/T(A) \cong B/T(B)$.

**Passo 3.** Per $M = M_n(k)$, i commutatori $E_{ij} = E_{ij}E_{jj} - E_{jj}E_{ij}$ con $i \ne j$ e $E_{ii} - E_{jj} = E_{ij}E_{ji} - E_{ji}E_{ij}$ generano le matrici di traccia $0$. La traccia annulla $[M, M]$, quindi $[M, M]$ è lo spazio delle matrici di traccia $0$. Se $a$ ha autovalori $\lambda_i$, allora $\operatorname{tr}(a^p) = \sum \lambda_i^p = (\operatorname{tr} a)^p$. Quindi $a \in T(M)$ esattamente quando $\operatorname{tr} a = 0$, e $T(M)$ ha codimensione $1$. Poiché $T(B)$ è il prodotto degli spazi $T(M_{n_i}(k))$, $\dim B/T(B) = l$, il numero dei moduli semplici.

**Passo 4.** In $A = k[G]$, $gh - hg = x - hxh^{-1}$ con $x = gh$. Quindi $[A, A]$ è il sottospazio generato dalle differenze di elementi coniugati, e le classi danno una base di $A/[A, A]$. Sia $g = g_pg_{p'}$, dove $g_p$ ha ordine $p^b$. Allora $(g - g_{p'})^{p^b} \equiv g^{p^b} - g_{p'}^{p^b} = 0$, quindi $g \equiv g_{p'} \pmod{T(A)}$. Quindi le classi $p$-regolari generano $A/T(A)$. Siano $x_1, \dots, x_l$ i loro rappresentanti, e sia $a = \sum \lambda_ix_i \in T(A)$. Allora $a^{p^n} \in [A, A]$ per ogni $n$ sufficientemente grande. Scegliamo un $n$ di questo tipo con $x^{p^n} = x$ per ogni $x$ $p$-regolare. Per il Passo 1, $a^{p^n} \equiv \sum \lambda_i^{p^n}x_i$, quindi ogni $\lambda_i^{p^n} = 0$. Quindi le classi $p$-regolari danno una base di $A/T(A)$, e i Passi 2 e 3 concludono la dimostrazione.
:::

Il teorema vale anche quando $k$ contiene una radice primitiva $m$-esima dell'unità, dove $m$ è il più grande divisore di $|G|$ primo rispetto a $p$ [@serre1977, Parte III]. Non dimostriamo questa versione.

## Esempi

Per $S_3$ e $p = 2$, le classi $p$-regolari sono quelle di $1$ e $(1\,2\,3)$: i moduli semplici sono il modulo banale e $V_0$. Per $p = 3$, sono quelle di $1$ e $(1\,2)$: il modulo banale e il modulo segno. Per $S_4$ e $p = 2$, ce ne sono due: il modulo banale e $V_0$ attraverso $S_4 \to S_3$, come nella @sec:modr-indecomposable.

Per $S_4$ e $p = 3$, ce ne sono quattro. Due sono il modulo banale e il modulo segno. Sia $W \subset k^4$ lo spazio dei vettori con somma $0$. Poiché $4 \ne 0$ in $k$, il vettore $(1, 1, 1, 1)$ non appartiene a $W$. Il gruppo $V_4$ agisce su $k^4$ come su sé stesso. Quindi $k^4$ è la somma di quattro rette, su cui $V_4$ agisce tramite i suoi quattro caratteri a valori $\pm 1$, e $W$ è la somma di quelli non banali. Un sottomodulo di $W$ è una somma di alcune di queste rette, e i $3$-cicli le permutano in un'unica orbita. Quindi $W$ è semplice di dimensione $3$, e lo è anche $W \otimes \operatorname{sgn}$. I due moduli sono diversi, poiché $(1\,2)$ ha traccia $1$ su $W$ e $-1$ su $W \otimes \operatorname{sgn}$. Le dimensioni $1, 1, 3, 3$ sono quelle dell'@alg:modr-brauer nella @sec:modr-decomposition.

Per $A_4$ e $p = 2$, le classi $2$-regolari sono quelle di $1$, $(1\,2\,3)$ e $(1\,3\,2)$. Per la @prop:modr-p-group, $V_4$ agisce come l'identità, quindi i moduli semplici sono quelli di $C_3$. Su $\mathbb{F}_4$ ce ne sono tre, tutti di dimensione $1$, su cui $(1\,2\,3)$ agisce come $1$, $\omega$ e $\omega^2$, con $\omega^2 + \omega + 1 = 0$. Su $\mathbb{F}_2$ ce ne sono solo due, poiché $\omega \notin \mathbb{F}_2$.

::: check chk:modr-count
1. Elenca le classi $3$-regolari di $A_4$.
2. Scrivi $g = (1\,2\,3)(4\,5)$ in $S_5$ come $g_pg_{p'}$ per $p = 2$ e per $p = 3$.
3. Quanti moduli semplici $\overline{\mathbb{F}}_5[S_5]$ ci sono?
:::
