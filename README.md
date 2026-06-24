# 👁️ Miniguia de Estudos: Engenharia de Prompts para Mestres de RPG (Ordem Paranormal)

Repositório criado para o desafio de projeto da [DIO](https://www.dio.me/). O objetivo deste projeto é explorar o uso do Google NotebookLM como um **Co-Mestre de RPG**, aplicando inteligência artificial para ler regras, criar mistérios e gerenciar sessões do sistema **Ordem Paranormal**.

---

## 🎯 Contexto e Objetivos

Mestrar um RPG de investigação e terror como *Ordem Paranormal* exige lembrar de muitas regras de Sanidade, rituais e atributos de criaturas, além de improvisar pistas quando os jogadores saem do roteiro. Este caderno temático foi criado para transformar a IA em uma assistente ágil em tempo de jogo.

### Objetivos de Estudo:
1. Usar a IA para consultar e aplicar regras complexas do sistema sem quebrar o ritmo da sessão.
2. Desenvolver prompts que gerem pistas coesas e enigmas baseados no lore (história) oficial.
3. Criar ferramentas automatizadas para improvisação de NPCs e balanceamento de encontros com o Outro Lado.

---

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM, foram selecionados materiais de consulta rápida e regras abertas sobre o sistema:

1. **Documento de Regras Rápidas (Fast Play):** Guia com a mecânica básica de testes (lados do dado,DT, perícias).
2. **Compêndio de Rituais Abertos:** Arquivo de texto detalhando rituais de Conhecimento, Sangue, Morte e Energia.
3. **Bestiário de Suporte:** Descrição de 3 criaturas do Outro Lado (ex: Existente, Zumbi de Sangue) e suas habilidades.
4. **Resumo do Cenário (Lore):** Notas textuais sobre a Ordo Realitas, a Membrana e como o Medo afeta a realidade.

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Documentação de como os prompts foram refinados para que a IA agisse como um mestre de RPG autêntico e preciso.

### Prompt 1: O Teste Inicial (Genérico)
> **User:** *"Crie um monstro de Ordem Paranormal para a minha sessão."*
*   **Resultado:** A IA gerou um monstro genérico que parecia de D&D (usando termos como "Classe de Armadura" e "Pontos de Vida" no estilo d20 clássico), ignorando as regras específicas de Defesa e Nex do sistema do Ordem.
*   **Correção/Aprendizado:** A IA precisa ser forçada a usar apenas os termos do sistema fornecido nas fontes.

### Prompt 2: O Refinamento (Com Papel e Parâmetros)
> **User:** *Atue como um Co-Mestre de RPG especialista em Ordem Paranormal. Com base estritamente no Bestiário fornecido nas fontes, crie um enigma de investigação para uma equipe de NEX 15%. O mistério deve envolver um elemento de Morte e indicar, através de pistas no cenário, que a criatura presente é um "Existente". Não use termos de D&D, foque no sistema de Ordem.*
*   **Resultado:** Perfeito. A IA descreveu uma sala onde o tempo passava mais devagar (pista de Morte), cinzas flutuando, e sugeriu testes de Investigação e Percepção exatos com as dificuldades (DT) corretas baseadas nas fontes.

### 🩹 Cicatrizes e Lições Aprendidas (Troubleshooting):
*   **Alucinação de Regras:** O NotebookLM às vezes tentava inventar rituais que não estavam nos PDFs enviados. **Solução:** Adicionei a cláusula de barreira: *"Se o ritual ou criatura não estiver explicitamente nas fontes de Ordem Paranormal enviadas, diga que a Ordo Realitas ainda não catalogou esse fenômeno e não invente."*
*   **Velocidade no Improviso:** Descobri que deixar uma aba de chat pré-configurada com o papel de "Gerador de NPCs" economiza preciosos minutos durante o jogo quando os jogadores decidem interagir com um figurante aleatório.

---

## 📖 Miniguia de Estudo e Jogo (Entrega Final)

### 1. Resumo Estruturado do Sistema (Foco na IA)
*   **Mecânica de Dados:** No Ordem, jogam-se dados de 20 lados ($d20$) baseados no atributo (ex: se tem 3 de Agilidade, joga 3d20 e pega o maior valor). A IA foi treinada para entender que "rolar com vantagem" aqui significa adicionar dados da mesma perícia, e não rolar duas vezes como no D&D.
*   **A Membrana e o Medo:** Quanto mais fraca a Membrana em um local, mais fácil fica conjurar rituais, porém mais perigoso é o ambiente. A IA aprendeu a modular a descrição narrativa do cenário com base no estado da Membrana informado pelo Mestre.

### 2. 🗂️ Glossário de Conceitos-Chave
*   **NEX (Nível de Exposição Paranormal):** A "escala de poder" ou nível dos agentes envolvidos com o Outro Lado.
*   **DT (Dificuldade do Teste):** O número alvo que o jogador precisa igualar ou superar no dado para ter sucesso.
*   **Sanidade:** O recurso que mede a saúde mental do personagem. Se chegar a zero, o personagem enlouquece.
*   **Componentes Ritualísticos:** Itens físicos necessários para conjurar rituais, divididos por elementos (Sangue, Morte, Conhecimento, Energia).

### 3. 🔄 Prompts Reutilizáveis para o seu Próximo Jogo
Copie estes prompts e use no seu NotebookLM durante a preparação ou no meio da mesa:

*   **Prompt para Improvisar Pistas:** 
    > *"Os jogadores acabaram de falhar em um teste de Investigação em uma cena de crime ligada ao elemento de Sangue. Com base nas regras de 'Sucesso com Custo' das fontes, me dê uma pista que eles encontram, mas aplique uma penalidade narrativa ou de Sanidade por conta disso."*
*   **Prompt para Criar um NPC Rápido:**
    > *"Gere um NPC suspeito que os agentes encontraram em uma delegacia abandonada. Me dê: Nome, Ocupação, Alinhamento com o Paranormal (Sabe de algo ou é inocente?) e uma frase marcante de diálogo, tudo no clima de terror de Ordem Paranormal."*

---
Feito com 👁️ por [Eduardo Reis Marcondes] para o Desafio de Projeto da DIO!
