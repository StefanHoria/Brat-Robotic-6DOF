# 3. Integrarea în Unity

Etapa finală: aducerea robotului descris în URDF într-o scenă Unity funcțională, cu fizică reală și
control interactiv. Proiectul se află în [`unity/BratRoboticUnity/`](../unity/BratRoboticUnity) și
este construit peste tutorialul *Pick-and-Place* din **Unity Robotics Hub**.

![Ierarhia robotului în editorul Unity](../media/screenshots/03-unity-editor-ierarhie.png)

## Configurația proiectului

| Element | Valoare |
|---|---|
| Versiune Unity | `6000.2.8f1` (Unity 6.2) |
| URDF Importer | `com.unity.robotics.urdf-importer` v0.5.2 |
| ROS TCP Connector | `com.unity.robotics.ros-tcp-connector` v0.7.0 |
| Scena principală | `Assets/Scenes/TutorialScene.unity` |

Ambele pachete Robotics sunt referite direct din Git în `Packages/manifest.json`, deci se descarcă
automat la prima deschidere a proiectului.

## Importul robotului

1. Pachetul `Brat_description` (URDF + `meshes/`) se copiază în `Assets/URDF/`.
2. Click dreapta pe `Brat.urdf` → **Import Robot from Selected URDF file**.
3. În fereastra de import se aleg axa de orientare și modul de generare a colliderelor.

### Problema căilor către mesh-uri

URDF-ul generat de fusion2urdf folosește căi în stil ROS:

```xml
<mesh filename="package://Brat_description/meshes/base_link.stl" .../>
```

URDF Importer rezolvă `package://` **relativ la folderul în care se află fișierul `.urdf`**, deci
căuta `Assets/URDF/Brat_description/Brat_description/meshes/…` și nu găsea nimic. Soluția aplicată a
fost eliminarea numelui pachetului din cale, în copia din Unity:

```xml
<mesh filename="package://meshes/base_link.stl" .../>
```

Din acest motiv există două variante ale fișierului, ambele păstrate în repo:

| Fișier | Căi mesh | Destinat pentru |
|---|---|---|
| [`urdf/Brat_description/urdf/Brat.urdf`](../urdf/Brat_description/urdf/Brat.urdf) | `package://Brat_description/meshes/…` | ROS / Gazebo / rviz |
| [`unity/…/Assets/URDF/Brat_description/Brat.urdf`](../unity/BratRoboticUnity/Assets/URDF/Brat_description/Brat.urdf) | `package://meshes/…` | importul în Unity |

## Ce generează importul

Fiecare `<link>` din URDF devine un `GameObject` cu:

- un **`ArticulationBody`** — masa, centrul de masă și tensorul de inerție preluate din URDF;
- un sub-obiect **`Visuals`** — mesh-ul STL randat, cu materialul `silver`;
- un sub-obiect **`Collisions`** — același mesh, folosit ca `MeshCollider`;
- componentele `UrdfLink`, `UrdfJoint`, `UrdfVisuals`, `UrdfCollisions` și `JointControl`.

Rezultă un lanț de **14 `ArticulationBody`**, configurate astfel:

| Tip joint URDF | `ArticulationJointType` în Unity | Număr |
|---|---|---|
| `fixed` | `FixedJoint` | 7 (inclusiv `base_link`) |
| `continuous` | `RevoluteJoint` | 5 |
| `prismatic` | `PrismaticJoint` | 2 |

`base_link` are `Immovable = 1` — este ancora întregului lanț; fără ea robotul ar cădea sub
propria greutate (≈ 79,5 kg). Gravitația rămâne activă pe toate celelalte link-uri.

Pe obiectul rădăcină `Brat` se adaugă componentele `UrdfRobot`, `UrdfPlugins` și `Controller`.

## Controlul articulațiilor

Componenta `Controller` (din URDF Importer) parcurge lanțul de `ArticulationBody` și, la `Start()`,
scrie parametrii de drive pe fiecare articulație:

| Parametru | Valoare | Efect |
|---|---|---|
| `stiffness` | 10000 | Cât de „tare” urmărește articulația poziția-țintă |
| `damping` | 100 | Amortizarea oscilațiilor |
| `forceLimit` | 1000 | Cuplul maxim pe care îl poate aplica motorul virtual |
| `speed` | 30 °/s | Viteza de deplasare la apăsarea tastei |
| `torque` | 100 | Folosit în modul de control în cuplu |
| `acceleration` | 10 | Folosit în modul de control în accelerație |

> În fișierul scenei, câmpurile `stiffness`/`damping` ale fiecărui `ArticulationBody` apar cu
> valoarea 0 — nu este o eroare: ele sunt scrise la runtime de `Controller`, la pornirea simulării.

Interacțiunea: `←` / `→` schimbă articulația selectată (cea activă se colorează în roșu prin
`highLightColor`), iar `↑` / `↓` o acționează în sens pozitiv sau negativ.

## Scena

![Scena pick & place](../media/screenshots/08-scena-pick-and-place.png)

- **`Brat`** — robotul importat, poziționat la `y = 0.634`, adică exact pe blatul mesei.
- **`Table`, `Table (1)`, `Table (3)`** — mesele din `Assets/Prefabs/Table.prefab`.
- **`Target` … `Target (9)`** — zece cuburi manipulabile (`Target.prefab`), cu `Rigidbody` și
  textură nesimetrică, ca rotația lor să fie vizibilă.
- **`TargetPlacement`** — zona-țintă de depunere, gestionată de
  [`Assets/Scripts/TargetPlacement.cs`](../unity/BratRoboticUnity/Assets/Scripts/TargetPlacement.cs),
  care schimbă culoarea zonei când obiectul este plasat corect.
- **`Main Camera` + `Camera Secundara`** — două puncte de vedere asupra operațiunii; camera
  secundară (FOV 60°) este cea din care s-au făcut înregistrările.
- **`Directional Light`** — iluminarea scenei.

## Observații privind fizica

- Colliderele sunt **mesh collidere generate din geometria CAD**, nu forme primitive aproximative;
  de aici și contactul realist dintre degete și cuburi.
- Prinderea se bazează pe **frecare și forța de strângere**, nu pe „lipirea” obiectului de gripper:
  cuburile pot aluneca dacă strângerea este insuficientă.
- Mesajul „There are 2 audio listeners in the scene”, vizibil în consolă în înregistrare, provine
  din a doua cameră și nu afectează simularea.

---

**Pasul următor:** [4. Cinematică și parametri](04-cinematica-si-parametri.md)
