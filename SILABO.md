# 📘 Sílabo — Fundamentos de Programación (SXMEN)

**Duración:** lunes 7 de diciembre de 2026 – sábado 27 de marzo de 2027 (16 semanas)
**Dedicación:** 1 hora diaria, de lunes a sábado. Domingo: descanso o repaso.
**Objetivo:** empezar desde cero y llegar al nivel del examen final de *Fundamentos de Programación (1INF01) – PUCP*: pseudocódigo (PSeInt) y lenguaje C.
**Lenguajes:** Python (semanas 1–8) → PSeInt (9–10) → C (11–16)

---

## 📝 Sistema de evaluación (escala vigesimal 0–20)
| Evaluación | Qué es | Peso |
|---|---|---|
| **PD** — Práctica Dirigida | Todos los viernes. Ejercicios guiados: **puedes preguntar** y no tiene nota | 0 % |
| **PC** — Práctica Calificada | 4 prácticas con nota, de **90 minutos**. Se elimina la más baja | 30 % |
| **Parcial** | Python, semanas 1–7. **2 horas** | 30 % |
| **Final** | PSeInt + C, al estilo del examen de la PUCP. **3 horas**, 3 preguntas | 40 % |

**Nota final** = 0.30 × Promedio PC + 0.30 × Parcial + 0.40 × Final
**Apruebas con 11.** 🎯

### Reglas de las PC, el parcial y el final
- Sin apuntes, sin internet y **sin pedirle ayuda a Claude** durante la prueba.
- Controlas tu tiempo con un cronómetro. Al terminar pegas tu código en el chat.
- Se califica con una rúbrica: que funcione, que valide datos, nombres de variables claros, comentarios y orden. Igual que en la PUCP.
- Las notas se registran en `evaluaciones/notas.md`.

---

## 📅 Calendario
| Sem | Fechas | Tema | Evaluación |
|---|---|---|---|
| 1 | 7 – 13 dic | **Python:** `print`, variables, `input`, operaciones `+ - * / // %` | PD1 (vie 11) |
| 2 | 14 – 20 dic | Decisiones: `if / elif / else`, comparaciones, `and / or / not`, validar datos | PD2 (vie 18) |
| 3 | 21 – 27 dic 🎄 | *Semana ligera:* bucle `while`, contadores | PD3 (mié 23) |
| 4 | 28 dic – 3 ene 🎆 | *Semana ligera:* bucle `for` y `range` | PD4 (mié 30) |
| 5 | 4 – 10 ene | **Manipular dígitos** con bucles: contar, sumar e invertir cifras | PD5 (vie 8) · **PC1 (sáb 9)**: semanas 1–4 |
| 6 | 11 – 17 ene | Bucles anidados, divisores, **números primos** | PD6 (vie 15) |
| 7 | 18 – 24 ene | **Funciones**: parámetros y `return` | PD7 (vie 22) · **PC2 (sáb 23)**: semanas 5–6 |
| 8 | 25 – 31 ene | Repaso general | **PARCIAL (sáb 30)**: semanas 1–7 |
| 9 | 1 – 7 feb | **PSeInt** (perfil PUCP): `Leer`, `Escribir`, `Si`, `Mientras`, `Para`, `mod`, `trunc` | PD8 (vie 5) |
| 10 | 8 – 14 feb | PSeInt: problemas de estilo examen (dígitos, rangos, validaciones) | PD9 (vie 12) · **PC3 (sáb 13)**: PSeInt |
| 11 | 15 – 21 feb | **Lenguaje C:** `printf`, `scanf`, tipos de datos, `if` | PD10 (vie 19) |
| 12 | 22 – 28 feb | C: `while`, `for`, `do-while` | PD11 (vie 26) |
| 13 | 1 – 7 mar | C: **funciones (programación modular)** y prototipos | PD12 (vie 5) · **PC4 (sáb 6)**: C, semanas 11–13 |
| 14 | 8 – 14 mar | C: **punteros y parámetros por referencia** | PD13 (vie 12) |
| 15 | 15 – 21 mar | Simulacros con exámenes pasados de la PUCP | Simulacro (sáb 20) |
| 16 | 22 – 28 mar | Repaso | **FINAL (sáb 27)**: PSeInt + C, 3 horas |

**29 – 31 de marzo:** revisión del final, nota del curso 🎓 y paso a la siguiente etapa: web, Linux y ciberseguridad.

---

## 🗂️ Organización del repositorio
```
semana-XX/dia-YY/leccion.md      ← teoría del día
semana-XX/dia-YY/ejercicios.py   ← tus soluciones
evaluaciones/PD-XX.md, PC-X.md   ← enunciados
evaluaciones/notas.md            ← registro de notas
```
