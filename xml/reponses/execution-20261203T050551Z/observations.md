# Observations experimentales du TP1

Serveurs Metro 4.0.2 demarres et interroges avec curl. SoapUI non installe : le test de l’etape 2 a ete effectue avec curl, pas avec SoapUI. Aucun onglet Raw SoapUI n’a ete observe.

| Cas | HTTP | Reponse observee |
|---|---:|---|
| A-etape2-curl | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| A-01 | 200 | emprunterLivreResponse ; numero=E-2026-0813; dateRetour=2026-12-17 |
| A-02 | 000 | Corps non XML ou vide (voir fichier .txt) |
| A-02-content12 | 415 | Corps non XML ou vide (voir fichier .txt) |
| A-05 | 000 | Corps non XML ou vide (voir fichier .txt) |
| A-06 | 200 | rendreLivreResponse ; penalite=0 |
| A-erreur-1 | 000 | Corps non XML ou vide (voir fichier .txt) |
| A-erreur-2 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-erreur-3 | 200 | rendreLivreResponse ; penalite=0 |
| A-erreur-4 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-erreur-5 | 200 | rendreLivreResponse ; penalite=0 |
| A-07 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-08 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-09 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-04 | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| A-10 | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-non-qualifie | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-valide | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| B-indisponible | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-avec-validation | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-sans-validation | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| B-restaure-invalide | 500 | Corps non XML ou vide (voir fichier .txt) |

## WSDL et XSD observes

- A-initial : operations ['emprunterLivre', 'rendreLivre'], motif ISBN absent, type dateRetour ['xs:string'].
- A-final : operations ['emprunterLivre', 'rendreLivre'], motif ISBN absent, type dateRetour ['xs:string'].
- B-final : operations ['emprunterLivre'], motif ISBN ['97[89]-\\d-\\d{2,5}-\\d{2,6}-\\d'], type dateRetour ['xs:date'].
- B-sans-wsdlLocation : operations ['emprunterLivre'], motif ISBN absent, type dateRetour ['xs:date'].
- B-restaure : operations ['emprunterLivre'], motif ISBN ['97[89]-\\d-\\d{2,5}-\\d{2,6}-\\d'], type dateRetour ['xs:date'].

## Generation Java

```java
@WebMethod(action = "http://supnum.mr/bib/emprunterLivre")
    @WebResult(name = "emprunt", targetNamespace = "http://supnum.mr/bib")
    @RequestWrapper(localName = "emprunterLivre", targetNamespace = "http://supnum.mr/bib", className = "mr.supnum.bib.contrat.EmprunterLivre")
    @ResponseWrapper(localName = "emprunterLivreResponse", targetNamespace = "http://supnum.mr/bib", className = "mr.supnum.bib.contrat.EmprunterLivreResponse")
    public EmpruntType emprunterLivre(
        @WebParam(name = "idAdherent", targetNamespace = "http://supnum.mr/bib")
        String idAdherent,
        @WebParam(name = "isbn", targetNamespace = "http://supnum.mr/bib")
        String isbn)
        throws LivreIndisponibleFault
    ;

}
```

```text
4:import javax.xml.datatype.XMLGregorianCalendar;
23: *         <element name="dateRetour" type="{http://www.w3.org/2001/XMLSchema}date"/>
35:    "dateRetour"
43:    protected XMLGregorianCalendar dateRetour;
70:     * Gets the value of the dateRetour property.
74:     *     {@link XMLGregorianCalendar }
77:    public XMLGregorianCalendar getDateRetour() {
78:        return dateRetour;
82:     * Sets the value of the dateRetour property.
86:     *     {@link XMLGregorianCalendar }
89:    public void setDateRetour(XMLGregorianCalendar value) {
90:        this.dateRetour = value;
```

xmllint : XML bien forme

## Ecarts et limites

- SoapUI : non execute.
- A-07: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- A-08: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- A-09: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- A-10: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- B-indisponible: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- B-avec-validation: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- B-restaure-invalide: attendu ('500', 'Fault'), observe ('500', 'non-XML')
