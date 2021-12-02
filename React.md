React is een flexibele Javascipt library gemaakt voor user interfaces.

## React Components

Een react component bestaat uit een functie met een return op het einde. In deze return kan je vervolgens de output zetten. Dit is vooral de html die je wil gaan zien. In dit voorbeeld maak ik een klein stukje informatie.

```javascript
const Article = () => {
  return (
    <header>
      <h1>Grasparkiet</h1>
      <p>De grasparkiet is een gezellige, kleine papegaaiachtige die erg populair is als huisdier. 
      Grasparkieten kunnen goed tam worden.</p>
    </header>
  );
};
```

## Props

Props zijn properties die je mee kan geven om data mee te laten zien. In het voorbeeld die je hier zit is een prop gemaakt. Deze prop pakt de name van de  name die meegegeven word. Vervolgens kan je in het element name= meegeven met de naam die erbij moet komen.

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
```