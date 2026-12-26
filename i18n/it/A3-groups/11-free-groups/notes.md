---
title: Note
source: content/A3-groups/11-free-groups/notes.md
source_hash: "4c86300e"
translator: agent
reviewed_by: ""
---

## Storia

[William Rowan Hamilton]{.idx} diede una delle prime presentazioni di un gruppo nel 1856. Il suo calcolo icosiano descrive il gruppo delle rotazioni dell'icosaedro mediante due generatori e relazioni del tipo $a^2 = b^3 = (ab)^5 = e$, il gruppo $G_5$ dell'@exr:pres-von-dyck.

[Walther von Dyck]{.idx}, studente di Felix Klein, diede il primo studio sistematico dei gruppi definiti mediante generatori e relazioni nel 1882 [@dyck1882]. Definì il gruppo di una presentazione come un quoziente di un gruppo senza relazioni e dimostrò il teorema che porta il suo nome.

[Max Dehn]{.idx} pose il problema della parola nel 1911, insieme al problema del coniugio e al problema degli isomorfismi, per i gruppi di superfici e altri spazi in topologia [@dehn1911]. [Emil Artin]{.idx} introdusse i gruppi di trecce nel 1925 [@artin1925].

[Jakob Nielsen]{.idx} dimostrò nel 1921 che ogni sottogruppo finitamente generato di un gruppo libero è libero. [Otto Schreier]{.idx} dimostrò nel 1927 che ogni sottogruppo di un gruppo libero è libero, con il metodo della @sec:pres-nielsen-schreier e la formula dell'indice [@schreier1927].

[J. A. Todd]{.idx} e [H. S. M. Coxeter]{.idx} pubblicarono il loro metodo di enumerazione delle classi laterali nel 1936 [@toddcoxeter1936].

[Pyotr Novikov]{.idx} nel 1955 e [William Boone]{.idx} indipendentemente [@boone1959] trovarono gruppi finitamente presentati con problema della parola insolubile. Sergei Adian nel 1955 e Michael Rabin nel 1958 mostrarono che nessun algoritmo decide se una presentazione finita dà il gruppo banale.

## Dove porta questo capitolo

La parte del catalogo dedicata alla topologia incontra le presentazioni come gruppi fondamentali. Il gruppo fondamentale di un grafo è libero, e il teorema di Seifert-van Kampen calcola il gruppo fondamentale di uno spazio a partire da una presentazione delle sue parti. Lì il grafo di Schreier diventa un rivestimento di un mazzo di circonferenze, e il teorema di Nielsen-Schreier ottiene una seconda dimostrazione. I gruppi di trecce della @sec:pres-word-problem ricompaiono come gruppi fondamentali di spazi di configurazione.

La parte del catalogo dedicata al calcolo sviluppa l'enumerazione delle classi laterali e gli altri metodi della teoria dei gruppi computazionale. Il Capitolo 12 usa le presentazioni per descrivere i gruppi di ordine piccolo, e la libreria Lean Mathlib definisce i gruppi liberi come `FreeGroup` e i gruppi presentati come `PresentedGroup`.

## Altri libri

[@dummitfoote2004, Sezione 6.3] tratta i gruppi liberi e le presentazioni. [@rotman1995, Capitoli 11 e 12] tratta i gruppi liberi e i prodotti liberi, il teorema di Nielsen-Schreier, e il problema della parola con il teorema di Novikov e Boone.
