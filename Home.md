# HWP01

## Introductie
In dit repository zijn de modulewijzer, de opdrachten en de PowerPoint presentaties opgenomen die bij de module HWP01 (Hardware Programming) van de minor Embedded Systems van de Hogeschool Rotterdam gebruikt worden.

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak, als je ons feedback wilt geven, een [issue](https://bitbucket.org/HR_ELEKTRO/hwp01/issues) aan.

## HWP01 Modulewijzer

2022/2023 versie: [modulewijzer_HWP01_2022_2023_v1.5.pdf](modulewijzer/modulewijzer_HWP01_2020_2021_v1.5.pdf)

## Presentaties

| Pdf | Opmerkingen en verwijzingen |
|---|---|
| [presentatie_wk1.pdf](presentaties/HWP01_WK1_2022.pdf)| Presentatie van week 1  |
| [presentatie_wk2.pdf](presentaties/HWP01_WK2_2022.pdf)| Presentatie van week 2  |
| [presentatie_wk3.pdf](presentaties/HWP01_WK3_2022.pdf)| Presentatie van week 3  |
| [presentatie_wk4.pdf](presentaties/HWP01_WK4_2022.pdf)| Presentatie van week 4  |
| [presentatie_wk5.pdf](presentaties/HWP01_WK5_2022.pdf)| Presentatie van week 5  |

## Opdrachten
Alle opdrachten zijn in dit document te vinden: [lab_work_v2.6.pdf](opdrachten/lab_work_v2.6.pdf)

## Beoordeling en eindcijfer
Alle opdrachten zullen worden beoordeeld. De weging en eindcijfer wordt hiermee bepaald: [Rubriek_HWP01.pdf](beoordeling/Rubriek_HWP01.pdf)

## Benodigde software

We maken bij HWP01 gebruik van:

- [Quartus Prime Lite Edition versie 18.1](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows). Let op! Dit is niet de laatste versie, maar we gebruiken deze versie omdat we die bij het vervolgvak CSC10 nodig hebben.
- ModelSim-Intel FPGA Edition, wordt automatisch geïnstalleerd als je Quartus Prime Lite Edition installeert.
- als ModelSim-Intel niet wordt geinstalleerd dan: http://download.altera.com/akdlm/software/acdsinst/18.1std/625/ib_installers/ModelSimSetup-18.1.0.625-windows.exe
- [Cyclone V device support.](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows)

De bovenstaande installatiebestanden kun je vinden in het [HWP01 Team](https://teams.microsoft.com/_#/school/files/Algemeen?threadId=19%3ADD5rqn1T8FLwzxGaPfavgqQJCS9_i5bt7BSbxgSIT241%40thread.tacv2&ctx=channel&context=Lesmateriaal&rootfolder=%252Fsites%252FEAS-ELE_HWP01_2021-2022%252FLesmateriaal) in de map *Lesmateriaal*.

## Extra Informatie

License for the LITE edition is not required: [no_license_needed.pdf](uitleg/license_not_required.txt)

Specificaties van de DE1-SoC Development Board [DE1_SoC_specificaties.pdf](uitleg/DE1-SoC_User_manual_v.1.2.2.pdf)

informatie over het koppelen van Quartus met Modelsim [Integratie_quartus_met_modelsim.pdf](uitleg/Integratie Quartus en modelsim.pdf)

FPGA pin assignments (.qsf) "made easy" : [pin_assignments.qsf](uitleg/pin_assignments.qsf)
....te gebruiken om de I/O poortnamen van je top-level design te koppelen aan de pinnen van je FPGA: 

Voorbeeld van een Finite State Machine: [FSM_example](uitleg/FSM_template.txt)
## Andere Links

http://g2384.github.io/work/VHDLformatter.html

http://vhdl.lapinoo.net/testbench/tb.php