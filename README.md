## Autor
Kerwin Méndez  
Carnet: 202200969

# Simulador de Cola de Atención al Cliente

Proyecto #1 - Colas y Pilas  
Curso: Estructuras de Datos  
Universidad Da Vinci de Guatemala

## Descripción

Este proyecto simula la atención de clientes en una sucursal bancaria usando:

- Cola (FIFO) para clientes en espera.
- Pila (LIFO) para historial de clientes atendidos.

Las estructuras fueron implementadas desde cero usando nodos y referencias, sin utilizar colecciones de Java como:

- Stack
- Queue
- LinkedList

---

## Funcionalidades

El sistema permite:

1. Cargar clientes desde archivo txt.
2. Agregar clientes manualmente.
3. Atender siguiente cliente.
4. Ver cola de espera.
5. Ver historial de atenciones.
6. Consultar último cliente atendido.
7. Retirar último registro del historial.
8. Salir.

---

## Estructura del proyecto

```text
simulador-cola-java/
│
├── src/
│   ├── Cliente.java
│   ├── Nodo.java
│   ├── Cola.java
│   ├── Pila.java
│   └── Simulador.java
│
├── data/
│   └── clientes.txt
│
└── README.md
```

---

## Estructuras implementadas

### Cola

Operaciones:

- encolar()
- desencolar()
- mostrar()
- estaVacia()

Se maneja mediante:

- frente
- fin

---

### Pila

Operaciones:

- push()
- pop()
- peek()
- mostrar()
- estaVacia()

Se maneja mediante:

- tope

---

## Compilar

Desde la raíz del proyecto:

```bash
javac src/*.java
```

## Ejecutar

```bash
java -cp src Simulador
```

---

## Archivo de entrada

Ruta:

```text
data/clientes.txt
```

Formato:

```text
ID,Nombre,Servicio
001,María López,Ventas
002,Juan Pérez,Soporte
```

---

## Ejemplo de comportamiento

- Los clientes ingresan a la cola en orden de llegada.
- Se atiende al primero en entrar.
- Cada cliente atendido se guarda en la pila.
- El historial muestra el último atendido primero.

---

