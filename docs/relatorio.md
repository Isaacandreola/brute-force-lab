# Relatório do laboratório

> Preencha este documento com observações reais. Remova ou oculte credenciais, dados pessoais e detalhes que identifiquem sistemas fora do laboratório.

## Resumo

- **Data:** 2026-12-01
- **Objetivo do exercício:** inventariar serviços e documentar testes controlados de autenticação FTP e SMB em máquinas virtuais isoladas.
- **Escopo autorizado:** Kali (`192.168.77.10`) e Metasploitable 2 (`192.168.77.20`), conectadas à rede interna `lab_segurança`.

## Cenário e método

Descreva o serviço de laboratório escolhido, a conta fictícia de teste, as ferramentas ensinadas no bootcamp e os limites aplicados. Não coloque senhas no relatório.

## Observações e evidências

### Inventário inicial de serviços

Do Kali (`192.168.77.10`), consultei o Metasploitable 2 (`192.168.77.20`) com:

`nmap -sV -p 21,80,139,445 -oN nmap-inventario.txt 192.168.77.20`

O alvo estava acessível. O Nmap identificou:

| Porta | Estado | Serviço/versão identificada |
|---|---|---|
| 21/tcp | aberta | FTP — vsftpd 2.3.4 |
| 80/tcp | aberta | HTTP — Apache httpd 2.2.8 (Ubuntu), DAV/2 |
| 139/tcp | aberta | netbios-ssn — Samba smbd 3.X–4.X |
| 445/tcp | aberta | netbios-ssn — Samba smbd 3.X–4.X |

A identificação de versão é resultado da detecção do Nmap; registre-a como observação do laboratório, sem presumir que ela, sozinha, comprova explorabilidade.

### Teste controlado de autenticação FTP

O Medusa foi executado do Kali contra o FTP do Metasploitable 2 (`192.168.77.20`), usando exclusivamente a conta fictícia `ftp-lab` e uma lista pequena criada para o laboratório.

**Resultado:** o Medusa encontrou uma combinação válida. A senha de teste havia sido incluída intencionalmente na lista. A senha não é registrada neste relatório nem compartilhada como evidência.

**Limites:** teste realizado somente na VM vulnerável e isolada, com uma conta e uma tentativa por vez. O resultado demonstra a validação de candidatos fornecidos pela lista; não demonstra a descoberta de uma senha desconhecida.

**Recomendações defensivas:** usar senhas longas e exclusivas, limitar tentativas repetidas, monitorar falhas de autenticação e desativar FTP sem criptografia quando não for necessário.

### Enumeração SMB anônima

Do Kali, `smbclient -L //192.168.77.20 -N` listou os compartilhamentos `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$` sem autenticação. O grupo de trabalho informado foi `WORKGROUP`.

Em seguida, `enum4linux -U 192.168.77.20` retornou vários nomes de contas sem autenticação, incluindo contas de sistema. Por segurança, os nomes individuais não são reproduzidos neste relatório e nenhuma dessas contas foi usada no teste de autenticação.

**Observação:** a listagem confirma exposição de informações no laboratório; não comprova que todos os compartilhamentos permitem acesso a arquivos.

### Teste controlado de autenticação SMB

O Medusa foi executado do Kali contra o SMB do Metasploitable 2 (`192.168.77.20`), usando apenas as contas fictícias `ftp-lab` e `smb-lab2`.

Foram testadas duas senhas candidatas em cada conta, com uma tentativa por vez. O Medusa encontrou credenciais válidas para as duas contas. A senha não é registrada neste relatório.

**Limite do teste:** como foram usadas duas senhas candidatas, este resultado é de um teste com lista pequena contra duas contas, não de um teste de senha única por vários usuários. Nenhuma conta de sistema enumerada foi usada como alvo.

## Análise defensiva

- **Risco observado:** o serviço FTP está acessível no alvo de laboratório e aceitou a senha de teste presente na lista didática do Medusa. Isso mostra o risco de senhas fracas; não comprova que uma senha desconhecida seria descoberta.

- **Sinais para detecção:** várias falhas de autenticação em sequência, tentativas concentradas em uma conta e um login bem-sucedido após falhas. São sinais a monitorar; não foram medidos como parte deste exercício.

- **Mitigações aplicáveis:** desativar FTP sem criptografia e preferir SFTP/FTPS; usar senhas longas e exclusivas; limitar tentativas; monitorar os registros de autenticação.

- **Limitações do exercício:** uma rede isolada, um alvo vulnerável, uma conta fictícia e uma lista pequena que continha intencionalmente a senha usada. Os resultados não representam uma avaliação de sistemas reais.

## Conclusão e próximos passos
O laboratório confirmou a comunicação isolada entre as VMs, identificou serviços FTP, HTTP e SMB expostos e mostrou que a enumeração SMB anônima revelou nomes de contas e compartilhamentos. Os testes do Medusa usaram contas fictícias e listas pequenas preparadas para o exercício. As credenciais válidas estavam intencionalmente nas listas; portanto, os resultados demonstram validação de candidatos, não a descoberta de senhas desconhecidas.

Observações e evidências, aprendi a registrar o escopo, validar a conectividade, interpretar resultados do Nmap e documentar limites e recomendações. Em uma próxima etapa, posso testar medidas defensivas e comparar os resultados antes e depois.