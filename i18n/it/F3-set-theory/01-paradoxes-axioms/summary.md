---
title: Riepilogo
source: content/F3-set-theory/01-paradoxes-axioms/summary.md
source_hash: "e3bd68d6"
translator: agent
reviewed_by: ""
---

- La comprensione naïve, «ogni proprietà definisce un insieme», è falsa. L'insieme di Russell $\{x : x \notin x\}$ produce una contraddizione, e il paradosso di Cantor dell'insieme di tutti gli insiemi è lo stesso ragionamento. Gli assiomi ammettono $\{x \in A : \varphi(x)\}$ soltanto all'interno di un insieme $A$ che esiste.
- Il linguaggio della teoria degli insiemi ha solo $\in$ ed $=$ (@def:zfc-formula). Una classe è una formula con una variabile libera (@def:zfc-class). Una classe per la quale non esiste alcun insieme con gli stessi elementi è una classe propria, come $\mathbf{V}$ o la classe di Russell.
- Esternalità e separazione danno l'insieme vuoto unico (@prop:zfc-empty-unique), $A \cap B$, $A \setminus B$ e $\bigcap \mathcal{F}$ per $\mathcal{F}$ non vuoto (@prop:zfc-intersection-set). Nessun insieme contiene tutti gli insiemi (@thm:zfc-no-universal-set).
- Accoppiamento, unione e insieme delle parti danno $\{a, b\}$, $\bigcup A$, $A \cup B$ e $\mathcal{P}(A)$. Infinito dà un insieme induttivo (@def:zfc-inductive), e quindi $\omega$.
- Rimpiazzamento afferma che l'immagine di un insieme tramite una funzione di classe è un insieme (@def:zfc-replacement). Con $\emptyset$ dimostra la separazione, e con l'insieme delle parti dimostra la coppia (@prop:zfc-replacement-separation, @prop:zfc-pairing-from-replacement).
- Fondazione afferma che ogni insieme non vuoto ha un elemento $\in$-minimo (@def:zfc-foundation). Quindi nessun insieme è elemento di sé stesso, e non ci sono cicli $a \in b \in a$ (@thm:zfc-no-self-member). Scelta dà una funzione di scelta per ogni insieme di insiemi non vuoti (@def:zfc-choice). ZF e ZFC sono gli elenchi della @def:zfc-zfc.
- Gli insiemi ereditariamente finiti sono gli insiemi negli stadi $H_0 = \emptyset$, $H_{n+1} = \mathcal{P}(H_n)$ (@def:zfc-hereditarily-finite). L'applicazione di Ackermann $d$, con $d(n) = \{d(i) : \text{il bit } i \text{ di } n \text{ è } 1\}$, è una biiezione da $\mathbb{N}$ su $\mathrm{HF}$ (@thm:zfc-ackermann), e l'@alg:zfc-ackermann e l'@alg:zfc-hf-ops calcolano con i codici. Ogni assioma tranne infinito vale in $\mathrm{HF}$ (@thm:zfc-hf-model).
- In Mathlib il tipo `ZFSet` soddisfa gli assiomi come teoremi: `ZFSet.ext`, `ZFSet.mem_pair`, `ZFSet.mem_sUnion`, `ZFSet.mem_powerset`, `ZFSet.mem_sep`, `ZFSet.omega_succ` e `ZFSet.regularity`.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbf{V}$ | la classe di tutti gli insiemi | @sec:zfc-language |
| $\{x \in A : \varphi(x)\}$ | l'insieme degli elementi di $A$ che soddisfano $\varphi$ | @sec:zfc-separation |
| $\bigcap \mathcal{F}$ | l'intersezione di un insieme non vuoto di insiemi | @sec:zfc-separation |
| $\bigcup A$ | l'unione degli elementi di $A$ | @sec:zfc-pairing-union |
| $\mathcal{P}(A)$ | l'insieme delle parti di $A$ | @sec:zfc-pairing-union |
| $S(x)$ | il successore $x \cup \{x\}$ | @sec:zfc-infinity-replacement |
| $\omega$ | il più piccolo insieme induttivo | @sec:zfc-infinity-replacement |
| $F[A]$ | l'immagine dell'insieme $A$ tramite la funzione di classe $F$ | @sec:zfc-infinity-replacement |
| $H_n$ | l'$n$-esimo stadio degli insiemi ereditariamente finiti | @sec:zfc-hereditarily-finite |
| $\mathrm{HF}$ | la classe degli insiemi ereditariamente finiti | @sec:zfc-hereditarily-finite |
| $d(n)$ | l'insieme con codice di Ackermann $n$ | @sec:zfc-hereditarily-finite |
| $c(x)$ | il codice di Ackermann di un insieme ereditariamente finito | @sec:zfc-hereditarily-finite
