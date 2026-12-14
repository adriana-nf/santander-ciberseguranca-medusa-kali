# Projeto de Cibersegurança: Testes de Autenticação e Enumeração com Kali Linux e Medusa

## 1. Introdução

Este projeto foi desenvolvido como parte de um desafio prático da DIO, com o objetivo de aplicar conceitos de reconhecimento de serviços, enumeração e testes de autenticação em um ambiente virtual controlado.

Foram utilizados o Kali Linux, a máquina vulnerável Metasploitable 2 e ferramentas como Nmap, Medusa, enum4linux e smbclient. Os cenários abordados incluíram os serviços FTP e SMB, além da aplicação web DVWA.

As atividades tiveram finalidade exclusivamente educacional e foram realizadas em ambiente de laboratório autorizado.

## 2. Objetivos

- Compreender o funcionamento de testes de força bruta e password spraying.
- Utilizar o Medusa para testar mecanismos de autenticação.
- Identificar serviços e portas disponíveis com o Nmap.
- Realizar enumeração de usuários, grupos e compartilhamentos SMB.
- Verificar a utilização de credenciais padrão.
- Registrar comandos, resultados e dificuldades encontradas.
- Identificar medidas de mitigação para os riscos observados.

## 3. Ambiente utilizado

| Componente | Descrição |
|---|---|
| Sistema operacional atacante | Kali Linux |
| Sistema operacional alvo | Metasploitable 2 |
| Virtualização | Oracle VM VirtualBox |
| Reconhecimento de serviços | Nmap |
| Testes de autenticação | Medusa |
| Enumeração SMB | enum4linux |
| Cliente SMB | smbclient |
| Aplicação web vulnerável | DVWA |
| IP do alvo | 192.168.56.101 |
| Tipo de rede | Host-only |

O ambiente foi configurado para permitir a comunicação entre as máquinas virtuais, mantendo os testes isolados da rede externa.

## 4. Reconhecimento do alvo

### 4.1. Verificação de conectividade

Inicialmente, foi verificada a comunicação entre o Kali Linux e a máquina Metasploitable 2.

```bash
ping -c 3 192.168.56.101
```

O comando envia três solicitações ICMP ao alvo, permitindo verificar sua disponibilidade na rede.

### 4.2. Identificação de serviços

Foi utilizada a ferramenta Nmap para verificar portas específicas e identificar versões dos serviços.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

Parâmetros:

- `-sV`: identifica versões dos serviços.
- `-p`: especifica as portas a serem verificadas.
- `21`: FTP.
- `22`: SSH.
- `80`: HTTP.
- `445`: SMB.
- `139`: NetBIOS/SMB.

O reconhecimento auxiliou na seleção dos serviços utilizados nos testes seguintes.

## 5. Teste de autenticação no FTP

### 5.1. Conexão inicial

Foi realizada uma conexão ao serviço FTP do alvo:

```bash
ftp 192.168.56.101
```

A etapa permitiu observar o processo de autenticação do serviço.

### 5.2. Criação da wordlist de usuários

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

### 5.3. Criação da wordlist de senhas

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

### 5.4. Execução com Medusa

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Parâmetros utilizados:

- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo os usuários.
- `-P`: arquivo contendo as senhas.
- `-M ftp`: módulo FTP do Medusa.
- `-t 6`: quantidade de threads utilizada.

O teste foi realizado para verificar a resistência do mecanismo de autenticação FTP diante de tentativas automatizadas com listas de usuários e senhas.

## 6. Teste de autenticação na aplicação web DVWA

### 6.1. Preparação da lista de usuários

Foi utilizada a seguinte lista de usuários:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

A lista de senhas criada anteriormente foi reutilizada.

### 6.2. Execução com Medusa

