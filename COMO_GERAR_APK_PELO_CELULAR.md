# Gerar o APK usando apenas o celular Android

O projeto inclui o workflow `.github/workflows/android.yml`, que compila o APK nos servidores do GitHub Actions.

## Passos
1. Crie/entre em uma conta gratuita em https://github.com/ pelo navegador do celular.
2. Crie um repositório novo, por exemplo `MegaSenaConferidor`.
3. Envie para o repositório os arquivos e pastas que estão dentro desta pasta do projeto, mantendo a estrutura. É importante que `.github/workflows/android.yml` esteja exatamente nesse caminho e que `settings.gradle.kts`, `build.gradle.kts` e a pasta `app` fiquem na raiz.
4. Depois do envio, abra a aba **Actions** do repositório. Se aparecer uma confirmação para habilitar Actions, aceite.
5. Selecione **Build Android APK** e toque em **Run workflow** (ou aguarde o build automático após o primeiro commit).
6. Quando o processo ficar verde/concluído, abra a execução e procure **Artifacts**.
7. Baixe `MegaSenaConferidor-APK`, extraia o ZIP e toque em `app-debug.apk` para instalar.

## Observações
- O APK gerado é de depuração (debug), adequado para instalar e testar no seu próprio aparelho.
- O Android pode pedir autorização para instalar apps dessa origem. Só autorize se estiver instalando o APK que você acabou de gerar no seu repositório.
- O GitHub Actions gratuito tem limites de uso; para um projeto pequeno, o tempo de compilação costuma caber nos minutos gratuitos, conforme a cota da conta.
- Não compartilhe senha nem token do GitHub com ninguém.
