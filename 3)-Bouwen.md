# Inleiding

Ik heb bij het bouwen van dit project veel frameworks, services en libraries gebruikt die nieuw voor mij waren. Een aantal daarvan zijn bijvoorbeeld:
* NextJS
* Tailwind CSS
* Typescript
* RadixUI React
* Firebase 
  * Firestore Realtime Database
  * Firebase Authentication

Ik ben daarom tegen veel dingen aangelopen, en uiteindelijk heb bijvoorbeeld ik één van de drie weken bijvoorbeeld bijna volledig besteed aan het werkend krijgen van mijn authenticatie. Uiteindelijk heb ik wel afgekregen wat ik voor deze sprint af wou hebben, ook al kunnen veel plekken wel wat polishing gebruiken. 

> Mijn doel deze sprint was om de home pagina (grotendeels) af te krijgen, de functionaliteit van de tabs werkend te hebben, en een basis te leggen voor de authenticatie.

&nbsp;

# Kenmerken

<img src="https://github.com/Robin1224/nextjs-crossmarx/assets/81151231/7eb2345b-70aa-4405-91a5-b898e3a2ba3f" align="right" width="350"> 

## NextJS

Dit project is gemaakt in NextJS als React framework. Dit betekent dat ik NextJS gebruik om mijn React te renderen, en ik ook gebruik maak van  Next Fonts om mijn fonts te optimaliseren.

Omdat ik tabs heb gebruikt van RadixUI heb ik ervoor gekozen om mijn pagina's als verschillende componenten te maken op 1 pagina. Dit betekent echter dat ik niet alle functionaliteit van Next volledig benut, en in de toekomst wil ik deze component structuur dan ook omzetten naar meerdere pagina's, waarbij ik dan de Next Router gebruik voor een betere gebruikers en developers ervaring.

&nbsp;

<img src="https://github.com/Robin1224/nextjs-crossmarx/assets/81151231/f7c39c7c-136b-4d0e-aafa-7ab3f45dd907" width="400">

&nbsp;

Het project is geïnitialiseerd via de officiële Vercel website, en hierbij heb ik een template gekozen waar Tailwind en Typescript alvast geconfigureerd zijn. Deze twee libraries heb ik dan ook uitgebreid toegepast bij het maken van dit project.

<br clear="right">

&nbsp;

## Tailwind CSS

<img src="https://github.com/Robin1224/nextjs-crossmarx/assets/81151231/98d9a588-2b5d-4d24-8f80-a1b7dd050a2b" align="left" width="400">

Voor alle styling van dit project heb ik voor het eerst gebruik gemaakt van Tailwind CSS. Tailwind is volledig gebaseerd op _utility-first components_. Dit betekent dat alle styling binnen in de Javascript staat. De styling is samengesteld uit een heleboel pre-made classes. Tijdens de build fase maakt Tailwind vervolgens een stylesheet waarin alleen de classes die in de Javascript gebruikt zijn verwerkt zijn. Dit maakt het makkelijk om snel te itereren en testen met mijn css. 

Wanneer ik de styling van een component wil veranderen, hoef ik dit component alleen maar te vinden binnen mijn javascript, en kan ik hier dan makkelijk en snel de styling veranderen. Hierdoor kan ik snel verschillende stylings uitproberen om te zien welke het beste werkt.

<img src="https://github.com/Robin1224/nextjs-crossmarx/assets/81151231/2892e60c-64d1-441c-a32a-68e8f27d63bc" align="right" width="500">

Het grootste nadeel van Tailwind is echter dat het ervoor zorgt dat de Javascript code minder overzichtelijk wordt. Iedere component krijgt een hele hoop classes, waardoor het lastiger is om de structuur van de code te zien. Persoonlijk vind ik dit echter geen probleem. Ik kan mij voorstellen dat bij projecten op grotere schaal dit voor problemen kan zorgen, maar zelf had ik er maar weinig last van.

Een ander nadeel van Tailwind is dat het lastiger is om styling te hergebruiken. Zo heeft ieder component individueel een lijst aan classes wat de styling van alleen dat component aangeeft. Uiteindelijk is dit in mijn project niet echt een probleem geweest, maar bij de styling van de tabs specifiek merkte ik dat iedere tab precies dezelfde styles had. Toen ik deze styling wou aanpassen, merkte ik al snel dat dit nogal vervelend was. Dit heb ik op simpele wijze opgelost; ik heb de styling in een aparte variabele gezet, en dit variabele als className property gebruikt op de components. Dit is ook te zien op deze screenshot.

<br clear="right">

## Typescript

Ook heb ik in dit project voor het eerst Typescript gebruikt. Normaal is Javascript _dynamically typed_, wat in principe betekent dat het type van een variabele (string, number, function, etc) af hangt van de value die het toegewezen krijgt. Wanneer je een value binnen aanhalingstekens zet bijvoorbeeld ("value"), dan maakt javascript er automatisch een string van. Assign je een nummer als value (43), dan maakt Javascript er automatisch een number type van.

Typescript zorgt ervoor dat ieder variabele (en argumenten van functies) een specifiek type toegewezen krijgt. Dit is iets extra werk, en dit is een hele nieuwe structuur als je vanilla JS gewend bent (zoals ik), maar uiteindelijk zorgt het wel voor meer overzicht. Er is niet per se een beter dan de ander, maar static typing kan wel een aantal voordelen met zich meebrengen.

### Voordelen typescript

