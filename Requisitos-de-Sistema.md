# Requisitos de sistema

Os requisitos de sistema detalham os [Requisitos de Utilizador](Requisitos-de-Utilizador) e definem de forma exata o que deve ser implementado. Destinam-se à equipa de desenvolvimento. O requisito RSxx.y detalha o requisito de utilizador RUxx. Quando um requisito resulta de uma decisão sobre um aspeto em aberto do enunciado, é indicada a decisão correspondente (Dxx, ver [Interpretação e Decisões](Decisoes-e-Interpretacao)). A coluna "Use cases" indica onde o requisito é descrito em detalhe.

Os valores entre parêntesis retos, como [24 horas], são parâmetros do sistema (D04) com o valor por omissão indicado.

## Requisitos funcionais

### RU01 - Gestão de espaços

| Id | Requisito | Use cases |
|---|---|---|
| RS01.1 | O sistema deve permitir a um gestor criar um espaço, indicando: código (único), nome, edifício, tipo (sala de aula, laboratório, auditório, sala de reuniões, sala de estudo ou outro), lotação máxima (inteiro maior que zero), equipamento fixo (lista de designações com quantidade), horário de utilização (um ou mais períodos por dia da semana) e se é reservável por alunos. O espaço fica associado ao departamento ou serviço do gestor. | [UC10](UC10-Gerir-espacos) |
| RS01.2 | O sistema deve rejeitar a criação de um espaço com um código já existente, sem edifício válido, com lotação inválida ou com períodos de horário em que a hora de fim não é posterior à hora de início. | UC10 |
| RS01.3 | O sistema deve permitir ao gestor editar qualquer característica de um espaço do seu departamento, exceto o código. | UC10 |
| RS01.4 | Se a alteração do horário de utilização ou da lotação tornar inválidas reservas futuras (fora do novo horário ou com mais participantes que a nova lotação), essas reservas devem ser anuladas e os utilizadores notificados (RS15.3). (D19) | UC10, [UC15](UC15-Tratar-pedidos-afetados) |
| RS01.5 | A remoção de um espaço deve ser lógica: o espaço fica inativo, deixa de aparecer nas pesquisas e não aceita pedidos, mas mantém o histórico. As reservas futuras devem ser anuladas (RS15.3). (D19) | UC10, UC15 |
| RS01.6 | Um gestor só pode criar, editar ou remover espaços do departamento ou serviço a que está associado. (D02) | UC10 |

### RU02 - Gestão de equipamento

| Id | Requisito | Use cases |
|---|---|---|
| RS02.1 | O sistema deve permitir a um gestor criar um tipo de equipamento, indicando designação, descrição e se é requisitável por alunos. O tipo fica associado ao departamento ou serviço do gestor. (D15) | [UC11](UC11-Gerir-equipamento) |
| RS02.2 | O sistema deve permitir ao gestor adicionar unidades a um tipo de equipamento, cada uma com um número de inventário único, e alterar o estado de uma unidade (operacional, avariada, abatida). | UC11 |
| RS02.3 | A quantidade existente de um tipo de equipamento deve ser calculada como o número de unidades no estado operacional. (D15) | UC11 |
| RS02.4 | A remoção de um tipo de equipamento deve ser lógica e as requisições futuras desse tipo devem ser anuladas (RS15.3). Não é possível remover um tipo com unidades levantadas. (D19) | UC11, UC15 |

### RU03 - Pesquisa de espaços disponíveis

| Id | Requisito | Use cases |
|---|---|---|
| RS03.1 | O sistema deve receber como critérios obrigatórios a data, a hora de início e a hora de fim, e como critérios opcionais o edifício, o tipo de espaço, a lotação mínima e uma ou mais designações de equipamento fixo. | [UC02](UC02-Pesquisar-espacos-disponiveis) |
| RS03.2 | O sistema deve devolver os espaços ativos que satisfazem todos os critérios, cujo horário de utilização contém o intervalo pedido e que não têm, nesse intervalo, reservas aprovadas, atividades letivas nem indisponibilidades. Pedidos pendentes não tornam um espaço indisponível. (D06) | UC02 |
| RS03.3 | Para cada espaço devolvido, o sistema deve indicar código, nome, edifício, tipo, lotação, equipamento fixo e se a reserva será aprovada automaticamente para o utilizador que pesquisa. | UC02 |
| RS03.4 | Se quem pesquisa for um aluno, o sistema só deve devolver espaços reserváveis por alunos. (D09) | UC02 |
| RS03.5 | Se o intervalo for inválido (fim não posterior ao início, data no passado ou para além da antecedência máxima [90 dias]), o sistema deve devolver um erro e nenhum resultado. | UC02 |

