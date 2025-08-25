# Aim Trainer (Android, Jetpack Compose)

App legal de treino de mira com:
- Sobreposições de debug ("ESP" interno) **apenas dentro do app**
- Assistência de mira acessível (magnetismo)
- Controle de velocidade, tamanho, quantidade de alvos e tempo

## Como abrir e gerar APK (Android Studio)
1. Instale Android Studio (SDK 34).
2. `File > Open...` e selecione esta pasta.
3. Aguarde o Gradle Sync.
4. `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
   - O APK de debug ficará em `app/build/outputs/apk/debug/app-debug.apk`.

## Assinar release
`Build > Generate Signed Bundle / APK...` e siga o assistente para criar/usar um keystore.

## GitHub Actions (CI)
Incluí um workflow (`.github/workflows/android.yml`) que compila o APK em cada push.
Crie um repo, suba estes arquivos e veja o artefato na aba *Actions*.
