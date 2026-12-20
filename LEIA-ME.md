# Gerar o APK (sem instalar nada no PC)

1. Cria conta em github.com (grátis) e um repositório **privado** novo (ex.: projeto-melhorar-app).
2. Carrega para lá TODO o conteúdo desta pasta (Add file → Upload files; inclui a pasta `.github`, `www`, `package.json`, `capacitor.config.json`).
   Dica: se a pasta `.github` não subir pelo browser, cria o ficheiro manualmente em "Add file → Create new file" com o nome `.github/workflows/android.yml` e cola o conteúdo.
3. Separador **Actions** → "Construir APK" → ao terminar (~5 min), abre a execução e descarrega **Projeto-melhorar-apk** (zip com `app-debug.apk`).
4. Passa o APK para o telemóvel, abre-o e autoriza "instalar de fontes desconhecidas".
5. Na app: Definições (ícone de ajustes) → Ligação ao Notion → endereço do Worker + chave → Guardar.

Para atualizar a app no futuro: substitui `www/index.html` no repositório; o APK é reconstruído sozinho.
Nota: não ponhas o token do Notion no repositório; só a chave APP_KEY é digitada na app.