### RU04 - Pedido de reserva de espaço

| Id | Requisito | Use cases |
|---|---|---|
| RS04.1 | O sistema deve receber: espaço, data, hora de início, hora de fim, finalidade (texto obrigatório) e número previsto de participantes. | [UC03](UC03-Pedir-reserva-de-espaco) |
| RS04.2 | O sistema deve recusar o pedido se: o espaço estiver inativo; as horas não respeitarem a granularidade [30 minutos] ou a duração mínima; o intervalo não estiver contido no horário de utilização; a data estiver no passado ou para além da antecedência máxima [90 dias]; o número de participantes exceder a lotação; ou o espaço não estiver disponível (RS03.2). (D05) | UC03 |
| RS04.3 | Antes de aceitar o pedido, o sistema deve verificar a elegibilidade do utilizador (RS08.2, RS12.2). | UC03, [UC04](UC04-Verificar-elegibilidade-do-utilizador) |
| RS04.4 | Um pedido aceite deve ficar no estado "aprovado" se a regra de aprovação automática se aplicar (RS07.1), ou no estado "pendente" caso contrário. O sistema deve devolver o identificador e o estado do pedido. | UC03 |
| RS04.5 | Um pedido pendente que não seja decidido até à hora de início deve passar ao estado "expirado" e o utilizador deve ser notificado. (D08) | [UC24](UC24-Expirar-pedidos-pendentes) |

### RU05 - Reservas recorrentes

| Id | Requisito | Use cases |
|---|---|---|
| RS05.1 | Num pedido de reserva, o utilizador deve poder indicar recorrência semanal e uma data de fim, até ao máximo de [6 meses] a contar da primeira ocorrência. (D11) | [UC05](UC05-Pedir-reserva-recorrente) |
| RS05.2 | O sistema deve gerar uma ocorrência por semana, no mesmo dia da semana e com as mesmas horas, e verificar a disponibilidade e o limite semanal (no caso dos alunos) de cada ocorrência. | UC05 |
| RS05.3 | Se alguma ocorrência não puder ser reservada, o sistema deve indicar quais e porquê, e o utilizador deve poder submeter apenas as ocorrências válidas ou desistir. | UC05 |
| RS05.4 | As ocorrências submetidas devem ficar associadas a uma série. O gestor decide a série inteira (RS07.4); depois, cada ocorrência pode ser cancelada ou anulada individualmente. | UC05, [UC12](UC12-Decidir-pedido-pendente) |

### RU06 - Requisição de equipamento

| Id | Requisito | Use cases |
|---|---|---|
| RS06.1 | O sistema deve receber: data e hora de início, data e hora de fim, finalidade e uma ou mais linhas, cada uma com um tipo de equipamento e uma quantidade. A duração não pode exceder [7 dias]. (D15) | [UC06](UC06-Requisitar-equipamento) |
| RS06.2 | Uma requisição pode ser associada a uma reserva de espaço do mesmo utilizador; nesse caso o período é, por omissão, o da reserva. | UC06, UC03 |
| RS06.3 | Para cada linha, o sistema deve verificar que a quantidade pedida não excede a quantidade disponível no período: unidades operacionais, menos unidades comprometidas em requisições aprovadas ou levantadas sobrepostas, menos unidades indisponíveis. (D15) | UC06 |
| RS06.4 | Antes de aceitar a requisição, o sistema deve verificar a elegibilidade do utilizador (RS08.3, RS12.2, RS14.2). | UC06, UC04 |
| RS06.5 | Todas as requisições aceites ficam no estado "pendente" até decisão do gestor responsável pelo equipamento. Se a requisição incluir equipamento de mais de um departamento, o sistema deve criar uma requisição por departamento. (D15) | UC06 |
| RS06.6 | Se a reserva de espaço associada for cancelada, rejeitada, anulada, expirar ou ficar como não comparência, a requisição associada (se ainda não tiver sido levantada) deve ser cancelada e o utilizador notificado. (D15) | UC07, UC12, UC15, UC22, UC24 |

### RU07 - Aprovação de pedidos

