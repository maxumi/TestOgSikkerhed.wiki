# Testplan

| **Punkt**                 | **Beskrivelse**                                                                                                                                                                       |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Formål                    | Det her for en testplan for min webapp om hvordan tests skal være uden kendskab til systemetsinterne kodeinterne kode                                                                              |
| Testtype                  | Black Box Test – funktionaliteten testes ud fra specifikationer.                                                                                                                      |
| Testobjekt                | BlazorWebApp1(Identity program)                                                                                                   |
| Ansvarlige                | Max                                                                                                                                             |
| Testmiljø                 | visual studio, browser                                                                                                  |
| Kriterier for godkendelse | Funktioner skal kunne virke under de specificeret krav for vært test                                                        |
| Værktøjer                 | xUnit, Bunit,  Moq                                                                                                                                            |
| Testrapportering          | Resultater og afvigelser dokumenteres i et testsammendrag eller testrapport.                                                                                                          |


| **Funktion** | **Testdata** | **Forventet resultat** | **Bemærkninger** |
|---|---|---|---|
| Registrer med allerede registrerede bruger | Email: `testBruger@user.com`<br>Password: `Password123` | Registreringsfejl i toppen: *Email er allerede i brug* | — |
| Registrer men har for kort password | Email: `testBruger@user.com`<br>Password: `123` | Registreringsfejl i toppen:<br>• *Email er allerede i brug*<br>• *Passwordet er for kort* | — |
| Registrer men skriver confirm password forkert | Email: `testBruger@user.com`<br>Password: `Password123`<br>Confirm password: `Password1234` | Registreringsfejl i toppen for både *Password* og *Confirm password* | Bekræfter at brugeren indtaster samme password korrekt |
| Login med rigtig password og email | Email: `testBruger@user.com`<br>Password: `Password123` | Går videre til 2-factor-skærm, hvor brugeren indtaster modtaget kode | — |
| Login med tomme felter | Email: *(tomt)*<br>Password: *(tomt)* | Registreringsfejl i toppen for både *Email* og *Password* | — |
| Afgang til `/admin-page` uden bruger | — | Bliver omdirigeret til “/” | Test af autorisations-beskyttelse |
