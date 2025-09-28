# 💻⚙️ Gerenciamento de Software

<p align="left">
    <img src="./Arquivos/logo.jpg" alt="Logo" width="75%">
</p>


**Autor:**  *João Victor Moura*

**Curso:**  *Cloud Computing AWS*

> Este documento é um guia prático e rápido voltado para iniciantes que estão começando a explorar o Amazon Linux, com foco nas operações básicas de gerenciamento de software.

---


## 📌 Objetivos

- Atualize a máquina Linux usando o gerenciador de pacotes
- Reverter ou fazer downgrade de um pacote atualizado anteriormente por meio do gerenciador de pacotes
- Instalar a Interface de Linha de Comando da AWS (AWS CLI)

## 💡 Dicas Úteis 

### Usar o comando ```pwd``` para validar se está no diretório correto. 
### Usar o comando ```ls``` para conferir se criou os arquivos corretamente.

## 📝 Passo 1: Atualize sua máquina 

### 1.1 - Se você não estiver nesta pasta **companyA**, digite ``cd companyA`` e pressione Enter.
### 1.2 - Para consultar repositórios para atualizações disponíveis, digite ``sudo yum -y check-update`` e Enter.
### 1.3 - Para aplicar atualizações relacionadas à segurança, digite ``sudo yum update --security`` e Enter.
### 1.4 - Para atualizar pacotes, digite ``sudo yum -y upgrade`` e Enter.
### 1.5 - Para visualizar a instalação do **httpd** e visualizar o histórico de atualizações, digite ``sudo yum install httpd -y`` e Enter.


<p align="left">
    <img src="./Arquivos/Screenshot_1.jpg" alt="1" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_2.jpg" alt="2" width="70%">
</p>


## 📝 Passo 2: Reverter um pacote

### 2.1 - Para visualizar o histórico de atualizações, digite ``sudo yum history list`` e Enter. Na saída, na coluna ID , anote o número do EC2...para usar nas etapas seguintes desta tarefa.
### 2.2 - Para visualizar o conjunto de atualizações mais recente, insira ``sudo yum history info <#>`` e substitua **<#>** pelo número da lista de histórico da etapa anterior. Após ajustar este comando com este número, pressione Enter.
### 2.3 - Digite ``sudo yum -y history undo <#>`` e substitua **<#>** pelo número da lista de histórico dos passos anteriores. Após ajustar este comando com este número, pressione Enter.


<p align="left">
    <img src="./Arquivos/Screenshot_3.jpg" alt="3" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_4.jpg" alt="4" width="70%">
</p>


## 📝 Passo 3: Instalar a AWS CLI no Red Hat Linux

### 3.1 - Para verificar se o **Python** está instalado, digite o seguinte comando e pressione Enter.
``python3 --version``
### 3.2 - Para verificar se o gerenciador de pacotes pip já está instalado, digite o seguinte comando e pressione Enter.
``pip3 --version``
### 3.3 - Para instalar a AWS CLI, baixe o arquivo de instalação usando o comando **curl**.
``curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"``
### A ``-o`` opção especifica é o nome do arquivo no qual o pacote baixado será gravado. As opções no comando de exemplo a seguir gravam o arquivo baixado no diretório atual com o nome local awscliv2.zip.
### 3.4 - Descompacte o instalador. O comando de exemplo a seguir descompacta o pacote e cria um diretório nomeado `aws` abaixo do diretório atual. ``unzip awscliv2.zip``
### 3.5 - Execute o programa de instalação. O comando de instalação usa um arquivo chamado `install` no `aws` diretório recém-descompactado. Por padrão, todos os arquivos são instalados em `/usr/local/aws-cli`, e um link simbólico é criado em `/usr/local/bin`. O comando inclui `sudo` que concede permissões de gravação a esses diretórios. ``sudo ./aws/install``
### 3.6 - Para verificar se a **AWS CLI** está funcionando, digite o seguinte comando e pressione Enter. ``aws help`` O comando **help** deve exibir as informações de ajuda para a **AWS CLI**. No prompt:, pressione enter e depois `q` para sair.
### 3.7 - Na janela Credenciais , ao lado de **AWS CLI** , escolha Mostrar . Esta opção exibe as credenciais da **AWS CLI**, incluindo ``aws_access_key_id`` e ``aws_secret_access_key`` . Copie e cole essas duas chaves em um editor de texto para usar no próximo passo.


<p align="left">
    <img src="./Arquivos/Screenshot_5.jpg" alt="5" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_6.jpg" alt="6" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_7.jpg" alt="7" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_8.jpg" alt="8" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_9.jpg" alt="9" width="70%">
</p>


## 📝 Passo 4: Configurar a AWS CLI para se conectar à sua conta da AWS

### 4.1 - Retorne à janela do terminal. Digite o seguinte comando de configuração para a **AWS CLI** e pressione Enter: ``aws configure``

#### Nos prompts, insira as seguintes informações:

#### - Para o **AWS Access Key ID** , deixe em branco e pressione Enter.
#### - Para a **Chave de acesso secreta da AWS** , deixe em branco e pressione Enter.
#### - Para o **nome da região padrão** , digite `us-west-2`e pressione Enter.
#### - Para o **formato de saída padrão** , digite `json`e pressione Enter.
    
#### Depois que as informações são inseridas, os arquivos de credenciais apropriados são criados automaticamente.
### 4.2 - Para abrir o arquivo de credenciais, digite o comando ``sudo nano ~/.aws/credentials``
### 4.3 - Agora cole toda a seção copiada da janela Detalhes do passo 3.7 no arquivo.
### 4.4 - Pressione `ctrl + O` para salvar e pressione Enter para salvar o arquivo com o nome original. Pressione `ctrl + X` para sair do arquivo.
### 4.5 - Em seguida, você precisa encontrar o **ID da sua instância**. Abra o **Console de Gerenciamento da AWS** em uma nova aba.
### 4.6 - Na parte superior da página do console, na caixa de pesquisa (Pesquisar serviço) , digite **EC2** e escolha **EC2**.
### 4.7 - Na seção **Recursos** , escolha **Instâncias (em execução)**.
### 4.8 - Há uma instância chamada **Command Host** . Copie e cole o **ID da instância do Command Host** em um editor de texto para usar na próxima etapa.
### 4.9 - Retorne ao seu terminal e digite o seguinte comando abaixo. Antes de pressionar Enter, substitua ``<i-1234567890abcdefg>`` pelo **ID da instância** que você copiou na etapa anterior. Após ajustar o comando a seguir com o **ID da sua instância**, pressione Enter. Este comando descreve os atributos da instância.
``aws ec2 describe-instance-attribute --instance-id i-1234567890abcdefg --attribute instanceType``


<p align="left">
    <img src="./Arquivos/Screenshot_10.jpg" alt="10" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_11.jpg" alt="11" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_12.jpg" alt="12" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_13.jpg" alt="13" width="70%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_14.jpg" alt="14" width="70%">
</p>