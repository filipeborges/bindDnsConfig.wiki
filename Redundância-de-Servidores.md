#Redundância de Servidores

No processo de registro de um domínio, normalmente, é necessário que se informe o endereço de pelo menos dois servidores DNS, um primário e um secundário. Isso é necessário para se obter redundância, dessa forma, em situações onde o servidor primário esteja fora do ar ou com problemas para responder, o servidor secundário passa a atuar no processo. 

Ao se configurar manualmente servidores DNS, o arquivo de configuração do domínio possui campos importantes referentes a interação entre o servidor primário e secundário. 

(Para detalhes do processo de configuração visitar: https://github.com/filipeborges/bindDnsConfig/blob/master/README.md)

1. Valor numerico que deve ser incrementado a cada vez que este arquivo for alterado. O servidor secundário utilizar esse valor para saber quando deve realizar uma atualização afim de manter o sincronismo com servidor primário.
2. Tempo que o servidor secundario deve esperar até perguntar ao servidor primario se houve alteração no arquivo da zona.
3. Tempo que o servidor secundario ira esperar pela resposta do servidor primario, ate reenviar uma nova requisição.
4. Tempo que o servidor secundario ira esperar pela resposta do reenvio de requisicao ao servidor primario. Caso este tempo estoure, o servidor secundario para de responder como autoridade para a zona.
5. Tempo TTL para cache das informacoes da zona por outros servidores de nome.

##Observações:

###Alocação de DNS primário e secundário em um mesmo servidor

É possível realizar a configuração de um DNS primário e secundário em um mesmo servidor dedicado, contanto que ele disponibilize dois ou mais endereços de IP. 

Nesse cenário é importante frisar que ao se fazer isso os efeitos de redundância serão perdidos, de modo que caso o servidor primário de DNS esteja fora do ar, automaticamente o servidor secundário também não poderá responder.

É preciso analisar as dimensões da aplicação e as limitações relacionadas a hospedagem da aplicação, elas serão determinantes para se definir a melhor estratégia para implementação dos servidores primário e secundário de DNS.

[Fonte de Referência](https://www.inf.ufes.br/~zegonc/material/Redes_de_Computadores/DNS%20-%20Configurando%20o%20DNS%20no%20Muque%20(parte%201).pdf)