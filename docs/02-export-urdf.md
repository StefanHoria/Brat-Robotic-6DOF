# 2. Exportul din Fusion 360 în URDF

Trecerea de la modelul CAD la o descriere de robot pe care un motor de simulare o poate citi se face
cu scriptul **fusion2urdf**, rulat ca add-in de Fusion 360. Rezultatul este un pachet ROS
complet, aflat în [`urdf/Brat_description/`](../urdf/Brat_description).

## Instalarea scriptului

Scriptul (varianta inclusă în [`tools/fusion2urdf/`](../tools/fusion2urdf), un fork adaptat pentru
Python 3.12, versiunea folosită azi de Fusion 360) se copiază în folderul de scripturi al Fusion:

```powershell
Copy-Item ".\tools\fusion2urdf\URDF_Exporter\" -Destination "${env:APPDATA}\Autodesk\Autodesk Fusion 360\API\Scripts\" -Recurse
```

Apoi se rulează din Fusion: **Utilities → Add-Ins → Scripts and Add-Ins → URDF_Exporter → Run**,
alegând un folder de destinație.

## Ce generează scriptul

```
Brat_description/
├── package.xml           # metadate pachet ROS (catkin)
├── CMakeLists.txt
├── LICENSE               # licenta MIT a fusion2urdf
├── meshes/               # 14 fisiere STL, exportate in milimetri
│   ├── base_link.stl
│   ├── Axa1_1.stl … Axa5_1.stl
│   ├── Tija_1.stl, Tija2_1.stl, capat_1.stl, capat1_1.stl
│   └── baza_gripper_1.stl, glisaj_degete_1.stl, deget1_1.stl, deget2_1.stl
├── urdf/
│   ├── Brat.urdf         # descrierea robotului (linkuri, jointuri, inertii)
│   ├── Brat.xacro        # varianta xacro, cu include-uri
│   ├── Brat.trans        # transmisii (EffortJointInterface) pentru ros_control
│   ├── Brat.gazebo       # material, frecare (mu1/mu2 = 0.2), selfCollide, plugin control
│   └── materials.xacro   # materialul "silver" (RGBA 0.7 0.7 0.7 1.0)
└── launch/
    ├── display.launch    # vizualizare in rviz
    ├── gazebo.launch     # simulare in Gazebo
    ├── controller.launch # incarcarea controllerelor
    ├── controller.yaml   # PID pe fiecare joint (p=100, i=0.01, d=10)
    └── urdf.rviz         # configuratia rviz
```

## Structura fișierului URDF

Fiecare link conține trei blocuri, iar același mesh STL este folosit atât pentru randare, cât și
pentru coliziuni:

```xml
<link name="Axa1_1">
  <inertial>                                  <!-- masa + centru de masa + tensor de inertie -->
    <origin xyz="0.00912 0.0000037 0.03994" rpy="0 0 0"/>
    <mass value="21.415609353644516"/>
    <inertia ixx="0.056695" iyy="0.07557" izz="0.099391"
             ixy="-4e-06" iyz="2e-06" ixz="-1e-05"/>
  </inertial>
  <visual>                                    <!-- geometria vizibila -->
    <origin xyz="-0.0 -0.0 -0.03" rpy="0 0 0"/>
    <geometry>
      <mesh filename="package://Brat_description/meshes/Axa1_1.stl"
            scale="0.001 0.001 0.001"/>       <!-- STL in mm -> URDF in metri -->
    </geometry>
    <material name="silver"/>
  </visual>
  <collision> … același mesh … </collision>
</link>
```

Joint-urile leagă link-urile și poartă poziția relativă a pivotului plus axa de rotație:

```xml
<joint name="Revolute 1" type="continuous">
  <origin xyz="0.0 0.0 0.03" rpy="0 0 0"/>
  <parent link="base_link"/>
  <child link="Axa1_1"/>
  <axis xyz="0.0 0.0 1.0"/>
</joint>
```

## Verificare în ROS (opțional)

Înainte de a duce modelul în Unity, corectitudinea lui poate fi verificată în ecosistemul ROS:

```bash
# copiaza Brat_description in ~/catkin_ws/src, apoi:
cd ~/catkin_ws && catkin_make && source devel/setup.bash
roslaunch Brat_description display.launch     # rviz + joint_state_publisher_gui
roslaunch Brat_description gazebo.launch      # simulare fizica in Gazebo
```

Fișierul `controller.yaml` definește deja câte un `JointPositionController` (PID `p=100`,
`i=0.01`, `d=10`) pentru fiecare joint mobil, iar `Brat.trans` declară transmisiile necesare
pentru `ros_control`.

## Probleme întâlnite

- **Joint-uri exportate greșit, fără mesaj de eroare.** Dacă URDF-ul arată anormal (piese
  suprapuse sau împrăștiate în jurul originii), cauza este aproape întotdeauna un joint definit
  greșit în Fusion. Soluția: redefinirea joint-ului și reexportul.
- **Numele joint-urilor conțin spații** (`Revolute 1`, `Slider 12`). Este comportamentul implicit
  al scriptului; funcționează în URDF și în Unity, dar necesită ghilimele în comenzile ROS.
- **Scara**: STL-urile ies în milimetri, de aceea fiecare `<mesh>` are `scale="0.001 0.001 0.001"`.
  Ștergerea acestui atribut face robotul de 1000 de ori mai mare.

---

**Pasul următor:** [3. Integrarea în Unity](03-integrare-unity.md)
