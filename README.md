# Identificação de Acadêmicos Promissores de Sucesso Científico

Este projeto foi desenvolvido durante a graduação em Sistemas de Informação na Universidade Federal de Viçosa (UFV). O objetivo é identificar acadêmicos com potencial de sucesso científico utilizando Programação Linear Inteira (PLI) e a biblioteca CPLEX.

## 📝 Descrição

O sistema utiliza um modelo matemático para selecionar um conjunto de acadêmicos que maximiza o "potencial" total, sujeito a restrições de idade acadêmica e número máximo de selecionados. O potencial é calculado com base no número de citações, índice H e idade acadêmica (tempo de carreira).

### O Modelo Matemático

O problema é modelado da seguinte forma:

**Parâmetros:**
*   $c_i$: Número de citações do acadêmico $i$.
*   $h_i$: Índice H do acadêmico $i$.
*   $Age_i$: Idade acadêmica (Ano Atual - Ano de Início).
*   $P_i$: Potencial do acadêmico $i$, calculado como $(c_i + h_i) / Age_i$.
*   $W$: Orçamento total de idade acadêmica disponível.
*   $K$: Número máximo de acadêmicos a serem selecionados.

**Variáveis de Decisão:**
*   $x_i$: Variável binária que é 1 se o acadêmico $i$ for selecionado, e 0 caso contrário.

**Função Objetivo:**
Maximizar a soma do potencial dos acadêmicos selecionados:
$$ \text{Max } Z = \sum_{i=1}^{n} P_i \cdot x_i $$

**Restrições:**
1.  A soma das idades acadêmicas dos selecionados não pode exceder $W$:
    $$ \sum_{i=1}^{n} Age_i \cdot x_i \le W $$
2.  O número de acadêmicos selecionados não pode exceder $K$:
    $$ \sum_{i=1}^{n} x_i \le K $$
3.  Restrição de domínio:
    $$ x_i \in \{0, 1\} $$

## 📂 Estrutura do Projeto

Abaixo está a estrutura de arquivos do projeto:

```bash
.
├── Implementa__o_do_Modelo_Matem_tico_para_Cplex_para_Identifica__o_de_Acad_micos_Promissores_de_Sucesso_Cient_fico_atrav_s_de_Programa__o_Linear_Inteira.pdf  # Documentação PDF
├── Makefile              # Arquivo de configuração de compilação
├── clean.sh              # Script para limpeza de arquivos gerados
├── cplex.cpp             # Código fonte principal do solver (C++ e CPLEX)
├── instancia.cpp         # Gerador de instâncias de teste
├── instancia1000.txt     # Exemplo de instância
├── instanciaUFVSI.txt    # Exemplo de instância
├── instancianobel.txt    # Exemplo de instância
├── instanciao10.txt      # Exemplo de instância
├── instanciaoriginal.txt # Exemplo de instância
└── main.sh               # Script principal de execução (Menu interativo)
```

## 🚀 Como Executar

### Pré-requisitos
*   Ambiente Linux.
*   Compilador C++ (g++).
*   IBM ILOG CPLEX Optimization Studio instalado e configurado (caminhos definidos no `Makefile`).

### Passos
1.  Dê permissão de execução para o script principal:
    ```bash
    chmod +x main.sh
    ```

2.  Execute o script:
    ```bash
    ./main.sh
    ```

3.  Utilize o menu interativo:
    *   **0**: Compila o código (Gera os binários `cplex` e `instancia`).
    *   **1**: Gera uma nova instância de teste (Define semente, número de acadêmicos, K, nome do arquivo).
    *   **2**: Executa o solver CPLEX em uma instância existente.
    *   **Z**: Limpa os arquivos binários e objetos gerados.

## 🛠️ Tecnologias Utilizadas
*   **C++**: Linguagem de programação principal.
*   **IBM CPLEX**: Solucionador de otimização matemática.
*   **Bash Script**: Automação de tarefas.

## 🎓 Contexto Acadêmico
Projeto realizado como parte das atividades acadêmicas do curso de Sistemas de Informação da UFV (Universidade Federal de Viçosa).
