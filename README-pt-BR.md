# PLATINEXOS Portable 1.1.0

[English](README.md) | [Português (Brasil)](README-pt-BR.md) | [Español (Latinoamérica)](README-Espanol.md)

[Notas de lançamento](Release/RELEASE-pt-BR.md) · [Changelog](CHANGELOG.md) · [Segurança](RELATORIO-DE-SEGURANCA-pt-BR.md) · [Chave Steam Web API](Guia-Steam-Web-API-Key/GUIA-pt-BR.md) · [Migração e recuperação](MIGRACAO-BACKUP-E-RECUPERACAO.md) · [Capturas reais do aplicativo](IMAGENS-pt-BR.md)

O PLATINEXOS é um aplicativo gratuito e independente, desenvolvido para jogadores que gostam de acompanhar suas conquistas, completar jogos e organizar seu progresso na Steam.

Com ele, você pode acompanhar toda a sua biblioteca em um único lugar, identificar jogos próximos de alcançar 100%, organizar favoritos, estabelecer objetivos pessoais e consultar suas conquistas mesmo sem conexão com a internet.

Disponível para **Windows 11 x64**, com interface em **português brasileiro**, **inglês americano** e **espanhol latino-americano** *(a interface possui suporte trilíngue, mas determinados conteúdos editoriais dos guias podem permanecer no idioma original)*.

![Minha Steam — PLATINEXOS 1.1.0](Imagens-Release-1.1.0/01-App-Showcase/01-my-steam-en.png)
![Visão geral — PLATINEXOS 1.1.0](Imagens-Release-1.1.0/01-App-Showcase/02-overview-en.png)

*Veja todas as 14 capturas reais do aplicativo e os relatórios de segurança em [Capturas reais do aplicativo](IMAGENS-pt-BR.md).*

O aplicativo não desbloqueia conquistas na Steam, não modifica jogos e não altera arquivos de salvamento. Não possui afiliação, patrocínio ou aprovação da Valve Corporation. Steam é marca da Valve Corporation.

O PLATINEXOS é disponibilizado sob uma licença gratuita de uso pessoal e não comercial, com código-fonte próprio fechado, conforme os [Termos de Uso](TERMOS-DE-USO.md). Os componentes de terceiros mantêm suas próprias licenças.

## Principais funcionalidades

- **Acompanhamento completo da biblioteca:** visualize seus jogos, conquistas desbloqueadas, conquistas pendentes, percentual de conclusão e progresso geral da conta.
- **Identificação de jogos na Reta Final:** destaque rápido para jogos que já possuem catálogo conhecido, ao menos 1 conquista desbloqueada e entre 1 e 10 conquistas restantes para alcançar 100%.
- **Favoritos por conta:** fixe seus jogos favoritos na barra lateral para acompanhar o progresso individual e o resumo coletivo em destaque.
- **Objetivos pessoais e conquistas perdíveis:** registre metas próprias de progresso e marque conquistas perdíveis sem alterar os dados oficiais da Steam.
- **Múltiplas contas e consulta offline:** alterne entre contas Steam cadastradas e navegue pelas informações já sincronizadas sem precisar de conexão ativa.
- **Ajuda integrada trilíngue:** manual *Como usar* e *Perguntas frequentes* disponíveis diretamente no aplicativo nos três idiomas.

## Novidades da versão 1.1.0

- **Cinco modos de sincronização coletiva + sincronização individual:** escolha entre **Toda a biblioteca**, **Jogos selecionados**, **Pendentes e desatualizados**, **Somente favoritos** e **Jogos recentes**, ou atualize apenas um título com **Sincronizar este jogo** (preservando o registro da última sincronização coletiva).
- **Cancelamento seguro e retomada manual:** interrompa uma sincronização coletiva em andamento preservando os resultados já obtidos; planos coletivos elegíveis podem ser retomados com **Continuar** em até 7 dias contados do início registrado do plano, na mesma conta e modo.
- **Sincronizações posteriores mais rápidas:** reaproveitamento inteligente dos catálogos de conquistas já validados por conta, jogo e idioma, reduzindo consultas repetidas à Steam e respeitando os limites de requisição do serviço.
- **Descoberta ampliada para bibliotecas extensas:** maior cobertura dos títulos elegíveis retornados pela Steam Web API, permitindo acompanhar bibliotecas grandes com mais fidelidade.
- **Categorias especiais:** identificação automática de títulos com selos terracota (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**), contador dedicado na barra lateral e filtro por subcategoria.
- **Jogos recentes ampliado (45 dias):** considera títulos executados nos últimos 45 dias quando os dados de última execução estão disponíveis na API (decisão de produto do PLATINEXOS), utilizando o critério de 14 dias da API como alternativa quando necessário.
- **Diagnósticos persistentes:** os relatórios detalhados de sincronização continuam disponíveis mesmo após fechar e reabrir o aplicativo.
- **Melhorias visuais e de usabilidade:** seletor pesquisável de jogos corrigido, fechamento automático de menus suspensos ao mover ou redimensionar a janela, compactação da barra lateral e ampliação da Ajuda integrada.

