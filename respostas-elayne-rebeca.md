## Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
O `git init` é comando utiizado para cria um repositório do zero em uma pasta vazia no computador.
Enquanto o `git clone` é uma cópia baixada de um repositório que já existe para a máquina.

2. O que faz o comando `git status`?
Ele é como um "painel de controle". Mostra quais arquivos foram modificados, quais estão prontos para o commit e em qual branch você está trabalhando no momento.

3. Para que serve o `git add` antes do `git commit`?
O `git add` coloca os arquivos em uma área temporária, chamada Staging Area. Serve para selecionar exatamente quais mudanças quer incluir no seu próximo "pacote" de salvamento (o `git commit`), em vez de salvar tudo de uma vez sem critério.

4. Qual a diferença entre `git pull` e `git fetch`?
O `git fetch` consulta o repositório remoto e baixa as referências e objetos novos, mas não altera meu código de trabalho. É uma operação segura para verificar atualizações.
Enquanto o `git pull` executa o fetch e, imediatamente, tenta realizar um merge das alterações remotas na minha branch local.

5. O que é um branch e por que ele é usado?
Um branch é um ponteiro móvel para um commit, representando uma linha de desenvolvimento independente.
É utilizado para isolar o desenvolvimento de novas features, correções de bugs (hotfixes) ou experimentos, garantindo a integridade do código em produção (geralmente na main).

6. O que é um Pull Request no GitHub?
É um mecanismo de colaboração do GitHub onde um desenvolvedor solicita que suas alterações sejam integradas a um repositório oficial. Ele facilita a revisão de código e a discussão técnica antes da fusão definitiva dos dados.

7. Explique a diferença entre branch de origem e branch de destino em um PR.
A branch de origem é a que contém as novas implementações que são desejadas enviar.
A branch de destino é o branch consolidado que receberá as novas implementações após a aprovação do PR.

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
Isso gera um Conflito de Merge. O Git não sabe qual versão escolher e para o processo, pedindo para que o desenvolvedor decida manualmente qual código deve ficar.

9. Para que serve o arquivo `.gitignore`?
Um arquivo de configuração que instrui o Git sobre quais arquivos ou padrões de diretórios devem ser deliberadamente ignorados, evitando o versionamento de arquivos sensíveis ou dependências externas.

10. Qual é a função do `README.md` em um projeto?
O `README.md` é o documento principal de documentação de um projeto. Escrito em Markdown, tem como função fornecer uma visão geral, instruções de instalação, requisitos de sistema, guias de uso e informações sobre contribuição, servindo como o ponto de entrada para qualquer novo colaborador.