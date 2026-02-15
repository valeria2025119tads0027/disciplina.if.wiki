# 1. Escopo do Projeto
O projeto tem como finalidade melhorar o aplicativo SUAP, utilizado pelo IFPI para inúmeras finalidades, como também par o registro e acompanhamneto de ocorrências disciplinares. O objetivo é agilizar ainda mais a comunicação entre a pedagogia e os pais/responsáveis dos aluno, diminuindo a dependência de telefonemas, para evitar atrasos no processo de advertência, suspensão e comunicados para que seja reconhecido pelos pais de forma digital e oficial. Foi analizado que apesar do IFPI possuir um sistema SUAP E ETEP, a etapa mais complicada, que é a comunicação com os pais, ainda depende de contato presencial ou por telefone, o que acaba causando atrasos da equipe pedagogica.

# 2. Problema
## 2.1 Instruções do Problema
| O problema é | A dificuldade da comunicação entre a pedagpgia e os pais, junto com a perda de acompanhamento no processo disciplinar e acúmulo de muitos casos no mesmo dia sem a priorização adequada
| --- | --- |
| O que afeta | O andamento do processo discipliinar, a organizção da pedagogia, o cumprimento de prazos e das ocorrências do SUAP/ETEP.
| O impacto do problema é | Atraso na aplicação de medidas disciplinares; Pais/responsáveis desisformados sobre a situação do aluno; Muitos casos acumulados ao mesmo tempo sem resulução; Dificuldade por parte dos pais em comparecer presencialmente no campus; Contatos desatualizados (ou por estar incorreto ou porque os pais mudaram de número)
| Uma solução seria | Implementar no SUAP um sistema de notificação automática no acesso dos pais, confirmação de ciência digital e assinatura eletrônica.


## 2.2 Problemas a serem resolvidos
| Problema | Descrição |
| --- | --- |
| Falta de comunicação válida com os responsáveis | Os pais não atendem telefone, números estão desatualizados ou ignoram as mensagens.
| Exigência de presença física para advertências simples | A obrigatoriedade de presença impede o avanço do processo quando os pais não podem/querem comparecer.
| Alto volume de casos simultâneos | Em dias com muitos alunos advertidos, a equipe pedagógica não consegue comunicar a todos os pais.
| Dependência de planilhas externas | O fluxo atual começa em planilhas, dificultando integração, acompanhamento e agilidade.


# 3. Descrição da Parte Interessada e do Uauário
| Setor Pedagógico | Equipe responsável pelo acompanhamento pedagogico e aplicção do processo disciplinar
| --- | --- |
| Coordenadores de Curso | Responsáveis por aplicar advertências orais e acompanhar o desempenho disciplinar de suas turmas, especialmente dos cursos que coordenam
| Direção de Ensino | Responsável por aplicar advertências escritas, suspensões e supervisionar o processo disciplinar
| Professores | Identificam indisciplinas em sala e registram ocorrências
| Direção Geral | Autoridade máxima para realizar o cancelamento de matrícula e homologação de processos
| Alunos | Fazem parte do processo disciplinar e educativo
| Pais/Responsáveis | Acompanham o comportamento dos alunos e comparecem a reunioes quando convocados


# 4. Visão Geral do Produto
O produto é uma solução digital desenvolvida para modernizar e dar transparencia à gestão de infrações disciplinares no meio institucional. O foco é garantir que os direitos e deveres dos estudantes, previstos na Organização Didática, sejam aplicados de forma ágil, organizada e rastreável.


## 4.1 Perspectiva do Projeto
O projeto não é um sistema isolado, ele atua como um braço de aopoio à Direção de Ensino e à Coordenação Pedagógica. Ele digitaliza o fluxo que hoje muitas vezes é manual, integrando desde o momento em que um servidor presencia uma infração até o encerramento do processo administrativ, garantindo que o contraditorio e a ampla defesa sejam resppeitados eletronicamente.


## 4.2 Resumo dos Recursos
| Registro de Ocorrências | Formalização rápida de incidentes por servidores
| --- | --- |
| Gestão de Processos | Acompanhamento do status de cada infração
| Módulo de notificação | Avisos automáticos para alunos e responsáveis sobre as infrações
| Histórico disciplinar | Prontuário digital para consulta das penalidades aplicadas


