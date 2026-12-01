# ⚙️ Configuração e Regras de Curadoria

A categorização e a ordem de exibição dos canais são controladas por arquivos de texto em `config/`:
* **Categorização (`groups-map.txt`)**: Associa regras em regex aos nomes dos canais com base na ordem das linhas.
* **Ordem dos Grupos (`groups-map-order.txt`)**: Define a sequência de exibição no player através da posição das linhas.
* **Herança (`favorites.sh`)**: Recupera automaticamente IDs de EPG a partir de `channels.xml` e logotipos de canais semelhantes.
