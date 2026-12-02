# Installatiehandleiding 

Op deze pagina vind je een beknopte handleiding om de voor HWP1 benodigde software te installeren op je eigen pc.

De volgende software moet geïnstalleerd worden.

- Quartus Prime Lite Edition **versie 25.1**.
  Deze *Integrated Development Environment* (IDE) ga je gebruiken hardware te configureren op de FPGA van het DE1-SoC board.
- Questa - Intel FPGA Edition **versies 25.1**.
  Deze *Simulatie tool* ga je gebruiken om de VHDL-code, waarmee je de hardware op de FPGA van het DE1-SoC board gaat configureren, te ontwikkelen en te testen.

## Installatiebestand downloaden

Het benodigde installatiebestand kun je zelf downloaden van de [Altera website](https://www.altera.com/downloads/fpga-development-tools/quartus-prime-lite-edition-design-software-version-25-1-windows) of via de volgende link:

- voor Windows: [qinst-lite-windows-25.1std-1129.exe](https://hrnl-my.sharepoint.com/:u:/g/personal/brojz_hr_nl/IQCHmqJZ3JrxRoxY-qUqWGpRAdJKu97sj_leZebQxClJPfI?e=CuV3No)
- voor Linux: [qinst-lite-linux-25.1std-1129.run](https://hrnl-my.sharepoint.com/:u:/g/personal/brojz_hr_nl/IQD27Ovhz_kdQZ4vgyQcpJyzAU2NghzVffGLtfbNKyh1zIc?e=IRaR9)

## Installatie bestand uitvoeren

1. Voer het installatiebestand uit en zet de vinkjes als volgt:

    ![](Install_Quartus_25_1_01.png)

2. Klik vervolgens op *Download & Install*. Tijd voor koffie!

## Licentie aanvragen

Om Questa - Altera FPGA Starter Edition te kunnen gebruiken moet je een gratis licentie aanvragen. 
Bij de vervolgcursus CSC1 heb je ook een licentie nodig voor de Nios V softcore processor. 
Het is handig om deze licentie nu meteen aan te vragen.

1. Ga naar [https://www.altera.com/](https://www.altera.com/) en klik op poppetje rechtsboven om in te loggen of om een account aan te maken.

2. Type je hr-mailadres in.

3. Vul je gegevens in en klik op *Create Account*.

4. Klik op *Send Activation Token*.

5. Vul het token dat je via de mail hebt ontvangen in en klik op *Login*.

6. Klik onder de tegel *Self Service Licensing Center* op *Access Portal*.

7. Klik op *Sign up for Evaluation or No-Cost Licenses*.

8. Zet de vinkje als volgt:

    ![](Install_Quartus_25_1_02.png)

9.  Klik rechtsonder op *Next*.

10. Klik op de knop *+New Computer*.

11. Vul de gegevens in en klik op *Save*.

12. Zet een vinkje bij *I have read and agree to Altera’s Privacy Notice and Terms of Use*.

13. Klik op de knop *Generate*.

14. Na verloop van tijd ontvang je een mail met daarin het licentiebestand. Sla dit bestand op in een map op je computer.
Bijvoorbeeld in `C:\altera_lite\25.1std`

## Licentie activeren

1. Open Quartus Prime Lite Edition om de Nios V licentie te activeren.

2. Klik op *Tools* en vervolgens op *License Setup*.

3. Vul bij *Licence file:* het pad in naar het licentiebestand dat je zojuist hebt opgeslagen.

    ![](Install_Quartus_25_1_03.png)

4. Klik op *OK*.

5. Sluit Quartus Prime Lite Edition af.

6. Open een command prompt (Windows Terminal) en voer het volgende commando uit:

    ```
    setx SALT_LICENSE_SERVER <path_to_license_file>
    ```

    Waarbij je `<path_to_license_file>` vervangt door het pad naar het licentiebestand dat je zojuist hebt opgeslagen. Bijvoorbeeld:

    ```
    setx SALT_LICENSE_SERVER C:\altera_lite\25.1std\LR-211041_License.dat
    ```

7. Als de licentie goed geactiveerd is, dan kun je nu Questa Altera FPGA Edition openen.

