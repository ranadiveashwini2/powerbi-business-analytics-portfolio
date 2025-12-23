# powerbi-business-analytics-portfolio
📊 Power BI – Analys av affär, försäkring och lönsamhet
🔍 **Projektöversikt**
Detta projekt är en end-to-end Power BI-lösning för business intelligence, framtagen för att visa hur rådata kan omvandlas till beslutsrelevanta insikter för verksamheten.

Dashboarden kombinerar data från försäljning, försäkringspolicyer, premiebetalningar och skador och är utformad för att stödja ledning, uppföljning och analys på strategisk nivå.

Projektet är byggt ur perspektivet av en Junior BI Analyst / Data Analyst med domänkunskap, med fokus på:
1) affärsförståelse
2) korrekt och skalbar datamodellering
3) tydlig och användarvänlig visualisering

**🎯 Affärsutmaning**
Många organisationer står inför liknande utmaningar:
1) fragmenterad rapportering över produkter, kunder och regioner
2) begränsad insyn i lönsamhet och risk
3) manuella rapporter som är tidskrävande och ger begränsat beslutsstöd

Syftet med detta projekt är att skapa en samlad, interaktiv dashboard som gör det möjligt för intressenter att:
1)snabbt förstå verksamhetens prestation
2)identifiera risker och affärsmöjligheter
3)fatta välgrundade, datadrivna beslut

**❓ Affärsfrågor som besvaras**
1)Vilka produkter och regioner driver intäkter och premievolym?
2)Hur utvecklas premie- och försäljningstrender över tid?
3)Vilka produkter är lönsamma när skadeutfall beaktas?
4)Vilka rådgivare och kundsegment bidrar mest till resultatet?
5)Var finns potentiella risker eller förbättringsområden?

**🗂 Datamängd & Datamodell**
Projektet baseras på ett realistiskt, anonymiserat dataset (ca 5 000 rader) som representerar en medelstor organisation.
Ingående tabeller:
1)Produkt
2)Policy
3)Betalningar (premie)
4)Skador
5)Kund
6)Rådgivare

Datamodellen är uppbyggd enligt en stjärnmodell, där:
1)Policy fungerar som central faktatabell
2)Dimensioner (Produkt, Kund, Rådgivare) filtrerar in i fakta
3)One-to-many-relationer med single direction används för att säkerställa korrekta beräkningar och undvika tvetydiga filtervägar

Denna modellering speglar etablerade BI-best practices i verkliga organisationer.

**📐 Nyckeltal (DAX)**
Centrala mått som används i dashboarden inkluderar:
1)Total premie
2)Totalt skadebelopp
3)Skadegrad (%)
4)Antal aktiva policyer
5)Premie per produkt
6)Premie per rådgivare
Fokus ligger på affärslogik, korrekthet och transparens, snarare än onödig teknisk komplexitet.

**📊 Dashboardstruktur****
**Sida 1 – Ledningsöversikt**
1)Total premie, skadebelopp och skadegrad
2)Trendanalys över tid
3)Översikt per region

**Sida 2 – Produkt & lönsamhet**
1)Premie per produkt
2)Skadegrad per produkt
3)Identifiering av produkter med hög volym men låg lönsamhet

**Sida 3 – Kund- & rådgivaranaly**
1)Premie per rådgivare
2)Bidrag per kundsegment
3)Underlag för uppföljning och dialog med intressenter
Interaktiva filter möjliggör analys per tid, region, produkt och kundsegment.

**💡 Insikter & rekommendationer**
Dashboarden möjliggör bland annat att:
1)identifiera produkter med lönsamhetsutmaningar
2)prioritera rätt produkter, regioner och kundsegment
3)öka transparensen mellan affär och administration
4)stödja beslut kring prissättning, produktutveckling och portföljstyrning

**🚀 Affärsnytta**
1)Snabbare och tydligare beslutsfattande
2)Minskad manuell rapportering
3)Förbättrad insyn i lönsamhet och risk
4)Skalbar grund för vidare analys och framtida BI-utveckling

**🔁 Överförbarhet till andra branscher**
Även om projektet använder försäkringsrelaterad data är analysstrukturen generell och direkt tillämpbar inom flera branscher, exempelvis:
1)Retail & e-handel (försäljning, returer, produkter, butiker)
2)Tillverkning (kontrakt, intäkter, garanti- och kvalitetskostnader)
3)Bank & finansiella tjänster (lån, ränta, kreditrisk)
4)Telekom & abonnemangsverksamhet (abonnemang, churn, intäkter)
5)Offentlig sektor & kommuner (budget, kostnadsuppföljning, prestation)

Samma BI-principer används oavsett bransch:** intäkter, kostnader, produkter, kunder och uppföljning över tid.**

**🛠 Verktyg**
1)Power BI Desktop
2)Power Query (datatransformering)
3)DAX
4)GitHub (portfölj & dokumentation)

**📬 Kontakt**
LinkedIn: https://www.linkedin.com/in/ashwini-ranadive
E-post: ranadiveashwini2@gmail.com

**⭐ Varför detta projekt är relevant**
Detta projekt visar:
1)affärsorienterat analytiskt tänkande
2)strukturerad och professionell datamodellering
3)praktisk tillämpning av Power BI och DAX
4)tydlig kommunikation av insikter till verksamheten

Projektet är utformat för att spegla hur Power BI används i verkliga organisationer, inte som ett teoretiskt övningsexempel.
