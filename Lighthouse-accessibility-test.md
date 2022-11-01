# Lighthouse test van chocomel.nl
![Screenshot_20221025_121108](https://user-images.githubusercontent.com/81859699/197747156-131a6e3f-50f7-4bab-acae-aa4c5ee63218.png)

Het probleem is dat de background en foreground hebben niet genoeg contrast ratio.
<img width="960" alt="Screenshot_20221025_122745" src="https://user-images.githubusercontent.com/81859699/197750413-0086925c-aa06-42da-adb3-1f9fe9bf754d.png">
<img width="960" alt="Screenshot_20221025_122755" src="https://user-images.githubusercontent.com/81859699/197750476-bdd7988f-70c7-41cd-a18d-24786afecaaa.png">
<img width="960" alt="Screenshot_20221025_122803" src="https://user-images.githubusercontent.com/81859699/197750510-5302ff5d-4709-45b8-a589-f7e1a994c754.png">
<img width="960" alt="Screenshot_20221025_122811" src="https://user-images.githubusercontent.com/81859699/197750531-c5f4f5f6-8d04-4e8c-8597-71d18cb3aceb.png">

Wat ging goed:


### [aria-*] attributes match their roles
Niet alle ARIA role-attribute combinaties zijn geldig. Deze regel controleert of elke rol is voorzien van toegestane attributen.

### [aria-hidden="true"] is not present on the document <body>
Documentinhoud is niet toegankelijk voor ondersteunende technologie als <body aria-hidden="true">.







