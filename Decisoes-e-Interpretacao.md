# Interpretação do enunciado e decisões tomadas

O enunciado do reservas@UÉvora (versão 1.0) deixa vários aspetos em aberto ou pouco definidos. Esta página regista, para cada um, a interpretação adotada e a razão da escolha. Cada decisão tem um identificador (Dxx) que é referido nos requisitos de sistema e nas descrições dos use cases.

Os valores numéricos (prazos, limites, tolerâncias) não estão fixos no código: são parâmetros do sistema configuráveis pelo administrador (ver D04). Os valores indicados são os valores por omissão.

## Atores e perfis

**D01 - Origem dos utilizadores e autenticação.**
O enunciado não diz como os utilizadores entram no sistema. Decidiu-se que alunos, docentes e funcionários não se registam: autenticam-se com as credenciais institucionais da UÉ através do serviço de autenticação da universidade, e a conta é criada automaticamente no primeiro acesso, com o tipo de utilizador (aluno, docente ou funcionário) indicado por esse serviço.
Razão: todos os membros da comunidade académica já têm conta institucional; um registo próprio duplicaria dados e permitiria a entrada de pessoas externas.

**D02 - O gestor é um papel e não um tipo de utilizador.**
O enunciado lista "gestores" ao lado de alunos, docentes e funcionários, mas um gestor é, na prática, um docente ou funcionário a quem foi atribuída a gestão de um departamento ou serviço. Decidiu-se que:
- o gestor é um docente ou funcionário associado pelo administrador a um departamento ou serviço;
- cada gestor gere um único departamento ou serviço; um departamento ou serviço pode ter vários gestores;
- o gestor mantém todos os direitos de um utilizador comum (pode fazer as suas próprias reservas);
- um gestor só gere espaços, equipamento e pedidos do departamento ou serviço a que está associado.
Razão: uma mesma pessoa pode ser docente e gestor ao mesmo tempo; por isso, no diagrama de classes, o papel de gestor é modelado como uma associação e não como uma subclasse (seguindo a regra dos slides: se uma pessoa puder ser simultaneamente duas particularizações, deve usar-se uma associação).

**D03 - Administrador.**
O administrador só aparece na última frase do enunciado. Decidiu-se que é um ator separado (tipicamente dos serviços informáticos), com conta própria, que não faz reservas. É responsável por: gerir departamentos e serviços, gerir edifícios, registar gestores e associá-los a departamentos, e configurar os parâmetros do sistema.

## Parâmetros

**D04 - Parâmetros configuráveis.**
O enunciado refere "um determinado período", "um limite de horas", "várias não comparências" e "algum tempo" sem indicar valores. Estes valores são parâmetros do sistema, alteráveis pelo administrador, com os seguintes valores por omissão:

| Parâmetro | Valor por omissão |
|---|---|
| Antecedência mínima para cancelar uma reserva aprovada | 24 horas |
| Limite de horas de reserva por semana para alunos | 6 horas |
| Tolerância para confirmar a utilização (antes e depois do início) | 15 minutos |
| Número de não comparências que leva a suspensão | 3 |
| Janela de contagem das não comparências | 60 dias |
| Duração da suspensão | 30 dias |
| Antecedência máxima de um pedido | 90 dias |
| Duração máxima de uma série recorrente | 6 meses |
| Duração máxima de uma requisição de equipamento | 7 dias |
| Tolerância para levantar equipamento após o início | 60 minutos |
| Granularidade dos horários das reservas | 30 minutos |

## Reservas de espaços

**D05 - Horários das reservas.**
Uma reserva começa e termina no mesmo dia, em múltiplos de 30 minutos, tem duração mínima de 30 minutos e tem de estar contida no horário de utilização do espaço. O número de participantes não pode exceder a lotação. Um pedido só pode ser feito com até 90 dias de antecedência (as atividades letivas não têm este limite).

**D06 - Pedidos pendentes não bloqueiam o espaço.**
Podem existir vários pedidos pendentes sobrepostos para o mesmo espaço. Um espaço é considerado disponível num período se não tiver reservas aprovadas, atividades letivas nem indisponibilidades nesse período. Quando o gestor aprova um pedido, o sistema rejeita automaticamente os pedidos pendentes sobrepostos para o mesmo espaço, com o motivo "espaço já reservado para este período", e notifica os utilizadores. O gestor vê os pedidos pendentes por ordem de submissão.
Razão: bloquear o espaço com um pedido pendente permitiria que um pedido nunca decidido impedisse outros utilizadores de reservar.

