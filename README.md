# guitaRei

## Gerar o APK (sem instalar nada)
1. Crie um repositório no GitHub e envie estes arquivos.
2. Aba Actions > "Gerar APK" > aguarde ~5 min.
3. Baixe `guitarei-apk` em Artifacts, extraia e instale `app-debug.apk` no Android.

## Ou localmente (Node 20, Java 17, Android Studio)
npm install && npx cap add android
Adicione RECORD_AUDIO ao AndroidManifest.xml, depois:
npx cap sync android && cd android && ./gradlew assembleDebug
