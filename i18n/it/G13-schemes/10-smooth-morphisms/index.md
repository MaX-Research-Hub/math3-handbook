---
title: Differenziali e morfismi lisci
source: content/G13-schemes/10-smooth-morphisms/index.md
source_hash: "d3a1df4c"
translator: agent
reviewed_by: ""
---

Il grafico di $f = x^3 + 2x + 1$ su $\mathbb{F}_5$ ha cinque punti (@fig:smo-opening). Ha una retta tangente nel punto $(2, 3)$? Su un campo finito non esiste limite e non ci sono numeri infinitesimali. Ma la retta $y = 4x$ passa per $(2, 3)$ e $f - 4x = (x - 2)^2(x - 1)$. Quindi la retta incontra il grafico due volte in $(2, 3)$ e una volta in $(1, 4)$. Nessun'altra retta per $(2, 3)$ ha uno zero doppio lì.

::: figure fig:smo-opening {fig=g13-smo-opening width=0.7}
Il grafico di $x^3 + 2x + 1$ su $\mathbb{F}_5$ e la sua retta tangente $y = 4x$ in $(2, 3)$. Il programma trova la pendenza $4$ con un numero $\varepsilon$ il cui quadrato è $0$. La retta incontra di nuovo il grafico in $(1, 4)$.
:::

La derivata di un polinomio è una regola algebrica. Questo capitolo le dà una dimora: un modulo $\Omega_{B/A}$ per ogni omomorfismo di anelli $A \to B$, e un fascio quasicoerente $\Omega_{X/S}$ per ogni morfismo di schemi. Il rango delle sue fibre ti dice dove un morfismo si comporta come la proiezione di un prodotto. Un tale morfismo è *liscio*.

Una curva a coefficienti interi dà una curva su $\mathbb{F}_p$ per ogni primo $p$. Per quali $p$ la curva su $\mathbb{F}_p$ ha un punto singolare? Alla fine del capitolo puoi rispondere a questa domanda per una curva, e un programma risponde per molte.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il modulo delle differenziali di un'algebra dalle sue equazioni;
- usare le due successioni esatte delle differenziali, e trovare dove non sono esatte a sinistra;
- decidere se un morfismo è liscio, étale o non ramificato, e trovare la sua dimensione relativa;
- confrontare schemi lisci su un campo con schemi regolari, anche su un campo non perfetto;
- sollevare punti di uno schema liscio passo per passo, e ricavare da ciò il lemma di Hensel;
- calcolare il fascio canonico dello spazio proiettivo e di un'ipersuperficie liscia;
- trovare i primi ai quali una curva piana su $\mathbb{Z}$ diventa singolare.

## Prerequisiti

Ti servono i Capitoli da 1 a 5 e il Capitolo 8 di questo libro, e la diagonale del Capitolo 6. I numeri duali (@def:aff-thickening), i morfismi localmente di presentazione finita (@def:mph-finite-type) e le fibre di un fascio quasicoerente (@prop:qcoh-nakayama) ricorrono più spesso di tutti. Da A7 il testo usa anelli locali regolari (Capitolo 11) e anelli locali completi (Capitolo 8). Da A6 usa successioni esatte scisse (Capitolo 3) e potenze esteriori (Capitolo 8). Da A5 usa estensioni separabili (Capitolo 4). Da G7 usa basi di trascendenza separanti (Capitolo 4), e confronta le nuove nozioni con i punti lisci (Capitolo 5) e i divisori canonici (Capitolo 8). Solo la Sezione 10.10 menziona i divisori del Capitolo 9, per collegare due notazioni.
