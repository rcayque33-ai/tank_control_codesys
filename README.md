# Tank Control — Controle de Tanque em Batelada (CODESYS)

Projeto de automação industrial desenvolvido no **CODESYS V3.5** em modo de simulação (*Simulation*), com foco em lógica de **CLP** (*Controlador Lógico Programável*), sequenciamento de etapas e simulação de processo.

## 🎯 Objetivo
Simular o ciclo automático de um tanque em batelada:
1. **Enchimento:** Abre a válvula de entrada (`bValvulaEntrada`) até o nível atingir `100.0`.
2. **Mistura:** Fecha a entrada, liga o motor do misturador (`Motor_Misturador`) e aciona um temporizador **TON** (*Timer On-Delay* — Temporizador com Atraso para Ligar) de `5s`.
3. **Esvaziamento:** Após a mistura, desliga o motor e abre a válvula de saída (`bValvulaSaida`) até o nível voltar a `0.0`.
4. **Reinicio automático:** Com o tanque vazio, o ciclo recomeça enquanto `bSistemaLigado` estiver ativo.

## 🛠️ Tecnologias e Linguagens (IEC 61131-3)
- **Software:** CODESYS V3.5 (Control Win V3 x64 — modo *Simulation*)
- **LD (*Ladder Logic Diagram* — Diagrama em Escada):** Lógica principal (`PLC_PRG`), contato de selo (*latching*), intertravamentos e temporizador `TON`.
- **ST (*Structured Text* — Texto Estruturado):** Rotina `Simulacao_Processo` para simular a variação de nível (`rNivel`).
- **Visualização (*Visualization*):** Tela de operação `Tank_Control` com botões `LIGAR`/`DESLIGAR`, barra de nível e indicadores de status.

## 📂 Estrutura do Projeto
- `Tank Control.project`: Arquivo completo do projeto para abrir no CODESYS.
- `Simulacao_Processo.st`: Código em Texto Estruturado da simulação de nível.

## 🚀 Próximos Passos
- Configurar comunicação via **OPC UA** (*Open Platform Communications Unified Architecture*).
- Conectar a um supervisório **SCADA** (*Supervisory Control and Data Acquisition*) no Ignition.