**D07 - Aprovação automática.**
São aprovadas automaticamente, se o espaço estiver disponível no momento da submissão:
- as reservas de salas de reuniões feitas por docentes e funcionários (regra do enunciado);
- as reservas feitas por um gestor em espaços do seu próprio departamento ou serviço (acrescentado: seria redundante o gestor aprovar o seu próprio pedido).
Todos os outros pedidos ficam pendentes até decisão do gestor responsável pelo espaço.

**D08 - Pedidos não decididos.**
Um pedido que continue pendente na hora de início passa ao estado "expirado" e o utilizador é notificado.

**D09 - Restrições aos alunos.**
"Alguns espaços" foi interpretado como os espaços que o gestor marca como reserváveis por alunos (atributo de cada espaço; por exemplo salas de estudo). A pesquisa feita por um aluno só devolve estes espaços. O limite semanal (6 horas) conta as reservas pendentes e aprovadas do aluno em cada semana de segunda a domingo; reservas canceladas, rejeitadas, anuladas ou expiradas não contam. Numa série recorrente, o limite é verificado em cada semana. Para o equipamento, aplica-se a mesma lógica: só podem ser requisitados por alunos os tipos marcados como requisitáveis por alunos.

**D10 - Atividades letivas.**
O enunciado diz que têm prioridade mas não diz como entram no sistema. Decidiu-se que:
- as atividades letivas são registadas pelo gestor do espaço, com base no horário publicado pelos serviços académicos (normalmente como série recorrente semanal para o semestre);
- ficam aprovadas no momento do registo e não precisam de confirmação de utilização;
- se existirem reservas não letivas (pendentes ou aprovadas) sobrepostas, estas são anuladas e os utilizadores notificados com o motivo e com sugestões de espaços alternativos (ver D18);
- duas atividades letivas não se podem sobrepor no mesmo espaço (o registo é recusado).

**D11 - Reservas recorrentes.**
A recorrência é semanal (mesmo dia da semana e mesma hora) até uma data de fim, num máximo de 6 meses. Cada ocorrência é uma reserva individual que pertence a uma série. Se algumas ocorrências não estiverem disponíveis, o sistema indica quais e o utilizador escolhe entre submeter apenas as disponíveis ou desistir. O gestor aprova ou rejeita a série inteira; depois de aprovada, cada ocorrência pode ser cancelada ou anulada individualmente. O utilizador pode cancelar uma ocorrência ou todas as ocorrências futuras da série.

**D12 - Cancelamento.**
Um pedido pendente pode ser cancelado a qualquer momento antes do início. Uma reserva aprovada só pode ser cancelada até 24 horas antes do início; depois disso o utilizador tem de comparecer e confirmar, ou fica registada uma não comparência. Ao cancelar uma reserva, as requisições de equipamento associadas são também canceladas.

**D13 - Confirmação de utilização.**
A utilização é confirmada pelo utilizador que fez a reserva, entre 15 minutos antes e 15 minutos depois da hora de início. Se não for confirmada até 15 minutos depois do início, a reserva passa ao estado "não comparência" e o espaço fica livre para o resto do período (pode ser reservado por outros).

**D14 - Penalização por não comparências.**
Um utilizador com 3 não comparências nos últimos 60 dias fica suspenso durante 30 dias. Contam as reservas de espaço não confirmadas e as requisições de equipamento não levantadas. Durante a suspensão o utilizador não pode fazer novos pedidos (de espaços nem de equipamento), mas os pedidos já existentes mantêm-se. O utilizador é notificado do início e do fim da suspensão.

## Equipamento

**D15 - Modelo do equipamento.**
O enunciado fala em "tipos de equipamento" com quantidade, mas também em registar o estado e os danos na devolução, o que só faz sentido para unidades concretas. Decidiu-se que:
- cada tipo de equipamento pertence a um departamento ou serviço, cujo gestor o gere;
- cada tipo tem unidades, identificadas pelo número de inventário;
- a quantidade existente de um tipo é derivada: é o número de unidades operacionais;
- uma requisição pode incluir vários tipos, cada um com uma quantidade, para um período (início e fim) até 7 dias;
- a quantidade disponível de um tipo num período é o número de unidades operacionais menos as unidades já comprometidas em requisições aprovadas ou levantadas sobrepostas e menos as unidades indisponíveis nesse período;
- todas as requisições precisam de aprovação do gestor responsável pelo equipamento (o equipamento sai do controlo do serviço, por isso não há aprovação automática);
- uma requisição associada a uma reserva de espaço tem, por omissão, o mesmo período da reserva; se a reserva for cancelada, rejeitada ou anulada, a requisição associada é cancelada.

