# 0373-Ra4Pr1-CognomsNom

**Mòdul:** 0373 - Llenguatge de marques  
**Activitat:** RA4Act2 - Flux de treball de XML vàlids  
**Curs:** 2025/2026  
**Institut:** Institut de Logística de Barcelona

---

## Descripció

Pràctica sobre la creació i validació de documents XML amb esquemes **DTD** i **XSD**.  
Cada exercici es troba a la seva carpeta pròpia amb l'esquema i el document XML enllaçat.

---

## Estructura del repositori

```
0373-Ra4Pr1-CognomsNom/
├── Ex1/
│   ├── biblioteca.dtd
│   └── biblioteca.xml
├── Ex2/
│   ├── alumne.dtd
│   └── alumne.xml
├── Ex3/
│   ├── activitats.dtd
│   └── activitats.xml
├── Ex4/
│   ├── videojoc.xsd
│   └── videojoc.xml
├── Ex5/
│   ├── persona.xsd
│   └── persona.xml
├── Ex6/
│   ├── botiga.xsd
│   └── botiga.xml
└── README.md
```

---

## Exercicis

### Ex1 — Donat un XML, crea el seu esquema DTD
- **Fitxers:** `biblioteca.dtd`, `biblioteca.xml`
- **Conceptes:** element repetible (`paraulaClau*`), repetició (`llibre+`), atribut obligatori (`isbn`)

### Ex2 — Donat un esquema DTD, crea l'XML
- **Fitxers:** `alumne.dtd`, `alumne.xml`
- **Conceptes:** element opcional (`?`), element repetible (`+`), atribut amb valors alternatius

### Ex3 — Crea la DTD i l'XML a partir d'un enunciat
- **Fitxers:** `activitats.dtd`, `activitats.xml`
- **Conceptes:** element opcional, element repetible, atributs obligatoris, alternativa amb `|`

### Ex4 — Donat un XML, crea el seu esquema XSD
- **Fitxers:** `videojoc.xsd`, `videojoc.xml`
- **Conceptes:** atribut obligatori, tipus simples (`integer`, `boolean`), element opcional, enumeracions

### Ex5 — Donat un esquema XSD, crea l'XML
- **Fitxers:** `persona.xsd`, `persona.xml`
- **Conceptes:** element opcional i repetible, enumeració, atribut obligatori, tipus de dades

### Ex6 — Crea l'XSD i l'XML a partir d'un enunciat
- **Fitxers:** `botiga.xsd`, `botiga.xml`
- **Conceptes:** `minOccurs`, `maxOccurs`, enumeracions en elements i atributs, repetició d'elements

---

## Entorn de treball

- **Editor:** VS Code
- **Extensió:** XML de RedHat
- **Validació:** `xmllint`
