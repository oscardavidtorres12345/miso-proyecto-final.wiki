# Cálculo de Velocidad del Equipo
Este documento define el modelo de cálculo de capacidad y velocidad semanal del equipo de desarrollo para efectos de planificación, forecasting y seguimiento del proyecto.

---

## 1. Supuestos del Equipo

|Concepto | Valor|
-- | --
Tamaño del equipo | 4 desarrolladores senior
Horas contractuales por persona / semana | 12 h
Horas destinadas a estudio / revisión | 2 h
Horas efectivas de delivery / persona / semana | 10 h

---

## 2. Capacidad del Equipo

### 2.1 Capacidad Semanal Bruta

4 personas × 10 h = 40 h / semana

### 2.2 Duración del Proyecto

7 semanas

### 2.3 Capacidad Total Bruta

40 h/semana × 7 semanas = 280 horas-hombre

---

## 3. Factor de Eficiencia

Concepto | Valor
-- | --
Factor de eficiencia aplicado | 80%

_Justificación: Reuniones, coordinación, bugs, contexto_

### 3.1 Capacidad Efectiva Total 

280 h × 0.80 = 224 horas efectivas

---

## 4. Conversión Horas ↔ Puntos de Historia

Concepto | Valor
-- | --
Conversión adoptada | 1 punto de historia = 2 horas

### 4.1 Puntos Totales Estimados

224 h ÷ 2 h/punto = 112 puntos de historia

---

## 5. Velocidad del Equipo

### 5.1 Velocidad Promedio Semanal

112 puntos ÷ 7 semanas = 16 puntos / semana

---

## 6. Distribución Semanal de Capacidad

Semana | Horas Delivery | Horas Efectivas (80%) | Puntos Planificados
-- | -- | -- | --
1 | 40 | 32 | 16
2 | 40 | 32 | 16
3 | 40 | 32 | 16
4 | 40 | 32 | 16
5 | 40 | 32 | 16
6 | 40 | 32 | 16
7 | 40 | 32 | 16
Total | 280 | 224 | 112

---
