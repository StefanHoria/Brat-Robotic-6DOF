# CAD — model sursă Fusion 360

`Brat-Robotic-v6.f3d` — arhiva Fusion 360 cu modelul complet al brațului robotic: toate
componentele, joint-urile și materialele din care Fusion calculează masele și inerțiile.

## Cum se deschide

1. Autodesk Fusion 360 → **File → Open → Open from my computer**
2. Selectează `Brat-Robotic-v6.f3d`

## Ce conține

Fiecare piesă mobilă este o **componentă** separată, iar componenta rădăcină se numește
`base_link` — cerință obligatorie a exportatorului URDF. Joint-urile sunt definite direct în CAD:
`Revolute` pentru cele 5 axe de rotație, `Slider` pentru degetele gripper-ului și `Rigid` pentru
legăturile structurale.

Detalii complete despre structura modelului și regulile de modelare:
[`docs/01-modelare-cad.md`](../docs/01-modelare-cad.md).

## Reexport în URDF

Modelul poate fi reexportat oricând cu scriptul din [`tools/fusion2urdf/`](../tools/fusion2urdf) —
pașii sunt în [`docs/02-export-urdf.md`](../docs/02-export-urdf.md).
