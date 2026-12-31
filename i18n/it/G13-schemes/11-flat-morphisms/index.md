---
title: Morfismi piatti
source: content/G13-schemes/11-flat-morphisms/index.md
source_hash: "8b2a821b"
translator: agent
reviewed_by: ""
---

L'iperbole $xy = t$ dipende da un numero $t$. Quando $t$ tende a $0$, essa diventa l'unione dei due assi (@fig:flm-opening). La curva per $t = 0$ è proprio quella che ti aspetti come ultimo membro della famiglia. Ora considera lo scoppiamento del piano nell'origine come famiglia delle sue fibre. Sopra ogni punto tranne l'origine la fibra è un punto. Sopra l'origine è un'intera retta proiettiva. Qui l'ultimo membro non ha nulla in comune con gli altri.

::: figure fig:flm-opening {fig=g13-flm-opening width=0.95}
A sinistra: le curve $xy = t$ per qualche $t > 0$, e i due assi per $t = 0$. A destra: alcune fibre dello scoppiamento del piano. La fibra sopra un punto diverso dall'origine è un punto, e la fibra sopra l'origine è una retta proiettiva, disegnata come una circonferenza.
:::

Tutte e due le famiglie sono date da polinomi, e i due spazi totali sono superfici lisce. Qual è allora la differenza? La risposta è una condizione algebrica, la *piattezza*. A7 l'ha studiata per i moduli. Qui decide quali famiglie sono buone, e ha conseguenze visibili: la dimensione delle fibre non salta, gli aperti hanno immagini aperte e le curve nello spazio conservano il loro grado.

Una seconda domanda va nella direzione opposta. Spesso conosciamo un oggetto solo dopo un'estensione, o sulle parti di un ricoprimento. Quando proviene da un oggetto di partenza? Per le estensioni piatte c'è una risposta esatta, che si chiama *discesa*.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se un morfismo è piatto, sulle spighe, sugli aperti affini o, su una curva, con le sue componenti;
- calcolare la dimensione di una fibra dalle dimensioni del dominio e della base;
- dimostrare che un morfismo piatto di tipo finito è aperto, e che un morfismo liscio è piatto;
- trovare il limite piatto di una famiglia di curve o di punti, a mano e con una base di Gröbner;
- usare il polinomio di Hilbert per verificare se una famiglia può essere piatta;
- ricostruire un modulo sull'anello di partenza da un modulo sull'estensione con un dato di discesa;
- descrivere forme reali di oggetti complessi con applicazioni semilineari, e trovare una conica senza punti reali che diventa una retta proiettiva.

## Prerequisiti

Ti servono i Capitoli da 1 a 5, il 7 e il 9 di questo libro, e dal Capitolo 10 gli schemi regolari (@def:smo-regular) e i morfismi lisci (@def:smo-smooth). I fasci quasicoerenti (@def:qcoh-quasi-coherent) compaiono nella definizione di piattezza. Lo strumento principale è il Capitolo 12 di A7: [[flat-ring-homomorphism|omomorfismi di anelli piatti]], [[faithfully-flat-module|moduli fedelmente piatti]], going down e formula delle dimensioni. La @sec:flm-computing usa le [[groebner-basis|basi di Gröbner]] (A7, Capitolo 13). La @sec:flm-galois usa il gruppo di Galois di un'estensione (A5, Capitolo 6).
