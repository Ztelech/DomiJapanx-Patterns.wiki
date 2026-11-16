flowchart LR
    %% Definición de Actores
    Cliente((Cliente))
    Cajero((Cajero))
    Cocinero((Cocinero))
    Mesero((Mesero))

    %% Límite del Sistema (Casos de Uso)
    subgraph Sistema de Pedidos - Cafetería
        UC1([Tomar Pedido])
        UC2([Armar Combo])
        UC3([Personalizar Producto - Adiciones])
        UC4([Cambiar Estado de Pedido])
        UC5([Recibir Notificación de Pedido])
    end

    %% Relaciones de los Actores con los Casos de Uso
    Cajero --- UC1
    Cajero --- UC2
    
    %% Relación indirecta del cliente solicitando personalización al cajero
    Cliente -. "solicita" .-> UC3
    UC3 --- Cajero
    
    Cocinero --- UC4
    
    %% Relaciones de Notificación (Patrón Observer a nivel de negocio)
    Cocinero --- UC5
    Mesero --- UC5
    Cajero --- UC5

    %% Estilos para diferenciar actores y sistema
    classDef actorStyle fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef useCaseStyle fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    
    class Cliente,Cajero,Cocinero,Mesero actorStyle;
    class UC1,UC2,UC3,UC4,UC5 useCaseStyle;
