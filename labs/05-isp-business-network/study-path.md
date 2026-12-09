# Roteiro de estudo — Lab 05

Use o [enunciado](assignment.md) para os requisitos e o [modelo de evidências](evidence-template.md) para organizar os resultados. Para reproduzir o lab, comece com um inventário textual; o desenho lógico e físico vem durante a montagem.

## Condução

Avance uma etapa por vez. Faça uma previsão curta, configure, observe e explique o resultado. É possível começar por pesquisa guiada sobre sub-redes `/26`, DNS ou controle de acesso. O mentor oferece uma pista por vez durante a investigação e fornece configurações completas quando solicitado.

Prefira a interface gráfica do Packet Tracer conforme a preferência do estudante. Diferencie os nomes visíveis dos dispositivos de seus hostnames. Se um recurso exigir outro método de configuração, explique a limitação antes de orientar a mudança.

## Checkpoints

| Etapa | Experimento e previsão | Evidência para avançar |
|---|---|---|
| 0. Inventário | Liste LANs, enlaces, dispositivos e serviços das duas empresas e do ISP. | Inventário separando requisitos e escolhas de projeto. |
| 1. Endereçamento | Calcule máscara, hosts e broadcast; escolha gateways, IPs estáticos e pools. Um pool iniciado em `.100` caberia nessas LANs `/26`? | Tabela sem sobreposição, endereços reservados ou colisão com servidores. |
| 2. Matrizes | Monte DTI, ADM e DVEN nas duas empresas, com DHCP, DNS e Web. Preveja o que pode funcionar por IP antes de funcionar por nome. | Configuração dos quatro PCs de cada matriz; acessos por IP e nome; HTTP e HTTPS verificados separadamente. |
| 3. Filiais | Monte DHCP local, dois PCs, switches e roteador em cada filial. Conecte à matriz por `/30` e configure ida e retorno. | Concessões locais, DNS da respectiva matriz, interfaces e rotas; acesso ao site da matriz. |
| 4. ISP | Monte a LAN e os enlaces aos clientes, configure rotas e publique o site com planos e valores. | DHCP do PC do ISP, endereços e rotas conferidos; acesso aos sites entre redes. |
| 5. DNS distribuído | Preveja qual DNS cada PC consulta e quais registros esse servidor conhece. | Registros dos três sites nos servidores previstos; resolução e acesso por nome sem presumir sincronização automática. |
| 6. Controle de acesso | Declare fluxos permitidos e bloqueados e escolha como aplicá-los sem interromper respostas Web. | Testes positivos e negativos nas duas direções, distinguindo bloqueio de falha de rota, serviço ou host. |
| 7. Fechamento | Salve configurações dos roteadores e `.pkt`; explique DNS e Web nos caminhos de ida e retorno. | Organização lógica e física, evidências revisadas, dúvidas e próximo passo. |

## Diagnóstico

Separe **observação**, **hipótese** e **novo teste**. Reúna apenas a próxima evidência relevante: IP/máscara/gateway/DNS do host, estado da interface, rota, resolução de nome ou serviço. Altere uma variável por vez. Uma página abrir por IP não comprova DNS; HTTP não comprova HTTPS; um ping sem resposta não comprova isolamento.

## Encerramento e inglês

Lucas decide o que registrar no progresso após revisar as evidências. Diferencie resultados observados no Packet Tracer de comportamentos verificados em Linux ou numa rede real.

Vocabulário: *headquarters* (matriz), *branch office* (filial), *host range* (intervalo de hosts), *return path* (caminho de retorno) e *access control* (controle de acesso).

Pergunta de fechamento: **“Which DNS server does this branch PC use, and how does the reply return?”** Respostas em português ou misturadas são válidas.
