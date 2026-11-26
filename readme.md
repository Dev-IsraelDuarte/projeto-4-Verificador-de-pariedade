# VerificadorParidade

Aplicação de console desenvolvida em C# para determinar se um número inteiro é par ou ímpar.

## Objetivo

O projeto permite verificar a paridade de um número inteiro informado pelo usuário, classificando-o como "Par" ou "Ímpar", incluindo suporte a números negativos e zero.

## Como executar

### Pré-requisito

- Ter o SDK do .NET instalado.

### Executar a aplicação

Abra o terminal na pasta principal do projeto (`VerificadorParidade`) e execute:

```bash
dotnet run --project .\VerificadorParidade.App\VerificadorParidade.App.csproj
```

Informe um número inteiro quando solicitado. O programa apresentará no console se o número é "Par" ou "Ímpar".

## Testes automatizados

O projeto utiliza testes unitários com xUnit para verificar a classificação correta da paridade em diferentes cenários:

- Números pares (incluindo zero e valores negativos).
- Números ímpares (positivos e negativos).

Para executar os testes, use:

```bash
dotnet test .\VerificadorParidade.sln
```

Para verificar a compilação da solução:

```bash
dotnet build .\VerificadorParidade.sln
```

## Estrutura do projeto

```text
VerificadorParidade/
├── VerificadorParidade.sln
├── VerificadorParidade.App/
│   ├── Program.cs
│   └── VerificadorParidade.cs
└── VerificadorParidade.Tests/
    └── VerificadorParidadeTests.cs
```

## Resultado esperado

A aplicação deve compilar sem erros e exibir corretamente se o número digitado é par ou ímpar. Os testes automatizados devem validar todos os casos de teste definidos e serem executados sem falhas.