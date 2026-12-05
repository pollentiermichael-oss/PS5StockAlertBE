# PS5 Stock Alert BE

Een eenvoudig Android Studio / Kotlin-project dat de officiële PlayStation Direct België-pagina's controleert voor:
- PS5 Digital Edition 825 GB
- PS5 Disc Edition 1 TB

## Belangrijke beperking van Android
De app controleert elke 5 minuten zolang het scherm/app actief is wanneer je Automatisch inschakelt. In de achtergrond gebruikt het Android WorkManager. Die staat officieel geen periodieke interval korter dan 15 minuten toe en kan controles door batterijbeheer uitstellen. Een echte 5-minuten-achtergrondgarantie is dus niet mogelijk met gewone Android-apprechten.

## Openen en bouwen
1. Installeer Android Studio: https://developer.android.com/studio
2. Pak `PS5StockAlertBE.zip` uit.
3. Kies in Android Studio **Open** en selecteer de map `PS5StockAlertBE`.
4. Wacht tot Gradle Sync klaar is.
5. Verbind een Android-telefoon met USB (USB-debugging aan) of start een emulator.
6. Klik op **Run**.
7. Voor een APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   Het bestand verschijnt normaal onder `app/build/outputs/apk/debug/app-debug.apk`.

## Hoe voorraad wordt herkend
De app haalt de openbare productpagina's op en zoekt naar duidelijke Nederlandse/Engelse voorraadteksten. Bij onduidelijke HTML, blokkering of gewijzigde website-opmaak toont hij **STATUS ONBEKEND** in plaats van ten onrechte voorraad te beloven.

De PlayStation Direct-site kan HTML, teksten, URL's of toegangsregels wijzigen. Controleer daarom de productpagina zelf voordat je koopt. Deze app is niet officieel verbonden met Sony/PlayStation en voert geen aankoop uit.

## Product-URL's
- Digital: https://direct.playstation.com/nl-be/buy-consoles/playstation5-digital-edition-console-825-gb
- Disc: https://direct.playstation.com/nl-be/buy-consoles/playstation5-console-1-tb

Als de Disc-URL verandert, pas `DISC_URL` aan in `StockChecker.kt`.


## APK bouwen zonder pc (GitHub Actions)

1. Maak op github.com een account aan en maak een nieuwe repository.
2. Pak deze project-zip uit op je gsm.
3. Upload de inhoud van de map `PS5StockAlertBE` én de map `.github` naar de repository. Zorg dat `.github/workflows/build.yml` op de hoofdmap van de repository staat (niet binnen `PS5StockAlertBE`).
4. Na het uploaden start GitHub Actions automatisch. Open het tabblad **Actions** en wacht tot **Build PS5 Stock Alert APK** groen is.
5. Open de geslaagde run en download onder **Artifacts** `PS5StockAlert-debug-apk`.
6. Pak dat artifact-ZIP-bestand uit op je gsm en installeer `app-debug.apk`.

GitHub kan vragen om toestemming om Actions uit te voeren. Deze workflow bouwt een debug-APK; Android kan vragen om installatie vanuit je browser/bestandsbeheer toe te staan.
