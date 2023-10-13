# Vercel hosting

De website is gehost op Vercel. Dit omdat Vercel een nauw en gemakkelijk samengaat met NextJS. Het was erg gemakkelijk om mijn website via Vercel te hosten en ze hebben daarnaast ook een prima gratis versie.

## Vercel deployment

1. Website is gegenereerd via Vercel
   > Het project is helemaal aan het begin geïnitialiseerd op Vercel. Hierbij heb ik een template uitgekozen waarbij NextJS, Tailwind en Typescript alvast geconfigureerd waren. Deze initialisatie maakte dan vervolgens een github repo aan wat gelinkt werd aan mijn Vercel deployment.
2. Development is gedaan via een dev server
   > Ik heb de NextJS dev environment gebruikt tijdens het maken van dit project. Via het CLI command `npx next dev` is het makkelijk om de dev server op te starten. Deze heeft hot reload functionaliteit, waardoor het ontzettend makkelijk en efficient was om in NextJS te programmeren.
3. Commit veranderingen naar de gelinkte branch
   > Wanneer ik een verandering gemaakt heb en deze goed werkt, commit ik deze naar de repo die gelinkt staat aan mijn Vervel deployment.
4. Vercel doet de rest
   > Wanneer Vercel een commit ziet op de main branch van de gelinkte repo, voert het automatisch opnieuw de production build fase uit op de Vercel deployment. Het eindresultaat is daarna direct te zien op de URL waar de Vercel deployment op gehost staat.

## Domeinnaam

De URL waar de website op gehost staat is:  
https://crossmarx.hi-robin.com/