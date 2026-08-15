# Plantilla para Currículum Vitae para Capstone (IIC2164)

### Preview: 

![preview](preview.png)

# Cómo compilar

Para compilar a PDF utiliza:

```sh
typst compile IIC2164.2026-2.S1.CV.Larre.Javier.typ
```

**Necesitarás tener [Typst](https://typst.app/) instalado.**

# Cómo usar

Esta plantilla fue hecha a partir de otro template: [basic-resume](https://typst.app/universe/package/basic-resume), por lo que puedes usar las funciones definidas ahí.

- `#show resume.with` inicia el CV y aplica el estilo del template, si escoges no usarlo entonces utilizará un estilo default.
- `ramos` construye una tabla de ramos a partir de un archivo csv colocado en el _root_ del proyecto.

Agradecimientos a [ivy](https://github.com/luvvyamy) por introducirme a Typst.
