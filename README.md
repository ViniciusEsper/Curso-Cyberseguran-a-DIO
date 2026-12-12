# Projeto de Cibersegurança – Análise de Autenticação com Medusa

## 1. Objetivo do Projeto

Este projeto tem como objetivo colocar em prática conceitos de cibersegurança, com foco na análise de mecanismos de autenticação, criação de wordlists e utilização da ferramenta Medusa para testes controlados de força bruta em ambiente de laboratório.

A atividade permitiu compreender como funcionam as tentativas automatizadas de autenticação e a importância de implementar mecanismos de proteção contra acessos não autorizados.

## 2. Criação das Wordlists

Uma das primeiras etapas foi a criação de listas de palavras (*wordlists*), utilizadas como base para os testes de autenticação.

Foram criados dois arquivos:

- **users.txt:** contém possíveis nomes de usuários.
- **pass.txt:** contém possíveis senhas para os testes.

### Wordlist de usuários

Para criar o arquivo de usuários, foi utilizado o comando:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

O comando cria o arquivo `users.txt`, inserindo cada usuário em uma linha separada.

### Wordlist de senhas

Também foi criado o arquivo `pass.txt`, destinado a armazenar possíveis senhas utilizadas durante os testes.

A organização das senhas em um arquivo separado facilita a reutilização das listas e permite testar diferentes combinações de credenciais.

### Importância das Wordlists

As wordlists são importantes em testes de segurança porque permitem automatizar a verificação de combinações de usuários e senhas, ajudando a identificar credenciais fracas e possíveis falhas nos mecanismos de autenticação.

## 3. Utilização do Medusa

O **Medusa** é uma ferramenta de auditoria de segurança utilizada para realizar testes automatizados de autenticação em diferentes serviços e protocolos.

Sua principal função neste laboratório foi verificar, de maneira controlada, possíveis combinações de usuários e senhas em um formulário de login HTTP.

A ferramenta permite trabalhar com listas personalizadas de usuários e senhas, além de configurar parâmetros específicos para cada serviço testado.

### Comando utilizado

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:"/login.php" \
-m FORM:"username=^USER^&password=^PASS^&Login=Login" \
-m DENY-SIGNAL:"Login failed" \
-t 6
```

### Explicação dos parâmetros

| Parâmetro | Função |
|---|---|
| `-h` | Define o endereço IP do alvo. |
| `-U` | Informa o arquivo com a lista de usuários. |
| `-P` | Informa o arquivo com a lista de senhas. |
| `-M http` | Seleciona o módulo HTTP. |
| `PAGE` | Define a página de autenticação. |
| `FORM` | Define os campos enviados pelo formulário. |
| `^USER^` | Marcador substituído pelo usuário testado. |
| `^PASS^` | Marcador substituído pela senha testada. |
| `DENY-SIGNAL` | Define a mensagem que indica falha de autenticação. |
| `-t 6` | Define até seis tarefas de execução simultâneas. |

## 4. Importância da ferramenta na Cibersegurança

O Medusa demonstra como tentativas automatizadas de autenticação podem representar riscos para sistemas que possuem mecanismos de proteção insuficientes.

Por meio de testes autorizados, é possível identificar problemas como:

- Senhas fracas ou previsíveis.
- Ausência de limitação de tentativas de login.
- Falta de bloqueio temporário após várias tentativas incorretas.
- Ausência de mecanismos adicionais de autenticação.

Esses testes reforçam a importância de boas práticas de segurança, como utilização de senhas fortes, autenticação multifator (MFA), limitação de tentativas e monitoramento de acessos suspeitos.

## 5. Conclusão

A realização deste laboratório proporcionou uma experiência prática com ferramentas utilizadas na área de cibersegurança, especialmente na análise de mecanismos de autenticação.

Foi possível compreender a criação e organização de wordlists, a configuração do Medusa e o funcionamento de testes automatizados de credenciais.

O conhecimento adquirido contribui para o desenvolvimento de habilidades em análise de vulnerabilidades, segurança de aplicações e identificação de possíveis riscos em sistemas de autenticação.

**Observação:** Todos os testes devem ser realizados exclusivamente em ambientes próprios ou com autorização expressa do responsável pelo sistema.
