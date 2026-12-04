<p align="center">
  <img src="docs/img/ucsal.png" alt="UCSal - Universidade Católica do Salvador" width="320">
</p>

# PreReq - Guia de Requerimentos UCSal

[![CI](https://github.com/jvS0uzx/PreReq/actions/workflows/ci.yml/badge.svg)](https://github.com/jvS0uzx/PreReq/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-informational)
![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1-informational)

O PreReq orienta o aluno da UCSal antes de abrir um requerimento no Portal do Aluno. Ele indica a categoria certa do portal, o que anexar, por quais setores o pedido passa e quanto tempo pedidos parecidos levaram. O pedido oficial continua sendo aberto no portal, como hoje.

Trabalho em equipe da disciplina Programação Orientada a Objetos Avançada. A proposta completa, com o problema, o público e o plano de validação, está em [`docs/proposta.tex`](docs/proposta.tex).

## Sumário

- [O problema](#o-problema)
- [O que o PreReq faz](#o-que-o-prereq-faz)
- [Tecnologias](#tecnologias)
- [Como rodar](#como-rodar)
- [Telas e rotas](#telas-e-rotas)
- [Arquitetura](#arquitetura)
- [Padrões de projeto](#padrões-de-projeto)
- [Dados iniciais](#dados-iniciais)
- [Testes e CI](#testes-e-ci)
- [Privacidade](#privacidade)
- [Documentação do projeto](#documentação-do-projeto)
- [Equipe](#equipe)
- [Como contribuir](#como-contribuir)

## O problema

No Portal do Aluno, quase todo pedido fica dentro de um tipo genérico chamado "Abertura de Requerimento", com dezenas de categorias identificadas só pelo nome. Os campos de descrição, procedimentos e prazo aparecem vazios, e o portal não diz quais documentos anexar nem quais setores vão analisar o pedido.

O resultado é que o aluno escolhe a categoria que parece mais próxima e só descobre o erro semanas depois. Um pedido de dispensa de estágio de um integrante da equipe levou 32 dias para ser indeferido por "campo equivocado", e a resposta não indicou qual seria o campo certo.

## O que o PreReq faz

- **Triagem:** o aluno descreve o que precisa com as próprias palavras e recebe a categoria do portal. Se nenhuma categoria serve, o sistema diz isso e aponta o canal certo (Ouvidoria, coordenação, CRA).
- **Checklist do pedido:** para cada categoria, mostra os documentos, os setores por onde o pedido passa, os avisos importantes (como recálculo de parcelas no trancamento) e um modelo de texto para colar no campo "Solicitação".
- **Prazo de referência:** o aluno cola o histórico de etapas de um pedido já concluído e o sistema calcula quantos dias ele ficou em cada setor. Com essas contribuições, mostra a mediana e o percentil 75 por categoria.
- **Verificação da espera:** compara um pedido em andamento com o prazo de referência e avisa quando a espera já passou do normal.
- **Registro de indeferimentos:** pedidos negados por erro de procedimento entram numa fila da área administrativa e podem virar regra nova da triagem, para o próximo aluno não cair no mesmo erro.

O que ele não faz:

- não acessa o Portal do Aluno nem o TOTVS;
- não pede login, senha, nome ou RA do aluno;
- não envia requerimentos.

## Tecnologias

- Java 21 e Spring Boot 4.1 (Spring MVC)
- Thymeleaf e Pico.css 2.1, servido pela própria aplicação, sem framework de front-end separado
- Spring Data JPA com PostgreSQL no [Neon](https://neon.tech)
- Spring Security, só na área administrativa
- H2 em memória nos testes
- JUnit 5 e Mockito
- Maven Wrapper e GitHub Actions

## Como rodar

Requisitos: JDK 21 e Git. O Maven vem no projeto (`./mvnw`).

```
git clone https://github.com/jvS0uzx/PreReq.git
cd PreReq
```

Se o JDK padrão da máquina não for o 21, aponte o `JAVA_HOME` para ele antes dos comandos do Maven.

### Sem banco, para conhecer a aplicação

Sobe com H2 em memória e os dados de teste, sem precisar de `.env` nem de internet:

```
./mvnw spring-boot:test-run -Dspring-boot.run.arguments=--server.port=8082
```

Abra `http://localhost:8082`. O login da área administrativa é `admin` com a senha `senha-de-teste`. Os dados somem quando a aplicação para.

### Com o Neon

1. Copie o `.env.example` para `.env` e preencha:

   | Variável | Para que serve |
   |---|---|
   | `DB_URL`, `DB_USER`, `DB_PASSWORD` | conexão com a sua branch do Neon |
   | `ADMIN_USER`, `ADMIN_PASSWORD` | usuário e senha da área administrativa |

2. Suba a aplicação:

   ```
   ./mvnw spring-boot:run
   ```

3. Abra `http://localhost:8081`. A área administrativa fica em `/admin` e pede o usuário e a senha do `.env`.

A aplicação não sobe sem `ADMIN_USER` e `ADMIN_PASSWORD`. O `.env` nunca vai para o git.

## Telas e rotas

Telas do aluno, públicas e sem cadastro:

| Rota | O que faz |
|---|---|
| `/triagem` | o aluno descreve o que precisa e recebe a categoria do portal ou o canal certo |
| `/categorias` e `/categorias/{id}` | lista das categorias e o checklist de cada uma: documentos, setores, avisos, prazo de referência e modelo de texto |
| `/prazos` | mediana e P75 de dias por categoria |
| `/prazos/contribuir` | o aluno cola o histórico de etapas de um pedido concluído, confere a leitura e contribui com o prazo |
| `/espera` | compara a espera de um pedido aberto com o prazo de referência |
| `/indeferimentos/novo` | relato de pedido negado por procedimento |

Área administrativa, com login:

| Rota | O que faz |
|---|---|
| `/admin` | página inicial da administração |
| `/admin/setores` | cadastro de setores |
| `/admin/documentos` | cadastro de documentos |
| `/admin/categorias` | cadastro de categorias, com grupo, documentos e setores |
| `/admin/regras` | regras de triagem, com um campo para testar uma frase na triagem |
| `/admin/indeferimentos` | fila de relatos, que podem ser convertidos em regra ou descartados |

## Arquitetura

MVC em camadas. As telas usam Thymeleaf, o acesso ao banco usa Spring Data JPA e o Spring Security protege só o `/admin`.

| Pacote | Conteúdo |
|---|---|
| `model/` | entidades JPA e enums |
| `repository/` | interfaces `JpaRepository` |
| `service/` | regras de negócio, com os subpacotes `triagem/`, `prazo/`, `espera/` e `admin/` |
| `controller/` | telas públicas; a área administrativa fica em `controller/admin/` |
| `dto/` | objetos de formulário |
| `exception/` | exceções da aplicação |
| `config/` | segurança e carga inicial |
| `templates/<funcionalidade>/` | views Thymeleaf |

Caminho de uma requisição, usando a triagem como exemplo:

1. O navegador envia `POST /triagem` com a descrição.
2. O `TriagemController` valida o `TriagemForm`. Com erro, volta para o mesmo formulário.
3. O controller chama o `TriagemService`. Controller nunca fala com repository.
4. O service busca as regras ativas no `RegraTriagemRepository`, monta a cadeia de etapas e devolve um `ResultadoTriagem`.
5. O controller coloca o resultado no `Model` e devolve a view `triagem/resultado.html`, que só exibe o que recebeu.

## Padrões de projeto

| Padrão | Onde está | Por quê |
|---|---|---|
| Herança e polimorfismo | `model/TipoRequerimento` e as subclasses `RequerimentoAcademico`, `RequerimentoFinanceiro`, `RequerimentoEstagio` e `RequerimentoDocumental` | cada grupo tem alertas e um trecho próprio no modelo de texto. A tela chama `alertasDoGrupo()` e `montarModeloTexto()` sem saber qual é o grupo |
| Chain of Responsibility | `service/triagem`: `EtapaTriagem`, `EtapaRegraComCategoria`, `EtapaRegraSemCategoria` e `EtapaPadrao` | cada etapa tenta responder a descrição e, se não consegue, passa para a próxima. Primeiro as regras que apontam uma categoria, depois as que apontam um canal alternativo, e por fim a mensagem padrão |
| State | `service/prazo`: `LeituraHistorico` (contexto), `EstadoPedido`, `Aberto`, `EmAnaliseSetor`, `Deferido` e `Indeferido` | a mesma linha do histórico significa coisas diferentes conforme a etapa em que o pedido está. Cada estado decide qual é o próximo e fecha os dias do setor ao sair |
| Strategy | `service/prazo`: `CalculoPrazo`, `CalculoMediana` e `CalculoPercentil` | o `PrazoReferenciaService` recebe o cálculo por parâmetro. Trocar mediana por percentil não muda mais nada no service |
| Observer | `service/espera`: `VerificadorEspera` (sujeito), `ObservadorEspera`, `AlertaPrazoExcedido`, `AlertaSetorFinanceiro` e `AlertaDadosInsuficientes` | cada alerta observa a situação da espera e decide sozinho se avisa. Um alerta novo é só mais uma classe, sem mexer no verificador |

### Por que o grupo de uma categoria não muda na edição

`TipoRequerimento` usa herança em tabela única, e a coluna `grupo` é o discriminador que diz qual subclasse o Hibernate instancia. Trocar o grupo de uma categoria já salva seria trocar a classe do objeto, o que o JPA não faz. Por isso a tela de edição mostra o grupo fixo. Para mudar, desative a categoria e crie outra no grupo certo.

## Dados iniciais

Na primeira subida com o banco vazio, a `CargaInicial` lê os CSV de `src/main/resources/dados/`, separados por ponto e vírgula:

| Arquivo | Conteúdo |
|---|---|
| `setores.csv` | setores que analisam os pedidos |
| `documentos.csv` | documentos exigidos e onde conseguir cada um |
| `categorias.csv` | categorias do portal, com grupo, quando usar, quando não usar, efeitos, documentos e setores |
| `regras.csv` | palavras-chave da triagem, com a categoria ou o canal alternativo para onde apontam |

Depois disso os dados são mantidos pela área administrativa, e mudar o CSV não recarrega nada.

## Testes e CI

```
./mvnw verify
```

Os testes usam H2 em memória e não dependem do Neon nem da internet. O GitHub Actions roda o mesmo comando em todo pull request e em todo push na `main`.

## Privacidade

- O histórico colado em `/prazos/contribuir` não é salvo nem vai para o log. Ficam só a categoria, o resultado, o mês de conclusão e os dias em cada setor.
- A tela `/espera` não guarda nada.
- O relato de indeferimento pede para não informar nome, RA ou número de protocolo.

## Documentação do projeto

| Arquivo | Conteúdo |
|---|---|
| [`docs/proposta.tex`](docs/proposta.tex) | problema, público-alvo, solução e plano de validação |
| [`docs/apresentacao/roteiro-demo.md`](docs/apresentacao/roteiro-demo.md) | roteiro da demonstração |
| [`docs/apresentacao/historicos-exemplo.md`](docs/apresentacao/historicos-exemplo.md) | históricos de exemplo para colar em `/prazos/contribuir` |
| [`docs/validacao/roteiro-teste.md`](docs/validacao/roteiro-teste.md) | roteiro do teste com alunos |
| [`docs/validacao/questionarios.md`](docs/validacao/questionarios.md) | questionários aplicados antes e depois do teste |
| [`docs/validacao/metricas.csv`](docs/validacao/metricas.csv) | planilha das métricas de validação |
| [`docs/validacao/conferencia.md`](docs/validacao/conferencia.md) | conferência das categorias cadastradas |

## Equipe

- [@jvS0uzx](https://github.com/jvS0uzx)
- [@HenriqueSZ5](https://github.com/HenriqueSZ5)
- [@mendeszdev](https://github.com/mendeszdev)
- [@Samalves2003](https://github.com/Samalves2003)
- [@Danilx0](https://github.com/Danilx0)
- [@Suzart7](https://github.com/Suzart7)

## Como contribuir

As regras de branch, commit, PR e revisão estão na [issue #1](https://github.com/jvS0uzx/PreReq/issues/1) e no [CONTRIBUTING.md](CONTRIBUTING.md).
