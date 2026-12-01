# 🤖 Automação na Nuvem (GitHub Actions)

As atualizações rodam de forma autônoma via GitHub Actions:
* **Playlist (`update-iptv.yml`)**: Executada toda segunda-feira às 05:00 (horário de Brasília) para renovar tokens e publicar a `LLS_TV.m3u`.
* **EPG (`update-epg.yml`)**: Rodada diariamente às 00:00 para gerar o `guide.xml.gz` a partir de múltiplas fontes.
* **Permissões**: Requer a configuração de *Read and write permissions* em *Settings > Actions > General* no repositório `lls-ws.github.io`.
