# 📱 Resumo da Funcionalidade dos Canais & Aplicativos

### 🖥️ MPV Linux
* **Status:** Todos os canais funcionando.
* **Observação:** *Dark Matter* apresenta artefatos (quadrados verdes).
* **Critérios de Curadoria / Remoção Aplicados:**
  * *Áudio estrangeiro (Espanhol/Inglês):* Studio Universal, SciFi World, American Classics, Filmzie, Movie Mania.
  * *Gênero removido (Faroeste):* Grjingo, Pluto Bang Bang.
  * *Qualidade de imagem/áudio:* Channel Network, Classic Flix, Classique, Classique Séries, Séries Classic.

---

### 📺 Roku Express 3930BR
* **App Customizado (`SimpleIPTV-LLS.zip`):** Interface leve com abertura direta, zapping instantâneo (setas Cima/Baixo), menu lateral de 10 canais (destaque azul escuro) e banner EPG amarelo.
* **Validação Técnica (`run.sh` + `check.sh`):** O pipeline verifica status HTTP e compatibilidade de codecs (**H.264 + AAC**), pois o modelo 3930BR não decodifica H.265 (HEVC), MPEG-2 ou áudio AC3/Dolby por hardware.
* **Canais com restrição de codec no Roku:** A&E, AMC, Telecine Action, Studio Universal.
* **Migração de Fonte (LG ➔ Movieark):** Adrenalina Pura, Adrenalina Pura Halloween, Filmelier, Filmelier Esperança, Filmelier Paixão, Filmelier Vida Real e Moviesphere *(som baixo)*.

---

### 📺 Samsung Tizen (`UN65BU8000GXZD` UHD) — *Em Teste*
Aplicativos compatíveis para reprodução da playlist `LLS_TV.m3u`:
* **M3U IPTV** *(Samsung Apps)*
* **SS IPTV** *(Samsung Apps)*
* **OttPlayer** *(Samsung Apps — requer conta em [ottplayer.tv](https://ottplayer.tv))*
* **Chouette TV** *(Instalação via [Apps2Samsung](https://github.com))*
