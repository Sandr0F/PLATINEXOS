# Relatório de Segurança e Integridade — PLATINEXOS Portable 1.1.0

[English](RELATORIO-DE-SEGURANCA-en-US.md) | [Português (Brasil)](RELATORIO-DE-SEGURANCA-pt-BR.md) | [Español (Latinoamérica)](RELATORIO-DE-SEGURANCA-es-419.md)

Data de consolidação: 10 de dezembro de 2026.

> O relatório histórico da versão anterior permanece preservado em [RELATORIO-DE-SEGURANCA-v1.0.0.md](RELATORIO-DE-SEGURANCA-v1.0.0.md).

## 1. Arquivo ao qual os resultados se referem

- **Nome oficial:** `PLATINEXOS-1.1.0-win-x64-Portable.zip`
- **Tamanho:** `102.949.608` bytes
- **Conteúdo interno:** `574` arquivos em `114` diretórios
- **SHA-256:**

```text
6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B
```

## 2. Integridade SHA-256 e Assinatura Digital

- **Integridade SHA-256:** verifica que o arquivo baixado corresponde byte a byte ao pacote oficial gerado.
- **Assinatura digital:** o executável `Platinexos.exe` e suas bibliotecas **não possuem assinatura digital (`NotSigned`)**. Por isso, o Windows SmartScreen pode exibir um aviso na primeira execução. O SHA-256 não substitui assinatura digital do editor. Verifique sempre a procedência oficial e não desative o Microsoft Defender ou o antivírus.

## 3. Auditoria Funcional e Estrutural Interna

- **Suíte funcional automatizada:** `1.971 / 1.971` testes aprovados (`0` falhas, `0` ignorados).
- **Auditorias do pacote extraído:** índice de recursos PRI (`EXIT 0`), arte/ícone (`EXIT 0`) e `43` documentos públicos (`EXIT 0`), com `0` arquivos proibidos, credenciais ou símbolos de depuração.

## 4. Análises Antimalware Selecionadas (ZIP completo)

| Serviço | Arquivo analisado | Resultado | Data | Relatório oficial |
|---|---|---|---|---|
| **VirusTotal** | ZIP completo | `0/58` detecções | 09/12/2026 | [Ver no VirusTotal](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b) |
| **Kaspersky OpenTIP** | ZIP completo | `Clean` | 10/12/2026 | [Ver no Kaspersky OpenTIP](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload) |

As análises acima refletem exclusivamente os resultados reportados pelos respectivos serviços externos para o SHA-256 indicado na data da consulta e não constituem garantia absoluta de segurança. Capturas correspondentes: [01-virustotal-detection-0-of-58.png](Imagens-Release-1.1.0/02-Security-Reports/01-virustotal-detection-0-of-58.png) e [02-kaspersky-opentip-clean.png](Imagens-Release-1.1.0/02-Security-Reports/02-kaspersky-opentip-clean.png).
