<h1 align="center"> Simulador SO - Versão Console </h1>

<p align="center">
  Este projeto é um <strong>simulador completo de Sistema Operacional</strong>, desenvolvido em <strong>C# (versão console)</strong>, com o objetivo de reproduzir os principais componentes internos de um SO real, como gerenciamento de processos, threads, memória, escalonamento, E/S, sistema de arquivos e métricas.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

---

## Estrutura Geral do Projeto

A solução é dividida em **10 módulos principais**, cada um representando um subsistema fundamental do Sistema Operacional.

### ✅ 1. Núcleo
Parte central do simulador — o “motor” do SO.
- `Kernel.cs`
- `Relogio.cs`
- `RegistradorDeEventos.cs`
- `Configuracoes.cs`
- `CarregadorWorkload.cs`

### ✅ 2. Processos
Gerenciamento de processos.
- `Processo.cs`
- `PCB.cs`
- `EstadoProcesso.cs`
- `GerenciadorDeProcessos.cs`

### ✅ 3. Threads
Subsistema de gerenciamento de threads.
- `ThreadSimulada.cs`
- `TCB.cs`
- `EstadoThread.cs`
- `GerenciadorDeThreads.cs`

### ✅ 4. Escalonamento
Algoritmos de escalonamento de CPU.
- `IAlgoritmoEscalonamento.cs`
- `FCFS.cs`
- `RoundRobin.cs`
- `PrioridadePreemptivo.cs`
- `PrioridadeNaoPreemptivo.cs`
- `FilaProntos.cs`
- `Escalonador.cs`
- `TrocaDeContexto.cs`

### ✅ 5. Memória
Modelo de memória virtual e física.
- `GerenciadorDeMemoria.cs`
- `Pagina.cs`
- `TabelaDePaginas.cs`
- `Moldura.cs`
- `TabelaDeMolduras.cs`
- `PoliticaAlocacao.cs`
- `EntradaTLB.cs`
- `TLB.cs`

### ✅ 6. Entrada e Saída
Simulação de dispositivos e operações de E/S.
- `IDispositivo.cs`
- `DispositivoDeBloco.cs`
- `DispositivoDeCaractere.cs`
- `RequisicaoES.cs`
- `GerenciadorES.cs`
- `Interrupcao.cs`

### ✅ 7. Sistema de Arquivos
Mini File System simulado.
- `SistemaDeArquivos.cs`
- `INode.cs` ou `FCB.cs`
- `EntradaArquivo.cs`
- `EntradaDiretorio.cs`
- `ManipuladorArquivo.cs`
- `TabelaDeAlocacao.cs`
- `CacheDeBlocos.cs`

### ✅ 8. Métricas
Sistema de coleta e registro de métricas do SO.
- `GerenciadorDeMetricas.cs`
- `MetricasProcesso.cs`
- `MetricasDispositivo.cs`
- `MetricasMemoria.cs`

### ✅ 9. Interface (Menus)
Menus de interação pelo console.
- `MenuPrincipal.cs`
- `MenuProcessos.cs`
- `MenuThreads.cs`
- `MenuEscalonamento.cs`
- `MenuMemoria.cs`
- `MenuES.cs`
- `MenuArquivo.cs`
- `MenuMetricas.cs`
- `MenuConfiguracoes.cs`

### ✅ 10. Utilitários
Funções auxiliares.
- `GeradorIDs.cs`
- `GeradorAleatorio.cs`

---

## Imagens da Aplicação

A pasta `Simulador` contém **3 imagens** e **3 GIFs** demonstrando a execução e as telas do simulador.

![Tela principal do simulador](Simulador/img1.png)  
*Figura 1 — Carregando o arquivo texto.*

![Analise do simulador](Simulador/img2.png)  
*Figura 2 — Como o simulador analisa o arquivo texto.*

![Relatório do simulador](Simulador/img3.png)  
*Figura 3 — Relatório gerado pelo arquivo texto.*

### Animações (GIFs)

![Execução passo-a-passo](Simulador/gif1.gif)  
*GIF 1 — Carregando o arquivo texto.*

![Gerenciando um processo](Simulador/gif2.gif)  
*GIF 2 — Adicionando e gerenciando um novo processo.*

![Gerenciando uma thread](Simulador/gif3.gif)  
*GIF 3 — Criando e gerenciando uma nova thread.*

---

## Objetivo do Projeto

Este simulador foi desenvolvido com os seguintes objetivos:

- Demonstrar de forma didática como funciona o interior de um Sistema Operacional.
- Implementar uma arquitetura modular semelhante a sistemas reais.
- Permitir experimentação e estudos de algoritmos de escalonamento, memória e E/S.
- Facilitar o aprendizado através de menus e simulação interativa.

---

## Tecnologias Utilizadas

- **Linguagem:** C# (.NET Console Application)
- **Paradigma:** Programação Orientada a Objetos (POO)
- **Arquitetura:** Design modular em múltiplos subsistemas

---

## Como Executar

### Pré-requisitos
- [.NET SDK](https://dotnet.microsoft.com/download) instalado
- [Visual Studio](https://visualstudio.microsoft.com/) ou VS Code (com extensão C#)

### Passos
1. Clone o repositório:
   ```bash
   git clone [https://github.com/CarolineGrizante/SimuladorSO.git](https://github.com/CarolineGrizante/SimuladorSO.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd SimuladorSO
   ```
3. Abra o arquivo `.sln` no **Visual Studio** e pressione `F5` para compilar e executar o projeto.
   *(Ou execute `dotnet run` dentro da pasta do projeto pelo terminal.)*

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE).
