# Como instalar/configurar/usar o `mpi` no `Linux Ubuntu`

## Resumo

Neste documento estão contidos os principais comandos e configurações para instalar/configurar/usar o `mpi` no `Linux Ubuntu`.

## _Abstract_

_This document contains the main commands and settings to install/configure/use the `mpi` on `Linux Ubuntu`._

## Descrição

### `mpi`

O `MPI (Message Passing Interface)` é um padrão de comunicação para programas paralelos que permite que vários processos executem simultaneamente e troquem informações entre si. Ele é amplamente usado em computação científica, HPC (High Performance Computing) e aplicações que precisam dividir um cálculo grande em várias partes.

## Pré-requisitos

- `Git` instalado
- SSH key configurada no `GitHub`
- Acesso ao GitHub (repositório `edftechnology/mpi`)


## 6. Configurar/Instalar/Usar o `Message Passing Interface (MPI)`

Para configurar/instalar/usar o `OpemFOAM` no `Linux Ubuntu`, siga os passos abaixo:

1. Abrir o `mpi`. Você pode fazer isso pressionando:

    ```bash
    Ctrl + Alt + T
    ```


2. Certifique-se de que seu sistema esteja limpo e atualizado.

    2.1 Limpar o `cache` do gerenciador de pacotes `apt`. Especificamente, ele remove todos os arquivos de pacotes (`.deb`) baixados pelo `apt` e armazenados em `/var/cache/apt/archives/`. Digite o seguinte comando:
    ```bash
    sudo apt clean
    ```

    2.2 Remover pacotes `.deb` antigos ou duplicados do `cache` local. É útil para liberar espaço, pois remove apenas os pacotes que não podem mais ser baixados (ou seja, versões antigas de pacotes que foram atualizados). Digite o seguinte comando:
    ```bash
    sudo apt autoclean
    ```

    2.3 Remover pacotes que foram automaticamente instalados para satisfazer as dependências de outros pacotes e que não são mais necessários. Digite o seguinte comando:
    ```bash
    sudo apt autoremove -y
    ```

    2.4 Buscar as atualizações disponíveis para os pacotes que estão instalados em seu sistema. Digite o seguinte comando e pressione `Enter`:
    ```bash
    sudo apt update
    ```

    2.5 **Corrigir pacotes quebrados**: Isso atualizará a lista de pacotes disponíveis e tentará corrigir pacotes quebrados ou com dependências ausentes:
    ```bash
    sudo apt --fix-broken install
    ```

    2.6 Limpar o `cache` do gerenciador de pacotes `apt` novamente:
    ```bash
    sudo apt clean
    ```

    2.7 Para ver a lista de pacotes a serem atualizados, digite o seguinte comando e pressione `Enter`:
    ```bash
    sudo apt list --upgradable
    ```

    2.8 Realmente atualizar os pacotes instalados para as suas versões mais recentes, com base na última vez que você executou `sudo apt update`. Digite o seguinte comando e pressione `Enter`:
    ```bash
    sudo apt full-upgrade -y
    ```


3. **Verifique se o `OpenMPI` está instalado**: Execute:

    ```bash
    mpiexec --version
    ```

    Se aparecer um erro como `command not found`, significa que o MPI precisa ser instalado.

4. **Instale o `OpenMPI` (caso necessário)**:

    Se o comando acima falhou, instale com:

    ```bash
    sudo apt install openmpi-bin openmpi-common libopenmpi-dev -y
    ```

5. **Teste a execução paralela**: Agora, teste se o `OpenMPI` está funcionando com `foam-extend`:

    ```bash
    mpirun --version
    ```

    Se o comando exibir a versão corretamente, está tudo funcionando.

## Compatibilidade

- Testado em `Linux Ubuntu` (recomendado `20.04+`).
- Deve funcionar em Debian e `WSL`, desde que o `Git` e o `Bash` estejam disponíveis.


## Licença

Este repositório inclui o arquivo `LICENSE.txt`.

## Contato e suporte

Para dúvidas ou problemas, abra uma issue no repositório do `GitHub`.


## Referências

[1] OPENAI. ***Instalar o `mpi` no `linux ubuntu` no `terminal emulator`***. Disponível em: <https://chatgpt.com/g/g-p-6980caf949648191ad6acfcdbe590f9e-instalar/c/69aa086f-b33c-832f-9862-4b53d9dcf568>. ChatGPT. Acessado em: 11/12/2025.

