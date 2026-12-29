# CodaBloco — build automático do APK pelo GitHub

Este pacote contém o projeto Android e um workflow que compila o APK na infraestrutura do GitHub Actions.

## Como gerar sem instalar Android Studio no celular
1. Entre em https://github.com e crie uma conta ou faça login.
2. Crie um repositório novo chamado `codabloco` (pode ser privado).
3. Envie todos os arquivos e pastas deste pacote para a raiz do repositório. É importante incluir a pasta oculta `.github/workflows`.
4. Abra a aba **Actions**, escolha **Build CodaBloco APK** e toque em **Run workflow** (ou aguarde o build iniciado pelo envio para `main`).
5. Quando terminar com sucesso, abra a execução e baixe o artefato **CodaBloco-debug-APK**.
6. Extraia o ZIP do artefato para obter `app-debug.apk`.

## Observações
- O APK é uma compilação de depuração (`debug`), adequada para instalar e testar, não uma versão assinada para publicação na Play Store.
- A compilação é feita na nuvem do GitHub; não exige Android SDK no telefone.
- O workflow instala Android SDK Platform 35 e usa Gradle 8.9 com Java 17.
- Este pacote não inclui credenciais pessoais nem envia dados do usuário.
