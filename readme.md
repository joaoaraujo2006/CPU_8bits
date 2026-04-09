# 1. Visão Geral

Nessa atividade, o aluno deve conseguir criar uma CPU de 8 bits capaz de reproduzir as seguintes tarefas aritméticas e lógicas:

- Adição (8 bits)
- Subtração (8 bits)
- Multiplicação (16 bits resultante de 8×8)
- Divisão (8 bits)
- Shift Lógico (esquerda e direita)

A tarefa foi realizada na plataforma Digital, que reproduz funções lógicas do computador e permite que os usuários usufruam de portas lógicas para criar sistemas combinatórios e sequenciais.

## 1.1 Arquitetura da CPU

A CPU implementada possui uma arquitetura modular composta por:

- **Unidade Lógica Aritmética (ALU)**: Responsável pelas operações aritméticas e lógicas
- **Registradores**: Para armazenamento temporário de operandos e resultados
- **Contador de Programa**: Para controle da sequência de operações
- **Sequenciador**: Para controle do fluxo e temporização das operações
- **Módulos de Conversão**: Para extensão e redução de bits quando necessário

## 1.2 Componentes Principais

### ALU (Unidade Lógica Aritmética)
- ALU8bits.dig: Controla todas as operações aritméticas
- Módulos de adição: Adder8bits.dig, Adder16bits.dig
- Módulos de subtração: Subtrator8bits.dig
- Módulos de multiplicação: Multiplicador8bits.dig (produz 16 bits)
- Módulos de divisão: Divisor8bits.dig
- Módulos de shift: LeftShift.dig, LeftShift16bits.dig

### Controle e Sequenciamento
- CPU.dig / CPU_UX.dig: Lógica principal da CPU com interface
- Sequenciador.dig: Controla a sequência de operações
- ProgramCounter.dig: Contador de programa para endereçamento

### Armazenamento
- Registrador8bits.dig: Registradores de 8 bits para dados
- Registrador1bit.dig: Registradores de 1 bit (flip-flops)

### Utilitários
- BitExtender8x16.dig: Extensão de 8 para 16 bits
- Conv8to5.dig, Conv8to3.dig: Conversores de bits
- XOR8bits.dig: Operação XOR de 8 bits

# 2. Informações Gerais do Aluno

**Nome:** João Pedro Gonçalves Corrêa Araujo
**Turma:** T16
**Grupo:** 5

# 3. Vídeo

[![Vídeo de Demonstração](https://img.youtube.com/vi/EkyqNlCtNuY/0.jpg)](https://youtu.be/EkyqNlCtNuY)

**LINK DO VÍDEO:** https://www.youtube.com/watch?v=EkyqNlCtNuY

# 4. Funcionamento da CPU

A CPU opera de forma sequencial, controlada pelo sequenciador:

1. **Entrada de Dados**: Os operandos de 8 bits são carregados nos registradores
2. **Seleção da Operação**: O sequenciador determina qual operação executar
3. **Execução**: A ALU direciona os dados para o módulo apropriado
4. **Resultado**: O resultado é armazenado em registradores de saída
5. **Próxima Instrução**: O contador de programa avança para a próxima operação

## 4.1 Operações Aritméticas

- **Adição**: Soma dois números de 8 bits usando complemento de dois
- **Subtração**: Subtrai dois números de 8 bits usando complemento de dois
- **Multiplicação**: Multiplica dois números de 8 bits produzindo um resultado de 16 bits
- **Divisão**: Divide dois números de 8 bits produzindo quociente de 8 bits

## 4.2 Operações Lógicas

- **Shift Esquerda**: Desloca bits para a esquerda (multiplicação por 2)
- **Shift Direita**: Desloca bits para a direita (divisão por 2)

# 5. Características Técnicas

- **Largura de Dados**: 8 bits (16 bits para resultados de multiplicação)
- **Arquitetura**: Modular e hierárquica
- **Implementação**: Usando portas lógicas básicas (AND, OR, XOR, NOT)
- **Plataforma**: Digital (simulador de lógica digital)
- **Propósito**: Educacional - demonstração de conceitos de arquitetura de computadores