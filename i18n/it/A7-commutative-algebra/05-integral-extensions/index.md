---
title: Estensioni intere, going up e going down
source: content/A7-commutative-algebra/05-integral-extensions/index.md
source_hash: "c98792b5"
translator: agent
reviewed_by: ""
---

Il numero $\omega = (1 + \sqrt{-3})/2$ non appartiene a $\mathbb{Z}[\sqrt{-3}]$, eppure si comporta come un intero. È radice di $x^2 - x + 1$, un polinomio monico a coefficienti interi, così come $\sqrt{-3}$ è radice di $x^2 + 3$. L'anello $\mathbb{Z}[\omega]$ contiene $\mathbb{Z}[\sqrt{-3}]$ con indice $2$ (@fig:intx-opening). A4 ha mostrato che la fattorizzazione unica non vale nell'anello più piccolo e vale in quello più grande. Quali numeri meritano il nome di interi, e come appaiono i primi dell'anello più grande sopra quelli dell'anello più piccolo?

::: figure fig:intx-opening {fig=a7-intx-opening width=0.6}
Il reticolo $\mathbb{Z}[\omega]$ nel piano complesso, con $\omega = (1 + \sqrt{-3})/2$. I punti pieni formano il sottoreticolo $\mathbb{Z}[\sqrt{-3}]$ di indice $2$. I punti vuoti, come $\omega$ stesso, sono i numeri $a + b\omega$ con $b$ dispari.
:::

La risposta di questo capitolo è l'integralità. Un elemento è intero su un anello quando è radice di un polinomio monico a coefficienti in quell'anello. Gli elementi interi formano un anello, e un dominio è integralmente chiuso quando contiene già tutti gli elementi interi del suo campo delle frazioni. In un'estensione intera i primi si comportano come per $\mathbb{Z} \subset \mathbb{Z}[i]$. Ogni primo ha un primo sopra di esso, le catene si sollevano verso l'alto e, sopra una base integralmente chiusa, anche verso il basso. Così i due anelli hanno la stessa dimensione.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un elemento è intero, tramite un polinomio monico o tramite un modulo finito, e usare il trucco del determinante;
- determinare la chiusura integrale di $\mathbb{Z}$ in un campo quadratico $\mathbb{Q}(\sqrt d)$, e di $k[x^2, x^3]$ in $k(x)$;
- dimostrare che un dominio a fattorizzazione unica è integralmente chiuso, e che essere integralmente chiuso è una proprietà locale;
- enunciare e dimostrare i teoremi di lying over, going up, incomparabilità e going down, e dedurre che un'estensione intera conserva la dimensione;
- leggere i primi di $\mathbb{Z}[i]$ sopra $2$, $3$ e $5$ come esempio di questi teoremi;
- dimostrare che la chiusura integrale in un'estensione finita separabile è un modulo finito, tramite la forma traccia, e calcolare il discriminante di un anello quadratico.

## Prerequisiti

Da A4 servono gli [[quadratic-integer-ring|anelli degli interi quadratici]] e la [[ring-norm|norma]] (Capitolo 3), e i [[unique-factorization-domain|domini a fattorizzazione unica]] con i primi gaussiani (Capitolo 4). Servono inoltre i [[noetherian-module|moduli noetheriani]] (A4, Capitolo 11). Da A4 servono anche l'esistenza degli ideali massimali (Capitolo 2), la fattorizzazione unica in $k[x, y]$ (Capitolo 5) e il teorema cinese dei resti (Capitolo 7). La forma normale di Smith e i sottomoduli di moduli liberi sono nel Capitolo 9 di A4. Da A5 servono il [[element-minimal-polynomial|polinomio minimo]] e la [[field-trace|traccia di un'estensione di campi]] (Capitolo 1), e le [[separable-extension|estensioni separabili]] con il [[primitive-element-theorem|teorema dell'elemento primitivo]] (Capitolo 4). Da A6 serve il teorema di Cayley-Hamilton su un anello commutativo, con l'[[adjugate|aggiunta]] su cui si basa (Capitolo 8), e il fatto che la localizzazione è esatta (Capitolo 7). Da questo libro servono lo [[prime-spectrum|spettro]] e la [[krull-dimension|dimensione di Krull]] (Capitolo 1), e la [[ring-localization|localizzazione]] con le [[local-property|proprietà locali]] e le [[ring-map-fibre|fibre]] (Capitolo 2).