Foi utilizado o módulo HTTP do Medusa com os parâmetros do formulário de autenticação da DVWA:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http -m PAGE:"/dvwa/login.php" -m FORM:"username=USER&password=PASS&Login=Login" -m FAIL="Login failed"
```

Parâmetros:

- `-M http`: módulo HTTP.
- `PAGE`: caminho da página de autenticação.
- `FORM`: campos enviados pelo formulário.
- `USER`: marcador para o nome de usuário.
- `PASS`: marcador para a senha.
- `FAIL`: mensagem utilizada para identificar uma tentativa malsucedida.

Também foi consultada a ajuda do módulo HTTP:

```bash
medusa -M http -q
```

A atividade permitiu observar como ferramentas de automação podem interagir com formulários web e realizar tentativas de autenticação.

## 7. Enumeração de usuários e compartilhamentos SMB

### 7.1. Enumeração inicial com enum4linux

Foi realizada uma enumeração inicial do serviço SMB:

```bash
enum4linux -a 192.168.56.101
```

Para registrar a saída em arquivo:

```bash
enum4linux -a 192.168.56.101 | tee enum4_out.txt
```

O arquivo foi consultado com:

```bash
less enum4_out.txt
```

### 7.2. Tentativas adicionais de enumeração

Foram utilizados diferentes parâmetros para obter informações do serviço:

```bash
enum4linux -a -u "" -p "" 192.168.56.101
```

```bash
enum4linux -S 192.168.56.101
```

```bash
enum4linux -U -S -G -r 192.168.56.101
```

Por fim, foi realizada uma execução direcionada à enumeração de usuários, compartilhamentos e grupos, com registro da saída:

```bash
enum4linux -U -S -G -r 192.168.56.101 | tee enum4_output.txt
```

### 7.3. Dificuldades encontradas

Durante o processo, a ferramenta solicitou uma senha em determinada etapa. Também foi exibida a mensagem:

```text
NT_STATUS_NETWORK_ACCESS_DENIED
```

A mensagem indicou que determinadas operações de enumeração ou listagem não foram autorizadas pelo serviço.

Apesar dessas restrições, a execução final retornou informações relacionadas a usuários, grupos e compartilhamentos do sistema.

A experiência demonstrou que a enumeração SMB pode fornecer informações úteis mesmo quando algumas operações são limitadas por permissões.

## 8. Testes de autenticação e password spraying no SMB

### 8.1. Criação da lista de usuários

```bash
echo -e "user\nmsfadmin\nadmin\nservice" > smb_users.txt
```

### 8.2. Criação da lista de senhas

```bash
echo -e "password\n123456\nwelcome123\nmsfadmin" > senhas_spray.txt
```

### 8.3. Execução com Medusa

Foi utilizado o módulo SMBNT do Medusa:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

Parâmetros:

- `-h`: endereço IP do alvo.
- `-U`: lista de usuários.
- `-P`: lista de senhas.
- `-M smbnt`: módulo de autenticação SMBNT.
- `-t 2`: quantidade de threads por host.
- `-T 50`: limite de threads totais.

A execução com listas de usuários e senhas permitiu testar múltiplas combinações de autenticação.

**Observação técnica:** o comando acima, por utilizar uma lista com várias senhas e vários usuários, representa um teste de combinações de credenciais. Password spraying, em sentido estrito, consiste em testar uma mesma senha, ou um conjunto pequeno de senhas comuns, contra várias contas.

Durante os testes no ambiente Metasploitable 2, houve sucesso com credenciais padrão do sistema. Esse resultado evidenciou o risco associado à manutenção de credenciais conhecidas ou não alteradas.

## 9. Validação de acesso SMB com smbclient

Após os testes de autenticação, foi utilizado o cliente SMB para consultar os compartilhamentos disponíveis para o usuário `msfadmin`.

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

O comando solicitou a senha do usuário e apresentou uma listagem de compartilhamentos SMB.

A validação confirmou que a autenticação com a conta utilizada foi aceita e que o serviço retornou informações sobre os compartilhamentos disponíveis.

Essa etapa complementou a enumeração realizada com enum4linux.

## 10. Resultados obtidos

Durante o laboratório, foram realizadas as seguintes atividades:

- Verificação de conectividade com a máquina Metasploitable 2.
- Reconhecimento de portas e serviços com Nmap.
- Testes de autenticação no serviço FTP utilizando Medusa.
- Testes automatizados de autenticação na aplicação web DVWA.
- Enumeração de usuários, grupos e compartilhamentos SMB com enum4linux.
- Identificação de restrições de acesso em determinadas operações SMB.
- Testes de autenticação SMB com listas de usuários e senhas.
- Sucesso na utilização de credenciais padrão do Metasploitable 2.
- Consulta aos compartilhamentos SMB com smbclient.

O cenário SMB apresentou resultados relevantes, incluindo informações sobre usuários, grupos e compartilhamentos, além da validação de acesso por meio de credenciais padrão.

As dificuldades observadas durante a enumeração também demonstraram que as permissões configuradas no serviço influenciam as informações que podem ser obtidas.

## 11. Recomendações

### FTP

- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Desabilitar contas padrão ou desnecessárias.
- Exigir senhas fortes e exclusivas.
- Limitar tentativas de autenticação.
- Monitorar tentativas de login suspeitas.

### Aplicações web

- Implementar limitação de tentativas de login.
- Utilizar autenticação multifator.
- Aplicar políticas de senha robustas.
- Monitorar tentativas repetidas de autenticação.
- Evitar mensagens de erro que revelem informações desnecessárias.

### SMB

- Desabilitar SMBv1 quando não for necessário.
- Restringir o acesso às portas SMB.
- Desabilitar ou alterar credenciais padrão.
- Aplicar políticas de senha fortes.
- Restringir permissões dos compartilhamentos.
- Monitorar tentativas de autenticação e enumeração.
- Implementar mecanismos de bloqueio ou limitação de tentativas suspeitas.

## 12. Conclusão

O projeto permitiu aplicar conceitos de reconhecimento de serviços, enumeração e testes de autenticação em um ambiente virtual controlado.

A utilização do Kali Linux, Nmap, Medusa, enum4linux e smbclient contribuiu para compreender como serviços vulneráveis podem ser analisados e como credenciais padrão e mecanismos de autenticação inadequados podem representar riscos de segurança.

A enumeração SMB demonstrou a importância de controlar permissões e limitar a exposição de informações. A validação com smbclient também evidenciou o impacto da utilização de credenciais padrão.

Além da execução dos testes, a documentação das etapas e das dificuldades encontradas reforçou a importância do registro técnico durante atividades de auditoria.

As atividades foram realizadas exclusivamente para fins educacionais, em ambiente autorizado e isolado.
