---
title: Proprietà degli schemi e dei morfismi
source: content/G13-schemes/05-properties-of-morphisms/index.md
source_hash: "54a499da"
translator: agent
reviewed_by: ""
---

Prendi il piano e manda il punto $(x, y)$ in $(x, xy)$. Quali punti del piano raggiungi? L'immagine è il piano privato della retta $x = 0$, insieme all'origine (@fig:mph-opening). Questo insieme non è aperto e non è chiuso. Che cosa può essere l'immagine di un'applicazione polinomiale?

::: figure fig:mph-opening {fig=g13-mph-opening width=0.95}
L'applicazione $(x, y) \mapsto (x, xy)$. A sinistra: le rette orizzontali e la retta $x = 0$ nel dominio. A destra: le loro immagini. Le rette orizzontali diventano le rette per l'origine, e la retta $x = 0$ diventa un punto. I cerchi aperti mostrano che l'asse verticale privato dell'origine non sta nell'immagine.
:::

La risposta è breve: l'immagine è un'unione finita di intersezioni di un aperto con un chiuso. Questo è un teorema di Chevalley. Richiede una condizione sull'applicazione, che sia descritta da un numero finito di coordinate. L'applicazione $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ non la soddisfa, e la sua immagine non ha questa forma.

In questo capitolo diamo un nome a condizioni di questo tipo. La maggior parte riguarda un morfismo e non uno schema, perché un morfismo è una famiglia di schemi. Per ogni condizione facciamo le stesse domande. Possiamo verificarla su pezzi affini? Resta valida per una composizione e dopo un cambio di base? Che cosa dice sulle fibre e sull'immagine? Nella seconda metà contiamo i punti chiusi, misuriamo le dimensioni delle fibre, trasportiamo risultati dai numeri razionali a quasi tutti i primi e rendiamo uno schema normale.

## Obiettivi

Dopo questo capitolo potrai:

- verificare su un ricoprimento affine se un morfismo è quasicompatto, affine, di tipo finito o finito;
- trovare l'immagine di un morfismo di tipo finito, a mano e per eliminazione;
- distinguere i morfismi finiti, interi e quasifiniti, con un esempio per ogni differenza;
- contare i punti chiusi di ogni grado di uno schema su un campo finito;
- calcolare la dimensione di uno schema di tipo finito su un campo e individuare dove la dimensione di una fibra salta;
- estendere una proprietà della fibra generica a un aperto della base;
- trovare la normalizzazione di una curva e di un anello di numeri algebrici, e dire quando è finita.

## Prerequisiti

Ti servono i Capitoli 3 e 4 di questo libro: la comunicazione affine (@lem:schm-communication), il criterio per gli schemi affini (@thm:schm-affine-criterion), le fibre, il cambio di base e i sottoschemi chiusi. Da A7 ti servono le estensioni intere (Capitolo 5), la normalizzazione di Noether e la dimensione degli domini affini (Capitolo 6) e la formula di dimensione per le fibre (Capitolo 7). L'ultima sezione usa le basi di Gröbner del Capitolo 13. Da G7 il testo richiama gli [[constructible-set|insiemi costruibili]] del Capitolo 4.
