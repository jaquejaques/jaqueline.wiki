# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade de resolver questões relacionadas as chaves , desenvolvido dos  Métodos para controlar as chaves
## 1.2 Escope
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão do Caso de Uso
![Diagrama kauan jaqueline drawio (1)](https://github.com/jaquejaques/jaqueline/assets/144694517/f143939a-6bdf-4573-858f-0c32ec5180f5)


## 2.1  Atores de Casos de Uso
| Ator| Descrição |
| --- | --- |
|Adm(Diretor)	 | O adm irá manter os dados do corpo docente, dos alunos e poderá consultar os dados dos alunos |
| Aluno |O aluno irá registrar sua entrada e saída e poderá consultar seus dados |
| Responsável| O responsável pode consultar os dados do aluno e será notificado da sua entrada e saída                                                                       |
|Professor| O professor pode consultar dados dos alunos e gerar notificação                                                                        |
|Secretário| O secretário pode registrar nota e consultar dados dos aluno                                                                        |

## 2.2  Descrições de Casos de Uso
| Caso de Uso	 | Descrição |
| --- | --- |
| UC01 - Manter alunos	 | Criar, alterar ou deletar um aluno. |
| `UC02 - Registrar advertência	 | Registrar uma nova advertência para um aluno. |
| UC03 - Registrar suspensões	| Registrar uma nova advertência para um aluno.                                                   |
| UC04 - Registrar notificação	| Registrar notificação para aluno.                                                   |
| UC05 - Manter Responsáveis	|Criar, alterar ou deletar um responsável de um aluno                                                    |
| UC06 - Consultar aluno	|Fazer a busca pelo o histórico de um aluno.                                                   |
| UC07 - Visualizar número de faltas| Acessar o número de faltas de um determinado aluno.                                                   |
| UC08 - Visualizar Boletim	|Acessar o boletim de um determinado aluno.                                                    |
| UC09 - Visualizar advertências/suspensões| Acessar o número de advertências/suspensões de um determinado aluno.                                                   |
| UC10 - Dar nota	        |Adicionar notas dos alunos.                                                     |
| UC11 - Registrar entrada/saídas|Registrar a hora de entrada ou saída do aluno.                                                      | 
| UC12 - Notificar os Responsáveis| Mandar SMS para os responsáveis após entrada/saída do aluno.                                                   |
|  UC13 - Manter corpo docente	 | Criar, alterar ou deletar um membro do corpo docente.                                                   |
| UC14 - Fazer login|Acessar funcionalidades do sistema.                                                    |                                

# 3. Visão Lógica
## 3.1 Classe
![_kauan_APS drawio](https://github.com/jaquejaques/jaqueline/assets/144694517/ba74fe8c-8242-49c2-a3c8-f2ebb481ad02)

## 3.2 Colaboração entre Classes

O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC
Classe Posse

![Captura de tela de 2023-11-28 13-36-46](https://github.com/jaquejaques/jaqueline/assets/144694517/0e0e5b5b-ba03-4973-8639-1f94ccd2255a)

## 3.2.2 Lógica das Responsabilidades
**Classe : posse
**responsabilidade**: cadastrar() - Cadastrar a posse de uma chave
para um usuario:
* criar um objeto usuário com os dados repassados
* criar um objeto chave com os dados repassados
* verificar se o usurio existe
* verificar se a chave existe
* verificar se a chave esta disponível
* verificar autorização do usuário para posse-da chave

**responsabilidade**: emAberto() - Listar as chaves não devolvidas.
* verificar as posses sem data de evolução
* criar uma lista de posses em abertos

