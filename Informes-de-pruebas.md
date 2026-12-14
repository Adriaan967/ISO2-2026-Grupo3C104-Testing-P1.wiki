# Informes de pruebas

Unidad probada: `CalculadoraAparcamiento.calcularPrecio(entrada, salida)`. Casos diseñados en el Paso 2 e implementados con JUnit 6 en la rama `hotfix/pruebas-junit`.

| Fecha | Tests | Fallos | Errores | Cobertura de líneas | Cobertura de ramas |
|---|---|---|---|---|---|
| 2026-12-14 | 133 | 0 | 0 | 100 % (13/13) | 100 % (10/10) |

## Casos ejecutados

| Conjunto | Casos |
|---|---|
| Each use | 18 |
| Pairwise (208 parejas) | 108 |
| Decisiones y MC/DC | 7 |

## Observaciones

- La cobertura es la de `CalculadoraAparcamiento`. La interfaz de consola (`AplicacionAparcamiento`) no tiene pruebas automáticas.
- Ningún test ha fallado, así que no hay issues abiertas.

## Cómo reproducirlo

```
mvn clean verify site
```

## Surefire

![Informe de Surefire](surefire.png)

## JaCoCo

![Informe de JaCoCo](jacoco.png)
