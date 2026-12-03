# 🔐 Laboratório de Força Bruta com Medusa e Kali Linux

Projeto desenvolvido como desafio prático da **Digital Innovation One (DIO)**, com o objetivo de simular ataques de força bruta em ambiente controlado, utilizando o **Kali Linux** e a ferramenta **Medusa** contra uma máquina intencionalmente vulnerável (**Metasploitable 2**).

> ⚠️ **Aviso legal:** todos os testes foram realizados em máquinas virtuais próprias, em uma rede isolada (host-only). As técnicas aqui documentadas são apenas para fins educacionais. Nunca utilize essas ferramentas contra sistemas sem autorização explícita.

---

## 📋 Sobre o projeto

Este laboratório tem como objetivo demonstrar, na prática, como ataques de força bruta funcionam contra diferentes serviços de rede (FTP, aplicação web e SMB), além de reforçar a importância de medidas de mitigação para proteger sistemas contra esse tipo de ameaça.

O projeto inclui:

- Configuração de um ambiente isolado com VirtualBox;
- Reconhecimento de serviços com Nmap;
- Execução de ataques de força bruta com Medusa;
- Validação manual dos acessos obtidos;
- Documentação de cada etapa com evidências (prints e logs), incluindo o processo de investigação quando a ferramenta não se comportou como esperado;
- Recomendações de mitigação para cada vulnerabilidade explorada.

## 🎯 Objetivos de aprendizagem

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado;
- Documentar processos técnicos de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação;
- Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.

---

## 🧪 Ambiente de testes

| Item | Detalhe |
|---|---|
| Virtualização | Oracle VirtualBox |
| Atacante | Kali Linux — IP `192.168.56.x` |
| Alvo | Metasploitable 2 — IP `192.168.56.102` |
| Rede | Host-only (isolada, sem acesso externo) |
| Ferramentas | Nmap, Medusa, curl, FTP client |

A rede foi configurada em modo **host-only** para garantir que o tráfego de ataque ficasse restrito ao ambiente de laboratório, sem qualquer risco de impacto em redes externas. Durante a fase de preparação do ambiente (instalação de pacotes e Guest Additions), um segundo adaptador em modo NAT foi temporariamente habilitado na Kali apenas para acesso à internet, sendo desativado antes do início dos ataques.

---

## 🔍 Reconhecimento

