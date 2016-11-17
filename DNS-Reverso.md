Servidores DNS, comumente, são utilizados na tradução de nomes em endereços de IP, no entanto eles também permitem que se descubra o nome associado a um IP, isso é denominado DNS reverso, e permite a identificação do domínio de origem de um endereço IP. Com o DNS reverso podemos mapear um conjunto de IPs de hosts dentro de uma rede IP de 24 bits (xxx.xxx.xxx.xxx/24) para um conjundo de nomes de domínio. Por exemplo, se temos uma rede 192.168.0.xxx/24, podemos criar uma entrada para cada IP de host, na zona reversa, de forma que todos os hosts possuam um nome de domínio associado ao IP. A má configuração do DNS reverso pode resultar em problemas, como a negação de acesso por sites para endereços sem DNS reverso ou com o reverso incorreto. Dessa forma é importante manter atualizado o DNS reverso de endereços que estejam sob responsabilidade do administrador daquela rede. 

O DNS reverso opera sobre o DNS convencional, por conta disso os projetistas de DNS tiveram que criar um domínio especial reservado dentro do espaço de domínios, chamado de **in-addr.arpa** para IPv4 e **ip6.arpa** para IPv6. Em um nome de domínio, a parte mais a esquerda do nome é a parte mais específica e a parte mais a direita é a mais abrangente. Já em um endereço IP a parte mais específica é a mais a direita e a mais abrangente é a mais a esquerda, ou seja, ao contrário do nome de domínio. Por conta disso, o IP da rede na declaração da zona deve ser invertido, de forma a casar com a especificidade do nome de domínio. Por exemplo, se temos a rede 192.168.0.xxx/24, na declaração da zona os octetos do IP relacionado a rede seriam invertidos: 0.168.192.

Toda rede sendo mapeada em uma zona reversa deve fazer parte do domínio in-addr.arpa. Caso desejassemos criar uma zona reversa para todos os IPs dentro da rede 192.168.0.xxx/24, a zona reversa deveria ser declarada da seguinte forma: "0.168.192.in-addr.arpa". A figura abaixo ilustra como esta hierarquia dentro da zona reversa funciona. 

![in-addr-arpa-hierarchy](https://github.com/filipeborges/bindDnsConfig/blob/master/Assets/in_addr_arpa.png)
                          Figura 1. Mapeamento reverso IN-ADDR.ARPA

Com o IP invertido podemos ler o nome de domínio da esquera para a direita, o que mostra que no caso da zona "0.168.192.in-addr.arpa", "192" seria um subdomínio de "in-addr", "168" seria um subdomínio de "192", "0" seria um subdomínio de "168", e os IPs dos Hosts da rede seriam subdomínios de "0", o que esta implicitamente representado na figura acima.

Uma zona reversa possui a configuração quase que idêntica a uma zona convencional, a diferença é que a zona reversa basicamente irá conter registros de recurso PTR, que apontam um nome de domínio para um endereço IP. Considerando que tenhamos declarado a zona reversa como "0.168.192.in-addr.arpa" e considerando que um dos registros de recurso desta zona seja o seguinte:

74             IN      PTR host1.exemplo.com.

Uma consulta reversa ao IP 192.168.0.74 no servidor de DNS iria retorna o nome host1.exemplo.com, ou seja, o nome que atribuímos a este host dentro da rede.

Geralmente o provedor de internet que fornece um IP público a um cliente se encarrega de criar uma zona reversa para o IP em questão, porém caso estejamos administrando um conjunto de IPs internos dentro de uma organização ou um conjunto de IPs públicos, é importante que criemos essa zona reversa no servidor de DNS local ou público respectivamente, de forma a promover o mapeamento destes IPs em nomes de domínios e evitar possíveis problemas.
