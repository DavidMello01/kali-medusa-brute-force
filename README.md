# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto desenvolvido como desafio prático do curso **Formação Pentest / Segurança Ofensiva** (DIO), com o objetivo de simular ataques de força bruta em ambiente controlado, utilizando **Kali Linux**, a ferramenta **Medusa** e máquinas virtuais intencionalmente vulneráveis (**Metasploitable2** e **DVWA**), para fins exclusivamente educacionais.

> ⚠️ **Aviso legal:** todos os testes aqui descritos foram realizados em **ambiente de laboratório isolado** (rede host-only, sem acesso à internet), contra máquinas virtuais criadas especificamente para fins didáticos. Realizar ataques de força bruta contra sistemas de terceiros, sem autorização expressa, é crime previsto na Lei nº 12.737/2012 (Lei Carolina Dieckmann) e no Marco Civil da Internet. **Nunca utilize estas técnicas fora de um ambiente autorizado.**

---

## 📌 Objetivos

- Compreender na prática como funcionam ataques de força bruta (*brute force*) e *password spraying* em diferentes serviços: FTP, formulário web (DVWA) e SMB.
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado.
- Documentar todo o processo técnico de forma clara, reprodutível e estruturada.
- Identificar vulnerabilidades comuns associadas a senhas fracas e falta de controles de bloqueio de conta.
- Propor medidas de mitigação e boas práticas de defesa.

---

## 🧪 Ambiente de Laboratório

| Componente | Função | Configuração de rede |
|---|---|---|
| Kali Linux | Máquina atacante (executa o Medusa, Nmap, enum4linux) | Rede **Host-Only** (ex: `vboxnet0`) |
| Metasploitable2 | Alvo vulnerável (FTP, SMB, serviços diversos) | Rede **Host-Only**, mesmo range do Kali |
| DVWA (Damn Vulnerable Web Application) | Alvo vulnerável para ataques em formulário web | Pode rodar na própria Metasploitable2 ou em VM/container separado |

### Topologia

```
+----------------+        Rede Host-Only         +----------------------+
|   Kali Linux   |  192.168.56.101  <---->  192.168.56.102 |  Metasploitable2 / DVWA |
| (atacante)     |                                 | (alvo vulnerável)     |
+----------------+                                 +----------------------+
```

### Por que rede Host-Only?

A rede *host-only* garante que o tráfego de ataque fique **isolado da internet e da rede local real**, evitando qualquer impacto em sistemas de terceiros e mantendo o laboratório seguro e controlado.

### Passos de configuração (VirtualBox)

1. Criar uma rede host-only: `Arquivo > Configurações de Rede Host > Criar`.
2. Em cada VM (Kali e Metasploitable2): `Configurações > Rede > Adaptador 2 > Habilitar > Conectado a: Rede Exclusiva do Hospedeiro (Host-Only)`.
3. Verificar os IPs atribuídos com `ifconfig` / `ip a` em cada VM.
4. Testar conectividade com `ping` entre as duas VMs.

---

## 🛠️ Ferramentas utilizadas

- **Kali Linux** – distribuição para testes de segurança.
- **Medusa** – ferramenta de força bruta paralela para múltiplos serviços (FTP, SSH, SMB, formulários web, etc.).
- **Nmap** – varredura e identificação de serviços/portas abertas.
- **enum4linux** – enumeração de usuários e compartilhamentos SMB.
- **Metasploitable2** – VM intencionalmente vulnerável, usada como alvo.
- **DVWA** – aplicação web vulnerável, usada para o cenário de força bruta em formulário.

---

## 🔎 Reconhecimento inicial

```bash
# Descobrir hosts ativos na rede host-only
nmap -sn 192.168.56.0/24

# Identificar serviços e versões no alvo
nmap -sV -p 21,22,80,139,445 192.168.56.102
```

Saída esperada (resumida): portas **21/FTP**, **139/445/SMB** e **80/HTTP** (DVWA) abertas, com versões antigas e conhecidas por vulnerabilidades (ex.: `vsftpd 2.3.4`, `Samba 3.x`).

---

## 1️⃣ Cenário 1 — Força bruta em FTP

**Serviço:** `vsftpd` rodando na Metasploitable2 (porta 21).

```bash
medusa -h 192.168.56.102 \
       -U wordlists/usuarios.txt \
       -P wordlists/senhas.txt \
       -M ftp \
       -t 4 \
       -f
```

**Parâmetros:**
- `-h` → host alvo
- `-U` / `-P` → wordlists de usuários e senhas
- `-M ftp` → módulo do Medusa para o protocolo FTP
- `-t 4` → 4 tentativas em paralelo
- `-f` → interrompe assim que encontra a primeira credencial válida

**Resultado esperado:** o usuário `msfadmin` com senha `msfadmin` (credencial padrão conhecida da Metasploitable2) é identificado como válido.

**Validação do acesso:**
```bash
ftp 192.168.56.102
# login: msfadmin / senha: msfadmin
```

---

## 2️⃣ Cenário 2 — Automação de tentativas em formulário web (DVWA)

**Serviço:** módulo *Brute Force* do DVWA (nível de segurança: *low*), porta 80.

