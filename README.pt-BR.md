<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Português</strong>
</p>

# AutoPowerMode

Versão atual: v1.3.3

AutoPowerMode é uma aplicação da bandeja do sistema exclusiva do Windows que alterna os planos de energia do Windows automaticamente, de acordo com se o usuário atual está usando ativamente o computador.

As Releases do GitHub fornecem um pequeno pacote dependente de framework Windows x64. O Windows deve ter o .NET 8 Desktop Runtime instalado. Como o aplicativo não é assinado com código, o Windows pode exibir um aviso de "Editor desconhecido"; continue somente quando você baixou o pacote deste repositório.

A aplicação começa diretamente na bandeja do sistema. Após o limite de inatividade configurado, ela muda para o plano de energia inativo, e volta ao plano de energia ativo quando a entrada de teclado ou mouse é reiniciada.

## Idioma

- Na primeira execução, o aplicativo usa chinês simplificado se o Windows estiver configurado para qualquer variante do chinês (`zh-*`).
- Para os demais idiomas do Windows, o aplicativo usa inglês.
- Abra **Configurações → Idioma** para escolher **Seguir idioma do sistema**, **Inglês** ou **Chinês simplificado** a qualquer momento.
- A preferência selecionada é armazenada localmente no arquivo de configuração do usuário atual.

## Recursos

- Funciona na bandeja do sistema sem abrir uma janela principal no início do sistema.
- Usa o `GetLastInputInfo` do Windows para detectar o tempo de inatividade do teclado e do mouse.
- Usa um limite de inatividade de 1.200 segundos por padrão. As verificações de atividade e de plano de inatividade podem ser configuradas separadamente de 1 a 60 segundos, com valor padrão de 30 segundos quando ativo ou ainda não classificado, e de 1 segundo após entrar no plano de inatividade, para que a entrada retornada possa restaurar o plano ativo rapidamente.
- Oferece duas proteções de inatividade independentes e opcionais, ambas desativadas por padrão: ignorar a regra de inatividade quando outro programa declara `ES_SYSTEM_REQUIRED`, `ES_DISPLAY_REQUIRED` ou `ES_AWAYMODE_REQUIRED`, e ignorá-la quando a janela em primeiro plano estiver em tela cheia.
- Chama `powercfg /setactive` somente quando o estado alvo muda, depois verifica o GUID do plano ativo antes de relatar sucesso.
- Fornece notificações concisas para sincronização de inicialização, mudanças bem-sucedidas, mudanças falhas e alterações externas no plano de energia.
- Exige duas verificações consecutivas de inatividade antes de mudar para o plano inativo, enquanto a atividade do usuário retoma imediatamente o plano ativo.
- Suporta pausa/reiniciar, mudança manual de plano, proteção de sobreposição externa, diagnósticos, registro de inicialização e ativação de instância única.
- Utiliza o layout Per-Monitor V2 DPI de 100% a 250%, incluindo relayout dinâmico entre monitores, dimensionamento inicial consciente do conteúdo, um layout de janela estreita empilhada com rolagem apenas vertical, e uma barra de ação inferior sempre visível.
- Armazena configurações e logs rotativos localmente no diretório AppData do usuário atual.

## Privacidade

AutoPowerMode não contém telemetria, análise, SDK de publicidade, cliente de API remota, beacon de atualização ou código de upload em segundo plano. Ele não envia configurações, detalhes de plano de energia, diagnósticos, logs, nomes de usuário, caminhos de arquivo ou informações do dispositivo para este projeto ou qualquer terceiro.

Todo o processamento normal é local: detecção de inatividade do Windows, leituras do estado de execução do sistema, comparações de janelas em primeiro plano e vinculadas a monitores, `powercfg`, registro de inicialização do usuário atual, configuração, diagnósticos e logs. A única funcionalidade que pode abrir um destino de rede é o botão **página do projeto GitHub** iniciado pelo usuário, que pede ao Windows para abrir esse repositório público no navegador padrão. A cópia de diagnósticos também é iniciada pelo usuário e escreve apenas no porta-voz local.

Os logs são limitados pela rotação e sanitizam a rota de aplicativo AppData e o diretório executável. As compilações de lançamento desativam os símbolos de depuração, e as compilações do GitHub Actions geram arquivos de lançamento a partir da fonte, sem artefatos de compilação locais.

## Estrutura do projeto

```text
AutoPowerMode.sln               Visual Studio / dotnet solution
src/AutoPowerMode/              Application source
  Configuration/               Configuration model and persistence
  Localization/                System-language detection and UI strings
  Models/                       State and data models
  Policies/                     Switching and notification policies
  Services/                     Windows and local-system services
  UI/                           Tray, settings, and diagnostics UI
tests/AutoPowerMode.Tests/      Logic tests
tests/AutoPowerMode.WindowsUi.Tests/ Windows-only Settings UI smoke test
docs/reviews/                   Historical release reviews
archive/                        Git-ignored local build history
```

## Construir e testar

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# Windows only:
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

Os testes de lógica cobrem migração de configuração, monitoramento de dupla taxa configurável independentemente, proteções de inatividade, seleção e persistência de idioma, análise de planos de energia, políticas de comutação, notificações, layout de DPI, rotação de logs e sanitização de caminhos, registro de inicialização e proteção contra sobreposição externa. O teste de fumaça exclusivo para Windows abre o formulário de Configurações localizado e testa tanto layouts amplos quanto compactos.

## Licença e contribuição

AutoPowerMode é um software de código aberto lançado sob a [Licença MIT](LICENSE).
Contribuições, relatórios de bugs e pull requests focados são bem-vindos. Veja
[CONTRIBUTING.md](CONTRIBUTING.md) para o fluxo de trabalho de desenvolvimento e validação.
Para vulnerabilidades de segurança, siga [SECURITY.md](SECURITY.md) em vez de
abrir uma issue pública.
