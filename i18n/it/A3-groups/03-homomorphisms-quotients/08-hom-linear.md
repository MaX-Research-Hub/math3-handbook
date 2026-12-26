---
title: Il caso lineare
source: content/A3-groups/03-homomorphisms-quotients/08-hom-linear.md
source_hash: "0e334128"
translator: agent
reviewed_by: ""
---

## Spazi quoziente come gruppi quoziente {#sec:hom-linear-link link=A2}

Questa sezione collega il capitolo ai quozienti di A2, e il resto del libro non ne dipende. A2 costruisce lo [[quotient-space|spazio quoziente]] $V/W$ di uno spazio vettoriale rispetto a un sottospazio (@def:quo-quotient-space) e dimostra i suoi tre teoremi di isomorfismo. Sono i teoremi di questo capitolo per il gruppo additivo $(V, +)$, con gli scalari in più.

Dimentica gli scalari. Allora $W$ è un sottogruppo del gruppo abeliano $(V, +)$, come mostra la @sec:cos-subspaces, ed è normale poiché $(V, +)$ è abeliano. Quindi $V/W$ è un gruppo quoziente, con la somma $(u + W) + (v + W) = (u + v) + W$ della @prop:hom-quotient-group. Gli scalari aggiungono una regola, $c(v + W) = cv + W$, ed è ben definita perché $W$ è chiuso per moltiplicazione per scalari (@prop:quo-well-defined). Un'applicazione lineare $T : V \to U$ è un omomorfismo dei gruppi additivi, il suo nucleo come applicazione lineare è il suo nucleo come omomorfismo, e lo stesso vale per le immagini.

Quindi ogni teorema di A2 è un teorema di questo capitolo, più una verifica che l'isomorfismo rispetti gli scalari.

| Questo capitolo | A2, Capitolo 2 |
| --- | --- |
| @prop:hom-universal | @thm:quo-universal |
| @thm:hom-first-isomorphism | @thm:quo-first-isomorphism |
| @thm:hom-second-isomorphism | @thm:quo-second-isomorphism |
| @thm:hom-third-isomorphism | @thm:quo-third-isomorphism |
| @thm:hom-correspondence | @thm:quo-correspondence |

Per esempio, l'isomorfismo $\bar\varphi$ del @thm:hom-first-isomorphism per un'applicazione lineare $T$ manda $v + \ker T$ in $Tv$. Rispetta gli scalari, poiché $\bar\varphi(c(v + \ker T)) = T(cv) = c\,Tv$. Questo è l'isomorfismo del @thm:quo-first-isomorphism.

Due cose cambiano nel passo dagli spazi vettoriali ai gruppi. La prima: ogni sottospazio è normale, quindi A2 non ha mai bisogno dell'ipotesi di normalità; per i gruppi è tutta la difficoltà. La seconda: uno spazio vettoriale si spezza come $V \cong W \oplus V/W$, ma un gruppo può non spezzarsi nello stesso modo. A2 lo segnala nel @pit:quo-groups-do-not-split. Il gruppo $\mathbb{Z}/4$ ha il sottogruppo $\{0, 2\}$ di ordine 2 con quoziente di ordine 2, ma $\mathbb{Z}/4$ è ciclico, quindi non è isomorfo a $\mathbb{Z}/2 \times \mathbb{Z}/2$. Il Capitolo 7 studia quando un gruppo è costruito a partire da un sottogruppo normale e un quoziente.

::: check chk:hom-linear
1. Sia $T : \mathbb{R}^3 \to \mathbb{R}$, $T(x, y, z) = x + y + z$. Descrivi le classi laterali di $\ker T$ e il gruppo $\mathbb{R}^3/\ker T$.
2. In $(\mathbb{Z}/2)^3$, sia $W$ il sottospazio generato da $(1, 1, 0)$. Quanti elementi ha $(\mathbb{Z}/2)^3/W$, ed è uno spazio vettoriale su $\mathbb{Z}/2$?
:::