Antes de iniciar qualquer ataque, foi realizada uma varredura de portas e serviços com o Nmap para identificar os alvos do laboratório.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102 -oN scan-nmap.txt
```

![Varredura Nmap identificando serviços FTP, SSH, HTTP e SMB](images/00-nmap-scan.png)

📄 [Ver saída completa do Nmap](scripts/scan-nmap.txt)

Foram identificados os seguintes serviços relevantes para o desafio:

| Porta | Serviço | Versão |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache 2.2.8 (DVWA) |
| 139/445 | SMB | Samba 3.X - 4.X |

Com os serviços mapeados, os ataques foram direcionados aos cenários propostos pelo desafio: **FTP**, **formulário web (DVWA)** e **SMB**.

---

## 💥 Cenário 1: Força bruta em FTP

### Wordlists utilizadas

**Usuários (`users.txt`):**
```
users
msfadmin
admin
root
```

**Senhas (`pass.txt`):**
```
123456
password
qwerty
msfadmin
```

### Execução do ataque

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

**Parâmetros utilizados:**
- `-h` → host alvo
- `-U` → wordlist de usuários
- `-P` → wordlist de senhas
- `-M` → módulo do serviço (ftp)
- `-t` → número de threads simultâneas

![Resultado do ataque de força bruta via Medusa no FTP](images/01-medusa-ftp-bruteforce.png)

O Medusa identificou a credencial válida `msfadmin:msfadmin` (`ACCOUNT FOUND`).

### Validação de acesso

Para confirmar que a credencial encontrada era válida, foi realizado um login manual via FTP:

![Validação do acesso FTP com a credencial encontrada](images/02-validacao-acesso-ftp.png)

```
ftp 192.168.56.102
Name: msfadmin
Password: msfadmin
230 Login successful.
```

O acesso foi confirmado com sucesso, validando a credencial encontrada pelo ataque de força bruta.

---

## 💥 Cenário 2: Automação de tentativas em formulário web (DVWA)

Este cenário se mostrou mais desafiador que o anterior, exigindo um processo de investigação até se chegar à causa real do comportamento do servidor. Todo o raciocínio foi documentado abaixo, pois ele reflete bem o tipo de troubleshooting necessário em um pentest real.

### Análise do formulário

Antes de montar o ataque, foi inspecionada a requisição do formulário de login do DVWA via DevTools do navegador, identificando os campos utilizados (`username`, `password`, `Login`) e a mensagem retornada em tentativas inválidas (`Login failed`).

![Inspeção do formulário de login do DVWA](images/03-dvwa-inspecao-formulario.png)

### Primeiras tentativas com o Medusa

A primeira tentativa utilizou o módulo `http` do Medusa, que se mostrou incorreto: ele é voltado para autenticação HTTP Básica/Digest, não para formulários web, resultando em falsos positivos (todas as credenciais eram marcadas como válidas).

O módulo correto para este cenário é o `web-form`. Sua sintaxe foi consultada diretamente na documentação da ferramenta:

```bash
medusa -M web-form -q
```

![Documentação do módulo web-form do Medusa](images/04-medusa-web-form-doc.png)

Com os parâmetros corretos (`FORM`, `FORM-DATA`, `DENY-SIGNAL`), o Medusa parou de acusar erro de sintaxe, mas passou a retornar um novo erro para todas as tentativas:

```
ERROR: The answer was NOT successfully received, understood, and accepted
while trying <usuário> <senha>: error code 302
```

### Investigando a causa do erro 302

Para descartar hipóteses, o código-fonte da página de login foi inspecionado, confirmando que o formulário **não utiliza token CSRF** nesse endpoint específico:

![Código-fonte do formulário de login do DVWA](images/05-dvwa-login-form-source.png)

Em seguida, foi testada a hipótese de o cookie de sessão estar associado a um usuário já autenticado, utilizando uma sessão nova (não logada) copiada em janela anônima:

![Tentativa com sessão não autenticada](images/06-medusa-dvwa-sessao-nao-autenticada.png)

O erro persistiu de forma idêntica, descartando também essa hipótese.

### Validação manual via curl

Para isolar o problema de vez, a requisição do formulário foi replicada manualmente com `curl`, observando a resposta crua do servidor:

```bash
curl -i -c cookies.txt "http://192.168.56.102/dvwa/login.php" -o pagina.html
curl -i -b cookies.txt -d "username=admin&password=password&Login=Login" "http://192.168.56.102/dvwa/login.php"
```

![Validação de acesso ao DVWA via curl](images/07-curl-validacao-acesso-dvwa.png)

A resposta `HTTP/1.1 302 Found` com `Location: index.php` confirmou o login bem-sucedido com a credencial padrão `admin:password`.

Para confirmar o padrão de forma definitiva, a mesma requisição foi repetida com uma senha incorreta:

![Comparação das respostas HTTP para login correto e incorreto](images/08-curl-comparacao-sucesso-falha.png)

| | Senha correta (`password`) | Senha incorreta (`senhaerrada`) |
|---|---|---|
| Status | `302 Found` | `302 Found` |
| **Location** | `index.php` ✅ | `login.php` ❌ |
| Content-Length | `0` | `0` |

### Causa raiz identificada

O DVWA autentica o login **apenas através do cabeçalho `Location` do redirecionamento**, sem retornar nenhum texto no corpo da resposta (`Content-Length: 0` em ambos os casos). Como o parâmetro `DENY-SIGNAL` do módulo `web-form` do Medusa funciona comparando **texto no corpo da resposta**, ele não tem como avaliar esse padrão de autenticação — por isso o erro se repetia para qualquer credencial, correta ou não.

Essa é uma limitação real da ferramenta diante desse tipo específico de mecanismo de autenticação, e não uma falha de configuração do comando.

### Conclusão do cenário

A credencial padrão `admin:password` foi validada manualmente como funcional no DVWA. A automação completa via Medusa não foi possível devido à limitação do módulo `web-form` em interpretar autenticação baseada apenas em redirecionamento HTTP, sendo essa limitação contornada através de requisições manuais com `curl`.

---

## 💥 Cenário 3: Password spraying em SMB com enumeração de usuários

### Enumeração via enum4linux

O primeiro passo foi enumerar informações do serviço SMB sem nenhuma credencial, utilizando o `enum4linux`:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

![Enumeração inicial via enum4linux](images/09-enum4linux-enumeracao-smb.png)

Essa primeira etapa já revelou uma vulnerabilidade importante: o servidor **permite sessão nula (null session)**, ou seja, é possível se conectar via SMB sem fornecer usuário ou senha:

```
[+] Server 192.168.56.102 allows sessions using username '', password ''
```

### Enumeração de usuários (RID cycling)

Com a sessão nula habilitada, o `enum4linux` conseguiu listar **todos os usuários do sistema** através da técnica de RID cycling (consulta incremental de identificadores de conta):

![Lista de usuários enumerados via SMB](images/10-enum4linux-usuarios-smb.png)

Entre os usuários identificados, destacam-se: `msfadmin`, `root`, `service`, `user`, `postgres`, `mysql`, `proftpd`, `ftp`, `sync`. O usuário `msfadmin` já era conhecido do cenário de FTP, o que motivou testar o reaproveitamento da mesma credencial neste serviço.

### Enumeração de compartilhamentos

A mesma varredura também listou os compartilhamentos (shares) disponíveis no servidor:

![Compartilhamentos SMB enumerados](images/11-enum4linux-compartilhamentos-smb.png)

```
Sharename   Type   Comment
---------   ----   -------
tmp         Disk   oh noes!
```

O compartilhamento `tmp` permitiu listagem (`Listing: OK`) **sem autenticação**, com o próprio comentário do sistema ("oh noes!") sinalizando se tratar de uma configuração insegura — outra evidência de má configuração do ambiente.

### Criação das wordlists

A partir dos usuários enumerados, foram criadas wordlists específicas para o ataque de password spraying:

![Criação das wordlists de usuários e senhas](images/12-criacao-wordlists-smb.png)

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

**Usuários (`smb_users.txt`):**
```
user
msfadmin
service
```

**Senhas (`senhas_spray.txt`):**
```
password
123456
Welcome123
msfadmin
```

> 📌 **Nota conceitual:** o comando executado a seguir combina todos os usuários com todas as senhas (3 × 4 = 12 tentativas), o que tecnicamente se aproxima mais de um brute force cruzado. Um password spraying "puro" testaria **uma única senha fixa contra vários usuários** (flag `-p` em minúsculo no Medusa), abordagem usada para evitar bloqueios de conta por excesso de tentativas em um mesmo login.

### Execução do password spraying

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Parâmetros utilizados:**
- `-M smbnt` → módulo de autenticação SMB/NTLM
- `-t 2` → threads simultâneas por host
- `-T 50` → hosts simultâneos (sem efeito prático aqui, já que há apenas um alvo)

![Resultado do password spraying em SMB](images/13-medusa-smb-password-spraying.png)

O Medusa encontrou uma credencial válida:

```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.102
User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

