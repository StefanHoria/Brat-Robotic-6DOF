# 4. Cinematică și parametri

Referință tehnică a modelului: lanțul cinematic complet, parametrii fizici preluați din CAD și
setările de control folosite în simulare. Sursa tuturor valorilor este
[`urdf/Brat_description/urdf/Brat.urdf`](../urdf/Brat_description/urdf/Brat.urdf) și scena Unity.

## Lanțul cinematic

```mermaid
graph TD
    B[base_link] -->|Revolute 1 · Z| A1[Axa1_1]
    A1 -->|Revolute 2 · X| A2[Axa2_1]
    A2 -->|Rigid 3| T1[Tija_1]
    T1 -->|Rigid 5| C1[capat1_1]
    C1 -->|Revolute 4 · X| A3[Axa3_1]
    A3 -->|Rigid 6| T2[Tija2_1]
    T2 -->|Rigid 7| C2[capat_1]
    C2 -->|Revolute 8 · X| A4[Axa4_1]
    A4 -->|Revolute 9 · Z| A5[Axa5_1]
    A5 -->|Rigid 10| BG[baza_gripper_1]
    BG -->|Rigid 11| GL[glisaj_degete_1]
    GL -->|Slider 12 · Y| D1[deget1_1]
    GL -->|Slider 13 · Y| D2[deget2_1]
```

Lanțul este serial până la `glisaj_degete_1`, unde se ramifică în cele două degete ale gripper-ului.

## Tabelul complet al joint-urilor

Originile sunt exprimate în metri, relativ la link-ul părinte; toate au `rpy = 0 0 0`
(orientarea este conținută în geometria mesh-urilor).

| Joint | Tip | Părinte → Copil | Origine `xyz` (m) | Axă |
|---|---|---|---|---|
| `Revolute 1` | continuous | `base_link` → `Axa1_1` | `0, 0, 0.030` | `0, 0, 1` |
| `Revolute 2` | continuous | `Axa1_1` → `Axa2_1` | `0.140, 0.00003, 0.040` | `1, 0.0002, 0` |
| `Rigid 3` | fixed | `Axa2_1` → `Tija_1` | `0.045, 0.0001, 0.0675` | — |
| `Rigid 5` | fixed | `Tija_1` → `capat1_1` | `0, 0.0004, 0.280` | — |
| `Revolute 4` | continuous | `capat1_1` → `Axa3_1` | `0.075, 0.099, −0.318` | `1, 0.0002, 0` |
| `Rigid 6` | fixed | `Axa3_1` → `Tija2_1` | `−0.185, −0.099, 0.453` | — |
| `Rigid 7` | fixed | `Tija2_1` → `capat_1` | `0.275, 0.103, 0.832` | — |
| `Revolute 8` | continuous | `capat_1` → `Axa4_1` | `−0.207, −0.103, −0.487` | `1, 0.0002, 0` |
| `Revolute 9` | continuous | `Axa4_1` → `Axa5_1` | `0.045, −0.0009, 0.067` | `0, −0.013, 1` |
| `Rigid 10` | fixed | `Axa5_1` → `baza_gripper_1` | `0.067, −0.001, 0.045` | — |
| `Rigid 11` | fixed | `baza_gripper_1` → `glisaj_degete_1` | `0.045, −0.0005, 0` | — |
| `Slider 12` | prismatic | `glisaj_degete_1` → `deget1_1` | `1.038, −0.582, −0.111` | `−0.011, −1, −0.013` |
| `Slider 13` | prismatic | `glisaj_degete_1` → `deget2_1` | `1.041, −0.582, −0.198` | `−0.011, −1, −0.013` |

Abaterile minuscule de la axele ideale (`0.000218`, `−0.013278`) provin din geometria reală a
modelului CAD și sunt păstrate ca atare de exportator — nu sunt erori.

### Limite de cursă

Singurele joint-uri cu limite sunt cele ale gripper-ului:

| Joint | `lower` | `upper` | `effort` | `velocity` |
|---|---|---|---|---|
| `Slider 12` | −0,040 m | 0 m | 100 | 100 |
| `Slider 13` | −0,0025 m | 0,040 m | 100 | 100 |

Cursa utilă a fiecărui deget este de **40 mm**, deci deschiderea totală a gripper-ului este de
aproximativ **80 mm**. Axele rotative sunt de tip `continuous` — rotație nelimitată, fără opritoare.

