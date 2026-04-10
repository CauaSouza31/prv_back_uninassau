 Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
   git init cria um novo repositório vazio localmente
   git clone copia um repositório existente para o computador local
2. O que faz o comando `git status`?
 Mostra o estado atual do repositório, incluindo arquivos modificados ou adicionados
3. Para que serve o `git add` antes do `git commit`?
adiciona as alterações feita no repositorio
4. Qual a diferença entre `git pull` e `git fetch`?
git fetch baixa as alterações do repositório remoto sem integrá-las ao branch
git pull baixa e já integra as alterações no branch
5. O que é um branch e por que ele é usado?
Um branch é uma linha independente de desenvolvimento
6. O que é um Pull Request no GitHub?
É um recurso do GitHub que permite solicitar a revisão e integração das alterações de um branch em outro
7. Explique a diferença entre branch de origem e branch de destino em um PR.
origem é a branch que contém as suas alterações feitas
destino é a branch que vai receber as alterações
8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
Ocorre conflito e vai ter que arrumar manualmente
9. Para que serve o arquivo `.gitignore`?
 Ele especifica quais arquivos ou pastas o Git deve ignorar
10. Qual é a função do `README.md` em um projeto?
É o arquivo de documentação principal do projeto