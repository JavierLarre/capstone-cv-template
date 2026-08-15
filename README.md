# Plantilla para Currículum Vitae para Capstone (IIC2164)

Plantilla de CV para el curso de capstone de computación. 

Preview: ![preview](preview.png)

Para compilar a PDF utiliza:

```sh
typst compile IIC2164.2026-2.S1.CV.Larre.Javier.typ
```

Necesitas tener [Typst](https://typst.app/) instalado.

## Cómo usar

Esta plantilla fue hecha a partir de otro template: [basic-resume](https://typst.app/universe/package/basic-resume), por lo que puedes usar las funciones definidas ahí.

- `#show resume.with` inicia el CV y aplica el estilo del template, si escoges no usarlo entonces utilizará un estilo default.
- `ramos` construye una tabla de ramos a partir de un archivo csv colocado en el _root_ del proyecto.