## Parametri fizici din CAD

| Link | Masă (kg) | Centru de masă `xyz` (m) | Inerție `ixx, iyy, izz` |
|---|---|---|---|
| `base_link` | 5,399 | `0,0000, 0,0000, 0,0103` | `0,014332, 0,014332, 0,028229` |
| `Axa1_1` | 21,416 | `0,0091, 0,0000, 0,0399` | `0,056695, 0,075570, 0,099391` |
| `Axa2_1` | 5,485 | `0,0458, 0,0000, 0,0114` | `0,005090, 0,007214, 0,005967` |
| `Tija_1` | 10,207 | `0,0000, 0,0002, 0,1400` | `0,077519, 0,077519, 0,007276` |
| `Axa3_1` | 5,735 | `−0,1833, −0,0987, 0,3961` | `0,005184, 0,008028, 0,006750` |
| `capat1_1` | 5,485 | `0,0008, 0,0001, 0,0561` | `0,005090, 0,007214, 0,005967` |
| `Tija2_1` | 10,207 | `0,0000, 0,0003, 0,1400` | `0,077519, 0,077518, 0,007276` |
| `capat_1` | 5,735 | `−0,2641, −0,1026, −0,4889` | `0,006750, 0,008028, 0,005184` |
| `Axa4_1` | 5,485 | `0,0458, −0,0001, 0,0114` | `0,005090, 0,007214, 0,005967` |
| `Axa5_1` | 5,485 | `0,0114, −0,0007, 0,0458` | `0,005967, 0,007214, 0,005090` |
| `baza_gripper_1` | 1,404 | `0,0148, −0,0002, 0,0000` | `0,000875, 0,000747, 0,000747` |
| `glisaj_degete_1` | 0,969 | `0,0308, −0,0003, 0,0000` | `0,001488, 0,001050, 0,001036` |
| `deget1_1` | 0,767 | `−0,9288, 0,5756, 0,1107` | `0,000167, 0,002592, 0,002439` |
| `deget2_1` | 0,767 | `−0,9314, 0,6255, 0,1989` | `0,000167, 0,002592, 0,002439` |

**Masă totală ≈ 79,5 kg.** Pe lângă componentele diagonale de mai sus, URDF-ul conține și termenii
de produs (`ixy`, `iyz`, `ixz`); toți sunt transferați automat în `ArticulationBody`-ul
corespunzător din Unity.

## Parametri de control (Unity)

Setați pe componenta `Controller` a obiectului `Brat` și aplicați la runtime pe toate
articulațiile:

```
control        = position     # modul de control
stiffness      = 10000
damping        = 100
forceLimit     = 1000
speed          = 30 °/s
torque         = 100
acceleration   = 10
highLightColor = roșu
```

### Cum se reglează

| Simptom | Ce se ajustează |
|---|---|
| Brațul „cedează” sub greutate, nu ține poziția | crește `stiffness` sau `forceLimit` |
| Articulațiile oscilează / vibrează la oprire | crește `damping` |
| Mișcarea e prea lentă sau prea bruscă la comandă | ajustează `speed` |
| Robotul se prăbușește la Play | verifică `Immovable` pe `base_link` |

Ordinea de încercare recomandată: mai întâi `stiffness` (cât de ferm ține poziția), apoi `damping`
(cât de repede se liniștește), abia la final `forceLimit`.

## Parametri Gazebo

Pentru rularea în ROS/Gazebo, `Brat.gazebo` definește pentru fiecare link:

- material `Gazebo/Silver`;
- coeficienți de frecare `mu1 = mu2 = 0.2`;
- `selfCollide = true` — link-urile se pot ciocni între ele;
- pluginul `libgazebo_ros_control.so` pentru interfața cu `ros_control`.

Controllerele sunt definite în `launch/controller.yaml`: câte un `JointPositionController` de tip
`effort_controllers` pentru fiecare joint mobil, cu PID `p = 100`, `i = 0.01`, `d = 10`, plus un
`joint_state_controller` care publică stările la 50 Hz.

---

**Înapoi la:** [README](../README.md) · [1. Modelare CAD](01-modelare-cad.md) ·
[2. Export URDF](02-export-urdf.md) · [3. Integrare Unity](03-integrare-unity.md)
