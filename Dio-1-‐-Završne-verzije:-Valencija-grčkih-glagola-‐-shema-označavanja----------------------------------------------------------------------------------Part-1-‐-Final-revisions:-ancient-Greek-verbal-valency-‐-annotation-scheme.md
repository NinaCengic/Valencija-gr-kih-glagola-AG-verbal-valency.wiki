Prvi dio projekta - dokumentacija s pripadnim završnim verzijama istraživanja (po segmentima).
First part of the project - documents with final revisions of the investigations (by segments). 

Strukturna shema označavanja.
Annotation structure.

Prikaz sheme

Prikaz strukture:
	text
	      sentence
	            quote
	            words
	                  word
	            verb
	                  phr
	                      arg

text: Tekst. Označeni su:
	@urn: kanonska referencija prema oznakama u Perseus Catalog, s posebnim zadnjim	dijelom ffzghr-val, što označava izdanje u okviru ovog projekta,
	@lang: jezik.
	Sadrži elemente: sentence.

sentence: Rečenica. Označeni su:
	@n: redoslijed unutar ulomka,
	@subdoc: ulomak teksta u kojem se rečenica nalazi.
	Sadrži elemente: quote, words, verb.

quote: Citat.

words: Popis riječi. Sadrži elemente: word.

 
word: Riječ. Označeni su:
	@id: redoslijed unutar rečenice,
	@form: oblik unutar rečenice,
	@lemma: lema,
	@postag: morfološki opis, opisan AGLDT kraticama,
	@relation: sintaktička funkcija,
	@head: veza s valencijski nadređenim glagolom

verb: Glagol. Označeni su:
	@id: redoslijed unutar rečenice. U slučaju neizrečenih glagola koristi se slovna notacija (a, b, c...), no 	u suprotnom @id iz pripadnog elementa word,
	@form: oblik unutar rečenice,
	@lemma: lema,
	@morf: morfološki opis, opisan AGLDT kraticama,
	@dist: oznaka mjesta glagola u predikaciji. Može biti "main" za glagole matrične predikacije, ili 	"sub" za glagole zavisnih klauzi,
	@val: valencija glagola.
	Sadrži elemente: phr.

phr: Fraza, odnosno cjelina unutar rečenice. Označeni su:
	@synt: sintaktička funkcija fraze,
	@type: vrsta fraze. Može biti "word" za jednu riječ, "phr" za prijedložne izraze ili "sent" za 	zavisne klauze.
	Leksičke i semantičke kategorije se ne označuju posebno, već se iz izbornika bira bilo koja opcija.
	Sadrži elemente: arg.

arg: Argument, odnosno riječ unutar fraze. Označeni su:
	@id, redoslijed unutar rečenice. Koristi se @id iz pripadnog elementa word,
	@form: oblik unutar rečenice,
	@lemma: lema,
	@morf: morfološki opis, opisan AGLDT kraticama.
