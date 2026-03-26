# GitFlow - Práticas
É um modelo de organização para projetos.

## Branches

- Master
- Hotfix
- Realese
- Develop
- Feature

### Master
É a Branch principal, onde fica a versão que foi liberada para uso é já tem o código corrigido

### Hotfix
É uma Branch que serve para o conserto de Bugs e Erros, o código passa por ela sempre que um erro aparece na Master, após o conserto o código volta para a Master e também para a Develop

### Release
É a Branch de testes, o código passa por ela antes da Master receber o código da Develop, serve para a identificação de bugs e verificação de código

### Develop
A Develop é a Branch onde passa o código e as atualizações a serem adicionadas, ela é uma cópia da Master que recebe o código da branch de Feature, o código dela vai para a Release e depois para a Master

### Feature
É a branch do desenvolvimento, onde os desenvolvedores criam o código das coisas que futuramente podem ser adicionadas, devem passar por revisão para ver se o código será adicionado a Develop
