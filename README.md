# BLACKZONE MOBILE — projeto Android

Launcher Android horizontal para o servidor BlackZone RP, com identidade visual própria e interface inspirada nas referências fornecidas.

## O que esta versão inclui
- Tela de cadastro inicial antes de entrar no launcher (nickname, e-mail, senha e aceite dos termos).
- Perfil com nickname editável.
- Tela principal horizontal com servidor, notícias, data de lançamento e botão Jogar.
- Painel de ajustes inspirado na referência: FPS (opção visual), tamanho da letra, linhas, largura, posição, hora nas mensagens, cor, transparência e escala.
- Painel administrativo local para editar servidor, IP, porta, jogadores, data, notícias e senha.
- Preferências e perfil demonstrativo salvos localmente no aparelho.
- Workflow GitHub Actions para gerar APK.

## Limitações importantes
- O cadastro desta demonstração é local. Não existe criação/autenticação de conta real, sincronização entre aparelhos ou login Google até conectar um backend seguro/OAuth.
- O painel admin atual também é local e sua senha fica no armazenamento do aplicativo. Não distribua como painel seguro de produção. Para administrar remotamente todos os aparelhos, configure API com autenticação no servidor.
- As configurações de FPS/chat/HUD são armazenadas no launcher. Elas não alteram o jogo por si só; isso exige integração suportada pelo cliente SA-MP Mobile.
- O botão Jogar ainda não inicia o jogo: é necessário integrar um cliente SA-MP Mobile compatível e definir seu esquema de abertura.
- IP e porta são editáveis no painel, mas ainda precisam ser preenchidos com os dados reais.

## Gerar APK sem Android Studio
1. Crie um repositório no GitHub e envie o conteúdo desta pasta.
2. Abra a aba **Actions**.
3. Execute o workflow **Build BLACKZONE APK** (ou faça push na branch main).
4. Baixe o artefato `blackzone-debug-apk` quando o workflow terminar.

## Build local
Requer JDK 17 e Android SDK/Gradle compatíveis. Execute `gradle assembleDebug` na raiz do projeto.
