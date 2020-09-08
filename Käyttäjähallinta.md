Käyttäjien tärkeiimät asetukset voidaan dokumentoida Powrshell-skriptillä `Käyttäjät-scripti.ps1`

```powershell
# Haetaan AD-käyttäjän olennaiset tiedot.

# Kysytään käyttäjältä, minkä nimiseen tiedostoon käyttäjät dokumentoidaan.
$Tiedosto = Read-Host "Anna tallennuspolku ja -nimi"

# Luetaan AD-käyttäjätiedot muuttujaan.
$Käyttäjät = Get-ADUser -Filter * -Properties DisplayName, AccountExpirationDate, Office, Description, OfficePhone, whenChanged, whenCreated 

# Putkitetaan tiedot CSV-tiedostoon.
$Käyttäjät | Export-Csv -Encoding Unicode -Delimiter "`t" -Path $Tiedosto
```