| Id | Requisito | Use cases |
|---|---|---|
| RS07.1 | Um pedido de reserva deve ser aprovado automaticamente se o espaço estiver disponível e: (a) o espaço for uma sala de reuniões e o utilizador for docente ou funcionário; ou (b) o utilizador for gestor do departamento ou serviço responsável pelo espaço. (D07) | UC03 |
| RS07.2 | O sistema deve permitir ao gestor listar os pedidos pendentes dos espaços e equipamento do seu departamento, por ordem de submissão. (D06) | UC12 |
| RS07.3 | O gestor deve poder aprovar ou rejeitar um pedido pendente. A rejeição exige um motivo, que fica registado. A aprovação só é possível se o espaço ou o equipamento continuar disponível. (D21) | UC12 |
| RS07.4 | Para uma série recorrente, a decisão aplica-se a todas as ocorrências pendentes da série; ocorrências que já não estejam disponíveis são rejeitadas automaticamente com o motivo correspondente. (D11) | UC12 |
| RS07.5 | Ao aprovar uma reserva, o sistema deve rejeitar automaticamente os pedidos pendentes sobrepostos para o mesmo espaço, com o motivo "espaço já reservado para este período", e notificar os utilizadores. (D06) | UC12 |
| RS07.6 | Cada decisão deve registar o gestor que a tomou e a data e hora. | UC12 |

### RU08 - Restrições aos alunos

| Id | Requisito | Use cases |
|---|---|---|
| RS08.1 | Cada espaço tem um indicador "reservável por alunos" e cada tipo de equipamento um indicador "requisitável por alunos", definidos pelo gestor. (D09) | UC10, UC11 |
| RS08.2 | O sistema deve recusar um pedido de reserva de um aluno se o espaço não for reservável por alunos ou se a soma das horas das reservas pendentes e aprovadas do aluno na semana (segunda a domingo) da reserva, incluindo a nova, exceder o limite [6 horas]. (D09) | UC04 |
| RS08.3 | O sistema deve recusar uma requisição de um aluno que inclua tipos de equipamento não requisitáveis por alunos. (D09) | UC04 |

### RU09 - Ausência de sobreposições e prioridade letiva

| Id | Requisito | Use cases |
|---|---|---|
| RS09.1 | O sistema nunca deve ter duas reservas aprovadas (incluindo atividades letivas) para o mesmo espaço com períodos sobrepostos. Dois períodos sobrepõem-se se o início de cada um for anterior ao fim do outro. | UC03, UC12, [UC13](UC13-Registar-atividade-letiva) |
| RS09.2 | A verificação de disponibilidade e a aprovação devem ser feitas de forma atómica. (D23) | UC03, UC12 |
| RS09.3 | O gestor deve poder registar atividades letivas nos espaços do seu departamento, com unidade curricular, docente responsável e período, de forma única ou recorrente semanal. As atividades letivas ficam aprovadas no registo e não estão sujeitas à antecedência máxima. (D10) | UC13 |
| RS09.4 | Ao registar uma atividade letiva, os pedidos pendentes e as reservas aprovadas não letivas sobrepostos devem ser anulados (RS15.3). O registo deve ser recusado se houver outra atividade letiva sobreposta. (D10) | UC13, UC15 |

### RU10 - Cancelamento

| Id | Requisito | Use cases |
|---|---|---|
| RS10.1 | O utilizador deve poder cancelar um pedido seu no estado "pendente" a qualquer momento antes do início. (D12) | [UC07](UC07-Cancelar-pedido) |
| RS10.2 | O utilizador deve poder cancelar uma reserva ou requisição sua no estado "aprovado" até [24 horas] antes do início; depois disso o cancelamento deve ser recusado. (D12) | UC07 |
| RS10.3 | Numa série recorrente, o utilizador deve poder cancelar uma ocorrência ou todas as ocorrências futuras que ainda possam ser canceladas. | UC07 |
| RS10.4 | O cancelamento de uma reserva deve cancelar as requisições associadas (RS06.6). | UC07 |

### RU11 - Confirmação de utilização

| Id | Requisito | Use cases |
|---|---|---|
| RS11.1 | O utilizador que fez a reserva deve poder confirmar a utilização entre [15 minutos] antes e [15 minutos] depois da hora de início. O sistema regista a data e hora da confirmação. (D13) | [UC08](UC08-Confirmar-utilizacao-de-espaco) |
| RS11.2 | Uma reserva aprovada não confirmada até [15 minutos] depois do início deve passar ao estado "não comparência"; o espaço fica disponível para o resto do período. As atividades letivas não exigem confirmação. (D10, D13) | [UC22](UC22-Libertar-reservas-nao-confirmadas) |

### RU12 - Penalização

