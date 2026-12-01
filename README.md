# Brute Force Lab: ataque, detecção e defesa

> Projeto educacional do bootcamp DIO + Santander sobre cibersegurança.
> **Escopo:** laboratório local e isolado, com autorização. Não use estes procedimentos contra sistemas de terceiros.

## Objetivo

Documentar, em um ambiente controlado, como tentativas repetidas de autenticação podem ser observadas e como reduzir esse risco. O projeto vai registrar a configuração, a metodologia, as evidências e as recomendações defensivas.

## Status

✅ Testes FTP e SMB executados em laboratório isolado; documentação em revisão antes da publicação.

## Escopo do laboratório

- Kali Linux como máquina de análise.
- Metasploitable 2 e/ou DVWA como alvos intencionalmente vulneráveis.
- Rede VirtualBox **host-only/interna**, sem exposição dos alvos à internet ou a redes de terceiros.
- Testes limitados aos serviços e contas fictícias criados para este laboratório.

> Antes de qualquer teste, confirme os endereços IP das VMs e que ambas estão na rede isolada. Não inclua senhas reais, dados pessoais, tokens ou arquivos de terceiros neste repositório.

## Plano de trabalho

1. Registrar a arquitetura e confirmar o isolamento da rede.
2. Validar conectividade e serviços disponíveis no laboratório.
3. Executar os cenários didáticos vistos no bootcamp, com limites e contas de teste.
4. Guardar evidências sem credenciais e anotar resultados observados.
5. Explicar medidas de prevenção e o que mudou após aplicá-las, quando possível.
6. Revisar a documentação e publicar o repositório no GitHub.

## Estrutura

- [`docs/laboratorio.md`](docs/laboratorio.md): inventário e configuração do ambiente.
- [`docs/relatorio.md`](docs/relatorio.md): caderno de execução e resultados.
- [`evidencias/`](evidencias/): capturas sanitizadas e outros registros relevantes.

## Resultados observados

- Nmap identificou FTP, HTTP e SMB acessíveis no Metasploitable 2.
- Uma sessão SMB anônima listou compartilhamentos e revelou nomes de contas.
- Testes controlados do Medusa validaram candidatos de uma lista pequena nas contas fictícias do laboratório.
- Os resultados e as limitações estão detalhados em [`docs/relatorio.md`](docs/relatorio.md).

As listas de senhas usadas no Kali ficaram fora do repositório. Nenhuma credencial é publicada.
## Créditos

Projeto autoral de estudo realizado como parte do bootcamp DIO + Santander. Consulte a documentação oficial das ferramentas antes de usá-las.
