<div align = "center">
 
<img src=https://user-images.githubusercontent.com/104470835/236310104-017f32b3-c011-401b-9887-1ed6fa40abc1.png width="400"/> 
 
</div>


E nesta etapa do projeto, iremos instalar e configurar nosso próprio **serviço ipsec** e para isso instalaremos o ***strongswan***. Ele é um software de código aberto que implementa o protocolo **IPSec** para fornecer **segurança em comunicações de rede**, permite criar uma rede privada virtual (VPN) segura e criptografada entre dois ou mais dispositivos, é muito implementado em sistemas Linux além de suportar outros sistemas operacionais como o Windows e Android. Se você se interessou e quer saber mais sobre o ***strongswan*** pode está acessando a [página oficial](https://www.strongswan.org/). 


## Instalação 

Vamos instalar o *strongswan* no **servidor** e na **máquina cliente** (no meu caso será minha máquina real). Todo o processo de instalação e configuração é semelhante nas duas máquinas, porém existe alguns detalhes que os difereciam e quando isso ocorrer vou mostrar separadamente.

Para instalar use o comando `apt-get install strongswan`. Diferente dos outros serviços que vimos antes, o **strongswan** instala mais de um diretório, além de arquivos de configuração que se localizam dentro do diretório `/etc/`. Vamos ver cada um deles, começando pelos diretórios criados com a instalação

### `/etc/strongswan.d`:

![image](https://user-images.githubusercontent.com/104470835/233783661-2b0d5705-09f4-4547-bd08-5f6e19ed9231.png)

*Se você quiser ver as informações sobre esses arquivos na documentação, acesse esse [link](https://docs.strongswan.org/docs/6.0/config/config.html)*

* `/charon`: esse diretório contém arquivos de configuração relacionados ao *daemon charon*, que é o componente central do strongswan. Os arquivos contém trechos de **configuração comentados** para todos os plugins ativados e instalados. Não vou aprofundar, pois como vê na imagem abaixo são muitos os arquivos

![image](https://user-images.githubusercontent.com/104470835/233784519-0776cdc9-4323-4ccc-8725-6899bc0b5f3c.png)

* `charon-logging.conf`: esse arquivo contém configurações para registrar a saída gerada pelo *daemon charon*, incluindo o nível de log e o destino (por exemplo, console, arquivo);
* `charon.conf`: esee arquivo contém as principais configurações do daemon charon;
* `starter.conf`: esse arquivo contém configurações usadas pelo script de inicialização strongswan, que é responsável por iniciar e parar o serviço VPN. Ele contém opções como o endereço IP e a porta usada pela VPN, as interfaces de rede usadas e os algoritmos preferidos usados.

### `/etc/ipsec.d/`:

![image](https://user-images.githubusercontent.com/104470835/233785482-86948350-4581-42b4-8070-cd9538980783.png)

O diretório `/etc/ipsec.d` é usado pelo strongswan para guardar arquivos de configuração e certificados usados em conexões IPSec. Se você abrir esses diretórios verá que estão vazios. Então não entraremos em detalhes aqui mas se sentiu-se curioso, acesse a [documentação](https://wiki.strongswan.org/projects/strongswan/wiki/IpsecDirectory).

### Arquivos No Diretório `/etc/`:

* `strongswan.conf`: esse arquivo é usado para configurar as opções globais que se aplicam a toda a instalação do strongswan;
* `ipsec.conf`: é o arquivo de configuração usado pelo strongSwan para configurar conexões VPN baseadas em IPsec;
* `ipsec.secrets` é um arquivo de configuração usado para armazenar senhas/chaves compartilhados usados para autenticação em conexões VPN baseadas em IPsec. Para mais detalhes, [veja aqui](https://wiki.strongswan.org/projects/strongswan/wiki/IpsecSecrets).


Bom, esse foram os arquivos e diretórios que foram criados com a instalação do *strongswan*. Agora vamos a configuração!

## Configuração

1. Vamos abrir o arquivo de configuração do IPSec com o comando `nano /etc/ipsec.conf`:

![Screencast from 22-04-2023 10_55_23](https://user-images.githubusercontent.com/104470835/233789209-9669d813-cca5-4197-8797-22a367179039.gif)

* `config`: essa secção contém opções de configuração global para o strongswan;
* `conn`: essa secção contém opções de configuração para uma **conexão VPN específica**. Cada secção `conn` inclui opções relacionadas aos endereços IP locais e remotos, o método de autenticação, os algoritmos criptográficos a serem usados e outras opções específicas de conexão. Várias seções "conn" podem ser incluídas no arquivo "ipsec.conf" para definir várias conexões VPN*.
* `ca`: essa secção é usada para definir uma autoridade de certificação (CA) usada para autenticar certificados usados em conexões VPN baseadas em IPsec.

Antes de tudo crie um arquivo de backup com o comando `cp /etc/ipsec.conf /etc/ipsec.conf.backup`, pois se tudo der errado podemos restaurar a versão padrão. Agora apague tudo de `ipsec.conf` com o comando `> ipsec.conf` e vamos adicionar as seguintes configuraçãos no arquivo padrão(`ipsec.conf`), lembrando que as configurações são distintas no servidor e cliente:

* **SERVIDOR**:

```
config setup
    charondebug="all"
    strictcrlpolicy=yes
    uniqueids=no

conn %default
conn Servidor01para02

    authby=secret
    auto=route 
    keyexchange=ike 
    left=192.168.0.127
    right=192.168.0.128  
    type=transport
    esp=aes256-sha2_256!
```

* **CLIENTE**:
```
config setup
    charondebug="all"
    strictcrlpolicy=yes
    uniqueids=no

conn %default
conn Servidor02para01

    authby=secret
    auto=route 
    keyexchange=ike 
    left=192.168.0.128
    right=192.168.0.127  
    type=transport
    esp=aes256-sha2_256!
```

Você deve está se perguntado, onde está a diferença nessas configurações? Perceba nas diretivas `left` e `right` que os IP's estão "invertidos". Isso acontece porque essas diretivas referem-se aos endereçoes IP dos pontos finais da conexão IPsec a partir da perspectiva do própio host que está sendo configurado. Ou seja, o `left` é o endereço IP do host local e o `right` é o endereço IP do host remoto, a partir da perspectiva do host em que a configuração está definida. Fiz uma imagem que esclarece essa explicação, veja abaixo:

![image](https://user-images.githubusercontent.com/104470835/235372943-2482ccf5-2ad0-4a6f-9316-960dffaa5c78.png)

Certos desse detalhe, vamos entender o que cada diretiva significa na configuração que implementamos:

* `config setup`: como já falamos, é a diretiva que define as opções globais de configuração para o conjunto do arquivo de configuração;

* `charondebug="all"`: define o nível de depuração do daemon do IPSec, o charon, para "all", exibindo todas as mensagens de depuração, muito bom se você que uma depuração completa;

* `strictcrlpolicy=yes`: define a política de verificação de certificado para ser rigorosa;

`uniqueids=no`: define se os identificadores únicos são permitidos ou não;

* `conn my_ipsec_connection`: essa diretiva define uma nova conexão do IPSec chamada "my_ipsec_connection". As configurações específicas da conexão são definidas abaixo dela;

* `authby=psk`: especifica que a autenticação será feita usando Pre-Shared Key (PSK). PSK é um método de autenticação em que as duas partes envolvidas na comunicação compartilham uma chave secreta que é usada para autenticar a conexão, logo abaixo vamos definir a chave que usaremos;

* `keyexchange=ikev2`: essa diretiva informa que o protocolo de troca de chaves a ser usado na negociação de segurança é o *Internet Key Exchange version 2* (IKEv2);

* `left`: como mencionei antes, essa diretiva especifica o endereço IP do host local, ou seja, o host que está executando o arquivo de configuração;

* `right`: e também abordado mais acima, essa diretiva nos diz o endereço IP do host remoto, isto é, o host com o qual o host local está se comunicando;

* `auto=start`: define que a conexão deve ser iniciada automaticamente quando o daemon do IPSec é iniciado.

* `type=transport`: define que o modo de operação do IPSec é o modo transporte. No modo transporte, o cabeçalho original do pacote IP é mantido, mas os dados do pacote são criptografados e protegidos com uma integridade de mensagem. Esse modo é geralmente usado quando se quer proteger o tráfego de dados entre hosts individuais em uma rede. O outro modo disponível é modo túnel que encapsula todo o pacote IP original dentro de um novo pacote IP, adicionando um novo cabeçalho ao pacote encapsulado e é frequentemente usado para conectar duas redes remotas, onde todo o tráfego entre as redes é protegido;

* `esp=aes128-sha1-modp2048`: e por fim, essa diretiva define o conjunto de algoritmos de criptografia e autenticação que serão usados para proteger a comunicação. No caso, o conjunto especificado usa o algoritmo de criptografia AES com chave de 128 bits, o algoritmo de autenticação SHA-1 e um grupo de modos de diferença finita de 2048 bits (MODP2048) para a troca de chaves Diff.

2. Vamos adicionar a chave compartilhada PSK que será usada para autenticar nossa conexão VPN. O arquivo onde é configurando chama-se `ipsec.secrets` e como mostrei mais acima, ele também se localiza no diretório `/etc/`. O padrão para adicionar a senha é `<IP-LOCAL IP-REMOTO: PSK "senha">`, lembrando que o IP local é sempre o que está configurado na diretiva `left` como expliquei acima.

Portanto, após abrir o arquivo com `nano /etc/ipsec.secrets`, adcionei as seguintes configurações:

* **SERVIDOR**:

![image](https://user-images.githubusercontent.com/104470835/235376528-224f6e88-35e7-4fcd-b680-ca1316e980d4.png)

* **CLIENTE**:

![image](https://user-images.githubusercontent.com/104470835/235376541-3897575b-9ea8-4392-9343-5ab495f9a5bd.png)

Salve os arquivos e reinicie o serviço com o comando `sudo /etc/init.d/ipsec restart`.

3. Vamos verificar os status do serviço em ambas as máquinas com o comando `sudo /etc/init.d/ipsec status`:

* **SERVIDOR**:

![image](https://user-images.githubusercontent.com/104470835/235377090-dacd5294-dd36-4b08-bf5a-547ff4fc3a8a.png)

* **CLIENTE**:

![image](https://user-images.githubusercontent.com/104470835/235377140-33daeb68-e07d-40bd-adca-f6dbdefd638f.png)

Perceba que a conexão vpn usando o ipsec foi estabelecida entre as duas máquinas e o nome da conexão é como definimos na diretiva `conn my_ipsec_connection`. 

## Teste do Servidor

Vou utilizar o comando `watch ipsec statusall` que serve para monitorar o status de todas as conexões IPsec ativas no sistema em tempo real. Quando executamos esse comando, ele exibe uma tabela que mostra as informações de cada conexão, incluindo seu estado (estabelecido, iniciado, fechado etc.), os endereços IP das extremidades (left e right), a política de segurança (SA) e outras informações. Vejamos como é apresentado:

* **SERVIDOR**

![Screencast from 30-04-2023 19_17_13](https://user-images.githubusercontent.com/104470835/235378738-ba2c9211-9591-4dae-adb9-a5ae998cc2bb.gif)

* **CLIENTE**

![Screencast from 30-04-2023 19_24_20](https://user-images.githubusercontent.com/104470835/235378772-d77ca4e1-71d0-4088-957d-4f3d7e42da69.gif)

Agora, como segundo teste, vou dá ping da máquina cliente para o servidor com `ping IP-DO-SERVIDOR` e capturar os pacotes com wireshark. Veja como os pacotes aparecem:

![image](https://user-images.githubusercontent.com/104470835/235379092-8d933b71-3efe-4c97-abf5-f6db56825574.png)

Perceba que os pacotes de PING estão com o protocolo ESP (*Encapsulating Security Payload*) que é um dos protocolos usados no IPsec para fornecer serviços de segurança de rede, ele protege os dados transmitidos entre as extremidades da conexão VPN, encapsulando-os em um pacote criptografado.

Utilizaremos o comando `sudo tcpdump` iremos capturar algumas informações para abrir posteriormente no WireShark:

Pacotes no wireshark:

![Screencast from 30-04-2023 20_19_01](https://user-images.githubusercontent.com/104470835/235380586-18bfc0e5-b3e0-4a22-a936-8d845d085b55.gif)

Perceba que cada vez que atualizo a página, os pacotes que são detectados pelo wireshark são do protocolo ESP. Isso significa que toda minha comunicação com o meu servidor está criptografada.

**ESTÁ FUNCIONANDO!**

Muito obrigado se você leu até aqui!