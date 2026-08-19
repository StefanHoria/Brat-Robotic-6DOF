# URDF — pachetul `Brat_description`

Pachet ROS generat automat de **fusion2urdf** din modelul Fusion 360. Este descrierea formală a
robotului: 14 link-uri, 13 joint-uri, mase, inerții și geometrie STL.

```
Brat_description/
├── urdf/
│   ├── Brat.urdf         # descrierea principală (linkuri + jointuri + inerții)
│   ├── Brat.xacro        # varianta xacro, cu include-uri
│   ├── Brat.trans        # transmisii ros_control (EffortJointInterface)
│   ├── Brat.gazebo       # material, frecare, selfCollide, plugin Gazebo
│   └── materials.xacro   # materialul "silver"
├── meshes/               # 14 fișiere STL (în milimetri, scalate 0.001 în URDF)
├── launch/               # display.launch, gazebo.launch, controller.launch + configurări
├── package.xml           # metadate catkin
├── CMakeLists.txt
└── LICENSE               # licența MIT a fusion2urdf
```

## Utilizare în ROS

```bash
# copiază folderul în workspace-ul catkin
cp -r Brat_description ~/catkin_ws/src/
cd ~/catkin_ws && catkin_make && source devel/setup.bash

roslaunch Brat_description display.launch    # rviz + joint_state_publisher_gui
roslaunch Brat_description gazebo.launch     # simulare fizică în Gazebo
```

## Atenție: două variante ale URDF-ului

Această versiune folosește căi ROS complete (`package://Brat_description/meshes/…`) și este
destinată **ROS / Gazebo / rviz**.

Copia din proiectul Unity —
[`unity/BratRoboticUnity/Assets/URDF/Brat_description/Brat.urdf`](../unity/BratRoboticUnity/Assets/URDF/Brat_description/Brat.urdf)
— are căile scurtate la `package://meshes/…`, pentru că URDF Importer le rezolvă relativ la
folderul fișierului `.urdf`. Dacă modifici una dintre variante, propagă modificarea și în cealaltă.

Explicații detaliate: [`docs/02-export-urdf.md`](../docs/02-export-urdf.md) și
[`docs/03-integrare-unity.md`](../docs/03-integrare-unity.md).
