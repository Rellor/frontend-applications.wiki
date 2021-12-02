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