| Id | Requisito | Use cases |
|---|---|---|
| RS12.1 | Quando um utilizador atinge [3] não comparências (reservas não confirmadas e requisições não levantadas) nos últimos [60 dias], o sistema deve criar uma suspensão de [30 dias] e notificar o utilizador. (D14) | UC22, [UC23](UC23-Controlar-requisicoes-de-equipamento) |
| RS12.2 | Um utilizador com suspensão ativa não pode fazer novos pedidos de reserva nem requisições. Os pedidos existentes mantêm-se. (D14) | UC04 |

### RU13 - Levantamento e devolução

| Id | Requisito | Use cases |
|---|---|---|
| RS13.1 | O gestor deve poder registar o levantamento de uma requisição aprovada, indicando o número de inventário de cada unidade entregue; o número de unidades de cada tipo tem de coincidir com a quantidade aprovada e as unidades têm de estar operacionais e livres. A requisição passa a "levantada". (D16) | [UC16](UC16-Registar-levantamento-de-equipamento) |
| RS13.2 | O gestor deve poder registar a devolução, indicando para cada unidade o estado (bom, com danos, avariado) e a descrição dos danos, se existirem. Uma unidade registada como avariada passa ao estado "avariada". Quando todas as unidades estão devolvidas, a requisição passa a "devolvida". (D16) | [UC17](UC17-Registar-devolucao-de-equipamento) |
| RS13.3 | Uma requisição aprovada não levantada até [60 minutos] após o início deve passar a "não levantada" e contar como não comparência. (D16) | UC23 |

### RU14 - Equipamento em atraso

| Id | Requisito | Use cases |
|---|---|---|
| RS14.1 | Uma requisição levantada que não esteja totalmente devolvida no fim previsto deve ser considerada em atraso; o utilizador e o gestor devem ser notificados nesse momento e depois diariamente até à devolução. (D17) | UC23 |
| RS14.2 | Um utilizador com alguma requisição em atraso não pode fazer novas requisições de equipamento. (D17) | UC04 |

### RU15 - Indisponibilidade

| Id | Requisito | Use cases |
|---|---|---|
| RS15.1 | O gestor deve poder marcar um espaço do seu departamento como indisponível, indicando início, fim e motivo (obrigatório). (D21) | [UC14](UC14-Marcar-indisponibilidade) |
| RS15.2 | O gestor deve poder marcar uma ou mais unidades de equipamento como indisponíveis, com início, fim e motivo. Não é possível marcar uma unidade levantada. (D18) | UC14 |
| RS15.3 | Tratamento de pedidos afetados: para um espaço, todos os pedidos pendentes e reservas aprovadas sobrepostos devem passar ao estado "anulado" com o motivo; para equipamento, devem ser anuladas as requisições aprovadas submetidas mais recentemente até a quantidade disponível ser suficiente. As requisições associadas a reservas anuladas são canceladas. (D18) | UC15 |
| RS15.4 | Cada utilizador afetado deve receber uma notificação com o motivo e, no caso de espaços, uma lista de até 5 espaços alternativos disponíveis no mesmo período, do mesmo tipo e com lotação suficiente, com preferência pelo mesmo edifício. (D18) | UC15 |

### RU16 - Consulta dos próprios pedidos

| Id | Requisito | Use cases |
|---|---|---|
| RS16.1 | O utilizador deve poder listar as suas reservas e requisições, filtrando por estado e por intervalo de datas, e ver o detalhe de cada uma (dados do pedido, estado, motivo de rejeição ou anulação, decisor). | [UC09](UC09-Consultar-os-meus-pedidos) |
| RS16.2 | O utilizador deve poder consultar as suas notificações, a sua suspensão ativa (se existir) e as horas já reservadas na semana (no caso dos alunos). | UC09 |

### RU17 - Consultas dos gestores

| Id | Requisito | Use cases |
|---|---|---|
| RS17.1 | O gestor deve poder listar as reservas dos espaços do seu departamento, filtrando por espaço, estado e intervalo de datas. | [UC18](UC18-Consultar-reservas-e-ocupacao) |
| RS17.2 | O gestor deve poder consultar o histórico de um espaço (todos os pedidos passados, com estado final) e a taxa de ocupação num período, calculada como definido em D22. | UC18 |
| RS17.3 | O gestor deve poder listar as requisições do equipamento do seu departamento, incluindo as que estão em atraso. | UC18 |

### RU18 - Administração

| Id | Requisito | Use cases |
|---|---|---|
| RS18.1 | O administrador deve poder criar, editar e desativar departamentos e serviços (código, nome, tipo) e edifícios (código, nome, morada). (D03) | [UC19](UC19-Gerir-departamentos-servicos-e-edificios) |
| RS18.2 | O administrador deve poder registar como gestor um docente ou funcionário existente, associando-o a um departamento ou serviço, e remover essa associação. Um aluno não pode ser gestor. Cada gestor está associado a um só departamento ou serviço. (D02) | [UC20](UC20-Registar-gestor) |
| RS18.3 | Não é possível desativar um departamento que tenha espaços ou equipamento ativos. | UC19 |

