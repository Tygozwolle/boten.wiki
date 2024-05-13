# [C4 model](https://github.com/Tygozwolle/boten/wiki/C4-model)
(stukje tekst over c4 model)

# Business Logica
Deze library bevat alle code die gerelateerd is aan de business logica.

# DataAccess
De connectie met de database.

# Database
De database is opgesteld volgens het volgende ERD:
![](Images/erd.png)

# [WPF](https://github.com/Tygozwolle/boten/wiki/WPF)
De visuele weergave van de applicatie door middel van een WPF.

Het mainscherm is opgebouwd uit een header en een sidebar. naast de sidebar word de actieve pagina getoond <br/>
De verschillende pagina's worden opgeslagen in de Pages map. elke pagina heeft zijn eigen xaml en cs code bestanden.

# Email
De code voor het versturen van de emails.

# Secrets
De gegevens van de gebruikte services worden veilig opgeslagen en niet rechtstreeks in code gezet door gebruik te maken van DotNet secrets. Dit is om ervoor te zorgen dat niet iedereen zomaar bij onze wachtwoorden kan komen. 

Voor de DatabaseAccess library gebruiken we de volgende secrets:
```
"DB:adress": “gegevens hier invoeren”,
"DB:username": “gegevens hier invoeren”,
"DB:password": “gegevens hier invoeren”
```
Voor de Roeivereniging library gebruiken we de volgende secrets:
```
"Mail:username": “gegevens hier invoeren”,
"Mail:password": “gegevens hier invoeren”
```

