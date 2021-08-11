# Descrição do sistema e nome do sistema
    _Taskener_ é um aplicativo com o objetivo de melhorar a coordenação de funcionários de uma empresa, permitindo que estes 
criem chamados para resolver problemas.

# Business Case Simplificado
    Dentro do ambiente empresarial, é necessário que os funcionários tenham uma boa coordenação entre si para que os objetivos 
e metas da empresa sejam cumpridos, alcançando resultados sempre melhores. Assim sendo, torna-se necessária a implementação de 
uma ferramenta que permita aos funcionários se coordenarem e cooperarem da melhor forma possível, pois em boa parte dos casos 
muito tempo é gasto com falhas de comunicação e falta de otimização. Seguindo esta ideia, o _Taskener_ oferece uma forma simples, 
porém poderosa, para que as equipes se coordenem rapidamente e possam investir a maior parte do seu tempo no que realmente será 
produtivo. Para isto, o _Taskener_ torna a criação e visualização de chamados a mais prática possível, automatizando notificações, 
além de também funcionar como uma lista de afazeres diária, tudo para otimizar o tempo dos usuários e torná-los mais produtivos.

# Processo de Negócio Principal
    Primeiro, o usuário administrador deve cadastrar os usuários (funcionários e/ou outros admin.) e suas respectivas equipes. Ao 
realizar o "sign in" no aplicativo, um usuário é capaz de visualizar na tela principal os últimos chamados lançados, além da opção 
de criar um novo chamado. Ao tocar/clicar no ícone "detalhes" de um chamado, o usuário é guiado à uma tela com todas as informações 
pertinentes, descritas pelo criador do chamado, além das opções de "aderir" e "comentar". Ao aderir à um chamado, o usuário passará 
a receber notificações (personalizáveis) sobre este chamado, como proximidade do prazo limite, e estará efetivamente integrado 
àquele chamado.

    Na parte de calendário do aplicativo, é possível visualizar de forma rápida e prática os prazos de chamados que o usuário 
aderiu (que decidiu se integrar), com informações úteis como data e hora. Além disto, ao tocar/clicar em um dia específico, o 
usuário poderá visualizar, de forma prática, todos os chamados que ele aderiu e que possuem como prazo limite aquele dia.

# Entidades

* Usuário
* Calendário
* Chamado
* Notificação

# Casos de Uso

* Efetuar Login
* Manter Cadastro (Create, Read, Update, Delete)
* Manter Chamado (Create, Read, Update, Delete)
* Integrar Chamado
* Comentar Chamado
* Visualizar Calendário
* Visualizar Notificação
* Personalizar Notificação
* Visualizar Perfil de Usuário
* Visualizar Lista de Usuários

# Diagrama de Casos de Uso

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/a7e455518e024c18dcf55e775ffab32936cdf370/prototipo/usecase.png)

# Telas do Protótipo

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Login%20(1).jpg)

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Main.jpg)

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Chamado_detalhes.jpg)

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Chamado_detalhes_ades%C3%B5es.jpg)

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Chamado_detalhes_perfil.jpg)

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Chamado_detalhes_salvo.jpg)

![](https://github.com/dsm-cefet-rj/trabalho2021-1-grupo-10/blob/7cee5a621cac61170acfaaea4e9aabe97ad22bba/prototipo/Chamado_detalhes_salvo%20(1).jpg)