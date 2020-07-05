Seguem as instruções para instalação da aplicação servidora Python/Django em servidor compartilhado da Hostgator.

# Requisitos básicos da instalação
1. As configurações são feitas com um usuário fornecido pela hospedagem (Hostgator), via cPanel e via terminal putty/ssh. O acesso via ssh deve ser solicitado ao suporte da hospedagem.
2. Na hostgator o acesso ssh roda dentro de um jailshell, por questões de segurança. Se o Jailshell não estiver habilitado, também deve ser solicitado ao suporte da hospedagem.
4. Os componentes/arquivos das aplicações devem ser instaladas no diretório "public_html/pasta_da_aplicacao".
5. No cPanel, a configuração do domínio ou subdomínio deve ter como diretório base a mesma pasta "public_html/pasta_da_aplicacao".

# Instruções para instalação

Obs.: As configurações a seguir são para o subdomínio **app.trisafe.com.br**, e servem como exemplo para configurar qualquer domínio ou subdomínio.

## 1. Configurações no CPanel
1.1 Acessar o link configuração de domínio ou subdomínio (acesso a subdomínios pode estar na área direita da página).<br/>
1.2 Para a criação de um subdomínio, informar o **nome_subdominio**.dominio.com.br. Exemplo: **app**.trisafe.com.br.<br/>
1.3 A pasta raiz deve ser "public_html/pasta_da_aplicacao". Exemplo: _public_html/app.trisafe.com.br_. A pasta correspondente é criada automaticamente, se não existir, e o DNS é configurado após adicionar um subdomínio, de forma automática.

## 2. Configurações no putty/ssh
###  2.1 Acessar a pasta _public_html/app.trisafe.com.br_.
 
 Obs 1.: para configurar o acesso ssh, deve se solicitada configuração ao suporte da hospedagem. Em seguida, deve ser configurado o cliente putty, na sua estação de trabalho, com as credenciais fornecidas.
 
###  2.1. Instalação básica do ambiente python/django:
 
O tutorial a seguir foi copiado da comunidade do Hostgator.
**Caminho de acesso**: www.hostgator.com.br -> rolar ao final da página -> Lab -> Frameworks-back-end -> Deploy-do-Django-2-2-em-Ambiente-Compartilhado.

**URL**: https://lab.hostgator.com.br/hc/pt-br/community/posts/360043842074-Deploy-do-Django-2-2-em-Ambiente-Compartilhado-

***

Neste breve tutorial tentarei detalhar de forma simples os procedimentos necessários para instalação e execução do Django 2.2 em nosso ambiente compartilhado.

 Inicialmente, para realizar a instalação você precisa ter acesso SSH habilitado em sua conta, caso ainda não tenha contate nosso suporte via chat e solicite a habilitação deste acesso em sua conta.

 Presumindo que já liberou o acesso a sua conta, acesse-a via SSH e execute os procedimentos abaixo.

**Ativando o Python na versão 3.5**
 Execute a linha de comando abaixo para ativar a versão 3.5 para instalação do Virtualenv.

 `python_enable_3.5`

 Execute o comando abaixo para checar a versão ativada.

 `python -V`
 Caso tudo tenha corrido bem, você verá algo como:
` Python 3.5.1`
 
**Instalando o _Virtualenv_**

 Agora iremos baixar o pacote mais recente do _virtualenv_ e instalá-lo para que possamos iniciar a instalação dos módulos necessários para execução do Django neste ambiente.

 Baixe o pacote executando o comando abaixo:

 `curl --location --output virtualenv.tar.gz https://github.com/pypa/virtualenv/tarball/16.7.9`

 Descompacte o pacote executando o comando abaixo:

 `tar -xvzf virtualenv.tar.gz`

 Execute o comando abaixo para criar o virtualenv em .venv

 `python pypa-virtualenv-34c62ba/virtualenv.py .venv`

 Ativando o virtualenv
 Execute o comando abaixo para ativar o virtualenv

 `source .venv/bin/activate`

 Ao executar o comando acima o "(.venv)" em seu terminal indicará que o virtualenv está ativado.

 Instalando os módulos necessários para a execução do Django
 Iremos instalar todos os modulos via pip, execute os comandos abaixo um a um.

 `pip install django==2.2a1`<br/>
 `pip install django-wsgi`<br/>
 `pip install flup`<br/>

 Você pode checar se tudo foi instalado corretamente com o comando abaixo:

 `pip freeze`
 
 A saída será algo como,

 Django==2.2a1<br/>
 django-wsgi==1.0b1<br/>
 flup==1.0.3<br/>
 pytz==2020.1<br/>
 six==1.10.0<br/>
 sqlparse==0.3.1<br/>
 WebOb==1.8.6<br/>

 Criando nosso projeto Django
 Execute o comando abaixo para criar seu primeiro projeto

 `django-admin startproject mydjango`

 Crie o arquivo _.htaccess_ com as configurações do Handler FCGI e com o redirecionamento para o arquivo _index.fcgi_ no diretório raiz de sua aplicação, com o seguinte conteúdo:

`AddHandler fcgid-script .fcgi`<br/>
`RewriteEngine On`<br/>
`RewriteCond %{REQUEST_FILENAME} !-f`<br/>
`RewriteRule ^(.*)$ index.fcgi/ [QSA,L]`

 Agora crie o arquivo _index.fcgi_ com o seguinte conteúdo:

`#!/usr/bin/scl enable rh-python35 -- /home/CONTA/public_html/app.trisafe.com.br/.venv/bin/python`

`import os, sys`

