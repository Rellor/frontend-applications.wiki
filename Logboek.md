## Dag 1: 22/11/2021

### Wat heb ik gedaan?
Weer een mooie start van het laatste vak! Vandaag ben ik bezig geweest met het opzetten van een react project en het maken van een header en footer via componenten.

### Hoe is het gegaan?
Ging erg goed! Ik heb alles afgekregen dat ik af wou hebben en heb al een hoop geleerd over de werking van react.

### Stukje(s) code:
```javascript
export const Title = ({ children }) => { return <h1 className="App-header"> {children} </h1>;}
//Title aanmaken en zeggen dat de text die in de title komt uit de children moet komen (binnen de <Title> tag in een ander bestand)
```

## Dag 2: 23/11/2021

### Wat heb ik gedaan?
Ik ben vandaag van react overgestapt naar Next.js. Dit zodat ik uiteindelijk mijn project bij vercel kan hosten. Ik ben binnen next via de tutorial op de site verder gegaan met het opzetten van components en ook de style van de pagina. 

### Hoe is het gegaan?
Ging goed! Ik had eerst twijfels over wat ik nou precies wou doen maar ben uiteindelijk voor next.js gegaan. Vervolgens ben ik met de hulp van de docent en een tutorial erg ver gekomen!

### Stukje(s) code:
Om een globale style te maken kan je een layout verzinnen. Deze dan om alles heen zetten en boem. Je hebt een globale style!
```javascript
import styles from './layout.module.css'

export default function Layout({ children }) {
  return <div className={styles.container}>{children}</div>
}
```

## Dag 3: 24/11/2021

### Wat heb ik gedaan?
Ik ben vandaag vergeten een heel deel te committen helaas... Maar verder ben ik wel druk bezig geweest! Ik ben bezig geweest met het maken van een provider voor mijn data. Deze provider haalt de data op en kan je net als je layout in de main app over alles heen zetten en dan kan je overal je data ophalen!

### Hoe is het gegaan?
Best moeizaam. Ik had lang met de docent gezeten om mijn provider aan de praat te krijgen omdat er steeds een fout was. Deze fout had te maken met mijn benamingen en kon ik gelukkig nadat we erachter kwamen snel verhelpen!

### Stukje(s) code:
```javascript
const KanyeContext = createContext(null);
//de context aanmaken

export const KanyeProvider = ({ children }) => {
//provider aanmaken
  const [json, setJson] = useState(null);
//usestate aanmaken
  useEffect(() => {
    d3.json(
      "https://raw.githubusercontent.com/ajzbc/kanye.rest/master/quotes.json"
//data ophalen
    ).then((json) => {
      const myWords = json + ''
      const wordsSeperate = myWords.split(" ")
      const wordsRemovedI = wordsSeperate.toString().replace(/["%?!.0&123456789"]/g, ' ').toLowerCase().replaceAll(' ', '').split(',').filter(word => !!word.length)
      setJson(wordsRemovedI);
//data filteren en setten
    });
  }, []);

  return (
    <KanyeContext.Provider value={json}>{children}</KanyeContext.Provider>
  );
//de contextprovider aanmaken, een value geven en zeggen dat de children aangeven wat erin staat
};
```

## Dag 4: 25/11/2021

### Wat heb ik gedaan?
Bezig geweest met het maken van components en het implementeren van mijn d3 file in de app. Verder ook nog gewerkt aan de wiki en de README.

### Hoe is het gegaan?
Het ging vandaag wat minder goed dan gehoopt. Ik ben tot nu toe nog niet veel verder gekomen met het implementeren van mijn wordcloud. Wel ben ik een stuk verder gekomen met de components en heb ik mijn wikiw/readme weer bijgehouden!

### Stukje(s) code:
```javascript
//helaas kan ik nog geen werkend stukje code laten zien...
```

## Dag 5: 26/11/2021

### Wat heb ik gedaan?
Vandaag ben ik verder gegaan met het implementeren van mijn wordcloud in react. Verder had ik vandaag niet veel tijd omdat ik moest werken.

### Hoe is het gegaan?
De dingen waaraan ik had gewerkt gingen niet geweldig. Ik loop nogsteeds vast bij hetzelfde gedeelte. cloud() word momenteel niet gezien ookal maak ik nog extra gebruik van d3-cloud. Ik ga maandag hier meer over vragen. Verder ben ik wel aan mijn wiki gegaan. Dit ging wel goed!

### Stukje(s) code:
```javascript
//helaas kan ik nog geen werkend stukje code laten zien...
```

## Dag 6: 29/11/2021

### Wat heb ik gedaan?
Vandaag ben ik weer verder gegaan met het implementeren van mijn wordcloud in react. Daarnaast ben ik gaan kijken naar de deployment van mijn app via vercel en het opschonen van mijn code op basis van prettier.

### Hoe is het gegaan?
Erg goed! Ik heb hulp gehad van Angelo en de wordcloud werk! Nu kan ik verder gaan met het werkend krijgen van de filters bij de wordcloud horen. Met het deployen ging het prima en mijn code ziet er een stuk schoner uit door prettier!

### Stukje(s) code:
```javascript
//Ref aanmaken zodat je die aan kan roepen binnen een svg. In de ref kan je de chart maken
const ref = useD3(
    (svg) => { 
      if (!data) return
     //wordcloud opzet
     
      }[data]
    );

    if (!data) return null

//ref is hierbij de data van de wordcloud
    return (
    <svg
      ref={ref}
      style={{
        height: 500,
        width: "100%",
        marginRight: "0px",
        marginLeft: "0px"
      }}
    >
     )
```