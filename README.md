# Projeto Aula06

Projeto desenvolvido para praticar **versionamento de código com Git e GitHub**, aplicando conceitos de controle de versão distribuído, commits semânticos e versionamento semântico (SemVer).

---

## Objetivo

Demonstrar na prática:

- criação de repositório local
- sincronização com GitHub
- criação de commits organizados
- utilização de tags para controle de versões
- documentação de alterações com CHANGELOG
- organização de estrutura básica de projeto web

---

## Tecnologias utilizadas

- HTML5
- CSS3
- Git
- GitHub

---

## Estrutura do projeto


Aula06
│
├── INDEX.html
├── CHANGELOG.md
└── README.md


---

## Versionamento

O projeto utiliza **versionamento semântico (SemVer)**:

MAJOR.MINOR.PATCH

| versão | descrição |
|-------|----------|
| v1.0.0 | criação inicial do projeto |
| v1.0.1 | ajustes iniciais |
| v1.0.2 | correção de conteúdo |
| v1.1.0 | melhoria visual da interface |

---

## Principais comandos utilizados

```bash
git init
git add .
git commit -m "mensagem"

git pull origin main

git push origin main

git tag -a v1.0.0 -m "mensagem"
git push origin v1.0.0
Demonstração

Página HTML criada para representar o projeto e exibir as informações principais de versionamento.

Autor

Roberson de Oliveira

Estudante de desenvolvimento de software, com foco em backend e boas práticas de versionamento de código.