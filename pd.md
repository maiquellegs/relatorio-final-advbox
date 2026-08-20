# 🚀 PLANO DE DESENVOLVIMENTO: Sistema CSI – Avaliação de Marcos de Sucesso

## 1. Visão Geral do Projeto

O objetivo é desenvolver uma aplicação web funcional onde Consultores de Sucesso de Implementação (IS/CSI) possam avaliar o nível de maturidade de escritórios de advocacia no uso de um sistema de gestão (Advbox). O sistema deve capturar notas de 0 a 4 em 17 Marcos de Sucesso, calcular KPIs automaticamente, gerar um diagnóstico inteligente usando a API do Google Gemini e permitir a exportação de dois tipos específicos de relatórios em PDF.

## 2. Stack Tecnológica Recomendada

* **Frontend:** React (Next.js) ou Vue.js, estilizado com Tailwind CSS.
* **Backend:** Node.js (Express ou NestJS) com TypeScript.
* **Banco de Dados:** PostgreSQL relacional (utilizando Prisma ORM).
* **Integração IA:** Google Gemini API (para relatórios executivos avançados).
* **Geração de PDF:** CSS Print Media Queries nativo ou biblioteca de renderização como Puppeteer/html2pdf.

## 3. Entidades Principais e Banco de Dados (CRUDs)

A arquitetura deve prever persistência real de dados para montar históricos de evolução.

1. **Usuário/IS:** Nome, E-mail, Senha, Perfil (Admin, IS, Cliente).
2. **Cliente (Escritório):** Nome, ID da Conta (apenas números), Responsável, E-mail, IS vinculado.
3. **Marcos de Sucesso:** Tabela base contendo ID, Nome, Descrição e a *Mensagem de Recomendação Automática* (para notas <= 2).
4. **Avaliação:** Vinculada ao Cliente e ao IS. Contém Data, KPIs calculados na hora do fechamento (Média, Aderência, Índice de Maturidade).
5. **Notas da Avaliação (1:N):** Vinculada à Avaliação e ao Marco. Contém a Nota (0 a 4) e Observação de texto livre.

## 4. Lógica de Negócio e KPIs

Sempre que uma avaliação for preenchida, o sistema deve calcular em tempo real:

* **Pontuação Máxima:** Quantidade de marcos avaliados × 4.
* **Soma das Notas:** Total de pontos obtidos.
* **Média Geral:** `Soma das Notas / Quantidade de Marcos`.
* **Percentual de Aderência:** `(Soma das Notas / Pontuação Máxima) * 100`.
* **Índice de Maturidade (0% a 100%):** `(Média / 4) * 100`.
* **Status de Maturidade (Classificação baseada na Média):**
* 0,0 a 0,99 → Inicial / Crítico (Vermelho)
* 1,0 a 1,99 → Em desenvolvimento (Laranja)
* 2,0 a 2,99 → Evolução (Amarelo)
* 3,0 a 3,49 → Consolidado (Verde)
* 3,5 a 4,00 → Excelência (Azul)



## 5. Os 17 Marcos de Sucesso e Recomendações Automáticas

O banco de dados deve ser populado com os seguintes marcos. Regra vital: Se a nota for **0, 1 ou 2** e o IS **não escrever** uma observação manual, o sistema deve injetar automaticamente a `Recomendação` correspondente no relatório do cliente.

1. **Responsável Intimações:** Defina um único Controller para receber e tratar intimações.
2. **Atribuição RI-DT:** Garanta a atribuição correta de tarefas e prazos a partir de cada intimação.
3. **Prazos fatais padronizados:** Use tarefas judiciais específicas para prazos, não use recados genéricos.
4. **4 datas base dos processos:** Preencha as 4 datas nos processos judiciais para relatórios corretos.
5. **Organização por fase/etapa:** Não deixe processos com CNJ parados em fases administrativas/negociação.
6. **Gestão por tarefa configurada:** Vincule tarefas às fases corretas e atribua pontuações.
7. **100% da equipe usa o sistema:** Promova engajamento para que todos tenham acesso diário e registrem demandas.
8. **Comunicação Multilateral:** Concentre delegação de tarefas e troca de informações dentro do sistema.
9. **Uso correto de tarefas:** Evite eventos genéricos; use tarefas específicas e acionáveis.
10. **Integração das intimações:** Revise diários contratados e garanta que as senhas dos tribunais eletrônicos estejam ativas.
11. **100% processos no sistema:** Cadastre a totalidade do acervo judicial e administrativo.
12. **Grupos e tipos de ações definidos:** Unifique nomenclaturas duplicadas (ex: Trabalhista vs. Justiça do Trabalho).
13. **Honorários vinculados:** Vincule rigorosamente os lançamentos de receitas aos seus respectivos processos.
14. **Usar o Asaas:** Ative a integração para automatizar boletos e cobranças.
15. **Financeiro parcial no sistema:** Registre receitas e despesas corretamente, evite usar apenas "registros internos".
16. **Origem dos Clientes:** Torne obrigatório o registro de como o cliente chegou ao escritório (Marketing/Indicação).
17. **Cadastro completo:** Preencha dados vitais nas fichas de clientes e sempre vincule a um processo.

