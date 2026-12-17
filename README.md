# Ciber-Seguran-a-Santander
curso ciber segurança santander
# PROJETO PRÁTICO: SIMULAÇÃO DE ATAQUES DE FORÇA BRUTA E MEDIDAS DE PREVENÇÃO

**Ferramentas:** Kali Linux, Medusa, Metasploitable 2, DVWA e VirtualBox.

## 1. INTRODUÇÃO

A segurança da informação é fundamental para proteger sistemas, redes e dados contra acessos não autorizados.

Este projeto tem como objetivo estudar o funcionamento dos ataques de força bruta e password spraying, utilizando um ambiente controlado de laboratório.

Serão utilizadas ferramentas de segurança disponíveis no Kali Linux, especialmente o Medusa, além de ambientes propositalmente vulneráveis, como Metasploitable 2 e DVWA.

## 2. OBJETIVOS

### 2.1 Objetivo geral

Compreender o funcionamento de ataques relacionados à autenticação e identificar mecanismos de proteção capazes de reduzir os riscos de acesso não autorizado.

### 2.2 Objetivos específicos

- Configurar um laboratório de segurança utilizando máquinas virtuais.
- Conhecer a ferramenta Medusa e suas funcionalidades.
- Estudar vulnerabilidades relacionadas à autenticação FTP.
- Analisar a segurança de formulários de autenticação web.
- Compreender os riscos associados ao password spraying em serviços SMB.
- Identificar mecanismos de prevenção e mitigação.
- Documentar os procedimentos e resultados obtidos.

## 3. AMBIENTE UTILIZADO

O laboratório será composto pelos seguintes componentes:

- Kali Linux: sistema operacional utilizado para os testes.
- Metasploitable 2: máquina virtual com serviços propositalmente vulneráveis.
- DVWA: aplicação web desenvolvida para estudos de segurança.
- VirtualBox: plataforma responsável pela execução das máquinas virtuais.

A comunicação entre as máquinas será realizada por meio de uma rede isolada do ambiente externo.

## 4. FERRAMENTAS UTILIZADAS

### 4.1 Kali Linux

Distribuição Linux voltada para auditoria de segurança, testes de invasão e análise de vulnerabilidades.

### 4.2 Medusa

Ferramenta utilizada para auditoria de autenticação em diferentes serviços de rede. Permite avaliar a resistência dos mecanismos de autenticação diante de tentativas repetidas de acesso.

### 4.3 Metasploitable 2

Ambiente Linux intencionalmente vulnerável, desenvolvido para fins educacionais e treinamento em segurança da informação.

### 4.4 DVWA

Aplicação web vulnerável utilizada para estudar falhas comuns de segurança em aplicações web.

## 5. DESENVOLVIMENTO DOS TESTES

### 5.1 Configuração do laboratório

