# Assistente de Planejamento com IA

Um assistente que transforma qualquer objetivo, de estudo, carreira ou negócio, em um plano executável, com Planner no Notion e 5 habilidades reutilizáveis.

## O problema que resolve

Muita gente sabe o que quer, mas trava em transformar o objetivo em plano, encaixar na rotina, prever o que pode dar errado e acompanhar o progresso sem recomeçar do zero a cada semana.

## O diferencial

O assistente não dá uma resposta pronta. Ele segue um método fixo:
1. Esclarece o objetivo
2. Transforma em plano de ação
3. Adapta à rotina
4. Antecipa obstáculos
5. Revisa o progresso com evidência

As habilidades servem para qualquer objetivo. O próximo já começa com o método pronto.

## Recursos usados e por que

- **Notion (plano gratuito):** Planner com 5 bases ligadas. Escolhido porque guarda estrutura, relações e histórico.
- **ChatGPT:** Executa as habilidades, lê o Planner via plugin, sem copiar e colar. Escolhido porque entende instrução e mantém contexto.
- **Tarefa agendada do ChatGPT:** Revisão semanal dos objetivos ativos, sem alterar registros no Notion. Escolhida para preparar a semana seguinte.
- **Plugin Notion + ChatGPT:** Ler objetivos e tarefas do Planner para adaptar o plano à rotina e atualizar campos como data e prioridade, sempre com proposta para aprovação.

## Instruções aplicadas

- Sempre mostrar proposta antes de alterar qualquer registro
- Não inventar prazo, motivo ou evidência
- Não atribuir data antes de encaixar na rotina
- Priorizar por: Importância, urgência, sequência ou dependências e capacidade sustentável
- Obstáculo sempre com Plano B e Alerta concreto
- Progresso só com evidência, separado por Tipo

## Estrutura do Planner

### 1. Objetivos
Propriedades: Nome, Status (Selecionar: Ativo, Concluído, Pausado), Prazo (Data), Por que (Texto)

### 2. Plano de Ação
Propriedades: Nome, Status (Selecionar: Pendente, Em andamento, Concluída), Objetivo (Relação com Objetivos, bidirecional), Evidência de conclusão (Texto)

### 3. Rotina
Propriedades: Nome, Dia (Data), Prioridade (Selecionar: Alta, Média, Baixa), Tarefa (Relação com Plano de Ação, bidirecional)

### 4. Obstáculos
Propriedades: Nome, Prazo (Data), Plano B (Texto), Alerta (Texto)
Regra da Trilha: propriedades dessa etapa são Prazo, Obstáculos, Plano B e Alerta.

### 5. Evidências de Progresso
Propriedades: Nome, Tipo (Selecionar: Medição, Ação concluída, Marco, Observação), Valor (Número genérico), Objetivo (Relação com Objetivos, bidirecional)
Valor é número genérico para permitir reutilização com diferentes métricas, não só porcentagem.
Tipo serve para separar o registro e filtrar depois.
Para usar data do diário, usar rollup puxando a data da base relacionada de dias planejados ou diário.
Visualização vinculada: os dados continuam compartilhados, a forma de exibição pode mudar em cada cópia.

## As 5 habilidades

### 1. Esclarecer e registrar o objetivo
Quando usar: objetivo novo, vago ou não registrado.
Faz: 4 perguntas - objetivo em 1 frase, por que importa, prazo realista, como vai saber que concluiu. Preenche Objetivos. Não cria plano ainda.

### 2. Transformar o objetivo em plano de ação
Quando usar: objetivo já claro e Ativo.
Faz: quebra em 5 a 7 tarefas, em ordem de sequência / dependência, com Evidência de conclusão simples. Não atribui data ainda.

### 3. Adaptar o plano à rotina
Quando usar: plano já existe.
Faz: prioriza por importância, urgência, sequência e capacidade sustentável. Distribui só o que cabe na semana. Só agora atribui Dia / duração / frequência.

### 4. Antecipar obstáculos e definir alternativas
Quando usar: plano já encaixado na rotina.
Faz: para cada tarefa, obstáculo + Plano B + Alerta + Prazo 1 dia antes.

### 5. Revisar o progresso
Quando usar: revisão semanal.
Faz: lê Evidências filtradas pelo objetivo ativo, separa por Tipo, compara feito x planejado, mostra Avançou / Travou / Próximo passo.

## Demonstração prática - Dados fictícios

Objetivo fictício: Mariana, 32 anos, quer lançar em 90 dias uma loja online de marmitas saudáveis, vendendo 50 marmitas por semana, trabalhando sozinha.

### Teste 1 - Esclarecer
Objetivo: Lançar loja online de marmitas saudáveis
Por que: Ter renda extra trabalhando sozinha e vender 50 marmitas por semana
Prazo: 08/03/2027
Status: Ativo
Como vou saber: Loja no ar + 50 marmitas vendidas na primeira semana

### Teste 2 - Plano de ação
1. Definir cardápio de 5 marmitas | Evidência: Cardápio com custo e preço definidos
2. Testar 2 receitas | Evidência: 2 receitas testadas e aprovadas
3. Criar Instagram e cardápio digital | Evidência: Página no ar com cardápio
4. Comprar embalagens | Evidência: 100 embalagens compradas
5. Vender primeira semana piloto | Evidência: 50 marmitas vendidas

### Teste 3 - Rotina
Segunda 10/03 - Testar 2 receitas - Alta - Destrava o cardápio
Quarta 12/03 - Criar Instagram - Média - Depois do cardápio
Sábado 14/03 - Comprar embalagens - Baixa - Pode esperar

### Teste 4 - Obstáculos
Falta de tempo na semana | Prazo 09/03/2027 | Plano B: Testar 1 receita no sábado de manhã | Alerta: Se na quarta ainda não testou nenhuma receita, usar o Plano B

### Teste 5 - Revisão
Avançou: 2 receitas testadas, Valor 2, Tipo Ação concluída
Travou: Nada ainda
Próximo passo: Criar Instagram e cardápio digital na quarta

## Prints
- Print 1: Planner com 5 bases
- Print 2: Habilidade 1 respondendo
- Print 3: Revisão semanal

> Todos os dados são fictícios. Nenhum dado pessoal ou Planner original foi usado.