### Validação de acesso via smbclient

Para confirmar manualmente o acesso, foi utilizado o `smbclient`, testando primeiro uma senha incorreta propositalmente e, em seguida, a credencial correta:

```bash
smbclient -L //192.168.56.102/ -U msfadmin
```

![Validação do acesso SMB com smbclient](images/14-smbclient-validacao-acesso-smb.png)

A primeira tentativa (senha incorreta) retornou `NT_STATUS_LOGON_FAILURE`, confirmando que o servidor rejeita credenciais inválidas. A segunda tentativa, já com a senha correta (`msfadmin`), teve sucesso e retornou a listagem completa de compartilhamentos — incluindo um compartilhamento de diretório pessoal (`msfadmin — Home Directories`) que não era visível durante a enumeração anônima, só aparecendo após autenticação válida.

### Conclusão do cenário

A credencial `msfadmin:msfadmin` — a mesma já identificada no cenário de FTP — também é válida para o serviço SMB, com acesso confirmado ao compartilhamento administrativo `ADMIN$`. Isso evidencia um risco adicional: **reutilização de senha entre serviços diferentes**, que permite que o comprometimento de uma única credencial dê acesso a múltiplos pontos do sistema. Combinado à sessão nula habilitada e ao compartilhamento `tmp` acessível sem autenticação, o ambiente apresentou múltiplas falhas de configuração exploráveis em cadeia.