### RU19 - Notificações

| Id | Requisito | Use cases |
|---|---|---|
| RS19.1 | Cada notificação deve ser guardada no sistema, associada ao destinatário e ao pedido a que se refere, e enviada para o email institucional do destinatário. (D20) | UC12, UC15, UC22, UC23, UC24 |
| RS19.2 | Devem ser notificados os eventos indicados em D20. | todos os anteriores |

### RU20 - Parâmetros do sistema

| Id | Requisito | Use cases |
|---|---|---|
| RS20.1 | O administrador deve poder consultar e alterar os parâmetros indicados em D04. Os valores têm de ser inteiros positivos. As alterações aplicam-se apenas a pedidos feitos depois da alteração. | [UC21](UC21-Configurar-parametros) |

### RU21 - Acesso

| Id | Requisito | Use cases |
|---|---|---|
| RS21.1 | Os utilizadores devem autenticar-se através do serviço de autenticação da UÉ. No primeiro acesso, o sistema deve criar a conta com número, nome, email institucional e tipo (aluno, docente ou funcionário) devolvidos por esse serviço. (D01) | [UC01](UC01-Autenticar-se) |
| RS21.2 | Todas as operações, exceto a autenticação, exigem um utilizador autenticado, e cada operação só é permitida aos perfis indicados nos use cases. | UC01 |

## Requisitos não funcionais

Cada requisito não funcional verificável está associado a um objetivo (RNUxx) dos [Requisitos de Utilizador](Requisitos-de-Utilizador#requisitos-não-funcionais-objetivos).

### Requisitos do produto

| Id | Requisito | Objetivo |
|---|---|---|
| RNF01 | Com 200 utilizadores simultâneos, 95% das pesquisas de disponibilidade e dos pedidos de reserva devem ter resposta em menos de 2 segundos. | RNU01 |
| RNF02 | O sistema deve estar disponível pelo menos 99,5% do tempo em cada mês, entre as 8h00 e as 22h00 de segunda a sábado. As manutenções planeadas devem ser feitas fora deste horário. | RNU02 |
| RNF03 | Em nenhum teste de carga com pedidos simultâneos para o mesmo espaço e período pode resultar mais de uma reserva aprovada (ver RS09.2). | RNU03 |
| RNF04 | Os pedidos aceites pelo sistema não podem ser perdidos em caso de falha: devem ser guardados de forma persistente antes de ser devolvida a resposta. Deve ser feita uma cópia de segurança diária, conservada durante 30 dias. | RNU03 |
| RNF05 | Toda a comunicação com o sistema deve usar HTTPS. Cada pedido à API deve ser autorizado de acordo com o perfil do utilizador; um utilizador não pode ler nem alterar pedidos de outros utilizadores, exceto o gestor responsável. | RNU04 |
| RNF06 | O backend deve disponibilizar os seus serviços através de uma API REST com mensagens em JSON, documentada em formato OpenAPI. | RNU05 |
| RNF07 | Todas as operações que alteram o estado de um pedido, de um espaço ou de equipamento devem ficar registadas com o autor, a data e hora e a operação, durante pelo menos 5 anos. | RNU06 |

### Requisitos organizacionais

| Id | Requisito | Objetivo |
|---|---|---|
| RNF08 | A autenticação deve ser feita através do serviço de autenticação institucional da Universidade de Évora (ver RS21.1). | RNU04 |
| RNF09 | Todas as datas e horas devem ser tratadas no fuso horário de Lisboa (Europe/Lisbon), incluindo as mudanças de hora. | RNU03 |
| RNF10 | O projeto deve ser gerido no GitHub (código, wiki e tarefas). O backend deve ser desenvolvido em Java e as classes do domínio devem ter testes unitários em JUnit. | - |

### Requisitos externos

| Id | Requisito | Objetivo |
|---|---|---|
| RNF11 | O tratamento de dados pessoais deve cumprir o Regulamento Geral sobre a Proteção de Dados (RGPD): só são guardados os dados necessários (número, nome, email institucional e tipo) e os dados de utilizadores que deixem a universidade são anonimizados depois do período de conservação do histórico. | RNU04 |
| RNF12 | O envio de emails deve ser feito através do servidor de correio institucional da UÉ. | RNU02 |
