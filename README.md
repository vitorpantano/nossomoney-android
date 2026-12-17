# 📱 Nosso Money · Android

App Android do **[Nosso Money](https://github.com/vitorpantano/nossomoney)**, a gestão financeira do Vitor & Thais.

O app é uma "janela" (WebView) que abre o site <https://vitorpantano.github.io/nossomoney/> em tela cheia. Por isso:

- **toda mudança no site chega ao app sozinha**, sem reinstalar;
- o login, os dados e a segurança são os mesmos do site (Firebase com e-mail/senha);
- só é preciso gerar um APK novo quando muda algo **do próprio app** (ícone, nome, comportamento da WebView).

- **Linguagem:** Java (sem bibliotecas externas)
- **Android:** mínimo 8.0 (API 26), alvo API 34
- **Build:** Gradle 8.10.2 + JDK 17 no GitHub Actions

---

## 📁 Estrutura de arquivos

```
nossomoney-android/
├── .github/workflows/
│   └── build-apk.yml          # Gera o APK no GitHub Actions
├── app/
│   ├── build.gradle           # Versão do app (versionCode/versionName), SDKs
│   └── src/main/
│       ├── AndroidManifest.xml               # Permissão de internet, só HTTPS, tela inicial
│       ├── java/com/vitorpantano/nossomoney/
│       │   └── MainActivity.java             # A WebView que abre o site
│       └── res/
│           ├── drawable/ic_launcher_foreground.xml   # Desenho do ícone
│           ├── mipmap-anydpi-v26/                    # Ícone adaptativo (normal e redondo)
│           └── values/                               # Nome do app, cores e tema
├── build.gradle / settings.gradle / gradle.properties
├── .gitignore
└── README.md
```

## ⚙️ Como o app funciona (`MainActivity.java`)

| Comportamento | Detalhe |
|---|---|
| **Abre o site** | `START_URL = https://vitorpantano.github.io/nossomoney/` |
| **JavaScript e armazenamento** | Ativados, para o Firebase e o login salvo funcionarem |
| **Sem cache** | Desde a versão 1.1, sempre baixa a versão mais nova do site. O login salvo e os dados do aparelho não são apagados. |
| **Links externos** | Endereços fora de `vitorpantano.github.io` abrem no navegador do celular |
| **Sem internet** | Mostra a tela "Sem conexão" com o botão **Tentar novamente** |
| **Botão voltar** | Volta dentro do site e, na primeira tela, fecha o app |
| **Girar a tela** | Não recarrega a página |

## 📦 Gerar e instalar o APK

1. Envie a mudança para a branch `main`. O workflow **Build APK** roda sozinho.
   Também dá para rodar manualmente: *Actions → Build APK → Run workflow*.
2. Ao terminar, abra a execução em **Actions** e baixe **NossoMoney-apk** em *Artifacts*. Vem um `.zip` com o `app-debug.apk` dentro.
3. No celular, abra o `.apk` e permita instalar de fontes desconhecidas, se for pedido.
4. Antes de gerar um APK novo, aumente `versionCode` (e `versionName`) em `app/build.gradle`.

> **"App não instalado" / "conflito de pacote"?** O APK é de *debug*, e cada execução do GitHub Actions o assina com uma chave diferente. Por isso o Android pode recusar a instalação por cima. Desinstale o app antigo e instale o novo: os dados ficam no Firebase, é só entrar de novo.

## 🗒️ Versões

| Versão | O que mudou |
|---|---|
| **1.1** (`versionCode 2`) | WebView sem cache: o app sempre carrega a versão atual do site (corrige o "Modo Local" depois da troca para login com e-mail/senha) |
| **1.0** (`versionCode 1`) | Primeira versão: WebView com o site, tela sem conexão e links externos no navegador |

## 💡 Dicas

- **App mostrando versão antiga ou "Modo Local"?** Feche e abra de novo. Em versões anteriores à 1.1: *Configurações → Apps → Nosso Money → Armazenamento → Limpar cache* (não use "Limpar dados").
- **Trocar o endereço do site:** altere `START_URL` e `HOST` em `MainActivity.java`.
- **Trocar nome ou ícone:** `res/values/strings.xml` (`app_name`) e `res/drawable/ic_launcher_foreground.xml`.
