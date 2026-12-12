# PLATINEXOS 1.1.0 — Windows 11 x64 Portable

[English](RELEASE-en-US.md) | [Português (Brasil)](RELEASE-pt-BR.md) | [Español (Latinoamérica)](RELEASE-es-419.md)

[README (PT-BR)](../README-pt-BR.md) · [Changelog](../CHANGELOG.md) · [Migração e recuperação](../MIGRACAO-BACKUP-E-RECUPERACAO.md) · [Relatório de Segurança 1.1.0](../RELATORIO-DE-SEGURANCA-v1.1.0.md)

O **PLATINEXOS** é um aplicativo gratuito e independente para **Windows 11 x64**, desenvolvido para jogadores que gostam de acompanhar suas conquistas, completar jogos e organizar seu progresso na Steam, com consulta offline dos dados salvos. Não é afiliado, patrocinado ou aprovado pela Valve Corporation. Steam é marca da Valve. O aplicativo não desbloqueia conquistas na Steam, não modifica jogos e não altera arquivos de salvamento.

> Para notas históricas do lançamento inicial, consulte a tag [`v1.0.0`](https://github.com/Sandr0F/PLATINEXOS/releases/tag/v1.0.0) nas Releases oficiais.

## Novidades da versão 1.1.0

- **Cinco modos de sincronização + sincronização individual:** **Toda a biblioteca**, **Jogos selecionados**, **Pendentes e desatualizados**, **Somente favoritos** e **Jogos recentes**, além de **Sincronizar este jogo** na ficha do título (preservando o registro da última sincronização coletiva).
- **Cancelamento seguro e retomada manual:** interrompa uma sincronização coletiva e utilize **Continuar** em até 7 dias contados do início registrado do plano, na mesma conta e modo.
- **Descoberta ampliada e sincronizações mais rápidas:** maior cobertura de títulos retornados pela Steam Web API, reaproveitamento de catálogos válidos por conta/jogo/idioma, espaçamento adaptativo e tratamento de limites da API.
- **Categorias especiais:** selos terracota (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**), contador dedicado na barra lateral e filtro por subcategoria.
- **Jogos recentes (45 dias):** considera títulos executados nos últimos 45 dias quando os dados de última execução estão disponíveis na API (decisão de produto do PLATINEXOS), com fallback para 14 dias.
- **Diagnósticos persistentes e Ajuda ampliada:** relatórios detalhados salvos em JSON local (`%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json`) para consulta após reabrir o aplicativo e Ajuda integrada atualizada nos três idiomas.

## Correções e refinamentos

- **Reta Final** refinada para considerar jogos com catálogo conhecido, ao menos 1 conquista desbloqueada e entre 1 e 10 conquistas restantes.
- Correção do seletor pesquisável de jogos (digitação contínua sem perda de foco, remoção de tooltip redundante e prevenção de reabertura indevida após seleção).
- Fechamento automático de menus suspensos ao mover ou redimensionar a janela.
- Compactação do painel lateral de favoritos mantendo títulos em até duas linhas.

## Instalação, atualização e migração de dados

1. Baixe `PLATINEXOS-1.1.0-win-x64-Portable.zip` e `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256` exclusivamente nas [Releases oficiais](https://github.com/Sandr0F/PLATINEXOS/releases).
2. No PowerShell, na pasta do download, confira o hash:
   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLATINEXOS-1.1.0-win-x64-Portable.zip'
   ```
   Hash SHA-256 esperado do pacote: `6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B` (`102.949.608` bytes).
3. Extraia **todo** o conteúdo do ZIP para uma pasta separada do seu usuário (ao atualizar a partir da `1.0.0`, preserve a pasta anterior).
4. Execute `Platinexos.exe` sem privilégios de administrador.
5. Seus dados permanecem em `%LOCALAPPDATA%\SteamAchievementTracker`. Ao confirmar a migração para o esquema SQLite **v11**, um backup do banco anterior é criado e verificado automaticamente. Para voltar à `1.0.0`, feche todas as instâncias do aplicativo e restaure um backup v9 ou anterior seguindo [Migração e recuperação](../MIGRACAO-BACKUP-E-RECUPERACAO.md).

## Requisitos, segurança e transparência

- **Plataforma oficial:** Windows 11 x64 (Windows 10 x64 testado apenas como compatibilidade experimental).
- **Assinatura digital:** o executável não possui assinatura digital (`NotSigned`); verifique o SHA-256 oficial sem desativar antivírus ou proteções do Windows.
- **Análises antimalware (ZIP completo):** VirusTotal `0/58` detecções em 09/12/2026 ([relatório](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b)) e Kaspersky OpenTIP `Clean` em 10/12/2026 ([relatório](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload)). Essas análises não constituem garantia absoluta de segurança.
- **Privacidade e Steam Web API:** o PLATINEXOS nunca solicita sua senha da Steam, realiza apenas consultas de leitura com sua chave pessoal (`https://steamcommunity.com/dev/apikey`) e armazena a chave apenas no **Gerenciador de Credenciais do Windows** quando você autoriza expressamente (nunca na pasta de dados do aplicativo). Os contadores podem divergir do perfil público da Steam conforme critérios e disponibilidade da API.

## Agradecimento

Um agradecimento especial ao **jhonyguest**, que dedicou parte do seu tempo para testar o PLATINEXOS em bibliotecas extensas, compartilhar suas experiências e contribuir diretamente para diversas melhorias da versão 1.1.0.