# 5. Recursos do Produto (Funcionalidades)
| Formulário de Infrações | Permite anexar evidências (fotos, relatos, etc) e classificar a falta segundo o regimento
| --- | --- |
| Workflow de Aprovação | O processo tramita automaticamente do professor para a coordenação e, se necessário, para a Direção Geral
| Controle de Prazos | O sistema bloqueia ou sinaliza ações fora dos prazos regimentais (como o tempo de resposta do aluno)
| Emissão de Documentos | Geração automática de termos de advertência, suspensão ou guias de transferência por motivo disciplinar
| Dashboard Colsultivo | Visão geral para a gestão identificar turmas ou períodos com maior índice de ocorrências


# 6. Casos de Uso
Os Casos de Uso descrevem as interações entre os usuários (atores) e o sistema SUAP modernizado, garantindo que o fluxo disciplinar siga as etapas legais de advertência oral, escrita, suspensão e cancelamento de matrícula.

## 6.1 Diagrama de Casos de Uso



<img width="817" height="721" alt="Image" src="https://github.com/user-attachments/assets/cf3e6f03-3aa4-4d1d-8367-a183db21b839" />



## 6.2 Fluxo de Casos de Uso

1. Registro de Infração

Ator principal: Professor ou Coordenador de Curso 

Fluxo:
1. O usuário acessa o prontuário do aluno no SUAP.
2. O sistema exibe o histórico (se já houve advertência oral).
3. O usuário registra o fato e classifica a infração conforme o catálogo da Organização Didática.
4. Se for a segunda infração leve, o sistema sugere automaticamente a Advertência Escrita.
5. O sistema encaminha o processo para a Direção de Ensino.

2. Ciência Digital do Responsável

Ator Principal: Pais/Responsável

Fluxo:
1. O sistema envia uma Notificação Push e SMS para o celular cadastrado do pai/mãe.
2. O Responsável acessa o link seguro (sem necessidade de login complexo, via token).
3. O Responsável lê o relato da infração e a fundamentação legal.
4. O Responsável clica em "Dar Ciência Digital" (Assinatura Eletrônica).
5. O sistema registra o IP, data e hora da ciência, anexando-o ao processo.

3. Oficialização de Suspensão (caso o aluno seja menor de idade)

Atores: Pedagogia e Responsável

Fluxo:
1. O sistema bloqueia preventivamente o acesso do aluno a certas funções acadêmicas.
2. A Pedagogia agenda, via sistema, a reunião obrigatória com os pais.
3. Após a reunião presencial, o Pedagogo marca no sistema: "Reunião Realizada - Responsável Ciente".
4. A Direção de Ensino libera o Termo de Suspensão final.
5. O sistema atualiza a situação do aluno para "Suspenso" e notifica os professores das disciplinas afetadas.

4. Cancelamento de Matrícula

Ator principal: Direção Geral

Fluxo:
1. Após o esgotamento de todas as sanções anteriores (Art. 138 e 141 da Org. Didática), o processo é enviado à DG.
2. A Direção Geral analisa o histórico digital completo (provas e ciências assinadas pelos pais).
3. A DG clica em "Homologar Desligamento".
4. O sistema encerra a matrícula e gera a guia de transferência automática.



# 7. Restrições
As restrições são as "regras e limites" que devem ser obedecidos durante o desenvolvimento.

## 7.1 Restrições de Design
| Padronização Visual | A interface deve seguir a identidade visual do IFPI
| --- | --- |
| Responsividade | O sistema deve ser totalmente funcional em dispositivos móveis, facilitando o uso por inspetores e professores nos corredores ou salas
| Acessiblidade | Deve seguir as diretrizes do e-MAG (Modelo de Acessibilidade em Governo Eletrônico)

## 7.2 Restrições de Segurança
| Privacidade de Dados (LGPD) | Informações sobre infrações disciplinares são sensíveis; apenas usuários com perfis específicos (Coordenação/Direção) podem visualizar o histórico completo de um aluno
| --- | --- |
| Autenticação | O acesso deve ser feito exclusivamente via login institucional para garantir a validade jurídica dos registros
| Integridade | Uma vez que um processo é encerrado, os registros não podem ser alterados, apenas consultados

## 7.3 Restrições de Metodologia (Processos e Ferramentas)
| Desenvolvimento ágil | O projeto deve ser construído em iterações (Sprints), permitindo feedback constante da coordenação disciplinar
| --- | --- |
| Stack Tecnológica | Priorizar ferramentas de código aberto e documentação técnica clara para facilitar a manutenção pela equipe de TI do campus
| Versionamento | Todo o código e documentação devem ser mantidos no GitHub (assim como o link do projeto)





