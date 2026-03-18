nodes	Нормализованные узлы master-graph
edges	Нормализованные переходы master-graph, включая 8 connector-edges
node_index	Связка master_node_id → исходный слой / исходный ID
layer_stats	Количество узлов и переходов по слоям
type_stats	Количество узлов по типам
validation	Краткая проверка целостности master-graph
Правило 1	Единственная стартовая точка — MG00
Правило 2	Исходные start-узлы модулей нормализованы в service
Правило 3	SAF_SF99 нормализован в service, потому что из него идет маршрутизация в downstream-модули
Правило 4	Connector-edges помечены source_ref = master / editorial connector ...
<img width="855" height="201" alt="image" src="https://github.com/user-attachments/assets/719e4fb9-0a6e-48af-ad2b-1da184d3ed68" />
