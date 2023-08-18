
# Comandos Básicos do Git

Este é um guia rápido dos comandos básicos do Git para começar a trabalhar com controle de versão.

## Como Instalar o Git:

### Windows

1.  Faça o download do instalador no site oficial do Git: [Download do Git para Windows](https://git-scm.com/download/win).
2.  Execute o instalador baixado.
3.  Siga as instruções do instalador, aceitando as configurações padrão, a menos que você tenha um motivo específico para alterá-las.
4.  Após a instalação, abra o Git Bash ou o Git GUI para começar a usar o Git.

### Linux

-   No Ubuntu e distribuições baseadas em Debian, você pode instalar o Git usando o gerenciador de pacotes APT com o seguinte comando:
    
    bashCopy code
    
    `sudo apt update
    sudo apt install git` 
    
-   No Fedora, use o gerenciador de pacotes DNF:
    
    bashCopy code
    
    `sudo dnf install git` 
    

### macOS

-   No macOS, o Git geralmente já está instalado. Você pode verificar digitando o seguinte comando no Terminal:
    
    bashCopy code
    
    `git --version` 
    
    Se o Git não estiver instalado, você receberá uma mensagem para instalá-lo.
    

## Comandos Básicos do Git:

1.  `git init`: Inicializa um novo repositório Git no diretório local.
2.  `git clone [URL]`: Clona um repositório existente para o seu computador.
3.  `git add [arquivo(s)]`: Adiciona arquivos ao index para prepará-los para o commit.
4.  `git commit -m "mensagem"`: Cria um novo commit com as alterações preparadas.
5.  `git status`: Mostra o status atual do repositório.
6.  `git diff`: Exibe diferenças entre o diretório de trabalho e o index.
7.  `git log`: Mostra o histórico de commits.
8.  `git pull`: Puxa as alterações do repositório remoto.
9.  `git push`: Envia os commits locais para o repositório remoto.
10.  `git branch`: Lista as branches presentes no repositório.
11.  `git checkout [branch]`: Alterna para uma branch específica.
12.  `git merge [branch]`: Combina as alterações de uma branch com a atual.
13.  `git remote add [nome] [URL]`: Adiciona um repositório remoto.
14.  `git remote -v`: Mostra os repositórios remotos configurados.
15.  `git rm [arquivo(s)]`: Remove arquivos do repositório e do index.
16.  `git stash`: Guarda temporariamente as alterações não commitadas.
17.  `git reset [arquivo(s)]`: Remove arquivos do index.

Lembre-se de consultar a documentação oficial do Git ou outros recursos para aprender mais sobre cada comando e suas opções.