* **Debugging**  
  
  Bij een dynamically typed language, is het soms lastiger fouten op te sporen. Veel fouten presenteren zichzelf pas bij het testen, en zijn daardoor ook makkelijk te missen als je een specifieke edge case niet (goed) getest hebt. Wanneer je project statically typed is, kan de compiler veel problemen al vinden voordat je überhaupt hoeft te testen. Als je ergens in je code bijvoorbeeld een knop hebt die een nummer toewijst aan een variabele wat eigenlijk een string is, zou je dit normaal pas tegenkomen wanneer je deze knop indrukt. Met Typescript krijg je echter meteen al een foutmelding. Omdat je bij het maken van de variabele de type string toewijst, weet de compiler meteen al dat er nooit een number value aan toegewezen kan worden.
  
* **Developer experience**

  <img src="https://github.com/Robin1224/nextjs-crossmarx/assets/81151231/e0a36067-ee89-42df-ae76-dd5338cad113" align="right" width="800">

  Ook bepaalde elementen van de developer experience zijn fijner wanneer er in Typescript gewerkt wordt. Zo kan de code editor bij het hoveren van bepaalde objecten meer informatie geven, omdat het duidelijker is wat alles doet wanneer het statisch aangegeven is en niet zomaar kan veranderen. Daarnaast kan de editor bijvoorbeeld ook betere autocomplete bieden wanneer de typering statisch aangegeven is.

&nbsp;

# Code conventies

Tijdens het maken van deze website heb ik 5 conventies uitgekozen uit de Google HTML/CSS Styleguide om goed op te letten. Deze heb ik hieronder gedocumenteerd:

## Conventie 1: Action Items

Mark todos and action items with TODO.
Highlight todos by using the keyword TODO only, not other common formats like @@.
Append a contact (username or mailing list) in parentheses as with the format TODO(contact).
Append action items after a colon as in TODO: action item.

```html
<!-- TODO: remove optional tags -->
<ul>
  <li>Apples</li>
  <li>Oranges</li>
</ul>
```

## Conventie 2: Semantics

Use HTML according to its purpose.
Use elements (sometimes incorrectly called “tags”) for what they have been created for. For example, use heading elements for headings, p elements for paragraphs, a elements for anchors, etc.
Using HTML according to its purpose is important for accessibility, reuse, and code efficiency reasons.

```html
<!-- Not recommended -->
<div onclick="goToRecommendations();">All recommendations</div>
```

```html
<!-- Recommended -->
<a href="recommendations/">All recommendations</a>
```

## Conventie 3: Multimedia Fallback

Provide alternative contents for multimedia.
For multimedia, such as images, videos, animated objects via canvas, make sure to offer alternative access. For images that means use of meaningful alternative text (alt) and for video and audio transcripts and captions, if available.
Providing alternative contents is important for accessibility reasons: A blind user has few cues to tell what an image is about without @alt, and other users may have no way of understanding what video or audio contents are about either.
(For images whose alt attributes would introduce redundancy, and for images whose purpose is purely decorative which you cannot immediately use CSS for, use no alternative text, as in alt="".)

```html
<!-- Not recommended -->
<img src="spreadsheet.png">
```

```html
<!-- Recommended -->
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```

## Conventie 4: Separation of Concerns

Separate structure from presentation from behavior.
Strictly keep structure (markup), presentation (styling), and behavior (scripting) apart, and try to keep the interaction between the three to an absolute minimum.
That is, make sure documents and templates contain only HTML and HTML that is solely serving structural purposes. Move everything presentational into style sheets, and everything behavioral into scripts.
In addition, keep the contact area as small as possible by linking as few style sheets and scripts as possible from documents and templates.
Separating structure from presentation from behavior is important for maintenance reasons. It is always more expensive to change HTML documents and templates than it is to update style sheets and scripts.

```html
<!-- Not recommended -->
<!DOCTYPE html>
<title>HTML sucks</title>
<link rel="stylesheet" href="base.css" media="screen">
<link rel="stylesheet" href="grid.css" media="screen">
<link rel="stylesheet" href="print.css" media="print">
<h1 style="font-size: 1em;">HTML sucks</h1>
<p>I’ve read about this on a few sites but now I’m sure:
  <u>HTML is stupid!!1</u>
<center>I can’t believe there’s no way to control the styling of
  my website without doing everything all over again!</center>
```

```html
<!-- Recommended -->
<!DOCTYPE html>
<title>My first CSS-only redesign</title>
<link rel="stylesheet" href="default.css">
<h1>My first CSS-only redesign</h1>
<p>I’ve read about this on a few sites but today I’m actually
  doing it: separating concerns and avoiding anything in the HTML of
  my website that is presentational.
<p>It’s awesome!
```

## Conventie 5: id Attributes

Avoid unnecessary id attributes.
Prefer class attributes for styling and data attributes for scripting.
Where id attributes are strictly required, always include a hyphen in the value to ensure it does not match the JavaScript identifier syntax, e.g. use user-profile rather than just profile or userProfile.
When an element has an id attribute, browsers will make that available as a [named property on the global window prototype](https://html.spec.whatwg.org/multipage/window-object.html#named-access-on-the-window-object), which may cause unexpected behavior. While id attribute values containing a hyphen are still available as property names, these cannot be referenced as global JavaScript variables.

```html
<!-- Not recommended: `window.userProfile` will resolve to reference the <div> node -->
<div id="userProfile"></div>
```

```html
<!-- Recommended: `id` attribute is required and its value includes a hyphen -->
<div aria-describedby="user-profile">
  …
  <div id="user-profile"></div>
  …
</div>
```