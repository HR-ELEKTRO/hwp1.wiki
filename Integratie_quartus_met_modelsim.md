# Gebruik ModelSim vanuit Quartus

Om vanuit Quartus ModelSim te gebruiken om je testbench te simuleren moet je eerst een Quartus project aanmaken (een lege entity is
voldoende) van je te implementeren hardware.

In het onderstaande voorbeeld is een project aangemaakt "assigment2" waarin een 7-segment decoder is beschreven in de file "seven_segment_decoder.vhd".
De file "assignment2.vhd" bevat de top-level beschrijving waarin de 7-segment decoder als component wordt gebruikt. 

![](Integratie_quartus_met_modelsim_01.png)

Een testbench om de 7-segment decoder te testen is beschikbaar in de file [assignment2_tb.vhd](https://raw.githubusercontent.com/HR-ELEKTRO/hwp1/refs/heads/main/progs/assignment2_tb.vhd).

Deze testbench kan vanuit Quartus worden uitgevoerd door de volgende stappen te volgen:

1. Kies in het hoofdmenu voor "Tools > Options...".
2. Kies onder "General" voor "EDA Tool Options" en vul bij ModelSim-Altera het directory waar de executable van ModelSim te vinden is in:

![](Integratie_quartus_met_modelsim_02.png)

Let op! Het directory niet invullen bij "ModelSim" maar bij "ModelSim-Altera".

3. Klik op "OK" en Kies vervolgens in het hoofdmenu voor "Assignments > Settings..."
4. Kies onder "General" voor "EDA Tool Options" en kies bij "Tool name" voor "ModelSim-Altera".
5. Kies bij "Format for output netlist" voor "VHDL".
6. Selecteer "Compile test bench" en klik op de knop "Test Benches...":

![](Integratie_quartus_met_modelsim_03.png)

7. Klik op "New":

![](Integratie_quartus_met_modelsim_04.png)

8. Vul bij "Test bench name" de naam van je testbench entity in.
9. Voeg vervolgens de VHDL-filenaam waarin de testbench staat toe bij "File name" en klik op de knop "Add" en vervolgens op "OK":

![](Integratie_quartus_met_modelsim_05.png)

10. Klik nogmaals op OK:

![](Integratie_quartus_met_modelsim_06.png)

11. Als in de code van de testbench VHDL-2008 code is gebruikt (en dat is in dit geval zo), selecteer dan onder "Compiler Settings" bij "VHDL input" "VHDL 2008": 

![](Integratie_quartus_met_modelsim_07.png)

12. Klik op "OK".

Nu kun je door in het hoofdmenu te kiezen voor "Tools > Run Simulation Tool > RTL Simulation" een simulatie starten. 
Je moet wel even wachten tot het ModelSim icoontje op de taakbalk van Windows verschijnt en er vervolgens op klikken.
Het resultaat van de simulatie staat in het "Transcript"-window.

Als je op de tab "Wave" klikt (en vervolgens op het "Zoom Full" knopje ![](Integratie_quartus_met_modelsim_09.png)), dan zie je ook de gesimuleerde waveforms van de in de testbench gebruikte signalen:

![](Integratie_quartus_met_modelsim_08.png)

Het voordeel van deze manier van werken is dat je nu geen ModelSim project meer aan hoeft te maken en je waveforms automatisch worden toegevoegd.

Het nadeel is, dat je niet snel even een aanpassing in je code kan doen en opnieuw simuleren, dit moet nu allemaal via Quartus verlopen (al staat je vrij om alsnog een project in ModelSim aan te maken).
 