# Changelog da Portable

[English](README.md) | [Português (Brasil)](README-pt-BR.md) | [Español (Latinoamérica)](README-Espanol.md)

## 1.1.0

### Novas funcionalidades
- Cinco modos de sincronização coletiva da biblioteca (**Toda a biblioteca**, **Jogos selecionados**, **Pendentes e desatualizados**, **Somente favoritos** e **Jogos recentes**) e ação individual **Sincronizar este jogo** na ficha do título.
- Interrupção controlada e retomada manual (**Continuar**) de planos coletivos elegíveis dentro de até 7 dias contados do início registrado, na mesma conta e modo.
- Classificação automática de **Categorias especiais** (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**) com selos terracota nos cartões, contador na barra lateral e filtro por subcategoria.
- Persistência dos relatórios completos de diagnóstico em arquivos JSON locais por conta (`%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json`) e histórico da duração efetiva e cobertura no esquema SQLite **v11**.

### Melhorias
- Descoberta ampliada da biblioteca pela Steam Web API (`GetOwnedGames`), com fallback automático para preservar compatibilidade caso parâmetros estendidos sejam rejeitados.
- Modo **Jogos recentes** ampliado para considerar títulos executados nos últimos 45 dias quando o timestamp de última execução está disponível na API (reduzindo uma requisição no fluxo principal), mantendo a consulta de 14 dias como alternativa de fallback.
- Reaproveitamento de catálogos de conquistas válidos com conferência de conta, jogo e idioma, além de espaçamento adaptativo entre jogos, novas tentativas em falhas transitórias e espera respeitando sinalizações de limite da Steam.
- Seletor pesquisável de jogos aprimorado, moldura única compacta no painel de favoritos, refinamentos cromáticos no seletor de categorias especiais e ampliação da Ajuda integrada nos três idiomas (PT-BR, EN-US e ES-419).

### Correções
- Critério de **Reta Final** corrigido para exigir catálogo conhecido, ao menos 1 conquista desbloqueada e entre 1 e 10 conquistas restantes.
- Correção do seletor pesquisável de jogos (digitação contínua sem perda de foco, eliminação de sobreposição visual, remoção de tooltip redundante e prevenção de reabertura indevida da lista após seleção).
- Fechamento automático de menus suspensos ao mover ou redimensionar a janela principal.
- Relatório individual identificado de forma consistente, sem alterar o horário da última sincronização coletiva no rodapé de Minha Steam.
- Relatórios passaram a distinguir duração efetiva, cronômetro da interface, intervalo cronológico e cobertura temporal; correção de consistência temporal entre motor de sincronização e interface e prevenção de regressão na conclusão da classificação de categorias especiais.

### Segurança e privacidade
- A chave Steam Web API continua opcionalmente armazenada no **Gerenciador de Credenciais do Windows** mediante consentimento, e a sincronização na abertura exige autorização separada por conta.
- Relatórios completos são copiados localmente somente por solicitação do usuário e devem ser revisados antes de compartilhar, pois podem conter títulos de jogos e AppIDs.

### Compatibilidade
- Migração confirmada cria e verifica automaticamente uma cópia de segurança do banco anterior antes de atualizar para o esquema SQLite **v11**. O retorno à versão pública `1.0.0` exige fechar o aplicativo e restaurar um backup v9 ou anterior.
- Executável portátil sem assinatura digital, voltado oficialmente a **Windows 11 x64** (Windows 10 x64 testado apenas como compatibilidade experimental).

### Limitações conhecidas
- Os totais exibidos pelo aplicativo podem divergir dos contadores do perfil público da Steam em razão das diferenças de critérios e da disponibilidade de catálogos na Steam Web API.
- Alguns títulos sem catálogo disponível exigem verificação manual pelo usuário.

Agradecimento especial a **jhonyguest**, por testar bibliotecas extensas, compartilhar sua experiência e contribuir para a evolução da versão 1.1.0.

---

## 1.0.0

### Lançamento público inicial (Edição Portable)
- Acompanhamento offline e online de biblioteca e conquistas da Steam para **Windows 11 x64** com interface em português brasileiro, inglês americano e espanhol latino-americano.
- Organização de até 3 jogos favoritos por conta, objetivos pessoais, marcação de conquistas perdíveis e consulta rápida em **Reta Final**.
- Autenticação via chave pessoal da Steam Web API em consultas exclusivamente de leitura, com armazenamento opcional no Gerenciador de Credenciais do Windows e aceite explícito dos Termos de Uso e Política de Privacidade.
- Verificação manual de atualização disponível exclusiva da edição Portable e documentos jurídicos/licenças de terceiros incorporados ao pacote.

[Notas de lançamento (PT-BR)](Release/RELEASE-pt-BR.md) · [Release Notes (EN-US)](Release/RELEASE-en-US.md) · [Notas de lanzamiento (ES-419)](Release/RELEASE-es-419.md) · [Migração e recuperação](MIGRACAO-BACKUP-E-RECUPERACAO.md)