**D16 - Levantamento e devolução.**
São registados pelo gestor do departamento ou serviço dono do equipamento. No levantamento indica as unidades entregues. Na devolução indica, para cada unidade, o estado (bom, com danos, avariado) e a descrição dos danos, se existirem. Uma unidade registada como avariada deixa de contar para a quantidade existente até o gestor a voltar a pôr operacional. Uma requisição aprovada que não seja levantada até 60 minutos após o início passa a "não levantada" e conta como não comparência (D14).

**D17 - Equipamento em atraso.**
Uma requisição levantada e não devolvida até ao fim previsto fica em atraso. Enquanto tiver equipamento em atraso, o utilizador não pode fazer novas requisições de equipamento; pode continuar a reservar espaços, porque o enunciado só refere requisições. O utilizador e o gestor são notificados quando a requisição entra em atraso e, depois, uma vez por dia até à devolução.

## Indisponibilidades, alterações e notificações

**D18 - Tratamento das reservas afetadas por indisponibilidade.**
O enunciado diz que as reservas existentes "devem ser tratadas". Decidiu-se que:
- para um espaço, todos os pedidos pendentes e reservas aprovadas sobrepostos com o período de indisponibilidade são anulados com o motivo indicado pelo gestor;
- a notificação enviada a cada utilizador afetado inclui o motivo e uma lista de espaços alternativos disponíveis no mesmo período, do mesmo tipo e com lotação suficiente (dando preferência ao mesmo edifício); o sistema não faz uma nova reserva automaticamente, para não atribuir ao utilizador um espaço que pode não servir;
- para equipamento, a indisponibilidade aplica-se a unidades; se as unidades restantes não chegarem para as requisições aprovadas no período, são anuladas as requisições submetidas mais recentemente até a quantidade ser suficiente. Não é possível marcar como indisponível uma unidade que esteja levantada.
O mesmo tratamento ("tratar pedidos afetados") é usado quando se regista uma atividade letiva (D10) e quando se edita ou remove um espaço (D19).

**D19 - Edição e remoção de espaços e equipamento.**
A remoção de um espaço ou tipo de equipamento é lógica (fica desativado e deixa de aparecer nas pesquisas), para manter o histórico. As reservas futuras desse espaço são anuladas como em D18. Na edição, se a alteração do horário de utilização ou da lotação tornar inválidas reservas futuras, essas reservas são anuladas como em D18; as restantes mantêm-se.

**D20 - Notificações.**
As notificações ficam guardadas no sistema (o utilizador pode consultá-las) e são também enviadas para o email institucional. São notificados: aprovação, rejeição (com motivo), anulação (com motivo), expiração, não comparência, suspensão (início e fim), equipamento em atraso e cancelamento automático de requisições associadas. O gestor é notificado da entrada de novos pedidos pendentes nos seus espaços e equipamento.

**D21 - Motivos obrigatórios.**
A rejeição de um pedido e a marcação de uma indisponibilidade exigem um motivo. O motivo fica registado no pedido.

**D22 - Taxa de ocupação e histórico.**
A taxa de ocupação de um espaço num período escolhido pelo gestor é a soma das horas de reservas com utilização confirmada e de atividades letivas, a dividir pelo total de horas do horário de utilização do espaço nesse período, excluindo os períodos de indisponibilidade. Os pedidos nunca são apagados: os que terminam ficam no histórico com o estado final.

**D23 - Concorrência.**
A verificação de sobreposição e a aprovação (manual ou automática) de uma reserva são feitas de forma atómica, para garantir que dois pedidos submetidos ao mesmo tempo não ficam ambos aprovados para o mesmo período.

## Âmbito

**D24 - Sistema de backend.**
O enunciado pede um sistema de backend. A especificação descreve os serviços que o backend disponibiliza (através de uma API) e não inclui a interface gráfica. As interações descritas nos use cases ("o utilizador indica...", "o sistema mostra...") referem-se a pedidos e respostas da API, independentemente da aplicação cliente usada.

**D25 - Fora de âmbito.**
Não fazem parte desta versão: a integração automática com o sistema de horários dos serviços académicos (as atividades letivas são registadas pelo gestor, D10), pagamentos ou taxas de utilização, reservas por entidades externas à universidade e a gestão de consumíveis.
