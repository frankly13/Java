--------------------------------
📘 README.md
--------------------------------
# TaskManager - Gerenciador de Tarefas

Projeto básico em Java (console) para gerenciamento de tarefas.  
Permite criar, listar, concluir e remover tarefas diretamente pelo terminal.

## 🚀 Tecnologias utilizadas
- Java JDK 25
- Apache NetBeans (ou IntelliJ/Eclipse)
- Maven

## 📂 Estrutura do projeto
src
│
├── app
│      Main.java
│
├── controller
│      TaskManager.java
│
├── exceptions
│      TarefaNaoEncontradaException.java
│
└── model
       ITarefa.java
       Tarefa.java
       TarefaPrioritaria.java

## ⚙️ Funcionalidades
- Criar novas tarefas (com ou sem prioridade)
- Listar todas as tarefas
- Marcar tarefas como concluídas
- Remover tarefas existentes
- Tratamento de exceções para entradas inválidas

