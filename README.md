# Reuniólatra

Aplicativo de transcrição de áudio/vídeo com Whisper (versão web + Capacitor).

## Funcionalidades
- Gravação ao vivo com transcrição
- Upload de arquivos de áudio/vídeo
- Links do YouTube
- Resumo, ações e AI Chat
- Exportação TXT/SRT
- Sem login e totalmente liberado (Premium)

## Como gerar o APK

### Pré-requisitos
- Node.js
- Android Studio (com Android SDK)
- Java JDK 17+

### Passos

1. Instale as dependências:
   ```bash
   npm install
   ```

2. Inicialize o Capacitor (se ainda não estiver):
   ```bash
   npx cap init Reuniólatra com.reuniolatra.app --web-dir www
   npx cap add android
   ```

3. Sincronize:
   ```bash
   npx cap sync android
   ```

4. Abra no Android Studio:
   ```bash
   npx cap open android
   ```

5. No Android Studio:
   - Build → Generate Signed Bundle / APK
   - Escolha APK
   - Crie ou use uma keystore
   - Gere o APK de release

### Uso direto (sem APK)
Abra `www/index.html` no navegador.

## Observações
- A primeira transcrição baixa o modelo Whisper Base (~150 MB)
- Funciona melhor no Chrome/Edge
- Dados salvos localmente
