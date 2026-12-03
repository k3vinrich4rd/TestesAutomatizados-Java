# Testes Automatizados em Java puro
> 📘 Repositório de estudo · curso TDD e Java: testes automatizados com JUnit · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Repositório criado para executar conhecimentos sobre testes automatizados

    curso base:
      * TDD e Java: testes automatizados com JUnit

## O que pratiquei aqui
- Teste de uma `Calculadora` de duas formas: com `main` (`CalculadoraTestComOMetodoMain`) e com JUnit (`CalculadoraTest`)
- Diferença entre verificar na mão e usar `@Test`

## Stack
- Java · JUnit 5 · projeto IntelliJ (sem build)

## Como rodar
Sem Maven/Gradle: abra a pasta no IntelliJ (com JUnit 5 na biblioteca do projeto) e rode `CalculadoraTest`.

## Por onde começar a ler
- [`src/br/com/alura/testeautomatizados/templates/Calculadora.java`](src/br/com/alura/testeautomatizados/templates/Calculadora.java) — classe testada
- [`src/br/com/alura/testeautomatizados/test/CalculadoraTest.java`](src/br/com/alura/testeautomatizados/test/CalculadoraTest.java) — teste JUnit
- [`src/br/com/alura/testeautomatizados/test/CalculadoraTestComOMetodoMain.java`](src/br/com/alura/testeautomatizados/test/CalculadoraTestComOMetodoMain.java) — versão com `main`

## O que eu faria diferente hoje
- Colocar o projeto em Maven, para rodar com `mvn test` e em CI.
- Usar `@ParameterizedTest` e AssertJ.
