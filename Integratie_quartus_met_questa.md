# Gebruik Questa vanuit Quartus

Om vanuit Quartus Questa te gebruiken om je testbench te simuleren moet je eerst een Quartus project aanmaken (een lege entity is
voldoende) van je te implementeren hardware.

In het onderstaande voorbeeld is een project aangemaakt "assigment2" waarin een 7-segment decoder is beschreven in de file "seven_segment_decoder.vhd".
De file "assignment2.vhd" bevat de top-level beschrijving waarin de 7-segment decoder als component wordt gebruikt. 

![](Integratie_quartus_met_questa_01.png)

Een testbench om de 7-segment decoder te testen is beschikbaar in de file [assignment2_tb.vhd](https://raw.githubusercontent.com/HR-ELEKTRO/hwp1/refs/heads/main/progs/assignment2_tb.vhd).

Deze testbench kan vanuit Quartus worden uitgevoerd door de volgende stappen te volgen:

1. Kies in het hoofdmenu voor "Tools > Options...".
2. Kies onder "General" voor "EDA Tool Options" en vul bij "Questa Altera FPGA" het directory waar de executable van Questa te vinden is in:

    ![](Integratie_quartus_met_questa_02.png)

    Let op! Het directory niet invullen bij "QuestaSim" maar bij "Questa Altera FPGA".

3. Klik op "OK" en Kies vervolgens in het hoofdmenu voor "Assignments > Settings..."
4. Kies onder "EDA Tool Settings" voor "Simulation" en kies bij "Tool name" voor "Questa Altera FPGA".
5. Kies bij "Format for output netlist" voor "VHDL".
6. Selecteer "Compile test bench" en klik op de knop "Test Benches...":

    ![](Integratie_quartus_met_questa_03.png)

7. Klik op "New":

    ![](Integratie_quartus_met_questa_04.png)

8. Vul bij "Test bench name" de naam van je testbench entity in.
9. Voeg vervolgens de VHDL-filenaam waarin de testbench staat toe bij "File name" en klik op de knop "Add" en vervolgens op "OK":

    ![](Integratie_quartus_met_questa_05.png)

10. Klik nogmaals op OK:

    ![](Integratie_quartus_met_questa_06.png)

11. Als in de code van de testbench VHDL-2008 code is gebruikt (en dat is in dit geval zo), controleer dan of onder "Compiler Settings" bij "VHDL input" "VHDL 2008" geselecteerd is: 

    ![](Integratie_quartus_met_questa_07.png)

12. Klik op "OK".

13. Kies in het hoofdmenu voor "Tools > Run Simulation Tool > RTL Simulation" om de simulatie te starten.

    Als je het design nog niet hebt gecompileerd, dan verschijnt de volgende foutmelding:
    
    ![](Integratie_quartus_met_questa_07a.png)

    Compileer, in dat geval, je design en probeer het opnieuw.
    Als het goed is, dan wordt Questa nu gestart en wordt de testbench gecompileerd en gesimuleerd.

    Het resultaat van de simulatie staat in het "Transcript"-window.

14. Klik op de tab "Wave" (en vervolgens op het "Zoom Full" knopje ![](Integratie_quartus_met_modelsim_09.png)) om ook de gesimuleerde waveforms van de in de testbench gebruikte signalen te zien:

     ![](Integratie_quartus_met_questa_08.png)

    Het voordeel van deze manier van werken is dat je nu geen Questa project meer aan hoeft te maken en je waveforms automatisch worden toegevoegd.

    Het nadeel is, dat je niet snel even een aanpassing in je code kan doen en opnieuw simuleren, dit moet nu allemaal via Quartus verlopen (al staat je vrij om alsnog een project in Questa aan te maken).
 