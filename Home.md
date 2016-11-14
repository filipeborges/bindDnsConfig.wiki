Bem-vindo a bindDnsConfig wiki!

#Redundância de Servidores

No processo de registro de um domínio, normalmente, é necessário que se informe o endereço de pelo menos dois servidores DNS, um primário e um secundário. Isso é necessário para se obter redundância, dessa forma, em situações onde o servidor primário esteja fora do ar ou com problemas para responder, o servidor secundário passa a atuar no processo. 

Ao se configurar manualmente servidores DNS, o arquivo de configuração do domínio possui campos importantes referentes a interação entre o servidor primário e secundário. 

(Para detalhes do processo de configuração visitar: https://github.com/filipeborges/bindDnsConfig/blob/master/README.md)

1. Valor numerico que deve ser incrementado a cada vez que este arquivo for alterado. O servidor secundário utilizar esse valor para saber quando deve realizar uma atualização afim de manter o sincronismo com servidor primário.
2. Tempo que o servidor secundario deve esperar até perguntar ao servidor primario se houve alteração no arquivo da zona.
3. Tempo que o servidor secundario ira esperar pela resposta do servidor primario, ate reenviar uma nova requisição.
4. Tempo que o servidor secundario ira esperar pela resposta do reenvio de requisicao ao servidor primario. Caso este tempo estoure, o servidor secundario para de responder como autoridade para a zona.
5. Tempo TTL para cache das informacoes da zona por outros servidores de nome.