### Passo a passo

1. Acessar `http://192.168.56.102/dvwa/login.php`, logar com `admin`/`password` (credencial padrão) e ajustar o *DVWA Security Level* para **Low**.
2. Navegar até `DVWA Security > Brute Force`.
3. Capturar a requisição do formulário (via *DevTools* do navegador ou *Burp Suite*) para identificar os nomes dos campos (`username`, `password`, `Login`) e a mensagem exibida em caso de falha (ex.: `"Username and/or password incorrect"`).
4. Executar o ataque com Medusa usando o módulo `web-form`:

```bash
medusa -h 192.168.56.102 \
       -U wordlists/usuarios.txt \
       -P wordlists/senhas.txt \
       -M web-form \
       -m FORM:"/dvwa/vulnerabilities/brute/index.php?username=&password=&Login=Login" \
       -m DENY-SIGNAL:"Username and/or password incorrect" \
       -t 4
```

**Observação:** por padrão o DVWA exige um cookie de sessão válido (`PHPSESSID`) e, em alguns casos, um *token* anti-CSRF (nível *medium/high*). No nível **low**, esse token não existe, o que facilita a automação — este é exatamente o ponto de aprendizado: **a ausência de proteção CSRF e de bloqueio de tentativas torna o formulário vulnerável**.

**Resultado esperado:** a credencial `admin` / `password` é validada como correta, confirmando a fragilidade do formulário sem *rate limiting* nem *CAPTCHA*.

---

## 3️⃣ Cenário 3 — Password Spraying em SMB com enumeração de usuários

**Serviço:** Samba (portas 139/445).

### Enumeração de usuários

```bash
enum4linux -U 192.168.56.102
```

Esse comando lista usuários válidos do sistema via protocolo SMB (RPC *null session*), permitindo construir uma wordlist de usuários reais — etapa fundamental antes de um ataque de *password spraying*.

### Password Spraying

Diferente do *brute force* tradicional (muitas senhas para um usuário), o *password spraying* testa **poucas senhas comuns contra muitos usuários**, reduzindo o risco de bloqueio de conta por excesso de tentativas:

```bash
medusa -h 192.168.56.102 \
       -U wordlists/usuarios.txt \
       -p "123456" \
       -M smbnt \
       -t 4
```

**Resultado esperado:** identificação de eventuais contas com senha fraca/padrão reaproveitada entre vários usuários.

---

## 📋 Resumo dos testes

| Cenário | Serviço | Módulo Medusa | Credencial encontrada | Observação |
|---|---|---|---|---|
| 1 | FTP (21) | `ftp` | `msfadmin:msfadmin` | Credencial padrão conhecida |
| 2 | HTTP / DVWA (80) | `web-form` | `admin:password` | Sem CAPTCHA/bloqueio no nível *low* |
| 3 | SMB (139/445) | `smbnt` | Varia conforme usuários enumerados | Senha comum reutilizada |

---

## 🛡️ Recomendações de Mitigação

1. **Política de senhas fortes** – exigir senhas longas, complexas e sem reutilização de credenciais padrão.
2. **Bloqueio de conta (account lockout)** – bloquear temporariamente a conta após N tentativas falhas (ex.: 5 tentativas em 15 minutos).
3. **Rate limiting / CAPTCHA** – limitar a taxa de requisições de login e exigir CAPTCHA após tentativas falhas, especialmente em formulários web.
4. **Autenticação multifator (MFA)** – reduz drasticamente o impacto de uma senha comprometida.
5. **Desabilitar/restringir null sessions em SMB** – evitar enumeração anônima de usuários via RPC.
6. **Monitoramento e alertas (SIEM/IDS)** – detectar múltiplas tentativas de login falhas em curto período de tempo.
7. **Atualização de serviços vulneráveis** – versões desatualizadas (ex.: `vsftpd 2.3.4`) devem ser substituídas por versões com patches de segurança.
8. **Segmentação de rede** – restringir o acesso a serviços administrativos (FTP, SMB) apenas a redes/hosts confiáveis.
9. **Uso de proteção CSRF e tokens de sessão** em formulários de autenticação web.

---

## 📂 Estrutura do repositório

```
projeto-medusa/
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
├── scripts/
│   └── executar_testes.sh
└── images/
    └── (capturas de tela dos testes)
```

---

## 📚 Aprendizados

Este projeto permitiu compreender, na prática, como credenciais fracas ou padrão, combinadas à ausência de controles básicos (bloqueio de conta, *rate limiting*, MFA), tornam serviços como FTP, aplicações web e SMB altamente suscetíveis a ataques de força bruta e *password spraying*. Além do aspecto ofensivo, o exercício reforça a importância de medidas defensivas simples e de baixo custo para elevar significativamente o nível de segurança de um ambiente.

---

## ⚙️ Referências

- [Kali Linux](https://www.kali.org/)
- [DVWA](http://www.dvwa.co.uk/)
- [Medusa – Documentação oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap – Manual oficial](https://nmap.org/book/)
- [Metasploitable2 – Download/Docs](https://docs.rapid7.com/metasploit/metasploitable-2/)
