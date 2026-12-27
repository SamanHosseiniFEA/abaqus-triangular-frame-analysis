# Triangular frame analysis in Abaqus: beam, 2D and 3D solid models

One steel and concrete triangular frame, modelled three ways so the results can be compared.

Model by **Saman Hosseini**.

![Beam, 2D and 3D models of the frame](images/overview.jpg)

## Model

| Item | Value |
|---|---|
| Geometry | Right triangle, 3 m legs, 0.2 m x 0.2 m square section |
| Steel (vertical and horizontal members) | E = 200 GPa, Poisson ratio 0.3, yield 450 MPa |
| Concrete (inclined member) | E = 20 GPa, Poisson ratio 0.2, linear elastic |
| Point load | 20 kN downward at the top |
| Distributed load | 5 kPa on the inclined member (1000 N/m on the beam model) |
| Supports | Fixed at the right-angle corner, pinned at the end of the horizontal member |
| Analysis | Static, nonlinear geometry, SI units (m, N, Pa) |

![Loads and supports](images/loads-and-supports.png)

## Files

| File | Content |
|---|---|
| `Frame_Analysis.cae` | Abaqus/CAE database with the three models |
| `Frame_1D_beam.inp` | Beam elements (B21) |
| `Frame_2D_coarse.inp`, `Frame_2D_medium.inp`, `Frame_2D_fine.inp` | 2D plane strain (CPE4), three mesh sizes |
| `Frame_3D_solid.inp` | 3D solid (C3D8) |

Run an input file:

```
abaqus job=Frame_3D_solid interactive
```

## Results

| Model | Elements | Max. displacement | Support reactions (horizontal / vertical) |
|---|---|---|---|
| Beam (B21) | 205 | 0.37 mm | 3.0 / 23.0 kN |
| 2D coarse | 91 | 0.17 mm | 2.8 / 22.8 kN |
| 2D medium | 230 | 0.18 mm | 2.8 / 22.8 kN |
| 2D fine | 914 | 0.19 mm | 2.8 / 22.8 kN |
| 3D solid | 3,656 | 0.17 mm | 2.8 / 22.8 kN |

The beam model deflects more than the continuum models, largely because it spans the full centreline lengths while the continuum joints have a finite size. Peak stresses sit at corners and supports and depend on the mesh.

Also on [EngineeringDownloads.com](https://engineeringdownloads.com/product/triangular-frame-analysis-abaqus-beam-2d-3d/).