## Download oficial e requisitos

Baixe exclusivamente pelas [Releases oficiais do PLATINEXOS](https://github.com/Sandr0F/PLATINEXOS/releases) *(os links diretos da versão 1.1.0 serão ativados após a publicação)*:

- Pacote portátil: `PLATINEXOS-1.1.0-win-x64-Portable.zip`
- Arquivo de verificação de integridade: `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256`

### Requisitos de sistema
- **Sistema operacional oficialmente suportado:** **Windows 11 x64** (o projeto declara Windows 11 64-bit como plataforma mínima compatível).
- **Windows 10 x64:** foi testado de forma complementar apenas como **compatibilidade experimental**; não possui suporte oficial.
- **Dependências:** o pacote Portable é *self-contained* (inclui .NET e Windows App SDK), dispensando instalação prévia de runtimes adicionais ou do cliente Steam para abrir o aplicativo. A detecção opcional de jogos instalados localmente utiliza os arquivos do cliente Steam quando presente. Não foram definidos requisitos mínimos de CPU, memória ou espaço livre sem medição.

## Instalação e atualização

1. Consulte os [Termos de Uso](TERMOS-DE-USO.md), a [Política de Privacidade](POLITICA-DE-PRIVACIDADE.md) e as [licenças de terceiros](LICENCAS-DE-TERCEIROS.md).
2. Baixe `PLATINEXOS-1.1.0-win-x64-Portable.zip` e `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256` na mesma Release oficial.
3. Confira a integridade do arquivo ZIP via SHA-256 (veja a seção [Verificação SHA-256 e Análises de Segurança](#verificação-sha-256-e-análises-de-segurança)).
4. Extraia **todo** o conteúdo do ZIP para uma pasta do seu usuário (ao atualizar a partir da `1.0.0`, preserve a pasta anterior e extraia a `1.1.0` em uma pasta separada). Não execute de dentro do ZIP, não copie apenas o `.exe` e não execute com privilégios de administrador.
5. Abra `Platinexos.exe`. As atualizações desta edição Portable são baixadas manualmente.

## Migração e recuperação de dados

Todos os dados locais ficam armazenados no seu perfil do Windows em `%LOCALAPPDATA%\SteamAchievementTracker`:

- **Banco de dados principal (`tracker-demo.db`):** guarda biblioteca, conquistas, favoritos, objetivos pessoais, planos de sincronização e histórico de duração efetiva e cobertura no esquema SQLite **v11**.
- **Relatórios de sincronização (JSON):** armazenados em `%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json` para consulta após reabrir o aplicativo.
- **Caches locais:** armazenados em `%LOCALAPPDATA%\SteamAchievementTracker\Cache` (capas, ícones de conquistas, avatar e classificações de categorias especiais).

As credenciais da Steam Web API salvas mediante autorização ficam armazenadas separadamente no **Gerenciador de Credenciais do Windows**, nunca na pasta de dados do aplicativo ou no banco SQLite.

Ao abrir a versão 1.1.0 sobre um banco anterior, o aplicativo exibe um aviso e, após confirmação, cria e verifica automaticamente uma cópia de segurança antes de migrar para o esquema **v11**. Se a verificação do backup falhar, a migração é cancelada. Bancos migrados para v11 não são compatíveis com a versão `1.0.0`; para retornar à `1.0.0`, feche todas as instâncias do aplicativo e restaure um backup compatível (v9 ou anterior) seguindo [Migração e recuperação](MIGRACAO-BACKUP-E-RECUPERACAO.md).

## Segurança e privacidade

O PLATINEXOS foi projetado para respeitar a sua conta e os seus dados locais:

- **Por que a chave Steam Web API é solicitada:** a chave pessoal permite consultar sua biblioteca e suas conquistas diretamente na API oficial da Valve, que exige autenticação por chave para esse tipo de leitura.
- **Consultas exclusivamente de leitura:** o aplicativo apenas lê informações públicas e dados autorizados da sua conta.
- **Sem senha da Steam:** o PLATINEXOS **nunca solicita sua senha** nem códigos do Steam Guard e não realiza login na sua conta Steam.
- **Sem alterações nas conquistas:** não existem funcionalidades para desbloquear, bloquear ou modificar conquistas na Steam.
- **Uso em sessão ou armazenamento opcional:** você pode informar a chave apenas para a sessão atual ou optar expressamente por salvá-la no **Gerenciador de Credenciais do Windows** após autenticação bem-sucedida.
- **Sincronização na abertura:** exige autorização separada e explícita para cada conta cadastrada.
- **Independência:** o PLATINEXOS é um aplicativo independente, sem afiliação, patrocínio ou aprovação da Valve Corporation.

Para obter sua chave pessoal diretamente com a Valve, acesse: <https://steamcommunity.com/dev/apikey>

Consulte também: [Política de Privacidade (PT-BR)](POLITICA-DE-PRIVACIDADE.md) · [Privacy Policy (EN-US)](POLITICA-DE-PRIVACIDADE-English.md) · [Política de Privacidad (ES-419)](POLITICA-DE-PRIVACIDADE-Espanol.md) · [Relatório de Segurança (1.1.0)](RELATORIO-DE-SEGURANCA-v1.1.0.md)

## Explicação sobre a Steam Web API

Os números exibidos pelo PLATINEXOS refletem os dados retornados pela Steam Web API oficial para os catálogos disponíveis da sua conta. Por diferenças de critérios e disponibilidade da própria API, os contadores podem divergir daqueles exibidos no perfil público da Steam:

- **Jogos 100% concluídos:** consideram a conclusão integral do catálogo atual de conquistas; se uma DLC ou atualização adicionar novas conquistas, o percentual é recalculado conforme o catálogo vigente (o reconhecimento histórico da Steam pode utilizar critérios diferentes).
- **Jogos recentes (45 dias / fallback 14 dias):** utiliza os últimos 45 dias a partir da última execução informada pela API como decisão de produto do PLATINEXOS (não é uma regra oficial da Valve), recorrendo ao critério de 14 dias da API quando essa informação não estiver disponível.
- **Catálogos indisponíveis:** alguns títulos não possuem catálogo retornado pela API e podem exigir verificação manual na própria interface.

## Verificação SHA-256 e Análises de Segurança

No PowerShell, na pasta onde você baixou o pacote:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLATINEXOS-1.1.0-win-x64-Portable.zip'
```

Compare o resultado exibido com `6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B` e com o conteúdo do arquivo `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256`.

- **VirusTotal (ZIP completo, 09/12/2026):** `0/58` detecções ([relatório oficial](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b)).
- **Kaspersky OpenTIP (ZIP completo, 10/12/2026):** `Clean` ([relatório oficial](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload)).

> [!NOTE]
> O executável desta edição Portable **não possui assinatura digital (`NotSigned`)**. Por isso, o Windows pode exibir um aviso de segurança na primeira execução. O SHA-256 confirma a integridade do arquivo e as análises antimalware refletem apenas os resultados reportados pelos respectivos serviços na data da consulta — nenhum deles substitui assinatura digital do editor nem constitui garantia absoluta de segurança. Verifique sempre a procedência oficial e **não desative** o Microsoft Defender, antivírus ou proteções do sistema.

## Limitações conhecidas

- Os totais exibidos pelo PLATINEXOS podem divergir dos contadores do perfil público da Steam devido a diferenças de critérios entre a Steam Web API e o site/cliente Steam e à disponibilidade de cada catálogo.
- O critério de **Jogos recentes** (45 dias) é uma regra própria do PLATINEXOS quando os dados de última execução estão disponíveis, com fallback para 14 dias.
- Alguns jogos sem catálogo disponível na API exigem verificação manual do usuário para indicar presença ou ausência de conquistas.
- Executável sem assinatura digital.
- Apenas **Windows 11 x64** é oficialmente suportado; o Windows 10 x64 foi testado apenas como compatibilidade experimental.

## Documentação e suporte

- Guias e notas: [Notas de lançamento (PT-BR)](Release/RELEASE-pt-BR.md) · [Changelog](CHANGELOG.md) · [Guia da chave Steam Web API](Guia-Steam-Web-API-Key/GUIA-pt-BR.md) · [Migração e recuperação](MIGRACAO-BACKUP-E-RECUPERACAO.md) · [Capturas de tela](IMAGENS-pt-BR.md)
- Documentação legal e segurança: [Termos de Uso](TERMOS-DE-USO.md) · [Política de Privacidade](POLITICA-DE-PRIVACIDADE.md) · [Avisos de Direitos Autorais](AVISOS-DE-DIREITOS-AUTORAIS.md) · [Licenças de Terceiros](LICENCAS-DE-TERCEIROS.md) · [Documentos e Licenças](DOCUMENTOS-E-LICENCAS-pt-BR.md) · [Segurança e Confiabilidade](Seguranca/SECAO-SEGURANCA-E-CONFIABILIDADE.md)
- Problemas e sugestões: [GitHub Issues](https://github.com/Sandr0F/PLATINEXOS/issues) *(revise relatórios completos antes de compartilhar para não expor títulos, AppIDs ou informações que não deseje tornar públicas)*.

## Agradecimentos

Um agradecimento especial ao **jhonyguest**, que dedicou parte do seu tempo para testar o PLATINEXOS, compartilhar suas experiências e identificar situações que não haviam sido encontradas durante os testes iniciais.

Sua colaboração foi fundamental para aprimorar a sincronização de bibliotecas extensas e contribuiu diretamente para diversas melhorias da versão 1.1.0.
