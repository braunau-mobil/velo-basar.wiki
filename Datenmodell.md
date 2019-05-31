# Basar
* ID
* Datum

* Name
* ArtikelProvision
* ArtikelAufschlag
* VerkäuferAufschlag

# Verkäufer
* ID

* Name
* Vorname
* Straße
* Postzeitzahl
* Ort
* Landcode
* EMail
* NewsletterQuelle
* IBAN
* BIC
* Kontoinhaber
* Token

# Artikel
* ID
* Status [Verfügbar, Verkauft, Gelöscht, Gestohlen, Abgeholt]

* Rahmennummer
* Farbe
* Marke
* Beschreibung
* Typ
* Reifengröße
* Preis

# Annahme
* ID
* VerkäuferID
* BasarID
* Nummer

* Timestamp

# Verkäufe
* ID
* BasarID
* Nummer

* Timestamp

# Stornos
* ID
* BasarID
* VerkaufID
* ArtikelID
* Nummer

* Timestamp

# Abrechnungen
* ID
* BasarID
* Nummer

# ArtikelAnnahme
* ArtikelID
* AnnahmeID

# ArtikelVerkauf
* ArtikelID
* VerkaufID

# AbrechnungAnnahme
* AbrechnungID
* AnnahmeID