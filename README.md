```mermaid
graph TD
    A[INICIO] --> B{Declarar Variables: Distancia, Horas, Minutos, TiempoTotalMinutos, TiempoMedioPorKm};
    B --> C[Asignar Valores: Distancia=42.195, Horas=2, Minutos=25];
    C --> D[TiempoTotalMinutos = (Horas * 60) + Minutos];
    D --> E[TiempoMedioPorKm = TiempoTotalMinutos / Distancia];
    E --> F[ESCRIBIR TiempoMedioPorKm];
    F --> G[FIN];
```.
