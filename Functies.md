# Inloggen
We loggen in door het email adress en de wachtwoord hash op te vragen uit de database. Dit geeft de member terug. In de wpf slaan we de member op in LoggedInMember. hierdoor hebben we altijd toegang tot de gegevens van de ingelogde user.<br />
Als de members email of wachtwoord fout is komt er een popup tevoorschijn waarin dit staat

# Lid toevoegen
Om een lid aan te maken worden de voornaam, achternaam, e-mail en het wachtwoord meegegeven. De member wordt dan teruggegeven. 

# Ophalen afbeeldingen uit DB
Voorbeeld om afbeelding uit de database op te halen <br/>
```
var i = new BitmapImage();
        i.BeginInit();
        i.StreamSource = ImageRepository.get(1)[0];
        i.CacheOption = BitmapCacheOption.OnLoad;
        i.EndInit();
```

# Toevoegen foto's aan schade melding
Om foto’s toe te voegen aan een schademelding scannen de leden een QR code. Deze qr-code opent een mail waarin de leden de foto’s kunnen toevoegen om vervolgens deze te versturen. De onderliggende link van de qr code is als volgt: mailto:roeivereniging.rivierstroom@gmail.com?subject={id}
waarin id staat voor het ID van de schademelding.

Het ophalen van de mails gebeurt via imap met de Aspose.Email package. Het is bij het mailen belangrijk dat het subject niet wordt aangepast omdat het meldingsID in het subject staat.

# Reservering plaatsen
De reservering wordt aangemaakt door de function Create aan te roepen van de reservation service.

Sequence diagram:
![ConfirmButton](https://github.com/Tygozwolle/boten/assets/113351161/b4b24328-5de8-4ee6-a5b9-0139bcc6c27f)

# Inzien reservering
Voor inzien van de reservering halen we alle reserveringen op uit de database. voor het ophalen van de reserveringen van een specifiek lid worden worden alle reserveringen van het lid opgehaad opgehaald uit de database.

# Botenlijst
Voor de botenlijst worden alle boten uit de database gehaald. Hier wordt het id, de foto, het aantal zitplaatsen en of de boot een bestuurder heeft opgehaald en in een nette lijst neergezet zoals in het wireframe Functioneel ontwerp.

