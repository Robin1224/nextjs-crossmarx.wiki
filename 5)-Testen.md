Tijdens het maken van de website heb ik eigenlijk continu getest, door iedere keer te checken op de dev server wat voor effect mijn veranderingen hebben.  

Omdat ik werkte met Tailwind en Typescript, heb ik een stuk minder echt formeel hoeven testen dan verwacht. Styling was erg makkelijk om snel aan te passen, en veranderingen werden ook vrijwel meteen getoond op de dev server vanwege de Hot Reload van NextJS. Zo heb ik eigenlijk constant kleine veranderingen gemaakt tot het er uiteindelijk uitzag zoals ik wou.
Ook heb ik in de functionele code uiteindelijk relatief weinig hoeven testen. Vanwege het feit dat ik Typescript heb gebruikt, kwamen veel problemen al aan het licht in de compiler, en hoefde ik dit niet pas tijdens het testen van de website te vinden.

## Authenticatie

Hetgeen wat ik wel vaak echt heb moeten testen was de authenticatie. Ik kwam bij het integreren van mijn authenticatie veel problemen tegen, en ik heb daarom ook veel tijd besteed om dit correct te integreren.

Een van de problemen die ik bijvoorbeeld vaak tegenkwam tijdens het testen van mijn authenticatie, was dat ik de 