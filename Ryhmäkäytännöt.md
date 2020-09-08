# Tomialueen ryhmäkäytäntö (Default Domain Policy)

Toimialuetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukittuu kolmesta virheellisestä salasanasta.
* Lukitus voidaan avata vain järjestelmänvalvojan toimesta.
* Virheellisten salasanojen laskuri nollataan 24:ssa tunnissa.
* Pakotettu uloskirjaus sallittujen kirjautumisaikojen ulkopuolella.

## Skripti ryhmäkäytäntöjen dokumentointiin

Ryhmäkäytännöt voi dokumentoida `GPOskripti.ps1` avulla.

```powershell
# Skripti, joka tuottaa HTML-pohjaisen raportin ryhmäkäytännöistä

# Kysytään käyttäjältä tiedoston nimi ja polku

$Tiedosto = Read-Host -Prompt " Anna tiedoston polku ja nimi"

# Luodaan kaikki GPO:t sisältävä HTML-raportti ja tallennetaan se
Get-GPOReport -All -ReportType Html -Path $Tiedosto
```

## Ryhmäkäytäntöraportti

Viimeisin [https://github.com/IlkkaNieminen/Tietoturva/blob/master/GPOraportti.html](Raportti) löytyy code-sivulta