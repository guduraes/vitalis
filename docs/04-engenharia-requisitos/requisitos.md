# **4\. ESPECIFICAÇÃO DE REQUISITOS**

## **4.1. Requisitos Funcionais (RF)**

| Código | Requisito | Descrição |
| :---: | :---: | :---: |
| RF01 | Cadastro de usuários | O sistema deverá permitir que o usuário realize seu cadastro e informe dados pessoais, condições de saúde, comorbidades e limitações físicas. |
| RF02 | Geração de treinos personalizados | O sistema deverá utilizar inteligência artificial para gerar sugestões de treinos adaptados ao perfil e às condições físicas do usuário, respeitando os critérios de validação profissional. |
| RF03 | Consulta e execução de exercícios | O sistema deverá apresentar os exercícios recomendados, contendo instruções de execução, intensidade e duração, permitindo que o usuário registre as atividades concluídas. |
| RF04 | Integração com dispositivos IoT | O sistema deverá permitir a conexão com dispositivos inteligentes compatíveis para receber informações como frequência cardíaca, quantidade de passos e gasto calórico. |
| RF05 | Acompanhamento nutricional | O sistema deverá permitir o registro e acompanhamento de dietas previamente orientadas por nutricionistas, apresentando refeições, horários e informações nutricionais. |
| RF06 | Assistente virtual com IA | O sistema deverá disponibilizar um assistente virtual para responder dúvidas relacionadas à utilização do aplicativo e informações gerais sobre bem-estar. |
| RF07 | Histórico de atividades | O sistema deverá armazenar e apresentar o histórico de exercícios realizados e informações de monitoramento disponíveis. |
| RF08 | Exportação de relatórios | O sistema deverá permitir a geração de relatórios em PDF contendo o histórico de atividades e os dados de monitoramento disponíveis. |

 

 

## 

## 

## **4.2. Requisitos Não Funcionais (RNF)**

| Código | Categoria | Descrição |
| :---: | :---: | :---: |
| RNF01 | Usabilidade e acessibilidade | O aplicativo deverá apresentar interface intuitiva, linguagem simples, textos legíveis, contraste adequado e instruções visuais, considerando as necessidades de pessoas idosas e com limitações físicas. |
| RNF02 | Segurança e privacidade | O sistema deverá proteger os dados pessoais e de saúde dos usuários, utilizando mecanismos de controle de acesso e comunicação segura, respeitando a LGPD. |
| RNF03 | Desempenho | O sistema deverá apresentar as principais telas e informações solicitadas em até 3 segundos, considerando condições normais de conexão e funcionamento. |
| RNF04 | Compatibilidade | O aplicativo deverá funcionar em dispositivos móveis compatíveis com os sistemas operacionais definidos para o projeto. |
| RNF05 | Confiabilidade | As recomendações de exercícios deverão considerar as limitações informadas pelos usuários e seguir critérios de validação por profissionais qualificados. |

 

## **4.3. Regras de Negócio (RN)**

| Código | Regra de negócio |
| :---: | :---: |
| **RN01** | Os treinos deverão considerar as condições de saúde, comorbidades e limitações físicas informadas pelo usuário, evitando recomendações incompatíveis com seu perfil. |
| **RN02** | As recomendações de exercícios geradas pela inteligência artificial deverão passar por critérios de validação antes de serem disponibilizadas aos usuários. |
| **RN03** | O acompanhamento nutricional deverá utilizar dietas previamente orientadas por nutricionistas, não substituindo a orientação de um profissional. |
| **RN04** | A utilização dos recursos de monitoramento IoT dependerá da disponibilidade de dispositivos compatíveis e da autorização do usuário. |
| **RN05** | Os dados pessoais e de saúde deverão ser utilizados conforme as finalidades do aplicativo, respeitando as condições de consentimento e proteção previstas na LGPD |

## **4.4. Priorização dos Requisitos**

A priorização dos requisitos foi realizada utilizando o método MoSCoW, classificando as funcionalidades conforme sua importância para o desenvolvimento do Vitalis.

