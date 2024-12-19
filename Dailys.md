# :calendar: Registro de Dailys realizadas durante o projeto e 

## Daily - 09/12/2024 - 10h30
Ajustes definidos:
* Adicionar botão HOME nas páginas;
* Alterar o campo idade para data de nascimento nos formulários;
* Inserir campo de filtro no protótipo da página de cadastrados;
* Utilizar Java 21 para o backend.

Tarefas adicionais (dependendo do tempo das primeiras sprints):
* Implementar campo de filtragem por bairro;
* Criar uma página específica para cada ajudante (contendo foto, descrição, região, número de ajudas, etc.).

## Daily - 10/12/2024 - 10h30
Discussões e Alinhamentos:
* Comunicadas as dificuldades do Front (CSS) e do Back (banco de dados).
* Vitória (responsável pelo Front) ficou encarregada de criar a classe e o repositório dos Ajudados, conforme issue #13 (Back).
* Status Geral:
* Seguir o planejamento definido.

## Daily - 11/12/2024 - 10h30
Decisões tomadas:

* O Frontend focará na implementação das páginas, impossibilitando, por ora, a implementação do backend.
* O Backend finalizará as atividades previstas, investigará sobre API de imagens e ajudará na integração no momento necessário.
* Status Geral:
* Seguir o planejamento definido.

## Daily - 12/12/2024 - 10h30
Alinhamentos:
* As funcionalidades do Back não precisarão ser necessariamente integradas no Front, devido ao prazo de entrega.
* Definido o comportamento esperado para a função de importar imagens no backend.
* O Front alimentará o banco de dados próprio para implementar a página de Cadastrados por completo e realizará ajustes na Home Page.

## Daily - 13/12/2024 - 10h30
Decisões tomadas:

* O Back e o Front serão apresentados de forma "individual", onde cada responsável apresentará sua respectiva parte.
* O Backend fará o merge da sua branch para facilitar o trabalho do Front.
* O Frontend fará o merge do MVP pronto e realizará ajustes finos, se possível.

_Nota:_
_Na aula de 13/12, o prazo para entrega foi prorrogado de 16/12 para as 12h do dia 19/12. Assim, foi definido:_

* 16/12: Finalização do MPV do projeto.
* 17/12 e 18/12: Implementação de ajustes finos no Front.

## Daily - 16/12/2024 - 10h30
Próximos passos alinhados:

* Os dias extras serão utilizados para testes e implementações "plus".

Tarefas do Backend:
* Informar na Wiki as referências utilizadas.
* Verificar a possibilidade de criar relacionamentos para perfis de usuário.

Tarefas do Frontend:
* Inserir um botão de contato na página de cadastrados (/registered).
* Criar uma página de perfil para usuários, relacionada ao botão de contato.

## Daily - 17/12/2024 - 10h30
Alinhamentos realizados:

* Definidos os procedimentos para apresentação do projeto.
* O Backend implementará POST e PUT no Front, conforme issue #10.
* Solicitada a alteração do parâmetro dob para birthDate no campo de data de nascimento, para alinhamento entre Front e Back.
* O Front criará novos campos na página Register e EditRegistration para sincronizar com o banco de dados.

## Daily - 18/12/2024 - 10h30
Tarefas do Frontend:
* Ajustar css do /register para quando aparece as mensagens de erro

Tarefas do Backend:
* Puxar imagem do /register pro banco de dados
* Inserir PUT no edit-registratio


## Daily - 19/12/2024 - 09h30
Verificações e tarefas finais:

* Confirmado que todas as páginas realizam GET/POST/PUT conforme necessário.

Tarefas do Frontend (manhã):
* Na RegisteredPage:
* Inserir campo de radios para "available" (sim ou não);
* Ajustar imagens, filtro de cidade e filtro padrão de usuário helper.
* Documentar esta Daily na Wiki.
* Na LoginPage:
* Ajustar o link de redirecionamento para ProfilePage.
* Excluir imagens e arquivos desnecessários criados durante a configuração inicial.

Tarefas do Frontend (tarde):
* Finalizar a apresentação.

Tarefas do Backend (manhã):
* Criar o README do backend.
* Finalizar o Diagrama UML.
* Alterar o Head.

## :calendar: Retrospectiva Final - 19/12 - 10h00
A dupla constatou que o projeto teve um bom início, com uma estrutura bem planejada. No entanto, com o passar dos dias, surgiram situações que poderiam ter sido melhor implementadas, como, por exemplo, a utilização do Swagger desde o início. Isso teria facilitado significativamente a relação entre o frontend e o backend.

### :seedling: Desafios e Aprendizados
Sendo o primeiro projeto em grupo de ambos os participantes, percebemos a falta de instruções quanto ao funcionamento de um projeto de forma geral. Durante o processo, fomos aprendendo na prática aspectos essenciais, como:

* Estruturação de um projeto
* Utilização de branches
* Lidar com conflitos no Git

Ainda assim, a experiência foi extremamente válida, pois possibilitou aprender na prática conceitos que, até então, eram apenas teóricos.

### :bulb: O que faríamos diferente?
Hoje, faríamos algumas coisas de maneira diferente desde o início, como:

Organização das branches: Em vez de dividir o projeto apenas em frontend e backend, optaríamos por branches específicas para cada funcionalidade. Exemplo:
* Branch para a homepage
* Branch para a página de login
* Branch para funcionalidades específicas

### :speech_balloon: Comunicação e Trabalho em Equipe
Durante todo o projeto, mantivemos uma boa comunicação:

* Realizamos dailys diariamente pela manhã.
* Mantivemos contato constante durante o dia via chat.

Ambos os participantes puderam se aprofundar em áreas com as quais não tinham tanta afinidade:

* O responsável pelo backend implementou algumas funcionalidades no frontend.
* O responsável pelo frontend contribuiu com melhorias no backend.
* Além disso, o aprendizado foi contínuo no que diz respeito a banco de dados, onde percebemos que cada um identificava necessidades diferentes que precisavam ser compreendidas e implementadas.

### :warning: Expectativas vs Realidade
No início do projeto, subestimamos sua complexidade. Confiamos muito em nossos conhecimentos técnicos de programação, mas não levamos em conta o quão desafiador é tocar um projeto do início ao fim. O desenvolvimento envolve muito mais do que apenas programar.

### :dart: Funcionalidades desejadas para o futuro
Embora o MVP tenha sido implementado, gostaríamos de ter incluído as seguintes melhorias:

* Associação entre "ajudante" e "ajudado", permitindo "matches" baseados nos dias de necessidade e disponibilidade.
* Autenticação real de usuários.
* Refatoração do código para otimização.
* Responsividade nas telas, implementada com media queries.

### :trophy: Conclusão
Com o encerramento do projeto, nos sentimos muito gratos pela oportunidade de aprender tanto e de ter realizado tantas implementações. Foi um grande aprendizado, não apenas em termos técnicos, mas também em organização, comunicação e trabalho em equipe.



