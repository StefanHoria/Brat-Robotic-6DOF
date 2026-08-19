# Tools

## `fusion2urdf/`

Scriptul de export **Fusion 360 → URDF** folosit în acest proiect, inclus aici pentru
reproductibilitate. Este un fork al
[syuntoku14/fusion2urdf](https://github.com/syuntoku14/fusion2urdf), adaptat pentru **Python 3.12**
(versiunea folosită de Fusion 360 în prezent): `distutils.dir_util`, eliminat din Python 3.12, a
fost înlocuit cu `shutil`.

Licență: **MIT**, © 2018 Toshinori Kitamura — vezi [`fusion2urdf/LICENSE`](fusion2urdf/LICENSE).
Documentația originală: [`fusion2urdf/README-original.md`](fusion2urdf/README-original.md).

### Instalare

```powershell
Copy-Item ".\tools\fusion2urdf\URDF_Exporter\" -Destination "${env:APPDATA}\Autodesk\Autodesk Fusion 360\API\Scripts\" -Recurse
```

Apoi, în Fusion 360: **Utilities → Add-Ins → Scripts and Add-Ins → URDF_Exporter → Run**.

Pașii compleți și capcanele de evitat: [`docs/02-export-urdf.md`](../docs/02-export-urdf.md).
