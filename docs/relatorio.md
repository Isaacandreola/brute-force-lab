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

## Análise defensiva

- **Risco observado:** a preencher
- **Sinais que podem ajudar na detecção:** a preencher
- **Mitigações aplicáveis:** a preencher
- **Limitações do exercício:** a preencher

## Conclusão e próximos passos

A preencher com o que você aprendeu, o que conseguiu validar e o que faria diferente em uma avaliação autorizada.