`from flup.server.fcgi import WSGIServer`<br/>
`from django.core.wsgi import get_wsgi_application`

`sys.path.insert(0, "/home/CONTA/public_html/app.trisafe.com.br/mydjango")`<br/>
`os.environ['DJANGO_SETTINGS_MODULE'] = "mydjango.settings"`

`WSGIServer(get_wsgi_application()).run()`
 
 Execute o comando abaixo para substituir os valores de "CONTA" para sua conta correta e já setar a permissão de execução para o arquivo.

 sed -i "s/CONTA/$(whoami)/g" index.fcgi && chmod +x index.fcgi

 Configure o domínio na diretiva ALLOWED_HOSTS presente no arquivo settings.py do Django editando o arquivo mydjango/mydjango/settings.py da seguinte forma:

 ALLOWED_HOSTS = ['localhost', 'app.trisafe.com.br']

 Testando sua aplicação
 Com o ambiente configurado e o deploy finalizado corretamente, será possível verificar a execução do arquivo index executando o comando abaixo:

 `./index.fcgi`

 O comando acima deverá retornar na tela do seu terminal o código de uma página HTML do Django

 Com o retorno do código, acesse o local onde configurou o ambiente Django e verifique o acesso:

 Por exemplo, se você o configurou em um subdiretório “site”, dentro do diretório public_html, acesse conforme abaixo:
 http://seudominio.com.br/index.fcgi

***


# 3. Configuração do banco de dados MySQL

A instalação do Python/Django, detalhada no item 2, não contempla as bibliotecas Python para conexão com o banco de dados MySQL. As permissões do usuário fornecido pela Hostgator também não permitem instalar essas bibliotecas. Dessa forma, é necessário solicitar ao suporte, via chamado (não via chat), a instalação do _mysqlclient_ e suas dependências.

A seguir está um exemplo de solicitação via chamado.

***
Prezados,

Após realizar a instalação do Python/Django, não foi possível prosseguir com a configuração das tabelas da aplicação no banco de dados MySql.

Devido às permissões do usuário da minha conta, não foi possível instalar a biblioteca do Python "mysqlclient", necessária para acessar o banco de dados MySql e criar as tabelas da aplicação.

Por isso, solicito a instalação da biblioteca "mysqlclient", conforme os seguintes requisitos:<br/>
1. Versão do Python: 3.5.1. (comando `python_enable_3.5`).<br/>
2. Pasta da instalação: "CONTA/public_html/app.trisafe.com.br".<br/>

De acordo com a documentação do site oficial, _https://pypi.org/project/mysqlclient/_, são necessários os seguintes passos para instalar o mysqlclient:<br/>
3. `sudo yum install python-devel` - (instala o gcc e outras dependências).<br/>
4. `sudo yum install mysql-devel` - (instala dependências).<br/>
5. `pip install mysqlclient` - (deve ser executado com o venv ativo, para instalar o mysqlclient).<br/>

No aguardo.
Desde já, agradeço.
***


A seguir está um exemplo da resposta.


***
Olá boa tarde!

Por gentileza, faça um novo teste

(.venv) meula243@meular.poa.br [/home/meula243/public_html/app.trisafe.com.br]# pip freeze<br/>
Django==2.2a1<br/>
django-wsgi==1.0b1<br/>
flup==1.0.3<br/>
mysqlclient==1.4.6<br/>
pytz==2020.1<br/>
six==1.10.0<br/>
sqlparse==0.3.1<br/>
WebOb==1.8.6<br/>

Conte conosco.

HostGator<br/>
Advanced Support Analyst II
***

## 3.1 Criação das tabelas no banco de dados
`cd ~/public_html/app.trisafe.com.br/mydjango`<br/>
`python manage.py migrate`

Importante: se ocorrer erro de codificação de caracteres, semelhante a "_unicodeencodeerror: 'ascii' codec can't encode character '\u2026' in position 36: ordinal not in range(128)_", devem ser editados os arquivos com erro, conforme segue:

Ir até a linha onde ocorreu o erro e apagar os caracteres inválidos no seguinte arquivo:

`vi /home2/meula243/public_html/app.trisafe.com.br/.venv/lib/python3.5/site-packages/django/core/management/base.py`

Ir até a linha onde ocorreu o erro e adicionar _.encode()_ após a variavel de parâmetro _message_:

`vi /home2/meula243/public_html/app.trisafe.com.br/.venv/lib/python3.5/site-packages/django/contrib/auth/management/commands/createsuperuser.py`

# 4. Backup do aplicativo

## Para fazer o backup

Executar os seguintes comandos.

`python_enable_3.5`<br/>
`cd ~/public_html/app.trisafe.com.br/`

Copiar as pastas e arquivos comuns da pasta atual para a pasta de backup:

`cp -R * ../app.trisafe.com.br_backup/`

Copiar os links simbólicos, conforme este exemplo:

`cp -d .venv/lib64 ../app.trisafe.com.br_backup/.venv/`

Copiar os diretórios e arquivos ocultos, conforme este exemplo:

`cp -R .well-known/ ../app.trisafe.com.br_backup/`

Criar o zip:

`zip --symlinks -r app_trisafe_com_br.zip ../app.trisafe.com.br`

## Para recuperar o backup

Acessar o cPanel -> File Manager
Abrir a pasta public_html/ e fazer upload do arquivo app_trisafe_com_br_venv_base.zip.
Após finalizado o upload, fazer o que segue.

Acessar o terminal putty/ssh

Executar os comandos:

`python_enable_3.5`<br/>
`cd ~/public_html`<br/>
`unzip app_trisafe_com_br_venv_base.zip`<br/>