##Transferências de zona

Transferências de zona tem como objetivo permitir que servidores DNS secundários possam atualizar suas informações baseados no servidor primário, mantendo assim o sincronismo entre as Zonas.

Nesse contexto, uma importante medida a ser tomada, é **realizar a restrição de quais servidores são autorizados a realizar a transferência de zona**, evitando ataques que possam captar informações a cerca da rede. É importante frisar que as restrições devem ser especificadas tanto no servidor primário como nos secundários. 

No BIND isso é feito através de especificações no arquivo named.conf, utilizando o **_"campo allow-transfer"_** e informando o IP dos servidores autorizados a realizar o processo de transferência de zona. 