## 6. Regras de Interface (Frontend)

* **Cabeçalho da Avaliação:**
* Logo da empresa (Avatar Principal.png).
* Nome do Cliente (Input de texto).
* ID da Conta: **Input obrigatório que aceita apenas números**. Se vazio, bloqueia geração de relatórios e salva rascunho.
* IS Responsável: `<datalist>` para campo de busca com os nomes exatos: *Ana Carolina Lazaretti, Camila Adamor, Carolina Keller, Douglas Loureiro, João Vitor Valentim, Kaleu Paes, Karin Tafernaberry, Karlessa Mantovani, Larissa Guimarães, Lorraine Mendes, Luisa Cortes, Maiquelle Godinho, Marcela Reis, Nathália Machado, Rebeca Maciel, Taline Vieira, Tamiris Gervasoni, Tauanne Lima.*
* Data da Análise: Campo de data que auto-preenche com o dia atual `(new Date())`.


* **Cards de Avaliação:** Layout limpo. Botões de notas (0 a 4). Ao clicar na nota, expande um `<textarea>` para observações opcionais do IS.

## 7. Módulo de Geração de Relatórios PDF

O sistema deve conter **dois botões distintos** de geração de PDF, usando cores claras, fontes escuras e quebras de página seguras (`break-inside: avoid`).

**A. Relatório Visão do Cliente (Executivo)**

* **Propósito:** Entregável para o dono do escritório de advocacia.
* **Cabeçalho:** Oculta o ID da Conta. Exibe Logo, Nome do Cliente, IS e Data.
* **Seção 1 - Pontos Fortes:** Lista marcos com notas 3 e 4. Exibe a observação do IS (se houver).
* **Seção 2 - Pontos de Melhoria:** Lista marcos com notas 0, 1 e 2. Se o IS digitou observação, mostra a observação. Se não digitou, injeta a *Recomendação Automática* (Item 5) em formato de dica.
* **Rodapé:** Assinatura do IS e Imagem do Logotipo Completo (Logotipo CompletoPNG.png) centralizados.

**B. Relatório Interno (IS / CSI)**

* **Propósito:** Documento técnico com o log completo para anexar no histórico interno do processo do cliente.
* **Cabeçalho:** Exibe todos os dados, **incluindo o ID da Conta**.
* **Corpo:** Lista técnica e sequencial (1 a 17) de todos os marcos avaliados. Exibe o nome do marco, a **nota numérica exata (0 a 4) em formato de "Badge" (selo colorido)** e a observação livre transcrita exatamente como o IS digitou (sem injetar dicas automáticas).
* **Rodapé:** Idêntico ao relatório do cliente.

## 8. Integração com IA (Feedback Executivo)

* Botão "Gerar Relatório IA".
* O Backend coleta os dados da avaliação atual (Notas, KPIs, Observações manuais).
* Envia um prompt restrito para o Google Gemini via API.
* **Regra estrita de Prompt:** A IA *não deve inventar* dados. Deve estruturar a resposta em Markdown (Resumo Executivo, Pontos Fortes, Pontos de Atenção, Plano de Ação sugerido). A IA não usa tom punitivo, utiliza tom consultivo e focado em oportunidades (Ex: em vez de "vocês não controlam prazos", usar "existe grande oportunidade de blindar os prazos do escritório padronizando a ferramenta X").

## 9. Escopo Futuro (Preparar arquitetura para receber)

* **Dashboard Histórico:** Gráficos em linha mostrando a evolução do Índice de Maturidade do cliente ao longo dos meses.
* **Módulo de Plano de Ação:** Transformar um "Ponto de Melhoria" em um card estilo Kanban com Prazo e Responsável para o cliente executar.