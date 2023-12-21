>Samenvatting - Deployment Strategie

In samenwerking met mijn klasgenoot Ralph heb ik een grondig onderzoek uitgevoerd naar de meest geschikte deployment methode voor onze opdracht/website. Mijn focus lag op het documenteren van deze bevindingen om het team een duidelijk inzicht te bieden in onze strategische besluitvorming. 

De conclusie van het onderzoek is vastgelegd in een duidelijke besluitvorming: we hebben gekozen voor Server-Side Rendering (SSR) als de optimale deployment methode voor onze website. Dit besluit is niet alleen vastgelegd in de documentatie, maar ik heb ook proactief gehandeld door de informatie te delen met teamleden. Ik heb hen op de hoogte gehouden door een link naar de documentatie te sturen, waardoor een consistente aanpak wordt gewaarborgd tijdens het verdere ontwikkelingsproces. Hier is een screenshot van het moment waarop ik de documentatie met het team heb gedeeld:

<img width="700" alt="Schermafbeelding 2023-12-21 om 16 32 08" src="https://github.com/rosahoffer/back-to-static-site-generation/assets/112861375/0ab66f51-d699-4f4d-9727-7897ec7c4045">


Dit proces van onderzoek, documentatie en communicatie met het team heeft gezorgd voor een transparante en goed onderbouwde deployment strategie, wat essentieel is voor een succesvolle samenwerking en ontwikkeling van onze website.


## Inleiding
Binnen ons team hebben we uitvoerig onderzoek gedaan naar de meest geschikte deployment methode voor onze opdracht/website. Het doel van dit onderzoek is om te bepalen welke aanpak het meest effectief is voor het updaten van onze website in real-time. We hebben hierbij de keuze overwogen tussen Client-Side Rendering (CSR), Server-Side Rendering (SSR), Static Site Generation (SSG), of een combinatie van deze methoden.

## Onderzoeksstappen

1. **SSR vs. SSG:**
   We hebben de voordelen van Server-Side Rendering (SSR) ten opzichte van Static Site Generation (SSG) onderzocht. Gezien de eis voor real-time updates op onze website, gaf SSR de mogelijkheid om de site direct bij te werken in combinatie met ons Content Management Systeem (CMS), Supabase. SSR werd als gunstiger beschouwd voor onze specifieke use case vanwege de noodzaak van real-time updates.

2. **CSR Overwegingen:**
   Hoewel Client-Side Rendering (CSR) een optie was, hebben we dit vergeleken met SSR. Uit onze analyse bleek dat, in vergelijking met SSR, CSR meer tijd in beslag neemt en minder efficiënt is voor onze website. Het snel kunnen bijwerken van inhoud was cruciaal, wat leidde tot de voorkeur voor SSR.

## Onze Specifieke Overwegingen
Onze opdracht vereist real-time updates, waardoor SSR als de meest geschikte deployment methode naar voren kwam. Het gebruik van Supabase als CMS benadrukte het belang van een directe koppeling met de server om de meest actuele inhoud weer te geven. Daarnaast bleek SSG minder geschikt vanwege de tijd die nodig is voor het opnieuw uitvoeren van de volledige build bij elke deployment, wat niet praktisch is voor onze frequente updates.

## Conclusie
Gezien onze specifieke eisen en de behoefte aan real-time updates, hebben we besloten om Server-Side Rendering (SSR) te gebruiken als de optimale deployment methode voor onze website. Dit besluit is genoteerd in onze wiki om teamleden op de hoogte te stellen en een consistente aanpak te waarborgen tijdens het ontwikkelingsproces.
