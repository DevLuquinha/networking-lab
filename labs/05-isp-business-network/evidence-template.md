# Evidências — Lab 05 (modelo não preenchido)

Preencha este modelo após observar a topologia. Registre as configurações e diferencie resultados observados de testes relatados.

## Identificação e planejamento

- Cliente 1 de Moradia / domínio:
- Cliente 2 de Moradia / domínio:
- Nome do ISP / domínio:
- Versão do Packet Tracer:
- Arquivo `.pkt`:
- Dois enlaces ISP–cliente escolhidos:

| Segmento / bloco de rede | Máscara | Intervalo utilizável | Broadcast |
|---|---|---|---|
| | | | |

| Dispositivo / interface | IP e máscara | Gateway / próximo salto | DNS usado | Pool DHCP / exclusões | Justificativa da escolha |
|---|---|---|---|---|---|
| | | | | | |

## Testes por etapa

Registre as amostras de configuração dos quatro PCs de cada matriz, dois de cada filial e PC do ISP. Identifique quem forneceu DHCP e qual DNS foi usado. Repita as linhas por origem, destino e protocolo; não marque uma etapa inteira com base num único acesso.

| Etapa / rede | Previsão | Origem → destino | Protocolo / nome consultado | Resultado observado | Evidência: comando e saída, tela ou evento |
|---|---|---|---|---|---|
| 1 — Matriz cliente 1 | | | | | |
| 1 — Matriz cliente 2 | | | | | |
| 2 — Filial cliente 1 | | | | | |
| 2 — Filial cliente 2 | | | | | |
| 3 — ISP | | | | | |
| 3 — Sites entre clientes e ISP | | | | | |
| HTTP | | | | | |
| HTTPS | | | | | |

## Política e testes de isolamento

| Origem | Destino | Serviço | Permitido ou bloqueado esperado | Resultado / evidência | Por que confirma a política? |
|---|---|---|---|---|---|
| | | | | | |

Inclua fluxos permitidos para Web/DNS e bloqueados para outros acessos diretos nas duas direções entre clientes. Registre regras relevantes e testes de controle para distinguir bloqueio de falha de rota, serviço ou host.

## Investigação e fechamento

- Observação:
- Hipótese:
- Novo teste e resultado:
- Conclusão e limites:
- Caminho DNS e Web, com respostas:
- HTTP e HTTPS: o que foi observado separadamente e limites do simulador:
- Estrutura lógica e física apresentada:
- Configurações dos roteadores e `.pkt` salvos:
- Requisitos confirmados / pendentes :
- Dúvidas, próximo passo e o que Lucas quer registrar no progresso:
