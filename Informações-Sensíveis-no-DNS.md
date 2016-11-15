Servidores DNS disponibilizam registros de recursos que armazenam informações a cerca dos nomes de domínio, tais como HINFO, TXT e WKS. Estes registros são auxiliam na manutenção da rede, no entanto são desnecessários para o correto funcionamento do processo de resolução de nomes.

Informações relacionadas a configuração de sistemas na sua rede são informações sensíveis, pois podem ser utilizadas em ataques com intuito de comprometer o funcionamento desses sistemas (ajudando-o a identificar máquinas com sistemas que possuam vulnerabilidades conhecidas, por exemplo), dessa forma é recomendável que essas informações não sejam registradas no DNS.


Caso esses registros venham a ser utilizados, deve-se garantir que essas informações não estejam disponíveis para usuários externos à rede. Isso é feito com utilização de servidores DNS inacessíveis externamente, ou através do BIND 9 fazendo o uso adequado de visões.

Servidores DNS podem ainda fornecer um registro com a versão do serviço de DNS em execução, que pode ser utilizado para se obter a vulnerabilidade do serviço a um tipo de ataque. No BIND esta informação é obtida através de consultas do tipo "version.bind". Nesse contexto, é importante verificar os seguintes aspectos:

1. Bloquear toda e qualquer consulta desta natureza, originada na rede interna ou externa;
2. Permitir que este tipo de consulta seja realizada apenas partindo da rede interna ou de IPs específicos, como da máquina do administrador ou do próprio servidor de DNS (localhost);
3. Alterar o conteúdo da string enviada como resultado da consulta, para por exemplo uma string vazia ("");
4. Gerar registros de eventos (logs) para todas as consultas desta natureza;