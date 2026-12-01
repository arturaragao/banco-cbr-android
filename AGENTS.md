# Radio Android

## O que é
Invólucro Android Kotlin (WebView) do site https://arturaragao.github.io/radio/, applicationId `io.github.arturaragao.bancocbr`, minSdk 26, compileSdk/targetSdk 35. Sem Firebase, backend nativo ou serviço pago. Estado: versão local 1.10.0 (CI publica 1.10.N, versionCode = run_number) no GitHub Releases `latest`; o app se atualiza sozinho. Build/aparência/alarmes ainda pedem validação em aparelho.

## Estrutura (detalhe em docs/ARQUITETURA.md)
- `MainActivity` (WebView + ponte `window.BCBRNativo`), `QuickAddActivity`/`VoiceTaskActivity` (tarefa por texto/voz), `IdeaActivity` (widget/atalho Ideias).
- `PendingTasks`/`PendingStore` (fila de pendentes), `Summary`/`SummaryStore`, `RefreshCoordinator`, `Widgets`, `NotificationPlan`/`Notifications`, `TaskReminders`, `Updater`.
- Gradle Kotlin DSL: AGP 8.13.2, Kotlin 2.2.21, Gradle 8.13, JDK 17. Workflow `.github/workflows/apk.yml`.

## Comandos
- Build e testes só no CI (Actions): `./gradlew testDebugUnitTest assembleDebug|assembleRelease`; a máquina local tem Java 8, sem Gradle/SDK, wrapper sem JAR (o CI o gera).
- Release assinado se houver os dois secrets; senão debug. Tag `v1.10.N`.

## Regras vigentes
- Não comitar nem publicar sem pedido explícito do Artur. UTF-8 sem BOM; preferir apply_patch.
- Repo PÚBLICO: nada sensível (tokens, dados de paciente, nomes de PC/usuário do trabalho). Sem chaves no código; APK grátis pelo Releases.
- Navegação fora de arturaragao.github.io e api.github.com abre externamente. A ponte só serve ao conteúdo confiável do site.
- Este projeto não altera o site; o nome visível é "Radio" (nunca "Banco CBR"), sem mudar applicationId/pacote.
- Pedidos do Artur (widgets, atalhos, notificações, atualização automática, Ideias): docs/PEDIDOS.md.

## Armadilhas ativas
- Android pode atrasar alarmes inexact; forçar parada bloqueia eventos até abrir o app de novo.
- Fila de pendentes ilegível é copiada para a chave `corrompido`; JSON inválido da ponte preserva o último válido.
- Lembretes exatos exigem SCHEDULE_EXACT_ALARM (senão cai para inexact); não usar essa permissão nos avisos gerais.
- Bridge: formato do resumo e de tarefas() em docs/ARQUITETURA.md; mudar um lado exige mudar o outro (site em repo `radio`).

## Abrir sob demanda
- docs/ARQUITETURA.md: ao mexer em Activities, widgets, alarmes, ponte BCBRNativo ou formato JSON.
- docs/PEDIDOS.md: para saber o que o Artur pediu e por quê.
- docs/HISTORICO.md: estado detalhado e changelog por versão (1.1 a 1.10, renome Radio).
