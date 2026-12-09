# Progresso de aprendizagem

Este registro pertence ao estudante. Use **não iniciado**, **em estudo**, **aplicado** ou **explicado e diagnosticado** para descrever o estágio observado. Uma execução bem-sucedida não comprova, sozinha, que você consegue explicar ou diagnosticar o assunto. Atualize a tabela somente após revisar as evidências.

| Módulo | Estado | Evidência ou explicação sua | Dúvida / próximo passo |
|---|---|---|---|
| 0. LAN inicial | Aplicado anteriormente | [Topologia no Packet Tracer](../labs/01-company-lan/coisa-qualquer.pkt); enunciado em [Lab 01](../labs/01-company-lan/assignment.md). | Revisitar os fluxos internos ao estudar cada camada. |
| Projeto WAN Uberaba–Sacramento | Aplicado | [Lab 02 no Packet Tracer](../labs/02-company-wan/coisa-qualquer-wan.pkt) e [evidências](../labs/02-company-wan/notes.md): DHCP na filial, enlace serial, rotas, pings entre LANs, DNS e HTTP. HTTPS funcionou segundo relato do estudante. | Revisitar o caminho completo da requisição e resposta Web e observar HTTPS/TLS em uma sessão futura. |
| Projeto ISP preparatório | Aplicado | [Topologia](<../labs/03-isp-practical/ISP Practical.pkt>) e [notas](../labs/03-isp-practical/notes.md): sete LANs, três enlaces cliente–ISP, WANs das filiais, DHCP, DNS central e sites por nome. Pings e páginas funcionaram segundo relato; capturas confirmam rotas do ISP e da Açaí e IP/gateway/DNS do PC da Açaí. Perda de IPs seriais e rotas após reinício foi diagnosticada e corrigida. | Revisar a explicação completa de DNS → HTTP e das respostas sem consultar; informar ao professor a mudança da Açaí para `192.168.11.0/24`. |
| Simulado da prova prática — Lab 04 | Em estudo (tentativa parcial) | Lucas informou em 08/12/2026 que concluiu a Matriz 1 da TransFeijó e testou seus PCs. [Notas](../labs/04-practical-exam/notes.md) e [arquivo preservado](../labs/04-practical-exam/pratical-project.pkt). Sem comandos, capturas ou resultados individuais nesta sessão; arquivo não validado. | Não inferir conclusão das duas matrizes, das filiais ou do ISP, nem pontuação. Preservar a tentativa antiga. |
| ISP e redes empresariais — Lab 05 | Aplicado; controle de acesso pendente | [Enunciado](../labs/05-isp-business-network/assignment.md) e [topologia](../labs/05-isp-business-network/conquistanet-business-network.pkt). Lucas relatou acesso a todos os sites em todos os PCs, incluindo testes HTTP/HTTPS. Capturas confirmam rotas dos cinco roteadores, pools DHCP das filiais e do ISP e os três registros DNS do ISP. | Validar a política de isolamento entre clientes. Configurações dos cinco roteadores salvas e organização física confirmadas por Lucas; conteúdo do `.pkt` não inspecionado diretamente. |
| 1. Ethernet e ARP | Não iniciado | — | [Lab 06](../labs/06-ethernet-arp/assignment.md), quando for útil ao projeto. |
| 2. IPv4 e sub-redes | Não iniciado | — | [Lab 07](../labs/07-ipv4-subnets/assignment.md), quando for útil ao projeto. |
| 3. Gateway, roteamento, VLANs e NAT | Em estudo | Gateway, rotas estáticas e rota padrão aplicados no Lab 03; tabela de rotas usada para diagnosticar o ISP após reinício. | Explicar o próximo salto e o caminho de ida e retorno sem consultar; estudar VLANs e NAT depois. |
| 4. TCP, UDP e portas | Não iniciado | — | — |
| 5. DHCP, DNS, HTTP e TLS | Em estudo | DHCP, DNS e HTTP configurados e testados no Lab 03; IP, gateway e DNS conferidos no PC da Açaí. | Aprofundar as mensagens DHCP, a consulta DNS, a requisição HTTP e TLS; não inferir domínio desses protocolos a partir da página aberta. |
| 6. Diagnóstico em Linux | Não iniciado | — | — |
| 7. Redes Docker e backend | Não iniciado | — | — |
| 8. IPv6 | Não iniciado | — | — |
| 9. Segmentação e segurança | Não iniciado | — | — |
| 10. Redes em cloud | Não iniciado | — | — |

## Resumo de continuidade entre sessões

Use estes campos quando um chat ficar longo ou ao abrir uma nova conversa. Guarde só o que ajuda a próxima investigação.

- **Módulo e objetivo:** Lab 05 — ISP e redes empresariais: conectar duas empresas com matriz e filial e um provedor, mantendo serviços e rotas verificáveis.
- **O que consigo explicar sem consultar:** Lucas identificou corretamente rede, broadcast e intervalo utilizável de `172.16.201.0/26`, incluindo por que `.100` não pertence a esse bloco. Uma explicação completa do fluxo DNS → Web ainda não foi registrada.
- **Evidências disponíveis:** capturas de rotas dos cinco roteadores, DHCP das duas filiais e do ISP e DNS do ISP. Lucas relatou acesso aos três sites em todos os PCs e testes HTTP/HTTPS, salvamento dos roteadores e organização física final. O `.pkt` não foi aberto nesta revisão.
- **Dúvida aberta:** política de isolamento entre clientes ainda não validada; conectividade entre sub-redes não demonstra controle de acesso.
- **Próximo passo:** definir e validar o controle de acesso e consolidar uma explicação dos caminhos de ida e retorno. Depois, aprofundar [Ethernet/ARP no Lab 06](../labs/06-ethernet-arp/assignment.md) e [IPv4/sub-redes no Lab 07](../labs/07-ipv4-subnets/assignment.md).
- **Termos em inglês praticados:** default gateway, static route, next hop, DHCP, DNS, HTTP, running configuration e startup configuration.
- **Preferência de condução registrada anteriormente:** Lucas pediu explicações diretas e dispensa de previsões por falta de tempo naquela sessão. Não presumir urgência permanente; conduzir o novo roteiro uma etapa por vez e atender a pedidos de solução direta com explicação.
