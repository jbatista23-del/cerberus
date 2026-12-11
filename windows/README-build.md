# Cerberus — build Windows

Esta pasta recebe o pacote-fonte do aplicativo Windows. O repositório original e seu index.html permanecem intactos.

## Gerar o instalador

1. Envie o arquivo `Cerberus-Windows-Build.zip` para esta pasta (`windows/`) no GitHub.
2. O envio inicia automaticamente a ação **Build Cerberus for Windows**.
3. Abra a aba **Actions**, selecione a execução concluída e baixe o artefato **CerberusSetup-Windows**.
4. Dentro do ZIP do artefato estará o instalador `CerberusSetup.exe`.

A compilação acontece em um runner Windows do GitHub. O computador de destino não precisa ter Python, VS Code ou ferramentas de desenvolvimento.

## Observações

- O Cerberus é uma ferramenta complementar de triagem heurística de arquivos. Não substitui o Microsoft Defender ou outro antivírus com proteção em tempo real.
- Heurísticas podem gerar falsos positivos; a quarentena exige confirmação do usuário.
- O executável gerado ainda não tem assinatura digital. O Windows SmartScreen pode exibir um aviso.
