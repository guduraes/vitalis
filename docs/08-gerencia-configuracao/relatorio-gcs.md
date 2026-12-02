# Artefato 8 — Gerência da Configuração de Software (GCS)

**Responsável:** Gustavo Durães Leite de Morais  
**Repositório Oficial:** https://github.com/guduraes/vitalis

---

## 1. Objetivo e Estratégia de Controle de Versão
Para garantir a integridade, a rastreabilidade e a organização de todos os artefatos produzidos ao longo do desenvolvimento do projeto **Vitalis**, adotou-se a plataforma **GitHub** utilizando um fluxo de trabalho baseado em branches isoladas. Essa estratégia evita conflitos de edição simultânea e permite auditar o histórico de evolução de cada entrega.

## 2. Estrutura de Diretórios do Repositório
O repositório foi estruturado para evidenciar diretamente os artefatos obrigatórios da entrega:

* `README.md` — Apresentação geral do projeto, equipe, divisão de responsabilidades e índice navegável.
* `docs/00-historico-extensao/` — Registro histórico completo das atividades de extensão, Design Thinking, Mapas de Empatia, BMC e prototipação no Figma.
* `docs/01-apresentacao-projeto/` — Descrição do problema, stakeholders e objetivos (Artefato 1).
* `docs/02-analise-viabilidade/` — Avaliação técnica, econômica, operacional e temporal (Artefato 2).
* `docs/03-processo-desenvolvimento/` — Justificativa da metodologia ágil e backlog inicial (Artefato 3).
* `docs/04-engenharia-requisitos/` — Especificação de RF, RNF, regras de negócio, priorização MoSCoW e critérios de aceitação (Artefato 4).
* `docs/05-modelagem/` — Diagramas simplificados de casos de uso e fluxos do sistema (Artefato 5).
* `docs/06-prototipacao/` — Rascunhos e telas representativas da interface (Artefato 6).
* `docs/07-testes-validacao/` — Plano de testes, casos de teste e estratégia de validação (Artefato 7).
* `docs/08-gerencia-configuracao/` — Documentação das políticas de versionamento e evidências do Git (Artefato 8).
* `entregas-consolidadas/` — Documento final unificado do projeto em formato PDF.

## 3. Política de Branches, Commits e Rastreabilidade
* **Branch Principal (`main`):** Mantém apenas versões revisadas, estáveis e aprovadas dos artefatos. Nenhuma alteração é enviada diretamente sem revisão.
* **Branches de Trabalho:** Criadas de forma independente para cada bloco de entrega (ex.: `etapa1-2-3-viabilidade-processo`, `etapa4-requisitos`, `etapa5-6-7-modelagem-testes`, `etapa8-gerencia-configuracao`).
* **Commits Semânticos e Autoria:** Todas as alterações seguem o padrão semântico (`docs:`, `feat:`, `chore:`) acompanhadas de mensagens descritivas. Para assegurar a identificação clara das contribuições de cada integrante.
* **Integração via Pull Requests (PR):** A merge das branches de trabalho na `main` ocorre exclusivamente via Pull Requests, registrando formalmente o histórico de revisão e integração.
* **Versionamento por Tags (Releases):** As entregas consolidadas são marcadas por meio de tags anotadas (ex.: `v1.0.0`), estabelecendo uma baseline oficial para a versão final do projeto.
