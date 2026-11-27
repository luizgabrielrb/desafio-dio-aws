Desafio Criativo, DIO. Este prompt transforma um achado do GuardDuty em uma investigação organizada, com hipóteses, evidências a checar e uma resposta que dá para justificar.

Os dados abaixo são de um cenário fictício, escolhido por ser o tipo de achado que a simulação de força bruta com Medusa gera do lado de quem defende. Para usar em um caso real, troque os campos do achado e do contexto.

Prompt final
text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 Linux em sub-rede pública, que hospeda uma ferramenta interna de relatórios usada pelo time financeiro
- Severidade: 2.0, baixa
- Quando: entre 22h05 e 23h20 de uma quinta-feira, horário de Brasília
- O que o GuardDuty descreve: tentativas repetidas de login por SSH na porta 22, partindo de um único endereço IP externo, com muitas tentativas por minuto

Quem vai ler sua resposta: a pessoa de plantão da equipe de TI, que administra Linux no dia a dia mas está começando em segurança na AWS e não conhece os logs do GuardDuty.

O que eu preciso ao final: decidir se restrinjo o acesso SSH à instância agora ou se continuo investigando antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a ferramenta de relatórios. Se ela sair do ar, o time financeiro perde acesso aos relatórios do fechamento, mas nenhum cliente externo é afetado.
- Quem acessa por SSH é apenas o time de TI, a partir da rede do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem (0.0.0.0/0). CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, e a autenticação por senha está desativada.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, se o IP de origem aparece em outros achados, nem se houve teste de segurança autorizado nesse período.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência (nome do serviço e do log)
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, país, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
Por que o prompt está escrito assim
Trecho	Função
Dados do achado com tipo, recurso, severidade e janela de tempo	Evita uma análise genérica que serve para qualquer alerta e para nenhum
"Quem vai ler" e "o que eu preciso ao final"	Ajusta a linguagem ao leitor e aponta a análise para uma decisão
Contexto do ambiente, incluindo o que ainda não foi verificado	Separa o que está confirmado do que a IA não deve assumir
Ordem fixa da resposta	Mantém hipótese e evidência separadas, o que acelera a decisão
Regra de não inventar dados e linha final "pergunte antes de responder"	Dá à IA uma saída legítima (dizer que não sabe), em vez de preencher a lacuna
Contenção separada em reversível e irreversível	Evita misturar "revisar o security group" com "encerrar a instância"
