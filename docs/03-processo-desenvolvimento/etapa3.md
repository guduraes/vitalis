# **3\. PROCESSO DE DESENVOLVIMENTO**

**3.1 Abordagem Escolhida: Scrum**

A abordagem escolhida para o desenvolvimento do projeto é o Scrum, framework ágil iterativo e incremental voltado à entrega contínua de valor em cenários de requisitos evolutivos, combinado à prototipação evolutiva.

**3.2 Justificativa**

Sistemas interativos voltados a necessidades humanas reais operam em ambientes sujeitos a mudanças frequentes de requisitos, descobertas durante o uso e restrições específicas de domínio. Processos orientados a planos rígidos e extensos mostram-se pouco eficientes quando os requisitos não podem ser totalmente congelados no início; por isso, adotam-se processos incrementais e iterativos nos quais o produto evolui por meio de versões sucessivas, incorporando feedback real dos usuários e reduzindo riscos.

No projeto Vitalis, o Scrum justifica-se por:

1. **Versatilidade para novas funcionalidades:** permite incorporar com naturalidade demandas emergentes identificadas durante validações — como exercícios de treino funcional, novos alertas de segurança ou melhorias no fluxo de navegação — sem interromper o avanço do produto.  
2. **Facilidade para alterar funcionalidades existentes:** como a usabilidade para públicos com limitações motoras ou cognitivas e as regras de recomendação exigem ajustes constantes após testes e pareceres de profissionais de saúde e acessibilidade, os ciclos curtos (Sprints) facilitam refatorações e redefinições de prioridade com baixo custo de adaptação.  
3. **Alinhamento à entrega incremental:** permite transformar necessidades reais em incrementos testáveis e verificáveis, mantendo transparência sobre o progresso e foco na qualidade (usabilidade, acessibilidade e segurança das orientações).

**3.3 Product Backlog (Scrum)**

O Product Backlog abaixo consolida as funcionalidades e requisitos do Vitalis em Histórias de Usuário, priorizadas para entrega incremental (do núcleo essencial do MVP às expansões e refinamentos contínuos).

| ID | Prioridade | Épico / Módulo | História de Usuário | Critérios de Aceitação Principais |
| :---- | :---- | :---- | :---- | :---- |
| PB-01 | Alta (MVP) | Cadastro | Como usuário (idoso, PCD ou com comorbidade), quero cadastrar meu perfil e informar idade, objetivos, nível de condicionamento, limitações físicas e comorbidades, para que o sistema considere minha realidade desde o início. | Formulário em etapas com campos obrigatórios claros, prevenção de erros, feedback de salvamento e linguagem acessível. |
| PB-02 | Alta (MVP) | Treinos Adaptados com IA | Como usuário com restrições físicas ou de saúde, quero receber recomendações diárias de exercícios adaptadas ao meu perfil com alertas de segurança, para que eu possa me exercitar com mais confiança e menos risco. | Exibe rotina do dia com tempo, intensidade, grupo muscular, alertas específicos por condição e aviso claro de que não substitui avaliação profissional. |
| PB-03 | Alta (MVP) | Execução e Acompanhamento | Como usuário durante o treino, quero acessar instruções passo a passo, cronômetro e marcar atividades como concluídas, para que eu execute os movimentos corretamente e acompanhe minha evolução. | Instruções simples/visuais, controle de execução/conclusão com confirmação textual e registro no histórico do usuário. |
| PB-04 | Alta (MVP) | Acessibilidade e Usabilidade | Como usuário com baixa familiaridade digital ou limitações motoras/visuais, quero navegar por uma interface clara, legível e compatível com recursos de acessibilidade, para que eu use o aplicativo de forma autônoma. | Contraste adequado, tipografia legível, áreas de toque confortáveis, indicações não dependentes apenas de cor e fluxos simplificados. |
| PB-05 | Alta (MVP) | Privacidade e Segurança | Como usuário que informa dados pessoais e de saúde, quero ter meus dados protegidos e saber como são utilizados, para que eu confie na plataforma ao registrar minhas informações. | Transmissão via HTTPS, separação/proteção de dados sensíveis e comunicação transparente sobre privacidade e consentimento. |
| PB-06 | Média | Nutrição e Hábitos | Como usuário que busca hábitos saudáveis, quero registrar refeições, acompanhar macronutrientes e ver sugestões adaptadas às minhas restrições, para que eu integre alimentação e atividade física em um só lugar. | Exibe calorias e macronutrientes diários e sugestões compatíveis com restrições alimentares comuns às comorbidades mapeadas. |
| PB-07 | Média | Assistente de Dúvidas (IA) | Como usuário com dúvidas sobre o uso do app ou conceitos gerais de bem-estar, quero interagir com um assistente de dúvidas e atalhos frequentes, para que eu esclareça pontos simples rapidamente. | Responde perguntas frequentes em linguagem simples, sinaliza limites da orientação automatizada e evita respostas técnicas confusas. |
| PB-08 | Média | Relatório Exportável | Como usuário ou cuidador, quero visualizar o resumo do progresso e exportar um relatório em PDF com histórico de atividades e métricas, para que eu possa compartilhar esses dados em consultas médicas. | Gera PDF consolidado com período, atividades realizadas e dados registrados de forma legível e organizada. |
| PB-09 | Média | Treino Funcional e Refinamentos | Como usuário que precisa de ganhos funcionais no dia a dia, quero ter acesso a exercícios de treino funcional adaptados e telas ainda mais diretas, para que eu ganhe mobilidade e autonomia funcional. | Inclui exercícios funcionais validados e revisa telas com maior complexidade para simplificar a jornada. |
| PB-10 | Baixa (Evolução) | Monitoramento IoT / Wearables | Como usuário com smartwatch ou sensor compatível, quero conectar meu dispositivo para acompanhar frequência cardíaca e esforço em tempo real, para que o app alerte caso eu ultrapasse uma zona segura. | Integra via Bluetooth Low Energy/Wi-Fi ou plataformas de saúde, exibe indicadores de esforço e dispara alerta de desaceleração quando aplicável. |
| PB-11 | Baixa (Evolução) | Acompanhamento de Cuidador | Como familiar ou cuidador autorizado, quero acompanhar marcos e alertas relevantes do usuário sob minha responsabilidade, para que eu apoie sua rotina com segurança e privacidade. | Acesso condicionado à autorização/permissão do usuário, exibindo apenas informações pertinentes e preservando a privacidade. |
