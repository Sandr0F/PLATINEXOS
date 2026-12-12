# Migração, backup e recuperação da Portable

[English](MIGRATION-BACKUP-AND-RECOVERY.md) | [Português (Brasil)](MIGRACAO-BACKUP-E-RECUPERACAO.md) | [Español (Latinoamérica)](MIGRACION-RESPALDO-Y-RECUPERACION.md)

Este guia descreve o formato de dados **v11** da versão **1.1.0**. A versão pública **1.0.0** aceita banco v9 ou anterior.

## Antes de atualizar

1. Feche o PLATINEXOS. Copie a pasta `%LOCALAPPDATA%\SteamAchievementTracker` para um local privado e seguro. Ela pode conter o banco `tracker-demo.db`, a pasta auxiliar `tracker-demo.db.sync-state`, backups, preferências, relatórios em `sync-diagnostics` e caches em `Cache`.
2. Preserve a pasta do aplicativo anterior. Extraia o novo pacote completo (`PLATINEXOS-1.1.0-win-x64-Portable.zip`) em outra pasta, sem misturar arquivos de versões diferentes.
3. Abra a nova versão no mesmo usuário Windows. Com um banco anterior, o aplicativo pede confirmação antes da migração. Se cancelar, a migração não começa.
4. Se confirmar, o aplicativo cria e verifica uma cópia local no formato anterior, na pasta do banco, antes de atualizá-lo para **v11**. Se a cópia falhar, a atualização do banco não prossegue. Guarde esse backup e sua cópia manual.

A migração mantém o caminho de dados e preserva os registros anteriores, incluindo conquistas, favoritos e objetivos. A chave salva mediante autorização fica separada, no **Gerenciador de Credenciais do Windows** (nunca na pasta de dados do aplicativo). Os arquivos do banco e seus backups locais não são criptografados pelo PLATINEXOS.

## Voltar à versão pública 1.0.0

1. **Feche todas as instâncias do aplicativo**, inclusive qualquer janela da versão antiga. Confirme que você possui uma cópia em **v9 ou anterior**, identificada pelo backup pré-migração ou por um registro confiável. Um backup feito a partir do v10 recupera o v10 e não serve para a `1.0.0`. Se a origem for incerta ou o backup compatível estiver ausente, preserve os arquivos e peça orientação antes de prosseguir.
2. Faça uma cópia privada dos dados atuais e preserve o backup compatível original. Mova o `tracker-demo.db` atual para uma área de guarda fora da pasta ativa. Guarde também a pasta `tracker-demo.db.sync-state`, se existir, junto com os arquivos auxiliares desse banco. Mantenha esse conjunto separado da cópia restaurada.
3. Coloque **uma cópia** do banco compatível em `%LOCALAPPDATA%\SteamAchievementTracker\tracker-demo.db`. Abra a `1.0.0` em sua própria pasta e confira a conta e os registros antes de sincronizar novamente.
4. Se a cópia não abrir, feche o aplicativo e preserve os dois estados para diagnóstico. Não tente converter um banco v11 pelo executável antigo.

Ao restaurar um backup **v11**, com todas as instâncias fechadas, preserve primeiro o conjunto ativo e restaure a pasta auxiliar correspondente à cópia, quando disponível. A restauração recupera o estado da cópia escolhida; alterações feitas após a criação do backup não aparecem nessa cópia.

[Voltar ao README (PT-BR)](README-pt-BR.md) · [Relatório de Segurança](RELATORIO-DE-SEGURANCA-pt-BR.md)
