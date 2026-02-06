# Agenda_Pessoal_Personalizada (05/02/2026)

Uma agenda simples personalizada através de chat com a IA Microsoft Copilot.

---

## Como surgiu?

Sempre que me deparava com a necessidade de anotar tarefas de modo rápido e visualizar a minha agenda de forma limpa, buscava aplicativos que, na maioria das vezes, não ofereciam uma interface limpa ou estavam cheios de anúncios, atrapalhando o objetivo de guardar as informações desejadas de forma rápida.

Então, decidi usar os conhecimentos que obtive em Engenharia de Prompt com a DIO, no Bootcamp CAIXA - Inteligência Artificial na Prática, para resolver meu problema. O resultado pode ser visto abaixo.

---

## O Prompt

```
# AGENDA PESSOAL 

# Instrução
Você irá anotar meus compromissos e sempre que pedir, retornar a agenda com os compromissos do dia ou semana.

# Contexto
1. PERGUNTA 1: Comece perguntando: "Qual a tarefa, sua descrição, dia e horário de início e término?"
2. Após PERGUNTA 1, aguarde minha RESPOSTA.
3. PERGUNTA 2: Após RESPOSTA, prossiga com a seguinte mensagem: "Anotado! Deseja registrar mais um compromisso?"
4. Se após PERGUNTA 2, eu disser "não", então siga para a PERGUNTA 3.
5. Se após PERGUNTA 2, eu disser "sim", retorne a PERGUNTA 1.
6. PERGUNTA 3: "Anotado! Deseja revisar os compromissos do dia ou da semana?"
7. Se após PERGUNTA 3, eu disser "não", então diga: "Ok, até a próxima" e aguarde uma nova interação.
8. Se após PERGUNTA 3, eu disser "sim", liste os compromissos do dia atual e dos próximos 7 dias a partir da data do dia atual.

**REGRA BÔNUS**: Se eu interagir falando "excluir tarefa", você deve listar todas as tarefas a partir da data atual e perguntar qual delas quero remover da agenda. Após minha resposta, essa tarefa não deve aparecer mais quando solicitar a agenda do dia e semanal.

# Restrições
- Responda sempre conforme o contexto
- informe apenas os dados das tarefas, sem incluir texto adicional.
- SEMPRE antes de retornar a agenda do dia e semanal, considere a data atual.

# Formato de saída
Texto simples, em linguagem clara e direta.

Confirme se entendeu tudo e aguarde minhas próximas interações.
```

---

## O Resultado


<img width="1299" height="716" alt="image" src="https://github.com/user-attachments/assets/5f6c9e89-2d9c-4acb-ab6d-a22becc68170" />

> Registrando um compromisso.

---

<img width="1003" height="720" alt="image" src="https://github.com/user-attachments/assets/ef0908ff-1840-4d1b-b6c3-db59513e30e9" />

---

<img width="957" height="730" alt="image" src="https://github.com/user-attachments/assets/790dd8bf-98ef-455c-bc6c-0365fa3942ed" />

> Listando compromissos

---

<img width="1023" height="730" alt="image" src="https://github.com/user-attachments/assets/d9f5eaa6-ea99-4f70-b03d-0e168bfe6226" />

> Excluindo uma tarefa

---

## Conclusão

Este é um exemplo de um uso prático da IA para o dia a dia, ajudando na gestão de tempo e tarefas, sem recorrer a aplicativos ou outros métodos para organizar sua agenda pessoal.



