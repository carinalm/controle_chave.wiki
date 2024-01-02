# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade trazer questões relacionadas à implementação arquitetural do projeto controle de chaves, idealizado na disciplina Análise e Projeto de Sistemas, que possui como cliente principal a direção da escola IFPI - Campus Angical.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![Diagrama de caso de uso drawio](https://github.com/carinalm/controle_chave/assets/144709288/a166ceae-75b1-4e3b-8792-a2035969e78d)
## 2.1 Atores de Caso de Uso
|Ator | Descrição |
| ------------- | ------------- 
| Usuário | Usuário padrão do sistema, que realiza as funções básicas: transferir chaves, ver histórico de posse das chaves e ter posse de chave cadastrada em seu nome.
| Coordenador  | Responsável por gerar autorização das chaves
## 2.2 Descrição de Casos de Uso
|Caso de Uso | Descrição |
| ------------- | ------------- 
| Login | Entrar no sistema usando as credencias do SUAP.

 
# 3. Visão Lógica
## 3.1 Classe
![image](https://github.com/carinalm/controle_chave/assets/144709288/ed95523e-add1-4a60-b414-91c63b95c648)
## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
### 3.2.1 Cartão CRC
![oie_CWpUXH3lmPd0](https://github.com/carinalm/controle_chave/assets/144709288/5c7e4feb-2cfc-49ce-878e-554f5192e53a)

### 3.2.2 Lógica das Responsabilidades
### 
**Classe:** Posse

**Responsabilidade:** cadastrar() - cadastrar a posse de uma chave para um usúario.
* Criar um objeto usuário com os dados repassados.
* Criar um objeto chave com os dados repassados.
* Verificar se o usuário existe.
* Verificar se a chave existe.
* Verificar se a chave está disponível.
* Verificar autorização do usuário para posse da chave.

Responsabilidade: emAberto() - Listar as chaves não devolvidas.

* Verificar as posses sem data de devolução.
* Criar uma lista de posses em abertos.
* Exibir os dados dos usuários e das chaves da lista de posses em abertos.
