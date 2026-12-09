# Lab 05 — ISP e redes empresariais

## Cenário

Desenvolva uma rede no Cisco Packet Tracer **8 ou superior** para a provedora fictícia **ConquistaNet**, em Conquista/MG. Ela atende duas empresas do setor imobiliário: **Morada Conquista Imóveis** e **Horizonte Lar Imóveis**, cada uma com matriz e uma filial.

O laboratório integra endereçamento IPv4, DHCP, DNS, HTTP/HTTPS e roteamento estático. Nomes de interfaces, equipamentos, IPs individuais e conteúdo dos sites fazem parte do planejamento. Para reproduzir a experiência, crie seu próprio arquivo sem sobrescrever as topologias anteriores.

## Objetivo

Implantar um *Internet Service Provider* (ISP) para comerciantes de **Conquista/MG**, compartilhando os sites dos clientes sem permitir acesso direto às redes uns dos outros. O ISP é responsável por desenvolver sites coerentes com os negócios e oferecer **HTTP, HTTPS, DNS e DHCP**. Apresente a estrutura **lógica e física** no Packet Tracer.

Construa e valide o projeto por etapas: primeiro as duas matrizes, depois suas filiais e, por fim, a interligação pelo ISP.

## Etapa 1 — LAN das matrizes

Monte a matriz de cada cliente com:

| Departamento | Requisitos |
|---|---|
| TI (DTI) | Um servidor Web com site da empresa acessível por IP e URL; um servidor DHCP/DNS; um switch Fast Ethernet conectando o DTI ao restante da empresa. |
| Administrativo (ADM) | Um switch Fast Ethernet ligado ao DTI; dois PCs com endereçamento via DHCP e acesso ao site por DNS. |
| Vendas (DVEN) | Um switch Fast Ethernet ligado ao DTI; dois PCs com endereçamento via DHCP e acesso ao site por DNS. |

## Etapa 2 — Interligação matriz–filial

Cada cliente tem **uma única filial**, com acesso ao HTTP/Web e DNS da sua respectiva matriz. O DHCP deve ser **local à filial**.

- No DTI de cada matriz, adicione um roteador para a interligação com sua filial.
- No DTI de cada filial, inclua um servidor DHCP, um switch de interligação e um roteador para a matriz.
- Em cada filial, monte um único departamento com um switch e dois PCs. Eles devem receber IP do DHCP local e acessar o site da matriz usando o DNS da matriz.

## Etapa 3 — ISP

Monte a LAN do ISP com DTI contendo um PC, um servidor Web com o site do ISP e **outro servidor** para DNS e DHCP local. O site deve divulgar planos de acesso e valores. Inclua um switch para os dispositivos locais e os roteadores necessários para conectar os clientes.

O DNS do ISP deve permitir que todos os clientes acessem por URL os sites do ISP e dos outros clientes. Preserve também a resolução exigida nas matrizes e filiais. Planeje como os serviços DNS atenderão esses requisitos; não presuma que configurar dois servidores DNS basta para que compartilhem registros.

Defina uma política de origem, destino e serviço que permita o acesso aos sites e ao DNS necessário e restrinja acessos indevidos ao restante das redes dos clientes. Escolha e justifique o mecanismo de controle de acesso antes de implementá-lo. Não considere o isolamento comprovado apenas porque as redes usam sub-redes diferentes.

## Plano de endereçamento

| Organização | Segmento | Bloco |
|---|---|---|
| ISP | LAN | `10.1.1.0/24` |
| ISP | Enlaces possíveis com clientes | `10.1.2.0/30`, `10.1.3.0/30`, `10.1.4.0/30`, `10.1.5.0/30` |
| Morada Conquista | Matriz | `172.16.201.0/26` |
| Morada Conquista | Enlace matriz–filial | `172.16.131.0/30` |
| Morada Conquista | Filial | `172.16.121.0/26` |
| Horizonte Lar | Matriz | `192.168.111.0/26` |
| Horizonte Lar | Enlace matriz–filial | `192.168.100.0/30` |
| Horizonte Lar | Filial | `192.168.222.0/26` |

Escolha e registre dois dos quatro enlaces ISP–cliente. Os blocos não são IPs para configurar em interfaces. Calcule máscara, intervalo utilizável e broadcast antes de escolher gateways, servidores e pools DHCP. As LANs dos clientes usam `/26`: confira se os pools DHCP respeitam os intervalos utilizáveis.

## Evidências e conclusão

Para estudo, use o [roteiro](study-path.md) e o [modelo de evidências](evidence-template.md); eles organizam a tentativa sem fornecer configuração pronta.

- Em cada matriz: confira os quatro PCs, concessões DHCP, IP/máscara/gateway/DNS e acesso ao próprio site por IP e URL a partir dos departamentos.
- Em cada filial: confira os dois PCs, DHCP local e acesso por URL ao site da matriz usando o DNS dela; reúna evidências dos caminhos de ida e retorno.
- No ISP: confira DHCP do PC, site com planos e valores e resolução/acesso aos sites previstos a partir das redes pertinentes.
- Verifique HTTP e HTTPS separadamente. Registre protocolo, origem, destino e resultado observado, incluindo limites da versão do Packet Tracer; abrir HTTP não comprova HTTPS.
- Demonstre fluxos permitidos e bloqueados pela política de isolamento. Um ping sem resposta, sozinho, não comprova isolamento.
- Salve as configurações dos roteadores e o arquivo `.pkt`; apresente a estrutura lógica e física.

Explique o caminho de uma consulta DNS e de uma requisição Web, incluindo as respostas. Diferencie observação, hipótese e conclusão. Resultados nesta simulação não comprovam automaticamente o mesmo comportamento em Linux ou numa rede real. O progresso será atualizado conforme Lucas revisar as evidências.
