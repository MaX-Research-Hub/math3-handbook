---
title: "Estensionalità funzionale"
source: content/F7-type-theory/11-identity-types/05-idty-funext.md
source_hash: "38568754"
translator: agent
reviewed_by: ""
---

L'estensionalità funzionale per il tipo identità è l'enunciato
$$ \Pi f\,g{:}(\Pi x{:}A.\,B\,x).\,(\Pi x{:}A.\,\mathrm{Id}(f\,x, g\,x)) \to \mathrm{Id}(f, g). $$
Il viceversa è un teorema: da $p : \mathrm{Id}(f, g)$, il termine $\mathrm{ap}_{\lambda h.\,h\,x}(p)$ della @prop:idty-ap è un cammino da $f\,x$ a $g\,x$ per ogni $x$.

L'enunciato stesso non ha dimostrazione con le regole della Sezione 11.2. Hofmann studiò questa lacuna, e i modi di aggiungere principi estensionali alla teoria dei tipi intensionale, nella sua tesi [@hofmann1997]. Un argomento usa la canonicità: nella teoria senza assiomi, ogni termine chiuso di un tipo identità si riduce a un $\mathrm{refl}$. Prendiamo $f = \lambda n.\,n + 0$ e $g = \lambda n.\,0 + n$ su $\mathbb{N}$, con l'addizione definita per ricorsione sul secondo argomento. L'induzione su $n$ dà una dimostrazione chiusa di $\Pi n.\,\mathrm{Id}(f\,n, g\,n)$. Se l'estensionalità funzionale fosse un termine chiuso, darebbe un termine chiuso di $\mathrm{Id}(f, g)$, e quindi $\mathrm{refl}_f : \mathrm{Id}(f, g)$ e $f \equiv g$. Ma $f$ si riduce a $\lambda n.\,n$, e $\lambda n.\,0 + n$ è una forma normale diversa.

Lean non prende l'estensionalità funzionale come assioma. Dimostra il teorema `funext` a partire dai tipi quoziente di F4, come mostrava la @prop:sfq-funext-from-quot, e Lean 4.36.0 lo riporta:

```text
#print axioms funext
'funext' depends on axioms: [Quot.sound]
```

La dimostrazione non viene dalle regole di `Eq`: sposta le funzioni in un quoziente, dove `Quot.sound` rende uguali le funzioni puntualmente uguali. Quindi l'assioma `Quot.sound` aggiunge a Lean la parte estensionale dell'uguaglianza che le regole omettono.

Al Capitolo 8 questo principio serviva in un punto. I tipi W della @def:indt-w-type hanno una funzione di ramificazione in ogni nodo, e due alberi con rami puntualmente uguali sono uguali solo per l'estensionalità funzionale. Quindi la codifica di ℕ come tipo W è un'equivalenza solo grazie a questo principio (@prop:indt-nat-w), e lo stesso vale per la parte sull'unicità del @thm:indt-w-initial. La Sezione 11.6 afferma che l'assioma di univalenza implica l'estensionalità funzionale (@thm:idty-ua-funext).
