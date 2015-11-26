O DNSSEC estabelece um sistema de resolução de domínio de forma segura, adicionando assinaturas criptográficas aos registros DNS existentes. Estas assinaturas digitais são armazenados em servidores DNS ao lado de tipos de registro comum, como A, AAAA, MX, CNAME, etc. Ao verificar uma assinatura associada, verifica-se se um registro de DNS solicitado provem de seu servidor de nomes com autoridade e não foi alterada pelo caminho, evitando um registro falso injetado em um ataque _man-in-the-middle_.

Para facilitar a validação da assinatura, o DNSSEC adiciona alguns novos tipos de registro DNS:

RRSIG - Contém a assinatura criptográfica
DNSKEY - Contém a chave de assinatura pública
DS - Contém o hash de um registro DNSKEY
NSEC e NSEC3 - Para explícita negação de existência de um registro DNS

### RRsets

O primeiro passo no sentido de garantir uma zona com DNSSEC é agrupar todos os registros com o mesmo tipo em um conjunto de registro de recurso (RRset). Por exemplo, se você tiver três registros AAAA na sua zona, todos eles seriam agrupados em um único AAAA RRset.

![RRsets](https://www.cloudflare.com/dnssec/how-dnssec-works/image_1.png)

É este RRset completo que será assinado digitalmente. Portanto deve-se solicitar e validar todos os registros AAAA de uma zona em vez de validar apenas um deles.

### Assinatura de zonas

Cada zona no DNSSEC tem um par de assinatura de chave(ZSK): a parte privada da chave assina digitalmente cada RRset na zona, enquanto que a porção pública verifica a assinatura. Para habilitar o DNSSEC, um operador de zona cria assinaturas digitais para cada RRset usando o ZSK privado e os armazena em seu servidor DNS como registros RRSIG. Isso é como dizer: "Estes são os meus registros de DNS, eles vêm do meu servidor, e eles devem ser assim."

![ZSK](https://www.cloudflare.com/dnssec/how-dnssec-works/image_2.png)

Quando um cliente DNSSEC solicita um tipo de registro em particular (por exemplo, AAAA), o servidor DNS também retorna o RRSIG correspondente. O cliente pode em seguida puxar o registro DNSKEY contendo a ZSK pública a partir do servidor de nomes. Juntos, o RRset, RRSIG, e ZSK público pode validar a resposta.

![DNSSEC](https://www.cloudflare.com/dnssec/how-dnssec-works/image_3.png)

Precisa-se de uma forma de validar a ZSK pública, uma vez que não se sabe se houve alteração. Para isso, verifica-se a "_validade da validade_".

### Key-Signing Keys
Além de uma chave de assinatura de zona, servidores DNSSEC também possuem uma chave de assinatura (KSK). O KSK valida o registro DNSKEY exatamente da mesma maneira como nosso ZSK garantiu o resto de nossas RRsets na seção anterior: Ele assina a ZSK público (que é armazenado em um registro DNSKEY), criando uma RRSIG para o DNSKEY.

![KSK](https://www.cloudflare.com/dnssec/how-dnssec-works/image_4.png)

Assim como o ZSK público, o servidor de nomes publica o KSK pública em outro registro DNSKEY, que nos dá a RRset DNSKEY mostrado acima. Tanto o KSK e ZSK pública público são assinados pelo KSK privada. Clientes pode então utilizar a KSK pública para validar a ZSK pública.

Resumidamente, a resolução de nome de forma segura é realizada pelo cliente da seguinte forma:

1. Solicite o RRset desejado, que também retorna o registro RRSIG correspondente.
2. Solicite a ZSK e KSK pública, que também retornam o RRSIG para o DNSKEY RRset.
3. Verifique se o RRSIG do RRset solicitado com a ZSK público.
4. Verifique se o RRSIG do DNSKEY RRset com o KSK público.

![Final](https://www.cloudflare.com/dnssec/how-dnssec-works/image_5.png)

