# 1. Modelarea CAD în Fusion 360

Prima etapă a proiectului a fost proiectarea completă a brațului robotic în **Autodesk Fusion 360**.
Fișierul sursă se află în [`cad/Brat-Robotic-v6.f3d`](../cad/Brat-Robotic-v6.f3d).

![Modelul în Fusion 360, cu joint-urile definite](../media/screenshots/01-fusion360-model-joints.png)

## Structura modelului

Modelul este **modular**: fiecare piesă care se mișcă independent este o componentă separată.
Această descompunere nu este estetică — ea determină direct structura fișierului URDF, pentru că
scriptul de export transformă *fiecare componentă într-un link* și *fiecare joint Fusion într-un
joint URDF*.

| Componentă Fusion | Rol mecanic |
|---|---|
| `base_link` | Postamentul fix, ancorat la masă |
| `Axa1_1` | Coloana rotativă (rotația bazei în jurul axei Z) |
| `Axa2_1` | Umărul |
| `Tija_1`, `capat1_1` | Braț inferior + capătul lui (elemente structurale) |
| `Axa3_1` | Cotul |
| `Tija2_1`, `capat_1` | Braț superior + capătul lui |
| `Axa4_1` | Încheietura (pitch) |
| `Axa5_1` | Încheietura (roll) |
| `baza_gripper_1` | Flanșa de prindere a gripper-ului |
| `glisaj_degete_1` | Ghidajul liniar al degetelor |
| `deget1_1`, `deget2_1` | Cele două degete ale gripper-ului |

## Joint-urile definite în CAD

Relațiile cinematice au fost definite **direct în mediul CAD**, nu ulterior în Unity. Fusion 360
oferă exact tipurile de care avem nevoie, iar scriptul de export le recunoaște 1:1:

| Tip Fusion | Tip URDF rezultat | Folosit pentru |
|---|---|---|
| `Revolute` | `continuous` | Cele 5 axe de rotație |
| `Rigid` | `fixed` | Legăturile structurale dintre tije și capete |
| `Slider` | `prismatic` | Cele două degete ale gripper-ului |

Un detaliu esențial: joint-urile `Slider` sunt singurele cărora li s-au impus **limite de cursă**
în Fusion (`−0,040 … 0 m` pentru primul deget, `−0,0025 … 0,040 m` pentru al doilea). Ele apar în
URDF ca atribute `<limit lower=... upper=...>`. Axele rotative au rămas `continuous` (rotație
nelimitată), pentru că în simulare nu era nevoie de opritoare mecanice.

## Reguli obligatorii înainte de export

Scriptul `fusion2urdf` este strict; nerespectarea acestor reguli produce fie o eroare, fie —
mai neplăcut — un URDF aparent valid, dar cu geometrie deplasată:

1. **Componenta rădăcină trebuie să se numească exact `base_link`.** Altfel exportul eșuează.
2. **Fără componente imbricate.** O componentă poate conține doar *bodies*, nu alte componente.
3. **Ordinea la definirea joint-ului contează**: link-ul *părinte* trebuie ales ca **Component2**,
   nu ca Component1. Dacă `base_link` este selectat primul, apare eroarea `KeyError: base_link__1`.
4. **Axa Z trebuie să fie verticală** în model — Fusion nu o orientează așa implicit, iar robotul
   ar apărea culcat în rviz/Unity.
5. **Nu se poziționează joint-urile prin dialogul de editare al joint-ului.** Alinierea se face
   mutând componentele, altfel proprietățile vizuale și de coliziune ale link-urilor se decalează.
6. Sunt suportate **doar** joint-urile `Rigid`, `Slider` și `Revolute`.

## Ce se exportă automat din CAD

Un avantaj major al fluxului este că nu trebuie estimat nimic manual: Fusion cunoaște materialul și
volumul fiecărei piese, deci calculează și trimite mai departe în URDF:

- **masa** fiecărui link (de la 0,767 kg pentru un deget, până la 21,416 kg pentru coloana `Axa1_1`);
- **centrul de masă** (`<origin xyz>` din tag-ul `<inertial>`);
- **tensorul de inerție** complet (`ixx`, `iyy`, `izz`, `ixy`, `iyz`, `ixz`).

Aceste valori sunt cele care fac ca simularea fizică din Unity să se comporte credibil: un braț
cu inerția reală se oprește altfel decât unul cu mase inventate.

---

**Pasul următor:** [2. Exportul în URDF](02-export-urdf.md)
