# Braț Robotic 6 axe — Fusion 360 → URDF → Unity

Simulare funcțională a unui braț robotic industrial de 6 axe, modelat în **Autodesk Fusion 360**,
exportat automat în format **URDF** și integrat în **Unity 6** prin *Unity Robotics Hub*
(URDF Importer + ArticulationBody) pentru operațiuni de tip **pick & place**.

> Proiect realizat pentru disciplina **Realitate Virtuală**
> Autor: **Ștefan Horia-Eusebiu** · Profesor îndrumător: **Florin Stelian Gîrbabica**

> 🇬🇧 English version: [README.md](README.md)

![Demo braț robotic în Unity](media/demo.gif)

---

## Cuprins

- [Obiectiv](#obiectiv)
- [Rezultate](#rezultate)
- [Galerie](#galerie)
- [Arhitectura proiectului](#arhitectura-proiectului)
- [Structura repository-ului](#structura-repository-ului)
- [Cum rulezi simularea](#cum-rulezi-simularea)
- [Specificații tehnice](#specificații-tehnice)
- [Documentație detaliată](#documentație-detaliată)
- [Tehnologii folosite](#tehnologii-folosite)
- [Licență și atribuiri](#licență-și-atribuiri)

---

## Obiectiv

Proiectul urmărește **integrarea modelării 3D (Fusion 360) cu motorul grafic Unity** pentru a crea
un sistem robotic funcțional, demonstrând cinematica și fizica manipulării obiectelor.

Fluxul complet, de la piesă CAD la robot controlabil în timp real, este automatizat:

```
  Fusion 360            fusion2urdf           URDF Importer            Unity 6
model + joints  ───▶  URDF + STL + inerții  ───▶  ArticulationBody  ───▶  simulare fizică
```

## Rezultate

- Simulare funcțională a brațului robotic, capabilă să reproducă mișcările mecanice reale.
- **Control cinematic** independent al fiecărei articulații, direct din tastatură.
- **Mecanism pick & place**: gripper cu două degete acționate prismatic, capabil să ridice,
  să transporte și să elibereze cuburile din scenă.
- **Fizică în timp real**: coliziuni și interacțiuni realiste între braț, obiecte și mese,
  prin `ArticulationBody` și collidere generate din geometria CAD.
- **Sistem de camere** (cameră principală + cameră secundară) pentru urmărirea operațiunilor
  din unghiuri diferite.

## Galerie

| Model CAD cu joint-uri (Fusion 360) | Robot importat în Unity |
|---|---|
| ![Model Fusion 360](media/screenshots/01-fusion360-model-joints.png) | ![Robot în Unity](media/screenshots/02-unity-brat-importat.png) |

| Gripper coborât spre cuburi | Braț ridicat pe verticală | Întindere spre masa de destinație |
|---|---|---|
| ![Gripper coborât spre cuburi](media/screenshots/04-simulare-gripper-langa-obiecte.png) | ![Braț ridicat pe verticală](media/screenshots/05-simulare-brat-vertical.png) | ![Întindere maximă](media/screenshots/06-simulare-intindere-maxima.png) |

| Detaliu gripper | Scena pick & place |
|---|---|
| ![Gripper](media/screenshots/07-gripper-detaliu.png) | ![Scena](media/screenshots/08-scena-pick-and-place.png) |

**Ierarhia importată în Unity** — fiecare link URDF devine un `GameObject` cu `ArticulationBody`,
plus sub-obiectele `Visuals` și `Collisions`:

![Editorul Unity](media/screenshots/03-unity-editor-ierarhie.png)

Înregistrarea completă a simulării: [`media/demo-simulare.mp4`](media/demo-simulare.mp4) (80 s)

## Arhitectura proiectului

| Etapă | Ce se întâmplă | Unde se vede în repo |
|---|---|---|
| **1. Proiectare CAD** | Modelare 3D modulară a componentelor (bază, brațe, gripper); definirea punctelor de pivot și a relațiilor cinematice (*joints*) direct în Fusion 360. | [`cad/`](cad/) |
| **2. Export date** | Script custom **fusion2urdf** care automatizează exportul: structură ierarhică XML (URDF) + geometrie STL, inclusiv mase și tensori de inerție calculați de Fusion. | [`urdf/`](urdf/) |
| **3. Integrare Unity** | Import prin *URDF Importer*, maparea automată a componentelor, configurarea fizicii și a limitelor de mișcare cu `ArticulationBody`. | [`unity/`](unity/) |
| **4. Simulare** | Control cinematic pe articulații, gripper funcțional, coliziuni în timp real. | [`media/`](media/) |

## Structura repository-ului

```
Brat-Robotic-6DOF/
├── cad/                          # Modelul sursă Fusion 360 (.f3d)
├── urdf/
│   └── Brat_description/         # Pachet ROS generat de fusion2urdf
│       ├── urdf/                 # Brat.urdf, Brat.xacro, Brat.trans, Brat.gazebo
│       ├── meshes/               # 14 fișiere STL (vizual + coliziuni)
│       └── launch/               # display.launch, gazebo.launch, controller.launch
├── unity/
│   └── BratRoboticUnity/         # Proiect Unity 6 (Assets, Packages, ProjectSettings)
│       └── Assets/
│           ├── Scenes/TutorialScene.unity     # scena principală
│           ├── URDF/Brat_description/         # robotul importat
│           ├── Prefabs/  Materials/  Environment/
│           └── Scripts/TargetPlacement.cs
├── docs/                         # Documentație tehnică + prezentarea PDF
└── media/                        # GIF, video demo, capturi de ecran
```

## Cum rulezi simularea

### Cerințe

- **Unity 6.2** (`6000.2.8f1`) — versiunea cu care a fost realizat proiectul
- Pachetele Robotics, instalate automat din `Packages/manifest.json`:
  - `com.unity.robotics.urdf-importer` v0.5.2
  - `com.unity.robotics.ros-tcp-connector` v0.7.0

### Pași

1. Clonează repository-ul:
   ```bash
   git clone https://github.com/<utilizator>/Brat-Robotic-6DOF.git
   ```
2. În *Unity Hub* → **Add project from disk** → selectează folderul `unity/BratRoboticUnity`.
3. Deschide scena `Assets/Scenes/TutorialScene.unity`.
4. Apasă **Play**.

Primul import durează câteva minute: Unity descarcă pachetele Robotics din Git și reconstruiește
folderul `Library/` (care nu este versionat).

### Comenzi în timpul simulării

| Tastă | Acțiune |
|---|---|
| `←` / `→` | Selectează articulația anterioară / următoare (articulația activă se colorează în roșu) |
| `↑` / `↓` | Rotește sau translatează articulația selectată |

Articulația activă și instrucțiunile sunt afișate permanent în *Game view*.

> Robotul este controlat de componenta `Controller` (URDF Importer) atașată obiectului rădăcină
> `Brat`. Parametrii folosiți în scenă: `stiffness = 10000`, `damping = 100`,
> `forceLimit = 1000`, `speed = 30 °/s`, `torque = 100`, `acceleration = 10`.

## Specificații tehnice

### Lanț cinematic

Robotul are **13 joint-uri** definite în URDF: 5 articulații rotative (axele principale),
6 legături rigide (elemente structurale fixe) și 2 articulații prismatice (degetele gripper-ului).

| Joint | Tip | Părinte → Copil | Axă | Rol |
|---|---|---|---|---|
| `Revolute 1` | continuous | `base_link` → `Axa1_1` | Z | Rotația bazei |
| `Revolute 2` | continuous | `Axa1_1` → `Axa2_1` | X | Umăr |
| `Revolute 4` | continuous | `capat1_1` → `Axa3_1` | X | Cot |
| `Revolute 8` | continuous | `capat_1` → `Axa4_1` | X | Încheietură (pitch) |
| `Revolute 9` | continuous | `Axa4_1` → `Axa5_1` | Z | Încheietură (roll) |
| `Slider 12` | prismatic | `glisaj_degete_1` → `deget1_1` | Y | Deget stânga (cursă −0,040 … 0 m) |
| `Slider 13` | prismatic | `glisaj_degete_1` → `deget2_1` | Y | Deget dreapta (cursă −0,0025 … 0,040 m) |

Rezultă **5 grade de libertate pentru poziționare + 1 pentru prehensiune** (gripper-ul, acționat
de cele două slidere).

### Masele componentelor

Calculate automat de Fusion 360 din material și volum, transferate în URDF împreună cu tensorii
de inerție:

| Link | Masă (kg) | Link | Masă (kg) |
|---|---|---|---|
| `base_link` | 5,399 | `capat1_1` | 5,485 |
| `Axa1_1` | 21,416 | `Tija2_1` | 10,207 |
| `Axa2_1` | 5,485 | `capat_1` | 5,735 |
| `Tija_1` | 10,207 | `Axa4_1` | 5,485 |
| `Axa3_1` | 5,735 | `Axa5_1` | 5,485 |
| `baza_gripper_1` | 1,404 | `glisaj_degete_1` | 0,969 |
| `deget1_1` | 0,767 | `deget2_1` | 0,767 |

Masă totală: **≈ 79,5 kg**. Mesh-urile STL sunt exportate în milimetri și scalate cu
`0.001 0.001 0.001` în URDF.

## Documentație detaliată

| Document | Conținut |
|---|---|
| [`docs/01-modelare-cad.md`](docs/01-modelare-cad.md) | Modelarea în Fusion 360: componente, joint-uri, reguli de respectat înainte de export |
| [`docs/02-export-urdf.md`](docs/02-export-urdf.md) | Rularea scriptului fusion2urdf, structura pachetului generat, verificare în ROS |
| [`docs/03-integrare-unity.md`](docs/03-integrare-unity.md) | Importul în Unity, configurarea `ArticulationBody`, problemele întâlnite și soluțiile |
| [`docs/04-cinematica-si-parametri.md`](docs/04-cinematica-si-parametri.md) | Lanțul cinematic complet, parametrii de control, reglarea fizicii |
| [`docs/prezentare/`](docs/prezentare/) | Prezentarea PDF susținută la curs |

## Tehnologii folosite

| Tehnologie | Versiune | Rol |
|---|---|---|
| Autodesk Fusion 360 | — | Modelare CAD, definirea joint-urilor, calculul maselor |
| [fusion2urdf](https://github.com/syuntoku14/fusion2urdf) | — | Export automat Fusion 360 → URDF + STL |
| Unity | 6.2 (`6000.2.8f1`) | Motor grafic, fizică, randare |
| [URDF Importer](https://github.com/Unity-Technologies/URDF-Importer) | v0.5.2 | Import URDF, generare `ArticulationBody` |
| [ROS TCP Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector) | v0.7.0 | Comunicație Unity ↔ ROS (pregătit pentru extindere) |
| [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub) | — | Scena, prefab-urile și scripturile de bază pick & place |

## Licență și atribuiri

**Lucrarea proprie** — modelul CAD, descrierea URDF a robotului, configurarea scenei Unity,
documentația și materialele media: © 2026 Ștefan Horia-Eusebiu, **toate drepturile rezervate**.
Repository-ul este public pentru consultare și evaluare academică; nu este publicat sub o licență
open-source. Pentru orice altă utilizare, contactați autorul.

**Componente terțe**, incluse cu licențele lor originale — detalii complete în [`NOTICE`](NOTICE):

| Componentă | Autor | Licență |
|---|---|---|
| [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub) — scena, prefab-urile, `TargetPlacement.cs`, asset-urile de mediu | Unity Technologies | [Apache 2.0](THIRD-PARTY-LICENSES/Apache-2.0.txt) |
| [fusion2urdf](https://github.com/syuntoku14/fusion2urdf) — scriptul de export și șabloanele pachetului ROS | Toshinori Kitamura | [MIT](tools/fusion2urdf/LICENSE) |

Pachetele `urdf-importer` și `ros-tcp-connector` nu sunt incluse în repo — Unity le descarcă
automat din depozitele lor Git, conform `Packages/manifest.json`.
