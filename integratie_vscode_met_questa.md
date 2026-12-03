# Gebruik Questa vanuit VSCode

*Onderstaande handleiding is een aangepaste versie van de handleiding "Gebruik ModelSim vanuit VSCode" die is gemaakt door Joran Klaui met hulp van Kees van Voorthuizen, studenten in de minor ES in 2024-2025, waarvoor dank!*

De Questa interface is vrij beperkt en traag, je kan er dus ook voor kiezen om gebruik te maken van Visual Studio Code om VHDL te schrijven. Je moet echter nog wel de Questa GUI gebruiken om de Waveform Viewer uit te lezen.

![Voorbeeld VHDL in VScode](Integratie_vscode_met_questa_01.png)

### Instellen omgeving

Om de volgende stappen te volgen moet je eerst de [Installatiehandleiding](installatie_software) hebben voltooid.

1. Installeer [VSCode](https://code.visualstudio.com/) en de volgende extensies ([Modern VHDL](https://marketplace.visualstudio.com/items?itemName=rjyoung.vscode-modern-vhdl-support), [VHDL formatter](https://marketplace.visualstudio.com/items?itemName=Vinrobot.vhdl-formatter), [PowerShell](https://marketplace.visualstudio.com/items?itemName=ms-vscode.powershell))

    ![Gebruikte extensies](Integratie_vscode_met_questa_02.png)

2. Open met VSCode de folder waarin je wilt werken. Maak hierin een subfolder aan met de naam '.vscode' en sla hierin de bestanden [tasks.json](vscode_templates/tasks.json) en [launch.json](vscode_templates/launch.json) op.

    ![Voorbeeld .vscode folder](Integratie_vscode_met_questa_03.png)

3. Voer voor een nieuw project het volgende commando uit, dit maakt een nieuwe design library aan met de naam 'work'.

    ```sh
    vlib work
    ```

### Compileren van code

Open een programma in VSCode. Als je nu Ctrl+Shift+B indrukt wordt het actieve bestand gecompileerd. Als het goed is krijg je de volgende uitvoer te zien:

![Voorbeeld compilatie VHDL](Integratie_vscode_met_questa_04.png)

### Simuleren van code

Open een testbench in VSCode, door F5 in te drukken wordt de code gecompileert en vervolgens uitgevoerd. Let op: de bestandsnaam (exclusief extensie) moet gelijk zijn aan de entiteitsnaam. Als het goed is krijg je de volgende uitvoer te zien:

![Voorbeeld simulatie VHDL](Integratie_vscode_met_questa_05.png)

### Gebruik van de Waveform Viewer

Het is soms toch nodig om de uitvoer van een testbench te kunnen bekijken in Questa. Hiervoor is een speciale taak die Questa opent, automatisch alle signalen van het component in de viewer toont en de volledige testbench uitvoert. Druk Ctrl+Shift+P in en zoek naar het commando 'Tasks: Run Task', voer hierna 'vsim simulate waveform' in. 

![Voorbeeld Waveform Viewer](Integratie_vscode_met_questa_06.png)

### Extra informatie

Zie hier voor meer informatie over gebruik van Questa (Questa kent dezelfde commando's als ModelSim) via de command prompt:
[https://vhdlwhiz.com/the-modelsim-commands-you-need-to-know/](https://vhdlwhiz.com/the-modelsim-commands-you-need-to-know/)