Após baixar e instalar o virtualbox, irei instalar e configurar o kali linux e o metasploitable 2.
No site www.kali.org](https://www.kali.org/get-kali/#kali-platforms) irei baixar uma maquina virtual já configurada para o virtualbox, após baixar e instalar o kali linux, tambem fiz o download no metasploitable 2 no site https://sourceforge.net/projects/metasploitable/files/Metasploitable2. Com as 2 máquinas virtuais importadas para o virtualbox, precisei configurar a rede das máquinas para que elas podesem se comunicar. para isso
acessei opção configuração do virtualbox, e fui até a aba rede, e no label "Conectado a" estava com a opção "NAT", mudei para "Placa de rede exclusiva de hospedeiro(host-only)". Após essa configuração nas duas máquinas, irei criar um snapshot como ensinado no curso, para restaurar a máquina de forma rápida, se necessário.

**Evidências:** capturas de tela das configurações e máquinas em execução.

### 5.2 Estudo de autenticação FTP

A primeira etapa será a enumeração para descobrir quais serviços estão disponíveis no sistema alvo. Para isso irei utilizar a ferramenta nmap, o comando nmap -sV -p 21,22,80,445,139 192.168.56.103 ira scanear as portas
21,22,80,445,139 que são muito comuns em ftp seguido do endereço ip do meu alvo, e o parâmetro -sV vai mostrar a versão de cada serviço que está rodando em cada porta. Após rodar o comando, o mesmo retornou as seguintes
portas abertas no metasploitable2, 21,22,80,139,445. Para simular um ataque bruter force no metasploitable2 irei criar 2 arquivos contendo nomes de usuários e senhas. Com o comando echo -e "user\nmsfadmin\nadmin\nroot"> users.txt criei um arquivo com uma lista de usuários, e com o comando echo -e "123456\npassword\nqwerty\nmsfadmin"> pass.txt criei um arquivo com uma lista de senhas. O próximo passo será usar o programa medusa, rodando
o comando medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6 e ver se alguma combinação deu certo. Encontrando o usuário e senha correto irei validar tentando me conectar a máquina via ftp, e assim obtendo sucesso em invadir uma máquina virtual com usuário e senhas fracas.

### 5.3 Estudo de formulário web (DVWA)

Os ataques de força bruta não funcionam somente com ftp, mas também com formulários de logins web, simulando múltiplas combinações de usuários e senhas. Para simular esse cenário irei utilizar Damn Vulnerable Web Application (DVWA), que ira rodar em um servidor utilizando o mesmo endereço ip 192.168.56.103. Para acessar o formulário de login irei colocar o endereço 192.168.56.103/dvwa/login.php, após abrir a página, irei abrir o console do navegador com botão f12. Acessando a aba network poderei ver tudo que navegador está enviando e recebendo durante a interação, fazendo uma tentativa de login que falhou, a aba network me retorna essa tentativa e acessando a opção request posso ver o username e password usados nessa tentativa. Para fazer o ataque de força bruta precisei fornecer duas listas para medusa, como feito anteriormente no ataque ftp, com o 
comando echo -e "user\nmsfadmin\nadmin\nroot"> users.txt irei criar uma lista de usuários, e umas lista de senhas com comando echo -e "123456\npassword\nqwerty\nmsfadmin"> pass.txt. Após a criação das listas, rodei o comando medusa -h 192.168.56.103 -U users.txt -P pass.txt -M http \
-m page:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \         
-m 'FAIL=Login failed' -t 6 
Assim o medusa começa o ataque de força bruta. Logo após sua execução obtive um usuário e senha compatíveis para conseguir fazer login com sucesso no formulário dvwa.

### 5.4 Estudo de autenticação SMB
Ataque em cadeia com enumeração SMB e Password Spraying em serviços SMB mal configurados pode ser uma porta de entrada crítica para vulnerabilidades. Para dar início ao ataque, preciso confirmar quem são os usuários do sistema. Irei utilizar o enum4linux para isso, que irar interagir com o protocolo SMB rodando o comando -a 192.168.56.103 | tee enum4_output.txt, criando um arquivo com diversas informações. Agora ire rodar outro comando para ter acesso ao arquivo criando, o comando é  less enum4_output.txt, assim tendo acesso a uma lista de usuários que será os alvos desse ataque. A próxima etapa será criar uma world list com nomes de usuários obtidos, e outra world list com possíveis senhas. Então aplicando o comando echo -e "user\nmsfadmin\nservice">smb_ users.txt crio minha world list de usuários, e com o comando echo -e "password\n123456\nWelcome123\nmsfadmin"> senhas_spray.txt a minha world list de senhas. O próximo passo é iniciar o ataque com o comando medusa -h 192.168.56.103 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50,
que após as tentativas me retornará com a combinação válida se existir. Com a combinação de usuário e senha obtido, ire tentar realizar o login no sistema com o comando smbclient -L //192.168.56.103 -U msfadmin, após rodar o comando ele ira pedir a senha, assim efetuando o login com sucesso.

## 6. MEDIDAS DE PREVENÇÃO

Entre as principais medidas de proteção estão:

- Utilização de senhas fortes e exclusivas.
- Implementação de autenticação multifator.
- Limitação de tentativas de autenticação.
- Monitoramento de tentativas de acesso inválidas.
- Implementação de políticas de bloqueio de contas.
- Desativação de serviços desnecessários.
- Atualização periódica dos sistemas.
- Utilização de protocolos seguros de comunicação.

## 7. RESULTADOS
Após realizar essas atividades proposta pelo curso, pude comprovar como um sistema pode estar muito vulnerável a diversos tipos de ataques, não precisando de conhecimentos tão complexos para conseguir invadir um sistema mal configurado, e causar enormes prejuízos. Além de aprender como evitar e dificultar ataques ao meu sistema.


## 8. CONCLUSÃO

O desenvolvimento deste projeto permite compreender a importância da segurança dos mecanismos de autenticação.

A utilização de ambientes vulneráveis proporciona uma oportunidade de estudar falhas de segurança de maneira controlada, identificando riscos e conhecendo estratégias de prevenção.

Conclui-se que a implementação de políticas de senhas, monitoramento, limitação de tentativas e autenticação multifator contribui significativamente para a proteção dos sistemas.

## 9. REFERÊNCIAS

- Documentação oficial do Kali Linux.
- Documentação da ferramenta Medusa.
- Documentação do Metasploitable 2.
- Documentação do Damn Vulnerable Web Application (DVWA).
- Documentação do Oracle VirtualBox.
- curso CiberSegurança Santander.
