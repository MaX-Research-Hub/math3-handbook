---
title: Note
source: content/F2-logic/11-incompleteness/notes.md
source_hash: "7ba3b62a"
translator: agent
reviewed_by: ""
---

## Storia

K. Gödel dimostrò il primo teorema di incompletezza nel 1931, per un sistema di tipi che contiene l'aritmetica, ed enunciò il secondo teorema nello stesso articolo [@godel1931]. L'articolo codifica simboli e formule con le potenze dei primi, usa il teorema cinese dei resti per esprimere la ricorsione con addizione e moltiplicazione, e suppone l'$\omega$-coerenza per la seconda metà del primo teorema. J. B. Rosser sostituì l'$\omega$-coerenza con la coerenza grazie all'enunciato del @cor:inc-rosser [@rosser1936]. A. Tarski definì la verità per linguaggi formalizzati e dimostrò che la verità per un linguaggio non è definibile nel linguaggio stesso [@tarski1971]. A. Church e A. Turing dimostrarono che la validità nella logica del primo ordine non è decidibile [@church1936; @turing1937].

## Dove porta questo capitolo

Questo capitolo chiude il volume. F5, *Calcolabilità*, dà una definizione esatta di programma, dimostra la @prop:inc-representability e studia gli insiemi decidibili e gli insiemi elencabili. Lì si trovano anche le dimostrazioni delle condizioni di derivabilità della @prop:inc-derivability-conditions. F8, *Teoria dei modelli*, ritorna ai modelli non standard di $\mathsf{PA}$, tra cui i modelli di $\neg G_{\mathsf{PA}}$. F13, *Teoria della dimostrazione*, confronta le teorie attraverso gli enunciati $\mathrm{Con}_T$ che dimostrano, e dimostra $\mathrm{Con}_{\mathsf{PA}}$ per induzione lungo $\varepsilon_0$.

## Altri libri

[@smith2013] è un manuale completo sui teoremi di incompletezza, con le condizioni di derivabilità e molte varianti dei teoremi. [@enderton2001] dimostra la rappresentabilità nel capitolo sull'indecidibilità, con una codifica vicina a quella qui usata. [@ebbinghaus2021] tratta i teoremi in un capitolo sui limiti del metodo formale. [@kaye1991] studia i modelli di $\mathsf{PA}$, tra cui i modelli di $\neg \mathrm{Con}_{\mathsf{PA}}$.
