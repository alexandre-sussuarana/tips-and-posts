
# Como Criar Atalhos Personalizados no Menu de Aplicativos do Fedora (Exemplo: Tor Browser)

Este guia documenta o processo para adicionar programas portáteis, scripts ou comandos personalizados ao menu de aplicativos do Fedora (GNOME) criando arquivos .desktop manualmente.
Como exemplo prático, configuramos um atalho para iniciar o Tor Browser sem a necessidade de navegar até a pasta dele pelo terminal a cada execução.

## Pré-requisitos

• Sistema operacional Fedora Linux (ou qualquer distribuição baseada em padrões Freedesktop/GNOME).
• Pasta do programa portátil já extraída no sistema (neste exemplo, utilizaremos ~/Downloads/tor-browser).

## Passo 1: Criar o arquivo de entrada (.desktop)

Os atalhos de aplicativos locais do usuário ficam armazenados no diretório ~/.local/share/applications/.
Abra o terminal e crie um novo arquivo chamado tor-browser.desktop:

```bash
nano ~/.local/share/applications/tor-browser.desktop
```
## Passo 2: Configurar os parâmetros do atalho

Cole a estrutura abaixo dentro do arquivo. Atenção: substitua SEU_USUARIO pelo seu nome de usuário real no sistema (você pode descobri-lo executando o comando whoami no terminal).
```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Tor Browser
Comment=Navegador anônimo Tor
Exec=bash -c "cd /home/SEU_USUARIO/Downloads/tor-browser && ./start-tor-browser.desktop"
Icon=/home/SEU_USUARIO/Downloads/tor-browser/Browser/browser/chrome/icons/default/default128.png
Terminal=false
Categories=Network;WebBrowser;
```

Entendendo cada linha do arquivo:

• `[Desktop Entry]`: Cabeçalho obrigatório que identifica o arquivo como um lançador de aplicativo padrão no Linux.
• `Type=Application`: Informa ao sistema que este atalho executa um programa.
• `Name`=: O nome que será exibido na busca de atividades e na grade de aplicativos do sistema.
• `Comment`=: Breve descrição exibida ao passar o mouse sobre o ícone (em alguns ambientes gráficos).
• `Exec`=: O comando exato que será rodado em segundo plano:
	• Utilizamos bash -c "..." para invocar o interpretador de comandos.
	• O operador && encadeia duas ações: primeiro entra no diretório (cd ...) e, somente se conseguir entrar, executa o iniciador (./start-tor-browser.desktop).
	• Nota: Em arquivos .desktop, o atalho ~ (til) para a pasta pessoal nem sempre é expandido corretamente pelo ambiente gráfico. Sempre utilize o caminho absoluto (/home/seu_usuario/...).
• `Icon`=: Caminho absoluto para a imagem do ícone. Apontamos diretamente para o ícone oficial de alta resolução incluído nos arquivos extraídos do Tor.
• `Terminal=false`: Define que o programa não precisa de uma janela de terminal aberta para rodar. (Caso queira criar um atalho para uma função interativa do ~/.bashrc, altere para true e use bash -ic "sua_funcao; exec bash").
• `Categories`=: Define em qual categoria o programa será agrupado em menus tradicionais.

## Passo 3: Salvar e aplicar permissões

1. No editor nano, salve o arquivo pressionando Ctrl + O, confirme com Enter e saia com Ctrl + X.
2. Conceda permissão de execução ao arquivo para que o sistema o reconheça como um lançador válido:
```bash
chmod +x ~/.local/share/applications/tor-browser.desktop
```
3. (Opcional) Atualize o banco de dados de atalhos do ambiente gráfico caso o ícone não apareça imediatamente na busca:
```bash
update-desktop-database ~/.local/share/applications/
```

Este comando `update-desktop-database` nem sempre atualiza o atalho criado. Tive melhor resultado fazendo logout e login na minha conta para testar o atalho. 