📄 [Ver saída completa da enumeração](scripts/enum4_output.txt)

---

## 🛡️ Medidas de mitigação

Com base nas vulnerabilidades exploradas neste laboratório, seguem recomendações de segurança:

- **Política de senhas fortes:** exigir senhas complexas e com tamanho mínimo, evitando senhas padrão como `msfadmin`, `admin` ou `123456`;
- **Autenticação multifator (MFA):** adiciona uma camada extra de proteção mesmo que a senha seja comprometida;
- **Bloqueio de conta / rate limiting:** ferramentas como `fail2ban` podem bloquear IPs após múltiplas tentativas falhas;
- **Desabilitar serviços desnecessários:** o FTP em texto puro e o SMBv1 são protocolos antigos e inseguros, devendo ser substituídos por alternativas mais seguras (SFTP, SMBv3) ou desativados quando não utilizados;
- **Monitoramento e logs:** acompanhar tentativas de login repetidas e configurar alertas de segurança, inclusive para padrões de redirecionamento HTTP incomuns;
- **CAPTCHA e WAF:** em formulários web, protege contra automação de tentativas de login;
- **Segmentação de rede:** reduzir a exposição de serviços críticos apenas às redes que realmente precisam acessá-los.

---

## 📚 Aprendizados

Este laboratório me permitiu compreender, na prática, como ataques de força bruta são conduzidos contra diferentes tipos de serviços, e como pequenas falhas de configuração (senhas fracas, serviços desatualizados, ausência de bloqueio de tentativas, utilizar uma mesma senha para vários logins) podem comprometer totalmente um sistema.

O cenário do DVWA, em especial, mostrou que nem sempre a ferramenta "pronta" se comporta como esperado — e que entender o protocolo por trás (neste caso, como o HTTP comunica sucesso ou falha de autenticação) é essencial para diagnosticar o problema real, em vez de simplesmente tentar variações do mesmo comando. Mais do que executar o ataque, o processo de documentação reforçou a importância de registrar evidências técnicas de forma clara, algo essencial tanto para relatórios de pentest quanto para portfólio profissional.

---

## 🔗 Referências

- [Kali Linux – Site Oficial](https://www.kali.org)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa – Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap – Manual Oficial](https://nmap.org/book/)

---

## 📁 Estrutura do repositório

```
medusa-bruteforce-lab/
├── README.md
├── images/
│   ├── 00-nmap-scan.png
│   ├── 01-medusa-ftp-bruteforce.png
│   ├── 02-validacao-acesso-ftp.png
│   ├── 03-dvwa-inspecao-formulario.png
│   ├── 04-medusa-web-form-doc.png
│   ├── 05-dvwa-login-form-source.png
│   ├── 06-medusa-dvwa-sessao-nao-autenticada.png
│   ├── 07-curl-validacao-acesso-dvwa.png
│   ├── 08-curl-comparacao-sucesso-falha.png
│   ├── 09-enum4linux-enumeracao-smb.png
│   ├── 10-enum4linux-usuarios-smb.png
│   ├── 11-enum4linux-compartilhamentos-smb.png
│   ├── 12-criacao-wordlists-smb.png
│   ├── 13-medusa-smb-password-spraying.png
│   └── 14-smbclient-validacao-acesso-smb.png
└── scripts/
    ├── scan-nmap.txt
    ├── enum4_output.txt
    ├── smb_users.txt
    └── senhas_spray.txt
```
