# Unity — proiectul de simulare

`BratRoboticUnity/` este proiectul Unity care conține scena de simulare a brațului robotic.

## Deschidere

1. *Unity Hub* → **Add → Add project from disk** → selectează folderul `BratRoboticUnity`
2. Deschide-l cu **Unity 6.2 (`6000.2.8f1`)**
3. Deschide scena `Assets/Scenes/TutorialScene.unity`
4. **Play**

La prima deschidere, Unity descarcă pachetele Robotics din Git și reconstruiește folderul
`Library/` — poate dura câteva minute. `Library/`, `Temp/`, `obj/` și fișierele de proiect ale
IDE-urilor nu sunt versionate (vezi [`.gitignore`](../.gitignore)).

## Comenzi

| Tastă | Acțiune |
|---|---|
| `←` / `→` | Selectează articulația (cea activă devine roșie) |
| `↑` / `↓` | Acționează articulația selectată |

## Structura `Assets/`

| Folder | Conținut |
|---|---|
| `Scenes/` | `TutorialScene.unity` — scena principală: robot, mese, 10 cuburi-țintă, două camere |
| `URDF/Brat_description/` | Robotul importat: URDF cu căi adaptate pentru Unity, mesh-uri STL, materiale |
| `Prefabs/` | `Table`, `Target`, `TargetPlacement` |
| `Materials/` | Materialele scenei (podea, cuburi, zona-țintă) |
| `Environment/` | Modelele meselor și textura blatului |
| `Scripts/` | `TargetPlacement.cs` — detectarea plasării corecte a obiectului |
| `RosMessages/` | Definiții de mesaje ROS (pregătite pentru extinderea cu ROS TCP Connector) |

## Dependențe

Din `Packages/manifest.json`, descărcate automat din Git:

- `com.unity.robotics.urdf-importer` v0.5.2
- `com.unity.robotics.ros-tcp-connector` v0.7.0

## Detalii de implementare

Configurarea `ArticulationBody`, parametrii de control și problemele întâlnite la import sunt
descrise în [`docs/03-integrare-unity.md`](../docs/03-integrare-unity.md).

## Proveniență

Proiectul pornește de la tutorialul *Pick-and-Place* din
[Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub)
(© 2020 Unity Technologies, licență [Apache 2.0](../THIRD-PARTY-LICENSES/Apache-2.0.txt) —
lista fișierelor preluate se află în [`NOTICE`](../NOTICE)),
din care s-au păstrat scena, prefab-urile și asset-urile de mediu. Robotul original (Niryo One) a
fost înlocuit cu brațul robotic modelat în cadrul acestui proiect, iar scenele și scripturile
nefolosite au fost eliminate.
