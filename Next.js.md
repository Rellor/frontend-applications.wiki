Voor het maken van mijn Next.js app ben ik de stappen gaan volgen die op de tutorial gegeven worden voor het maken van een Next.js app en het uploaden van die app naar Vercel. 

## Installatie 

Het installeren van Next.js is eigenlijk erg simpel. Dit kan namelijk via de terminal. Wanneer je in de terminal bent moet je naar de map gaan waar je heen wil en vervolgens `npx create-next-app appnaam` uitvoeren. Dit maakt de app en zet alvast een begin op om mee te werken.

## Pagina's maken

Het maken van pagina's binnen Next.js is erg simpel. Je stopt de pagina die je wil hebben in de map pages en boem hij staat. Vervolgens kan je de pagina opstarten en html erin zetten. Een voorbeeld van wat je in de code zou kunnen zetten is:
```javascript
export default function FirstPost() {
  return <h1>First Post</h1>
}
```
Omdat next niet werkt met directe links is het laden van pagina's ook een stuk sneller! Om hiervoor te zorgen is er een routing systeem gemaakt. Om dit te kunnen gebruiken moet je `Link` importeren via `import Link from 'next/link'` bovenaan de pagina. Vervolgens kan je dit nu in je page zetten als  
```javascript
<h1 className="title">
  Read{' '}
  <Link href="/posts/first-post">
    <a>this page!</a>
  </Link>
</h1>
```

Hier gaat de link naar de pagina http://localhost:3000/first-post!

## Head
Als je de favicon of titel van een pagina wil aanpassen kan je gebruik maken van de `<Head> </Head>` Tag. Hierin kan je al je gewoonlijke `html tags` stoppen die je ook in de head zal doen. Hieronder valt bijvoorbeeld de `title`
```javascript
      <Head>
        <title>First Post</title>
      </Head>
```

## Titles/Footers
Om te zorgen dat alle Title en footers op de pagina's gelijk zijn kan je aparte components aanmaken voor een Title of footer. In mijn app maak ik de Title en footer op deze manier:
```javascript
export const Title = ({ children }) => {
  return <h1 className="App-header"> {children} </h1>;
};

export const Footer = ({ children }) => {
  return <h2 className="App-footer"> {children} </h2>;
};
```
Wat hier interessant is is dat ik `{ children }` gebruik. Dat houd in dat alles wat binnen de `<Footer> </Footer>` Of `<Title> </Title>` Tags staat te zien zal zijn.

## CSS

CSS kan je binnen Next.js scoped en global gebruiken of een layout. Maar wat houd dat in?

### Scoped
Next.js ondersteund styled-jsx. Dat is een “CSS-in-JS” library. Hierdoor kan je gemakkelijk css schrijven binnen components.
```javascript
<style jsx>{`
  …
`}</style>
```
### Layout

Om een layout te maken moet je eerst een component maken die layout heet. Vervolgens kan je dit stukje code daarin stoppen:
```javascript
export default function Layout({ children }) {
  return <div>{children}</div>
}
```
Alles wat je vervolgens in de `<layout> </layout>` tags zet krijgt de style die daaraan gekoppeld is. 

### Global CSS

Om globale css te kunnen maken moet je een file aanmaken met de naam `pages/_app.js` en daar dit stukje code in zetten:
```javascript
export default function App({ Component, pageProps }) {
  return <Component {...pageProps} />
}
```
Na het aanmaken kan je de globale css importen in dezelfde file met `import '../styles/global.css'` Er is geen andere manier om globale css te gebruiken.