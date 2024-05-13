# Inloggen
We loggen in door het email adress en de wachtwoord hash op te vragen uit de database. Dit geeft de member terug. In de wpf slaan we de member op in LoggedInMember. hierdoor hebben we altijd toegang tot de gegevens van de ingelogde user.<br />
Als de members email of wachtwoord fout is komt er een popup tevoorschijn waarin dit staat

# Lid toevoegen
Om een lid aan te maken worden de voornaam, achternaam, e-mail en het wachtwoord meegegeven. De member wordt dan teruggegeven. 

# Ophalen afbeeldingen uit DB
voorbeeld om afbeelding uit de database op te halen <br/>
```
var i = new BitmapImage();
        i.BeginInit();
        i.StreamSource = ImageRepository.get(1)[0];
        i.CacheOption = BitmapCacheOption.OnLoad;
        i.EndInit();
```

