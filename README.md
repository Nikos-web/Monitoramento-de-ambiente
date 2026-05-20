# Monitoramento-de-ambiente

Link do Projeto < https://www.tinkercad.com/things/2GAlt2GCkXh-super-borwo/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=udHwSXrKxdzLRGZJoY1zsJjZj2UZRj6cuZJvnMW7wOs&classId=119e4753-4cc3-459c-803a-9ee54744f7f3&assignmentId=fb766314-0aa2-4fd0-94c9-5b55e9cce8ea&submissionId=8dc600c9-32d4-d227-fc89-e8c93142e49e >

Este projeto consiste em um sistema de monitoramento de luz automatizado utilizando a plataforma Arduino. Ele mede a intensidade lumínica do ambiente através de um sensor LDR (fotorresistor) e reage de forma visual e sonora dependendo do nível detectado, exibindo os dados em tempo real em um display LCD e no Monitor Serial.

---

## Componentes Utilizados

| Componente | Quantidade | Descrição |
| :--- | :---: | :--- |
| **Arduino Uno** (ou equivalente) | 1 | Placa de desenvolvimento principal. |
| **Display LCD 16x2** | 1 | Interface para exibição dos dados (Pinos: 2, 3, 4, 5, 6, 7). |
| **Sensor LDR (Fotorresistor)** | 1 | Sensor de luz conectado à entrada analógica `A0`. |
| **LED Verde** | 1 | Indicador de status Ótimo/Bom (Pin 8). |
| **LED Amarelo** | 1 | Indicador de Advertência/Luz Moderada (Pin 9). |
| **LED Vermelho** | 1 | Indicador de Alerta/Luz Crítica ou Baixa (Pin 10). |
| **Buzzer (Zumbador)** | 1 | Alerta sonoro piezoelétrico (Pin 11). |
| **Resistores** | Vários | Para limitação de corrente dos LEDs (220Ω) e divisor de tensão do LDR (10kΩ). |

---

## 🕹️ Funcionamiento do Sistema

Ao iniciar, o LCD exibe uma mensagem de boas-vindas ("Eng. Software / Monitor Luz") por 2 segundos. Em seguida, o sistema entra no loop principal, avaliando a leitura analógica do LDR:

### Estados do Monitoramento:

1. **Estado BOM (Leitura > 850):**
   * **Visual:** O **LED Verde** acende. O LCD exibe `Status: BOM` junto ao valor lido.
   * **Sonoro:** O buzzer permanece desligado (`noTone`).

2. **Estado de Advertência (Leitura entre 400 e 850):**
   * **Visual:** O **LED Amarelo** acende. O LCD exibe `Alerta: Temp Alta`.
   * **Sonoro:** O buzzer emite um bipe intermitente curto (frequência de 1000 Hz por 200 ms).

3. **Estado Crítico / Alerta (Leitura < 400):**
   * **Visual:** O **LED Vermelho** acende. O LCD exibe `Alerta: Temp Alta`.
   * **Sonoro:** O buzzer emite um som agudo contínuo (frequência de 3000 Hz).
