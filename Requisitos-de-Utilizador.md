# Requisitos de utilizador

Os requisitos de utilizador descrevem, em linguagem natural e sem detalhes técnicos, o que o sistema reservas@UÉvora deve fazer e as restrições a que deve obedecer. Destinam-se aos clientes e aos utilizadores finais. Cada requisito de utilizador é detalhado em [Requisitos de Sistema](Requisitos-de-Sistema), onde os requisitos RSxx.y correspondem ao requisito RUxx.

Convenções: "deve" indica um requisito obrigatório e "pode" um requisito desejável. Os termos usados estão definidos no [Glossário](Glossario).

## Stakeholders

| Stakeholder | Interesse no sistema |
|---|---|
| Alunos | Reservar espaços de estudo e requisitar equipamento para trabalhos |
| Docentes | Reservar salas, laboratórios e auditórios para aulas extra, reuniões e eventos; requisitar equipamento |
| Funcionários | Reservar salas de reuniões e outros espaços; requisitar equipamento |
| Gestores dos departamentos e serviços | Gerir os espaços e o equipamento pelos quais são responsáveis, decidir pedidos, acompanhar a ocupação |
| Administradores do sistema | Configurar o sistema e atribuir a gestão dos departamentos |
| Serviços académicos | Garantir que as atividades letivas têm prioridade |
| Direção da universidade | Conhecer a taxa de utilização dos espaços |

## Requisitos funcionais

### Espaços e equipamento

**RU01 - Gestão de espaços.**
Os gestores devem poder criar, editar e remover os espaços do seu departamento ou serviço, indicando para cada espaço o edifício, o tipo, a lotação máxima, o equipamento fixo existente e o horário em que pode ser utilizado.

**RU02 - Gestão de equipamento.**
Os gestores devem poder registar o equipamento requisitável do seu departamento ou serviço (portáteis, projetores, câmaras, microfones, etc.) e a quantidade existente de cada tipo.

### Pesquisa e pedidos

**RU03 - Pesquisa de espaços disponíveis.**
Os utilizadores devem poder pesquisar os espaços disponíveis num dia e intervalo de horas, filtrando por edifício, tipo de espaço, lotação mínima e equipamento existente.

**RU04 - Pedido de reserva de espaço.**
Os utilizadores devem poder pedir a reserva de um espaço, indicando a data, a hora de início e de fim, a finalidade e o número previsto de participantes.

**RU05 - Reservas recorrentes.**
Os utilizadores devem poder pedir reservas recorrentes, todas as semanas no mesmo dia e hora, até uma data de fim.

**RU06 - Requisição de equipamento.**
Os utilizadores devem poder requisitar equipamento, de forma isolada ou associada a uma reserva de espaço.

**RU07 - Aprovação de pedidos.**
As reservas de salas de reuniões feitas por docentes e funcionários devem ser aprovadas automaticamente se o espaço estiver disponível. Os restantes pedidos devem ser aprovados ou rejeitados pelo gestor responsável, que deve indicar o motivo em caso de rejeição.

**RU08 - Restrições aos alunos.**
Os alunos só devem poder reservar alguns espaços e devem ter um limite de horas de reserva por semana.

**RU09 - Ausência de sobreposições e prioridade letiva.**
Não devem existir duas reservas aprovadas para o mesmo espaço em períodos sobrepostos. As atividades letivas devem ter prioridade sobre as restantes reservas.

### Utilização

**RU10 - Cancelamento.**
Os utilizadores devem poder cancelar as suas reservas e requisições até um determinado período antes do início.

**RU11 - Confirmação de utilização.**
No início de cada reserva, o utilizador deve confirmar a utilização do espaço. As reservas não confirmadas devem ser libertadas automaticamente e registadas como não comparência.

**RU12 - Penalização por não comparências.**
Os utilizadores com várias não comparências devem ficar impedidos de fazer novos pedidos durante algum tempo.

**RU13 - Levantamento e devolução de equipamento.**
O sistema deve registar o levantamento e a devolução do equipamento requisitado, incluindo, na devolução, o estado do equipamento e eventuais danos.

**RU14 - Equipamento em atraso.**
Os utilizadores com equipamento por devolver fora do prazo não devem poder fazer novas requisições.

**RU15 - Indisponibilidade de espaços e equipamento.**
Os gestores devem poder marcar um espaço ou equipamento como indisponível durante um período (por exemplo, manutenção ou obras). As reservas já existentes nesse período devem ser tratadas e os utilizadores afetados notificados.

### Consultas e administração

**RU16 - Consulta dos próprios pedidos.**
Os utilizadores devem poder consultar, a qualquer momento, as suas reservas e requisições e o respetivo estado.

**RU17 - Consultas dos gestores.**
Os gestores devem poder listar todas as reservas dos espaços pelos quais são responsáveis e consultar o histórico e a taxa de ocupação de cada espaço.

**RU18 - Administração.**
Os administradores devem poder registar os gestores e associá-los aos respetivos departamentos ou serviços, e gerir os departamentos, serviços e edifícios.

**RU19 - Notificações.**
O sistema deve notificar os utilizadores das alterações aos seus pedidos (aprovação, rejeição, anulação, não comparência, suspensão, atrasos) e os gestores dos novos pedidos que têm de decidir.

**RU20 - Parâmetros do sistema.**
Os administradores devem poder alterar os prazos e limites usados pelo sistema (prazo de cancelamento, limite semanal dos alunos, número de não comparências, duração da suspensão, etc.).

**RU21 - Acesso.**
Os membros da comunidade académica devem aceder ao sistema com as suas credenciais institucionais.

## Requisitos não funcionais (objetivos)

Os objetivos abaixo exprimem intenções dos utilizadores. Em [Requisitos de Sistema](Requisitos-de-Sistema#requisitos-não-funcionais) cada objetivo é associado a requisitos não funcionais verificáveis.

**RNU01 - Rapidez.** A pesquisa de espaços e o pedido de reserva devem ser rápidos, mesmo nos períodos de maior procura (início de semestre e épocas de avaliação).

**RNU02 - Disponibilidade.** O sistema deve estar disponível sempre que a comunidade académica precisa dele, em especial durante o horário letivo.

**RNU03 - Fiabilidade das reservas.** Uma reserva aprovada não deve ser perdida nem atribuída a outra pessoa.

**RNU04 - Segurança e privacidade.** Cada utilizador só deve ver e alterar o que lhe diz respeito, e os dados pessoais devem ser tratados de acordo com a lei.

**RNU05 - Integração.** O sistema deve poder ser usado por diferentes aplicações cliente (web, móvel), uma vez que é um sistema de backend.

**RNU06 - Rastreabilidade.** Deve ser possível saber quem aprovou, rejeitou, anulou ou alterou cada pedido e quando.
