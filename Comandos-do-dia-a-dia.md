
**Comandos do dia a dia**

[Top 10 Commonly Used Git Commands](https://infotechys.com/top-10-commonly-used-git-commands/) <br>
[Git Cheat Sheet – 50 Git Commands You Should Know](https://www.freecodecamp.org/news/git-cheat-sheet/?utm_source=www.techopsexamples.com&utm_medium=newsletter&utm_campaign=function-as-a-service-faas&_bhlid=75d2c1afdf3bcb9eb4020dd3e02426202f734b57) <br>
[Comandos Git: uma lista dos mais usados para simplificar seu trabalho](https://www.hostinger.com.br/tutoriais/comandos-git?utm_campaign=Generic-Tutorials-DSA|NT:Se|LO:BR-t3&utm_medium=ppc&gad_source=1&gbraid=0AAAAADMy-hYFDZXlxVc7l864MKfXvZL75&gclid=Cj0KCQjwoNzABhDbARIsALfY8VPH4xEI6pGhBXJQvgGr7qZCAJdRRrdolPttA09H-_IYxdJxl_ZfO-waArQWEALw_wcB) <br>

Obs: <br>
- Os comandos dever ser digitados sem o $ <br>
- Substitua as informações dentro de colchetes [?????] pelas do seu sistema.
- O [?????] também é usada para informar que Enter precisa ser pressionado <br>
após um comando.

Andameento:
- Aula: Enviando um projeto local para o Github - OK <br>

**Exibir a versão do Git**<br>
$ git version <br>

**Adicionar um nome ao Git** <br>
$ git config --global user.name <br>

**Adicionar um e-mail ao Git** <br>
$ git config --global user.email  <br>

**Limpar a tela do terminal** <br>
$ clear <br>

**Exibir nome e e-mail associado ao Git** <br>

$ git config user.name  <br>
$ git config user.email  <br>

**Exibir editor padrão associado ao Git** <br>
$ git config core.editor <br>

**Setar um editor padrão ao Git** <br>
$ git config --global core.editor ["Caminho do executável do editor"] <br>

**Abrir o Editor padrão associado ao Git** <br>
$ code <br>
$ git commit <br>

**Mudar o diretório de trabalho** <br>
cd /[letra do diretório]

**Criar um diretório** <br>
mkdir [Nome da pasta ou diretório] <br>

**Criar um arquivo** <br>
$ touch [nome do arquivo] <br>

**Criar um diretório com um arquivo dentro** <br>
$ touch [nome do diretório] / [nome do arquivo] <br>

**Criar um repositório local** <br>
$ git init

**Exibir os itens do projetos**<br>
$ ls <br>

**Exibir itens ocultos do projetos** <br>
$ ls -a 

**Verificar status dos arquivos** <br>
$ git status <br>

**Adicionar arquivos ao git**

- Adicionar um arquivo especifico para o container<br>
  $ git add [nome do arquivo] <br>

- Adicionar todos os arquivos para o container <br>
  $ git add * <br>

**Adiconar o arquivo ao git** <br>
  $ git commit -m "[Seu comentário]"

**Exibir o log básico de commit** <br>
$ git log <br>

**Exibir o log básico de commit com a identificação abreviada** <br>
$ git log --oneline <br>

**Exibir gráfico de Commit** <br>
$ git log --graph <br>

**Exibir gráfico de Commit detalhado** <br>
$ git log --graph --all<br>

**Exibir gráfico de Commit com todos os ramos** <br>
$ git log --oneline --graph --all<br>

**Exibir os ramos do projeto atual** <br>
$ git branch <br>

**Voltando a versão de um documento usando o identificador** <br>
$ git checkout [Identificador] <br>

**Voltar ao ramo padrão Master** <br>
$ git checkout master <br>

**Exibir as ultimas mudanças realizadas nos documentos** <br>
$ git diff <br>

**Desfazer alterações em um documento** <br>
$ git checkout [Nome do documento] <br>

**Remover o documento do container** <br>
$ git reset [nome do documento] <br>

**Removendo um commit** <br>
$ git reset --hard [identificador] <br>

**Criar um novo ramo** <br>
$ git checkout -b [Nome do ramo] <br>

**Realizar a fusão de dois ramos** <br>
Obs: é necessário está no ramo Master <br>
$ git marge [Nome do ramo para fundir ao master] <br>

**Ver informaões do diretorio remoto** <br>
$ git remote <br>












