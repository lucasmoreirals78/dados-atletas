# 🏅 Projeto de Certificação – DEVSTAR SENAI  
## 🧮 Sistema de Avaliação de Atletas – Versão 2  

---

### 📖 Sobre o Projeto  

Este projeto foi desenvolvido como parte do processo de **certificação do curso DEVSTART – SENAI**, com o objetivo de **avaliar o desempenho de atletas** em uma competição de ginástica artística.  

A aplicação foi construída utilizando **JavaScript orientado a objetos (POO)** e é capaz de calcular:  

- 🏆 **Categoria do atleta**, conforme a faixa etária  
- ⚖️ **IMC (Índice de Massa Corporal)**  
- 📊 **Média válida das notas**, desconsiderando a maior e a menor  

O sistema oferece uma visão completa das informações do atleta, processando automaticamente os dados e exibindo resultados detalhados.  

---

### 🧩 Estrutura do Projeto  

A aplicação é composta por uma única classe principal:

#### **Classe `Atleta`**
| Atributo | Descrição |
|-----------|------------|
| `nome` | Nome do atleta |
| `idade` | Idade em anos |
| `peso` | Peso em quilogramas |
| `altura` | Altura em metros |
| `notas` | Array com as 5 notas atribuídas pelos jurados |

#### **Métodos da Classe**

| Método | Função |
|--------|--------|
| `calculaCategoria()` | Define a categoria do atleta com base na idade |
| `calculaIMC()` | Calcula o IMC do atleta utilizando a fórmula `peso / (altura * altura)` |
| `calculaMediaValida()` | Calcula a média das três notas intermediárias |
| `obtemNomeAtleta()` | Retorna o nome do atleta |
| `obtemIdadeAtleta()` | Retorna a idade do atleta |
| `obtemPesoAtleta()` | Retorna o peso do atleta |
| `obtemNotasAtleta()` | Retorna as notas do atleta |
| `obtemCategoria()` | Retorna a categoria calculada |
| `obtemIMC()` | Retorna o IMC calculado |
| `obtemMediaValida()` | Retorna a média válida calculada |

---

### ⚙️ Regras de Avaliação

#### **1. Categorias por idade**

| Faixa Etária | Categoria |
|---------------|------------|
| 9 a 11 anos | Infantil |
| 12 a 13 anos | Juvenil |
| 14 a 15 anos | Intermediário |
| 16 a 30 anos | Adulto |
| Outras idades | Sem categoria |

#### **2. Cálculo do IMC**


#### **3. Cálculo da Média Válida**
- Cada atleta recebe **5 notas** (de 1 a 10).  
- A **maior e a menor nota são descartadas**.  
- A média é feita com as **3 notas intermediárias**.

# 🧠 Aprendizados e Tecnologias Utilizadas

Durante o desenvolvimento deste projeto, foram aplicados diversos conceitos fundamentais da programação moderna com **JavaScript (ES6+)**, incluindo:

---

## 🧩 Programação Orientada a Objetos (POO)
- Criação e uso de **classes**, **métodos** e **instâncias**.

---

## 🧮 Manipulação de Arrays e Números
- Uso de métodos como `.sort()`, `.slice()` e `.reduce()` para cálculos e análises de dados.

---

## 🧠 Lógica de Programação e Estruturas de Controle
- Aplicação de **condicionais (`if/else`)** e **estruturas de repetição** para tomada de decisão e fluxo lógico do programa.

---

## 💻 Boas Práticas de Código
- Ênfase em **clareza**, **organização** e **reutilização de métodos** para garantir um código limpo e eficiente.

---


---

Este projeto consolidou **habilidades essenciais** para o desenvolvimento de aplicações lógicas em **JavaScript**, demonstrando a capacidade de **analisar problemas**, **estruturar soluções** e **implementar algoritmos eficientes**.

---

## 👨‍💻 Autor
**Lucas Moreira**

💼 Projeto desenvolvido para a **Certificação DEVSTAR – SENAI**  
📚 **Tema:** Sistema de Avaliação de Atletas em JavaScript  
📅 **Ano:** 2025

