<h1 align="center"> Operating System Simulator - Console Version </h1>

<p align="center">
  A <strong>complete Operating System simulator</strong> developed in <strong>C# (Console Application)</strong>, designed to reproduce the core internal components of a real OS, including process and thread management, memory, CPU scheduling, I/O, file system, and metrics.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

---

## Project Structure

The solution is modularly divided into **10 main modules**, each representing a fundamental Operating System subsystem.

### ✅ 1. Core (Kernel)
Central engine of the simulator.
- `Kernel.cs`
- `Relogio.cs`
- `RegistradorDeEventos.cs`
- `Configuracoes.cs`
- `CarregadorWorkload.cs`

### ✅ 2. Processes
Process management subsystem.
- `Processo.cs`
- `PCB.cs`
- `EstadoProcesso.cs`
- `GerenciadorDeProcessos.cs`

### ✅ 3. Threads
Thread management subsystem.
- `ThreadSimulada.cs`
- `TCB.cs`
- `EstadoThread.cs`
- `GerenciadorDeThreads.cs`

### ✅ 4. Scheduling
CPU scheduling algorithms.
- `IAlgoritmoEscalonamento.cs`
- `FCFS.cs`
- `RoundRobin.cs`
- `PrioridadePreemptivo.cs`
- `PrioridadeNaoPreemptivo.cs`
- `FilaProntos.cs`
- `Escalonador.cs`
- `TrocaDeContexto.cs`

### ✅ 5. Memory
Virtual and physical memory model.
- `GerenciadorDeMemoria.cs`
- `Pagina.cs`
- `TabelaDePaginas.cs`
- `Moldura.cs`
- `TabelaDeMolduras.cs`
- `PoliticaAlocacao.cs`
- `EntradaTLB.cs`
- `TLB.cs`

### ✅ 6. Input / Output (I/O)
Device simulation and I/O operations.
- `IDispositivo.cs`
- `DispositivoDeBloco.cs`
- `DispositivoDeCaractere.cs`
- `RequisicaoES.cs`
- `GerenciadorES.cs`
- `Interrupcao.cs`

### ✅ 7. File System
Simulated Mini File System.
- `SistemaDeArquivos.cs`
- `INode.cs` or `FCB.cs`
- `EntradaArquivo.cs`
- `EntradaDiretorio.cs`
- `ManipuladorArquivo.cs`
- `TabelaDeAlocacao.cs`
- `CacheDeBlocos.cs`

### ✅ 8. Metrics
OS metrics collection and logging system.
- `GerenciadorDeMetricas.cs`
- `MetricasProcesso.cs`
- `MetricasDispositivo.cs`
- `MetricasMemoria.cs`

### ✅ 9. Interface (Menus)
Console-based interactive menus.
- `MenuPrincipal.cs`
- `MenuProcessos.cs`
- `MenuThreads.cs`
- `MenuEscalonamento.cs`
- `MenuMemoria.cs`
- `MenuES.cs`
- `MenuArquivo.cs`
- `MenuMetricas.cs`
- `MenuConfiguracoes.cs`

### ✅ 10. Utilities
Helper functions and generators.
- `GeradorIDs.cs`
- `GeradorAleatorio.cs`

---

## Screenshots and GIFs

The `Simulador` folder contains **3 screenshots** and **3 GIFs** demonstrating the simulator's execution and screens.

![Main simulator screen](Simulador/img1.png)  
*Figure 1 — Loading the text file.*

![Simulator analysis](Simulador/img2.png)  
*Figure 2 — How the simulator parses the text file.*

![Simulator report](Simulador/img3.png)  
*Figure 3 — Report generated from the text file.*

### Animations (GIFs)

![Step-by-step execution](Simulador/gif1.gif)  
*GIF 1 — Loading the text file.*

![Managing a process](Simulador/gif2.gif)  
*GIF 2 — Adding and managing a new process.*

![Managing a thread](Simulador/gif3.gif)  
*GIF 3 — Creating and managing a new thread.*

---

## Project Objectives

This simulator was built with the following goals:

- Demonstrate didactically how the internals of an Operating System work.
- Implement a modular architecture similar to real-world systems.
- Enable experimentation and study of scheduling, memory, and I/O algorithms.
- Facilitate learning through interactive menus and simulations.

---

## Technologies Used

- **Language:** C# (.NET Console Application)
- **Paradigm:** Object-Oriented Programming (OOP)
- **Architecture:** Modular multi-subsystem design

---

## How to Run the Project

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) installed
- [Visual Studio](https://visualstudio.microsoft.com/) or VS Code (with C# extension)

### Steps
1. Clone this repository:
   ```bash
   git clone [https://github.com/CarolineGrizante/SimuladorSO.git](https://github.com/CarolineGrizante/SimuladorSO.git)
   ```
2. Navigate to the project folder:
   ```bash
   cd SimuladorSO
   ```
3. Open the `.sln` file in **Visual Studio** and press `F5` to build and run the project.
   *(Or run `dotnet run` inside the project directory via the CLI.)*

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