* **Must Have:** requisito obrigatório e essencial.  
* **Should Have:** requisito importante, mas que não impede o funcionamento inicial.  
* **Could Have:** requisito desejável, que poderá ser implementado posteriormente.  
* **Won't Have:** requisito que não será contemplado na versão atual.

**Requisitos Funcionais**

| Código | Prioridade | Justificativa |
| :---: | :---: | :---: |
| RF01 | Must Have | Necessário para identificar o usuário e obter informações para personalização. |
| RF02 | Must Have | Representa uma das principais funcionalidades do Vitalis. |
| RF03 | Must Have | Permite o acesso e acompanhamento dos exercícios. |
| RF05 | Should Have | Complementa a proposta de promoção de hábitos saudáveis. |
| RF07 | Should Have | Permite acompanhar a evolução das atividades. |
| RF06 | Could Have | Oferece suporte adicional ao usuário. |
| RF08 | Could Have | Complementa o acompanhamento por meio de relatórios exportáveis. |
| RF04 | Won't Have | Amplia o monitoramento, mas depende de dispositivos compatíveis. |

**Requisitos Não Funcionais**

| Código | Prioridade |
| :---: | :---: |
| RNF01 | Must Have |
| RNF02 | Must Have |
| RNF03 | Should Have |
| RNF04 | Must Have |
| RNF05 | Must Have |

 

**4.5. Critérios de Aceitação**

Os critérios de aceitação estabelecem as condições necessárias para verificar se as principais funcionalidades do sistema atendem aos requisitos especificados.

**CA01 — Cadastro de usuários (RF01)**

* O sistema deverá permitir o preenchimento dos campos obrigatórios.  
* Deverá permitir o registro de comorbidades e limitações físicas.  
* Deverá informar quando existirem campos obrigatórios não preenchidos.  
* Após a conclusão, os dados deverão ficar disponíveis no perfil do usuário.

**CA02 — Geração de treinos personalizados (RF02)**

* O sistema deverá considerar as informações cadastradas no perfil.  
* As recomendações deverão respeitar as limitações físicas e condições de saúde informadas.  
* Os treinos deverão seguir os critérios de validação profissional estabelecidos.  
* Recomendações ainda não validadas não deverão ser disponibilizadas para execução.

**CA03 — Consulta e execução de exercícios (RF03)**

* O usuário deverá conseguir visualizar os exercícios recomendados.  
* Cada exercício deverá apresentar suas respectivas instruções.  
* O usuário deverá conseguir registrar a conclusão das atividades.  
* O sistema deverá atualizar o andamento do treino após o registro.

**CA04 — Integração com dispositivos IoT (RF04)**

* O sistema deverá permitir iniciar a conexão com dispositivos compatíveis.  
* Deverá solicitar autorização para acessar os dados do dispositivo.  
* Quando conectado, deverá apresentar as métricas disponíveis.  
* Caso ocorra falha na conexão, deverá informar o usuário.

**CA05 — Acompanhamento nutricional (RF05)**

* O usuário deverá conseguir registrar sua dieta.  
* O sistema deverá apresentar as refeições e seus respectivos horários.  
* Deverá disponibilizar informações sobre proteínas, carboidratos, gorduras e calorias.  
* Os valores apresentados deverão corresponder aos dados registrados.

**CA06 — Assistente virtual com IA (RF06)**

* O usuário deverá conseguir acessar a central de dúvidas.  
* O sistema deverá permitir o envio de perguntas.  
* O assistente deverá apresentar respostas ou informar quando não conseguir responder.  
* As respostas não deverão substituir orientações de profissionais da saúde.

**CA07 — Histórico de atividades (RF07)**

* O sistema deverá armazenar as atividades concluídas.  
* O usuário deverá conseguir consultar seu histórico.  
* Deverá apresentar as informações de monitoramento disponíveis, quando houver integração com dispositivos.  
* Os registros apresentados deverão corresponder aos dados armazenados.

**CA08 — Exportação de relatórios (RF08)**

* O usuário deverá conseguir solicitar a geração de um relatório.  
* O sistema deverá gerar um arquivo no formato PDF.  
* O documento deverá apresentar o histórico de atividades e as métricas.  
* O arquivo deverá estar disponível para visualização ou exportação.
