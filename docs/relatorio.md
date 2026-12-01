# Relatório do laboratório

> Preencha este documento com observações reais. Remova ou oculte credenciais, dados pessoais e detalhes que identifiquem sistemas fora do laboratório.

## Resumo

- **Data:** a preencher
- **Objetivo do exercício:** a preencher
- **Escopo autorizado:** VMs locais isoladas descritas em `laboratorio.md`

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

## Análise defensiva
- **Risco observado:** o serviço FTP está acessível no alvo de laboratório e aceitou a senha de teste presente na lista didática do Medusa. Isso mostra o risco de senhas fracas; não comprova que uma senha desconhecida seria descoberta.
- **Sinais para detecção:** várias falhas de autenticação em sequência, tentativas concentradas em uma conta e um login bem-sucedido após falhas. São sinais a monitorar; não foram medidos como parte deste exercício.
- **Mitigações aplicáveis:** desativar FTP sem criptografia e preferir SFTP/FTPS; usar senhas longas e exclusivas; limitar tentativas; monitorar os registros de autenticação.
- **Limitações do exercício:** uma rede isolada, um alvo vulnerável, uma conta fictícia e uma lista pequena que continha intencionalmente a senha usada. Os resultados não representam uma avaliação de sistemas reais.

## Conclusão e próximos passos

### Teste controlado de autenticação SMB

O Medusa foi executado do Kali contra o SMB do Metasploitable 2 (`192.168.77.20`), usando apenas as contas fictícias `ftp-lab` e `smb-lab2`.

Foram testadas duas senhas candidatas em cada conta, com uma tentativa por vez. O Medusa encontrou credenciais válidas para as duas contas. A senha não é registrada neste relatório.

**Limite do teste:** como foram usadas duas senhas candidatas, este resultado é de um teste com lista pequena contra duas contas, não de um teste de senha única por vários usuários. Nenhuma conta de sistema enumerada foi usada como alvo.